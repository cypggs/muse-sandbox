# 06 控制平面与 API

> 证据基线：control-plane-inventory（E501–E529）、process-inventory（E127–E141）、service-inventory（E142–E156）、network-inventory（E301–E324）、filesystem-inventory（E201–E248）、product-surface-inventory（E601 起，文档证据）。
> 置信度标注：**已验证**＝本机命令/文件直接观察；**高可信推断**＝多项证据交叉支持；**未知**＝无足够证据。凡涉及文档面的结论均注明「文档证据」，与 VM 内实测严格分开。
> 平台内部代号 **JARVIS**（E140），客户机内产品层为 Muse（E521）。pi agent 与 multica daemon 为用户自装，全文排除。

---

## 0. 控制面总览（已验证骨架）

客户机内的控制面呈现一个清晰的二分结构：

- **宿主侧服务群**：以最小身份 `nobody:nogroup` 在客户机 tmpfs 上投放 Unix Domain Socket（UDS）端点，客户机内任何用户可连（0666）。包括 authd、blob-proxy、noded、telemetry、upload-store（E501、E502）。
- **客户机内进程群**：以 `root:root` 创建 socket，包括 sandbox-api 与四个 space-* 能力代理（E502、E503、E504）。
- **进程托管不在客户机 systemd 手里**：PID 1 是极简 systemd（仅 journald 常驻，E127、E128、E142），平台主体 hatch daemon（PID 706）与 hatch-execd（PID 800）的 PPID 均为 0，由 PID 命名空间之外的 runtime cell 管理方直接置入，二者都带参数 `--runtime-cell-leader=2827` 向宿主侧 cell leader 注册（E129、E130）。
- **网络面为零**：客户机内 TCP/UDP 监听为零（E134、E304），平台内部通信几乎全部走 `/run/hatch/` 下的 UDS（E135、E313、E314）。一切 HTTP(S) 出站被收口到网关代理（E309、E311）。
- **数据库不在客户机内**：PostgreSQL 本体在机外，客户机只持有就绪标记与交接证明（E512–E516，详见 07 章）。

一句话概括：**控制面的真实主体在宿主侧，客户机内只保留 socket 入口、能力代理与两个由 cell 外部托管的原生进程；客户机更像一个被投放了端点的执行现场，而不是控制面本体。**

---

## 1. hatch daemon（运行时本体）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 平台运行时本体：客户机内最大的常驻进程（RSS 约 371–387 MB、24 线程、VmSize 约 1.98 GB），系统启动后 3 秒即拉起（12:10:28 UTC）。是能力代理 socket 的推定监听者与 privsep 自检的派生者 | E129（已验证）；监听归属为高可信推断（E504） |
| 输入 | 宿主侧 runtime cell leader（编号 2827）的管理指令；经 sandbox-api 进入的 agent 工具面请求（推断） | E129、E503 |
| 输出 | 派生 privsep 自检进程（E131）；维护 `/run/hatch/sandbox/` 下 space-* 端点与 `/run/hatch/sandbox-api/api.sock`（推断）；周期性更新 resume 工件（`index.bin` 在采集时仍在更新，E501） | E131、E501、E504 |
| 依赖 | runtime cell leader（宿主侧）；erofs 只读镜像中的 `/opt/hatch/bin/hatch` 二进制（E212、E213） | E129、E212 |
| 通信方式 | 完整命令行 `/opt/hatch/bin/hatch daemon --runtime-cell-leader=2827`；对外经 UDS（E135）；其 HTTP API socket 由 env `HATCH_API_SOCKET=/run/hatch/daemon/http-api.sock` 声明（E313） | E129、E313 |
| 状态存储 | 自身状态主要在进程内存与 `/run/hatch/resume/` 交接工件（tmpfs 易失 + btrfs 持久子卷混合，E205、E139）；持久状态在机外 DB（E516） | E139、E205、E516 |
| 异常处理 | 客户机 systemd 不托管它（E142），其重启/看护由 cell 外部管理方负责——具体看门狗与重启策略**未知**；`/proc/706/exe` 与 `cwd` 的 readlink 返回空（不同 mount 命名空间或 hidepid 类机制），仅记录现象不推断实现 | E129、E142 |

补充：daemon 还出现在 privsep worker 的命名空间视图中（pid 706，`hatch daemon --runtime-cell-leader=2827`，E305），说明它跨命名空间可见、是 cell 级而非某个 worker 私有的进程。

## 2. hatch-execd（命令执行守护）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 承接 agent 的 exec 工具调用并实际执行 shell 命令：侦察会话的全部 bash 子进程 PPID 均为 800。极轻量（RSS 约 4.1 MB、2 线程） | E130（已验证） |
| 输入 | 经工具面下发的命令执行请求（通道推断为 daemon 转发或直连其 socket） | E130、E148 |
| 输出 | 子进程的 stdout/stderr/退出码回传调用方；子进程直接派生在客户机 PID 命名空间内 | E130 |
| 依赖 | runtime cell leader（同带 `--runtime-cell-leader=2827`）；systemd 备用路径要求 `/opt/hatch/runtime-cell/runtime-cell.ready` 就绪文件先行存在 | E130、E148 |
| 通信方式 | 当前活实例由 cell 外部直接拉起；仓库内另有完整的 systemd socket 激活定义（`ListenStream=/run/hatch/execd/execd.sock`，SocketMode=0600），侦察时 unit 与 socket 均为 inactive——即存在两条启动路径，当前生效的是外部托管路径，二者关系为高可信推断（备用/标准路径之分） | E148 |
| 状态存储 | 无自有持久状态（推断）；执行现场即客户机文件系统 | — |
| 异常处理 | systemd 路径定义了 `Restart=always`、`RestartSec=1`、`LimitNOFILE=65535`（E148）；当前外部托管路径的重启策略**未知** | E148 |

设计要点：execd 与 daemon 分离成两个进程，且 execd 刻意做得极小（4 MB 级），把「执行不可信命令」这一最危险的职能从 380 MB 的控制面本体中拆出——这是攻击面最小化的典型切分（分析判断，依据 E129/E130 的体量与职责对照）。

## 3. sandbox-api（agent 工具面主 RPC 入口）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | agent 工具面与平台控制面的主 RPC 入口，路径 `/run/hatch/sandbox-api/api.sock`（目录内唯一文件） | E503（已验证） |
| 输入 | agent 运行时（主对话/子代理/后台工作）的工具调用请求 | E503、E521 |
| 输出 | 向各能力域的转发与结果回传；推断它同时是 env 中声明但未见实体文件的若干端点（memory/security/sentinel 等）的多路复用入口之一 | E511（推断） |
| 依赖 | env 双名声明 `JARVIS_SANDBOX_API_SOCK` 与 `HATCH_API_SOCKET` 指向同一路径（E135、E140、E313）；监听者推断为 hatch daemon | E503、E504 |
| 通信方式 | UDS，`root:root` 属主、0666——属「客户机内进程创建」一轨（见 §12） | E502 |
| 状态存储 | 无状态入口（推断）；状态在后端服务与机外 DB | E516 |
| 异常处理 | **未知**（无协议级文档或抓包证据） | — |

## 4. authd（认证与凭据保管面）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 认证守护进程：托管凭据类敏感值，并承担客户机主机名（FQDN）的下发/重载通道 | E505；凭据托管为文档证据（E522） |
| 输入 | 认证请求；宿主侧的主机名重载触发（目录内有 `reload-hostname` 49 B 普通文件与 `.reload-hostname.lock` 0600 锁文件） | E505 |
| 输出 | 认证结果；工具输出中敏感值被替换为 `[credential:<uuid>]` 引用，agent 只能传递引用、不能解出原值（文档证据） | E522 |
| 依赖 | socket 路径 `/run/hatch/auth/authd.sock`，env `JARVIS_AUTHD_SOCK` 对应；属主 `nobody:nogroup`——宿主侧投放一轨 | E501、E505、E313 |
| 通信方式 | UDS；主机名重载走「文件 + 锁文件」的旁路信号（已验证文件存在，协议细节为推断） | E505 |
| 状态存储 | 凭据本体在 authd/宿主侧保管，不落客户机文件系统明文（文档证据 E522）；客户机侧另有 `/etc/hatch/credentials` 只读 tmpfs 挂载存在，本研究未读取其内容（E323） | E522、E323 |
| 异常处理 | **未知** | — |

要点：authd 把「凭据保管」做成独立面，是整个控制面里安全分工最明确的一块——agent 运行时全程只接触引用（`[credential:<uuid>]`），这一设计与连接器权限模型（E522）互为表里。

## 5. privsep 连接器层（特权分离代理）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 连接器 CLI 的特权分离代理层：每个连接器一个 socket，连接器命令经此代理执行，而非在 agent 进程内直接跑 | E507、E131、E135 |
| 输入 | agent 经工具面发起的连接器命令调用 | E507、E522 |
| 输出 | 命令执行结果；限流时返回 `connector_rate_limited`（含 `retry_after_seconds`，且 `terminal_for_attempt: true` 时本次尝试必须终止）——限流是控制面协议的一部分（文档证据） | E522 |
| 依赖 | 连接器实现与文档位于 `/opt/hatch/connectors`（只读基础层 + 作用域 overlay 动态拼装，E214）与 `/opt/hatch/bin`（257 个 CLI 条目，E213）；能力边界以连接器 skill 文档列出的命令集为唯一准绳（文档证据） | E213、E214、E522 |
| 通信方式 | UDS：`/run/hatch/privsep/` 下共 **572 个 socket**（采集时实数）。命名两类：`<name>-connector-cli.sock`（连接器 CLI 型，多数）与 `<name>.sock`（平台/一方服务型，如 github、imap-email、browser-service、builtin-artifacts、device-data）；另有 `asana-identity.sock`、`github-identity.sock` 与业务 socket 并存——身份/凭据面与业务面拆成两个端点（推断）；`hatch-gws-cli-fully-isolated.sock` 表明 Google Workspace CLI 存在「完全隔离」变体 | E507 |
| 状态存储 | socket 本身在 tmpfs 易失层（E501）；连接状态与 OAuth 授权在宿主侧/机外（文档证据：连接状态必须当回合用 status 命令实测，E522） | E501、E522 |
| 异常处理 | 平台有周期性/触发式自检：daemon 派生 `privsep-test-fu…` 瞬时进程（RSS 约 18.9 MB，采集瞬间恰在运行）——privsep 是「活的、被自检的层」（E131 与 E507 互证）；单个连接器故障的隔离与恢复细节**未知** | E131 |

权限细节：privsep socket 属主 `nobody:root`、权限 0660（仅 root 组可连），是三轨中最严的一档（E502，详见 §12）。

## 6. egress 审批三件套（出站治理面）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 出站流量的策略裁决与审批工作流：不是简单代理转发，而是「TLS 锚点 + 审批（请求/管理/事件）」的受控通道 | E509 |
| 输入 | 出站连接请求；审批决定（用户在 App 审批卡上的 Allow/Deny 为文档证据，E521、E610） | E509、E610 |
| 输出 | 放行/拒绝（实测旁证：用户自建长连接服务曾被出口代理以 403 拒绝并立即退出，E317）；审批事件流 | E317 |
| 依赖 | 网关侧正向代理 `hatch-egress-proxy:3128`（即 veth 对端网关 198.19.0.1，E307、E309）；TLS 信任根 `hatch-egress-ca.pem`（745 B）有两处锚点副本：`egress-tls/` 与 `cell-anchors/`，另有 `ca-bundle.pem`（181 KB）（E509、E138） | E307、E309、E509 |
| 通信方式 | env 声明三个角色端点：`JARVIS_DAEMON_EGRESS_APPROVAL_SOCK`（daemon 侧）、`JARVIS_EGRESS_APPROVAL_ADMIN_SOCK`（管理侧）、`JARVIS_EGRESS_APPROVAL_EVENTS_SOCK`（事件侧）；另有 Sentinel 的 HTTP API socket `JARVIS_SENTINEL_HTTP_API_SOCKET`（E141、E313）。但这三个审批 socket 的实际文件路径未在 `/run/hatch` 树内出现，推断位于宿主侧其他挂载点或经 daemon 内部转发 | E509、E141、E313 |
| 状态存储 | 审批策略与记录在宿主侧（推断）；客户机侧仅见 CA 锚点文件 | E509 |
| 异常处理 | 代理拒绝以 HTTP 403 形式即时生效（E317，已验证的用户侧实测）；审批超時/默认拒绝策略细节**未知** | E317 |

旁证链：全生态工具链的 CA 环境变量（`SSL_CERT_FILE`、`CURL_CA_BUNDLE`、`AWS_CA_BUNDLE`、`GIT_SSL_CAINFO`、`NODE_EXTRA_CA_CERTS` 等）被统一导向平台 egress 与平台 CA（E141、E309），且实测出站流量 100% 经网关代理、无直连公网连接（E311、E312）。出站 TLS 拦截/重签能力为文件名 + 变量体系支持的推断，未做 TLS 层实测（E310）。

## 7. browser broker（浏览器代理）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 为浏览器任务提供受控的浏览器执行面；平台二进制 `/opt/hatch/bin/browser-broker` 与 `browser-service` 并存，privsep 中有 `browser-service.sock` | E213、E507 |
| 输入 | 浏览器任务（导航、点击、表单等）——任务派发细节属文档面（browser.md，未在本轮展开） | E213 |
| 输出 | 任务执行结果与页面状态回传 | —（推断） |
| 依赖 | 定制 Chromium 本体 `/opt/meta-chromium`（约 460 MB，含 SwiftShader 软件渲染栈，E219）；浏览器用户配置目录在客户机内仅见很薄的配置面（`~/.config/chromium` 仅 Crash Reports，E245）——真实浏览器会话主要不在本客户机进程视图内 | E219、E245 |
| 通信方式 | 存活信号走文件锁：`/run/hatch/browser-broker-liveness/` 下两个 0 字节 process-lock 文件 | E510 |
| 状态存储 | 登录态/Profile 的落点**未知**（客户机内未见成规模的 Profile 数据，E245） | E245 |
| 异常处理 | 以 process-lock 文件做存活探测（已验证文件存在）；锁的持有/超时/回收协议**未知** | E510 |

关键发现（E510）：两个锁文件分别属于 **cron 执行角色**（`cron-browser-broker.process-lock`）与 **proactivity 主动投递角色**（`proactivity-browser-broker.process-lock`）——平台后台至少有两个常驻角色各自持有一份独立的 browser broker 实例。浏览器能力在后台任务里是**按角色隔离**的，而非全局共享一个实例（高可信推断：为隔离登录态与并发冲突）。

## 8. telemetry（遥测与故障报告）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 遥测上报与故障报告的客户机侧入口：`telemetry.sock`、`bugreport.sock` 两个端点，加一个 `scuba/` 子目录（750 权限） | E506、E135 |
| 输入 | 客户机内各组件的遥测事件与 bug 报告 | E506 |
| 输出 | 向宿主侧汇聚；Scuba 是 Meta 内部日志/遥测分析系统名，推断遥测在宿主侧落 Scuba 体系 | E506（推断） |
| 依赖 | env 另有 `JARVIS_TELEMETRY_PROXY_SOCK` 声明，其路径未在本目录出现，可能指向宿主侧另一端点 | E506、E140 |
| 通信方式 | UDS，属主 `nobody:nogroup`（宿主投放一轨）；`ss -x` 快照中 telemetry.sock 有多条活跃 ESTAB 连接（E314） | E502、E314 |
| 状态存储 | 客户机侧不落盘（scuba/ 子目录为空）；数据在宿主侧（推断） | E506 |
| 异常处理 | **未知** | — |

数据治理注记（文档证据）：本机为 Secure VM，用户与 agent 的交互与动作可能被 Meta 记录与审查，对话非端到端加密；Confidential VM 则在硬件 TEE 内处理、Meta 仅收到运维元数据（E525）。这解释了 telemetry 面为何是控制面的常设组件而非可选插件。

## 9. space-* 能力代理（模型与媒体能力面）

| 维度 | 内容 | 证据/置信度 |
|---|---|---|
| 职责 | 四个能力代理：`space-inference.sock`（模型推理）、`space-web-search.sock`（Web 搜索）、`space-media.sock`（媒体生成/处理）、`space-privileged.sock`（特权操作，与 privsep 层呼应） | E504、E135 |
| 输入 | agent 的推理/搜索/媒体/特权调用请求 | E504 |
| 输出 | 模型回复、搜索结果、媒体产物、特权操作结果（按端点分工，细节未抓包，属结构推断） | E504 |
| 依赖 | 与 api.sock 同为 `root:root` 创建，推断由 hatch daemon 在客户机内监听、向宿主侧转发；推理端点对应 env `JARVIS_INFERENCE_PROXY_SOCK`——但注意路径口径差异：env 声明为 `/run/hatch/proxy/inference.sock`（E313），文件系统实见为 `/run/hatch/sandbox/space-inference.sock`（E504），两条路径并存，关系**未知**（可能是不同命名空间视图或别名） | E313、E504 |
| 通信方式 | UDS，0666 | E502 |
| 状态存储 | 无状态代理（推断）；模型侧状态在宿主服务 | — |
| 异常处理 | **未知** | — |

命名学注记：四个端点统一 `space-` 前缀，与产品面的 Spaces（web artifact）概念同名不同物——此处是能力代理命名，不要混淆（依据 E504 与 E605 对照）。

## 10. 调度面：cron / hook / systemd 三层

平台的「定时与后台」不是单一机制，而是三层分工（文档证据 E523 为骨架，本机文件为实证）：

### 10.1 控制面 cron（真实调度层）

- **职责**：按时运行 agent 任务（runonce 一次性与 interval/daily 等周期型），以及 goal 绑定的定时任务（goal-owned cron）。
- **状态存储**：真实调度状态在控制面 DB 中；客户机工作区里的 `~/workspace/cron.d/` 是**只读投影**——按周期分桶（secondly/minutely/hourly/daily/weekly/monthly/yearly/runonce + `_archive/` + `_invalid/`），文件命名 `<job-slug>__<kind>@<spec>.md`（如 `heartbeat__interval@30m.md`）。改投影文件不生效，必须经 cron 工具按 id 修改并回读确认（E523、E526）。
- **输入/输出**：输入为用户/agent 经工具创建的作业定义；输出为按期触发的 agent 运行，其记录可经 muse.db 追溯（E524）。
- **校验环节**：`_invalid/` 桶的存在证明投影生成前有校验，不合格定义被分流而非静默丢弃（E526）。
- **归属模型**：`~/workspace/goals/<goal-slug>/crons/` 在数十个 goal 目录下普遍存在，cron 作业在数据模型上归属 goal（E527）。
- **异常处理**：投影与 DB 不一致时以 DB 为准、投影只读（E523）；作业失败的重试策略**未知**。

### 10.2 hooks（事件唤醒层）

- **职责**：轻量轮询脚本，命中条件才唤醒 agent；脚本在 `~/hooks/scripts/`、状态在 `~/hooks/state/`；新 hook 默认禁用、且无连接器凭据（文档证据，E523）。
- **定位**：与 cron 的区别是「事件驱动 vs 时钟驱动」；hook 本身不含 agent 智能，只做廉价的条件探测（E523）。

### 10.3 客户机 systemd（常驻程序层）

- **职责**：托管常驻程序（文档证据 E523）。但本机实测显示客户机 systemd 被刻意压到极简：244 个单元中实质 running 的只有 journald，平台相关仅 `hatch-git-guard.service`（exited 的 oneshot，E144）与 `home-assistant-ensure.timer`（每分钟触发的巡检，E147）处于 active（E142）。
- **平台钩子实例**：`hatch-git-guard` 用 `dpkg-divert` 把全机 git 劫持到 `hatch-git` 包装器，后者按「仓库文件不能选择要运行的代码」的规则过滤 git config 钩子键——这是控制面伸进客户机的供应链防线（E144、E145）。`hatch-ca-trust.service/.path`（enabled，侦察时 inactive）负责把 egress CA 注入系统信任库（E146）。
- **用户级 systemd 不常驻**：`/run/user/0` 在侦察时不存在，`systemctl --user` 无总线；user 级服务依赖手工重建总线后才能跑，重启即消失（E152）。这直接证明平台不把 user manager 当作可靠托管层。
- **客户机 cron 守护不存在**：无 cron 进程、无用户 crontab、`/etc/cron.d` 仅发行版自带项——平台周期性工作走宿主侧调度与 systemd timer，不经客户机 cron（E156）。

## 11. 七类自改进作业（平台后台的「同体」运行）

文档证据（E524）：平台在对话之外运行**同一个 agent** 的自改进作业，agent 本身不可调度、也看不见其执行。共七类：

| 作业 | 节奏（文档） | 产物落点 |
|---|---|---|
| Memory upkeep（记忆维护） | 约每小时，有新信号时 | 把新对话整合进 `MEMORY.md`，新声明覆盖旧声明；`~/memory/` 留全量轨迹 |
| Relationships（关系维护） | 约每小时 | `~/memory/people/`、`~/memory/groups/` 页面 |
| Idea curation（想法策展） | 每日 | Ideas 面数据 |
| Studying（研学） | 每日/隔夜 | 为 Goals 做调研简报与进度提醒 |
| Dreaming（梦境复盘） | 每夜 | `~/dreams/` 反思与对齐综合 |
| Skill review（技能评审） | 每日 | 从重复工作流中学习新 skill 存 `~/workspace/custom-skills/` 并标 learned，无效的退役 |
| Quiet-moment pass（静默扫描） | 长对话静默后，每日数次，有界 | 有界扫描产物 |

控制面意义有三点：

1. **执行角色与前台分离**：结合 E510/E528，后台执行面至少包含 cron 执行器、proactivity 投递器、自改进作业群三类角色，其中前两者各持有独立 browser broker；自改进作业是否独立角色**未知**。
2. **产物全部文件化**：七类作业的产物都落在家目录文件树（memory/dreams/custom-skills），与 `~/agents` 档案层同构（E524、E520）——后台智能的状态外化方式是文件，不是私有 DB 表（至少产物层如此）。
3. **可追溯性**：这些作业的运行记录可经 muse.db 的 run/step/handoff/mailbox/message 记录链追溯（E524），说明控制面 DB 中存在统一的运行记录模型（详见 07 章）。

另有 proactivity（主动投递）管线（文档证据 E647）：每期最多 8 条、以独立聊天消息逐项到达，节奏自调（普通投递每天至多 2 次），且能在用户已给指令内新增/调整/修复用户的定时任务——即主动面与调度面（§10.1）存在写耦合。

## 12. 专节：Socket 权限双轨制——控制面的取证指纹

这是本轮取证中最具判别力的结构性发现（E502）：

| 轨 | 属主 | 权限 | 成员 | 含义 |
|---|---|---|---|---|
| 宿主投放轨 | `nobody:nogroup` | 0666（`srw-rw-rw-`） | authd、blob-proxy、noded 三件套、telemetry、upload-store | 宿主进程以最小身份在客户机 tmpfs 上投放端点，客户机内任何用户可连——**可用性优先，身份靠协议层而非文件权限** |
| 客户机原生轨 | `root:root` | 0666 | sandbox-api/api.sock、sandbox/ 下四个 space-* socket | 由客户机内进程（推断为 hatch daemon）创建监听 |
| 特权收紧轨 | `nobody:root` | 0660（`srw-rw----`） | privsep 全部 572 个 socket | 仅 root 组可连——连接器代理层是权限被刻意收紧的一档 |

推论与用法（高可信推断，E502 原文）：**属主/权限差异可作为「端点由哪一侧创建」的取证指纹**——在任何一次新会话中，仅凭 `ls -l /run/hatch` 就能把端点按创建方三分类，无需进程信息。配套的目录级权限也成体系：`resume/` 与 `sandbox/` 为 root 属主 2770（setgid + 组外不可进），`runtime-cell/` 为 `nobody:root` 550 且本轮 ls 被拒——客户机侧对运行时单元内部完全不可见（E501）。

这套双轨制的设计含义：平台不信任「文件权限」来做真正的访问控制（0666 意味着客户机内拿到任意本地代码执行权的主体都能连上宿主投放端点），真正的授权发生在协议层（连接器三层权限模型，E522）与审批层（§6、E610）。文件权限只承担两件事：把 privsep 这类高危面从「任何用户」收紧到「root 组」，以及给取证留指纹。

## 13. 其他已确认的控制面组件（结构级）

- **noded 三件套**（E508）：`/run/hatch/noded/{control,ephemeral,http-api}.sock`——节点守护的控制面、临时会话面与 HTTP API 面三方分离。仅记结构，协议分工**未知**。
- **blob-proxy**（E501、E135）：`blob.sock`，大对象代理；与 upload-store 分工**未知**。
- **upload-store**（E501、E135）：`store.sock` + `publisher-root/`（只读挂载外观）——上传存储服务，与产品面「上传文件落在 workspace/user 并持久」（文档证据 E637）之间的链路**未知**。
- **gk-proxy**（E314）：`ss -x` 快照中 `/run/hatch/gk-proxy/gk.sock` 的 ESTAB 连接数最多，是 worker 命名空间视角下最繁忙的网关代理端点；其职责（网关密钥？全局网关？）**未知**，仅记存在与繁忙度。
- **env 声明但无实体文件的端点群**（E511）：`JARVIS_MEMORY_SOCK`、`JARVIS_SECURITY_SOCK`、`JARVIS_SENTINEL_HTTP_API_SOCKET`、`JARVIS_STEFI_PROXY_SOCK`、`JARVIS_RESCUE_SIGNAL_SOCK` 在 env 中声明（E140、E313 给出了声明路径，如 `/run/hatch/memory/memory.sock`、`/run/hatch/safety/security.sock`、`/run/hatch/sentinel/…`、`/run/hatch/proxy/stefi.sock`、`/run/hatch/rescue/rescue-signal.sock`），但控制面一轮的 `/run/hatch` 目录清单（E501）中没有 memory/safety/sentinel/proxy/rescue/gk-proxy 这些子目录。两种证据的视角不同（env 声明与 worker 命名空间快照 vs 主 cell 目录清单），可能对应：端点在宿主侧路径、按需创建、经 api.sock 多路复用、或不同命名空间挂载视图不同——**确切落点未知**，但 memory + security + sentinel + rescue 四者构成「记忆/安全/哨兵/救援」监管面的命名证据是成立的（E141、E511）。
- **runtime-cell/**（E501）：550 权限、ls 被拒，客户机侧不可见内部——cell 运行时本体对客户机是黑盒，这是控制面边界的一部分而非取证失败。

## 14. API 面梳理（三层，附证据等级）

### 14.1 VM 内 socket API（实测存在，协议未抓包）

| API 面 | 端点 | 证据等级 |
|---|---|---|
| Sandbox API | `/run/hatch/sandbox-api/api.sock` | 已验证存在（E503、E135）；协议**未知** |
| hatch daemon HTTP API | env 声明 `/run/hatch/daemon/http-api.sock` | env 声明（E313）；实体文件未在主 cell 清单中出现 |
| noded HTTP API | `/run/hatch/noded/http-api.sock` | 已验证存在（E508、E135）；协议**未知** |
| Sentinel HTTP API | env 声明（`JARVIS_SENTINEL_HTTP_API_SOCKET`） | env 声明（E141、E313）；落点未知（E511） |
| 能力代理组 | space-inference / space-web-search / space-media / space-privileged | 已验证存在（E504） |
| 连接器代理组 | privsep 572 个 socket | 已验证存在与命名体系（E507） |

结论：VM 内 API 的**拓扑**是实测的，**协议**（消息格式、版本、错误模型）全部未知——本研究未做任何抓包或主动调用探测。

### 14.2 连接器 CLI（实测存在，文档定界）

- `/opt/hatch/bin` 共 257 个条目：各连接器 CLI、browser-broker、browser-service、builtin-artifacts、remote-storage 等（E213）；连接器文档在 `/opt/hatch/connectors`（E214）。
- 文档级契约（E522）：连接器能做什么以其 skill 文档列出的命令为唯一边界，未文档化的命令不存在；连接状态必须当回合用 status 命令实测；权限三层分离——①skill 命令集 ②用户对单个读/写动作的 Allow/Ask/Deny（与 OAuth scope 独立，方法级 default 覆盖动作组 default）③OAuth scope 本身（manifest.yaml 声明）；每个连接器另有 Background sync 开关，决定后台工作可否使用（E522、E619）。
- CLI 的实际执行经 privsep 代理（§5），即「CLI 是界面，privsep 是执行面」。

### 14.3 文档级 API 概念（仅文档证据，无 VM 内实测）

- **审批面**：用户批准动作时 App 展示审批卡，agent 看不到卡片布局，只收到结果（E521）；审批请求可达手机推送，Android/iOS 通知内可直接 Allow/Deny（E610）。这是控制面与用户之间的核心 API 契约：**单点审批、一次性、永不持久**（以 artifact 发布为例，E634）。
- **权限面**：Settings > Permissions 提供连接器与网站两套默认值及逐条目（artifact/定时任务）专属权限编辑器（E618）；定时任务详情有 View permissions 入口直达其专属权限屏（E612）。
- **设备面**：配对设备广播命令集即其能力全集（如 Android 的 message.send、phone.dial），`device.describe` 先行（E645、E661）——与连接器同构的「文档即边界」模型。
- **运行记录面**：muse.db 提供 run/step/handoff/mailbox/message 记录链的查询能力（E524）——这是 agent 侧可达的控制面可观测 API，属文档/工具面证据，非 VM 内 socket 实测。

## 15. 本章未知项汇总

1. egress 审批三件套、memory、security、sentinel、stefi、rescue 各 socket 的实际文件路径与协议（E509、E511）。
2. PG 的外部拓扑与客户机侧访问路径（经哪个代理、什么协议）（E516，详见 07 章）。
3. change-signal 的消费者身份与消费语义（E518，详见 07 章）。
4. runtime-cell/ 目录内部（E501）。
5. noded 三个 socket 的协议分工（E508）。
6. hatch daemon 的看门狗/重启策略，以及 systemd 版 execd 与外部托管版 execd 的确切关系（E129、E148）。
7. browser broker 的会话/Profile 落点与锁协议（E510、E245）。
8. 全部 socket API 的 wire 协议（§14.1）。
