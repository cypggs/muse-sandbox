# 文件系统清单证据（Filesystem Inventory）

> 采集时间：2026-12-06 21:53 CST 前后｜方式：全程只读命令（ls/stat/mount/findmnt/du 一级）
> 系统基线：Ubuntu 24.04.5 LTS，内核 `Linux htch-runtime 7.0.0-44-generic x86_64`，PID 1 为 `/usr/lib/systemd/systemd`（`/init` 为其符号链接）（E201）
> 约定：`~/.pi`、`~/.multica`、`/usr/local/bin/multica` 为用户自装组件，按任务要求排除分析，仅在表中标注。
> 凭证类文件（私钥、.pem、/etc/hatch/credentials 等）仅记录文件名/权限/大小，未读取内容。

## 一、根目录与挂载全景（持久化边界核心证据）

| 路径 | 用途 | 类型 | owner/权限 | 生命周期 | 重要性 | 证据 |
|---|---|---|---|---|---|---|
| `/` | 根文件系统：overlay，lowerdir=`/sysroot`（只读基础镜像），upperdir=`/run/hatch/overlay/upper`，workdir=`/run/hatch/overlay/work`，带 `fsync=volatile,metacopy=on` | overlay 挂载 | root:root | **临时**（upper 位于 tmpfs 的 /run 之下，重启即失） | 核心 | E202 |
| `/run` | tmpfs（约 1.6G），承载 overlay upper/work 及 `/run/hatch/*` 运行时挂载点 | tmpfs | root:root 755 | 临时（内存盘） | 核心 | E203 |
| `/run/hatch/` | 平台运行时命名空间目录：auth、blob-proxy、browser-broker-liveness、cell-anchors、egress-tls、noded、privsep、resume、runtime-cell、sandbox、sandbox-api、telemetry、upload-store，多为只读 tmpfs 单独挂载 | 目录+多个 tmpfs 挂载 | root:root | 会话/临时 | 核心 | E204 |
| `/run/hatch/resume` | btrfs 子卷 `/data`（subvolid=257）单独挂载于此，命名指向"恢复/续跑"用途 | btrfs 挂载 | root:root | **持久**（磁盘子卷） | 核心 | E205 |
| `/home` | 仅含 hatch 一个用户目录 | 目录 | root:root | — | 重要 | E206 |
| `/home/hatch` | 持久化主目录：底层为 btrfs 子卷 `/home/hatch`（subvolid=256，/dev/mapper/rv，zstd:3 压缩、SSD discard），其上再叠一层同参数 overlay | btrfs + overlay 叠加 | root:nogroup（家目录 drwxrws---） | **持久**（btrfs 子卷为持久层） | 核心 | E207 |
| `/home/hatch/assets` | 平台静态资产：erofs 只读挂载，源设备 /dev/pmem0p1，`dax=always`（持久内存直读） | erofs 挂载 | nobody:nogroup | 持久（只读镜像） | 重要 | E208 |
| `/tmp` | tmpfs 512M（两条同名挂载记录，size 分别约 812M/512M），nosuid/nodev，uid/gid=131072 | tmpfs | root:root 1777 | 临时 | 重要 | E209 |
| `/dev`、`/sys` | tmpfs 伪装的精简设备/系统视图（/sys 只读、4M 上限、inodes=1024），非完整宿主机视图 | tmpfs | root:root | 会话 | 重要 | E210 |
| `/proc` | 进程伪文件系统，属主 nobody:nogroup | proc | nobody:nogroup | 会话 | 重要 | E210 |
| `/root` | root 家目录，drwx------ | 目录 | root:root 700 | 临时（位于 / overlay） | 辅助 | E211 |
| `/efi`、`/boot` | 引导相关，efi 为 dr-x------ 空目录 | 目录 | root:root | 临时 | 辅助 | E211 |
| `/usr`、`/etc`、`/var` | 标准 Ubuntu 系统树，均落在根 overlay 上（写入进 upper，重启丢失） | 目录 | root:root | 临时 | 重要 | E202 |
| `/mnt`、`/media`、`/srv` | 空置的标准挂载点 | 目录 | root:root | 临时 | 辅助 | E211 |

## 二、平台原生组件落点（/opt）

| 路径 | 用途 | 类型 | owner/权限 | 生命周期 | 重要性 | 证据 |
|---|---|---|---|---|---|---|
| `/opt/hatch` | 平台主体：erofs 只读挂载（/dev/pmem0p1，dax），du 约 3.5G；含 bin、connectors、prompts、runtime-cell、skills、workflow-skills、assets | erofs 挂载+目录 | root | 持久（只读镜像，随平台版本更新） | 核心 | E212 |
| `/opt/hatch/bin` | 平台 CLI 工具集，共 **257** 个条目：各连接器 CLI（gmail 类、airtable、duffel 等）、browser-broker、browser-service、builtin-artifacts、remote-storage 等 | 可执行文件群 | root | 持久（只读） | 核心 | E213 |
| `/opt/hatch/connectors` | 连接器文档/实现目录，其上另叠一层只读 overlay（lower=`/run/hatch/connectors-base-lower`，upper=`/run/hatch/connectors-scoped-upper`）——按作用域动态拼装的连接器视图 | overlay 挂载 | root | 会话（视图层）/持久（基础层） | 核心 | E214 |
| `/opt/hatch/skills` | 系统技能目录，共 **149** 个条目 | 目录 | root | 持久（只读） | 核心 | E215 |
| `/opt/hatch/runtime-cell` | 运行时单元（cell）控制面脚本：control-daemon.sh、control-execd.sh、ensure-rootfs.sh、guest-runtime-env.sh、build-cell-trust-store.sh、bin-scopes.conf、connector-scopes.conf、guest.env、hatch-git 等 | 脚本+配置 | root | 持久（只读） | 核心 | E216 |
| `/opt/hatch/prompts` | 平台提示词资产 | 目录 | root | 持久（只读） | 重要 | E212 |
| `/opt/hatch/workflow-skills` | 工作流技能目录 | 目录 | root | 持久（只读） | 重要 | E212 |
| `/opt/muse` | Muse 产品层：仅 assets 与 skills 两个子目录，erofs 承载（du 显示 0，属 pmem/erofs 统计特性） | 目录 | root | 持久（只读镜像） | 核心 | E217 |
| `/opt/muse/skills` | 产品技能库，共 **57** 个技能目录（documents、flight-booking、shopping、goals、forget、custom-connector-setup 等），每个含 SKILL.md | 目录 | root | 持久（只读） | 核心 | E218 |
| `/opt/muse/assets` | 产品静态资源（artifacts 模板、地图引用等） | 目录 | root | 持久（只读） | 重要 | E217 |
| `/opt/meta-chromium` | 平台定制 Chromium 浏览器本体（约 460M）：chrome 主二进制、chrome_crashpad_handler、icudtl.dat、libEGL/libGLESv2、vk_swiftshader（软件 Vulkan）、locales、MANIFEST.json、README.md | 二进制+资源 | root | 持久（位于 / overlay，实为镜像内置层） | 核心 | E219 |
| `/opt/hatch-image` | 图像生成相关资产：bin、i18n、icons、models、remix-room、three | 目录 | root | 临时（/ overlay） | 重要 | E220 |
| `/opt/hatch-private` | 平台私有资产：configs、prompts 两个子目录 | 目录 | root | 临时（/ overlay） | 重要 | E220 |
| `/usr/local/bin` | overlay 上的本地安装区：multica（用户自装，排除）、insta、pi 等均在此，重启丢失需靠 boot-restore 恢复 | 目录 | root | 临时 | 重要 | E221 |

## 三、/etc 平台相关配置

| 路径 | 用途 | 类型 | owner/权限 | 生命周期 | 重要性 | 证据 |
|---|---|---|---|---|---|---|
| `/etc/hatch/` | 平台配置目录，仅三项：`credentials`（目录，未读内容）、`env`、`env.override` | 配置 | root | 临时（/ overlay） | 核心 | E222 |
| `/etc/systemd/` | 系统级 systemd 配置（标准 Ubuntu + 平台调整） | 配置 | root | 临时 | 重要 | E223 |
| `~/.config/systemd/user/` | 用户级服务单元：livesync-cli.service（用户自建）、multica-daemon.service（用户自装，排除）、default.target.wants | unit 文件 | root:nogroup | 持久（位于 ~） | 重要 | E224 |

## 四、家目录（~）结构：平台原生 vs 用户数据

家目录属主为 root:nogroup、权限 drwxrws---（setgid），实际登录用户即 root（$HOME=/home/hatch）。

| 路径 | 用途 | 类型 | owner/权限 | 生命周期 | 重要性 | 证据 |
|---|---|---|---|---|---|---|
| `~/AGENTS.md`（12432 B）、`~/SOUL.md`（795 B）、`~/IDENTITY.md`（253 B）、`~/USER.md`（3592 B）、`~/TOOLS.md`（337 B）、`~/HEARTBEAT.md`（113 B）、`~/PROACTIVE_PREFERENCES.md`（1136 B） | 运行时注入文件：每轮对话注入主智能体的操作手册/人格/身份/用户档案 | 文本配置 | root:nogroup 660 | 持久 | 核心 | E225 |
| `~/MEMORY.md`（25423 B） | 主智能体长期记忆主文件 | 文本数据 | root:nogroup 660 | 持久 | 核心 | E225 |
| `~/system_prompt.md.bak`（66900 B） | 系统提示词备份副本（与现行注入体系并存的旧件） | 文本 | root:nogroup 644 | 持久 | 重要 | E226 |
| `~/docs/` | 平台官方文档目录（26 项）：muse.md、spaces.md、artifacts.md、browser.md、connectors.md、memory.md、privacy-and-credentials.md 等 + channels、chat、devices 子目录 | 文档 | root:nogroup | 持久 | 核心 | E227 |
| `~/memory/` | 记忆树：每日日志、people/、groups/、bank/、index/（运行时管理） | 数据 | root:nogroup | 持久 | 核心 | E228 |
| `~/agents/` | 子智能体运行记录目录，**2037** 个 `agent-<uuid>` 条目 | 数据 | root:nogroup | 持久 | 重要 | E229 |
| `~/.hatch-db-change-signals/`（目录项约 6.9K） | 平台数据库变更信号通道（文件型信号） | 运行时通道 | root:nogroup | 持久/会话 | 重要 | E230 |
| `~/hooks/`、`~/subscriptions/`、`~/side-chats/`、`~/dreams/`、`~/config/`、`~/data/` | 平台机制目录：钩子、订阅、侧边聊天、梦境对齐合成、配置与数据 | 目录 | root:nogroup | 持久 | 重要 | E231 |
| `~/assets/` | 平台资产（erofs 只读挂载，见 E208） | 挂载 | nobody:nogroup | 持久（只读） | 重要 | E208 |
| `~/.pki/` | 平台 PKI 材料目录，其下 nssdb 为只读 tmpfs 挂载 | 目录+tmpfs | nobody:nogroup | 会话 | 重要 | E232 |
| `~/.stagged-uploads/` | 上传暂存区：只读 tmpfs 单独挂载（平台注入的待处理上传） | tmpfs 挂载 | nobody:nogroup | 会话 | 重要 | E233 |
| `~/.postgres-ready`（6 B） | 平台内嵌 Postgres 就绪标记文件 | 标记文件 | nobody:nogroup 644 | 会话 | 重要 | E234 |
| `~/runtime.lock`（0 B） | 运行时互斥锁文件 | 锁文件 | root:nogroup | 会话 | 辅助 | E234 |
| `~/boot-restore.sh`（4618 B，770，可执行） | 重启恢复脚本：/ 为临时 overlay 的直接对策证据，重装系统包、恢复用户级服务与 LiveSync 等（内容由另一路深挖） | 脚本 | root:nogroup 770 | 持久 | 核心 | E235 |
| `~/vault/`（153M） | 用户 Obsidian 加密同步库（LiveSync，用户数据） | 用户数据 | root:nogroup | 持久 | 重要 | E236 |
| `~/obsidian-livesync/` | LiveSync 官方仓克隆（用户自装工具链） | 用户数据 | root:nogroup | 持久 | 辅助 | E236 |
| `~/workspace/`（du 约 4.1G） | 用户工作区总目录（见第五节） | 用户数据+平台子目录混合 | root:nogroup | 持久 | 核心 | E237 |
| `~/.ssh/`（drwx------） | 用户密钥材料（仅记录元数据，内容未读取） | 密钥文件 | root:nogroup | 持久 | 核心 | E238 |
| `~/.aws/`、`~/.aliyun/`、`~/.tccli/`、`~/.tencentcloud/`、`~/.insta/`、`~/.x_cookies/`（700） | 各云厂商/服务 CLI 的登录态与配置（用户运维活动产物） | 配置/登录态 | root:nogroup | 持久 | 重要 | E239 |
| `~/.claude/`、`~/.codex/`、`~/.gemini/`、`~/.kimi-code/`、`~/.agents/` | 第三方 Agent CLI 的配置目录（用户自装工具，非平台原生） | 配置 | root:nogroup | 持久 | 辅助 | E240 |
| `~/.pi/`、`~/.multica/`、`~/multica_workspaces/` | **用户自装，排除**（pi agent / multica daemon 及其工作区） | — | — | 持久 | — | E241 |
| `~/.bashrc`、`~/.profile`、`~/.gitconfig`、`~/.bash_history`（600） | 常规 shell 环境与历史 | 配置 | root:nogroup | 持久 | 辅助 | E242 |
| `~/bin/`、`~/go/`、`~/go1.27.2/`、`~/aws-cli/` | 用户自装工具链（Go 工具链、AWS CLI 等） | 二进制 | root:nogroup | 持久 | 辅助 | E242 |

## 五、~/workspace 一级结构

| 路径 | 用途 | 类型 | 生命周期 | 重要性 | 证据 |
|---|---|---|---|---|---|
| `~/workspace/system/system_prompt.md` | 平台系统提示词正本所在目录（workspace 内仅此一文件）。已读前 30 行确认性质：为人格/价值观基线文本（"You are a friendly and intelligent personal assistant…Truth/Beauty/Respect…"），即主智能体系统提示的源文件 | 平台文件 | 持久 | 核心 | E243 |
| `~/workspace/custom-skills/`、`~/workspace/custom-connectors/` | 用户级自定义技能与连接器（平台扩展机制的用户落点） | 平台机制+用户内容 | 持久 | 核心 | E244 |
| `~/workspace/goals/`、`~/workspace/your_files/`、`~/workspace/user/`、`~/workspace/spaces/`、`~/workspace/space_data/`、`~/workspace/feed/`、`~/workspace/proactivity/`、`~/workspace/scheduler/`、`~/workspace/cron.d/`、`~/workspace/cron_state/` | 平台功能（目标、交付文件、空间、Feed、主动性、调度）在文件系统上的落点 | 平台机制目录 | 持久 | 重要 | E244 |
| `~/workspace/cassia/`、`~/workspace/openmuse/`、`~/workspace/agentos-v2/`、`~/workspace/site-deploy/` 等其余约 50 个项目目录 | 用户项目与产物（代码、部署、研究材料） | 用户数据 | 持久 | 重要 | E237 |

## 六、浏览器相关落点

| 路径 | 用途 | 类型 | owner/权限 | 生命周期 | 重要性 | 证据 |
|---|---|---|---|---|---|---|
| `/opt/meta-chromium/` | 定制 Chromium 本体（见 E219），含软件渲染栈（SwiftShader Vulkan/ANGLE），适配无 GPU 的沙盒渲染 | 二进制 | root | 持久（镜像层） | 核心 | E219 |
| `~/.config/chromium/` | 浏览器用户配置目录（当前仅见 Crash Reports 子项，配置面很薄） | 配置 | root:nogroup | 持久 | 重要 | E245 |
| `~/.config/chromium-headless/` | 无头 Chromium 配置目录 | 配置 | root:nogroup | 持久 | 重要 | E245 |
| `~/.cache/chromium-headless/`、`~/.cache/puppeteer/`、`~/.cache/hatch-thumbnails/` | 浏览器缓存、Puppeteer 浏览器缓存、平台缩略图缓存 | 缓存 | root:nogroup | 持久（可再生） | 辅助 | E246 |
| `/run/hatch/browser-broker-liveness` | 浏览器代理（browser-broker）存活信号的只读 tmpfs 挂载点 | 运行时信号 | root | 会话 | 重要 | E204 |
| `/opt/hatch/bin/browser-broker`、`/opt/hatch/bin/browser-service` | 浏览器任务的代理与服务 CLI | 可执行 | root | 持久（只读） | 核心 | E213 |
| `~/.config/gh/`、`~/.config/instabox/` 等 | 用户工具配置（gh、instabox） | 配置 | root:nogroup | 持久 | 辅助 | E247 |

## 七、临时、缓存与日志

| 路径 | 用途 | 类型 | owner/权限 | 生命周期 | 重要性 | 证据 |
|---|---|---|---|---|---|---|
| `/tmp` | 当前仅见 2 个 zeitgeist 解析产物（.json/.xml）；实证为易失区（历次任务产物均不跨重启） | tmpfs | 1777 | 临时 | 重要 | E209 |
| `~/.cache/`（一级） | 工具缓存集合：aria2、bun、go-build、pip、pnpm、node-gyp、huggingface、kimi-code、share-snapshots、unkernel 等 | 缓存 | root:nogroup | 持久（可再生） | 辅助 | E246 |
| `/var/log/` | 精简系统日志：journal/（systemd-journal 组）、dpkg.log（19226 B）、apt/、wtmp/btmp/lastlog；无 rsyslog 常规日志群 | 日志 | root:syslog 等 | 临时（/ overlay） | 重要 | E248 |
| `~/.bash_history` | shell 历史（600 权限），运维活动留痕 | 日志性文件 | root:nogroup 600 | 持久 | 辅助 | E242 |
| `~/tmp-test/` | 用户临时测试目录 | 目录 | root:nogroup | 持久 | 辅助 | E242 |

## 八、持久化模型小结（基于以上证据的归纳）

1. **三层存储分工**（已验证）：①只读镜像层——/opt/hatch、/opt/muse、~/assets 以 erofs 挂载自 /dev/pmem0p1（DAX 直读），平台代码/技能/连接器不可变分发；②持久数据层——/home/hatch 为 btrfs 子卷（/dev/mapper/rv，subvolid=256），另有 /data 子卷（subvolid=257）挂在 /run/hatch/resume；③易失层——根 overlay 的 upperdir 位于 tmpfs 的 /run/hatch/overlay/upper，/tmp、/run 均为 tmpfs，故 /usr/local、/etc、/var 的一切写入重启即失（E202、E205、E207）。
2. **boot-restore.sh 是易失层的补偿机制**（已验证存在）：持久层里放一份恢复脚本，重启后重建 overlay 层状态（E235）。
3. **连接器视图是运行时拼装的**：/opt/hatch/connectors 上叠作用域 overlay（upper 在 /run 下），说明连接器的可见集合是按会话/权限动态合成的，而非静态目录（E214，高可信推断）。
4. **家目录即数据库外延**：agents/（2037 个 agent 记录目录）、.hatch-db-change-signals/、memory/ 等表明平台把大量状态以文件形式落在持久家目录，而非仅存远端（E228–E230）。
