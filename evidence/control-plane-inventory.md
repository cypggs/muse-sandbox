# 证据：控制面清单（control-plane-inventory）

> 采集时间：2026-12-06 约 13:57–14:05 UTC。方式：只读 `ls`/`ss`/`find`（深度 ≤4）/文档精读。
> 约束执行情况：未连数据库、未读 `~/agents` 内任何文件内容（仅目录与文件名/大小）、未读任何密钥材料、未读 change-signal 文件内容（仅文件名/时间戳/大小）；pi 与 multica 全程排除。
> 前置上下文：process-inventory.md（E127–E141）、filesystem-inventory.md。平台内部代号 JARVIS（E140）。

---

## 1. /run/hatch Socket 与文件全量清单

目录本体：`/run/hatch` 为 tmpfs 易失层，15 个子目录，全部于本次启动 12:10 UTC 创建。权限模型有明显的双轨制（见 E502）。

### E501 — 顶层目录与属主矩阵
| 子目录 | 属主 | 权限 | 内容概要 |
|---|---|---|---|
| `auth/` | nobody:nogroup | 755 | authd.sock + 主机名重载工件 |
| `blob-proxy/` | nobody:nogroup | 755 | blob.sock |
| `browser-broker-liveness/` | nobody:nogroup | 755 | 两个 process-lock 文件（E510） |
| `cell-anchors/` | nobody:nogroup | 755 | hatch-egress-ca.pem（745 B） |
| `egress-tls/` | nobody:nogroup | 755 | ca-bundle.pem（181 KB）+ hatch-egress-ca.pem |
| `noded/` | nobody:nogroup | 755 | control/ephemeral/http-api 三 socket |
| `privsep/` | nobody:nogroup | 755 | **572 个 socket**（E507） |
| `resume/` | root:nogroup | 2770 | handoff/hotset 恢复工件（E139 已录，本轮复核一致，`index.bin` 于 13:56 仍在更新） |
| `runtime-cell/` | nobody:root | 550 | **本轮 ls 被拒（Permission denied）**，客户机侧不可见内部 |
| `sandbox/` | root:root | 2770 | 4 个 space-* socket（E504） |
| `sandbox-api/` | root:root | 755 | api.sock（E503） |
| `telemetry/` | nobody:nogroup | 755 | telemetry.sock、bugreport.sock、scuba/ 子目录 |
| `upload-store/` | nobody:nogroup | 755 | store.sock + publisher-root/（只读挂载外观） |

### E502 — 权限双轨制
- 宿主侧服务创建的 socket 一律 `nobody:nogroup` 属主、`srw-rw-rw-`（0666）：authd、blob、noded 三件套、telemetry、upload-store——即「宿主进程以最小身份在客户机 tmpfs 上投放端点，客户机内任何用户可连」。
- 客户机内进程创建的 socket 为 `root:root`：sandbox-api/api.sock 与 sandbox/ 下 4 个 space-* socket（0666）。
- privsep socket 为 `nobody:root`、`srw-rw----`（0660）：仅 root 组可连，比能力代理更严——连接器代理层是权限收紧的一档。
- 推断：属主/权限差异可作为「端点由哪一侧创建」的取证指纹。

### E503 — sandbox-api
- 实际路径：`/run/hatch/sandbox-api/api.sock`（唯一文件）。与 env `JARVIS_SANDBOX_API_SOCK`、`HATCH_API_SOCKET` 对应（E140），是 agent 工具面与平台控制面的主 RPC 入口。

### E504 — sandbox/ 能力代理四件套
- `space-inference.sock`（模型推理代理，对应 `JARVIS_INFERENCE_PROXY_SOCK`）、`space-web-search.sock`、`space-media.sock`、`space-privileged.sock`。
- 命名统一前缀 `space-`；四者与 api.sock 同为 root 创建，推断由 hatch daemon 在客户机内监听、向宿主侧转发。

### E505 — auth
- `/run/hatch/auth/authd.sock`（对应 `JARVIS_AUTHD_SOCK`）+ `reload-hostname`（49 B 普通文件）+ `.reload-hostname.lock`（0600）。
- 推断：authd 除认证外还承担客户机主机名（FQDN，见 env `JARVIS_FQDN`）的下发/重载通道；验证码等凭据值由 authd 托管（文档侧印证见 E522）。

### E506 — telemetry
- `telemetry.sock`、`bugreport.sock`、`scuba/`（空子目录，750）。Scuba 是 Meta 内部日志/遥测分析系统名——遥测在宿主侧落 Scuba 体系（推断）。另有 env `JARVIS_TELEMETRY_PROXY_SOCK`（E140），路径未在本目录出现，可能指向宿主侧另一端点。

### E507 — privsep：连接器特权分离代理层
- 共 **572 个 socket**。命名两类：
- `<name>-connector-cli.sock`（多数）：连接器 CLI 经 privsep 代理执行，命名与连接器目录一一对应（如 `adobe-connector-cli.sock`、`facebook-cli.sock`、`granola-cli.sock`、`health-cli.sock`）。
- `<name>.sock`：平台/一方服务型（如 `aftership.sock`、`asana.sock`、`github.sock`、`imap-email.sock`、`browser-service.sock`、`builtin-artifacts.sock`、`device-data.sock`、`avatar-media-generation.sock`、`feature-request.sock`、`function-health.sock`、`hatch-gws-auth.sock`、`hatch-gws-cli-fully-isolated.sock`）。
- 特殊项：`asana-identity.sock`、`github-identity.sock` 与对应业务 socket 并存——身份/凭据面与业务面分离成两个端点（推断）；`hatch-gws-cli-fully-isolated` 表明 Google Workspace CLI 有「完全隔离」变体。
- 与 E131（daemon 周期性派生 `privsep-test-fu…` 自检进程）互证：privsep 是活的、被自检的层，不是静态摆设。

### E508 — noded 三件套
- `/run/hatch/noded/{control,ephemeral,http-api}.sock`：节点守护的控制面、临时会话面与 HTTP API 面分离。职责细节，仅记结构。

### E509 — egress 相关端点
- 文件面：`egress-tls/{ca-bundle.pem, hatch-egress-ca.pem}`、`cell-anchors/hatch-egress-ca.pem`（同一 CA 的两个锚点副本，745 B）。
- env 面（E140）：`JARVIS_DAEMON_EGRESS_APPROVAL_SOCK`、`JARVIS_EGRESS_APPROVAL_ADMIN_SOCK`、`JARVIS_EGRESS_APPROVAL_EVENTS_SOCK`——出站审批有 daemon/admin/events 三个角色端点；但这三个 socket 的实际文件路径未在 /run/hatch 下出现，推断位于宿主侧其他挂载点或经 daemon 内部转发。
- 结论：出站不是简单代理转发，而是「TLS 锚点 + 审批工作流（请求/管理/事件）」的受控通道。

### E510 — browser-broker 存活锁
- `/run/hatch/browser-broker-liveness/` 下两个 0 字节锁文件：`cron-browser-broker.process-lock`、`proactivity-browser-broker.process-lock`。
- 事实含量高：平台后台至少有两个常驻角色各自持有一份浏览器代理进程——**cron 执行角色**与 **proactivity（主动投递）角色**；浏览器能力在后台任务里是按角色隔离的独立 broker，而非共享一个。

### E511 — env 声明但 /run/hatch 下无对应文件的 socket
- `JARVIS_MEMORY_SOCK`、`JARVIS_SECURITY_SOCK`、`JARVIS_SENTINEL_HTTP_API_SOCKET`、`JARVIS_STEFI_PROXY_SOCK`、`JARVIS_RESCUE_SIGNAL_SOCK` 在 env 中声明，但 /run/hatch 树内无同名文件。推断：这些端点或在宿主侧路径（如 JARVIS_HOME 下）、或按需创建、或经 api.sock 多路复用。Sentinel（哨兵）+ rescue signal（救援信号）+ security 三者构成安全/监管面（推断）。

---

## 2. 数据库落点：PostgreSQL 证据链

### E512 — 就绪标记
- `~/.postgres-ready`：6 字节普通文件，内容为 `ready\n`，属主 nobody:nogroup，mtime 2026-11-02。即宿主侧在 PG 就绪后投放的标记文件，家目录侧以「文件存在性」做就绪门控。

### E513 — 本机无 PG 进程、无 PG socket
- `pgrep postgres/postmaster` 无结果；`ss -xlnp` 无 `.s.PGSQL.*`；`/var/run/postgresql/` 不存在；`find / -maxdepth 4 -name PG_VERSION` 无命中。

### E514 — 本机 PG 相关遗留路径
- `/var/lib/hatch/postgres/`：目录存在但属主 nobody:nogroup、权限 `d---------`（000），客户机 root 也不可列、du 读数为 0——是一个被完全封死的占位/挂载点外观。
- `/opt/hatch-image/bin/postgres-initdb-cow`：镜像内含 initdb 的 CoW（写时复制）变体工具——镜像构建期或首启期曾用它初始化数据目录（推断）。

### E515 — resume 中的 PG 工件
- `/run/hatch/resume/pg-clean.proof`（14,280 B，nobody 属主，本次启动 12:10 写入）：交接流程包含「PG 已干净关闭」的证明工件，与 hotset/handoff 清单并列（E139）。

### E516 — DB 落点判断
- 证据组合：无本地进程 + 无本地 socket + 数据目录被封死 + 就绪靠宿主投放标记 + 交接需 pg-clean 证明 → **PostgreSQL 本体运行在客户机之外（宿主侧/外部服务），客户机内的应用经 sandbox-api 或代理 socket 间接访问，本机不持有可直连的 PG 端点**。`/var/lib/hatch/postgres` 更像为「同一镜像可本地化部署」保留的封存路径，或外部卷的锚点。DB 的具体拓扑（单实例/共享/每用户分库）。

---

## 3. 变更信号机制：~/.hatch-db-change-signals/

### E517 — 文件命名模式
- 当前共 **76 个文件**，全部为同一表：`spaces.catalog.<epoch_ms>.<seq>[.<hash16>]`。
- 例：`spaces.catalog.1796483356770.1325.fc115c3f5c79bd10`（毫秒级时间戳、单调递增序号 1325、16 位十六进制哈希后缀；早期文件无哈希后缀，Nov 3 起出现）。
- 文件大小 61–64 B，权限 0660 root:root；目录权限 `drwxrwxrwt`（1777+setgid 外观），属平台与客户机共享投放区。
- 时间分布：2026-09-28 至 2026-12-05，成簇爆发（同分钟多条、序号连续），与 spaces 目录变更事件同步。

### E518 — 机制推断
- 这是**文件型 CDC（变更数据捕获）/唤醒通道**：DB 中 `spaces.catalog` 表每次变更 → 宿主侧在该目录落一个以「表名+时间戳+序号」命名的小文件 → 客户机侧（或宿主侧监视器）以目录轮询/inotify 感知变更并被唤醒处理，避免 DB 轮询。
- 序号单调 + 哈希后缀（后期加入）支持「不重不漏」的对账：序号查漏、哈希验同一批次。
- 本轮只观察到 `spaces.catalog` 一张表的信号——或该用户的库中只有这张表走此通道，或其他表的信号已被消费清理。目录 mtime 停在 Dec 5 15:09，与最近一次 spaces 变更一致。

---

## 4. Agent 记录结构：~/agents/

### E519 — 目录总体
- 共 **2043 个**子目录（第一轮记录为 2037，仍在增长），命名 100% 为 `agent-<uuid v4>`（`ls | grep -vc '^agent-'` = 0，无一例外）。目录属主 root:nogroup、权限 `drwxrws---`（setgid）。
- 抽样目录 `agent-0026ebe6-…`（2026-10-12 创建）一层结构：仅一个 `sessions/` 子目录，无状态文件/锁文件在顶层。

### E520 — sessions/ 构成模式
- `sessions/<uuid>.jsonl`（847,101 B）：与 agent uuid 同名的 JSONL 会话转录文件。
- `sessions/sessions.json`（13,379 B）：会话索引/元数据文件。
- 推断：每个 agent 记录 = 一个目录，内部以 JSONL 追加写保存完整会话转录 + 一个 JSON 索引；这是**运行时 agent 执行记录的文件型落盘**，与 DB（E516）分工——转录大对象走文件、结构化状态走 DB（推断）。2043 个目录说明该目录是全量历史 agent 运行的档案层，非仅当前会话。

---

## 5. 平台文档证据（~/docs/）

### E521 — muse.md：产品与模型分工
- 产品：Muse（Meta），2026-09-08 上线；每用户一台专属计算机、一名专属 agent，严格个人、无群聊。
- 模型分工（与控制面直接相关）：**Muse Wonder 承担主对话、artifact 构建、定时运行（scheduled runs）、子代理与后台工作**；免费档跑 Muse Spark。调度与后台执行在模型层即与前台对话同级。
- 数据导出位于 App 的 Settings > Data Controls（细节在 privacy-and-credentials.md）；用户批准动作时 App 展示审批卡，agent 看不到卡片布局——审批 UI 在控制面客户端侧，agent 侧只收到结果。

### E522 — connectors.md：连接器权限模型
- 能力面 = 文档面：连接器能做什么，**以其 skill 文档列出的命令为唯一边界**，未文档化的命令不存在；连接状态必须当回合用 status 命令实测，不许凭记忆。
- 权限三层分离：①连接器 skill 的命令集；②用户在设置中对单个读/写动作的 Allow/Ask/Deny（与服务商 OAuth scope 相互独立，方法级 default 覆盖动作组 default）；③OAuth scope 本身（manifest.yaml 声明可接受 scope）。`connector_rate_limited` 带 `retry_after_seconds`，且 `terminal_for_attempt: true` 时本次尝试必须终止——限流是控制面协议的一部分。
- 凭据流：验证码等敏感值由 **authd 托管**，工具输出中被替换为 `[credential:<uuid>]` 引用，agent 只能把引用交给浏览器任务、不能解出原值——与 E505 的 authd.sock 互证：auth 是独立的凭据保管面。
- 后台同步开关：每个连接器有 Background sync 设置，决定平台后台工作可否使用该连接器——后台/前台权限面分离。

### E523 — chat/scheduling-and-watching.md：三种后台机制
- 机制三分：**Crons**（按时跑 agent 任务，含 runonce 与 interval）、**Hooks**（轻量轮询脚本，命中条件才唤醒 agent；脚本在 `~/hooks/scripts/`、状态在 `~/hooks/state/`，新 hook 默认禁用、无连接器凭据）、**systemd services**（常驻程序，用客户机 systemd 托管）。
- 关键控制面事实：**投影文件是只读副本**——工作区里的 schedule 投影文件改了不生效，必须经 cron 工具按 id 改并回读确认（与 E525 的 cron.d 投影互证）。
- 运行时托管恢复：saved jobs、subagents、crons、artifacts 与可恢复 agent 工作由 runtime 负责替换后恢复；自定义程序需自备恢复路径。客户机 systemd 只到 minimal `default.target`，非常规 multi-user.target。
- 恢复协议：先读持久期望状态、逐组件独立对账、检查点原子写、外部动作先对账回执再重试——控制面有明确的「期望状态 + 对账」模型。

### E524 — self_improvement.md：后台自改进作业清单
- 平台在对话之外运行同 agent 的自改进作业（agent 不可调度、不可见其执行）：**Memory upkeep**（约每小时，有新信号时，把新对话整合进 MEMORY.md，新声明覆盖旧声明，`~/memory/` 留全量轨迹）、**Relationships**（约每小时，维护 people/groups 页）、**Idea curation**（每日）、**Studying**（每日/隔夜，为 Goals 做调研简报与进度提醒）、**Dreaming**（每夜，复盘对话、写 `~/dreams/` 反思与对齐综合）、**Skill review**（每日，从重复工作流中学习新 skill 存 `~/workspace/custom-skills/` 并标 learned，无效的退役）、**Quiet-moment pass**（长对话静默后的有界扫描，每日数次）。
- 这些作业的产物全部落在家目录文件树（memory/dreams/custom-skills），与 E520 的文件型档案层同构；其运行记录可经 muse.db 追溯（run/step/handoff/mailbox/message 记录链）。

### E525 — data-handling.md：数据使用与审查
- 本机为 **Secure VM**（原称 standard VM）：用户与 agent 的交互与动作**可能被 Meta 记录与审查**（安全、安保、调试、产品改进），对话非端到端加密；Secure VM 上的对话会用于 AI at Meta 的开发，用户可在 Settings > Data Controls 选择退出；数据不与 Meta 广告系统共享。
- 对照 **Confidential VM**：内容在硬件 TEE 内处理、持久存储用客户自有密钥加密，Meta 只能收到运维元数据（健康、时序、成败码，可含账号/VM 标识），内容不用于训练。
- 用户控制面：Settings > Data Controls 提供导出与 Reset（永久删除聊天史、文件、活跃任务）；删记忆 ≠ 删全部记录。
- 数据来源面：既往对话、保存的记忆、工作区文件/artifact、已连接的 Meta 账号与第三方服务、配对设备——与本报告的 socket/连接器面（E507）是同一访问面的两面。

---

## 6. 定时与后台：本机可见的平台级调度痕迹

### E526 — cron 投影目录 ~/workspace/cron.d/
- 结构：按周期分桶 `secondly/ minutely/ hourly/ daily/ weekly/ monthly/ yearly/ runonce/` + `_archive/` + `_invalid/`。
- 文件命名：`<job-slug>__<kind>@<spec>.md`，如 `heartbeat__interval@30m.md`（minutely 桶）、`ai-news-daily-refresh__daily@08:30:00.md`、`cua-cloud-export-reminder__runonce@2026-10-15T09:30:00.md`（daily/runonce 桶）。
- 与 E523 文档互证：这些是**只读投影**，真实调度状态在控制面 DB 中，文件只是给 agent/用户看的镜像；`_invalid/` 桶证明投影生成前有校验环节。

### E527 — goal 绑定的 cron 投影
- `~/workspace/goals/<goal-slug>/crons/` 在数十个 goal 目录下普遍存在（ai、tombkeeper、kimi-api、deepseek-api、aws-account-setup 等）——cron 作业在数据模型上归属 goal（owner），与文档「goal-owned cron」一致。另有 `~/workspace/scheduler/daily/` 一层空架子目录（仅 daily 一桶），用途。

### E528 — 后台角色与浏览器的绑定
- E510 的两个 process-lock（cron / proactivity）+ E526 的投影 + E524 的自改进作业，三者拼出后台执行面的角色清单：**cron 执行器、proactivity 投递器、自改进作业群**，各自独立运行，其中前两者各持有独立的 browser broker 实例（推断：为隔离登录态/并发而按角色拆分）。

### E529 — 家目录其他平台痕迹
- `~/.agents/skills/`：家目录级 skills 目录（与 workspace/custom-skills 并存的第二技能根）。
- `~/agents` 目录本身 mtime 为采集当日 13:57——agent 档案层在持续写入（与 E519 的数量增长互证）。

---

## 7. 本轮未知项

- E509/E511 中审批、memory、security、sentinel、stefi、rescue 等 socket 的实际文件路径与协议。
- E516 中 PG 的外部拓扑与访问路径（经哪个代理、什么协议）。
- E518 中 change-signal 的消费者是谁（客户机内进程还是宿主侧监视器）、消费后是否删除。
- runtime-cell/ 目录（E501）内部完全不可见。
- noded 三个 socket 的具体协议分工（E508）。
