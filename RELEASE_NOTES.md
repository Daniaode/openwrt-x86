# v29 发布说明

本版只处理一件事：**IPv6 地址反复变动**。它在我们自己网关上暴露，查下来是两处独立缺陷叠加。

## 一、PPPoE 上跑了两个 DHCPv6 客户端

`wan=pppoe` 且 `wan.ipv6=auto` 时，`ppp6-up` 会自动注册一个 dhcpv6 客户端 `wan_6`；
如果 `wan6` 也绑在 `@wan` 上，同一个 PPP 会话里就有两个 `odhcp6c` 在请求 IA_PD：

```
pid=24839  odhcp6c ... -P0 -t120 pppoe-wan      ← wan_6（自动）
pid=24919  odhcp6c ... -P0 -k -t120 pppoe-wan   ← wan6（手动）
```

运营商各回一个前缀，LAN 就同时挂两个 /62，旧的那个变成 deprecated：

```
2408:823c:2e12:904::1/62   dynamic
2408:823c:2e12:6c04::1/62  deprecated
```

默认路由是源限定的（`default from <prefix>`），拿旧前缀作源的连接直接 `Network unreachable`。

修法：新增 `98-wan6-dedup`（base-files uci-defaults）。pppoe + `wan6` 为 dhcpv6 且未禁用时，
把 `wan.ipv6` 置 0，只留 `wan6` —— mwan3、防火墙 zone、passwall 都按这个名字引用它。
装机执行一次，升级后也会再执行一次，老配置里的重复客户端会在下次升级开机时被清掉。

## 二、linkmon 的 IPv6 自愈把自己拨进了死循环

`linkmon.sh` 对 PPPoE 的 IPv6 修复是 `ifdown wan; ifup wan`，整条会话重拨，必然换一个 PD。
而重拨后 IPv6 要 30~180 秒才起来，原来的判定是「1 次探测失败 + 60 秒宽限」：

```
07:25:25 ipv6 unreachable
07:26:41 reconnecting PPPoE wan
07:27:15 reconnecting PPPoE wan
07:29:49 reconnecting PPPoE wan
```

四分钟三次重拨，三次换前缀。这才是「地址一直变」的直接原因。

改法：

- 连续 2 次探测失败才动手（单次失败可能只是前缀正在切换）
- 每次动作后 180 秒静默期，不在链路还没起来时下结论
- 两次动作至少间隔 300 秒
- **PPPoE 每次故障只重拨一次**：第二次重拨落在同一个运营商状态里，代价只是再换一个前缀
- IPv4 也断了的时候不碰 IPv6，交给链路恢复流程，避免双重拨号

> 该包当前不在镜像内（上一轮空载优化已移除 `luci-app-linkmon`），新装的机器不会有这个循环；
> 修复留在仓库，供将来重新启用时使用。

## 三、验收

镜像：`openwrt-x86-64-generic-ext4-combined.img.gz`
sha256 `332296894915473be8b121d0c1cd51528bc80ee7a8b68c6fc7289fd4481fffd0`

| 阶段 | 结果 |
|---|---|
| v29 专项（去重脚本桩测试 + 运行态） | 7 PASS / 0 FAIL |
| v28 回归（在线更新 / 恢复出厂 / VMware 工具） | 24 / 0 |
| 多链路回归（pkg / svc / web / policy / balance / dial） | 45 / 0（netns 20、多拨结构 59） |
| 浏览器（headless Chrome，登录 + 逐页） | 45 / 0 |

去重脚本在测试机上走不到 pppoe 分支（那台 WAN 是 DHCP），所以用桩 `uci` 跑脚本本体：

- pppoe + wan6(dhcpv6) + `ipv6=auto` → 下发 `network.wan.ipv6=0`
- 非 pppoe → 一个 set 都不发
- wan6 已禁用 → 不动
- 已经是 0 → 幂等，不重复写

真实 PPPoE 线路上的实测：`odhcp6c` 2 → 1，`wan6` 拿到地址与 `2408:823c:2e12:904::/62`，
deprecated 地址消失；之后 20 分钟 40 个采样点，前缀未变。

## 四、v28 的内容（本版同样包含）

- **恢复出厂设置**：上游判据在 ext4 上恒为假，按钮从未渲染；现由 `factory-reset` + 配置快照实现
- **在线更新**：补回可执行位与 menu/ACL 注册，守卫挪到 `install-packages.sh`
- **open-vm-tools 13.1.10**：升级不降 CPU，改为只在真 VMware guest 上启用

## 已知边界

- `wan.ipv6=0` 依赖 pppd 自身默认协商 IPv6CP；若某条线路的 pppd 未编 IPv6 支持，需把该项改回 `auto`。
- LAN 后面那台路由器申请的 /63 路由在换前缀时会残留，重启清空；前缀稳定后不再增长。
