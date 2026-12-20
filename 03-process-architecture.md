# 03 进程与启动链路（Process Architecture）

> 研究对象：Muse Sandbox 客户机（hostname `htch-runtime`）内的进程体系与启动/恢复链路。
> 证据来源：`evidence/process-inventory.md`（E127–E141，采集于 2026-12-06 约 13:53 UTC）、`evidence/service-inventory.md`（E142–E156）、`evidence/system-info.md`（E101–E126）。
> 结论分级：**已验证**／**高可信推断**／**未知**。
> 排除说明：pi agent、multica daemon 为用户自装组件，侦察时二者均未运行（无进程、无 TCP 监听），按任务约束排除分析，仅在本节出现（E132）。
> 时间基准：本次启动为 2026-12-06 12:10:25 UTC（E125），侦察时 uptime 约 1 小时 43 分。

---

## 1. 完整进程树（证据原文）

以下为 process-inventory 第 1 节 `pstree -ap` 原始输出（2026-12-06 13:53 UTC），未改动：

```text
systemd,1
|-python,1906 /home/hatch/workspace/feishu-muse/daemon.py
| `-{python},1939
`-systemd-journal,17
```

证据原文的补充说明（原文照录大意）：hatch daemon（706）与 hatch-execd（800）的 PPID 显示为 **0**，不出现在 PID 1 的 pstree 子树中——它们由 PID 命名空间之外的 runtime cell 管理方直接置入/托管（E129、E130）。

全量进程表（`ps -eo pid,ppid,user,%cpu,%mem,rss,stat,lstart,comm`，侦察瞬间，证据原文）：

| PID | PPID | 用户 | %CPU | %MEM | RSS | 状态 | 启动时间 (UTC) | 命令 |
|---|---|---|---|---|---|---|---|---|
| 1 | 0 | root | 0.0 | 0.0 | 6,152 K | Rs | 12:10:25 | systemd |
| 17 | 1 | root | 0.0 | 0.0 | 3,032 K | Ss | 12:10:25 | systemd-journald |
| 706 | 0 | root | 2.4 | 4.5 | ~371–387 MB | Sl | 12:10:28 | hatch（daemon） |
| 800 | 0 | root | 0.0 | 0.0 | ~4.1 MB | Sl | 12:10:56 | hatch-execd |
| 1906 | 1 | root | 0.1 | 1.9 | 158,332 K | Sl | 12:11:07 | python（用户自建 feishu-muse daemon，非原生，见 E132） |
| 15741+ | 800 | root | — | — | — | S | 13:53:36 | bash 等（侦察会话自身，经 execd 执行） |
| 15801 | 706 | root | 11.7 | 0.2 | 18,888 K | Sl | 13:53:42 | `privsep-test-fu…`（瞬时进程，hatch daemon 派生的特权分离自检，见 E132） |

第一眼结论（已验证）：这台「完整 Ubuntu」的进程视图里只有 **7 个条目**。PID 1 的子树几乎是空的，平台本体（706/800）悬在进程树之外。这是理解本机进程架构的起点：**客户机内的 init 系统与平台运行时是两套互不隶属的托管体系**。

---

## 2. 逐进程档案

| PID | PPID | 进程/命令 | 可执行路径 | 用户 | CWD | 监听端口/Socket | 资源（侦察采样） | 重启策略 | 生命周期/备注 | 证据 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | systemd（客户机内 init）：`/usr/lib/systemd/systemd` | `/usr/lib/systemd/systemd` | root | `/` | 持有 systemd 自身 unix socket 群：`/run/systemd/private`、userdb、ManagedOOM、journal 系列（E136） | RSS 6,152 K | 不适用（init 本体） | 与内核同寿；其 cgroup 路径异常为 `0::/..`（E109） | E127/E136/E109 |
| 17 | 1 | systemd-journald | 发行版路径（未单独取证） | root | 未知 | journal 系列 socket（E136） | RSS 约 3 MB | systemd 管理（具体策略未知） | PID 1 唯一原生常驻子服务；日志存于 `/run/log/journal`（tmpfs，易失） | E128 |
| 706 | **0** | hatch daemon（平台运行时本体）：`/opt/hatch/bin/hatch daemon --runtime-cell-leader=2827` | `/opt/hatch/bin/hatch`（注：`/proc/706/exe` readlink 返回空，见下） | root | 未知（`/proc/706/cwd` readlink 返回空） | 无 TCP/UDP 监听（E134）；经 /run/hatch 下 unix socket 群对外提供能力（E135） | 线程 24；VmSize 约 1.98 GB；RSS 约 371–387 MB（两次采样），客户机内最大常驻进程 | **未知**（由 namespace 外 cell leader 托管，客户机内无可见的重启配置） | 启动于 12:10:28，系统启动后 3 秒；`/proc/706/exe`、`/proc/706/cwd` 的 readlink 返回空——进程处于不同 mount 命名空间或受 hidepid 类机制影响，仅记录现象不推断实现 | E129 |
| 800 | **0** | hatch-execd（命令执行守护进程）：`/opt/hatch/bin/hatch-execd --runtime-cell-leader=2827` | `/opt/hatch/bin/hatch-execd` | root | 未知 | 无 TCP/UDP 监听（E134）；其职责即承接 exec：侦察会话全部 shell 命令均为其子进程（bash 的 PPID=800） | 线程 2；RSS 约 4.1 MB，极轻量 | 客户机内 systemd 备用单元定义为 `Restart=always`、`RestartSec=1`，但该单元侦察时 inactive，**活实例的实际重启策略未知** | 启动于 12:10:56（daemon 之后 28 秒）；systemd 侧另有同名 socket 激活单元定义但 inactive → 当前活实例并非由客户机内 systemd 拉起 | E130/E148 |
| 15801 | 706 | privsep 自检（瞬时）：命令名截断显示为 `privsep-test-fu…` | 未知 | root | 未知 | — | RSS 约 18.9 MB；%CPU 11.7（瞬时） | 不适用（瞬时进程） | 侦察瞬间恰在运行；证明平台 privsep（特权分离）组件存在周期性/触发式自检 | E131 |
| 1906 | 1 | python：`/home/hatch/workspace/feishu-muse/venv/bin/python …/daemon.py`（**用户自建，非原生**，仅记边界） | 用户 venv 内 python | root | 未知 | 无（E134 全机零监听） | RSS 158,332 K | 无（被 PID 1 收养后无托管者，退出即消失；实际策略未知） | PPID=1 是孤儿收养的结果（见 §6）；不深挖 | E132 |
| 15741+ | 800 | bash 等（侦察会话自身，经 execd 执行） | /bin/bash 等 | root | `/home/hatch`（exec 会话 cwd，E123/E140） | — | — | 不适用（会话级） | 证明 exec 工具调用的执行链：平台 → hatch-execd → bash | E130/进程表注 |
| — | — | **明确不存在的进程**：无 dbus-daemon、无 `systemd --user`、无 cron 守护（`pgrep -a` 均无输出） | — | — | — | — | — | — | 含义：用户自建的 user 级服务在本次启动后尚未被 boot-restore.sh 恢复，与该脚本「未运行」状态一致 | E133 |

### 2.1 网络面的总事实（已验证，E134）

`ss -tlnp` 与 `ss -ulnp` 输出均为空表头：**客户机内没有任何 TCP/UDP 监听端口**。所有对外通信不经客户机内网络监听完成，与 exec 会话 env 中清一色 socket 路径型变量（E140）互相印证。平台在客户机内的接口面 100% 是 unix domain socket（清单见 §4.2）。

---

## 3. PID 1 与托管关系：两套体系并行

### 3.1 客户机内 systemd：极简待命（已验证，E127/E142）

- `systemctl list-units --all` 共 244 个单元，侦察时处于 running 的服务实质只有 `systemd-journald.service`，其余多为 oneshot 已退出（exited）或未激活；无 failed 单元（E142）。
- 已验证 active 的平台相关项仅两个：`hatch-git-guard.service`（exited，常驻效果型 oneshot）与 `home-assistant-ensure.timer`（E142）。
- PID 1 的 cgroup 路径为 `0::/..`（E109），本进程 cgroup 路径为 `0::/`（E122）；根 cgroup 的 `cgroup.controllers` 与 `cgroup.subtree_control` 均为空——**没有任何控制器被委派到客户机内**，客户机内无法再做 CPU/内存/pids 配额隔离，仅有 pressure/stat 只读观测（E121）。
- 结论（已验证）：客户机内 systemd 不是平台的服务托管者，只承担基础系统职能（journald、oneshot 钩子、timer）与少量平台钩子；用 AGENTS.md 的实测语言说，它处于「只记属性不执行」的弱化状态——systemd 单元即便定义完整（E148），也不必然是活实例的拉起者。

### 3.2 namespace 外的 cell leader：平台本体的真正托管者（已验证存在，机制部分未知）

- hatch daemon（706）与 hatch-execd（800）的 PPID 均为 0，父进程在本 PID 命名空间之外（E129/E130）。
- 两者的命令行都带同一参数 `--runtime-cell-leader=2827`：它们向宿主侧的 runtime cell leader（编号 2827）注册/受其管理（E129）。
- 平台内部代号为 **JARVIS**（由 env 变量命名空间证实，E140）；当前实例标识类变量有 `JARVIS_HATCHLING_ID`、`JARVIS_SESSION_ID`、`JARVIS_TIER`、`JARVIS_IS_ASSIGNED`（仅变量名已验证，值未记录，E140）。
- 形态背景：本机是 Cloud Hypervisor 微 VM（KVM 全虚拟化，E105/E106）内再叠一层容器化封装（`systemd-detect-virt --container` 输出 `systemd-nspawn`，E107；形态结论 E108 为高可信推断）。cell leader 位于这层封装之外、客户机 PID 命名空间不可见处（高可信推断）。
- **未知**：cell leader 的具体实现（宿主进程？集群调度器？）、它对 daemon/execd 的重启与健康策略、2827 编号的分配规则。

### 3.3 双启动路径并存：execd 的 systemd 单元为何是 inactive（已验证 + 推断，E148）

`/etc/systemd/system/hatch-execd.service/.socket` 定义完整：

- socket 单元：`ListenStream=/run/hatch/execd/execd.sock`，`SocketMode=0600`，`RemoveOnStop=true`，`WantedBy=sockets.target`，激活前以 root 建 `/run/hatch` 与 `/run/hatch/execd`；
- service 单元：`ExecStartPre` 要求 `/opt/hatch/runtime-cell/runtime-cell.ready` 文件存在（就绪门控）；`ExecStart=/opt/hatch/runtime-cell/run-execd.sh --socket /run/hatch/execd/execd.sock`；`WorkingDirectory=/home/hatch`；`Restart=always`、`RestartSec=1`、`LimitNOFILE=65535`、`UMask=0007`、`DefaultDependencies=no`、`StartLimitIntervalSec=0`。

但侦察时 service 与 socket 均为 `inactive`，而同名进程（PID 800）正在运行且 PPID=0。结论（证据原文）：**当前实例由 runtime cell 外部直接拉起，systemd 单元是另一条（备用/标准）启动路径，二者关系为高可信推断**（E148）。这解释了本机最反直觉的现象之一：单元文件写得越完整，越不能假设它就是现行启动路径——判断进程归属必须看 PPID 与 /proc，而不是看 unit 文件。

### 3.4 runtime cell 生命周期脚本（宿主侧驱动的地面证据，E150）

`/opt/hatch/runtime-cell/` 脚本清单（仅文件名级已验证）：`pre-start.sh`、`post-start.sh`、`post-stop.sh`、`launch-daemon.sh`、`run-daemon.sh`、`control-daemon.sh`、`control-execd.sh`、`run-execd.sh`、`ensure-rootfs.sh`、`resolve-rootfs-path.sh`、`guest-runtime-env.sh`、`guest.env`、`build-cell-trust-store.sh`、`os-intent-ledger.py`、`hatch-preflight-opportunistic`、`is-loopback-rv.sh`、`require-modules.sh`、`bin-scopes.conf`、`connector-scopes.conf`、`hatch-git`、`etc/`。

由文件名与 E148 的引用关系可得（高可信推断）：cell 生命周期由宿主侧按 **pre-start → launch/run daemon → post-start** 顺序驱动，rootfs 准备（ensure-rootfs）、信任库构建（build-cell-trust-store）、作用域配置（*-scopes.conf）都在其中。脚本内容未逐一通读，逐步细节**未知**。

---

## 4. 服务依赖与接口面

### 4.1 依赖关系（已验证部分）

- **daemon → privsep 层**：privsep 自检进程（15801）是 daemon（706）的子进程（进程表，E131）；`/run/hatch/privsep/` 下有数十个 per-connector unix socket（E135），连接器 CLI 经 privsep 代理执行——daemon 是 privsep 层的托管者（高可信推断）。
- **execd → 一切 exec 会话**：agent 的全部 shell 命令以 execd 为父（E130）；execd 挂掉即 exec 能力全失，但它与 daemon 之间无父子关系，二者平行地受 cell leader 托管（已验证 PPID 均为 0）。
- **平台钩子 → systemd oneshot**：`hatch-git-guard.service` 在开机以 dpkg-divert 把 `/usr/bin/git` 与 `/usr/lib/git-core/git` 改名 `.real` 并以符号链接指向 `hatch-git` 包装器（E144）；包装器规则为「仓库自身的文件不能选择要运行的代码；git 只信任 git 自己写入的 config 键，其余可触发命令执行的钩子键不被信任」（E145）——这是防恶意仓库借 git 配置在宿主执行代码的供应链防线，属平台原生安全设计。
- **CA 信任链**：`hatch-ca-trust.service/.path` 存在且 enabled，侦察时 service 为 inactive（E146）；名称与 egress CA（E138）对应，职责应为把平台 egress CA 注入系统信任库（高可信推断）。
- **远程登录类单元全部闲置**：`ssh.service` 为 disabled，`ssh.socket` enabled 但 inactive，另有平台味的 `rescue-ssh.target`（static）（E149）。客户机内无任何远程登录服务在运行，与零监听事实一致（E134）。

### 4.2 平台 Unix Socket 清单（已验证，E135）

| Socket 路径 | 职责（证据内推断） | 对应 env（E140） |
|---|---|---|
| `/run/hatch/sandbox-api/api.sock` | Sandbox API（agent 与平台的主接口） | `JARVIS_SANDBOX_API_SOCK`、`HATCH_API_SOCKET` |
| `/run/hatch/sandbox/space-inference.sock` | 推理（模型调用）代理 | `JARVIS_INFERENCE_PROXY_SOCK`（另有 `JARVIS_INFERENCE_HOSTNAME`） |
| `/run/hatch/sandbox/space-web-search.sock` | Web 搜索能力代理 | — |
| `/run/hatch/sandbox/space-privileged.sock` | 特权操作代理 | 与 privsep 层呼应 |
| `/run/hatch/sandbox/space-media.sock` | 媒体生成/处理代理 | — |
| `/run/hatch/noded/{control,ephemeral,http-api}.sock` | 节点守护（noded）三件套 | — |
| `/run/hatch/auth/authd.sock` | 认证守护 | `JARVIS_AUTHD_SOCK` |
| `/run/hatch/telemetry/{telemetry,bugreport}.sock` | 遥测/故障报告（另有 scuba 子目录） | `JARVIS_TELEMETRY_PROXY_SOCK` |
| `/run/hatch/blob-proxy/blob.sock` | 大对象（blob）代理 | — |
| `/run/hatch/upload-store/store.sock` | 上传存储服务（另有 publisher-root 子目录） | — |
| `/run/hatch/privsep/*.sock` | 每个连接器一个 socket（数十个） | 连接器 CLI 经此代理执行 |

由 env 变量名还可确认客户机内**未直接暴露 socket 文件**的宿主侧能力（E140/E141，高可信推断）：`JARVIS_MEMORY_SOCK`（记忆服务）、`JARVIS_SECURITY_SOCK`（安全服务）、`JARVIS_SENTINEL_HTTP_API_SOCKET`（名为 Sentinel 的组件）、egress approval 三件套（`JARVIS_DAEMON_EGRESS_APPROVAL_SOCK`、`JARVIS_EGRESS_APPROVAL_ADMIN_SOCK`、`JARVIS_EGRESS_APPROVAL_EVENTS_SOCK`，证明出站请求有审批/策略环节）、`JARVIS_STEFI_PROXY_SOCK`、`JARVIS_RESCUE_SIGNAL_SOCK`（救援信号通道）。

架构读法（E141）：能力面按域拆分为宿主侧服务，客户机内只留 unix socket 入口；出站流量则经平台 egress 代理并使用平台自签 CA（`/run/hatch/egress-tls/{ca-bundle.pem,hatch-egress-ca.pem}`，E138），全局 `HTTP_PROXY/HTTPS_PROXY/ALL_PROXY` 与全套 CA 环境变量把整个工具链统一导向该出口（E141）。

---

## 5. 健康检查与就绪门控

本机没有集中式健康检查框架；健康与就绪由**四种轻量机制**拼成（均已验证存在）：

### 5.1 就绪标记文件（ready marker）家族

| 标记 | 位置 | 语义 | 证据 |
|---|---|---|---|
| `execution-ready.marker` | `/run/hatch/resume/`，内容为时间戳 `2026-12-06T12:10:46.684906994+00:00` | 「可执行状态已就绪」信号；本次启动后约 21 秒写入 | E139 |
| `runtime-cell.ready` | `/opt/hatch/runtime-cell/runtime-cell.ready`（由 unit 定义引用） | hatch-execd.service 的 `ExecStartPre` 前置条件：文件不存在则服务拒绝启动 | E148 |
| `.postgres-ready`（6 B） | `~/` | 平台内嵌 Postgres 就绪标记 | E234 |
| `rv-identity-ready` | `/run/hatch/resume/` | 持久卷（rv）身份就绪 | E139 |
| `pg-clean.proof` | `/run/hatch/resume/` | Postgres 干净状态证明（与上条同族，高可信推断） | E139 |

设计读法：就绪不用 RPC 轮询、不用 systemd 依赖图，而是**文件存在性 + 内容时间戳**——生产者在就绪时落文件，消费者在启动前检查。这与服务清单中 execd 单元的 `DefaultDependencies=no`（E148）相配：依赖关系被刻意移出 systemd，改由 cell 侧脚本与标记文件编排（高可信推断）。

### 5.2 存活信号挂载：browser-broker-liveness

`/run/hatch/browser-broker-liveness` 是 browser-broker 存活信号的只读 tmpfs 挂载点（E204）——把「某组件是否活着」做成一个可被任意进程以读文件方式检查的挂载面，与 §5.1 同属文件型信号家族。信号的具体内容与更新频率**未知**。

### 5.3 ensure 型巡检：home-assistant-ensure.timer（平台原生功能的健康托管样板，E147）

- 单元家族：`home-assistant.service`（static）、`home-assistant-prepare.service`（static，建用户并移交目录）、`home-assistant-ensure.service` + `home-assistant-ensure.timer`（enabled，**每分钟触发一次**；侦察时上次触发 55 秒前、下次 4 秒后）。
- ensure 逻辑（单元注释与 ExecStart 已验证）：在「安装/回滚变更锁」下检查并启动，`HOME_ASSISTANT_ROOT=/home/hatch/homeassistant`，执行 `/usr/bin/python3 -I /opt/muse/assets/home-assistant/home-assistant ensure`。
- 主服务本身被强沙箱化（单元全文已验证）：独立用户 `homeassistant`、`CapabilityBoundingSet=` 清空、`NoNewPrivileges=yes`、`ProtectSystem=strict`、`ProtectHome=tmpfs` + `BindPaths=/home/hatch/homeassistant`、`PrivateTmp/PrivateDevices=yes`、`ProtectProc=invisible`、全套 Protect* 与 `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK`；启动条件 `ConditionPathExists=/home/hatch/homeassistant/enabled` 且 venv 中 `hass` 可执行；环境被强制导向平台 egress（`hatch-egress-proxy:3128`、MUSE_LINK_PROXY `:3129`、平台 CA bundle；NO_PROXY 含内网地址 `198.19.0.1/2` 与 `fd8b:4f84:7d32:99::1/2`，是平台内部网络寻址的旁证）。
- 侦察时状态：主服务 inactive（`~/homeassistant` 未启用），仅 ensure timer 在空转巡检——**巡检与被巡检对象的存亡解耦**，是「持续收敛」式托管的活样本。

### 5.4 组件自检：privsep-test（E131）

daemon 派生的 `privsep-test-fu…` 瞬时进程证明 privsep 层有周期性/触发式自检，在侦察瞬间恰被捕获（%CPU 11.7、RSS 18.9 MB）。自检的周期、内容与失败处置**未知**。

### 5.5 用户级服务的健康：无平台托管（已验证，E152/E133）

平台不提供常驻 user manager：侦察时 `/run/user/0` 不存在，`systemctl --user` 报 `Failed to connect to bus`。user 级单元文件（livesync-cli.service 等）虽存放在持久卷上（E152），但其运行底座（/run/user/0 + 会话 dbus + `systemd --user`）必须由用户经 boot-restore.sh 步骤 [7/7] 手工重建（E154），重启即全部消失。这是平台托管边界的一条硬线：**cell 之外的用户自建服务，平台一概不负责拉起与保活**。

---

## 6. 暂停/恢复与 hotset/handoff 就绪门控

### 6.1 恢复工件全清单（已验证，E139）

`/run/hatch/resume/`（btrfs `/data` 子卷，持久，E205）内含：

`execution-ready.marker`、`handoff-epoch`、`handoff-marker.slot0`、`hotset.manifest`、`hotset.tier1.manifest`、`index.bin`、`pg-clean.proof`、`profile-sync-checkpoint-v2.json`、`rv-identity-ready`、`first-boot-ensure-stamp.json`、`avatar-video-prepared-v1.json`。

### 6.2 机制解读（证据原文结论 + 分级）

- **已验证**：平台有「热集（hotset）+ 交接（handoff）」式恢复机制：持久卷（rv）在新实例启动时经清单校验后快速就绪，`execution-ready.marker` 是可执行状态的就绪信号（E139）。
- **已验证（时间线）**：本次启动 12:10:25 → daemon 12:10:28（+3s）→ `execution-ready.marker` 12:10:46（+21s）→ execd 12:10:56（+31s）。即「可执行就绪」在 execd 起来之前约 10 秒就已宣告（E139 时间戳与进程表 lstart 对照）。
- **高可信推断**：`hotset.manifest` / `hotset.tier1.manifest` 是分层热集清单（tier1 为第一层热数据），新实例按清单把恢复所需的状态子集先行定位/预热，其余数据按需再取；`handoff-epoch` 与 `handoff-marker.slot0` 是交接代次与槽位标记，支持「旧实例 → 新实例」的代次化交接（slot0 暗示存在多槽位）；`profile-sync-checkpoint-v2.json` 是 profile 同步检查点（带版本号 v2）；`pg-clean.proof` + `rv-identity-ready` 分别为数据库干净关闭证明与卷身份确认，二者齐备才允许快速路径恢复。
- **旁证**：内存去向缺口——客户机内可见进程 RSS 合计约 0.6 GiB，而 MemTotal 7.7 GiB 中 used 达 7.2 GiB、available 仅约 514 MiB（E111/E113）。缺口部分在本 PID 命名空间视图之外，疑为同 cell 的其他组件或**恢复热集驻留**（E113 原文），与 hotset 机制互相呼应（高可信推断）。
- **未知**：暂停（pause）的触发与状态保存流程——侦察期间未发生暂停/恢复事件，无法观察进程在暂停时的状态变化（冻结？快照？仅停调度？）；hotset 清单的生成方与更新时机；handoff 的对端（同宿主新 cell？跨宿主迁移？）均无直接证据。

### 6.3 与 boot-restore 的分工

平台侧恢复（hotset/handoff）只覆盖**平台自身状态**（卷、profile、数据库、就绪标记）；用户自建状态（用户级服务、user manager、LiveSync）不在其内，靠用户自己的 boot-restore.sh（E153/E154）。两条恢复链在同一次重启中先后独立运行、互不知晓（已验证：本次启动后平台链已完成而用户链未执行，E133）。

---

## 7. 僵尸与孤儿处理：可知与未知

### 7.1 已验证

- **孤儿收养走经典路径**：用户 python（1906）的 PPID 为 1——其父进程退出后被 PID 1（systemd）收养，且带一个线程子项（1939）在 pstree 中挂于其下（进程树原文、E132）。客户机内 systemd 履行了 init 的收养职责。
- **侦察瞬间无僵尸**：全量进程表的 STAT 列中无 `Z` 状态条目（进程表原文）——仅证明采样瞬间无僵尸积压，不证明机制。
- **daemon/execd 不适用客户机内收养语义**：二者 PPID=0，其父在 namespace 之外；它们派生的子进程（如 exec 会话 bash、privsep 自检）若成孤儿，收养者取决于其父的存亡与 namespace 规则，侦察未捕获此类事件。

### 7.2 高可信推断

- exec 会话子进程的清理责任在 execd：execd 是所有会话 bash 的父进程（E130），会话结束时的子进程回收大概率由它在退出会话时处理（进程组/会话级清理），但具体手段（kill process group？cgroup 清理？）无证据——且客户机内 cgroup 无控制器委派（E121），**无法**用 cgroup 做进程组兜底清理，这意味着清理只能依赖进程组信号或 pidfd 类机制（推断）。

### 7.3 未知

- 是否存在独立 Watchdog 进程：客户机内未见 watchdog 形态的常驻进程（进程表仅 7 条目）；daemon/execd 的存活监控若存在，只能在 namespace 外的 cell leader 侧（E129 参数所示），其实现与策略**未知**。
- daemon/execd 异常退出后的拉起者与时延：**未知**（systemd 侧 `Restart=always` 的 execd 单元处于 inactive，不是活实例的托管者，E148）。
- 僵尸回收的实际路径（cell leader 是否代收、PID 1 的 systemd 是否启用了相关收割配置）：**未知**。

---

## 8. Mermaid 图

### 8.1 进程依赖关系图

```mermaid
graph TD
    subgraph NS_OUT["PID 命名空间之外（宿主侧）"]
        LEADER["runtime cell leader #2827<br/>托管者（实现未知）"]
    end
    subgraph NS_IN["客户机 PID 命名空间内"]
        PID1["PID 1: systemd<br/>极简待命（E127/E142）"]
        JRN["PID 17: systemd-journald<br/>PID 1 唯一原生常驻子服务（E128）"]
        DAEMON["PID 706: hatch daemon<br/>平台运行时本体 · RSS ~371-387MB（E129）"]
        EXECD["PID 800: hatch-execd<br/>命令执行守护 · RSS ~4.1MB（E130）"]
        PRIVSEP["privsep 层<br/>per-connector unix sockets（E135）"]
        PTEST["PID 15801: privsep 自检（瞬时，E131）"]
        BASH["exec 会话 bash 等<br/>PID 15741+（E130）"]
        UPY["PID 1906: 用户 python<br/>非原生 · 被 PID 1 收养（E132）"]
    end
    LEADER -.->|"置入/托管（PPID=0）<br/>--runtime-cell-leader=2827"| DAEMON
    LEADER -.->|"置入/托管（PPID=0）"| EXECD
    PID1 --> JRN
    PID1 -.->|"孤儿收养"| UPY
    DAEMON --> PTEST
    DAEMON -.->|"托管（高可信推断）"| PRIVSEP
    EXECD --> BASH
    DAEMON -.->|"能力面：/run/hatch 下 unix socket 群<br/>零 TCP/UDP 监听（E134/E135）"| BASH
```

注：实线为已验证的父子/派生关系；虚线为已验证存在但机制细节未完全验证的关系（托管、收养、能力面调用）。

### 8.2 Runtime 启动流程图

```mermaid
flowchart TD
    A["宿主侧：Cloud Hypervisor 微 VM 启动<br/>内核 7.0.0-44（E103/E105）"] --> B["客户机 PID 1: systemd 启动<br/>2026-12-06 12:10:25 UTC（E125/E127）"]
    B --> C["systemd-journald 拉起（PID 17）<br/>其余单元多为 oneshot/未激活（E142）"]
    B --> D["平台钩子 oneshot:<br/>hatch-git-guard 改写 git 入口（E144）"]
    S1["宿主侧 cell 生命周期脚本:<br/>pre-start → ensure-rootfs → build-cell-trust-store<br/>（E150，高可信推断）"] -.-> E
    E["cell leader 置入 hatch daemon（PID 706）<br/>12:10:28（+3s）· --runtime-cell-leader=2827（E129）"] --> F["持久卷 rv 挂载与 hotset 清单校验<br/>hotset.manifest / tier1（E139）"]
    F --> G["恢复工件校验: rv-identity-ready<br/>pg-clean.proof · profile-sync-checkpoint-v2（E139）"]
    G --> H["execution-ready.marker 写入<br/>12:10:46（+21s）· 可执行就绪（E139）"]
    H --> I["cell leader 置入 hatch-execd（PID 800）<br/>12:10:56（+31s）（E130）"]
    I --> J["agent 可执行命令<br/>execd → bash 子进程（E130）"]
    B -.-> K["用户侧恢复（独立链 · 本次未执行）:<br/>boot-restore.sh → 用户级服务/user manager（E153/E154）"]
    L["持续收敛: home-assistant-ensure.timer<br/>每分钟巡检（E147）"] -.-> B
```

注：时间戳节点为已验证（E125/E129/E130/E139）；宿主侧脚本顺序（S1）为基于文件名的**高可信推断**（E150）；用户侧恢复链与平台链互相独立（E133）。

---

## 9. 本报告核心结论

1. **（已验证）这台机器有两套 init 体系，而真正的那套不在机器里。** PID 1 的 systemd 只剩 journald 一个常驻子服务在空转（244 个单元、无 failed、E142），平台本体 daemon（706）与 execd（800）以 PPID=0 悬置于进程树之外，由 namespace 外的 runtime cell leader（#2827）置入并托管（E129/E130）。在本机内找「谁拉起了平台」永远找不到答案——答案在 cell 边界之外。
2. **（已验证）平台的接口面是 100% 的 unix socket + 文件信号，零网络监听。** `ss` 证明客户机内无任何 TCP/UDP 监听（E134）；能力按域拆成宿主侧服务、客户机内只留 socket 入口（E135/E141）；就绪与存活则用标记文件和信号挂载表达（E139/E204/E234）。socket 管实时请求、文件管状态信号，是这套运行时一以贯之的双通道设计。
3. **（已验证 + 高可信推断）恢复是「清单校验 + 就绪门控」的轻量路径，且只保平台不保用户。** hotset 清单、handoff 代次标记、pg-clean 证明与卷身份标记齐备时，新实例 21 秒即宣告 execution-ready（E139）；与此同时，用户自建的 user 服务完全不在平台恢复范围内，须靠用户自己的 boot-restore.sh 另行重建（E133/E153）——平台托管边界在此划得非常清楚。
