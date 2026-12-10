# B 方案（macvlan → PPE 硬件卸载）独立复核记录

> **2026-12-11 状态更新**：原 `72ab169605` 仅补齐了 `macvlan` 的 `ndo_fill_forward_path` 和 `fw4.uc` 的 `macvlan` 递归，**遗漏了 Airoha PPE IPv6 `smac_id` 硬编码、PPE2 `UPDMEM` 未初始化、FE My-MAC 范围未覆盖 DSA/macvlan 上层设备，以及 `fw4.uc` 软件回退路径未解析下层设备**，导致 IPv6 与 UU 远控 P2P 在绑定后断流（`aa9692601f` 曾回退该提交）。上述 4 处根因已在 2026-12-11 全部修复并编入新固件，详见 [macvlan-PPE-根因与修复记录.md](macvlan-PPE-根因与修复记录.md)。

复核时间：2026-12-05 晚
复核对象：`72ab169605` 的两个补丁
复核方式：读源码 + 在 R3G 实机取证 + 手工推演路径栈

---

## 一、两个补丁

| 文件 | 作用 |
|---|---|
| `target/linux/airoha/patches-6.18/9999-17-net-macvlan-add-ndo-fill-forward-path.patch` | 给 `macvlan.c` 加 `.ndo_fill_forward_path`，让 `dev_fill_forward_path()` 的游标越过 macvlan，继续走到 DSA 用户口 → conduit |
| `package/network/config/firewall4/patches/002-firewall4-resolve-macvlan-to-lower-device.patch` | `resolve_lower_devices()` 把 macvlan 视同 vlan/bridge，递归进 `lower_*` |

---

## 二、内核补丁：签名与字段逐项核对（全部通过）

| 检查项 | 期望 | 实际（6.18 源码） | 结论 |
|---|---|---|---|
| `ndo_fill_forward_path` 类型 | `int (*)(struct net_device_path_ctx *ctx, struct net_device_path *path)` | `netdevice.h:1644` 完全一致 | ✅ |
| `struct net_device_path_ctx.dev` | `const struct net_device *` | `netdevice.h:921` 一致 | ✅ |
| `struct net_device_path.type` | `enum net_device_path_type` | `netdevice.h:880` 一致 | ✅ |
| `struct net_device_path.dev` | `const struct net_device *` | `netdevice.h:881` 一致 | ✅ |
| `DEV_PATH_ETHERNET` | 存在的枚举值 | `netdevice.h:871`，值为 `0` | ✅ |
| `struct macvlan_dev.lowerdev` | 存在 | `macvlan.c:1172/557/563/609/1216` 多处引用 | ✅ |
| hunk 1 上下文（`:1172` 后） | `macvlan_dev_get_iflink` 结尾 + 空行 | 逐行对上 `macvlan.c:1168-1174` | ✅ |
| hunk 2 上下文（`:1215`） | `#endif` 之后、`.ndo_get_iflink` 之前 | 逐行对上 `macvlan.c:1200-1206` | ✅ |

> 上一版踩过的坑已确认修好：`#endif` 在 `.ndo_netpoll_cleanup` 之后，不在之前。

---

## 三、路径栈推演（本方案的核心证明）

### 补丁前：macvlan 没有 `ndo_fill_forward_path`

```
dev_fill_forward_path(wan1 /* macvlan */)
  while 条件不成立（无该 op）→ 循环体不执行
  → stack->path[0] = { ETHERNET, wan1 }，num_paths = 1

nft_dev_path_info():
  i=0 ETHERNET → indev = wan1，h_source = wan1->dev_addr
  info.outdev = info.hw_outdev = wan1
  xmit_type = FLOW_OFFLOAD_XMIT_DIRECT

airoha_ppe_foe_entry_prepare(netdev = wan1):
  :525 dsa_port = airoha_get_dsa_port(&netdev)
         dsa_port_from_netdev(wan1) → ERR_PTR → return -ENODEV
         → netdev 保持 wan1，dsa_port = -ENODEV
  :556 dev = netdev_priv(wan1) → struct macvlan_dev*（不是 airoha_gdm_dev）
  :561 airoha_is_valid_gdm_dev(eth, dev) → 不在 GDM 表里
  :562 return -EINVAL                       ← 卸载被拒
```

### 补丁后：三级路径栈

```
iteration 1  ctx.dev = wan1（macvlan ops 现在存在）
  macvlan_fill_forward_path():
    path[0] = { ETHERNET, wan1 }      ← 保留 macvlan，h_source 用它
    ctx.dev = vlan->lowerdev = wan     ← 游标推进到 DSA 用户口

iteration 2  ctx.dev = wan
  dsa_user_fill_forward_path():
    path[1] = { DSA, wan }
    ctx.dev = dp->cpu_dp->conduit = eth0

iteration 3  ctx.dev = eth0（无该 op）→ 循环退出
  path[2] = { ETHERNET, eth0 }
  num_paths = 3

nft_dev_path_info():
  i=0 ETHERNET → indev = wan1，h_source = macvlan MAC（正确！）
                 break（跳出 switch，不是跳出循环）
  i=1 DSA      → indev = wan（覆盖 wan1）
                 h_source 已非零，不覆盖
                 i = num_paths → 强制结束循环
  → indev = wan（DSA 用户口），hw_outdev = wan
  → xmit_type = DIRECT

airoha_ppe_foe_entry_prepare(netdev = wan):
  :525 dsa_port = airoha_get_dsa_port(&netdev)
         dsa_port_from_netdev(wan) → 合法 dp
         *dev = dsa_port_to_conduit(dp) = eth0
         → netdev 原地改写为 eth0，dsa_port = dp->index ≥ 0
  :556 dev = netdev_priv(eth0) → 是 airoha_gdm_dev  ✅
  :561 airoha_is_valid_gdm_dev → 通过
  :613 smac_id = port->id
  :668 dsa_port ≥ 0 → l2->etype = BIT(dsa_port) | BIT(15)
  → FOE 表项接受

源 MAC：IPv4 HNAPT（type=0 ≤ PPE_PKT_TYPE_IPV4_DSLITE=3）
  :648 写 data->eth.h_source 的真实 MAC，即 macvlan 的 MAC —— 出口帧正确
```

**关键结论**：`h_source` 保持 macvlan MAC（出口帧必须用它），而 `indev`/`hw_outdev` 变成 DSA 用户口（驱动校验用它）。这正是补丁注释里写的行为。

---

## 四、fw4 补丁的必要性 —— 修正上一版的表述

### 上一版的说法有误

上一版写「只改内核 → `nft_flowtable_find_dev()` 找不到 `lan4` → 静默放弃」。

**这个因果在 R3G 的实测配置下不成立。** 实测证据：

```
flowtable ft devices = { lan1, lan2, wan, wan1, wan2 }
```

`wan`（真实 DSA 用户口）**本来就在集合里**。

### 为什么 `wan` 会在集合里

`fw4.uc:636` 里 `physdev: ifc.device` —— 取的是 `l3_device`/`device`，**不是** ubus 的 `physdev` 字段。

实机 ubus 查询证实 `net.physdev` 全部是 `(unset)`，所以 `related_physdevs` 来自 `ifc.device`：

| 接口 | `ifc.device` | `resolve_lower_devices` 结果 |
|---|---|---|
| `wan` | `wan` | devtype `dsa` → default → push `wan` |
| `wan1` | `wan1` | devtype `ethernet` → default → push `wan1` |
| `wan2` | `wan2` | devtype `ethernet` → default → push `wan2` |
| `lan` | `br-lan` | devtype `bridge` → 下沉 → `lan1`, `lan2` |

所以集合里同时有 `wan`（父口）和 `wan1`/`wan2`（macvlan）。

### 修正后的真实必要性

| 场景 | 只改内核 | 两个都改 |
|---|---|---|
| **当前部署**（父口 `wan` 本身也是 wan zone 成员） | ✅ 能过（`wan` 已在集合里） | ✅ 能过 |
| 父口不是 zone 成员，只有 macvlan 在 zone 里 | ❌ `find_dev(wan)` 失败 → `nft_dev_forward_path` 提前 return → `xmit_type` 保持 `NEIGH` → `flow_offload_redirect_act()` 根本不用 → PPE 看不到这条流 | ✅ 下沉后 `wan` 进集合 |

**所以 fw4 补丁不是"当前必需"，而是"消除对巧合的依赖"**：它让方案不依赖「父口恰好也是 zone 成员」这个前提。留着是对的，但性质要说准。

### 应用 fw4 补丁后的行为（已验证递归链）

```
wan1 (devtype ethernet, type macvlan) → 补丁强制 devtype='macvlan'
  → 读 lower_wan → 递归
    → wan (devtype dsa) → default → push 'wan'
  → 结果 'wan'
```

递归在 DSA 用户口停止，**不会**走到 `eth0`。这与内核补丁产生的 `indev = wan` 精确匹配。

---

## 五、实机取证（R3G 192.168.1.1）

```
$ ls -d /sys/class/net/wan1/lower_*
lower_wan -> .../mdio-bus:1f/net/wan

$ ubus call network.device status '{"name":"wan1"}'
type    = macvlan
devtype = ethernet
parent  = wan
```

这组数据同时证实了 fw4 补丁注释里的两点判断：
1. macvlan 的 `devtype` 是 `ethernet`（所以原 `switch` 的 `case 'vlan'/'bridge'` 永远不命中）；
2. macvlan 确实有 `lower_*` 符号链接（下沉可行）。

---

## 六、补丁顺序与可解析性

`patches-6.18/` 按文件名字典序应用，`9999-17` 排在最后：

```
...
9999-14 ... 9999-15 ... 9999-16 ... 9999-17   ← macvlan 补丁最后
```

`9995`/`9996` 等改动的是 `airoha_ppe.c`/`airoha_npu.c`，与 `macvlan.c` 无交集，不会移动 `9999-17` 的上下文行号。

全部 5 个相关补丁 `git apply --numstat` 均返回 0：

```
OK   target/linux/airoha/patches-6.18/9999-16-...
OK   target/linux/airoha/patches-6.18/9999-17-...
OK   target/linux/airoha/patches-6.18/928-01-...
OK   package/kernel/mt76/patches/126-...
OK   package/network/config/firewall4/patches/002-...
```

---

## 七、尚未验证的部分（必须诚实标注）

1. **两个补丁从未通过编译验证。** 上面的签名/字段/上下文核对是静态的，`macvlan_fill_forward_path` 是否有未声明的依赖（如缺 `#include`）要到 `macvlan.o` 编译时才见分晓。`path->type`/`path->dev` 用到的 `net_device_path` 类型来自 `linux/netdevice.h`，而 `macvlan.c` 已包含该头（它用了 `netdev_ops`），风险低但未证实。

2. **fw4 补丁未在真实 nftables 上跑过。** `ucode` 语法核对过（`let` 在 `if` 块内、`switch` 的 `case 'macvlan'` 与 `case 'vlan'` 共享 `let e` 作用域），但没有 `fw4` 实际执行。

3. **硬件卸载是否真的恢复，只有刷机后实测才能确认。** 特别是：
   - 这台固件 `flow_stats: unsupported by firmware`，逐流计数器读不出来，必须用**冻结法**（对比网口 `rx_bytes` 增量 vs conntrack 的 `packets/bytes` 是否停住）证明；
   - 上行方向是否真进了 PPE（`wan1`/`wan2` 的 `smac_id` 路径）。

4. **`ok_count > 0` 的陷阱仍然存在。** 即使补丁生效，一条流只要**任一方向**卸载成功，conntrack 就会被标 `[HW_OFFLOAD]`。验证时必须分开看上下行，不能只看标记。

---

## 八、结论

- 两个补丁的**技术路线正确**，签名、字段、上下文、补丁顺序全部核对通过。
- **内核补丁是解决问题的核心**：它把驱动看到的 `netdev` 从 macvlan 换成 DSA 用户口。
- **fw4 补丁是鲁棒性加固**：它消除「父口必须恰好也在 zone 里」这个隐含前提。在**当前 R3G 配置下**内核补丁单独就能过 `find_dev`，但保留 fw4 补丁是正确的工程选择。
- 两者**互不替代**，改的是不同层的不同失败模式。
- **仍未编译验证，也未刷机。** 最终结论必须等 WiFi/PPE 实测。
