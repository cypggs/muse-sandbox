# 07 数据存储与状态管理

> 证据基线：control-plane-inventory（E501–E529）、filesystem-inventory（E201–E248）、network-inventory（E301–E324）、process-inventory（E127–E141）、service-inventory（E142–E156）、product-surface-inventory（E601 起，文档证据）。
> 置信度标注：**已验证**＝本机命令/文件直接观察；**高可信推断**＝多项证据交叉支持；**未知**＝无足够证据。
> 约束：本章未读取任何凭证值、未连数据库、未读 `~/agents` 内文件内容（仅目录与文件名/大小）、未读 change-signal 文件内容（仅文件名/时间戳/大小）。pi 与 multica 全程排除。

---

## 0. 存储地形总览（先给结论）

这套系统的状态分布在**四层**介质上，分工明确（E202、E205、E207、E212、E516）：

| 层 | 介质 | 装什么 | 生命周期 |
|---|---|---|---|
| 只读镜像层 | erofs 挂载自 `/dev/pmem0p1`（DAX 直读）：`/opt/hatch`（约 3.5 G）、`/opt/muse`、`~/assets` | 平台代码、连接器、技能、提示词资产 | 随平台版本更新，运行时不可变（已验证，E212、E208、E217） |
| 持久数据层 | btrfs 子卷 `/dev/mapper/rv`：`/home/hatch`（subvolid=256，zstd:3 压缩）+ `/data` 子卷（subvolid=257）挂在 `/run/hatch/resume` | 用户数据、工作区、记忆、agent 档案、恢复工件 | 跨 VM 重置持久（已验证，E207、E205） |
| 易失层 | tmpfs：根 overlay 的 upperdir 位于 `/run/hatch/overlay/upper`；`/run`、`/tmp` 均为 tmpfs | 系统树的一切写入、全部运行时 socket、journal | VM 重置即失（已验证，E202、E203、E209） |
| 机外层 | 宿主侧/外部服务：PostgreSQL 本体、Scuba 遥测、控制面 DB | 结构化状态、调度真值、遥测 | 跨实例（已验证本体不在机内，E513、E516；拓扑未知） |

一个反直觉但关键的事实：**根文件系统是易失的，家目录才是持久的**。`/` 的 overlay upper 坐在 tmpfs 上（E202），所以 `/usr/local`、`/etc`、`/var` 的一切写入在 VM 重置后全部消失；用户自建的 `boot-restore.sh` 正是这一模型的补偿机制——把恢复脚本放在持久层，重启后重建易失层状态（E235、E153、E154）。

---

## 1. 状态清单总表

逐项给出：存储位置、介质、证据与证据等级（已验证/高可信推断/未知/文档证据）。

| # | 状态类别 | 存储位置 | 介质 | 证据 | 等级 |
|---|---|---|---|---|---|
| 1 | 用户文件/交付物 | `~/workspace/`（约 4.1 G）、`~/workspace/your_files/`、`~/vault/`（153 M，用户 Obsidian 同步库） | 本地盘（btrfs 持久层） | E237、E236 | 已验证 |
| 2 | 上传暂存 | `~/.stagged-uploads/`（只读 tmpfs 单独挂载，平台注入）；上传文件最终落在 `workspace/user` 并持久 | 内存（暂存）→ 本地盘（落盘） | E233；落盘为文档证据 E637 | 已验证 + 文档证据 |
| 3 | Sandbox/产品元数据（goals、crons、spaces 等结构化状态） | 机外控制面 DB 为真值；客户机侧只有只读投影（`~/workspace/cron.d/`、`~/workspace/goals/<slug>/crons/`）与文件型产物目录（goals/feed/spaces 等） | 远端 DB + 本地盘（投影/产物） | E516、E523、E526、E527、E244 | 高可信推断（DB 真值）+ 已验证（投影存在） |
| 4 | Session（对话与侧聊） | 对话记录在控制面侧（文档证据：服务端对主聊与全部侧聊消息建全文索引，E608）；客户机侧可见的是 agent 执行会话的转录档案 `~/agents/*/sessions/`（见 §4） | 远端（对话）+ 本地盘（执行转录） | E608、E519、E520 | 文档证据 + 已验证（档案层） |
| 5 | Workspace（工作区文件） | `~/workspace/` 全树，含平台机制目录（custom-skills、custom-connectors、goals、feed、scheduler、cron.d 等）与约 50 个用户项目目录 | 本地盘（btrfs 持久层） | E237、E244 | 已验证 |
| 6 | Browser Profile / 登录态 | 客户机内仅见很薄的配置面：`~/.config/chromium`（仅 Crash Reports）、`~/.config/chromium-headless`、缓存类目录（chromium-headless、puppeteer、hatch-thumbnails 缓存） | 本地盘（少量）+ 落点主体未知 | E245、E246 | 已验证（薄）+ 未知（主体落点） |
| 7 | 日志 | 客户机内：systemd journal 仅存 `/run/log/journal`（tmpfs，易失，E128）；`/var/log` 为精简集（dpkg.log、apt、wtmp 等，落在易失 overlay，E248）；平台遥测经 telemetry.sock 汇出宿主侧 | 内存（journal）+ 机外（遥测） | E128、E248、E506 | 已验证 |
| 8 | 指标/遥测 | `/run/hatch/telemetry/telemetry.sock` 为入口，宿主侧推断落 Scuba 体系；`scuba/` 子目录在客户机侧为空 | 机外（远端系统） | E506 | 已验证（入口）+ 推断（落点） |
| 9 | 配置（平台） | `/etc/hatch/`（`env`、`env.override`、credentials 目录——后者未读内容）；`/opt/hatch/runtime-cell/` 的 cell 配置群（guest.env、*-scopes.conf 等，只读镜像）；家目录注入文件群（AGENTS.md/SOUL.md/IDENTITY.md/USER.md 等，持久） | 易失 overlay + 只读镜像 + 本地盘，三处分工 | E222、E216、E225 | 已验证 |
| 10 | 配置（运行时生成） | `~/workspace/system/system_prompt.md` 为系统提示词正本；`~/system_prompt.md.bak`（约 67 KB）为旧备份副本 | 本地盘（持久） | E243、E226 | 已验证 |
| 11 | Secrets | 凭据保管面为 authd（机外/宿主侧托管，agent 只见 `[credential:<uuid>]` 引用，文档证据）；客户机侧存在 `/etc/hatch/credentials` 的只读 tmpfs 挂载（未读内容）与 `/home/hatch/.ssh/` 用户密钥文件（仅元数据，均在持久层） | 机外托管 + 内存挂载 + 本地盘（用户自有密钥） | E522、E323、E238、E155 | 文档证据 + 已验证（元数据） |
| 12 | Runtime State（运行时状态） | `/run/hatch/` 全树（socket、锁、CA 锚点）为 tmpfs 易失；`/run/hatch/resume/` 例外——btrfs `/data` 子卷单独挂载，承载 handoff/hotset 恢复工件，跨重置持久 | 内存 + 本地盘（resume 一点） | E203、E204、E205、E139 | 已验证 |
| 13 | 记忆（Memory） | `~/MEMORY.md`（约 25 KB）+ `~/memory/` 树（每日日志、people/、groups/、bank/、index/，运行时管理） | 本地盘（持久） | E225、E228 | 已验证 |
| 14 | 技能（Skills） | 系统技能在只读镜像 `/opt/hatch/skills`（149 条）与 `/opt/muse/skills`（57 条）；用户/学习技能在 `~/workspace/custom-skills/` 与 `~/.agents/skills/`（家目录级第二技能根） | 只读镜像 + 本地盘 | E215、E218、E244、E529 | 已验证 |
| 15 | 目标与简报（Goals/Briefings） | `~/workspace/goals/` 文件落点 + 控制面 DB（归属关系与状态真值，推断）；简报由后台进程撰写（文档证据 E632） | 本地盘 + 远端 DB | E244、E527、E632 | 已验证 + 文档证据 |
| 16 | 运行记录（run/step/handoff） | muse.db 记录链（run/step/handoff/mailbox/message），agent 侧经工具查询 | 远端 DB（推断与 PG 同域） | E524 | 文档证据 |

总表读法：**「真值」性质的状态（调度、元数据、对话索引、凭据）都在机外或宿主侧；「产物」性质的状态（文件、记忆、转录、投影）都落本地持久盘；「现场」性质的状态（socket、锁、journal）都在 tmpfs。** 三分法在每一行都成立，这是本系统状态架构的主旋律（归纳自上表证据）。

## 2. PostgreSQL 证据链：本体在机外

这是本章证据链最完整的一条，按「四证一结」组织：

**证一：就绪标记（E512）。** `~/.postgres-ready`：6 字节普通文件，内容为 `ready\n`，属主 `nobody:nogroup`，mtime 2026-11-02。属主是关键细节——它不是客户机内进程写的，而是**宿主侧在 PG 就绪后投放的标记**；家目录侧以「文件存在性」做就绪门控。这与控制面通用的「宿主投放」手法同构（对照 E502 宿主投放轨）。

**证二：本机无本体（E513）。** `pgrep postgres/postmaster` 无结果；`ss -xlnp` 无 `.s.PGSQL.*`；`/var/run/postgresql/` 不存在；全盘 `find -name PG_VERSION` 无命中。四路皆空。

**证三：数据目录被封存（E514）。** `/var/lib/hatch/postgres/` 目录存在，但属主 `nobody:nogroup`、权限 `d---------`（000），客户机 root 也不可列、du 读数为 0——是一个被完全封死的占位/挂载点外观。结合 `/opt/hatch-image/bin/postgres-initdb-cow`（镜像内含 initdb 的 CoW 变体工具，E514），推断该路径是为「同一镜像可本地化部署」保留的封存路径，或外部卷的锚点；镜像构建期或首启期曾用 CoW 方式初始化过数据目录。

**证四：交接需干净关闭证明（E515）。** `/run/hatch/resume/pg-clean.proof`（14,280 B，nobody 属主，本次启动 12:10 写入）与 hotset/handoff 清单并列（E139）。即 VM 交接流程把「PG 已干净关闭」做成一个独立证明工件——只有当 DB 属于「会被交接的外部资源」时，这种证明才有意义；若 PG 是客户机内进程，干净关闭是本地可自证的，无需宿主侧投放 proof。

**结论（E516，高可信推断）。** PostgreSQL 本体运行在客户机之外（宿主侧/外部服务），客户机内的应用经 sandbox-api 或代理 socket 间接访问，本机不持有可直连的 PG 端点。DB 的具体拓扑（单实例/多租户共享/每用户分库）**未知**。

**一条需要如实记录的张力。** network-inventory 在 privsep worker 命名空间的一次 `ss -x` 快照中，观察到 3 条已建立连接指向 `/run/hatch/postgres/.s.PGSQL.5432`（E314），即该视角下存在一个 PG 的 UDS 端点路径；而控制面一轮在主 cell 的 `/run/hatch` 目录清单（E501）中未见 `postgres/` 子目录，E513 的 socket 枚举也未见该端点。两种观察的命名空间视角不同（E305 已证明 worker 与主 cell 是不同命名空间），可能的解释包括：端点由宿主侧 bind 投影进特定命名空间视图、在主 cell 视图中不可见，或端点按需存在。无论哪种解释，「客户机内无 PG 进程」在两轮取证中一致成立，故 E516 的结论不变；但「PG 的 UDS 端点在何种视图下可见」应列为**未决问题**，留待后续在主 cell 视角下复核 `ss -x` 全量输出。

## 3. 深挖：文件型 CDC 变更信号机制（~/.hatch-db-change-signals/）

### 3.1 事实层（已验证，E517、E230）

- 目录 `~/.hatch-db-change-signals/`，权限外观 `drwxrwxrwt`（1777 + setgid），是平台与客户机共享的投放区。
- 采集时共 **76 个文件**，全部属于同一张表：`spaces.catalog`。
- 命名模式严格统一：`spaces.catalog.<epoch_ms>.<seq>[.<hash16>]`。实例：`spaces.catalog.1796483356770.1325.fc115c3f5c79bd10`——毫秒级 epoch 时间戳、单调递增序号（已达 1325）、16 位十六进制哈希后缀。
- 哈希后缀是演进痕迹：早期文件无后缀，2026-11-03 起出现。
- 文件大小 61–64 B，权限 0660、属主 root:root。
- 时间分布 2026-09-28 至 2026-12-05，**成簇爆发**（同分钟多条、序号连续），与 spaces 目录变更事件同步；目录 mtime 停在 12-05 15:09，与最近一次 spaces 变更一致。本研究未读任何信号文件的内容（按约束仅记录文件名/时间戳/大小）。

### 3.2 机制推断（高可信推断，E518）

这是一个**文件型 CDC（变更数据捕获）/唤醒通道**，工作方式推断为：

```
机外 DB 中 spaces.catalog 表发生变更
  → 宿主侧在 ~/.hatch-db-change-signals/ 落一个小文件
    （文件名 = 表名 + 毫秒时间戳 + 单调序号 [+ 批次哈希]）
  → 监视方以目录轮询/inotify 感知新文件 → 被唤醒处理变更
```

设计动机清晰：**用文件系统事件替代 DB 轮询**。客户机侧（或宿主侧监视器）不需要持有 DB 连接、不需要轮询查询，目录里多一个文件就是一次「有事发生」的通知。三个细节支撑「这是认真设计的对账协议而非临时 hack」：

1. **序号单调递增**：消费者可凭序号连续性查漏（发现跳号即知丢过信号，可回查 DB 对账）。
2. **哈希后缀（后期加入）**：支持同一批次的校验/去重；从无哈希到有哈希的演进说明该通道在生产中被持续加固。
3. **信号文件不消失**：76 个文件横跨两个多月仍在目录中——推断消费后不删除（或保留窗口很长），目录本身兼作**变更审计轨迹**。这也解释了序号能涨到 1325 而目录只有 76 个文件：更早的信号已被某种保留策略清走（推断），或该用户实例的信号只保留近段。

### 3.3 与投影机制的关系（推断链）

本机存在两类「DB → 客户机」的单向同步物：cron 只读投影（E526）和 change-signal 文件（E517）。二者的分工推断为：**投影是「状态镜像」（全量/周期性地把 DB 状态渲染成文件供读），信号是「事件通知」（增量地宣告某表刚变过）**。spaces 恰好是高频变更、又需要客户机侧及时反应的表（侧边栏 spaces 区、Library 视图都依赖它，E605），为它单独开一条 CDC 通道、而其他表只走投影，是合理的成本分配。仅观察到 `spaces.catalog` 一张表的信号，可能因为该用户的库中只有这张表走此通道，也可能其他表的信号已被消费清理——**未知**（E518）。

### 3.4 未知项

- 消费者是谁：客户机内进程还是宿主侧监视器，无直接证据（E518）。
- 信号文件 61–64 B 的内容结构（按约束未读）。
- 消费语义：at-least-once 还是 exactly-once；序号跳号时的回查路径。
- 信号与 spaces 实际渲染刷新之间的时延。

## 4. ~/agents 记录结构：文件型执行档案层

### 4.1 事实层（已验证，E519、E520、E229）

- `~/agents/` 下子目录数量在两轮采集中从 **2037**（E229）增长到 **2043**（E519），且 `~/agents` 目录本身 mtime 为第二轮采集当日——档案层在持续写入，不是历史遗迹（E529）。
- 命名 100% 为 `agent-<uuid v4>`（反向 grep 计数为 0，无一例外）。目录属主 root:nogroup、权限 `drwxrws---`（setgid）。
- 抽样目录（2026-10-12 创建）的内部结构只有一层：`sessions/` 子目录，顶层无状态文件、无锁文件。
- `sessions/` 的构成模式：`sessions/<uuid>.jsonl`（抽样 847,101 B，与 agent uuid 同名的 JSONL 会话转录）+ `sessions/sessions.json`（13,379 B，会话索引/元数据）。本研究按约束未读其内容，以上仅据文件名与大小。

### 4.2 结构解读（高可信推断，E520）

- **一个 agent 记录 = 一个目录**；目录内以 JSONL 追加写保存完整会话转录，以一个 JSON 文件保存索引/元数据。这是典型的「大对象追加写 + 小对象索引」文件型存储：转录只增不改，JSONL 是最省事且崩溃友好的格式；索引单独成文件，便于不读全量转录就定位会话。
- **与 DB 的分工**（推断）：转录这类大体积、只读多、结构松散的对象走文件；结构化状态（调度、元数据、运行记录链）走机外 DB（E516、E524）。`~/agents` 是**全量历史 agent 运行的档案层**，2043 个目录横跨至少 2026-10 月至今，与「每用户一个专属 agent、子代理与后台工作同为一等执行」（E521、E602）的产品模型对应——每一次子代理/后台运行都在此留档。
- **恢复语义**（文档证据，E523）：saved jobs、subagents、crons、artifacts 与可恢复 agent 工作由 runtime 负责在实例替换后恢复；恢复协议是「先读持久期望状态、逐组件独立对账、检查点原子写、外部动作先对账回执再重试」。`~/agents` 的文件型档案 + 机外 DB 的期望状态，是这套恢复协议的两条腿（推断）。

### 4.3 未知项

- JSONL 转录的 schema、是否含工具调用全量记录、脱敏规则。
- sessions.json 的字段结构与索引键。
- 档案的保留策略（2043 个目录是否全量永久保留、有无归档/清理）。
- 档案与 muse.db 记录链（E524）之间的关联键（推断为 agent uuid，未证实）。

## 5. 状态生命周期：三类命运

| 命运 | 内容 | 依据 |
|---|---|---|
| **随 VM 重置消失** | 根 overlay upper 的一切写入（/usr、/etc、/var 的改动，E202）；`/tmp`（E209）；`/run/hatch` 下全部 socket 与锁（E203、E501）；journal（E128）；`/usr/local/bin` 的本地安装（E221）；客户机 systemd 的运行态与手工重建的 user manager（E152） | 已验证 |
| **跨重置持久（本地盘）** | `/home/hatch` 全量（btrfs 子卷，E207）：工作区、记忆、agents 档案、change-signals、.ssh、vault；`/run/hatch/resume` 的 handoff/hotset 工件（btrfs /data 子卷，E205、E139）；只读镜像层（版本化持久，E212） | 已验证 |
| **跨实例共享/机外** | PostgreSQL 本体与控制面 DB（调度真值、元数据、对话索引，E516、E523、E608）；Scuba 遥测（E506，推断）；审批与权限的服务端状态（文档证据，E610、E618） | 高可信推断 + 文档证据 |

三个值得单独点出的生命周期设计：

1. **resume 子卷是「易失层中的持久岛」**（E205、E139）：`/run` 整体是 tmpfs，唯独 `/run/hatch/resume` 被单独挂上 btrfs `/data` 子卷。交接工件（`execution-ready.marker`、`handoff-epoch`、`hotset.manifest`、`index.bin`、`pg-clean.proof`、`profile-sync-checkpoint-v2.json` 等）在新实例启动后约 21 秒即写入 execution-ready 标记——平台用「热集清单校验 + 就绪标记」实现持久卷在新实例上的快速接管，而非冷启动全量重建（E139）。
2. **就绪门控家族**：`~/.postgres-ready`（E512）、`execution-ready.marker`（E139）、systemd 版 execd 的 `runtime-cell.ready` 前置条件（E148）是同一种模式的三处实例——**跨边界就绪不用轮询服务，用文件存在性做信号**。这与 CDC 信号（§3）同属「文件即信号」的平台级手法。
3. **易失层的补偿在用户侧**：平台不保证易失层状态，用户的 `boot-restore.sh`（E235、E153）把这一契约写得明明白白——恢复对象（用户级服务、user manager、自建同步服务）全部从持久层重建。侦察时该脚本未执行，相应进程全部缺席（E133、E152），反向验证了契约的真实性。

## 6. 一致性与冲突处理：可知与未知

### 6.1 已知机制（有证据）

| 机制 | 做法 | 证据 |
|---|---|---|
| 投影单向只读 | DB 为真值、工作区投影只读；修改必须经工具按 id 操作并**回读确认**，改文件不生效 | E523、E526（文档+实证） |
| 期望状态对账 | 恢复时先读持久期望状态、逐组件独立对账；检查点原子写；外部动作先对账回执再重试，避免重复执行 | E523（文档证据） |
| CDC 对账原语 | 变更信号带单调序号（查漏）+ 批次哈希（验同批），支持不重不漏的消费对账 | E517、E518（实证+推断） |
| 交接一致性门控 | 新实例接管前校验 hotset 清单，并要求 `pg-clean.proof` 证明 DB 已干净关闭，才置 execution-ready | E139、E515（实证） |
| 记忆合并规则 | Memory upkeep 以「新声明覆盖旧声明」整合，`~/memory/` 留全量轨迹供追溯——文件层是 append-only 历史，MEMORY.md 是其物化视图 | E524（文档证据） |
| 连接器状态不信任缓存 | 连接状态必须当回合实测，不许凭记忆——用「永远现查」绕开缓存一致性问题 | E522（文档证据） |
| 审批一次性 | 发布/购买等审批单点、一次性、永不持久，从协议上消除「旧授权被重放」的冲突面 | E634、E651（文档证据） |

### 6.2 未知项（明确存疑，不臆测）

- 机外 DB 内部的并发写冲突解决（事务隔离级别、乐观/悲观锁、多写者仲裁）——DB 拓扑本身未知（E516）。
- `~/agents` JSONL 在并发会话下的追加写互斥（文件锁/单写者约束）——无证据。
- change-signal 消费的 exactly-once 保证与跳号回查路径（§3.4）。
- 跨实例共享状态的写仲裁：同一用户是否可能有两个活跃实例同时写家目录/DB，无证据。
- 投影生成的频率与触发方式（周期渲染还是信号驱动；若信号驱动，是否与 §3 的 CDC 同源）——未知。
- Browser Profile/登录态在实例替换时的迁移方式（§1 第 6 行落点未知，连带迁移方式未知）。

## 7. 本章小结

这套系统的状态架构可以压缩成三句话：**真值在机外（DB + 凭据面），产物在盘上（btrfs 家目录的文件型档案与投影），现场在内存（tmpfs socket 与锁）**。三者之间不用 RPC 心跳而用「文件即信号」缝合——就绪标记、CDC 变更文件、hotset 清单、pg-clean 证明，全是落在约定路径上的小文件。这种设计对取证者友好（本章大半结论正来自这些文件），对系统本身则意味着：跨边界同步的可靠性上限，取决于这些文件协议的对账严密程度——序号与哈希的引入（E517）表明平台自己也在持续给这条缝加固。
