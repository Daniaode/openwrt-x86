# v21 发布说明

## 新增

### 带宽限速（luci-app-speedlimit）

菜单：**网络 → 带宽限速**

- 与 Turbo ACC 的 flow offload、BBR **同时开启仍然生效**（全部做在 tc 层）
- 主机列表：设备名 / IP / MAC / 在线状态 / 实时上下行 / 累计流量（B→GB 自适应）
- 单机限速：数值 + 单位（Kbps / Mbps / Gbps），留空或 0 表示不限
- 优先级：高 / 中 / 低；链路拥塞时高优先级先获得带宽
- 踢下线：按 IP + MAC 丢弃（含 DHCP），默认 30 分钟，可改时长、可恢复、重启后仍生效
- 黑名单：永久禁止该 IP + MAC 接入，可在黑名单页解除

实测（x86 / ESXi，flow offload 开启）：下行限 8 Mbit → 7.7 Mbps；上行限 2 Mbit → 1.9 Mbps；
两机同抢 10 Mbit 上行时高优先级 8.6 Mbps / 低优先级 3.0 Mbps。

依赖已编入镜像：`tc-full`、`kmod-sched-core`、`kmod-ifb`、`kmod-sched-cake`、`conntrack`。

## 变更

- 移除 `bandix-plus` / `luci-app-bandix-plus`（eBPF 流量监控，与限速功能重复）

## 升级须知

- **rootfs 分区从 2048 MiB 调整为 1900 MiB**，整镜像 1.92 GiB。这样 2 GiB 虚拟磁盘的旧机器可以直接升级，不需要扩容。
  （原来 2048 MiB rootfs + 64 MiB 内核 = 2.11 GiB，超过 2 GiB 磁盘，写入会被截断导致开不了机。）
- 已验证 **v20 → v21 无损升级**：配置保留、能启动、能登录、限速页面正常。
- 升级后 `luci-app-speedlimit` 自动安装并自启；`/etc/config/speedlimit` 为新文件，不覆盖已有配置。

## 修复

- **全新安装无法登录**：镜像里 root 密码是 MD5 哈希，本固件 libc 无法验证 `$1$`，已改为 SHA-512。
- **升级后无法登录**：`/etc/shadow` 在备份集中，升级会把旧 MD5 哈希还原。新增
  `/etc/uci-defaults/95-root-shadow-fix`，首启检测到 MD5 条目即替换为可验证的 SHA-512。
- **x86 内核缺 SCSI/ATA 驱动**：`KERNEL_PATCHVER=6.18` 但树中只有 `config-6.12`，
  内核基线配置未生效，导致 `VMWARE_PVSCSI`/`ATA`/`SCSI_MPT*` 缺失、ESXi 上找不到根分区。
  已补齐 `config-6.18`。
- **6.18 内核模块打包冲突**：`kmod-iptables` 与 `kmod-nf-ipt` 重复打包
  `ip_tables.ko`/`x_tables.ko`，导致镜像安装失败。已让 `nf-ipt` 不再重复认领。

## 已知限制

- 多 LAN 端口时下行总带宽按端口数均分；单 LAN 口为精确值。
- 同时启用 mwan3 时，其 mark 策略可能覆盖上行的分类标记，页面会给出提示。
- 树外内核模块（`nft_fullcone`、`cryptodev`、Realtek `r8125/r8126/r8168`）因 BTF 校验
  仍无法加载；fullcone 默认关闭，不影响限速功能。Realtek 驱动已从镜像移除（x86 虚拟化用不到）。
