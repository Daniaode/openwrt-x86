# v22 发布说明

## 修复

### 在线更新反复提示同一版本

现象：更新到 v21 后，在线更新仍提示「有新固件 v21-r8202」，概览页显示的却已是 v21。

原因：`/etc/online-update-current`（记录"当前已装版本"）是镜像内建的静态文件，v21 镜像里烧的还是 `v20-20261103`；
首次启动脚本只在文件**缺失**时才写入，于是升级后永远停留在旧值。

修复：

- 首次启动脚本改为「**镜像标签优先**」——只要 `/etc/openwrt_release_baked` 里的 `DISTRIB_RELEASE_TAG`
  与记录文件不一致，就覆盖为镜像标签（它才代表当前真正运行的系统）。
- 新增 `/etc/openwrt_release_baked`，随每次构建写入本次发布标签。

## 新增

### 带宽限速支持 IPv6

- 同一主机的 IPv4 与 IPv6 共用一条限速策略（HTB 类 + 优先级）
- 下行按目的地址、上行按源地址分类；自动采集该 MAC 的**全部全球 IPv6**
  （忽略 `fe80::` 链路本地），挨个建过滤器
- 实测：限 8 Mbit，IPv6 下行 **7.6 Mbps**

### 主机名显示与修改

- 列表直接显示主机名（优先取 `/etc/config/speedlimit` 里的名称，其次 DHCP 租约，最后回落 IP）
- 每行新增「改名」按钮：改完同时写入 **DHCP 静态租约**（`/etc/config/dhcp`），
  设备列表与 DNS 都能按新名字识别，重启后仍生效

### MultiWAN（mwan3）自动化

新增 `/etc/uci-defaults/91-mwan3-autoconf`，首次启动执行、可重复运行：

1. **跟踪目标换国内地址**：IPv4 `223.5.5.5 / 223.6.6.6 / 119.29.29.29 / 182.254.116.116`；
   IPv6 `2400:3200::1 / 2400:3200:baba::1 / 2402:4e00:: / 240e:4c:4008::1`
2. **自动识别 WAN 接口**：扫描 netifd 里 `proto` 为 `dhcp/pppoe/static/dhcpv6` 且不在 br-lan 的接口，
   自动补 `mwan3 interface` 与 `member`
3. **兜底策略**：所有策略 `last_resort=default`；新增 `fallback` 策略与一条
   `dest_ip 0.0.0.0/0 → fallback` 的兜底规则。这样跟踪全部失败时流量回落到主路由表，
   不会再出现「mwan3 判定 offline → 整条 WAN 被 ip rule 黑洞」

## 验证记录

| 项目 | 结果 |
|---|---|
| 限速 + Flow offloading + Fullcone NAT + RENO | 下行限 8 Mbit → 7.7 Mbps；上行限 2 Mbit → 1.9 Mbps |
| IPv6 限速 | 限 8 Mbit → 7.6 Mbps，类计数 overlimits 2730 |
| 主机改名 | uci 名称、DHCP 静态租约、live JSON 三处一致 |
| mwan3 自动化 | 跟踪目标、last_resort、兜底规则、连通性均正常 |

## 升级须知

- rootfs 分区维持 1900 MiB（镜像 1.92 GiB），2 GiB 磁盘可直接升级
- 升级后 `luci-app-speedlimit` 自动更新；`/etc/config/speedlimit` 保留
- 升级会保留 `/etc/online-update-current` 的旧值，但新的首启脚本会用镜像标签覆盖它，
  所以本版之后不会再出现「更新完还提示同一版本」
