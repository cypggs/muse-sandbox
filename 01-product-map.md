# 01 产品交互地图（Product Map）

> 本章证据基础：以 `evidence/product-surface-inventory.md`（E601–E665，**文档证据**，来源为平台自带文档 `~/docs/`）为主；涉及 VM 侧实现时引用其他证据文件的**实测证据**（E1xx 进程/服务、E3xx 网络、E4xx 浏览器、E5xx 控制面）。
> 证据分档：**文档证据**＝平台文档明确写出；**实测证据**＝本机实际观察确认；**推断**＝多项证据支持但未直接验证；**未知**＝无证据，不臆测。
> 重要边界：文档证据描述的是位于本机之外的 App/Web 客户端 UI，本研究未在本机实际观察到这些界面；文档明确声明「未列出的具体行不是已知事实」，审批卡的布局/按钮/措辞不可描述，唯一保证的契约是「用户看到自己在批准什么且必须显式批准」（product-surface-inventory 附注）。

---

## 1. 产品定位与核心场景

| 问题 | 结论 | 证据 |
|---|---|---|
| 产品是什么 | Muse：每位用户拥有**一个专属 agent**，运行在**自己的专属计算机**上，跨会话持续存在（E601，文档证据） | E601 |
| 客户端形态 | Web 应用（muse.ai）、iOS/Android 应用、Mac 应用、Chrome 扩展（侧边栏）（E601，文档证据） | E601 |
| 社交形态 | 所有对话严格一对一，App 内无群聊、无共享聊天；他人账号有各自独立的 agent，无法查看或加入本用户的聊天（E601、E606，文档证据） | E601、E606 |
| 模型层对用户的可见性 | **没有用户可见的模型切换设置**；付费计划运行 Muse Spark + Muse Wonder（Wonder 承担主对话、artifact 构建、定时运行、子 agent 与后台工作），免费计划运行 Muse Spark（E602，文档证据） | E602 |
| 上线与可用范围 | 2026-09-08 上线；可用地区为美国、加拿大、日本、新加坡（E601，文档证据） | E601 |
| agent 的独立身份 | agent 拥有自己的 muse.ai 邮箱（Muse Mail），与用户邮箱分离，用户可打开阅读管理；付费计划、符合地区逐步放量，保密 VM 不可用（E603，文档证据） | E603 |

**核心场景归纳（推断，基于 E601–E665 的功能分布）**：① 持续对话与任务委托（聊天面）；② 后台自主工作与主动投递（Feed、Ideas、Goals 简报、定时任务、主动 editions）；③ 内容生产与交付（Artifacts/Spaces、Library）；④ 现实世界行动（电话外呼、购买、设备控制）；⑤ 跨表面连续性（同一 agent 出现在 App、WhatsApp、Instagram、配对设备上）。

---

## 2. 六个一级表面族（功能树）

依据 product-surface-inventory 附注，产品面可归为六个一级表面族；记忆、设置、权限为贯穿各表面的**横切面**。

```
Muse（E601）
├── ① App/Web 客户端族：iOS / Android / Web / Mac 应用 + Chrome 扩展（E601、E604、E658）
│   ├── 导航骨架：标签栏（可重排）+ Spaces 侧边栏区（E604、E605）
│   ├── 状态屏：Activity / Approvals / Upcoming / Identity / Mail（E609–E613）
│   └── 设置体系：通用项 / Permissions / Connectors / Wallet / 凭证库 / Data Controls（E614–E620）
├── ② 标签页内容面族：Chat、Feed、Ideas、Goals、Library、Connections、Spaces（E604）
│   ├── Chat（含侧聊，E606、E621–E623）
│   ├── Feed（E624–E627）
│   ├── Ideas（E628–E629）
│   ├── Goals（E630–E632）
│   ├── Library 与文件（E636–E639）
│   └── Artifacts / Spaces（E633–E635）
├── ③ 消息通道面族：WhatsApp 侧聊、Instagram 内嵌面（E640–E643）
├── ④ 设备面族：配对 iPhone / Android、Mac（兼设备）、Home Link、Gadgets（E656–E662）
│   └── Tailscale 为 VM 侧网络关系，非用户界面（E663）
├── ⑤ 语音与电话面族：实时语音、听写/语音笔记、电话外呼、短信（经配对设备）（E644–E649）
└── ⑥ 钱包/支付面族：Wallet 设置面、聊天内购买审批、支付限额与保障（E650–E652）
横切面：记忆（E653–E655）、设置（E614–E617）、权限（E618–E619）、通知与主动投递（E646–E647）、数据与账户（E664–E665）
```

---

## 3. 逐表面详解

每项按四问组织：**用户看到什么 → 解决什么问题 → 背后组件（可知的）→ 数据存哪**。

### 3.1 客户端骨架与导航

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 默认标签页体系（E604） | 移动端底部导航栏 / Web 左侧图标栏；默认顺序 Chat、Feed、Ideas、Goals、Library；标签可拖拽重排、可移入/移出 spaces 区；Chat 恒为第一且不可移动/移除；移动端导航栏最多 5 个标签 | 让高频表面一键可达，同时允许个人化排序 | 客户端导航状态：Web 与移动端**共用一份保存的顺序**（E604，文档证据） | 账号级保存的标签顺序（文档证据）；具体存储位置**未知** |
| Spaces 侧边栏区（E605） | 侧边栏导航下方的 spaces 区；新 space 默认进侧边栏，放进 spaces 区时置顶；space 可在侧边栏与 Library 之间移动（仅用户要求时） | 把用户自建的页面/应用提升为一级导航 | space 即 web artifact 的新名称（E605）；打开/编辑/置顶/分享不改变其位置 | artifact 本体存于用户自己的 Muse 环境（E633） |
| Web 专属导航（E607） | 左 rail：Chat 与 Search 固定顶部，其下导航标签、分隔线、spaces 区，溢出收进「…」；窄窗口 rail 隐藏改图标底部栏；Cmd+K 快速搜索面板（可搜对话、artifact、文件、目标，并可把输入直接作为聊天消息发送）；/artifacts URL 可直达但导航中无 Artifacts 入口 | 大屏信息密度与键盘流效率 | 服务端全文搜索（见下行）；快捷键体系：Cmd+J 回聊天、Cmd+Shift+K 聊内搜索、Cmd+, 设置、Cmd+P 文件快速打开、Shift+Esc 聚焦输入框、Esc 停止流式回复（E607） | — |
| 聊天搜索（E608） | Web rail 的 Search 入口 / Android 头部与侧边面板搜索 / iOS 线程搜索；边打边出，结果按时间倒序、带片段与来源聊天标注 | 在长期积累的全部对话中找回内容 | **服务端**对主聊与全部侧聊（含已归档、通道关联）的每条可见消息建全文索引；整词匹配、大小写不敏感、末词前缀匹配；删除消息/聊天同步从索引移除；隐藏的系统/后台消息永不入索引（E608，文档证据） | 服务端索引（文档证据）；索引存储细节**未知** |

### 3.2 状态屏（点 agent 头像）

状态屏是用户观察与控制 agent 的仪表盘：点 agent 头像打开，Web 上以右侧面板呈现，含 Activity、Approvals、Upcoming（全平台），Identity（Web 与多数 iPhone，当前 Android 无），Mail（开通 Muse Mail 时出现）（E609，文档证据）。

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| Approvals 审批（E610） | 状态屏标签页，展示待处理的权限请求；审批请求可达手机推送通知，Android/iOS 通知栏内直接有 Allow/Deny 按钮 | agent 执行敏感动作前获得用户显式批准 | 平台差异：iOS 需解锁并前台打开 App 才生效，Android 后台即决定；Android 上划掉通知等同 Deny（E610，文档证据）；VM 侧审批经 Sentinel 权限层裁决（推断，依据 E641「决定权属 Sentinel」与控制面 privsep 代理 E507，实测证据） | 审批记录落点**未知**（文档未述） |
| Activity 活动日志（E611） | agent 近期动作日志；Web 上运行中条目悬停有 Stop 控件可取消该工作 | 让用户看见 agent 正在做什么、并能叫停 | VM 侧对应 hatch daemon 的任务执行（E129，实测证据）；日志由 VM 产生、客户端呈现（推断） | VM 侧日志（推断）；保留期**未知** |
| Upcoming 计划任务视图（E612） | 用户的定时任务列表与运行历史（三端均显示）；详情视图可删除任务（系统自有任务拒绝删除）；Web/iOS 的 Edit 是**起草一条聊天消息**、用户发送后才生效；Android 无编辑控件，改动靠在聊天里要求 agent；Web 任务详情另有 View permissions 按钮直达该任务的专属权限屏；新建定时任务时聊天里出现卡片，按钮直达 Upcoming 中该任务 | 让不可见的后台调度变得可见、可删、可改权限 | 定时任务由 agent 运行时调度（文档证据）；VM 本机**无 cron 守护与用户 crontab**（E156，实测证据），故调度不在 VM 本地 cron 层（推断：由平台运行时/控制面承担） | 任务定义存于平台数据库（E512–E516 显示 DB 不在本 VM 内，实测证据+推断） |
| Identity 身份（E613） | 头像与名字；Change avatar / Edit name 会在聊天框**起草一条消息**（如「Change your avatar to」），用户补全发送后 agent 执行；Web 的 Identity 标签可打开对话框编辑 MEMORY、SOUL、IDENTITY 三个文件 | agent 的身份与记忆对用户透明且可直接编辑 | 记忆即该可编辑文件本身，不是行列表（E613，文档证据）；VM 侧对应家目录下的人格/记忆文件（实测证据，filesystem-inventory §四） | 用户 VM 的家目录文件（实测证据） |

### 3.3 设置体系与权限横切面

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 设置总入口（E614） | iOS 齿轮图标 / Android 侧边面板头部齿轮 / Web 左 rail 底部菜单打开对话框（Web 无可收藏的独立设置页）；通用项含 Messaging channels、Connectors、Wallet、Secure credentials store、Permissions（独立窗格，三端均有）、Help/Legal、Log out、数据窗格（「Download your agent data」） | 账号、连接、凭证、权限的统一控制台 | AI 训练退出在每个表面的数据窗格中；保密 VM 不显示该项、也无邀请码兑换入口；Reset 位于 Data Controls 之下；「删除账号」不在任何设置行中，走 Meta Accounts Center（E614，文档证据） | 账号级设置（文档证据）；落点**未知** |
| iOS 设置行序（E615） | 顶部 Subscription 卡（用量计、管理、升级），其后 Connectors、Devices、Wallet、Secure credentials store、Permissions、Messaging channels、Confidential VM（仅保密会话）、Notifications、Appearance、Data controls、Report an issue、Help & support、Legal info、Accounts Center、Log out | — | iOS 无 Default Assistant 行、无应用内生物识别锁（Face ID 锁为 Android 独有）；Secure VM 聊天头部有 Invite 按钮，Redeem token 仅加入后 48 小时内可兑（E615） | — |
| Android 设置与独有项（E616） | 行序与 iOS 大体相同；独有 App lock（生物识别）、Set as default assistant（其屏内有「Conversations in side chat」开关，把默认助理对话路由到新侧聊）、Add to home screen；Data controls 内含 Archived side chats 入口 | 把 agent 设为系统级默认助理、把对话钉到主屏 | 凭证库中每条凭证有 Agent permissions 选择（自动使用 / 每次先问）；Devices 当前设备详情有 Manage permissions 逐项开关与三档 Location（Never / 使用 App 时 / Always）；Notifications 行恒在，但启用开关需 Android 13+（E616） | — |
| Web 设置窗格（E617） | General、Messaging Channels（仅账号启用通道时可见）、Devices（**只读**：无配对/改名/移除控件）、Connectors（搜索 + Available/Connected 切换）、Wallet、Secure credentials store（可手动增删改登录并逐条设 agent 权限）、Permissions、Data Controls、Confidential VM、Help & Support、Legal info、Log out；通知是浏览器权限，不是应用窗格 | — | **Language 选择只改该浏览器 Web 界面语言，不改 agent 回复语言，但会随账号请求传播**：之后新写的 Feed 帖子、Ideas、主动消息在所有设备上都用该语言，已有内容不翻译（E617，文档证据） | — |
| Permissions 权限面（E618） | Settings > Permissions 独立标签：总览含 Connector 与 Web-access 两套默认值及「Reset approvals to defaults」；分行管理 Connectors、Websites（已允许网站列表，可逐个 Revoke）、Artifacts、Scheduled tasks、Direct network protocols（SSH、发邮件、邮箱访问、数据库、FTP、外部 DNS 等 TCP/UDP 行，每行仅 Deny/Ask 两档，默认 Deny；外部 DNS 的 Ask 为常设许可、无逐次审批） | 把「agent 能做什么」收敛为可审计、可撤销的显式清单 | 打开单个 artifact/任务显示其**专属权限编辑器**：逐连接器的 Read/Write 可设 Allow/Ask/Deny（仅对该条目），并列出该条目被允许的网站可逐个撤销；Idea 与 Feed 的授权不出现在这些 Web 列表中（E618，文档证据）；VM 侧对应 privsep 特权分离代理层（E507，实测证据，推断为执行点之一） | 权限状态存于平台侧（推断）；VM 侧落点**未知** |
| Connectors 连接器面（E619） | Settings > Connectors：详情页含断开与该连接器的权限树；支持多账号的连接器列出各账号（Default 徽标、Add account、逐账号断开）；未授予权限显示「Needs additional access」并有 Add 控件打开提供方同意屏；对某收件人的 Gmail 发送/日历邀请/Drive 分享被设为免问后，详情页出现 Manage recipient permissions 可逐项 Revoke | 把第三方账号能力按动作粒度授权给 agent | 每棵权限树末尾有 **Background sync 行**（Allow/Deny，默认 Allow）：设 Deny 后用户未发起的工作（系统定时任务、Feed/Ideas 生成、主动工作、后台源同步）不再使用该连接器，但用户自己的聊天、自建页面/应用内动作、自建计划仍可用；Deny 不断开账号（E619）；Browser 连接器恒开不可断开，其详情页是浏览器权限套件（访问网站、下载、上传、填已存凭证，各 Allow/Ask/Deny；上传仅 Ask/Deny）（E619） | 连接器凭证经 privsep 代理隔离（E507，实测证据）；令牌落点**未知** |
| 从其他应用分享进入（E620） | iOS 分享扩展 / Android 分享目标：接受链接、图片、文本、文件，暂存到输入框由用户发送；**不会自动发送** | 把外部内容低摩擦地喂给 agent，同时保留发送决定权 | 客户端分享扩展（文档证据） | 暂存于客户端输入框（文档证据） |

### 3.4 聊天面

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 侧聊（E606） | 按主题组织的多个一对一对话，出现在侧边栏（但不是 space）；无「添加他人」控件；Invite 按钮分享的是 Muse 推荐邀请而非聊天访问权 | 按主题隔离上下文，避免主聊被杂事污染 | 每个对话有 chat UUID；回复归属于接纳该用户消息的那个聊天，运行时在执行前捕获其 UUID 与绑定权威，模型不能选择回复表面（E640，文档证据） | 主聊与侧聊记录存于平台数据库（E512–E516，实测证据+推断）；记忆搜索可附带主聊与个人侧聊的匹配摘录（E653） |
| 消息长按菜单与手势（E621） | 长按菜单＝反应托盘 + 条件行：Reply、Copy、Select、Share、View sources（带引用时）、Save to Photos（图片，iOS）、Delete（仅自己的消息）；手势含滑动回复、媒体查看器捏合/双击/拖动关闭、摇一摇报 bug、截图标注、接管实时 VM 浏览器时的触控 | 移动端高频消息操作的效率 | 删除自己的消息：移动端长按 Delete（首次有一则一次性说明，无逐次确认），Web 上 Delete 有确认对话框（E621） | 被删消息同步从搜索索引移除（E608） |
| 平台独有聊天交互（E622） | iOS：Library 置顶 artifact 可长按拖拽重排；Android 独有：把工作区文件/文件夹行滑入输入框以在聊天中讨论、Goals 标签拖拽目标重排/嵌套/提子目标、双击 agent 消息切换爱心反应；Web 聊天内右键图片/视频有 Download | 各平台顺应自身交互惯例 | 平台客户端各自实现（文档证据） | — |
| 消息分享（E623） | 移动端长按消息调起分享表：系统分享表、Copy link、OS Messages、Threads、WhatsApp、Messenger、Instagram Direct/Stories、X（iOS）；Android 相同但无 Copy link；**Web 无分享消息动作** | 把单条消息外发到社交渠道 | artifact 分享是另一条路径（E633–E634） | — |

### 3.5 Feed

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| Feed 标签（E624） | 默认标签之一；Web 全新 Feed 显示带 Edit 与 Generate 按钮的提示卡，移动端 Feed 标签内有提示编辑器；帖子是 agent 按一份纯文本提示（brief）新写的短篇编辑帖 | 让 agent 在用户不发问时也持续产出有价值的阅读物 | **不是聚合器**：不摄入、不转载外部来源，无法订阅网站/RSS，每帖均为新写；后台进程按**系统控制的排期**生成，用户与 agent 都不能改排期、不能加速；新帖静默出现在 Feed 标签，无推送、无聊天消息宣告；生成无用户可达的开关，被远程禁用后用户侧无控件可恢复（E624，文档证据） | 帖子存于平台侧（推断）；生成在用户 VM/后台进程执行（推断，依据 E602 Wonder 承担后台工作） |
| 内容来源与口味（E625） | 帖子取材于实时网络搜索与页面阅读、社交平台、用户已连接服务（邮件、日历、金融、健康等）、用户自身上下文（brief、档案与记忆、活跃目标、过往帖子防重复）；引用链接必须真实、禁止编造 URL | 个性化与可信引用 | 写作方读取一份「口味摘要」，由用户对帖子的反应、讨论帖子时的话、近期主聊对话学习而来；**仅阅读不算口味证据**；口味摘要只取主聊（不含侧聊），不与其他读者共享，帖子永不引用其为来源（E625） | 口味摘要为用户专属数据（文档证据）；落点**未知** |
| 排序（E626） | 部分读者：最近三天按有用度排序（未看过的、要求行动的、临近截止的靠前，过期截止下沉），更早日期与另一部分读者保持发布顺序；用户在标签内时顺序冻结，访问期间新帖置顶，下次访问重排；用户手动重排某天后，新帖排在其安排之上 | 信息流的时效与尊重用户手动安排 | 全新读者 Feed 以固定的一组入门帖开头（Getting started，随构建发布、不取材于该读者），每台机器只播种一次、永不重写，用户删掉即保持删除（E626） | — |
| 定制与单帖操作（E627） | Web 提示卡/页眉与移动端均有提示编辑器，也可直接在聊天里要求 agent 改 brief；每帖控件：Love 反应、Discuss（起一条携带该帖的聊天消息，非公开线程）、idea 单元上的 idea-build、菜单含 Why I created this（带该项的帖）与 Delete | 用户对信息流口味的持续调教 | 真正改动文本的保存会**立即在后台启动一篇新帖**、就绪后置顶，已存文本原样再存不触发；已发帖不自我重写；agent 可按要求触发一次生成或单独写/改/删/重排某帖（E627）；Web Feed 页眉无搜索框，历史帖可由 agent 用搜索代查 | — |

### 3.6 Ideas

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| Ideas 标签与卡片（E628） | 默认标签之一（Web 与双移动端主导航）；Android 另在聊天头部，iPhone 在 Chat info 内；卡片是 agent 提出的「可为用户构建或去做」的建议，带构建动作（Web 文案「Let's do it」），用户选中即由 agent 构建 | 把 agent 的主动建议变成一键可执行的待办 | Feed 中部分帖子来自 ideas，在所有平台都带同一构建动作（E628）；构建由 agent 在 VM 内执行（推断） | 卡片状态存于平台侧（推断） |
| 卡片生命周期（E629） | 卡片长按出 dismiss 控件（仅用户可操作） | 防止建议堆积成噪音，同时保留用户主权 | **agent 无法移除或 dismiss 任何卡片，无此工具**；卡片自动退役：到达过期时间、已被构建、或比最新一次 Ideas 刷新旧约两周；后台 Ideas 进程也可提前退役已完成/已取消/不再适用的卡片；发送进聊天的卡片：Android 可原地运行并显示实时进度，iPhone 点开进详情视图、不原地运行（E629） | — |

### 3.7 Goals

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| Goals 标签（E630） | 列出 active 与 completed 的目标；每个目标有 Complete（可撤销完成）、Rename、Delete（需确认）按钮 | 把长期意图变成 agent 持续维护的里程碑 | 目标由 Muse 维护管理；**只有 active 与 completed 两态，无暂停态**；想休息只能静音该目标的主动推送、记一条进展、或标记完成日后再重开（E630，文档证据） | 目标数据存于平台数据库（推断，依据 E512–E516） |
| 子目标与进展记录（E631） | 目标内 Add Subgoal 按钮；点它不是打开表单，而是**起一条给 agent 的聊天消息**，由 agent 创建子目标；目标恰好嵌套一层（可有子目标，不可更深）；agent 可记录带日期的进展条目（构成目标历史，可修正/删除错误条目） | 用对话代替表单录入，保持单一交互范式 | 删除目标会连带删除其子目标、历史、简报与归属的定时任务；完成或放弃的目标应标记 completed 而非删除（E631） | — |
| 目标简报 Briefings（E632） | 附在目标上的渲染信件（Letter），带短附言 | 让长期目标有周期性的书面进展汇总 | 简报由后台进程撰写；**排期由系统控制，不能按需运行、不能承诺时间**；某个目标可能尚无简报；agent 可应要求删除某份简报，或在聊天中以信件卡再展示已有简报；**目标本身不运行任何东西**，真正的后台工作只经由归属该目标的定时任务发生（E632） | — |

### 3.8 Artifacts 与 Spaces

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| Artifacts 三类（E633） | Library 中可见；Web 可经 /artifacts 直达；三类：文档（PDF、Word、表格、幻灯片、Markdown 等，下载后归用户离线使用）、页面（从 agent 电脑**实时托管**的静态网站，用户设备不装任何东西、无离线模式）、交互应用（同样实时托管，且可存自己的数据） | 把 agent 的产出从聊天附件升级为可长期访问的文档/网站/应用 | 页面与文档本身不持有实时状态；artifact 与其数据都存放在**用户自己的 Muse 环境**中（交互应用的记录存其自有数据库，跨重启与更新持久）；在用户发布前不托管到别处（E633，文档证据）；VM 侧页面由本机服务实时提供（推断） | 用户 VM 环境内（文档证据 + 实测证据：workspace 文件落点，filesystem-inventory §五） |
| 发布与共享审批（E634） | artifact 菜单的 Share 控件（全平台；移动端仅出现在可发布的 artifact 上）；分享＝发布到公开链接 | 对外发布是高风险动作，需要逐次显式同意 | 仅静态 artifact 可发布，交互应用不可公开；**每一次发布、以及对已发布链接的每一次后续更新，都需要一次新的单点审批，审批一次性、永不持久**（无自动发布、无常设批准模式），已发布页面不自动更新；Connections 可在不发布的情况下打开用户分享给它的 Space（走 connection.share 及其审批流），其他 Space 保持私有；artifact 分享没有直接发社交帖的路径（E634） | — |
| Artifact 删除（E635） | 删除动作（须先警告用户） | — | 删除是**永久的**：移除 artifact 及其数据、拆除托管、撤销公开分享；工作区文件的 30 天回收站**不适用于** artifact（E635） | — |

### 3.9 Library 与文件

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| Library 标签（E636） | 默认标签之一；Web Library 侧边栏含 Artifacts（全部/文档/web artifacts）与 Media（图片/视频）区及 System files 入口；头部有排序（最近打开/最近创建/标题）、网格/列表视图、Select 多选删除；每卡菜单 Pin、Share、Download、Delete | 为用户制作与保存的内容提供统一浏览目录 | System Files 区是 agent 自己文件系统的窗口（含记忆、身份等文件），显示时 App 在顶部加一条「About this file」说明——**该说明不属于文件本身**，读取/编辑/下载/数据导出均不含它（E636） | 文件实际存放在 agent 电脑的主目录中，**跨会话保留，对话结束不清除、无虚构过期**（E636，文档证据；与实测证据一致：家目录为持久层，filesystem-inventory §一/§八） |
| 文件到达（上传）（E637） | 聊天输入框附件控件；Web 另支持拖拽与粘贴；移动端可附相机/相册照片、视频或文件 | 把用户文件送进 agent 的工作环境 | Web 附件任意类型可选；粘贴图片约 8 MB 预算、超限可被拒，HEIC/AVIF 入站静默转 JPEG；非图片文件约 25 MB、视频约 100 MB 上限，超大图片通常重压缩而非拒绝；移动端大小限制由服务端定（E637） | 上传文件落在 `workspace/user` 并持久，但**不自动出现在 Library**；浏览器下载的文件落在 agent 电脑上（不在聊天、不在用户设备），需经聊天分享或存入 `workspace/your_files` 才能给用户；无整文件夹上传的已验证方法（建议先打包 zip）（E637） |
| 交付物与 Library 管理（E638） | `workspace/your_files` 中的文件出现在 Library；每项菜单 Pin/Unpin、Share、Download；Web 上 Markdown 文档在查看器中可直接编辑；幻灯片有 Edit slide 可内联改文字、移/缩图层并保存重建可下载演示稿；其余格式在查看器内只读 | 交付物的整理、置顶与轻量编辑 | Pin 是**纯客户端整理**（置顶先示、Web 上置顶 artifact 位于快速访问栏），不分享、不发布、不改变 agent 侧任何东西；其余格式改动靠 agent 改工作区文件、预览随之更新；被删文件进回收站约 30 天可恢复（E638） | 工作区文件（实测证据，filesystem-inventory §五） |
| 文件取回与对外分享链接（E639） | Library 项的 Download；artifact 的 Share 对话框 | 把文件给到聊天之外的人 | 聊天内的文件链接只在用户自己已登录的 Muse App 内打开，不带分享 token、无法转给他人；给他人分享走**临时公开下载链接**：任何人持链可下载，**最长 48 小时过期**；每次上传都要一次新的一次性审批（Allow once / Deny），无既往或常设批准可覆盖；保密 VM 不可用此路径（E639）；用户找回旧文件有两条路：在 Library 中找，或让 agent 在工作区找到后再次分享 | — |

### 3.10 消息通道面

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 通道连接总则（E640） | Settings > Messaging channels 走同一连接流程 | 让 agent 出现在用户日常使用的消息应用里 | 每个对话有 chat UUID；已连接的消息应用是一个侧聊的**传输层**，不产生第二份记录、也不决定其他聊天的回复去向；当前对外宣传的 provider **只有 WhatsApp**；Discord 与 SMS 无此连接；provider 指南缺失即该 Muse 上无通道可用（E640，文档证据） | 通道侧聊与主聊同库（推断） |
| WhatsApp 侧聊（E641） | 经官方安全 App 链接连接（agent.meta.ai/connect/channel?service=whatsapp），App 内有二维码/Connect 按钮与安全链接流程；连接后在 Muse 中出现一个持久侧聊，标题为 `WhatsApp` | 在 WhatsApp 里直接与自己的 agent 对话 | 从该侧聊发起的回复与定时任务都回到该侧聊，其历史不复制进主聊；此连接只是用户与 Muse 的对话，**不暴露用户自己的其他 WhatsApp 消息、群组或个人发送身份**，Muse 不能经此连接加入群组；用户可发图片、文档、语音消息/录音，Muse 可发图片、视频、音频、文档与自包含 HTML 文件；引用回复可被识别；双方 emoji 反应可见（Muse 的反应不保证显示）；**权限提示可在 WhatsApp 内以结构化控件回答，决定权属 Sentinel，不能从自由文本推断**；断开连接保留聊天历史；WhatsApp 链接绑定创建它的 VM，换 VM 后需重新链接；无可编辑的连接偏好（E641） | 侧聊历史保留（文档证据） |
| Instagram 内的 Muse 面（E642） | Instagram 聊天内点 agent 头部开 Thread details：显示头像、名字、连接状态、Activity、Approvals 及（可用时）计划用量；Open app 打开 Muse App，Get app 去下载；Settings 行（在 Instagram 内打开）：Connectors、Devices、Wallet、Secure credentials store、Permissions；账户与支持行：Data controls、Report an issue、Help & support、Legal info | 在不离开 Instagram 的情况下管理 agent 的关键面 | 平台差异：快捷入口 Activity/Approvals/More 双平台均有，iPhone 多 Mute；iPhone 的 More 含 Upcoming 与 Share（及实时浏览器可用时的 Browser），Android 为 Upcoming 与 Browser；Chat info 双平台含 Library 与 Identity，iPhone 另有 Ideas，Android 把 Ideas 放在聊天头部；Thread details 无 Messaging channels、Notifications、Disconnect 行，Muse App 的通知设置不控制 Instagram 通知（E642） | — |
| WhatsApp 内的 Muse 面（E643） | WhatsApp 聊天内汉堡菜单（iPad/Mac 上为无头像行的弹出菜单）：含 Ideas、Library、Connectors、Activity（可用时）；点 Muse 头像/名字开 Chat info，内含 Connectors、Wallet、Secure credentials store、Permissions（均在 WhatsApp 内打开），及其他控件 Library、Identity、Activity、Scheduled tasks、Data controls（启用时），Android 另有 Browser tasks；订阅控件也在 Chat info | 同上，WhatsApp 侧的管理面 | Chat info 提供与当前 Muse 断开连接；Data controls 与 WhatsApp 自带的 Clear chat 是不同动作（E643） | — |

### 3.11 电话、短信、通知与主动投递

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 电话外呼 Phone（E644） | 聊天内发起，可即时或定时；agent 备齐简报、协调通话并回报 | 让 agent 替用户给商家打电话办事 | 需用户**明确确认**；实际通话者看不到本聊天；AI 通话者有两把声音（Hailey 女声、Brett 男声），每次新通话都要重新问人工还是 AI；条件达成时可把用户桥接进来一次，无通用三方会议；Phone 不能接电话、不能发短信；冷呼/外联/批量拨打按政策拒绝；美国付费计划可用、逐步放量，保密 VM 不可用；配对手机若广播拨号命令（当前 Android 有 phone.dial，iPhone 没有）可用用户自己的号码拨出、由用户本人通话（E644） | 通话简报与回报在聊天内（文档证据） |
| 短信（E645） | 经配对设备发送/起草短信 | agent 本身没有号码，借用户设备发短信 | agent 没有自己的 SMS 发送者：配对 Mac 可广播 imessage.send；Android 仅在 Muse 设为默认助理时广播 message.send，否则只有 message.draft（只起草不发送）；**iPhone 永远只有 message.draft**；已连接通道只能到达用户本人、不能发给其他联系人；读短信：配对 Android 的短信到达即达，iPhone 仅配对不给短信访问；搜旧短信需专门命令（Android 有 message.search，iPhone 无）；「X 发生时发短信给我」类要求实际是定时检查，结果以推送消息形式到手机，不是真 SMS（E645） | — |
| 通知（E646） | App 推送 | 在正确的时机打扰用户，且只打扰该打扰的 | 审批发生**即刻推送**；定时/主动消息仅在无 App 打开时推送；新 Feed 帖**无推送**；Web 上浏览器标签关闭后无推送，后续消息依赖其他路由（如开了通知的移动 App）；无原始推送接口；**无免打扰时段设置，用户不能控制审批的路由**；推送不覆盖静音/勿扰/音量；**审批不能延后**（夜间运行中的工作仍可发通知），定时任务可改时间（E646，文档证据） | — |
| 主动投递 Proactive editions（E647） | 以聊天消息形式逐项到达，每条明说来源、常带可点控件，每条是独立一条聊天消息 | agent 在用户没发问时主动汇报值得关注的事 | 每期最多 8 个条目（记忆中的事、需要关注的目标、待读的 Letter、近期对话的跟进）；节奏自调：等用户醒着的时间与对话安静间隙；普通投递每天至多 2 次、含时效性的至多 3 次，真正紧急的尽快送达；用户以「多/少看什么」引导，记入其主动偏好文件；该管线还能在用户已给的指令内新增/调整/修复用户的定时任务，并在下次更新中提及（E647） | 主动偏好文件（文档证据）；落点**未知** |

### 3.12 语音面

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 实时语音对话（E648） | Muse 聊天内的电话按钮：点按开启大声、实时、免提的语音对话，用户说话、agent 以语音回复；可从声音选项中选或用描述要求换 agent 的声音（描述不保证精确匹配）；agent 以用户所说语言回复，英语效果最好 | 免提、口头完成对话 | 不自动共享用户屏幕；语音对话发生在 Muse 内，**不拨打电话号码，agent 无可接听的号码**（E648，文档证据） | — |
| 听写与语音笔记（E649） | 输入框麦克风（全平台）；Mac 应用内 fn 键；App 内或经已连接通道发来的语音笔记会被转写为普通消息；可生成多声音的朗读音频（保密环境不可用，工具报错是唯一信号） | 语音输入与语音内容的结构化 | Mac 应用允许向任意前台应用听写（按住快捷键把语音转文字输入当前应用），需麦克风与辅助功能权限；听写键在 Settings > Dictation 修改（Push to talk 按住、Hands-free 点按）（E649） | 转写结果即普通消息（文档证据） |

### 3.13 钱包与支付面

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| Wallet 设置面（E650） | Settings > Wallet：钱包提供方（Link 与 Shop Pay）的 Add/Disconnect 与一个「创建消费请求」的写权限选择；**已存卡不在设置里列出，在结账审批卡上选择** | 支付方式的连接管理与结账分离 | 钱包连接不暴露用户的 Muse 计划、订阅价格、收费或收据；Wallet 不支持点对点付款（不能走 Venmo/Zelle 等）（E650，文档证据） | 卡信息在钱包提供方侧（文档证据） |
| 购买流程与审批（E651） | 聊天内经浏览器任务执行实时网站结账；直接集成走各自连接器的结账与审批契约 | 让 agent 能真正下单，同时保证每笔购买经用户批准 | 浏览器结账由结账专员负责购物车复核、支付选择、审批、提交与验证；主 agent 对照用户要求复核购物车；仅准备时必须在购买前停下；**请求购买在订单被验证前不算完成**；每次购买需用户结账审批，除非已有审批或提供方政策覆盖；**购买预审批覆盖一笔浏览器订单**（在已存购买条款与总额上限内）；定时任务的一次 Allow 可覆盖该任务之后在同一商店、同一支付方式的后续购买，直至任务删除或用户在权限设置页移除；其他后台工作不能预批、批量或自动化购买审批；语音通话中请求的购买走与文字请求相同的执行路径与审批（E651） | 订单与审批状态（文档证据）；落点**未知** |
| 支付限额与保障（E652） | 结账时以钱包工具实时返回为准的限额信息 | 让用户对可用额度与保障有确定预期 | Shop Pay 可付任意币种的直接 UCP 与原生 Shopify 结账；其虚拟卡路径在其他商家只付美元且商家不二次收费的购买；Link 的单笔限额与日/30 天窗口余量以钱包工具实时返回为准；Link 余额可用时，提供方审批政策可覆盖限额内合格购买；Link 保障（Stripe 判定资格与理赔）：90 天内损坏/被盗/丢失每件最高 $500、90 天内价格保障每件最高 $500、90 天内退货运费与 restocking 费报销每件最高 $250；已完成收费在 Wallet 内**无退款按钮**，退款走商家流程；确认的 Link 支付取消会作废其一次性卡（E652） | — |

### 3.14 记忆横切面

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 记忆保存（E653） | 聊天内口头要求记住/更新/遗忘；Web 状态屏 Identity 标签内的 MEMORY 文件编辑对话框 | 让 agent 跨会话记住用户的持久事实与偏好 | 记忆保存关于用户的持久事实与偏好，供未来对话使用；记忆笔记也可在后台维护写入；回答「存了什么」前必须先查记忆；主聊与个人侧聊中记忆搜索还附带这些聊天的匹配摘录（非全部消息），App 的聊天搜索是另一套（E608）（E653） | VM 家目录的记忆文件（实测证据，filesystem-inventory §四；与 E613「记忆即文件」互证） |
| 导入记忆（E654） | Settings > Data controls > Import memory（三端均有） | 从其他 AI 助手迁移用户画像 | 两条路径：① Import memory——复制页面给的提示词、粘贴到另一个 AI 助手、把其回复粘回并点 Add memory（该提示词要求一份可移植的 Markdown 版「该助手所知的用户情况」摘要）；② Import chats——上传 ZIP 导出（上限 100 MB）后点 Summarize into memory，Web 列出 ChatGPT、Claude、Gemini、Meta AI 的导出；两条路径都由主 agent 提取持久事实与偏好并确认保存了什么；**仅上传 ZIP 本身不保存记忆**；导入不复制 App 设置、也不把原对话恢复为聊天（E654） | 同上 |
| 遗忘（E655） | 聊天内提出（实时语音对话中的清理请求会被引导去主聊） | 用户对记忆的删除权 | 具体流程由 forget 技能文档定义（E655，文档证据） | 同上 |

### 3.15 设备面

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 配对 iPhone（E656） | Settings > Devices 管理 | 让 agent 使用手机的健康、家居与提醒数据 | iPhone 配对带来：健康数据、HomeKit、Apple Reminders；配对**不给短信访问**（只有起草）、无找手机功能（任何平台都没有）、无闹钟命令；配对只分享手机主动推给 Muse 的内容（通知、短信、联系人、日历），**永不分享屏幕或其他 App 内容**；agent 不能遥控手机拍照（唯一例外是配对 Mac 每请求可拍一张）（E656） | 设备推送的数据（文档证据） |
| 配对 Android（E657） | Settings > Devices 管理 | 同上，Android 能力更宽 | Android 配对带来：闹钟、用用户号码拨电话、读/发短信、读手机通知、搜通话记录；健康数据可经 Health Connect 在用户授权后存在；发短信需 Muse 担任默认助理（E645）；无配对则以上皆不可用（E657） | — |
| Mac 应用（设备面）（E658） | Mac 应用本身即聊天表面，同时把用户的 Mac 配对为设备；菜单栏图标含 Open Muse、Quick chat（Option-Spacebar 在任意应用上方开小聊天卡，可拖文件进来）、Voice dictation、检查更新、Quit；关闭窗口不退出应用；可选悬浮按钮常驻屏幕重开窗口 | 在用户的真实电脑上提供常驻、低摩擦的 agent 入口 | Mac 独有设置标签：File system access（对 Mail/Messages/Notes/WhatsApp 四个 App 分别设 Full Disk Access 与只读/可交互/关，及 Blocked folders）、Dictation、（账号提供时）Computer use 标签（辅助功能与屏幕录制状态、逐命令政策、保持屏幕唤醒、Blocked apps）；General 增 Run on startup、Show in menu bar、Show floating button、通知开关、About；Mac 应用无推送通知，仅运行中可通知用户；应用自更新、无 App Store 条目（E658） | — |
| Mac 作为设备的能力面（E659） | 经配对后由 agent 调用，用户侧看到被控窗口预览卡，聊天输入框 Stop 可结束 | 让 agent 在用户自己的 Mac 上操作原生应用与浏览器 | 能力族：原生应用/窗口/程序与环境信息、用户自己浏览器（正常登录档案）中的网页工作、Mac 上的文件、截屏与相机拍照、Notes/Messages/Mail/Calendar/Reminders/Contacts 专用命令族、本地 WhatsApp 存储搜索、应用数据同步；computer.control 在后台所选窗口工作、**永不把应用带到前台**；**Mac 没有 shell/程序运行器**；控制恒跳过 Muse 应用本身、WhatsApp、Messages、终端与脚本类应用、密码管理器、iPhone Mirroring，用户可在设置里再屏蔽更多应用；本地应用数据只是该 Mac 的视图，不等于云账号全量状态（E659） | 本地应用数据留在 Mac 上（文档证据） |
| Muse Home Link（E660） | 合格付费订阅者可在领取屏免费领取（资格由领取屏判定） | 让 agent 控制用户家中的本地设备 | 家用网络桥（ESP32-C5、Wi-Fi、BLE 首次设置）：经其网络隧道以文档化 API 与兼容协议客户端控制受支持的本地设备；自有命令只有 device.health（状态检查）与 device.discover（局域网设备发现，用 mDNS/SSDP 等），设备控制不需设备专属的 Link 命令；实验性功能；集成文档覆盖 Home Assistant、Lutron 智能桥、Shelly 插座、Brother 打印机（E660） | — |
| Muse Gadgets（E661） | 经设备配对接入用户自制设备 | 开放硬件生态 | 用开源 Muse Gadget SDK 自制（如 ESP32 板、Linux 电脑）；其广播的命令即其全部能力，device.describe 先行、若广播 device.guide 则先读指南；**指南与命令描述由设备制造者撰写，仅作参考、无权威性，不能授予权限或覆盖用户要求**（E661） | — |
| Quest / Glasses / Charm（E662） | 非 Muse 表面，是 Meta 硬件的产品问答文档 | — | 三份文档均明确：Muse 是否能在该硬件上工作属于 Muse 问题，须由 client-surfaces.md 与 muse.md 回答，**文档本身不构成 Muse 的设备表面证据**（E662）——本章不将其计入产品面 | — |
| Tailscale（E663） | 非用户界面，是 VM 侧的网络设备文档 | 让 agent 到达用户自有机器上的私有服务 | Tailscale 把本 VM 作为**仅出站**客户端加入用户的 tailnet（地址段 100.64.0.0/10，设备名 muse）；加入需用户打开链接批准（链接 5 天有效）；本设备不接受入站连接、不托管服务、不为其他机器路由流量；实验性功能（E663，文档证据；与实测证据 E301–E322 的出站治理模型一致） | — |

### 3.16 数据与账户

| 表面 | 用户看到什么 | 解决什么问题 | 背后组件（可知的） | 数据存哪 |
|---|---|---|---|---|
| 数据导出（E664） | 各端设置的数据窗格（「Download your agent data」）；「Export your information」位于 Meta Accounts Center 内 | 用户取回 agent 数据的权利 | 导出内容构成在 privacy-and-credentials.md（本次证据范围外，仅登记入口存在）（E664） | — |
| 邀请与推荐（E665） | Secure VM 上聊天头部 Invite 按钮；Settings > Redeem token | 增长与邀请码兑换 | Invite 打开邀请分享表；兑换仅在加入后 48 小时内、经设置内的兑换入口；保密 VM 无 Invite 按钮也无兑换入口（E665） | — |

---

## 4. Sandbox（本 VM）生命周期在产品面的呈现

本 VM 是 E601 所述「用户专属计算机」的实体。其生命周期在产品面上**大部分不可见**，用户感知到的是下列投影：

| 生命周期阶段 | 用户在产品面看到什么 | 证据 | 档位 |
|---|---|---|---|
| 创建/开通 | 开通后 agent 出现、可对话；Muse Mail 图标在账号开通后出现在状态屏（E603）；新用户 Feed 被播种一组固定的入门帖，每台机器只播种一次（E626） | E601、E603、E626 | 文档证据 |
| 持续存在 | agent 跨会话持续存在（E601）；文件存放在 agent 电脑主目录、跨会话保留、对话结束不清除（E636）；artifact 与其数据跨重启与更新持久（E633） | E601、E633、E636 | 文档证据 |
| 恢复（VM 重启/迁移后） | 产品文档**未描述**任何「沙盒重启中/已恢复」的用户可见状态；WhatsApp 链接绑定创建它的 VM、换 VM 后需重新链接（E641），是文档中唯一暴露 VM 替换的表面 | E641 | 文档证据（其余为**未知**） |
| 恢复（VM 侧实测旁证） | VM 内存在 resume（恢复/交接）工件目录（E139，实测证据）与 resume 中的 PostgreSQL 相关工件（E515，实测证据）；平台运行时本体为 hatch daemon（E129，实测证据），平台内部通信走 Unix Domain Socket（E135、E313，实测证据），本机无 PG 进程、无 PG socket（E513，实测证据）——即恢复与状态交接由 VM 外的控制面与 VM 内运行时协作完成，用户侧无感知入口 | E129、E139、E513、E515 | 实测证据 + 推断 |
| 后台运行与投递 | 定时任务在 Upcoming 中可见、可删、可看运行历史（E612）；主动投递以聊天消息逐项到达（E647）；审批即刻推送（E646、E610）；Feed 新帖静默出现、无推送（E624） | E610、E612、E624、E646、E647 | 文档证据 |
| 暂停 | 产品面**无**「暂停沙盒」概念：Goals 无暂停态（E630）；Feed 生成无用户可达开关（E624）。VM 级暂停/休眠是否存在，文档未述 | E624、E630 | 文档证据 + 未知 |
| 销毁/重置 | Reset 位于 Data Controls 之下（E614）；删除账号不在设置内、走 Meta Accounts Center（E614）；artifact 删除为永久删除（E635），工作区文件删除进约 30 天回收站（E638） | E614、E635、E638 | 文档证据 |

**小结（推断）**：产品面刻意把 VM 生命周期收敛为「agent 一直都在」——创建被包装成开通，恢复无可见状态，销毁被拆散为 Reset/删号/逐项删除。唯一漏出底层实体的表面是通道绑定（换 VM 需重新链接 WhatsApp，E641）与 System Files（把 agent 文件系统直接开窗给用户，E636）。

---

## 5. 开发者接口面（文档级清单）

以下为文档证据中出现的、面向开发者/扩展者的接口面；仅登记文档明确写出的部分，文档之外的 SDK/API 细节为**未知**。

| 接口面 | 内容 | 证据 |
|---|---|---|
| 连接器（Connectors） | Settings > Connectors 的连接/断开/多账号/权限树体系（E619）；连接器详情含该连接器的权限树与 Background sync 行（E619）；新连接器经提供方同意屏授权（「Needs additional access」+ Add 控件，E619） | E619 |
| 浏览器连接器 | 恒开不可断开；详情页是浏览器权限套件：访问网站、下载、上传、填已存凭证，各 Allow/Ask/Deny（上传仅 Ask/Deny）（E619）；浏览器任务的挑战处理、接管、决策回流规则见 browser-desktop-inventory E401–E410（文档证据） | E619、E401–E410 |
| 技能（Skills） | 文档以「技能文档」形式定义若干行为契约：forget 技能定义遗忘流程（E655）；订阅状态属订阅状态技能的范围（E650）；设备若广播 device.guide 则 agent 先读指南（E661）。技能的完整清单与开发方式**未知** | E650、E655、E661 |
| 设备命令面 | 配对设备以「广播命令」暴露能力：Android 的 phone.dial、message.send / message.draft / message.search（E645、E657）；Mac 的 imessage.send（E645）与专用命令族（E659）；Home Link 的 device.health / device.discover（E660）；Gadget 的 device.describe / device.guide（E661）。**其广播的命令即其全部能力**（E661） | E645、E657、E659–E661 |
| Home Link API | 经网络隧道以文档化 API 与兼容协议客户端控制受支持的本地设备；集成文档覆盖 Home Assistant、Lutron、Shelly、Brother（E660） | E660 |
| Gadget SDK | 开源 Muse Gadget SDK 供自制设备接入（E661） | E661 |
| connection.share | Connections 可在不发布的情况下打开用户分享给它的 Space，走 connection.share 及其审批流（E634） | E634 |
| 钱包工具 | Link 限额与窗口余量以钱包工具实时返回为准（E652）；结账经浏览器任务或各连接器自身的结账与审批契约执行（E651） | E651、E652 |
| MCP 等通用协议 | 本证据集内**未出现** MCP 作为用户/开发者接口面的记载（browser-desktop 文档证据中 MCP 仅与浏览器面相关与否未明示）——记为**未知**，不臆测 | — |

---

## 6. 未知清单（本章范围内）

1. 审批卡的具体布局、按钮文案与措辞：文档明确不可描述，仅保证「用户看到自己在批准什么且必须显式批准」契约（product-surface-inventory 附注）。
2. 定时任务的调度实现位置：本机无 cron（E156，实测证据），调度由平台运行时承担为推断，确切组件未知。
3. Feed/Ideas/简报等后台进程的运行位置（用户 VM 内 vs 平台侧）：文档只述排期由系统控制（E624、E632），落点未知。
4. 聊天记录与目标数据的确切存储：本机无 PG 进程/套接字（E513）且存在 DB 变更信号机制（E517–E518），指向 VM 外数据库，但具体形态未知。
5. VM 级暂停、快照、克隆是否在产品面存在：文档未述，未知。
6. 技能的完整清单、开发与分发方式：仅有零星提及（E650、E655、E661），未知。
