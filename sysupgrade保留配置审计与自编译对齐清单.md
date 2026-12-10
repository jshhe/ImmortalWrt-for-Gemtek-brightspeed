# 192.168.50.1（XR1710G）sysupgrade 保留配置审计与自编译对齐清单

> **2026-12-11 对齐进度更新**：
> - ✅ 两处 PassWall 一代（`26.11.23-r1`）编译期补丁已落地至 `patches/feeds/luci/applications/luci-app-passwall/`（`100-passwall-direct-shunt-dns-and-white-set.patch` 与 `101-passwall-dscp-26-bypass.patch`），并通过 `apply-feed-patches.sh` 严格校验与 rootfs 验证。
> - ✅ `1710.config` 与 WSL `.config` 已切换为 `luci-app-passwall`（一代）+ `luci-i18n-passwall-zh-cn` + `bind-dig`（移除 `passwall2`，确认 `libcronet=0`），已与 4 个卸载/PPE 根因补丁一同编出完整固件 `firmware-out/immortalwrt-naoki66-20261211-offload-pw1-airoha-an7581-gemtek_xr1710g-squashfs-sysupgrade.itb`（**尚未刷机，待用户指令**）。
> - ⏳ **刷机前最后一步（尚未执行）**：收到用户刷机指令后、执行 `sysupgrade` 前，需从 `192.168.50.1:/etc/sysupgrade.conf` 删掉 `/usr/share/passwall/helper_dnsmasq.lua` 与 `/usr/share/passwall/nftables.sh` 两行，避免旧版 `26.10.22` 文件覆盖新固件自带的 `26.11.23` 已补丁版本。

> **审计时间**：2026-12-11
> **目标设备**：`192.168.50.1`（Gemtek XR1710G，现网 `ImmortalWrt naoki66 XR1710G 20261203-68b411b4`，Linux 6.18.60，`rootfs_data` = `/dev/ubi0_4` 326 MB）
> **用途**：供主线程 Agent 在准备自编译固件与执行保留配置 `sysupgrade` 时直接对齐配置、补丁与刷机参数。

---

## 一、已在路由器上完成的改动

已更新 `192.168.50.1:/etc/sysupgrade.conf`（原文件备份见 `.tmp/sysupgrade.conf.bak_20261211`，新文件备份见 `.tmp/sysupgrade.conf.new`），补入 `/usr/share/v2ray/` 和 `/usr/share/passwall/rules/`：

```text
## This file contains files and directories that should
## be preserved during an upgrade.

# /etc/example.conf
# /etc/openvpn/
/etc/crontabs/
/etc/config/wireless
/etc/hotplug.d/iface/95-v6-passthrough
/etc/hotplug.d/iface/99-lan-mgmt-rebind
/usr/share/passwall/helper_dnsmasq.lua
/usr/share/passwall/nftables.sh
/usr/share/v2ray/
/usr/share/passwall/rules/
```

**实测校验**：
- 权限 `644`，UTF-8 无 BOM / LF 换行。
- `sysupgrade -l` 清单由 101 项增至 **118 项**。
- 全部 117 个常规文件（不含 `naoki66-proxy.tar`）`tar -czf` 实测仅 **7.73 MB**（`8,101,521` 字节）；`/lib/upgrade/nand.sh` 的 `nand_restore_config()` 将备份写入 326 MB 的 `rootfs_data` UBIFS 卷，`/tmp` 剩余 877 MB，容量完全充裕。

---

## 二、全盘 `/overlay/upper` 与 `apk audit --system` 审计结论

### 1. 已自动保留（无需再加）
- `/etc/config/*`（`network`、`wireless`、`dhcp`、`firewall`、`passwall`、`adguardhome`、`smartdns`、`fan`、`system`、`dropbear`、`ac` 等）← `keep.d/base-files`
- `/etc/nftables.d/`（含 `90-adguard-dns-hijack.nft`）← `keep.d/firewall4`
- `/etc/adguardhome/adguardhome.yaml`（上游 `127.0.0.1:5354`、5 条过滤列表、小红书放行 `user_rules`）← `keep.d/adguardhome`
- `/etc/passwall/rules/`（自定义 `direct_host`（含 `speedtest.im` + v2rayN 白名单）、`direct_ip`、`proxy_host`、`proxy_ip` 等）← `keep.d/luci-app-passwall`
- `/etc/crontabs/root`（周日 4 点自动更新 PassWall 规则）← `keep.d/busybox`
- `/etc/dropbear/dropbear_*_host_key`、`14-vlan-offload.conf`、禁用服务状态（`ac-agent`、`haproxy`、`igmpproxy`、`watchcat`，由 `sysupgrade` 自动生成 `/etc/uci-defaults/10_disable_services`）

### 2. 已补入 `/etc/sysupgrade.conf` 的关键项
- `/etc/hotplug.d/iface/95-v6-passthrough`（校园网 `/128` 路由、NDP 代理与防火墙同步）
- `/etc/hotplug.d/iface/99-lan-mgmt-rebind`（`br-lan` ifindex 变化后重启 `dropbear`/`ttyd`）
- `/usr/share/v2ray/`（27.1 MB：Loyalsoldier 版 `geoip.dat` 16.0 MB + `geosite.dat` 11.2 MB；避免刷机后退回 ROM 的 2.4 MB v2fly 版导致分流分类缺失或开机无法无代理重下；`/usr/share/xray/*.dat` 软链自动跟随）
- `/usr/share/passwall/rules/`（1.6 MB：已更新的 `chnlist`、`chnroute`、`chnroute6`、`chnroute*.nft`、`gfwlist`）
- `/usr/share/passwall/helper_dnsmasq.lua` 与 `/usr/share/passwall/nftables.sh`（**暂留，强烈建议改做编译期 patch 后从 `sysupgrade.conf` 移除**，见第四节）

### 3. 已确认无需保留的目录/文件
- `/var/lib/adguardhome`（25 MB，含 `querylog.json`、`stats.db`、`filters/`）：`/var -> tmp` 本身就是内存盘，重启即清空并自动重下规则。
- `/usr/bin/data/sessions.db`（16 KB，Dec 6 07:07）：早期残留文件，现网 AdGuardHome 实际使用 `--work-dir /var/lib/adguardhome`。
- `/etc/smartdns/`（均为 ROM 原版未改）、`/etc/rc.local`（默认空文件）、`/root/.wget-hsts`、`/naoki66-overview.sweep`、`/etc/naoki66-ota-last-check.json`、`/etc/ac/agent.lock`。

---

## 三、现网 Overlay 软件包 vs 编译树（`1710.config` / WSL）对齐检查

### 1. 现网 `192.168.50.1` 相比 ROM 后装的包（`sysupgrade` 不会自动保留）
对比 `/etc/apk/world` 与 `/rom/etc/apk/world`：
- **手动安装的 6 个顶层包**：
  - `adguardhome`（`0.107.79-r1`）
  - `luci-app-adguardhome`
  - `luci-i18n-adguardhome-zh-cn`
  - `luci-app-passwall`（**一代**，`26.10.22-r1`）
  - `xray-core`（`26.9.9-r1`）
  - `bind-dig`
- **连带依赖共 22 个 overlay 包**：另含 `chinadns-ng`（`2025.08.09-r1`）、`geoview`（`0.2.8-r1`）、`sing-box`（`1.14.3-r1`）、`dns2socks`、`ipt2socks`、`microsocks`、`tcping`、`lyaml`、`haproxy`、`shadowsocks-rust-sslocal`、`shadowsocks-rust-ssserver`、`simple-obfs-client`、`v2ray-plugin`、`libcronet`、`bind-libs`、`liburcu`。
- **已从现网卸载的 ROM 包**：`luci-app-openclash`（`honk` 已停用）。
- 注：固件自带的 `/usr/libexec/naoki66-proxy-preserve` 硬编码只保留 `honk` 和 `luci-app-openclash`，**不保 AdGuardHome 与 PassWall**。

### 2. DNS 断网依赖约束（自编译固件必须内置 `adguardhome`）
现网 DNS 链路强依赖 `adguardhome` 存在：
- `/etc/config/dhcp`：`dnsmasq` 监听 `port='5354'` 且 `localuse='1'`，将 `/etc/resolv.conf` 指向 `127.0.0.1`（53 端口）；
- `/etc/nftables.d/90-adguard-dns-hijack.nft`：将 LAN 口所有 TCP/UDP 53 端口流量强制重定向到本机 `:53`；
- `AdGuardHome` 监听 `0.0.0.0:53` 与 `[::]:53`，上游指向 `127.0.0.1:5354` → PassWall `chinadns-ng` → `smartdns`（`127.0.0.1:5336`）/ Xray DoH。

只要新固件 ROM 内置了 `adguardhome`（+ `luci-app-adguardhome`），配合已保留的 `/etc/adguardhome/adguardhome.yaml` 即可开机直接恢复 DNS，无断网风险。

### 3. 工作区 `1710.config` 与 WSL `/home/builder/immortalwrt/.config` 现状差异
经核对，当前本地 `1710.config` 与 WSL `.config` 的包选择如下：
- **已包含**：`adguardhome`、`luci-app-adguardhome`、`luci-i18n-adguardhome-zh-cn`、`xray-core`、`chinadns-ng`、`geoview`、`smartdns`、`smartdns-ui`、`dns2socks`、`ipt2socks`、`microsocks`、`simple-obfs-client`、`tcping`、`lyaml`。
- **关键不一致**：目前勾选的是 **`CONFIG_PACKAGE_luci-app-passwall2=y`**，而 **`# CONFIG_PACKAGE_luci-app-passwall is not set`**！
  - 现网跑的是一代 **`luci-app-passwall`**（`/etc/config/passwall` + `/etc/passwall/rules/`），与 PassWall2 配置**不互通**。
  - 另现网装了 `bind-dig`（`1710.config` 未选）；`sing-box`/`haproxy`/`shadowsocks-rust-*`/`v2ray-plugin` 现网虽因依赖装上了，但实际主节点仅运行 `xray` + `chinadns-ng`（`haproxy` 已禁用），按需决定是否编入。

---

## 四、给主线程 Agent 的核心待办：PassWall 两处手改补丁应迁为编译期 feed patch

### 1. 版本冲突实测
- 路由器现网 `luci-app-passwall`：`26.10.22-r1`
- WSL `/home/builder/immortalwrt/feeds/luci/applications/luci-app-passwall`：**`26.11.23-r1`**

`26.11.23` 上游对 `nftables.sh` 做了多处更新（新增 `TPROXY6`、设置 `net.ipv4.conf.*.src_valid_mark=0`、移除 nft set `auto-merge` 等）。如果新固件编入 `26.11.23` 但 `/etc/sysupgrade.conf` 仍保留 `26.10.22` 的 `nftables.sh` 和 `helper_dnsmasq.lua`，**首次开机还原 `sysupgrade.tgz` 到 `/overlay` 会用旧版 `26.10.22` 文件静默覆盖新版 `26.11.23`**。

同时已核对 `26.11.23` 源码，现网的**两处补丁在上游均仍未合入**，需要做成编译期 patch（放进 `patches/feeds/luci/applications/luci-app-passwall/`）：

### 2. 补丁 1：`root/usr/share/passwall/helper_dnsmasq.lua`（`26.11.23` 第 667–678 行）
修复分流规则命中 `_direct` 时仍被错误指派到 `TUN_DNS` 与 `psw_shunt` 的问题，改为走 `LOCAL_DNS` + `psw_white`/`psw_white6`：

```diff
-					fwd_dns = TUN_DNS
-
-					local sets = {
-						setflag_4 .. "psw_shunt",
-						setflag_6 .. "psw_shunt6"
-					}
-					if FLAG ~= "default" then
+					local sets
+					if _node_id == "_direct" then
+						fwd_dns = LOCAL_DNS
 						sets = {
-							setflag_4 .. "psw_" .. FLAG .. "_shunt",
-							setflag_6 .. "psw_" .. FLAG .. "_shunt6"
+							setflag_4 .. "psw_white",
+							setflag_6 .. "psw_white6"
 						}
+					else
+						fwd_dns = TUN_DNS
+						sets = {
+							setflag_4 .. "psw_shunt",
+							setflag_6 .. "psw_shunt6"
+						}
+						if FLAG ~= "default" then
+							sets = {
+								setflag_4 .. "psw_" .. FLAG .. "_shunt",
+								setflag_6 .. "psw_" .. FLAG .. "_shunt6"
+							}
+						end
 					end
```

### 3. 补丁 2：`root/usr/share/passwall/nftables.sh`（`26.11.23` 第 1169–1171 行、第 1191–1193 行）
在 `PSW_MANGLE` 和 `PSW_NAT` 链中放行 DSCP 26（AF31，用于网易 UU / 远控直连绕过）：

```diff
 	nft "add rule $NFTABLE_NAME PSW_MANGLE ip daddr @$NFTSET_LAN counter return"
 	nft "add rule $NFTABLE_NAME PSW_MANGLE ip daddr @$NFTSET_VPS counter return"
+	nft "add rule $NFTABLE_NAME PSW_MANGLE ip dscp 26 counter return comment \"UU-DSCP-26\""
 	nft "add rule $NFTABLE_NAME PSW_MANGLE ct direction reply counter return"
```

```diff
 		nft "add rule $NFTABLE_NAME PSW_NAT ip daddr @$NFTSET_LAN counter return"
 		nft "add rule $NFTABLE_NAME PSW_NAT ip daddr @$NFTSET_VPS counter return"
+		nft "add rule $NFTABLE_NAME PSW_NAT ip dscp 26 counter return comment \"UU-DSCP-26\""
 		nft "add rule $NFTABLE_NAME dstnat ip protocol tcp counter jump PSW_NAT"
```

（参考本地既有脚本：`.tmp/audit_20261206/remediation/deploy_xr/patch_nft_dscp.py` 与 `.tmp/audit_20261206/remediation/deploy_xr/helper_dnsmasq.lua`）

### 4. 编译期补丁落地后的收尾动作
当确认新编译镜像已自带上述两处补丁且包含 `luci-app-passwall`（一代）后，**刷机前**再从 `192.168.50.1:/etc/sysupgrade.conf` 删掉以下两行：
```text
/usr/share/passwall/helper_dnsmasq.lua
/usr/share/passwall/nftables.sh
```

---

## 五、刷机参数防坑（千万不要加 `-c`）

实测路由器上的 `/sbin/sysupgrade`（第 45、251–259 行）：
- **默认保留配置**（`sysupgrade <镜像.itb>` 或 LuCI 勾选「保留配置」）：`SAVE_CONFIG=1, SAVE_OVERLAY=0` → 调用 `build_list_of_backup_config_files`，完整读取 `/etc/sysupgrade.conf`（包含 `/usr/share/v2ray/`、`/usr/share/passwall/rules/` 等非 `/etc` 路径）+ `/lib/upgrade/keep.d/*` + 变更过的 conffiles。
- **加 `-c`（`sysupgrade -c <镜像.itb>`）**：设 `SAVE_OVERLAY=1 SAVE_OVERLAY_PATH=/etc` → 替换为 `build_list_of_backup_overlay_files`，**只扫描 `/overlay/upper/etc`，会直接无视 `/etc/sysupgrade.conf` 中所有 `/etc` 之外的路径**，并且会把 `/overlay/upper/etc/init.d/*`、`/etc/rc.d/*` 强行带进新固件。

因此刷机时务必使用：
```sh
sysupgrade /tmp/<自编译镜像-sysupgrade.itb>
```
（不加 `-c`，不加 `-n`；或直接在 LuCI 勾选「保留配置」刷写）。
