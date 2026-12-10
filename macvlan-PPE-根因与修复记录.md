# XR1710G macvlan 多拨 + Airoha PPE 硬件卸载根因与修复记录

> **日期**：2026-12-11
> **适用平台**：Gemtek XR1710G（Airoha AN7581，Linux 6.18.60，双 PPE：PPE1 + PPE2）
> **当前状态**：4 个内核/firewall4 根因补丁 + 2 个 PassWall 一代 feed 补丁 + `1710.config` 对齐均已落地并完成完整固件编译校验（**未刷机，待实机验证**）。

---

## 一、核心根因（源码 + 实机寄存器双重证实）

### 1. IPv6 硬件卸载与 UU 远控 P2P 断流的两处驱动缺陷（最关键）

- **缺陷 A（`airoha_ppe.c` 硬编码 `smac_id = port->id`）**：
  - IPv4 FOE 条目在结构体中内联保存完整 48-bit 出口源 MAC（`l2->src_mac_hi/lo`），因此 IPv4 走 macvlan（`wan1`/`:0b`、`wan2`/`:0c`）可正常发出真实 MAC。
  - IPv6 FOE 条目没有 48-bit 源 MAC 字段，只能通过 4-bit `smac_id`（`0..14` 可编程，`0xf` 保持原源 MAC）索引 PPE 内部的 `UPDMEM` 表。
  - 驱动在 `airoha_ppe_foe_entry_prepare()` 中无视 `data->eth.h_source`，一律写死 `smac_id = port->id`（`lan3`/`lan4` 的 conduit `cpu`/GDM1 为 `1`），而 `UPDMEM[1]` 存的是 `cpu` 的 MAC（`00:58:28:d7:42:08`）。
  - 结果：流低于 `ppe_bind_rate`（30 pps，`UNB`）时由 CPU 发出正确 MAC（UU P2P 探测成功、小包通）；一旦超过 30 pps 绑定（`BND`），PPE 将源 MAC 改写成未认证的 `cpu` MAC，被上游交换机丢包导致 UU P2P 回退 relay、IPv6 下载卡死。
  - 附带误导：`airoha_ppe_debugfs.c` 直接把 IPv6 `l2->src_mac_hi` 格式化成 MAC 地址，导致 `smac_id=1` 显示为 `eth=00:01:00:00:00:00`，误导此前排查怀疑 `fw4.uc` 或 MAC 损坏。
- **缺陷 B（`airoha_ppe_init_upd_mem()` 只写 PPE1，完全漏掉 PPE2）**：
  - 上游驱动只写 `REG_UPDMEM_CTRL(0)` / `REG_UPDMEM_DATA(0)`（PPE1），从未初始化 `REG_UPDMEM_CTRL(1)`（PPE2）。
  - 在 XR1710G 实机用只读 `devmem` 直接证实：
    - PPE1：`0x1fb50f70 = 0x80000413`，`0x1fb50f74 = 0x00000058`（已写入 GDM 端口）
    - PPE2：`0x1fb51f70 = 0x80000000`，`0x1fb51f74 = 0x00000000`（全零未初始化）
  - 10G 口 `wan`（GDM2）入口绑定在 **PPE2**（`GDM_FWD_CFG(2) = 0x07F18888`），只要 IPv6 流从 10G `wan` 口进入（无论是作 WAN 还是加入 `br-lan` 接 PC），PPE2 查表得到全零源 MAC `00:00:00:00:00:00`。

### 2. `mwan3` 单线多拨 / 端口角色互换时偶发不触发硬件或软件卸载的三处缺陷

- **缺陷 C（FE My-MAC 范围寄存器漏掉 DSA 口、macvlan 与桥接上层设备）**：
  - `airoha_eth.c` 的 `airoha_set_macaddr()` 只扫描 GDM 本体的 MAC 写入 `REG_FE_{LAN,WAN}_MAC_{H,LMIN,LMAX}`。
  - 实机 `devmem` 证实：`REG_FE_WAN_MAC = [d74203..d74203]`，`REG_FE_LAN_MAC = [d74204..d74208]`，而 `lan3`（`:09`）、`lan4`（`:0a`）、`wan1`（`:0b`）、`wan2`（`:0c`）以及当 `wan` 加入 `br-lan` 时 `br-lan` 取到的 `:03` 均落在 LAN 范围之外，影响 FE 的 L3 路由 vs L2 桥接分类。
- **缺陷 D（`macvlan` 缺少 `.ndo_fill_forward_path`）**：
  - 回退 `72ab169605` 后，`dev_fill_forward_path()` 停在 macvlan，`airoha_ppe_foe_entry_prepare()` 校验 `airoha_is_valid_gdm_dev()` 直接以 `-EINVAL` 静默拒绝（`ppe/summary` 的 12 项 drop 计数全为 0）。
- **缺陷 E（`firewall4` 的 `fw4.uc` 解析逻辑不完备且漏掉软件回退路径）**：
  - 旧 `002-firewall4` 仅依赖 `ubus` 的 `devstatus[devname]?.type == 'macvlan'`，且未读 sysfs `uevent` 中的 `DEVTYPE`。
  - Linux 6.18 含上游补丁 `706-03-v7.2-netfilter-flowtable-bail-out-if-forward-path-cannot-b.patch`，连软件 flowtable 也会走 `dev_fill_forward_path()` + `nft_flowtable_find_dev(info.indev, ft)`；而 `fw4.uc` 的 `resolve_offload_devices()` 在 `flow_offloading_hw=0` 时直接填 `br-lan`/`wan2`，导致纯软件卸载也全部失败（`OFFLOAD=0`）。

---

## 二、修复补丁清单（已全部合入仓库并编译校验）

### A. 卸载与 Airoha PPE 补丁（4 个）

1. **`target/linux/airoha/patches-6.18/9999-17-net-macvlan-add-ndo-fill-forward-path.patch`**
   - 为 `drivers/net/macvlan.c` 实现 `macvlan_fill_forward_path()`：使用 `READ_ONCE(vlan->lowerdev)` 向下解析，在 `MACVLAN_MODE_BRIDGE` 下若目的 MAC 命中同口兄弟 macvlan（通过 `macvlan_hash_lookup` 校验）则返回 `-EOPNOTSUPP`，避免破坏口内软件互通。
2. **`target/linux/airoha/patches-6.18/9999-18-net-airoha-ppe-dynamic-ipv6-smac-table.patch`**
   - 在 `struct airoha_ppe` 维护 15 槽 `smac[0..14]` 表：槽 `1..4` 保留给 GDM 静态端口，槽 `5..14` 为引用计数动态槽（释放归零后软缓存，满槽时优先复用空槽/零引用槽，全满返回 `-EOPNOTSUPP` 退回软件路径，绝不发错源 MAC）。
   - `airoha_ppe_write_upd_mem()` 遍历 `0..eth->soc->num_ppe - 1` 同步写入 **PPE1 与 PPE2** 并轮询 `PPE_UPDMEM_ACK_MASK`；在 `airoha_ppe_hw_init()` 中于 NPU 初始化后重放全部有效 `smac[]`。
   - 覆盖 `airoha_ppe_flow_offload_replace()` 所有错误退出路径与 `airoha_ppe_foe_remove_flow()` 的动态槽引用释放，杜绝泄漏。
   - 修复 `airoha_ppe_debugfs.c`：IPv6 条目反查并显示真实源 MAC 与 `smac=<id>`，`ppe/config` 输出 `fe_wan_mac` / `fe_lan_mac` 范围及 `smac[i]` 表。
3. **`target/linux/airoha/patches-6.18/9999-19-net-airoha-include-upper-devs-in-fe-mac-range.patch`**
   - 抽出 `airoha_update_fe_mac_range()`，通过 `netdev_walk_all_upper_dev_rcu()` 遍历各 LAN/WAN GDM 口的全部传递上层设备（DSA 口、macvlan、bridge、VLAN），将同 3 字节 OUI 的上层 MAC 自动并入 `[LMIN, LMAX]`；若用户给上层口设了不同 OUI，仅 `netdev_warn_once` 不阻断接口启动。
   - 在 `airoha_probe()` 注册 `netdevice_notifier`（监听 `REGISTER`/`UNREGISTER`/`UP`/`CHANGEADDR`/`CHANGEUPPER`），在 `airoha_remove()` 首行反注册，无论如何互换 WAN/LAN 端口角色均自动生效。
4. **`package/network/config/firewall4/patches/002-firewall4-resolve-macvlan-to-lower-device.patch`**
   - 优先读取 `/sys/class/net/<dev>/uevent` 的 `DEVTYPE=`（确保 `dsa` 与 `wlan` 绝不递归进 conduit `cpu`），对 `vlan`/`bridge`/`macvlan` 及无 `device` 软链的叠层虚拟口递归 `lower_*`（非 bridge 且无 `lower_*` 时保留自身，如 `pppoe-wan`）。
   - `resolve_offload_devices()` 的软件回退路径同样调用 `resolve_lower_devices()`，修复 6.18 下纯软件卸载失效。

### B. 上游原版切自编译对齐（2 个 PassWall 一代 feed 补丁 + `1710.config`）

5. **`patches/feeds/luci/applications/luci-app-passwall/100-passwall-direct-shunt-dns-and-white-set.patch`**
   - 针对 `luci-app-passwall` `26.11.23-r1` 的 `helper_dnsmasq.lua`：分流命中 `_direct` 时改走 `LOCAL_DNS` + `psw_white`/`psw_white6`。
6. **`patches/feeds/luci/applications/luci-app-passwall/101-passwall-dscp-26-bypass.patch`**
   - 针对 `luci-app-passwall` `26.11.23-r1` 的 `nftables.sh`：在 `PSW_MANGLE` 与 `PSW_NAT` 加入 `ip dscp 26 counter return comment "UU-DSCP-26"`。
7. **`1710.config` 对齐**：启用 `luci-app-passwall`（一代，仅勾选 `Xray`/`SmartDNS`/`V2ray_Geoview`/`V2ray_Geodata`/`Simple_Obfs`，关闭 `SingBox`/`Haproxy` 避免拉起 `libcronet`）+ `luci-i18n-passwall-zh-cn` + `bind-dig`，关闭 `luci-app-passwall2`。

---

## 三、已完成验证（编译期 + 单元测试）

- 4 个卸载/PPE 补丁全部 `--fuzz=0` 无偏移打入 Linux 6.18.60 与 `firewall4`，2 个 PassWall 补丁通过 `FEED_PATCHES_STRICT=1 scripts/apply-feed-patches.sh`。
- `fw4.uc` 通过 `ucode -c` 语法检查及 15 项拓扑单元测试（含 `br-lan`、DSA `lan4`、macvlan `wan1`/`wan2`、VLAN-on-macvlan `wan1.100`、`ubus` 缺失、空桥、`pppoe-wan`）。
- WSL 完整编出镜像（**未刷机**）：
  - 文件：`firmware-out/immortalwrt-naoki66-20261211-offload-pw1-airoha-an7581-gemtek_xr1710g-squashfs-sysupgrade.itb`（77 MB）
  - SHA256：`12837decbe827ecf628a2780d4e94cfc6766db67b0e028b7a349080de4135596`
  - 通过 `check-firmware-artifacts.sh`、`check-gemtek-profile-isolation.sh`、`libcronet=0` 校验；核对内核目标文件符号（`macvlan_fill_forward_path`、`airoha_ppe_smac_read`、`airoha_netdev_event`、`airoha_update_fe_mac_range`）与 rootfs 内 `fw4.uc` / `helper_dnsmasq.lua` / `nftables.sh` 均已生效。

---

## 四、后续刷机与实机验证清单（等用户指令后再执行）

1. **刷机前准备**（切勿跳过）：
   - 从 `192.168.50.1:/etc/sysupgrade.conf` 删掉 `/usr/share/passwall/helper_dnsmasq.lua` 与 `/usr/share/passwall/nftables.sh` 两行（防止旧版 `26.10.22` 覆盖新版 `26.11.23`）。
   - 上传镜像至 `/tmp/`，核对 SHA256 后执行 `sysupgrade /tmp/immortalwrt-naoki66-20261211-offload-pw1-airoha-an7581-gemtek_xr1710g-squashfs-sysupgrade.itb`（**不要加 `-c` 也不要加 `-n`**）。
2. **刷机后实机验证项**：
   - `cat /sys/kernel/debug/ppe/config`：核对 `fe_lan_mac` / `fe_wan_mac` 已覆盖 `:03`..`:0c`，且 `smac[1..4]` 与动态 `smac[5+]` 正常生成。
   - `devmem 0x1fb51f70`：确认 PPE2 `UPDMEM` 已写入非零数据。
   - 开启 `flow_offloading=1` + `flow_offloading_hw=1` 测 IPv6 下载与网易 UU 远程 P2P：核对 `/sys/kernel/debug/ppe/bind` 中 IPv6 条目显示真实出口 MAC（如 `wan2` 或 `lan4`）与 `smac=5+`，P2P 不回退 relay。
   - 验证 `mwan3` 多拨（含 `wan1`/`wan2` macvlan）双向流量均能进入 PPE `BND`。
   - 核对 `AdGuardHome` + `PassWall`（`26.11.23-r1`）DNS、分流与 `UU-DSCP-26` 规则正常生效。
