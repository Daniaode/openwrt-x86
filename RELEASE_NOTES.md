# v25 发布说明

本版是一次**转发负载专项优化**，不是功能堆叠。目标只有一个：把大流量上传/下载时的
CPU 占用与进程开销压下来，同时不牺牲任何现有功能。

## 结论先行

| 指标 | v24 | v25 | 变化 |
|---|---|---|---|
| 空载 fork 速率 | 210~250 /s | **14 /s** | −94% |
| 空载 load average（1m） | 1.45 | **0.13** | −91% |
| `speedlimit` 单次 sync fork 次数 | 1373 | **36** | −97% |
| 内核 `modprobe` 调用 | 17~49 /s | **0 /s** | 归零 |
| 软件包总数 | 582 | **574** | −8 |
| 镜像体积（ext4-combined.img.gz） | 242,865,737 | **197,651,566** | −45.2 MB（−18.6%） |

> 说明：以上 fork 率与 load 为同一台 ESXi 虚拟机、同一空载条件下的实测值。
> 本版未在虚拟机内做大流量吞吐压测（VM 无 PPPoE 上行，无法复现真实出口），
> 转发开销的改善以 fork 率、load 与单次采样成本为指标。物理机升级后建议复测。

---

## 一、根因：三条独立的开销源

排查前先实测，没有凭猜测改配置。三条根因互不相关：

### 1. devcrypto 引擎 —— 每次 OpenSSL 初始化都 fork 一个注定失败的 modprobe

`libopenssl3` 编译时内建了 `devcrypto` 引擎。任何链接 libcrypto 的进程初始化时都会
打开 `/dev/crypto` 探测可用算法；内核没有对应模块，`request_module` 于是 fork 出
`modprobe`，找不到模块就退出。这个过程在**每一次** OpenSSL 初始化时重复。

实测数据：

- 一次 `openssl enc` 触发 **822 次 fork**
- 空载状态下 `modprobe` 被调用 **17~49 次/秒**（ftrace 计数）

这不是「偶尔探测」，是持续的进程风暴。

### 2. `speedlimit` 热路径 —— 逐主机、逐字段 fork

旧实现每轮 sync 对每台主机执行一串 `uci` / `ip` / `awk` / `grep` / `tc` 命令，
并用命令替换取返回值（每次替换再 fork 一个子 shell）。

实测：单次 `speedlimit sync` **1373 次 exec**（awk 444、tc 330、grep 184、uci 104…）。
默认 3 秒一轮 → 稳态 **210~250 fork/秒**。

### 3. 重复统计与冗余规则

- `wrtbwmon` 与 `nlbwmon` 同时挂 netfilter 记账，做同一件事；`wrtbwmon` 还被 procd
  respawn 出两个实例。
- `mwan3` 默认配置四个上行（wan/wan6/wanb/wanb6），在单条 PPPoE 上生成 **47 条 mangle 规则**。

---

## 二、改动

### 1. cryptodev 彻底移除（编译期固化）

移除的不是「运行时卸载」，是编译期不生成：

- `.config` 关闭 `CONFIG_OPENSSL_ENGINE_BUILTIN_DEVCRYPTO` 与
  `CONFIG_OPENSSL_ENGINE_BUILTIN_AFALG`
- 移除 `kmod-cryptodev` 包，`/etc/modules.d/50-cryptodev` 不再生成
- 设备上 `/dev/crypto` 不存在，`/etc/ssl/modules.cnf.d/devcrypto.cnf` 不存在

**对功能的影响**：已逐个核实，只影响「可选硬件加速」：

| 使用者 | 用途 | 移除后 |
|---|---|---|
| `haproxy` | 可选 `ssl-engine devcrypto` | 回落 AES-NI，无感知 |
| `uhttpd` | 可选引擎 | 同上 |
| `ttyd` | 可选引擎 | 同上 |
| `curl` | 可选引擎 | 同上 |

x86 平台有 AES-NI，`openssl speed -evp aes-256-cbc` 实测 **428~528 MB/s**，
devcrypto 在没有硬件加密卡的路由器上纯属净开销。移除后 HTTPS 出网正常
（`https://www.baidu.com` 200 / 0.136s，`https://github.com` 200 / 1.27s），
`haproxy` / `uhttpd` / `ttyd` 全部正常运行。

验证：15 秒 ftrace 窗口内 `modprobe` 计数 **0**，`module_request` 计数 **0**。

### 2. `speedlimit` 热路径重写

原则：**一个采样周期内只 fork 必要的进程**。

| 改动 | 旧 | 新 |
|---|---|---|
| 主机表生成 | 每主机多次 awk/grep/uci | 单个 `hosts.awk`，一次处理全部 |
| 流量统计 | 每主机一次 `iptables`/`ip` 采样 | 单个 `stats.awk`，读一次 `conn_map` |
| live JSON 输出 | 每主机多次命令替换拼串 | 单个 `live.awk`，直出临时文件后 `mv`（原子） |
| tc 规则下发 | 每主机一次 `tc class` + 一次 `tc filter`（失败逐条重试） | 生成 batch 文件，`tc -batch` 一次下发，失败才回退逐条 |
| 配置读取 | 每轮多次 `uci get` | `_prepare` 一次性解析并缓存 |
| 变更判定 | 4 次命令替换比对字符串 | 签名写入文件后 `cmp`，只比一次 |

新增 4 个 awk 引擎，随包安装到 `/usr/lib/speedlimit/`：
`hosts.awk`、`stats.awk`、`live.awk`、`tcgen.awk`。

**正确性保证**（不只是「跑起来没报错」）：

- `tc class show` / `tc filter show` 与旧实现**逐行比对一致**
- `live.json` 16/16 主机字段逐一比对一致
- 累计流量继续累加，**未清零**
- 时间规则仍生效：限 100 Mbit 时下行根类 120 Mbit（20% 余量），
  时段规则 30 Mbit → 实测类 36 Mbit
- 空主机表时 `tc.batch` 被截断为空，不会复用上一轮残留规则
  （这是重写过程中自己引入又自己修掉的 bug）

实测：单次 sync **1373 → 36 fork**，稳态 **240 → 14 fork/秒**。

### 3. 构建配置精简

**mwan3**：保留，但收敛到单链路。

新增 `/etc/uci-defaults/97-mwan3-single`（首次启动执行，可重复运行）：

- 只保留 `wan` 一个 interface、`wan_m1_w3` 一个 member
- 只保留 `default_rule_v4` / `default_rule_v6` 两条规则，都指向 `wan_only` 策略
- 删除 `wanb` / `wanb6` / `balance` 等多余链路与策略
- **服务默认 `disable`**（`/etc/init.d/mwan3 disable`）

实测：`iptables -t mangle -S | grep -c mwan3` = **0**；`uci get mwan3.wanb` 不存在。
需要多线时手动启用并重新配置即可，插件与 IPv6 补丁都还在。

**wrtbwmon 移除**（3 个包）：`wrtbwmon`、`luci-app-wrtbwmon`、`luci-i18n-wrtbwmon-zh-cn`。

与 `nlbwmon` 功能重复，且被 procd respawn 出双实例。
`luci-app-onliner` 对它的依赖是上游 Makefile 误写 —— 其 Lua 代码只读 ARP 表，
从未引用 wrtbwmon，因此在构建脚本里去掉该依赖，onliner 功能不受影响。

**x86 target 裁剪**（新增 `overrides/x86/Makefile`）：

| 移除项 | 理由 |
|---|---|
| `amd64-microcode` | 目标机器是 Intel，`intel-microcode` 保留即可 |
| `kmod-drm-amdgpu` + `amdgpu-firmware` | 无 AMD 显卡，路由不需要 GPU 驱动 |
| `kmod-drm-sched` | 上一条的连带依赖 |
| HDA / AC97 声卡栈、`kmod-usb-audio` | 无音频用途 |

> 声卡栈在 v24 的最终清单里本来就没有，这一条只影响构建树不再尝试编译它。

**包数量变化**（v24 → v25，净 −8）：

```
移除：amd64-microcode  amdgpu-firmware  kmod-cryptodev  kmod-drm-amdgpu
      kmod-drm-sched  wrtbwmon  luci-app-wrtbwmon  luci-i18n-wrtbwmon-zh-cn
新增：无
```

### 4. AdGuardHome 四项修复 + 版本对齐

**修复**（对应此前实际踩到的问题）：

| 问题 | 修复 |
|---|---|
| `tcp_server` 硬编码，TCP 查询不生效 | 改为从 uci 读，缺省 1 |
| 重定向规则误加到非 LAN 接口，WAN 侧暴露 53 | `lan_devs()` 只取 firewall 的 lan zone 成员 |
| 清理规则时误删无关规则 | `flush_rules()` 只按 dport 53 + 本服务自身端口清理 |
| 未监听 IPv6，AAAA 查询失败 | `93-adguardhome-unify` 设 `bind_hosts: ["::"]`、`tcp_server=1`、加 `Block-ADG-WAN` |

**版本对齐**：包版本由 `0.107.79-1` 改为官方 **`1.0.1-1`** 静态二进制。

此前包里写的版本号与实际二进制不一致：`opkg list-installed` 报 0.107.79，
而 `/usr/bin/AdGuardHome` 实际是 v1.0.1。后果是任何 `opkg upgrade` 都会
「升级」回 0.107.79 的二进制 —— 而它读不了 schema 35 的配置，服务直接起不来。
本版包版本与二进制版本一致，不会再被降级。

**验证**：

- v4/v6 × UDP/TCP 四条 DNS 重定向规则全部存在并生效
- `:::5553` 双栈监听（TCP + UDP）
- `Block-ADG-WAN` 规则在，WAN 侧 53/3000/5553 不可达
- `ad.doubleclick.net` 在 IPv4 与 IPv6 下均返回 `0.0.0.0`（广告域名拦截生效）
- `www.qq.com` 正常解析（未误杀）
- 配置文件 `schema_version: 35`，二进制 `--check-config` 通过

---

## 三、验证记录

升级方式：ESXi 虚拟机 `lede-openwrt`，`sysupgrade`（**保留配置，未加 `-n`**），
BIOS 启动（非 EFI，用 `ext4-combined.img.gz`）。

自动化验证脚本 `tools/verify-v24.sh`，本版新增第 8 阶段「转发负载」：

| 阶段 | 内容 | 结果 |
|---|---|---|
| 1 | 启动 / LuCI / rpcd / network / uhttpd | 6 / 6 |
| 3 | 限速：根类余量、时段规则 | 4 / 4 |
| 5 | 回归：mwan3 补丁、Turbo ACC、vmware-tools、linkmon、logbox、uci | 9 / 9 |
| 7 | ADG 重定向：四条规则、双栈、WAN 封锁 | 9 / 9 |
| 8 | 转发负载：cryptodev、fork 率、speedlimit、mwan3、wrtbwmon、ADG 版本、出网 | 27 / 27 |
| | **合计** | **55 / 55，0 失败** |

第 8 阶段逐项结果：

```
PASS  cryptodev 未加载
PASS  /dev/crypto 不存在
PASS  无 cryptodev 自启项
PASS  devcrypto 引擎配置不存在
PASS  fork 率 14/s (<30)
PASS  10s 内 crypto module_request 0
PASS  speedlimit 已启用
PASS  speedlimit 默认 3s
PASS  awk 引擎已安装
PASS  tc 批量文件已生成
PASS  live.json 合法
PASS  单次 sync fork 36 (<=70，旧版 1373)
PASS  wrtbwmon 未安装
PASS  wrtbwmon 菜单已移除
PASS  mwan3 未启用
PASS  mwan3 无 mangle 规则
PASS  mwan3 配置为单链路
PASS  mwan3 无 wanb
PASS  adguardhome 包为 1.0.1
PASS  ADG 二进制为 1.0.1
PASS  yaml schema 35
PASS  保留 yaml 的 keep.d 在
PASS  https 出网正常
PASS  haproxy 在跑
PASS  uhttpd 在跑
PASS  ttyd 在跑
```

升级后 `DISTRIB_REVISION='R26.12.5'`，`uname -r` = `6.18.58`，
配置全部保留（LAN 地址、DHCP、限速配置、ADG 配置均在）。

---

## 四、构建期修掉的问题

记在这里，因为下次构建还会遇到：

1. **`adguardhome` 包构建失败**：`install: omitting directory`。
   官方发布包内层是 `./AdGuardHome/AdGuardHome`，`--strip-components=1` 只剥掉 `./`，
   解出来的仍是目录。改为按原结构解压 + 安装内层路径。
2. **`conffiles` 声明了从未安装的文件**：`/etc/adguardhome/adguardhome.yaml`，
   ipkg 每次装包都报警。去掉该条，只保留 `/etc/config/adguardhome`。
3. **`package/install` 静默失败（Error 255）**：真因是文件冲突 ——
   `base-files` 与 `luci-app-taskplan` 同时提供 `/lib/upgrade/keep.d/taskplan`。
   去掉 `base-files` 里那份（该文件归属 taskplan 包）。
4. **构建树与仓库不同步**：有 6 个 `uci-defaults` 只存在于构建树，仓库里没有。
   新增 `tools/sync-to-build.sh` / `tools/install-packages.sh`，仓库成为唯一源，
   不再手工拷贝。
5. **同步触发整颗内核重编**：`cp -f` 刷新 `target/linux/x86/Makefile` 的 mtime，
   每次同步都重编内核（一次约 20 分钟）。改为内容相同就不落盘。
6. **`build.sh` 的 `run_phase` 把目标名 shift 掉了**：`run_phase download` 实际执行
   默认目标 `world`，download 阶段变成一次全量构建，失败后还要串行 `-j1 V=s` 重试。
   属构建脚本缺陷，本版未改，建议单独修。

---

## 五、升级须知

- **配置保留**：`sysupgrade` 默认保留 `/etc/config/*`。ADG 的 `/etc/AdGuardHome.yaml`
  通过 keep.d 保留，升级后不需要重配。
- **mwan3 会被重置为单链路**：`97-mwan3-single` 在升级后的首次启动执行，
  把 `/etc/config/mwan3` 覆盖为单链路并停用服务。**如果你在用多线多拨，升级后需要重新配置并启用**。
  不想要这个行为的话，删掉 `/etc/uci-defaults/97-mwan3-single` 再升级。
- **wrtbwmon 被移除**：`/etc/config/wrtbwmon` 等残留文件不会自动删除，
  但菜单项与进程都没了。流量统计请用 `nlbwmon`。
- **ADG 包版本变化**：`0.107.79-1` → `1.0.1-1`。已装过旧版的机器升级后
  `opkg list-installed adguardhome` 应显示 `1.0.1-1`；若仍是旧值，
  执行 `opkg install --force-reinstall adguardhome`。
- **引导方式**：BIOS 用 `ext4-combined.img.gz`，EFI 用 `ext4-combined-efi.img.gz`。
  两者不能混用。
- **root 密码**：默认 `root` / `password`，**首次登录后立即修改**。

---

## 六、已知未做

如实列出，避免误以为已覆盖：

- **物理机大流量吞吐未实测**。VM 内没有 PPPoE 上行，无法复现真实出口的
  上传/下载满载场景。fork 率与 load 的改善是确定性的，但「满载时 CPU 百分比」
  需要你在物理路由 192.168.8.1 上升级后自行观测。
- **`wechatpush`（每小时 sleep 3600）、`online-update`（60s）、
  `luci-client-history`（10s）、`fakehttp-scheduled-restart`（每小时 cron）**
  这几条定时任务的轮询频率未动。它们不是本版的重点，但仍是常驻开销。
- **`/usr/share/AdGuardHome/firewall.start` 仍用旧的相对路径写法**。
  目前不影响运行，属于遗留清理项。
