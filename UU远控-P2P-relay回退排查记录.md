# 网易UU远程 P2P 回退 relay — 排查记录

> **2026-12-11 根因结案与勘误**：
> 1. 原排查怀疑“`wan2` 未加入 flowtable devices”及“debugfs 显示 `eth=00:01:00:00:00:00` 代表 MAC 损坏”均为误判——`00:01:00:00:00:00` 实际是 `airoha_ppe_debugfs.c:172` 把 IPv6 FOE 的 `smac_id=1` 位域当成 4 字节 MAC 强行格式化输出；将 `wan2`/`br-lan`/`cpu` 强塞进 flowtable 的尝试也不能解决问题。
> 2. **真正根因已通过内核源码与实时寄存器（`devmem`）双重证实**：
>    - `airoha_ppe.c` 为所有 IPv6 FOE 硬编码 `smac_id = port->id`（`cpu`/GDM1 为 `1`），忽略了 `wan2`/`wan1`/`lan4` 的真实 `h_source`；流未绑定时（`<30 pps`，`UNB`）由 CPU 发送正确 MAC，因此 UU P2P 探测成功；一旦超过 30 pps 进入 `BND`，PPE 将源 MAC 改写成未认证的 `cpu` MAC（`00:58:28:d7:42:08`），被校园网交换机丢包导致 P2P 回退 relay。
>    - `airoha_ppe_init_upd_mem()` 只写 `REG_UPDMEM_CTRL(0)`（PPE1），完全未初始化 PPE2（实测 `0x1fb51f70=0x80000000, 0x1fb51f74=0x00000000`），导致走 10G `wan`（GDM2→PPE2）的 IPv6 流源 MAC 被改写成 `00:00:00:00:00:00`。
> 3. 上述问题已通过 `9999-17`、`9999-18`、`9999-19` 和新版 `002-firewall4` 彻底修复并完成固件编译验证（待刷机实测），详见 [macvlan-PPE-根因与修复记录.md](macvlan-PPE-根因与修复记录.md)。

日期：2026-12-06
设备：Gemtek XR1710G（`root@192.168.50.1`，ImmortalWrt，内核 6.18.60）
症状：手机发起 UU 远控，P2P 先显示可通，随即回退 relay。
对照：同一校园网下 BE3600（RD16）行为正常。

---

## 1. 结论摘要

**已证实**：`flow_offloading` / `flow_offloading_hw` 均为 `1` 时，PC 的 IPv6
流量（走 `wan2`）无法被正确卸载，conntrack 出现 `[HW_OFFLOAD]` 但
`packets=0`，PPE 表出现大量 `UNB` / `eth=00:00:00:00:00:00` 残条目。

**已证实**：关闭两项 offload 后，UU 保持 P2P，IPv4 中继流量下降约 15 倍。

**推断（未严格证实）**：offload 缺陷是 P2P 回退的**直接原因**。见第 6 节
「干扰因素」，`proto all` 修改与 offload 关闭发生在同一时间窗口内。

---

## 2. 与 BE3600 的配置差异

| 项 | BE3600（正常） | XR1710G（故障时） |
|---|---|---|
| `firewall.@defaults.flow_offloading` | `0` | `1` |
| `firewall.@defaults.flow_offloading_hw` | `0` | `1` |
| nft flowtable | **不存在** | 存在 |
| flowtable devices | — | `lan2, lan3, lan4, phy0.1-ap0, wan` |
| `wan2` 是否在 devices 中 | — | **否** |

BE3600 备份中的原始配置：

```
config defaults
	option flow_offloading '0'
	option flow_offloading_hw '0'
```

BE3600 的 nft 规则集里完全没有 `flowtable` 声明，`forward` 链也没有
`flow add @ft`。也就是它的全部转发流量都走 CPU 软件路径。

**关键点：PC 的 IPv6 流量从 `wan2` 进出，而 `wan2` 不在 flowtable 的
devices 列表里。**

---

## 3. 故障时的证据

### 3.1 conntrack 出现自相矛盾的卸载条目

```
ipv6 udp src=...::10ba dst=2409:895e:b72a:1119:...:5c95
          sport=63170 dport=36985 packets=0 bytes=0  [UNREPLIED]
          ... [HW_OFFLOAD] mark=0 zone=0 use=3
```

`packets=0` 却被标记 `HW_OFFLOAD`，说明内核认为已交给硬件，但硬件没有
计数。这类条目不会正常老化，会话表项因此半死不活。

### 3.2 PPE 表条目未绑定

```
0029c UNB IPv6 5T orig=...::10ba:50348->2600:1417:...
      eth=00:00:00:00:00:00->00:00:00:00:00:00
      data=a0301001 packets=n/a
```

`UNB`（未绑定）且 MAC 全零，说明该流量的 PPE 绑定失败。

### 3.3 抓包：反复换端口试探

故障期间（180 秒）抓到 25 组唯一端口对，绝大多数是：

```
PC ::10ba:65016 → 手机 :58119   UDP 104   out=2  in=2
PC ::10ba:65016 → 手机 :45538   UDP 104   out=2  in=2
PC ::10ba:52016 → 手机 :39757   UDP 104   out=2  in=2
...
```

每组只发两个包就放弃，换新端口重试。这是典型的「探测成功但会话建不起来」。

同时 IPv4 侧向 `*.2481` 端口发送 **1939 个包**（中继流量）：

```
111.29.12.211.2481
124.225.215.244.2481
60.13.101.174.2481
```

### 3.4 故障抓包同时包含两个阶段

上述 180 秒捕获覆盖了完整复现过程，因此**同时含有 P2P 尝试阶段和
relay 回退阶段**：

- P2P 阶段：`34534` 端口有 5675 个包、`52218` 有 1639 个、`60350` 有 1706 个
- 回退阶段：`2481` 端口 1939 个包

这与「先显示可通、随后回退」的观感一致，不是单纯探测失败。

---

## 4. 关闭 offload 后的证据

配置改为：

```
firewall.cfg01e63d.flow_offloading='0'
firewall.cfg01e63d.flow_offloading_hw='0'
```

`nft list flowtables` 返回空，`forward` 链不再有 `flow add @ft`，
`HW_OFFLOAD` 条目数为 0。

45 秒抓包（用户保持连接并使用）：

```
PC -> 手机   11997 包   11,686,406 字节
手机 -> PC    1329 包      148,606 字节

主导会话：57018 -> 34534   out=11979  in=1311
```

conntrack 对应条目：

```
src=...::10ba ... sport=57018 dport=34534  packets=518 bytes=425161
src=...:5c95  ... sport=34534 dport=57018  packets=152 bytes=29768  [ASSURED]
```

**单一稳定端口对、双向均有真实字节数、[ASSURED]、持续 45 秒。**
这与故障时的「每对端口 2 个包」形成鲜明对比。

接口计数器同步佐证（5 秒采样）：

```
wan2   tx: 51,676,506 → 53,450,193   (+1,773,687)
br-lan rx: 76,308,155 → 78,061,321   (+1,753,166)
```

I/O 增量一致，数据确实经 br-lan → wan2 直通路径流动。

IPv4 中继流量对比（按每秒包数归一化）：

| | 故障时 | 修复后 |
|---|---|---|
| 捕获时长 | 180 s | 45 s |
| `*.2481` 包数 | 1939 | 32 |
| 每秒 | 10.8 | 0.7 |

**下降约 15 倍。**

---

## 4.5 存活会话基线（换联通后）

用户将手机流量从中国移动换成中国联通，并且**一直保持着一个已建立的 P2P 远控会话**。
这是一份免费的成功样本。

手机公网 IPv6 因此改变：

```
旧（移动）：2409:895e:b72a:1119:5c34:ceff:fe50:5c95
新（联通）：2408:8460:a710:1497:689a:d3ff:fe44:7824
```

**换运营商后 P2P 依然连通**，排除了「特定运营商路径问题」这一假设。

会话状态（conntrack）：

```
src=...::10ba dst=2408:8460:...:7824 sport=59485 dport=45234
    packets=6699  bytes=7193893
src=2408:8460:...:7824 dst=...::10ba sport=45234 dport=59485
    packets=319   bytes=44275   [ASSURED]
```

30 秒抓包：`59485 -> 45234` 出站 8590 包 / 8,708,996 字节，
入站同端口对，响应字节见 conntrack。

IPv4 中继通道对比（**这是最有力的一条**）：

| | 故障时 | 现在 |
|---|---|---|
| `*.2481`（relay 数据面） | 1939 包 / 180 s | **0 包** |
| `*.2480`（信令） | — | 73 包 / 30 s |

relay 数据面**完全没有流量**，说明确实走在 P2P 直连上，不是界面文案。

---

## 4.6 一个对我假设不利的证据（必须记录）

基线采样显示：

```
flow_offloading      = 0
flow_offloading_hw   = 0
flowtable 存在        = 0
HW_OFFLOAD 条目       = 0
IPv6 PPE 条目         = 26      <-- 仍然存在
```

**即使 `flow_offloading` 和 `flow_offloading_hw` 都关掉，PPE 表里仍有 26 条 IPv6 条目。**

这说明 `flow_offloading`（nft flowtable）与 Airoha PPE 硬件转发是**两套独立机制**：
前者由 fw4 生成 nft flowtable 规则，后者由 `mtk_ppe` / `airoha_ppe` 驱动自行接管。
关闭 `flow_offloading` 并不等于关闭 PPE。

这与 `B方案-硬件卸载验证结果.md` 中记录的 PPE 行为一致——当时验证的正是
PPE 独立于 netfilter 路径这一点。

**后果**：

1. 「关闭 offload 修好了 P2P」这个说法需要更精确的表述——关掉的只是
   nft flowtable，PPE 仍在工作。
2. 如果子代理做「重开 offload」的对照实验，可能测不出干净结果，因为
   PPE 自始至终都在参与转发。
3. 因此第 6 节列出的混杂变量之外，还多了一个未受控变量：PPE。

**目前不能断言根因是「硬件转发」。** 更准确的说法是：关闭 nft flowtable
之后 P2P 恢复正常，但 PPE 仍在参与，所以「硬件转发导致 P2P 失败」这个
结论**证据不足**。

---

## 5. 已排除的因素

| 假设 | 排除依据 |
|---|---|
| IPv6 入站被防火墙拦 | `allow_win6` 规则存在，且抓包看到手机回包到达 PC |
| NDP 代理失效 | `ip -6 neigh show proxy` 有 `::10ba dev wan2 proxy` |
| 路由投递错误 | `ip -6 route get ::10ba` → `dev br-lan`，邻居 REACHABLE |
| mwan3 干扰 | 全部 `config rule` 均为 `family ipv4`，不影响 IPv6 |
| `https_sticky` 缺失 | 该规则是 `proto tcp`，UU 中继走 UDP 2481，不匹配 |
| 校园网限制 | 同一校园网下 BE3600 正常 |

---

## 6. 干扰因素（必须记录）

关闭 offload **之前**，我对同一条防火墙规则做了另一处修改：

```
uci set firewall.allow_win6.proto='all'
```

原配置缺少 `proto all`，fw4 因此生成两条规则（`l4proto tcp` 与
`l4proto udp`）。加上之后变成一条无传输层匹配的规则：

```
ip6 daddr <PUB> counter jump accept_to_lan
```

**两处修改落在同一个时间窗口内，因此「关闭 offload 导致 P2P 恢复」目前
只是相关性，不是严格因果。**

区分方法：单独开启 offload（保持 `proto all`），复测 UU。若回退复现，
则 offload 为因；若不复现，则成因是 `proto all`。

注意用户已说明 UU 使用 UDP，而 UDP 在两种配置下都被放行，所以从规则
语义看 `proto all` 不应影响 UU——但这需要实测确认，不能只靠推理。

---

## 7. 代价

关闭 offload 后全部转发走 CPU。采样显示 CPU 空闲仍约 79%
（`/proc/stat` 2 秒内 idle 793/1000 tick），暂无压力，但大流量场景
（如多路 4K、内网大文件传输）会有差别。

`B方案-硬件卸载验证结果.md` 中验证的 PPE 硬件卸载能力，与本次关闭
的是同一套机制。**如果后续要重新启用硬件卸载，必须先把 `wan2` 加入
flowtable 的 devices 列表，并重新验证这个 P2P 问题不复发。**

---

## 8. 采集与验证脚本

```
.tmp/xr_uu_recon.sh           offload 配置、PPE、conntrack 现场
.tmp/xr_capture.sh            双向抓包（v4/v6 分开）
.tmp/xr_analyze_pcap.sh       抓包统计
.tmp/xr_offload_off.sh        关闭 offload
.tmp/xr_verify_p2p.sh         P2P 复测抓包
.tmp/xr_rigorous.sh           字节级、双向配对、接口计数核算
.tmp/xr_diff_fw.sh            XR 与 BE3600 防火墙/offload 差异
```

抓包文件：`.tmp/uu4.pcap`、`.tmp/uu6.pcap`（故障时），
`/tmp/ver4.pcap`、`/tmp/ver6.pcap`（修复后，在路由器上）。
