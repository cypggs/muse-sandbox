# 02 文件系统全量地图（Filesystem Map）

> 研究对象：Muse Sandbox 客户机（hostname `htch-runtime`，Ubuntu 24.04.5 LTS，平台镜像 `hatch-image 0.1.46`，E101/E102）。
> 证据来源：`evidence/system-info.md`（E101–E126）、`evidence/filesystem-inventory.md`（E201–E248）、`evidence/service-inventory.md`（E142–E156）。
> 结论分级：**已验证**（命令输出直接确认）／**高可信推断**（多项证据交叉支持）／**未知**（证据不足）。
> 排除说明：`~/.pi`、`~/.multica`、`/usr/local/bin/multica` 为用户自装组件（pi agent、multica daemon），按任务约束排除分析，仅在表中以「排除」标注出现（E241）。

---

## 1. 总览：一台机器，三种命运

本机文件系统的第一性事实是：**同一个目录树下并存三种生命周期完全不同的存储层**，路径本身看不出区别，必须看挂载才能分辨（全部已验证）：

| 层 | 介质与挂载 | 代表路径 | 重启后 |
|---|---|---|---|
| 只读镜像层 | `/dev/pmem0p1` 上的 erofs，`dax=always` 持久内存直读，只读挂载多处（E116/E208/E212） | `/opt/hatch`、`/opt/muse`、`/opt/hatch-private/*`、`~/assets`、bind 注入的 `/etc/hosts`、`/etc/resolv.conf`（E126） | 不变（随平台版本更新） |
| 持久数据层 | `/dev/mapper/rv`（150G btrfs，`compress-force=zstd:3`，SSD discard）两个子卷（E115/E205/E207） | `/home/hatch`（subvolid=256）、`/run/hatch/resume`（subvol `/data`，subvolid=257） | **保留** |
| 易失层 | 根 overlay 的 upperdir 位于 tmpfs `/run` 之下；`/tmp`、`/var/tmp`、`/run` 本身均为 tmpfs（E114/E118/E202/E203） | `/` 其余全部：`/usr`、`/etc`、`/var`、`/root`、`/usr/local`、`/tmp` | **全部丢失** |

关键推论（已验证）：`df` 显示根 overlay 仅 7.5G、持久卷 150G（已用 8.2G）（E114/E115）——平台把「代码与资产」放在不可变镜像里、把「用户状态」放在 btrfs 卷里、把「系统写入」放进注定要扔掉的 tmpfs upper，这是整个持久化模型的骨架。

---

## 2. 根目录与挂载全景

| 路径 | 用途 | 文件类型 | owner/权限 | 生命周期 | 重要性 | 依赖关系 |
|---|---|---|---|---|---|---|
| `/` | 根文件系统：overlay，lowerdir=`/sysroot`（只读基础镜像），upperdir=`/run/hatch/overlay/upper`，workdir=`/run/hatch/overlay/work`，参数含 `fsync=volatile,metacopy=on`（E114/E202） | overlay 挂载 | root:root | 临时（upper 在 tmpfs，重启即失） | 核心 | 一切系统路径写入的落点；upper 的存亡决定 `/etc`、`/usr/local` 等的存亡 |
| `/sysroot` | overlay 的只读下层，即出厂基础镜像本体（E114） | 目录（只读） | root:root | 持久（镜像） | 核心 | 被根 overlay 作为 lowerdir 引用 |
| `/run` | tmpfs 约 1.6G，承载 overlay upper/work 与全部 `/run/hatch/*` 运行时挂载（E118/E203） | tmpfs | root:root 755 | 临时（内存盘） | 核心 | 根 overlay 与平台运行时区的共同地基 |
| `/tmp` | tmpfs 512M，`nosuid/nodev`，挂载记录带 uid/gid=131072（E118/E209） | tmpfs | root:root 1777 | 临时 | 重要 | 通用临时区；侦察时仅见 2 个 zeitgeist 解析产物（E209，见 filesystem 清单第七节） |
| `/var/tmp` | tmpfs 2.0G（E118） | tmpfs | root:root | 临时 | 辅助 | 系统临时区 |
| `/dev/shm` | tmpfs 794M（E118） | tmpfs | root:root | 临时 | 辅助 | 进程间共享内存 |
| `/dev`、`/sys` | tmpfs 伪装的精简设备/系统视图；`/sys` 只读、4M 上限、inodes=1024，非完整宿主机视图（E210） | tmpfs | root:root | 会话 | 重要 | 客户机视图裁剪的证据之一（与 E105–E108 的嵌套形态结论互证） |
| `/proc` | 进程伪文件系统，属主 nobody:nogroup（E210） | proc | nobody:nogroup | 会话 | 重要 | 进程侦察数据源 |
| `/root` | root 家目录（E211）。注意：进程实际 `$HOME=/home/hatch`（E123），`/root` 仅为 passwd 家目录定义，实际工作目录与持久状态都在 /home/hatch | 目录 | root:root 700 | 临时（位于根 overlay） | 辅助 | 随根 overlay 重启丢失，不承载持久状态 |
| `/usr`、`/etc`、`/var` | 标准 Ubuntu 系统树，全部落在根 overlay 上，写入进 upper（E202） | 目录 | root:root | 临时 | 重要 | apt 安装、系统配置修改均在此层蒸发（E153/E154） |
| `/var/log` | 精简日志：journal/、dpkg.log（19226 B）、apt/、wtmp/btmp/lastlog；无 rsyslog 常规日志群（E248） | 日志 | root:syslog 等 | 临时 | 重要 | journald 日志实际存于 `/run/log/journal`（tmpfs，易失，E128） |
| `/efi`、`/boot` | 引导相关；`/efi` 为 `dr-x------` 空目录（E211） | 目录 | root:root | 临时 | 辅助 | — |
| `/mnt`、`/media`、`/srv` | 空置标准挂载点（E211） | 目录 | root:root | 临时 | 辅助 | — |
| `/home` | 仅含 hatch 一个用户目录（E206） | 目录 | root:root | — | 重要 | — |

---

## 3. 平台镜像区：/opt（只读分发面）

平台代码不装进系统包管理，而是以 erofs 镜像整段挂载（E212/E217），这是「镜像即发行版」的分发方式：升级 = 换镜像，客户机内不可篡改。

| 路径 | 用途 | 文件类型 | owner/权限 | 生命周期 | 重要性 | 依赖关系 |
|---|---|---|---|---|---|---|
| `/opt/hatch` | 平台主体，erofs 只读挂载（源 `/dev/pmem0p1`，dax），约 3.5G；含 bin、connectors、prompts、runtime-cell、skills、workflow-skills、assets（E212/E151） | erofs 挂载+目录 | root | 持久（只读镜像，随平台版本更新） | 核心 | hatch daemon/execd 的二进制与全部平台资产来源（E129/E130） |
| `/opt/hatch/bin` | 平台 CLI 工具集，**257 个条目**：连接器 CLI 群（gmail 类、airtable、duffel 等，数百个 `*-connector-cli`）、browser-broker、browser-service、builtin-artifacts、remote-storage、hatch、hatch-execd 本体（E213/E151） | 可执行文件群 | root | 持久（只读）；其上另有 scoped overlay 视图层（E117） | 核心 | 被主智能体工具调用与 privsep 代理层调用（E131/E135） |
| `/opt/hatch/connectors` | 连接器文档/实现目录；其上叠一层只读 scoped overlay：lower=`/run/hatch/connectors-base-lower`，upper=`/run/hatch/connectors-scoped-upper`（E214/E117） | overlay 挂载 | root | 基础层持久 / 视图层会话级 | 核心 | 连接器可见集合的拼装点（见 §7.4 深挖） |
| `/opt/hatch/runtime-cell` | 运行时单元（cell）控制面：control-daemon.sh、control-execd.sh、run-execd.sh、ensure-rootfs.sh、resolve-rootfs-path.sh、pre-start.sh、post-start.sh、post-stop.sh、launch-daemon.sh、run-daemon.sh、guest-runtime-env.sh、guest.env、build-cell-trust-store.sh、os-intent-ledger.py、bin-scopes.conf、connector-scopes.conf、hatch-git 等（E216/E150） | 脚本+配置 | root | 持久（只读） | 核心 | 宿主侧 cell 生命周期驱动脚本的客户机内落点；execd 的 systemd 备用路径 ExecStart 指向此处的 run-execd.sh（E148） |
| `/opt/hatch/skills` | 系统技能目录，**149 个条目**（E215） | 目录 | root | 持久（只读） | 核心 | 主智能体技能系统的一部分 |
| `/opt/hatch/prompts`、`/opt/hatch/workflow-skills`、`/opt/hatch/assets` | 平台提示词资产、工作流技能、静态资产（E212） | 目录 | root | 持久（只读） | 重要 | — |
| `/opt/hatch-private` | 平台私有资产：configs、prompts 两子目录，pmem 只读挂载，不对普通路径开放列表细节（E220/E151/E116） | 目录 | root | 持久（只读镜像） | 重要 | Home Assistant 等平台功能的资产来源之一（E147 引用 `/opt/muse/assets/home-assistant/`） |
| `/opt/muse` | Muse 产品层：仅 assets 与 skills 两子目录，erofs 承载（E217） | 目录 | root | 持久（只读镜像） | 核心 | 产品级技能与模板资产 |
| `/opt/muse/skills` | 产品技能库，**57 个技能目录**（documents、flight-booking、shopping、goals、forget、custom-connector-setup 等），每个含 SKILL.md（E218/E116） | 目录 | root | 持久（只读） | 核心 | 主智能体技能系统 |
| `/opt/muse/assets` | 产品静态资源（artifacts 模板、地图引用、home-assistant 程序体等）（E217/E147） | 目录 | root | 持久（只读） | 重要 | home-assistant-ensure 以 `python3 -I /opt/muse/assets/home-assistant/home-assistant ensure` 调用（E147） |
| `/opt/meta-chromium` | 平台定制 Chromium 本体，约 460M：chrome 主二进制、chrome_crashpad_handler、icudtl.dat、libEGL/libGLESv2、vk_swiftshader（软件 Vulkan）、locales、MANIFEST.json（E219） | 二进制+资源 | root | 持久（镜像内置层） | 核心 | 云浏览器任务的渲染引擎；软件渲染栈适配无 GPU 的沙盒（E219） |
| `/opt/hatch-image` | 图像生成相关资产：bin、i18n、icons、models、remix-room、three（E220） | 目录 | root | 临时（位于根 overlay 视图） | 重要 | 媒体生成能力资产（与 E135 的 space-media.sock 呼应） |
| `/usr/local/bin` | overlay 上的本地安装区：insta、pi（排除）、multica（排除）等均在此（E221） | 目录 | root | 临时 | 重要 | 重启丢失，依赖 boot-restore.sh 从持久副本恢复（E154） |

### 3.1 /etc 中的平台配置

| 路径 | 用途 | 文件类型 | owner/权限 | 生命周期 | 重要性 | 依赖关系 |
|---|---|---|---|---|---|---|
| `/etc/hatch/` | 平台配置目录，仅三项：`credentials`（目录，内容未读）、`env`、`env.override`（E222） | 配置 | root | 临时（根 overlay） | 核心 | 平台环境注入的静态部分（动态部分见 E140 的 JARVIS_* 变量） |
| `/etc/hosts`、`/etc/resolv.conf` | 由平台从 pmem 镜像 **bind 注入**，非发行版默认文件（E126/E116） | 配置 | root | 镜像决定 | 重要 | 决定客户机内的名称解析与内部域名（如 `hatch-egress-proxy`，E147） |
| `/etc/systemd/system/`（平台单元） | hatch-ca-trust.path/.service、hatch-execd.service/.socket、hatch-git-guard.service、home-assistant{,-prepare,-ensure}.service、home-assistant-ensure.timer、rescue-ssh.target 等（E143） | unit 文件 | root | 临时（根 overlay） | 重要 | 详见 03 号报告与 service 清单 |
| `/etc/cron.d/`、`/etc/cron.daily/` | 仅发行版自带 e2scrub_all、apt-compat、dpkg；无平台/用户任务；crontab 命令未安装（E156） | 配置 | root | 临时 | 辅助 | 证明周期性工作不走 cron（E156） |

---

## 4. 运行时区：/run/hatch（会话级状态面）

`/run/hatch/` 是平台在客户机内的运行时命名空间目录：其下多数子目录是**单独挂载的只读 tmpfs**（E204），即每个能力域一个隔离的挂载点，互不可见对方的可写面。全部为会话/临时生命周期，重启由平台重建。

| 路径 | 用途 | 文件类型 | owner/权限 | 生命周期 | 重要性 | 依赖关系 |
|---|---|---|---|---|---|---|
| `/run/hatch/overlay/{upper,work}` | 根 overlay 的可写层（E202/E137） | 目录（tmpfs） | root | 临时 | 核心 | 根文件系统一切写入的实际落点 |
| `/run/hatch/sandbox-api/api.sock` | Sandbox API unix socket：agent 与平台的主接口（E135） | socket | root | 会话 | 核心 | env `JARVIS_SANDBOX_API_SOCK`/`HATCH_API_SOCKET` 指向它（E135/E140） |
| `/run/hatch/sandbox/*.sock` | 能力代理 socket 群：space-inference（推理）、space-web-search（搜索）、space-privileged（特权）、space-media（媒体）（E135） | socket | root | 会话 | 核心 | 能力面按域拆分、客户机内只留 socket 入口（E141） |
| `/run/hatch/noded/{control,ephemeral,http-api}.sock` | 节点守护 noded 三件套 socket（E135） | socket | root | 会话 | 重要 | 节点级控制面 |
| `/run/hatch/auth/authd.sock` | 认证守护 socket；`/run/hatch/auth` 本身是 1.6G tmpfs（E135/E118） | socket+tmpfs | root | 会话 | 核心 | env `JARVIS_AUTHD_SOCK` 对应（E140） |
| `/run/hatch/privsep/*.sock` | **每个连接器一个 unix socket**（adobe-connector-cli、aftership 等，数十个）（E135） | socket 群 | root | 会话 | 核心 | 连接器 CLI 经 privsep 特权分离层代理执行（E131） |
| `/run/hatch/egress-tls/` | 出站 TLS 材料：`ca-bundle.pem`、`hatch-egress-ca.pem`（E138） | 证书文件 | root | 会话 | 核心 | 全局代理 env 与各工具链 CA 变量指向此处（E141）；hatch-ca-trust.service 负责注入系统信任库（E146，高可信推断） |
| `/run/hatch/cell-anchors/` | 含同一 `hatch-egress-ca.pem`，为 cell 信任锚（E138） | 证书文件 | root | 会话 | 重要 | 与 build-cell-trust-store.sh（E150）呼应 |
| `/run/hatch/telemetry/{telemetry,bugreport}.sock` | 遥测与故障报告 socket，另有 scuba 子目录（E135） | socket | root | 会话 | 重要 | env `JARVIS_TELEMETRY_PROXY_SOCK` 对应（E140） |
| `/run/hatch/blob-proxy/blob.sock` | 大对象代理 socket（E135） | socket | root | 会话 | 重要 | 大文件/工件传输路径 |
| `/run/hatch/upload-store/store.sock` | 上传存储服务 socket，另有 publisher-root 子目录（E135） | socket | root | 会话 | 重要 | 与 `~/.stagged-uploads`（E233）构成上传链路两端（高可信推断） |
| `/run/hatch/browser-broker-liveness` | browser-broker 存活信号的只读 tmpfs 挂载点（E204） | 信号挂载 | root | 会话 | 重要 | 浏览器代理的健康信号面（详见 03 号报告 §5） |
| `/run/hatch/resume` | **持久**：btrfs `/data` 子卷（subvolid=257）挂载于此，承载恢复/交接工件（E205；工件清单见 §6.3 与 03 号报告） | btrfs 挂载 | root | **持久** | 核心 | hotset/handoff 恢复机制的状态落点（E139） |
| `/run/hatch/runtime-cell/` | 侦察时为空目录（E137） | 目录 | root | 会话 | 辅助 | 与 `/opt/hatch/runtime-cell`（脚本本体）区分：此处疑为运行时状态位，`runtime-cell.ready` 门控文件定义见 E148（其路径在镜像侧脚本中约定） |
| `/run/hatch/connectors-base-lower`、`/run/hatch/connectors-scoped-upper` | connectors scoped overlay 的 lower/upper（E214/E117） | 目录（tmpfs） | root | 会话 | 核心 | 见 §7.4 |

---

## 5. 家目录：平台状态区（持久层主体）

家目录 `/home/hatch` 本身即持久卷根：属主 root:nogroup、权限 `drwxrws---`（setgid），实际登录用户为 root 且 `$HOME=/home/hatch`（E207/E123）。这一节是全机最重要的部分——**平台把大量状态以普通文件的形式直接放在这里**，家目录事实上是平台数据库的文件系统外延（filesystem 清单第八节归纳 4，已验证：E228–E230）。

### 5.1 注入文件族（平台 → 智能体的上下文通道）

| 路径 | 用途 | 文件类型 | owner/权限 | 生命周期 | 重要性 | 依赖关系 |
|---|---|---|---|---|---|---|
| `~/AGENTS.md`（12432 B）、`~/SOUL.md`（795 B）、`~/IDENTITY.md`（253 B）、`~/USER.md`（3592 B）、`~/TOOLS.md`（337 B）、`~/HEARTBEAT.md`（113 B）、`~/PROACTIVE_PREFERENCES.md`（1136 B） | 运行时注入文件：每轮对话注入主智能体的操作手册/人格/身份/用户档案/本地工具注记/主动性偏好（E225） | 文本配置 | root:nogroup 660 | 持久 | 核心 | 被平台在每轮上下文组装时读取（注入机制本身在客户机外，已验证其文件落点与内容性质） |
| `~/MEMORY.md`（25423 B） | 主智能体长期记忆主文件（E225） | 文本数据 | root:nogroup 660 | 持久 | 核心 | 与 `~/memory/` 记忆树共同构成记忆系统（E228） |
| `~/memory/` | 记忆树：每日日志（`memory/*.md`）、people/、groups/、bank/、index/（后两者由运行时管理）（E228） | 数据 | root:nogroup | 持久 | 核心 | 记忆检索与巩固机制的落点 |
| `~/workspace/system/system_prompt.md` | 平台系统提示词**正本**：workspace 内仅此一文件；已读前 30 行确认性质，为人格/价值观基线文本（E243） | 平台文件 | root:nogroup | 持久 | 核心 | 主智能体系统提示的源文件（高可信推断：与注入文件族共同构成提示组装输入） |
| `~/system_prompt.md.bak`（66900 B） | 系统提示词备份副本，与现行注入体系并存的旧件（E226） | 文本 | root:nogroup 644 | 持久 | 重要 | 提示体系演进的历史残留（推断） |
| `~/docs/` | 平台官方文档目录（26 项）：muse.md、spaces.md、artifacts.md、browser.md、connectors.md、memory.md、privacy-and-credentials.md 等，及 channels、chat、devices 子目录（E227） | 文档 | root:nogroup | 持久 | 核心 | 智能体运行时查阅的产品文档 |

### 5.2 平台机制目录与状态通道

| 路径 | 用途 | 文件类型 | owner/权限 | 生命周期 | 重要性 | 依赖关系 |
|---|---|---|---|---|---|---|
| `~/agents/` | 子智能体运行记录目录，**2037 个** `agent-<uuid>` 条目（E229） | 数据 | root:nogroup | 持久 | 重要 | 子智能体执行的落盘记录（见 §7.5） |
| `~/.hatch-db-change-signals/` | 平台数据库变更信号通道（文件型信号），目录项约 6.9K（E230） | 运行时通道 | root:nogroup | 持久/会话 | 重要 | 见 §7.5 深挖 |
| `~/hooks/`、`~/subscriptions/`、`~/side-chats/`、`~/dreams/`、`~/config/`、`~/data/` | 平台机制目录：事件钩子、订阅、侧边聊天、梦境对齐合成、配置与数据（E231） | 目录 | root:nogroup | 持久 | 重要 | 各自对应平台同名功能面 |
| `~/.postgres-ready`（6 B） | 平台内嵌 Postgres 就绪标记文件（E234） | 标记文件 | nobody:nogroup 644 | 会话 | 重要 | 就绪门控家族成员（与 E139/E148 同族，见 03 号报告 §5） |
| `~/runtime.lock`（0 B） | 运行时互斥锁文件（E234） | 锁文件 | root:nogroup | 会话 | 辅助 | 运行时单实例互斥（高可信推断） |
| `~/.pki/` | 平台 PKI 材料目录，其下 nssdb 为只读 tmpfs 挂载（E232） | 目录+tmpfs | nobody:nogroup | 会话 | 重要 | 浏览器/客户端证书库 |
| `~/.stagged-uploads/` | 上传暂存区：只读 tmpfs 单独挂载，承载平台注入的待处理上传（E233） | tmpfs 挂载 | nobody:nogroup | 会话 | 重要 | 上传链路的客户机内入口（与 E135 的 upload-store 对应，高可信推断） |
| `~/assets/` | 平台资产，erofs 只读挂载（E208） | 挂载 | nobody:nogroup | 持久（只读） | 重要 | 与 `/opt` 镜像同源（E116） |
| `~/.config/systemd/user/` | 用户级服务单元：livesync-cli.service（用户自建）、multica-daemon.service（排除）、default.target.wants（E224/E152） | unit 文件 | root:nogroup | 持久（文件在持久卷，但 user manager 本身不常驻，E152） | 重要 | 见 §7.1 与 03 号报告 |

### 5.3 浏览器相关落点

| 路径 | 用途 | 文件类型 | owner/权限 | 生命周期 | 重要性 | 依赖关系 |
|---|---|---|---|---|---|---|
| `~/.config/chromium/` | 浏览器用户配置目录（当前仅见 Crash Reports 子项，配置面很薄）（E245） | 配置 | root:nogroup | 持久 | 重要 | 本地浏览器的 profile 落点 |
| `~/.config/chromium-headless/` | 无头 Chromium 配置目录（E245） | 配置 | root:nogroup | 持久 | 重要 | 本地无头浏览/截图路径 |
| `~/.cache/chromium-headless/`、`~/.cache/puppeteer/`、`~/.cache/hatch-thumbnails/` | 浏览器缓存、Puppeteer 浏览器缓存、平台缩略图缓存（E246） | 缓存 | root:nogroup | 持久（可再生） | 辅助 | — |
| `/opt/hatch/bin/browser-broker`、`/opt/hatch/bin/browser-service` | 浏览器任务的代理与服务 CLI（E213） | 可执行 | root | 持久（只读） | 核心 | 云浏览器任务经 broker 路由（与 `/run/hatch/browser-broker-liveness` 信号面对应） |

注：云浏览器本体运行在被租用的远端浏览器环境中，不在本客户机内；本节仅覆盖客户机内可见的浏览器落点。远端部分见 05 号报告。

### 5.4 用户数据区（非平台原生，仅划界）

| 路径 | 用途 | 生命周期 | 证据 |
|---|---|---|---|
| `~/workspace/`（约 4.1G） | 用户工作区总目录：其下 `system/`、`custom-skills/`、`custom-connectors/`、`goals/`、`your_files/`、`user/`、`spaces/`、`space_data/`、`feed/`、`proactivity/`、`scheduler/`、`cron.d/`、`cron_state/` 是平台功能在文件系统上的落点（E244）；其余约 50 个项目目录（cassia、openmuse、agentos-v2、site-deploy 等）为用户项目与产物（E237） | 持久 | E237/E244 |
| `~/vault/`（153M）、`~/obsidian-livesync/` | 用户 Obsidian 加密同步库与 LiveSync 工具链（用户数据/自装）（E236） | 持久 | E236 |
| `~/.ssh/` | 用户密钥材料（仅元数据，内容未读取）（E238） | 持久 | E238 |
| `~/.aws/`、`~/.aliyun/`、`~/.tccli/`、`~/.tencentcloud/`、`~/.insta/`、`~/.x_cookies/`（700） | 各云厂商/服务 CLI 的登录态与配置（用户运维活动产物）（E239） | 持久 | E239 |
| `~/.claude/`、`~/.codex/`、`~/.gemini/`、`~/.kimi-code/`、`~/.agents/` | 第三方 Agent CLI 配置（用户自装工具，非平台原生）（E240） | 持久 | E240 |
| `~/bin/`、`~/go/`、`~/go1.27.2/`、`~/aws-cli/`、`~/.cache/`（工具缓存集合）、`~/tmp-test/` | 用户自装工具链与缓存（E242/E246） | 持久 | E242 |
| `~/.bashrc`、`~/.profile`、`~/.gitconfig`、`~/.bash_history`（600） | 常规 shell 环境与历史（E242） | 持久 | E242 |
| `~/.pi/`、`~/.multica/`、`~/multica_workspaces/` | **排除**（用户自装组件及其工作区）（E241） | 持久 | E241 |

---

## 6. 持久卷与 resume 卷

### 6.1 持久卷 `/dev/mapper/rv`（已验证，E115）

- 块设备 `/dev/mapper/rv`，150G btrfs，挂载参数 `compress-force=zstd:3`、SSD discard、`nosuid,nodev,noatime`（E115/E207）。
- 侦察时已用 8.2G（E115）——用户全部状态（家目录 + workspace 约 4.1G + vault 153M 等）都装在这一个卷里。
- 块设备清单旁证：vda/vdb/vdc（vdc1 未挂载于主视图）、pmem0（p1/p3/p4/p5 分区）、loop0（swap）（E119）。

### 6.2 两个子卷的分工（已验证，E205/E207）

| 子卷 | subvolid | 挂载点 | 内容 |
|---|---|---|---|
| `/home/hatch` | 256 | `/home/hatch` | 用户与平台状态主卷（本报告 §5 全部内容） |
| `/data` | 257 | `/run/hatch/resume` | 恢复/交接（resume/handoff）专用卷（E205/E139） |

设计含义（高可信推断）：把「恢复元数据」与「用户数据」放进**同一设备的两个子卷**，使新实例可以在挂载用户卷的同时，以独立的命名空间路径（`/run/hatch/resume`，位于易失的 `/run` 之下却指向持久介质）访问恢复工件——路径是会话级的，数据是持久的。

### 6.3 resume 卷工件（已验证，E139）

`/run/hatch/resume/` 内含：`execution-ready.marker`（内容为时间戳，本次启动后约 21 秒写入）、`handoff-epoch`、`handoff-marker.slot0`、`hotset.manifest`、`hotset.tier1.manifest`、`index.bin`、`pg-clean.proof`、`profile-sync-checkpoint-v2.json`、`rv-identity-ready`、`first-boot-ensure-stamp.json`、`avatar-video-prepared-v1.json`。逐项解读见 03 号报告 §5。

### 6.4 家目录之上的第二层 overlay（已验证，E207）

`/home/hatch` 本身是「btrfs 子卷 + 其上再叠一层同参数 overlay」的双层结构（E207）。即持久卷之上还有一层 overlay 视图——**高可信推断**：该层用于在不改动底层子卷的前提下拼装/遮蔽部分路径（与 connectors 的 scoped overlay 是同一种手法，E214）。其 upper 的确切位置与用途**未知**。

---

## 7. 核心文件深挖

### 7.1 `~/boot-restore.sh`：易失层的用户级补偿机制（已验证，E235/E153/E154）

- 元数据：4618 B，权限 770，可执行，位于持久卷（E235）。
- 定位：bash 脚本，`set -e`，幂等可重复执行。文件头注释自述：「/ 是临时 overlay，重启会丢失 系统包与用户级服务进程；只有 /home/hatch 是持久的」（E153）——与 E114/E115 的挂载证据完全吻合，是理解本机持久化模型的第一手自证。
- 七个恢复步骤（E154）：

| 步骤 | 动作 | 恢复对象的性质 |
|---|---|---|
| [1/5] | 检查并 apt 安装所需的系统包 | 系统包（overlay 易失） |
| [2/5] | 从持久层回拷用户配置与二进制副本到易失层对应路径 | 配置与二进制的双写恢复（E154） |
| [3/5] | 拉起用户级守护进程（非 systemd 单元者直接 nohup） | 用户自建服务 |
| [4/5] | 拉起需要长连接的用户级服务，失败则转入 120 秒重试循环 | 用户自建长连接服务 |
| [4b] | npm 全局重装 pi CLI | 排除项，仅记存在 |
| [5/6] | 从 `~/.local/bin/multica` 持久副本回拷二进制并启动 daemon | 排除项，仅记存在 |
| [6/6] | 自检：pgrep 用户级服务进程 + 检查其日志就绪标记 | — |
| [7/7] | 重建 `/run/user/0`（700）→ 起会话 dbus-daemon → `nohup /lib/systemd/systemd --user` → `systemctl --user enable --now livesync-cli` | 用户级服务底座 + 自建同步服务 |

- 配套文件：`~/.local/bin/` 下的持久二进制副本（二进制住持久层、运行位在易失层的「双写」模式，E154/E221）。
- 状态印证：本次侦察时 用户级服务、user manager、livesync 全部缺席（E133/E152），与「本次启动后脚本尚未执行」严格一致——反证该脚本是这些组件**唯一的**恢复路径（已验证）。

### 7.2 注入文件族（已验证落点，E225/E243）

注入文件族是平台与主智能体之间的**文件型上下文通道**：平台（或用户）在持久卷上维护一组 Markdown 文件，运行时在每轮对话组装时把它们注入上下文。特征：

- 全部位于家目录根部（不在任何子目录），权限统一 660、属主 root:nogroup（E225）；
- 分工明确：AGENTS.md=操作手册（12432 B，最大）、USER.md=用户档案、SOUL.md=人格、IDENTITY.md=身份、MEMORY.md=长期记忆主文件（25423 B）、TOOLS.md=本地注记、HEARTBEAT.md/PROACTIVE_PREFERENCES.md=主动性机制（E225）；
- 系统提示词正本单独放在 `~/workspace/system/system_prompt.md`（E243），与家目录根部的注入文件分开存放，且留有 66.9K 的 `.bak` 旧本（E226）——提示组装至少有两个来源层（高可信推断）。

工程评价：用「人可读、可手改、随持久卷走」的纯文件做上下文注入，使智能体的行为基线完全可审计、可版本化，代价是注入内容与平台版本之间没有强一致性保证（用户手改后平台升级如何合并，**未知**）。

### 7.3 erofs 镜像与 pmem DAX（已验证，E116/E208/E212/E217）

- 介质：`/dev/pmem0p1`——持久内存（pmem）设备分区，erofs 文件系统，挂载参数含 `dax=always`，即页面缓存旁路、直接映射读取（E208）。
- 挂载点集合：`/opt/hatch`、`/opt/muse/skills`、`/opt/hatch-private/{prompts,configs}`、`/home/hatch/assets`，并 bind 到 `/etc/hosts`、`/etc/resolv.conf`（E116）。
- 含义（已验证事实 + 高可信推断）：平台资产以「内存级介质 + 只读文件系统」分发，读取延迟接近内存、内容不可变、多个挂载点共享同一份物理数据（DAX 零拷贝）。这是把「发行版」做成「固件」的分发模型：客户机内任何进程都无法改写平台代码，升级只能由宿主侧换镜像完成。

### 7.4 connectors 的 scoped overlay（已验证结构，E214/E117；语义为高可信推断）

- 结构：`/opt/hatch/connectors` 之上叠一层只读 overlay，lower=`/run/hatch/connectors-base-lower`，upper=`/run/hatch/connectors-scoped-upper`（E214）；`/opt/hatch/bin` 同样有 scoped overlay（E117）。
- 语义（高可信推断，filesystem 清单第八节归纳 3）：连接器的**可见集合是按会话/权限在运行时动态合成的视图**，而非静态目录——基础层提供全集，作用域层（upper 在易失的 /run 下）按当前 cell 的授权范围（`connector-scopes.conf`、`bin-scopes.conf`，E216/E150）拼装出「本实例可见」的子集。同一镜像可以服务不同授权等级的实例，靠的是挂载拼装而非文件复制。

### 7.5 信号目录：文件型状态通道（已验证，E229/E230/E234）

| 通道 | 形态 | 解读 |
|---|---|---|
| `~/.hatch-db-change-signals/`（约 6.9K 目录项，E230） | 大量小文件 | 平台数据库变更的**文件型信号通道**：以「落一个文件」代替「发一条消息」通知变更（高可信推断）。优点是天然持久、可重放、跨进程无连接状态；代价是目录规模随变更量增长 |
| `~/agents/`（2037 个 `agent-<uuid>` 目录，E229） | 一 agent 一目录 | 子智能体的执行记录以目录为单位落盘，生命周期与记录一一对应 |
| `~/.postgres-ready`（6 B，E234）、`~/runtime.lock`（0 B，E234） | 标记/锁文件 | 就绪与互斥用文件存在性表达——最原始也最可靠的进程间信号（详见 03 号报告 §5） |

这一组证据共同表明（已验证其存在，机制为高可信推断）：**平台在客户机内侧大量使用文件系统作为 IPC 与状态总线**，与 /run/hatch 下的 unix socket 群（E135）构成「socket 管实时请求、文件管状态信号」的双通道格局。

---

## 8. 持久化模型专节

### 8.1 什么活过重启（已验证）

| 类别 | 载体 | 证据 |
|---|---|---|
| 用户全部文件与工作区 | btrfs 子卷 `/home/hatch`（subvolid=256） | E115/E207 |
| 平台状态文件（记忆、注入文件、agents 记录、信号目录、docs） | 同上（位于家目录内） | E225/E228/E229/E230 |
| 恢复/交接元数据 | btrfs 子卷 `/data`（subvolid=257）挂于 `/run/hatch/resume` | E205/E139 |
| 用户密钥、云 CLI 登录态 | `~/.ssh`、`~/.aws` 等（在家目录内） | E238/E239/E155 |
| 用户自建恢复脚本与持久二进制副本 | `~/boot-restore.sh`、`~/.local/bin/*` | E235/E154 |
| 平台代码与资产 | 不依赖本机存储：宿主侧 erofs 镜像（pmem）在每次启动时重新挂载 | E116/E212 |

### 8.2 什么活不过重启（已验证）

| 类别 | 原因 | 证据 |
|---|---|---|
| 根文件系统一切写入：apt 安装的包、`/etc` 修改、`/usr/local` 安装 | upperdir 在 tmpfs | E114/E153/E154 |
| `/tmp`、`/var/tmp`、`/run`（含全部 unix socket、overlay upper） | tmpfs | E118/E137 |
| 全部进程与会话状态（systemd 单元运行态、user manager、dbus） | 内存状态；且平台不提供常驻 user manager | E152/E133 |
| journald 日志 | 存于 `/run/log/journal`（tmpfs） | E128 |
| 浏览器本地缓存以外的临时产物 | 位于易失层者同上 | E209 |

注：浏览器 profile 与登录态的持久化主要发生在云浏览器远端环境，不在本客户机文件系统内，见 05 号报告。

### 8.3 补偿机制（平台侧与用户侧各一套）

**平台侧（原生，已验证存在，细节部分为推断）：**

1. **镜像重挂载**：平台代码/技能/连接器基础层由宿主在启动时以 erofs 重新挂载（E116），不需要客户机内安装步骤。
2. **hotset/handoff 恢复**：持久卷在新实例启动时经 hotset 清单校验后快速就绪（E139），`execution-ready.marker` 在启动后约 21 秒即写入（E139 时间戳），说明恢复是「校验清单 + 就绪标记」的轻量流程而非全量数据搬运（详见 03 号报告 §5）。
3. **scoped overlay 重拼装**：连接器/bin 的作用域视图在 /run 下按 scopes 配置重新合成（E117/E214）。
4. **ensure 型巡检**：如 home-assistant-ensure.timer 每分钟检查并拉起目标服务（E147），以「持续收敛」代替「一次性启动成功」。

**用户侧（自建，已验证）：**

5. **boot-restore.sh**：把易失层上的一切用户资产（系统包、user 级服务底座与用户级服务）写成幂等脚本，重启后一键重建（E153/E154）。其存在本身即是对平台持久化边界的实证测绘：脚本恢复什么，就说明什么会丢。

### 8.4 持久化模型的核心结论

1. **（已验证）持久性由挂载决定，不由路径决定。** 同在 `/run` 之下，`/run/hatch/resume` 是持久的、其余是临时的；同在家目录，`~/assets` 是只读镜像、其余是可写持久卷。读懂这台机器的唯一方法是读挂载表（E114–E118）。
2. **（已验证）平台把「不可变分发」「可变状态」「可丢弃写入」三件事拆到三种介质上**：erofs/pmem（不可变）、btrfs 卷（可变状态）、tmpfs overlay（可丢弃）。三者在家目录与 /opt 的路径层面无缝拼成一棵树，靠挂载而非目录约定实现（E202/E207/E212）。
3. **（高可信推断）家目录即平台的状态数据库外延。** 2037 个 agent 记录目录、6.9K 项的变更信号目录、记忆树与注入文件族都以普通文件落在持久卷上（E225/E228–E230），平台选择用文件系统而非远端数据库承载客户机侧状态，换取的是离线可读、随卷迁移与天然备份语义；远端数据库是否存在、与本地文件如何同步，超出本机证据范围，**未知**。
