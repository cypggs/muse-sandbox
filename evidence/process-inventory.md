# 证据：进程清单（process-inventory）

> 采集时间：2026-12-06 约 13:53 UTC。采集命令：`ps aux`、`pstree -ap`、`ps -eo …`、`ss -tlnp/-ulnp/-xlnp`、`/proc/<pid>/{cmdline,status}`、`readlink /proc/<pid>/{exe,cwd}`。
> 排除项（按任务约束）：pi agent、multica daemon 属用户自装，本次侦察时二者均未运行（无进程、无 TCP 监听），仅在此一笔带过，不分析、不归因。
> 注意：侦察命令本身经 hatch-execd 执行，其 bash 子进程出现在清单中（PID 15741 起为侦察会话自身，已标注）。

## 1. 完整进程树（pstree -ap 原始输出，2026-12-06 13:53 UTC）

```text
systemd,1
|-python,1906 /home/hatch/workspace/feishu-muse/daemon.py
| `-{python},1939
`-systemd-journal,17
```

补充说明（ps 视图）：hatch daemon（706）与 hatch-execd（800）的 PPID 显示为 **0**，不出现在 PID 1 的 pstree 子树中——它们由 PID 命名空间之外的 runtime cell 管理方直接置入/托管（见 E129、E130）。

全量进程表（`ps -eo pid,ppid,user,%cpu,%mem,rss,stat,lstart,comm`，侦察瞬间）：

| PID | PPID | 用户 | %CPU | %MEM | RSS | 状态 | 启动时间 (UTC) | 命令 |
|---|---|---|---|---|---|---|---|---|
| 1 | 0 | root | 0.0 | 0.0 | 6,152 K | Rs | 12:10:25 | systemd |
| 17 | 1 | root | 0.0 | 0.0 | 3,032 K | Ss | 12:10:25 | systemd-journald |
| 706 | 0 | root | 2.4 | 4.5 | ~371–387 MB | Sl | 12:10:28 | hatch（daemon） |
| 800 | 0 | root | 0.0 | 0.0 | ~4.1 MB | Sl | 12:10:56 | hatch-execd |
| 1906 | 1 | root | 0.1 | 1.9 | 158,332 K | Sl | 12:11:07 | python（用户自建 feishu-muse daemon，非原生，见 E132） |
| 15741+ | 800 | root | — | — | — | S | 13:53:36 | bash 等（侦察会话自身，经 execd 执行） |
| 15801 | 706 | root | 11.7 | 0.2 | 18,888 K | Sl | 13:53:42 | `privsep-test-fu…`（瞬时进程，hatch daemon 派生的特权分离自检，见 E132） |

## 2. 重要进程逐个记录

### E127 — PID 1：systemd（客户机内 init）
- 命令：`/usr/lib/systemd/systemd`；exe=`/usr/lib/systemd/systemd`；cwd=`/`；用户 root。
- 证据：`ps -p 1 -o …` 与 `/proc/1/cmdline`、`readlink /proc/1/exe`。
- 特征：其下几乎没有常驻服务子进程（仅 journald 与被收养的用户 python），系统级 systemd 处于「极简待命」状态，平台主体不靠它托管（见 service-inventory）。

### E128 — systemd-journald（PID 17）
- PID 1 唯一原生常驻子服务；RSS 约 3 MB。日志仅存于 `/run/log/journal`（tmpfs，易失）。

### E129 — hatch daemon（PID 706）：平台运行时本体
- 完整命令行：`/opt/hatch/bin/hatch daemon --runtime-cell-leader=2827`
- PPID=0：父进程在本 PID 命名空间之外；参数 `--runtime-cell-leader=2827` 表明它向宿主侧的 runtime cell leader（编号 2827）注册/受其管理。
- 运行用户 root；线程数 24；VmSize 约 1.98 GB，RSS 约 371–387 MB（侦察期间两次采样），是客户机内最大的常驻进程。
- 启动时间 12:10:28 UTC，即系统启动后 3 秒。
- `/proc/706/exe` 与 `/proc/706/cwd` 的 readlink 返回空（进程处于不同 mount 命名空间或受 hidepid 类机制影响，符号链接不可解析）——仅记录此现象，不推断实现。
- 证据：`ps aux`、`/proc/706/cmdline`、`/proc/706/status`（Name/Uid/Threads/VmRSS）。

### E130 — hatch-execd（PID 800）：命令执行守护进程
- 完整命令行：`/opt/hatch/bin/hatch-execd --runtime-cell-leader=2827`；PPID=0（同 E129，由 cell 外部托管）。
- 线程数 2；RSS 约 4.1 MB，极轻量。
- 职责证据：侦察会话的全部 shell 命令均为其子进程（bash 的 PPID=800），即 agent 的 exec 工具调用由它承接执行。
- 启动时间 12:10:56 UTC（daemon 之后 28 秒）。
- systemd 侧另有同名 socket 激活单元定义，但侦察时该单元为 inactive（见 service-inventory E148），当前活实例并非由客户机内 systemd 拉起。

### E131 — 瞬时进程：privsep 自检（PID 15801）
- 命令名截断显示为 `privsep-test-fu…`，父进程为 hatch daemon（706），RSS 约 18.9 MB，侦察瞬间恰在运行。
- 平台存在 privsep（特权分离）组件并有周期性/触发式自检；结合 `/run/hatch/privsep/` 下大量 per-connector unix socket（E136），privsep 是连接器调用的特权分离代理层。

### E132 — 用户进程（非原生，仅记边界）
- PID 1906：`/home/hatch/workspace/feishu-muse/venv/bin/python …/daemon.py`，PPID=1（被 systemd 收养），RSS 约 158 MB。属用户自己工作区的守护程序，非 Sandbox 原生组件，不深挖。
- pi agent、multica daemon：侦察时未运行（`pgrep` 无结果），按约束排除。

### E133 — 侦察时明确不存在的进程
- 无 dbus-daemon、无 `systemd --user`、无 cron 守护进程在运行（`pgrep -a` 均无输出）。
- 含义：用户自建的 user 级服务（livesync-cli 等）在本次启动后尚未被恢复——它们依赖 `/home/hatch/boot-restore.sh` 手工/触发执行（见 service-inventory E152–E154），当前状态与该脚本「未运行」一致。

## 3. 监听端口与 Socket

### E134 — TCP/UDP：零监听
- `ss -tlnp` 与 `ss -ulnp` 输出均为空表头：**客户机内没有任何 TCP/UDP 监听端口**。所有对外通信不经由客户机内网络监听完成（与 E140 的 socket 路径型 env 互相印证）。

### E135 — 平台 Unix Socket 清单（ss -xlnp 已验证）
| Socket 路径 | 推断职责 | 备注 |
|---|---|---|
| `/run/hatch/sandbox-api/api.sock` | Sandbox API（agent 与平台的主接口） | env `JARVIS_SANDBOX_API_SOCK`/`HATCH_API_SOCKET` 对应 |
| `/run/hatch/sandbox/space-inference.sock` | 推理（模型调用）代理 | env `JARVIS_INFERENCE_PROXY_SOCK` 对应 |
| `/run/hatch/sandbox/space-web-search.sock` | Web 搜索能力代理 | — |
| `/run/hatch/sandbox/space-privileged.sock` | 特权操作代理 | 与 privsep 层呼应 |
| `/run/hatch/sandbox/space-media.sock` | 媒体生成/处理代理 | — |
| `/run/hatch/noded/{control,ephemeral,http-api}.sock` | 节点守护（noded）三件套 | 目录列表已验证 |
| `/run/hatch/auth/authd.sock` | 认证守护 | env `JARVIS_AUTHD_SOCK` 对应 |
| `/run/hatch/telemetry/{telemetry,bugreport}.sock` | 遥测/故障报告 | 另有 `scuba` 子目录 |
| `/run/hatch/blob-proxy/blob.sock` | 大对象（blob）代理 | — |
| `/run/hatch/upload-store/store.sock` | 上传存储服务 | 另有 `publisher-root` 子目录 |
| `/run/hatch/privsep/*.sock` | 每个连接器一个 socket（如 `adobe-connector-cli.sock`、`aftership.sock` 等，数十个） | 连接器 CLI 经 privsep 代理执行 |

### E136 — systemd 自身 Unix Socket
- `/run/systemd/private`、`/run/systemd/userdb/io.systemd.DynamicUser`、`/run/systemd/io.systemd.ManagedOOM`、journal 系列 socket，由 PID 1/journald 持有（ss 输出 users 字段已验证）。

## 4. 平台运行时目录（/run/hatch，tmpfs 易失）

### E137 — 子目录清单（ls 已验证）
`auth/`、`blob-proxy/`、`browser-broker-liveness/`、`cell-anchors/`、`egress-tls/`、`noded/`、`privsep/`、`resume/`、`runtime-cell/`（空）、`sandbox/`、`sandbox-api/`、`telemetry/`、`upload-store/`，及根级 `overlay/`（根 fs upper 所在）。

### E138 — egress（出站）TLS 材料
- `/run/hatch/egress-tls/` 含 `ca-bundle.pem` 与 `hatch-egress-ca.pem`；`/run/hatch/cell-anchors/` 含同一 `hatch-egress-ca.pem`。结合 env 中全局 `HTTP_PROXY/HTTPS_PROXY/ALL_PROXY` 与各 CA 环境变量（E140），出站流量经平台 egress 代理并使用平台自签 CA 做 TLS 拦截/校验。

### E139 — resume（恢复/交接）工件
- `/run/hatch/resume/` 含：`execution-ready.marker`（内容为时间戳 `2026-12-06T12:10:46.684906994+00:00`，即本次启动后约 21 秒写入）、`handoff-epoch`、`handoff-marker.slot0`、`hotset.manifest`、`hotset.tier1.manifest`、`index.bin`、`pg-clean.proof`、`profile-sync-checkpoint-v2.json`、`rv-identity-ready`、`first-boot-ensure-stamp.json`、`avatar-video-prepared-v1.json`。
- 平台有「热集（hotset）＋交接（handoff）」式恢复机制：持久卷（rv）在新实例启动时经清单校验后快速就绪，`execution-ready.marker` 是可执行状态的就绪信号。这与 hatch-execd.service 的前置条件 `runtime-cell.ready`（service-inventory E148）同属就绪门控家族。

## 5. 平台注入的环境变量（仅变量名，值未记录）

### E140 — JARVIS_* 命名空间（exec 会话 env 变量名列表，已验证）
平台内部代号为 **JARVIS**。与架构直接相关的变量名：
`JARVIS_SANDBOX_API_SOCK`、`JARVIS_INFERENCE_PROXY_SOCK`、`JARVIS_INFERENCE_HOSTNAME`、`JARVIS_MEMORY_SOCK`、`JARVIS_SECURITY_SOCK`、`JARVIS_SENTINEL_HTTP_API_SOCKET`、`JARVIS_DAEMON_EGRESS_APPROVAL_SOCK`、`JARVIS_EGRESS_APPROVAL_ADMIN_SOCK`、`JARVIS_EGRESS_APPROVAL_EVENTS_SOCK`、`JARVIS_STEFI_PROXY_SOCK`、`JARVIS_TELEMETRY_PROXY_SOCK`、`JARVIS_RESCUE_SIGNAL_SOCK`、`JARVIS_AUTHD_SOCK`、`JARVIS_HATCHLING_ID`、`JARVIS_SESSION_ID`、`JARVIS_TIER`、`JARVIS_IS_ASSIGNED`、`JARVIS_REQUEST_MODE`、`JARVIS_CD_CHANNEL`、`JARVIS_CD_PINNED`、`JARVIS_CONNECTOR_FEATURES`、`JARVIS_BIN_DIR`、`JARVIS_HOME`、`JARVIS_USER_TIMEZONE`、`JARVIS_PRESENTATION_LOCALE`、`JARVIS_TOOL_CALL_ID`、`JARVIS_TRACE_CONTEXT`、`JARVIS_FQDN`。
另有 `HATCH_API_SOCKET`。

### E141 — 由 E140 可得的架构事实（推断）
- 存在名为 **Sentinel** 的组件（HTTP API socket）与 egress approval（出站审批）三件套 socket（daemon/admin/events）→ 出站请求有审批/策略环节。
- 存在独立的 memory、security、inference、telemetry 代理 socket → 能力面按域拆分为宿主侧服务，客户机内只留 unix socket 入口。
- 代理环境变量齐全：`HTTP_PROXY/HTTPS_PROXY/ALL_PROXY`（及小写）、`NO_PROXY`、`SSL_CERT_FILE`、`CURL_CA_BUNDLE`、`AWS_CA_BUNDLE`、`GIT_SSL_CAINFO`、`NODE_EXTRA_CA_CERTS`、`NODE_USE_ENV_PROXY`、`REQUESTS_CA_BUNDLE`、`WGETRC`、`PYTHONNOUSERSITE`——全生态工具链被统一导向平台 egress 与平台 CA。
