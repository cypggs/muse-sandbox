# 网络取证清单（network-inventory）

- 采集时间：2026-12-06 约 21:53 CST
- 采集方式：全程只读命令（`ip`、`ss`、`cat`、`env`、`find`、`ls`、一次经代理的公共回显自查）
- 证据编号：E301 起
- 置信度标注：= 本次命令直接观察；= 多项证据交叉支持；= 本视角不可见
- 排除项：pi agent、multica daemon 按任务要求完全排除，不分析、不归因（见 E324）
- 重要视角说明（先读）：本次 exec 运行在一个 **privsep worker 的独立 PID/网络命名空间**内（E305），它与用户交互会话（用户级服务、livesync 等进程所在的主 runtime cell）**不是同一个命名空间**。因此「本命名空间内观察到的网络状态」与「主 cell 的网络状态」必须分开陈述：前者是直接证据，后者凡涉及不可见部分均标注为推断或未知。

---

## 1. 接口、地址与命名空间形态

### E301 本命名空间接口构成
`ip addr` / `ip -d link` 仅见两个接口：
- `lo`：127.0.0.1/8、::1/128
- `host0@if3`：类型 **veth**，MAC `72:dc:7c:34:2f:fd`，`link-netnsid 0`（对端在宿主/父命名空间）

无 eth0、无 docker0、无网桥、无 tun/tap。接口构成是典型的「单 veth 接入」容器/cell 形态，而非裸机或带完整网卡的独立 VM 网卡视图。

### E302 地址与默认路由
- IPv4：`198.19.0.2/30`（host0），点对点小子网，仅容纳.1/.2
- IPv6：`fd8b:4f84:7d32:99::2/64`（ULA）+ link-local
- `hostname -I` = `198.19.0.2 fd8b:4f84:7d32:99::2`；hostname = `htch-runtime`
- 默认路由唯一一条：`default via 198.19.0.1 dev host0`（v4；v6 网关同址 `fd8b:4f84:7d32:99::1`）
- 198.19.0.0/15 是 RFC 2544 基准测试保留段，被用作内部 cell 寻址，不可路由到公网——本机没有任何公网地址。

### E303 网关邻居
`ip neigh`：`198.19.0.1` 与 `fd8b:4f84:7d32:99::1` 的 MAC 同为 `da:c1:a4:cd:33:62`，即 v4/v6 网关是 veth 对端的同一实体（平台网关进程/宿主侧）。

### E320 策略路由
`ip rule` 仅 local/main/default 三条默认规则，无策略路由、无多表分流。所有出站决策都汇聚到默认路由 → 网关。

### E321 外层 VM 证据
`/proc/cmdline`：`root=/dev/vda rootfstype=btrfs ip=dhcp ds=nocloud;s=http://169.254.169.254/latest/ console=ttyS0 lsm=landlock,lockdown,yama,integrity,apparmor,bpf systemd.set_credential=vmm.notify_socket:vsock-stream:2:512`。
说明整机外层是由 cloud-init（nocloud 数据源经 169.254.169.254 提供）拉起的虚拟机（vda 磁盘、串口控制台、vsock 通知通道）。本机网络形态是「VM → cell → worker」多层嵌套中的内层视图。

### E322 cell 运行时证据
`/etc/resolv.conf` 文件头注释原文自述：由 **spawnd** 管理、静态渲染、只读 bind-mount 进 cell，且「nspawn is configured with ResolvConf=off」。结合 E301 的 veth 形态，可确认本环境是 systemd-nspawn 风格的 **runtime cell**，由 spawnd 在 VM 内拉起。

---

## 2. 监听面

### E304 本命名空间 TCP/UDP 监听为零
- `ss -tlnp`、`ss -ulnp`：仅表头，无任何监听条目
- `ss -tln` / `ss -uln`（不带进程过滤）：同样为空
- `/proc/net/tcp`、`/proc/net/udp`：仅表头一行

即在 exec 所在的 worker 网络命名空间内，**不存在任何 TCP/UDP 服务监听**。这是强隔离信号：工具执行环境默认不对外（也不对 cell 内其他部分）提供任何网络服务面。

### E305 命名空间隔离与可见进程
- 本命名空间 `/proc/self/ns/net` = `net:[4026532326]`，与本命名空间 PID 1 相同；PID 与 net 命名空间成对独立（pid:[4026532325]）
- 可见 PID 仅 13 个：PID 1 = `/usr/lib/systemd/systemd`，其余为 systemd-journald、`hatch daemon --runtime-cell-leader=2827`（pid 706）、`hatch-execd`（pid 800）、一个用户自有 Python daemon（pid 1906，非 pi/multica，不深挖）及瞬时 shell
- **用户级服务、livesync、node 服务均不在此命名空间的进程/套接字视图内**——它们运行在父级 runtime cell 的命名空间中，从本视角不可直接枚举其监听端口

### E313 Unix Domain Socket 控制面（平台内部通信主干）
本机平台内部服务间通信几乎全部走 UDS，路径集中在 `/run/hatch/`。环境变量声明的 socket（仅记路径）：
| 环境变量 | Socket 路径 | 用途推断 |
|---|---|---|
| HATCH_API_SOCKET | /run/hatch/daemon/http-api.sock | hatch daemon 的 HTTP API |
| JARVIS_SANDBOX_API_SOCK | /run/hatch/sandbox-api/api.sock | 沙箱 API |
| JARVIS_INFERENCE_PROXY_SOCK | /run/hatch/proxy/inference.sock | 模型推理代理 |
| JARVIS_STEFI_PROXY_SOCK | /run/hatch/proxy/stefi.sock | 平台内部代理（STEFI） |
| JARVIS_TELEMETRY_PROXY_SOCK | /run/hatch/telemetry/telemetry.sock | 遥测上报 |
| JARVIS_AUTHD_SOCK | /run/hatch/auth/authd.sock | 认证守护 |
| JARVIS_SECURITY_SOCK | /run/hatch/safety/security.sock | 安全策略 |
| JARVIS_MEMORY_SOCK | /run/hatch/memory/memory.sock | 记忆服务 |
| JARVIS_SENTINEL_HTTP_API_SOCKET | /run/hatch/sentinel/http-api.sock | 哨兵（出口治理）API |
| JARVIS_DAEMON_EGRESS_APPROVAL_SOCK | /run/hatch/sentinel/daemon-egress-approvals.sock | 出口审批（daemon 侧） |
| JARVIS_EGRESS_APPROVAL_ADMIN_SOCK | /run/hatch/sentinel/egress-approvals-admin.sock | 出口审批（管理侧） |
| JARVIS_EGRESS_APPROVAL_EVENTS_SOCK | /run/hatch/daemon/egress-approvals-events.sock | 出口审批事件 |
| JARVIS_RESCUE_SIGNAL_SOCK | /run/hatch/rescue/rescue-signal.sock | 救援/恢复信号 |

`ss -xln` 与文件系统实见的监听 socket 还包括：`/run/hatch/sandbox/space-inference.sock`、`space-media.sock`、`space-privileged.sock`、`space-web-search.sock`、`/run/hatch/noded/{control,ephemeral,http-api}.sock`、`/run/hatch/blob-proxy/blob.sock`、`/run/hatch/auth/authd.sock`，以及 `/run/hatch/privsep/` 下大量每连接器一个的 `*-connector-cli.sock`（连接器 CLI 的隔离执行通道，数量逾百，仅记形态不逐一枚举）。

### E314 UDS 已建立连接画像
`ss -x` 快照显示活跃 ESTAB 的 UDS 连接集中在：
- `/run/hatch/gk-proxy/gk.sock`：多条（网关代理，连接数最多）
- `/run/hatch/postgres/.s.PGSQL.5432`：3 条（本地 PostgreSQL 仅经 UDS 访问，无 TCP 5432）
- `/run/hatch/telemetry/telemetry.sock`：多条
- `/run/hatch/proxy/inference.sock`：多条
- `/run/hatch/auth/authd.sock`：1 条

结论：平台数据面（DB、推理、遥测、认证）在 cell 内部全部经 UDS 完成，不占用 TCP 端口，与 E304 的「TCP 监听为零」互为印证。

---

## 3. 出站路径

### E309 强制出口代理（env 层）
环境变量（凭证段已打码）：
- `http_proxy` / `https_proxy` / `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` / `all_proxy` 全部 = `http://<user:pass>@hatch-egress-proxy:3128`（URL 内含凭证，值不记录）
- `no_proxy` / `NO_PROXY` = `localhost,127.0.0.1,::1,[::1],198.19.0.1,198.19.0.2,fd8b:4f84:7d32:99::1,[fd8b:4f84:7d32:99::1],fd8b:4f84:7d32:99::2,[fd8b:4f84:7d32:99::2]`——仅豁免环回、网关与本机自身
- `NODE_USE_ENV_PROXY=1`（Node 运行时服从 env 代理）；另有 `AWS_CA_BUNDLE`、`CURL_CA_BUNDLE`、`SSL_CERT_FILE`、`NODE_EXTRA_CA_CERTS`、`REQUESTS_CA_BUNDLE`、`GIT_SSL_CAINFO` 等 CA 相关变量名存在

即：一切 HTTP(S) 出站被统一收口到网关上的 3128 代理（形态与 Squid 类正向代理一致），且带凭证认证。

### E307 代理别名与 /etc/hosts
`/etc/hosts` 由 spawnd 静态渲染、自述「权威且完整、不与 rootfs 继承项合并」，关键条目：
- `198.19.0.1 hatch-egress-proxy` 及 v6 同址——代理主机名即网关本身
- `127.0.1.1 htch-runtime`：文件注释明说，把本机名映射到环回是为了避免 sudo/systemctl 的主机名规范化向出口网关发 DNS 查询而卡死约 30 秒（网关无法解析内部机器名）——一个真实踩坑后的工程修正

### E306 DNS 配置
`/etc/resolv.conf`：`nameserver 198.19.0.1` + `nameserver fd8b:4f84:7d32:99::1`，`options edns0 trust-ad`。DNS 服务器与默认网关、出口代理三者同址（198.19.0.1 /::1），全部由 veth 对端的平台网关统一提供。本机无本地 DNS 缓存服务监听（与 E304 一致）。

### E308 NSS
`/etc/nsswitch.conf`：`hosts: files dns`，`services: db files`。解析顺序为先文件后 DNS，与 E307 的静态 hosts 设计配套。

### E310 出口 TLS 信任根
`/run/hatch/egress-tls/` 下存在 `hatch-egress-ca.pem` 与 `ca-bundle.pem` 两份文件（仅确认存在性，未读取内容）。结合 E309 中成体系的 CA 环境变量，推断出口代理具备 TLS 拦截/重签能力，客户端通过预置该 CA 信任之。此为文件名 + 变量体系的推断，未做 TLS 层实测。

### E311 出口实测
经 env 代理执行一次 `curl https://api.ipify.org`，返回出口公网 IP `<egress-ip>`（Cloudflare 地址段）。同一时刻 `ss -tan` 中唯一一条 ESTAB 连接为 `[fd8b:4f84:7d32:99::2]:46942 → [fd8b:4f84:7d32:99::1]:3128`，即本机到网关代理的 v6 连接——直连公网不存在，流量确经代理出站。

### E312 已建立 TCP 连接画像（本命名空间）
两次快照中，本命名空间的已建立 TCP 连接始终只有 1 条量级：
- 快照一：用户自有 Python daemon（pid 1906）的一条连接（对端为代理方向，与 E311 形态一致）
- 快照二：即 E311 的自查 curl 连接本身

无任何直连公网 IP 的 ESTAB、无入站连接。远端分布结论：**本视角下 100% 的对外 TCP 流量对端都是网关代理（198.19.0.1 / fd8b::1 的 3128 端口）**。主 cell 命名空间的连接画像本视角不可见，需在用户会话内另行采集。

---

## 4. 入站与远程访问

本机无原生入站通道：worker 命名空间零监听（E304），Web 远程访问组件不存在（E450），远程登录类 systemd 单元全部闲置（E149）。平台侧远程交互走服务端通道，不经过本 VM 的任何监听端口。

### E317 用户自建长连接同样受出口治理
`boot-restore.sh` 注释记录：用户自建长连接服务的出站连接曾被**出口代理以 403 拒绝**而立即退出、直启留不住，故恢复链为其增加了 120 秒重试循环。说明任何用户侧长连接也要穿过平台 egress 网关并受其策略裁决。

### E323 平台凭证挂载
`/proc/mounts` 显示 `tmpfs /etc/hatch/credentials tmpfs ro,...` 只读挂载存在。本次未读取其内容（按约束不碰凭证）。

---

## 5. 防火墙

### E319 防火墙规则不可见
- `iptables -L -n`：`Failed to initialize nft: Operation not permitted`
- `nft list ruleset`：`Unable to initialize Netlink socket: Operation not permitted`

本 worker 命名空间无 CAP_NET_ADMIN，防火墙规则既不可读也不可改。是否存在 cell 级/宿主级 nftables 规则——但结合 E304（零监听）、E309（强制代理）、E317（代理可 403 拒绝用户侧长连接），平台的网络管控主要实现在**网关与代理层**而非 cell 内防火墙，此为。

---

## 6. 排除项声明

### E324 pi / multica
按任务约束完全排除：本次快照的本命名空间进程与监听清单中本就未出现二者（它们运行在主 cell 命名空间）。若其端口在主 cell 监听清单中存在，一律标注「用户自装服务，排除」，不纳入 Sandbox 原生架构分析。

---

## 7. 网络架构小结（证据支撑版）

```
[入站] 无原生入站通道，零监听 (E304/E450)
[本机一切HTTP(S)出站] ──> veth host0 ──> 网关 198.19.0.1:3128 带凭证代理 ──> 公网 (E302/E309/E311)
[DNS] ──> 网关 198.19.0.1 / fd8b::1 (与网关、代理同址三合一) (E306)
[平台内部服务] <──UDS──> /run/hatch/*.sock (推理/DB/遥测/认证/出口审批…) (E313/E314)
[工具执行] 位于独立 privsep 命名空间: 零TCP监听、无公网地址、仅一条默认路由 (E301/E304/E305)
```
