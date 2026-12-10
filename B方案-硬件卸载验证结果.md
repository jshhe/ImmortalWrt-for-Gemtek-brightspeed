# B 方案验证结果：macvlan WAN 硬件卸载

> **2026-12-11 状态更新**：本文验证仅覆盖了 **IPv4** macvlan 卸载（IPv4 FOE 直接内联完整 48-bit SMAC，因此工作正常）。实测 **IPv6** 走 macvlan/DSA/PPE2 时会因 `airoha_ppe.c` 硬编码 `smac_id = port->id` 且 `UPDMEM` 只写 PPE1 未写 PPE2 而改写错误源 MAC 断流，同时 FE `LMIN..LMAX` 未覆盖 DSA/macvlan 也会导致部分场景不触发硬件卸载。完整根因与 4 补丁修复方案见 [macvlan-PPE-根因与修复记录.md](macvlan-PPE-根因与修复记录.md)。

**验证时间**：2026-12-05 深夜，刷机（`96a8a58`）并重建三拨之后
**结论**：**成功。补丁生效，macvlan WAN 的上行流量已进入 Airoha PPE。**

---

## 一、先纠正一个容易误判的点

`/sys/kernel/debug/ppe/bind` 里出现的 MAC 分两种，含义完全不同：

| MAC | 归属 | 出现在 PPE 表的含义 |
|---|---|---|
| `00:58:28:d7:42:04` | `br-lan` / `lan2` | **下行**（WAN→LAN）出口。这是原本就能卸载的方向，**不能证明补丁有效** |
| `00:58:28:d7:42:0a` | `lan4`（物理 WAN） | 上行流量解析到了真实 DSA 口 |
| `00:58:28:d7:42:0b` | `wan1`（macvlan） | **上行**（LAN→WAN）出口。★ 这是补丁起作用的直接证据 |

第一次测试只看到 `...04`（下行），差点误判。

---

## 二、决定性证据

### 证据 1：PPE 表里出现 macvlan 的 MAC

```
$ grep -oE 'eth=[0-9a-f:]+' /sys/kernel/debug/ppe/bind | sort | uniq -c
      2 eth=00:58:28:d7:42:04      ← br-lan/lan2（下行）
      1 eth=00:58:28:d7:42:0b      ← wan1（上行，macvlan 本体）
```

**为什么用 macvlan 的 MAC 是对的：**

补丁的设计是：
- `path->dev = ctx->dev`（保留 macvlan）→ `nft_dev_path_info()` 把 macvlan MAC 写进 `h_source`
- `ctx->dev = vlan->lowerdev`（游标推进到 DSA 口）→ 驱动校验用真实端口

出口帧必须带 macvlan 的 MAC（否则上游认不出是哪条线），而驱动校验必须拿到真实 DSA 口。两个需求同时满足，正是补丁注释里写的。

### 证据 2：上行流的 conntrack 冻结

**这是本固件唯一可信的判断方法**——`flow_stats: unsupported by firmware`，逐流字节数读不出来。

```
$ grep 10.210.2.229 /proc/net/nf_conntrack
ESTABLISHED src=192.168.50.217 dst=120.133.85.5 sport=37998 dport=80
              packets=0 bytes=0
            src=120.133.85.5 dst=10.210.2.229 sport=80 dport=37998
              packets=0 bytes=0
```

状态是 `ESTABLISHED`，但收发计数都是 **0**。同期物理口在跑：

```
lan4 rx_bytes delta: 663,849,756  (633 MiB)
lan4 tx_bytes delta:   4,485,799  (4 MiB)
```

**字节在流、内核不计数 = 硬件在转发。**

### 证据 3：CPU 没有参与转发

20 秒持续传输 633 MiB，同时三拨出网：

```
cpu idle during transfer: 59%
```

4×Cortex-A53 在跑 mwan3 + PassWall + AdGuard 的同时还能 59% 空闲。

### 证据 4：三条线都有卸载

```
wan  (10.210.2.184)  total=88  offloaded=8
wan1 (10.210.2.229)  total=68  offloaded=3
wan2 (10.210.2.226)  total=67  offloaded=4
```

---

## 三、`offload drops: 0` 不能单独作证据

上一轮已经查明这个陷阱，这里再记一次：

`airoha_ppe.c:2078-2083` **只在 `airoha_ppe_netdev_is_wlan(odev)` 时才计 drop**。macvlan 的 `-EINVAL` 走的是别的分支，**不进任何计数器**。

所以：

```
offload drops:
  ports         0     ← 不能据此判断"没有拒绝"
  invalid_mac   0
```

`drops=0` 既可能"没拒绝"，也可能"拒绝了但没记"。**不能单独引用。**

真正的证据是「PPE 表里出现 macvlan MAC」+「上行流 conntrack 冻结」。

---

## 四、补丁工作机制回顾（已由实测确认）

```
上行 LAN→WAN，PC 发包到 wan1
  ↓
dev_fill_forward_path(wan1)
  ├─ macvlan_fill_forward_path()      [9999-17]
  │    path[0] = { ETHERNET, wan1 }   → h_source 用 macvlan MAC
  │    ctx->dev = wan1->lowerdev = lan4
  ├─ dsa_user_fill_forward_path()
  │    path[1] = { DSA, lan4 }
  │    ctx->dev = conduit (eth0)
  └─ path[2] = { ETHERNET, eth0 }
  ↓
nft_dev_path_info()
  i=0 ETHERNET → indev = wan1，h_source = wan1 MAC
                 break（只跳 switch，不跳循环）
  i=1 DSA      → indev = lan4（覆盖）
                 i = num_paths → 强制结束
  ↓
nft_flowtable_find_dev(indev = lan4, ft)
  ft devices = { lan2, lan3, lan4, phy0.1-ap0, wan }
                                              ↑ lan4 在（fw4 补丁保证）
  ↓
airoha_ppe_foe_entry_prepare(netdev = lan4)
  :525 airoha_get_dsa_port(&netdev)
         → netdev 原地改写为 eth0，dsa_port = 索引
  :556 netdev_priv(eth0) → 合法 airoha_gdm_dev ✅
  :561 airoha_is_valid_gdm_dev → 通过
  :648 IPv4 HNAPT 写真实 h_source = wan1 的 MAC
  ↓
FOE 表项：eth=00:58:28:d7:42:0b  ✅ 与实测一致
```

---

## 五、两个补丁各自的必要性（修正后的准确表述）

| 场景 | 只改内核 | 两个都改 |
|---|---|---|
| **当前部署**（`lan4` 本身就是 wan 区成员） | ✅ 能过 | ✅ |
| 父口不在 zone 里，只有 macvlan 在 | ❌ `find_dev(lan4)` 失败 → `xmit_type` 保持 `NEIGH` → PPE 根本看不到 | ✅ 下沉后 `lan4` 进集合 |

实测确认：**当前 `ft devices` 里确实有 `lan4`**：

```
devices = { "lan2", "lan3", "lan4", "phy0.1-ap0", "wan" }
```

所以在这套部署上，内核补丁是决定性的，fw4 补丁是鲁棒性加固（消除对"父口恰好在 zone 里"的依赖）。两者都保留是对的。

---

## 六、还没验证的

1. **长时间稳定性**。目前只测了分钟级，没有 24 小时连续大流量。
2. **断线切换**。mwan3 某条线掉线时，PPE 表项是否正确失效（理论上靠 conntrack 的 `flush_conntrack 'disconnected'`，代码路径是 `IPS_DYING_BIT` → 清 `IPS_HW_OFFLOAD_BIT` → `AIROHA_FOE_STATE_INVALID`，但没实测）。
3. **双 10G 内网互传**。`lan2`/`lan3` 在 `br-lan` 里，二层转发走 `bridger` + PPE，跟这次改的三层路径无关，理论上不受影响，但没实测带宽。

---

## 七、一句话总结

**补丁有效。** 上行流量从「macvlan 被驱动拒绝、退回软件转发」变成「解析到真实 DSA 口、进入 PPE 硬件转发」，实测证据是 PPE 表里出现 `wan1` 的 MAC、上行流 conntrack 计数完全冻结、633 MiB 传输期间 CPU 空闲 59%。
