# 产品表面清单（文档证据）

> 证据类型说明：本文件全部条目为「文档证据」，来源为平台自带文档 `~/docs/`，由平台方维护，可信度高；但与「VM 内可观察证据」严格区分——文档描述的是产品 UI（位于本机之外的 App/Web 客户端），本研究员未在本机实际观察到这些界面。每条均标注出处文档名。证据编号 E601 起。
> 范围：仅提炼文档明确写出的功能；文档未写的不臆测。整理日期：2026-12-06。

---

## 0. 产品总览

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E601 | 产品本体 Muse | Web 应用 muse.ai；iOS（App Store）/Android（Google Play）应用；Mac 应用（ai.meta.com/muse/download）；Chrome 扩展（侧边栏，muse.ai/chrome-extension） | 每位用户拥有一个专属 agent，运行在自己的专属计算机上，跨会话持续存在；所有对话严格一对一，App 内无群聊/共享聊天 | 2026-09-08 上线；可用地区：美国、加拿大、日本、新加坡 | muse.md |
| E602 | 模型层 | 无用户可见的模型切换设置（文档明确：没有可指向的模型设置项） | 付费计划（含免费试用）运行 Muse Spark + Muse Wonder，Wonder 承担主对话、artifact 构建、定时运行、子 agent 与后台工作；免费计划运行 Muse Spark | 订阅经 muse.ai 及 App Store/Google Play 按月自动续订；订阅设置入口 muse.ai/subscriptions | muse.md |
| E603 | Muse Mail | 状态屏的 Mail 图标（账号开通后出现） | agent 拥有自己的 muse.ai 邮箱，与用户自己的邮箱分离；用户可打开、阅读、管理收件箱；邮箱设置齿轮可验证用户自己的地址 | 付费计划、符合地区用户可用，逐步放量；保密 VM 不可用 | muse.md、client-surfaces.md |

---

## 1. 客户端形态与导航骨架

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E604 | 默认标签页体系 | 移动端底部导航栏 / Web 左侧图标栏（rail）；默认顺序：Chat、Feed、Ideas、Goals、Library | 标签可由用户拖拽重排（移动端在侧边面板 TABS/SPACES 区长按拖拽；Web 在 rail 内拖拽或行菜单 Move up/down），也可移入/移出 spaces 区；Chat 恒为第一且不可移动/移除；Web 与移动端共用一份保存的顺序；移动端导航栏最多 5 个标签 | 启用 Muse Network 后出现 Connections 标签，取代 Library 的位置（Library 移到 spaces 区顶部），Connections 可像其他标签一样拖拽 | client-surfaces.md |
| E605 | Spaces 侧边栏区 | 侧边栏导航栏下方 spaces 区；新 space 默认进侧边栏，放进 spaces 区时置顶 | space 即 web artifact 的新名称；可在侧边栏与 Library 之间移动（仅用户要求时）；打开/编辑/置顶/分享不会改变其位置 | 仅最新版 App/Web 显示 spaces 区；旧版本只有五个默认标签，space 只出现在 Library | spaces.md、client-surfaces.md |
| E606 | 侧聊（Side chats） | App 内按主题组织对话；侧聊也出现在侧边栏，但不是 space | 主聊与侧聊均为用户与自己 agent 的一对一对话；无「添加他人」控件；Invite 按钮分享的是 Muse 推荐邀请而非聊天访问权 | 他人账号有各自独立的 agent，无法查看或加入本用户的聊天 | client-surfaces.md |
| E607 | Web 专属导航 | 左侧 rail：Chat 与 Search 固定在顶部，其下为导航标签、分隔线、spaces 区，溢出行收进「…」；窄窗口时 rail 隐藏，改为图标底部栏（保存顺序前五项 + More） | Cmd+K 打开快速搜索面板（可搜对话、artifact、文件、目标，并可把输入直接作为聊天消息发送）；Web 直接响应 /artifacts URL，但导航中无 Artifacts 入口（经 Library 到达） | 快捷键：Cmd+J 回聊天、Cmd+Shift+K 聊内搜索、Cmd+, 设置、Cmd+P 文件快速打开、Shift+Esc 聚焦输入框、Esc 停止流式回复 | client-surfaces.md |
| E608 | 聊天搜索 | Web rail 的 Search 入口 / Android 头部与侧边面板搜索（及 hatch://search 深链）/ iOS 线程搜索 | 服务端对主聊与全部侧聊（含已归档、通道关联）的每条可见消息建全文索引；整词匹配、大小写不敏感、末词前缀匹配，边打边出；结果按时间倒序，带片段与来源聊天标注 | 删除消息或聊天同步从索引移除；隐藏的系统/后台消息永不入索引；聊天列表选择器的标题搜索是另一套 | client-surfaces.md |

---

## 2. 状态屏（点 agent 头像）与审批面

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E609 | 状态屏（Status screen） | 点 agent 头像打开；Web 上头像位于聊天列顶部中央，状态屏以右侧面板打开 | 包含 Activity、Approvals、Upcoming（全平台）；Identity 在 Web 与（多数账号）iPhone 上有，当前 Android 无 Identity 标签；Mail 在 Muse Mail 开通时出现 | Android 上有待批审批时面板默认打开在 Approvals，否则 Activity；iOS/Web 点头像恒打开 Activity，经审批提示进入时才打开 Approvals | client-surfaces.md |
| E610 | Approvals（审批） | 状态屏标签页 | 展示待处理的权限请求 | agent 的审批请求可达手机推送通知：Android/iOS 通知栏内直接有 Allow/Deny 按钮；iOS 需解锁并前台打开 App 才生效，Android 后台即决定，且 Android 上划掉通知等同 Deny | client-surfaces.md、calls-texts-notifications.md |
| E611 | Activity（活动日志） | 状态屏标签页 | agent 近期动作日志；Web 上运行中条目悬停有 Stop 控件可取消该工作 | — | client-surfaces.md |
| E612 | Upcoming（计划任务视图） | 状态屏标签页 | 用户查看 agent 的定时任务；可在详情视图删除任务（系统自有任务拒绝删除）；三端均显示运行历史；Web/iOS 的 Edit 动作是起草一条聊天消息、由用户发送后才生效；Android 无编辑控件，改动靠在聊天里要求 agent | Web 上任务详情对话框另有 View permissions 按钮，打开该任务在 Settings > Permissions 中的专属权限屏；新建定时任务时聊天里出现卡片，按钮可直达 Upcoming 中的该任务 | client-surfaces.md |
| E613 | Identity（身份） | 状态屏标签页（Web 与 iPhone） | 显示头像与名字；Change avatar / Edit name 会在聊天框起草一条消息（如「Change your avatar to」），用户补全发送后 agent 执行修改；改头像的名字即给 agent 改名；可能有受门控的 Share avatar 动作 | Web 的 Identity 标签可打开对话框编辑 MEMORY、SOUL、IDENTITY 三个文件；记忆即该可编辑文件本身，不是行列表；主题设置在 Settings > Appearance，不在此处 | client-surfaces.md |

---

## 3. 设置体系

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E614 | 设置总入口与通用项 | iOS 齿轮图标；Android 聊天侧边面板头部齿轮；Web 左 rail 底部菜单图标打开对话框（无可收藏的独立设置页） | 通用项包括：Messaging channels、Connectors、Wallet、Secure credentials store、Permissions（独立窗格，三端均有）、Help/Legal、Log out、数据窗格（「Download your agent data」下载，全平台同名标签） | AI 训练退出（opt-out）在每个表面的数据窗格中；保密 VM 不显示该项，也无邀请码兑换入口；Reset 位于 Data Controls 之下；「删除账号」不在任何设置行中，删号走 Meta Accounts Center | client-surfaces.md |
| E615 | iOS 设置行序 | Settings（卡片分组，除「Your account」外无可见组标题） | 顶部 Subscription 卡（用量计、管理和升级）；其后依次：Connectors、Devices、Wallet、Secure credentials store、Permissions、Messaging channels、Confidential VM（仅保密会话，含改/重置恢复 PIN）、Notifications、Appearance、Data controls、Report an issue、Help & support、Legal info、Accounts Center、Log out | iOS 无 Default Assistant 行、无应用内生物识别锁（Face ID 锁为 Android 独有）；Secure VM 上聊天头部右上有 Invite 按钮（iOS 为礼物图标），Settings > Redeem token 仅在加入后 48 小时内可兑好友邀请码，保密 VM 两者皆无 | client-surfaces.md |
| E616 | Android 设置行序与独有项 | Settings（卡片分组） | 行序与 iOS 大体相同，独有：App lock（生物识别锁，仅设备支持时）、Set as default assistant（发短信的前置；其屏内有「Conversations in side chat」开关，把默认助理对话路由到新侧聊）、Add to home screen（把 agent 快捷方式钉到主屏）、Data controls 内含 Archived side chats 入口 | Secure credentials store 中每条凭证有 Agent permissions 选择（自动使用 / 每次先问）；Devices 中当前设备详情有 Manage permissions 逐项开关与三档 Location（Never / 使用 App 时 / Always）；Notifications 行恒在，但启用开关需 Android 13+ | client-surfaces.md |
| E617 | Web 设置窗格 | Settings 对话框（菜单内另有 Keyboard shortcuts 与 Report an issue） | 窗格：General（Accounts Center 链接、Appearance、账号启用时的 Usage/订阅区、Language 语言偏好页）、Messaging Channels（仅账号启用通道时可见）、Devices（只读：无配对/改名/移除控件）、Connectors（搜索 + Available/Connected 切换，分类列表）、Wallet、Secure credentials store（可手动添加/编辑/删除登录，并逐条设 agent 权限）、Permissions、Data Controls、Confidential VM、Help & Support、Legal info、Log out；通知是浏览器权限，不是应用窗格 | Language 选择只改该浏览器 Web 界面语言，不改 agent 回复语言，但会随账号请求传播：之后新写的 Feed 帖子、Ideas、主动消息在所有设备上都用该语言，已有内容不翻译 | client-surfaces.md |
| E618 | Permissions 权限面（Web 详版） | Settings > Permissions 独立标签 | 总览含 Connector 与 Web-access 两套默认值及「Reset approvals to defaults」；Manage permissions 分行：Connectors、Websites（已允许网站列表，可逐个 Revoke）、Artifacts（列出全部已建页面/应用，不含文档）、Scheduled tasks（列出全部已启用的用户任务）、Direct network protocols（SSH、发邮件、邮箱访问、数据库、FTP、外部 DNS 及其他 TCP/UDP 行，每行仅 Deny/Ask 两档开关，默认 Deny；外部 DNS 的 Ask 是常设许可、无逐次审批） | 打开单个 artifact/任务显示其专属权限编辑器：逐连接器的 Read/Write 动作可设 Allow/Ask/Deny（仅对该条目），并列出该条目被允许的网站可逐个撤销；Idea 与 Feed 所有的授权不出现在这些 Web 列表中 | client-surfaces.md |
| E619 | Connectors 连接器面 | Settings > Connectors | 连接器详情页含断开与该连接器的权限树；除 Muse Mail 与 Meta AI 外，每棵树末尾有 Background sync 行（Allow/Deny，默认 Allow）：设 Deny 后用户未发起的工作（系统定时任务、Feed/Ideas 生成、其他主动工作、后台源同步）不再使用该连接器，但用户自己的聊天、用户所建页面/应用内的动作、用户自建计划仍可用；Deny 不断开账号 | 支持多账号的连接器列出各账号（Default 徽标、Add account、逐账号断开）；账号未授予的权限显示「Needs additional access」并有 Add 控件打开提供方同意屏；对某收件人的 Gmail 发送/日历邀请/Drive 分享被设为免问后，详情页出现 Manage recipient permissions 可逐项 Revoke；Browser 连接器恒开不可断开，其详情页是浏览器权限套件（访问网站、下载、上传、填已存凭证，各 Allow/Ask/Deny；上传仅 Ask/Deny） | client-surfaces.md |
| E620 | 从其他应用分享进入 Muse | iOS 分享扩展 / Android 分享目标 | 接受链接、图片、文本、文件，暂存到输入框由用户发送；不会自动发送 | — | client-surfaces.md |

---

## 4. 聊天面（消息交互）

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E621 | 消息长按菜单与手势 | 移动端聊天内 | 长按菜单 = 反应托盘 + 按条件出现的行：Reply、Copy、Select、Share、View sources（消息带引用时）、Save to Photos（图片消息，iOS）、Delete（仅用户自己的消息）；手势：滑动消息回复、想法卡片滑动反馈、媒体查看器捏合/双击/拖动关闭、摇一摇报 bug、截图标注、接管实时 VM 浏览器时的触控 | 删除自己的消息：移动端长按菜单 Delete（首次有一则一次性说明，无逐次确认）；Web 上 Delete 有确认对话框；被删消息即用户有意移除 | client-surfaces.md |
| E622 | 平台独有聊天交互 | — | iOS：Library 中置顶 artifact 可长按拖拽重排（Android 有置顶无重排）；Android 独有：把工作区文件/文件夹行滑入输入框以在聊天中讨论、在 Goals 标签拖拽目标重排/嵌套/提出子目标（iPhone 无目标拖拽手势，Web 在关闭 Sort automatically 时可拖拽手动排序）、双击 agent 消息切换爱心反应（iOS 反应走长按托盘） | Web 聊天内右键图片/视频有 Download（及合格消息的 Delete）；移动端全屏查看器有 Save 按钮与 Reply/Copy/Share/Delete 菜单，从查看器删除即从聊天移除该媒体 | client-surfaces.md |
| E623 | 消息分享 | 移动端长按消息 | 应用内分享表提供：系统分享表、Copy link、OS Messages、Threads、WhatsApp、Messenger、Instagram Direct、Instagram Stories、X（iOS）；Android 列表相同但无 Copy link 项；Web 无分享消息动作 | artifact 的分享是另一条路径（见 E633） | client-surfaces.md |

---

## 5. Feed

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E624 | Feed 标签 | 默认标签之一；Web 全新 Feed 显示带 Edit 与 Generate 按钮的提示卡，移动端 Feed 标签内有提示编辑器 | Feed 是 agent 按一份纯文本提示（brief）撰写的短篇编辑帖；不是聚合器：不摄入、不转载外部来源，无法订阅网站/RSS/来源列表，每帖均为新写 | 后台进程按系统控制的排期生成，用户与 agent 都不能改排期、不能加速；新帖静默出现在 Feed 标签，无推送、无聊天消息宣告；生成无用户可达的开关，被远程禁用后用户侧无控件可恢复 | feed.md |
| E625 | Feed 内容来源与口味 | — | 帖子来源：实时网络搜索与页面阅读、社交平台、用户已连接服务（邮件、日历、金融、健康等）、用户自身上下文（brief、档案与记忆、活跃目标、过往帖子防重复）；引用链接必须真实、禁止编造 URL | 写作方读取一份「口味摘要」，由用户对帖子的反应、讨论帖子时的话、近期主聊对话学习而来；仅阅读不算口味证据；口味摘要只取主聊（不含侧聊），不与其他读者共享，帖子永不引用其为来源；用户越活跃帖子越多 | feed.md |
| E626 | Feed 排序 | Feed 标签内 | 部分读者：最近三天按有用度排序（未看过的、要求用户行动的、临近截止的靠前，过期截止的下沉），更早日期与另一部分读者保持发布顺序；用户在标签内时顺序冻结，访问期间新发的帖置顶，下次访问重排；用户手动重排某天后，之后新帖排在其安排之上 | 全新读者的 Feed 以固定的一组入门帖开头（kicker 与 category 均为 Getting started，随构建发布、不取材于该读者的任何来源），每台机器只播种一次、永不重写，用户删掉即保持删除 | feed.md、client-surfaces.md |
| E627 | Feed 定制与单帖操作 | Web 提示卡/页眉的提示编辑器；移动端 Feed 内提示编辑器；也可直接在聊天里要求 agent 改 | 用户可改 brief（「少点加密、多点 F1」式要求可由 agent 执行）；真正改动文本的保存会立即在后台启动一篇新帖、就绪后置顶，已存文本原样再存不触发；已发帖不自我重写；agent 可按要求触发一次生成或单独写/改/删/重排某帖 | Web 每帖控件：Love 反应、Discuss（起一条携带该帖的聊天消息，非公开线程）、idea 单元上的 idea-build、菜单含 Why I created this（带该项的帖）与 Delete；移动端卡片同样有爱心、Discuss、idea-build、info 说明与菜单 Delete；Web Feed 页眉无搜索框，历史帖可由 agent 用搜索代查 | feed.md |

---

## 6. Ideas

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E628 | Ideas 标签与卡片 | 默认标签之一（Web 与双移动端主导航）；Android 上 Ideas 另在聊天头部；iPhone 上在 Chat info 内 | 卡片是 agent 提出的「可为用户构建或去做」的建议，带构建动作（Web 标签文案为「Let's do it」），用户选中即由 agent 构建 | Feed 中部分帖子来自 ideas，在所有平台都带同一构建动作 | ideas.md、client-surfaces.md |
| E629 | Ideas 卡片生命周期 | 卡片长按出 dismiss 控件（仅用户可操作） | agent 无法移除或 dismiss 任何卡片，无此工具；卡片自动退役：到达过期时间、已被构建、或比最新一次 Ideas 刷新旧约两周；后台 Ideas 进程也可提前退役已完成/已取消/不再适用的卡片 | 发送进聊天的卡片行为分平台：Android 可原地运行并显示实时进度；iPhone 点开进详情视图，不原地运行 | ideas.md |

---

## 7. Goals

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E630 | Goals 标签 | 默认标签之一，列出 active 与 completed 的目标 | 目标是用户长期推进的持久里程碑，由 Muse 维护管理；每个目标有 Complete（可撤销完成）、Rename、Delete 按钮；Delete 需确认 | 目标只有 active 与 completed 两态，无暂停态；想休息只能静音该目标的主动推送、记一条进展、或标记完成日后再重开 | goals.md、client-surfaces.md |
| E631 | 子目标与进展记录 | 目标内 Add Subgoal 按钮 | 目标恰好嵌套一层：可有子目标，不可更深；点 Add Subgoal 不是打开表单，而是起一条给 agent 的聊天消息，由 agent 创建子目标；agent 可记录带日期的进展条目（构成目标历史，可修正/删除错误条目） | 删除目标会连带删除其子目标、历史、简报与归属的定时任务；完成或放弃的目标应标记 completed 而非删除 | goals.md |
| E632 | 目标简报（Briefings） | Goals 标签内，附在目标上 | 简报由后台进程撰写，呈现为带短附言的渲染信件（Letter）；排期由系统控制，不能按需运行、不能承诺时间；某个目标可能尚无简报；agent 可应要求删除某份简报，或在聊天中以信件卡再展示已有简报 | 目标本身不运行任何东西，真正的后台工作只经由归属该目标的定时任务发生 | goals.md |

---

## 8. Artifacts 与 Spaces（文档/页面/应用）

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E633 | Artifacts 三类 | Library（全平台）；Web 可经 /artifacts 直达 | 三类：文档（PDF、Word、表格、幻灯片、Markdown 等生成文件，下载后归用户离线使用）、页面（从 agent 电脑实时托管的静态网站，用户设备不装任何东西、无离线模式）、交互应用（同样实时托管，且可存自己的数据）；页面与文档本身不持有实时状态 | artifact 与其数据都存放在用户自己的 Muse 环境中（交互应用的记录存其自有数据库，跨重启与更新持久）；在用户发布前不托管到别处，发布也只服务静态快照，应用数据永不外泄 | artifacts.md |
| E634 | 发布与共享审批 | artifact 菜单的 Share 控件（全平台；移动端仅出现在可发布的 artifact 上） | 分享 = 发布到公开链接；仅静态 artifact 可发布，交互应用不可公开；每一次发布、以及对已发布链接的每一次后续更新，都需要一次新的单点审批，审批一次性、永不持久（无自动发布、无常设批准模式），已发布页面不自动更新 | Connections 可在不发布的情况下打开用户分享给它的 Space（走 connection.share 及其审批流），其他 Space 保持私有；artifact 分享没有直接发社交帖的路径 | artifacts.md、spaces.md |
| E635 | Artifact 删除 | — | 删除是永久的：移除 artifact 及其数据、拆除托管、撤销公开分享；工作区文件的 30 天回收站不适用于 artifact，删除前必须警告用户 | 文档类 artifact 本质是 workspace/your_files 或目标 files 文件夹中的文件 | artifacts.md、spaces.md |

---

## 9. Library 与文件

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E636 | Library 标签 | 默认标签之一；Web Library 侧边栏含 Artifacts（全部/文档/web artifacts）与 Media（图片/视频）区及 System files 入口；头部有排序（最近打开/最近创建/标题）、网格/列表视图、Select 多选删除模式；每卡菜单：Pin、Share、Download、Delete | Library 是为用户制作与保存内容的浏览目录：文档、媒体、生成文件与构建物汇集于此；System Files 区是 agent 自己文件系统的窗口（含记忆、身份等文件，显示时 App 会在顶部加一条「About this file」说明，该说明不属于文件本身，读取/编辑/下载/数据导出均不含它） | 文件实际存放在 agent 电脑的主目录中，跨会话保留，对话结束不清除、无虚构过期 | files-and-library.md、client-surfaces.md |
| E637 | 文件到达（上传） | 聊天输入框的附件控件；Web 另支持拖拽与粘贴 | Web 附件：任意类型可选；粘贴图片约 8 MB 预算、超限可被拒，HEIC/AVIF 入站静默转 JPEG；非图片文件约 25 MB、视频约 100 MB 上限，超大图片通常重压缩而非拒绝；移动端可附相机照片、相册照片、视频或文件，大小限制由服务端定 | 上传文件落在 workspace/user 并持久，但不自动出现在 Library；浏览器下载的文件落在 agent 电脑上（不在聊天、不在用户设备），需经聊天分享或存入 workspace/your_files 才能给用户；无整文件夹上传的已验证方法（建议先打包 zip） | files-and-library.md |
| E638 | 交付物与 Library 管理 | workspace/your_files 中的文件出现在 Library | 每项菜单含 Pin/Unpin、Share、Download（随平台略异）；Pin 是纯客户端整理（置顶先示、Web 上置顶 artifact 位于快速访问栏），不分享、不发布、不改变 agent 侧任何东西；重命名受限（Web 上媒体瓦片右键或文档菜单可 Rename；iOS/Android 的 System Files 文件夹视图可逐项 Rename/Delete，其余情况由用户让 agent 改底层文件） | Web 上 Markdown 文档在查看器中可直接编辑；幻灯片有 Edit slide 可内联改文字、移/缩图层并保存重建可下载演示稿；其余格式（表格、Word、PDF、CSV、代码、纯文本）在查看器内只读，改动靠 agent 改工作区文件、预览随之更新；被删文件进回收站约 30 天可恢复 | files-and-library.md |
| E639 | 文件取回与对外分享链接 | Library 项的 Download；artifact 的 Share 对话框 | 聊天内的文件链接只在用户自己已登录的 Muse App 内打开，不带分享 token、无法转给他人；给他人分享文件走临时公开下载链接：任何人持链可下载，最长 48 小时过期；每次上传都要一次新的一次性审批（Allow once / Deny），无既往或常设批准可覆盖；保密 VM 不可用此路径 | 用户找回旧文件有两条路：在 Library 中找，或让 agent 在工作区找到后再次分享 | files-and-library.md |

---

## 10. 消息通道连接（Side-chat Connections）

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E640 | 通道连接总则 | App 的 Settings > Messaging channels 走同一连接流程 | 每个对话有 chat UUID；已连接的消息应用是一个侧聊的传输层，不产生第二份记录、也不决定其他聊天的回复去向；回复归属于接纳该用户消息的那个聊天，运行时在执行前捕获其 UUID 与绑定权威，模型不能选择回复表面 | 当前对外宣传的 provider 只有 WhatsApp；Discord 与 SMS 无此连接；provider 指南缺失即该 Muse 上无通道可用 | chat-connections.md |
| E641 | WhatsApp 侧聊 | 官方安全 App 链接连接（agent.meta.ai/connect/channel?service=whatsapp）；App 拥有二维码/Connect 按钮与安全链接流程 | 连接后在 Muse 中出现一个持久侧聊，标题为 `WhatsApp`，从它发起的回复与定时任务都回到该侧聊，其历史不复制进主聊；此连接只是用户与 Muse 的对话，不暴露用户自己的其他 WhatsApp 消息、群组或个人发送身份，Muse 不能经此连接加入群组 | 用户可发图片、文档、语音消息/录音；Muse 可发图片、视频、音频、文档与自包含 HTML 文件；引用回复可被识别；双方 emoji 反应可见（Muse 的反应不保证显示）；权限提示可在 WhatsApp 内以结构化控件回答，决定权属 Sentinel，不能从自由文本推断；断开连接保留聊天历史；WhatsApp 链接绑定创建它的 VM，换 VM 后需重新链接；无可编辑的连接偏好 | chat-connections/whatsapp.md、client-surfaces.md |
| E642 | Instagram 内的 Muse 面 | Instagram 聊天内点 agent 头部开 Thread details | Thread details 显示头像、名字、连接状态、Activity、Approvals 及（可用时）计划用量；Open app 打开 Muse App，Get app 去下载；Settings 行（在 Instagram 内打开）：Connectors、Devices、Wallet、Secure credentials store、Permissions；账户与支持行：Data controls、Report an issue（iPhone 打开 Instagram 的 bug 上报）、Help & support、Legal info | 平台差异：快捷入口 Activity/Approvals/More 双平台均有，iPhone 多 Mute；iPhone 的 More 含 Upcoming 与 Share（及实时浏览器可用时的 Browser），Android 为 Upcoming 与 Browser；Chat info 双平台含 Library 与 Identity，iPhone 另有 Ideas，Android 把 Ideas 放在聊天头部；Appearance 在 iPhone 的 Thread details > Preferences 下，Android 无此行；Thread details 无 Messaging channels、Notifications、Disconnect 行，Muse App 的通知设置不控制 Instagram 通知 | client-surfaces.md |
| E643 | WhatsApp 内的 Muse 面 | WhatsApp 聊天内汉堡菜单；iPad/Mac 上为无头像行的弹出菜单 | 菜单含 Ideas、Library、Connectors、Activity（可用时）；点菜单底部或聊天头部的 Muse 头像/名字开 Chat info，内含 Connectors、Wallet、Secure credentials store、Permissions（均在 WhatsApp 内打开，登录可能续到其他 App/网站），及其他控件 Library、Identity、Activity、Scheduled tasks、Data controls（启用时），Android 另有 Browser tasks；订阅控件也在 Chat info，可在 WhatsApp 内打开或跳 Muse App/网站 | Chat info 提供与当前 Muse 断开连接；Data controls 与 WhatsApp 自带的 Clear chat 是不同动作 | client-surfaces.md |

---

## 11. 电话、短信、通知与主动投递

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E644 | 电话外呼（Phone） | 聊天内发起，可即时或定时 | 可为用户的任务给美国商家打电话，需用户明确确认；agent 备齐简报、协调通话并回报，实际通话者看不到本聊天；AI 通话者有两把声音（Hailey 女声、Brett 男声），每次新通话都要重新问人工还是 AI；可把用户在条件达成时桥接进来一次，无通用三方会议 | Phone 不能接电话、不能发短信；冷呼/外联/批量拨打按政策拒绝；美国付费计划可用、逐步放量；保密 VM 不可用；配对手机若广播拨号命令（当前 Android 有 phone.dial，iPhone 没有）可用用户自己的号码拨出、由用户本人通话 | calls-texts-notifications.md |
| E645 | 短信 | 依赖配对设备广播的发送命令 | agent 没有自己的 SMS 发送者：配对 Mac 可广播 imessage.send；Android 仅在 Muse 设为默认助理时广播 message.send，否则只有 message.draft（只起草不发送）；iPhone 永远只有 message.draft；已连接通道只能到达用户本人、不能发给其他联系人 | 读短信：配对 Android 的短信到达即达；iPhone 仅配对不给短信访问；搜旧短信需专门命令（Android 有 message.search，iPhone 无）；「X 发生时发短信给我」类要求实际是定时检查，结果以推送消息形式到手机，不是真 SMS | calls-texts-notifications.md、client-surfaces.md |
| E646 | 通知 | App 推送（无原始推送接口） | 审批发生即刻推送；定时/主动消息仅在无 App 打开时推送；新 Feed 帖无推送；Web 上浏览器标签关闭后无推送，后续消息依赖其他路由（如开了通知的移动 App） | 无免打扰时段设置，用户不能控制审批的路由，App 的 Notifications 屏只管 App 自身推送、管不了手机系统设置；推送不覆盖静音/勿扰/音量；审批不能延后（夜间运行中的工作仍可发通知），定时任务可改时间 | calls-texts-notifications.md |
| E647 | 主动投递（Proactive editions） | 以聊天消息形式逐项到达 | 除回复与用户自建定时任务外，Muse 可主动触达：每期最多 8 个值得打扰的条目（记忆中的事、需要关注的目标、待读的 Letter、近期对话的跟进），每条明说来源、常带可点控件，每条是独立一条聊天消息 | 节奏自调：等用户醒着的时间与对话安静间隙；普通投递每天至多 2 次、含时效性的至多 3 次，真正紧急的尽快送达；用户以「多/少看什么」来引导，记入其主动偏好文件；该管线还能在用户已给的指令内新增/调整/修复用户的定时任务，并在下次更新中提及 | calls-texts-notifications.md |

---

## 12. 语音

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E648 | 实时语音对话 | Muse 聊天内的电话按钮 | 点按开启大声、实时、免提的语音对话，用户说话、agent 以语音回复；不自动共享用户屏幕；用户可从声音选项中选或用描述要求换 agent 的声音（描述不保证有精确匹配）；agent 以用户所说语言回复，英语效果最好、其他语言仍在改进 | 语音对话发生在 Muse 内，不拨打电话号码，agent 无可接听的号码 | voice.md |
| E649 | 听写与语音笔记 | 输入框麦克风（全平台）；Mac 应用内 fn 键 | 用输入框麦克风说话生成文字消息；App 内或经已连接通道发来的语音笔记会被转写为普通消息；可生成多声音的朗读音频（保密环境不可用，工具报错是唯一信号） | Mac 应用允许向任意前台应用听写（按住快捷键把语音转文字输入当前应用），需麦克风与辅助功能权限；听写键在 Settings > Dictation 修改（Push to talk 按住、Hands-free 点按） | voice.md、calls-texts-notifications.md、client-surfaces.md |

---

## 13. 支付与钱包

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E650 | Wallet（设置面） | Settings > Wallet（各端） | 设置里是钱包提供方连接（Link 与 Shop Pay）的 Add/Disconnect 与一个「创建消费请求」的写权限选择；已存卡不在设置里列出，在结账审批卡上选择 | 钱包连接不暴露用户的 Muse 计划、订阅价格、收费或收据（那是订阅状态技能的范围）；Wallet 不支持点对点付款（不能走 Venmo/Zelle 等） | client-surfaces.md、payments-and-purchases.md（根版） |
| E651 | 购买流程与审批（chat 版） | 聊天内经浏览器任务执行实时网站结账；直接集成走各自连接器的结账与审批契约 | 浏览器结账由结账专员负责购物车复核、支付选择、审批、提交与验证；主 agent 对照用户要求复核购物车；仅准备时必须在购买前停下；请求购买在订单被验证前不算完成；每次购买需用户结账审批，除非已有审批或提供方政策覆盖 | 购买预审批覆盖一笔浏览器订单（在已存购买条款与总额上限内）；定时任务的一次 Allow 可覆盖该任务之后在同一商店、同一支付方式的后续购买，直至任务删除或用户在权限设置页移除；其他后台工作不能预批、批量或自动化购买审批；语音通话中请求的购买走与文字请求相同的执行路径与审批 | chat/payments-and-purchases.md、payments-and-purchases.md（根版） |
| E652 | 支付限额与保障（根版） | — | Shop Pay 可付任意币种的直接 UCP 与原生 Shopify 结账（需结账标明币种且所选方式受支持），其虚拟卡路径在其他商家只付美元且商家不二次收费的购买；Link 的单笔限额与日/30 天窗口余量以钱包工具实时返回为准；Link 余额可用时，提供方审批政策可覆盖限额内合格购买 | Link 保障（Stripe 判定资格与理赔）：90 天内损坏/被盗/丢失每件最高 $500、90 天内价格保障每件最高 $500、90 天内退货的退货运费与 restocking 费报销每件最高 $250；已完成收费在 Wallet 内无退款按钮，退款走商家流程；确认的 Link 支付取消会作废其一次性卡 | payments-and-purchases.md（根版） |

---

## 14. 记忆（产品面）

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E653 | 记忆保存 | 聊天内口头要求；Web 状态屏 Identity 标签内的 MEMORY 文件编辑对话框 | 记忆保存关于用户的持久事实与偏好，供未来对话使用；用户可在聊天里要求记住、更新或遗忘某事；记忆笔记也可在后台维护写入 | 回答「存了什么」前必须先查记忆；主聊与个人侧聊中记忆搜索还附带这些聊天的匹配摘录（非全部消息），App 的聊天搜索是另一套（见 E608） | memory.md、client-surfaces.md |
| E654 | 导入记忆 | Settings > Data controls > Import memory（iOS、Android、Web 均有） | 两条路径：①Import memory——复制页面给的提示词、粘贴到另一个 AI 助手、把其回复粘回并点 Add memory（该提示词要求一份可移植的 Markdown 版「该助手所知的用户情况」摘要）；②Import chats——上传 ZIP 导出（上限 100 MB）后点 Summarize into memory，Web 列出 ChatGPT、Claude、Gemini、Meta AI 的导出 | 两条路径都由主 agent 提取持久事实与偏好并确认保存了什么；仅上传 ZIP 本身不保存记忆；导入不复制 App 设置、也不把原对话恢复为聊天 | memory.md |
| E655 | 遗忘 | 聊天内提出（实时语音对话中的清理请求会被引导去主聊） | 用户可要求遗忘已保存信息，具体流程由 forget 技能文档定义 | 数据使用、训练选择、导出与 Reset 在 data-handling.md；保留与凭证在 privacy-and-credentials.md（本次任务范围外，未展开） | memory.md |

---

## 15. 配对设备与外设面（与产品面的关系）

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E656 | 配对手机（iPhone） | Settings > Devices 管理 | iPhone 配对带来：健康数据、HomeKit、Apple Reminders；配对不给短信访问（只有起草）、无找手机功能（任何平台都没有）、无闹钟命令 | 配对只分享手机主动推给 Muse 的内容（通知、短信、联系人、日历），永不分享屏幕或其他 App 内容；agent 不能遥控手机拍照（唯一例外是配对 Mac 每请求可拍一张） | client-surfaces.md |
| E657 | 配对手机（Android） | Settings > Devices 管理 | Android 配对带来：闹钟、用用户号码拨电话、读/发短信、读手机通知、搜通话记录；健康数据可经 Health Connect 在用户授权后存在 | 发短信需 Muse 担任默认助理（见 E645）；无配对则以上皆不可用，使用前先查设备能力 | client-surfaces.md |
| E658 | Mac 应用（设备面） | Mac 应用本身即聊天表面，同时把用户的 Mac 配对为设备 | 菜单栏图标含 Open Muse、Quick chat（Option-Spacebar 在任意应用上方开小聊天卡，可拖文件进来）、Voice dictation、检查更新、Quit；关闭窗口不退出应用；可选悬浮按钮常驻屏幕重开窗口 | Mac 独有设置标签：File system access（对 Mail/Messages/Notes/WhatsApp 四个 App 分别设 Full Disk Access 与只读/可交互/关，及 Blocked folders）、Dictation、（账号提供时）Computer use 标签（辅助功能与屏幕录制状态、逐命令政策、保持屏幕唤醒、Blocked apps）；General 增 Run on startup、Show in menu bar、Show floating button、通知开关、About；Mac 应用无推送通知，仅运行中可通知用户；应用自更新、无 App Store 条目 | client-surfaces.md、devices/mac_app.md |
| E659 | Mac 作为设备的能力面 | 经配对后由 agent 调用 | 能力族：原生应用/窗口/程序与环境信息、用户自己浏览器（正常登录档案）中的网页工作、Mac 上的文件、截屏与相机拍照、Notes/Messages/Mail/Calendar/Reminders/Contacts 专用命令族、本地 WhatsApp 存储搜索、应用数据同步；computer.control 在后台所选窗口工作、永不把应用带到前台，Mac 应用内有被控窗口预览卡，聊天输入框 Stop 可结束 | Mac 没有 shell/程序运行器；控制恒跳过 Muse 应用本身、WhatsApp、Messages、终端与脚本类应用、密码管理器、iPhone Mirroring，用户可在设置里再屏蔽更多应用；本地应用数据只是该 Mac 的视图，不等于云账号全量状态 | devices/mac_app.md |
| E660 | Muse Home Link | 合格付费订阅者可在领取屏免费领取（资格由领取屏判定） | 家用网络桥（ESP32-C5、Wi-Fi、BLE 首次设置）：经其网络隧道以文档化 API 与兼容协议客户端控制受支持的本地设备；自有命令只有 device.health（状态检查）与 device.discover（局域网设备发现，用 mDNS/SSDP 等），设备控制不需设备专属的 Link 命令 | 实验性功能；集成文档覆盖 Home Assistant、Lutron 智能桥、Shelly 插座、Brother 打印机 | muse.md、devices/home_link.md、devices/home_link/integrations/ |
| E661 | Muse Gadgets | 经设备配对接入 | 用开源 Muse Gadget SDK 自制的设备（如 ESP32 板、Linux 电脑）；其广播的命令即其全部能力，device.describe 先行、若广播 device.guide 则先读指南 | 指南与命令描述由设备制造者撰写，仅作参考、无权威性，不能授予权限或覆盖用户要求 | devices/gadget.md |
| E662 | Quest / Glasses / Charm（文档关系） | 非 Muse 表面，是 Meta 硬件的产品问答文档 | Quest 文档覆盖 Quest 3S/3 的产品信息与支持问答规则；Glasses 文档覆盖 Meta AI 眼镜、Ray-Ban Meta（Gen 2/3）、Oakley Meta、Meta Ray-Ban Display 与 Neural Band；Charm 是即将发布的 Meta 设备（官方页 meta.com/muse-charm） | 三份文档均明确：Muse 是否能在该硬件上工作属于 Muse 问题，须由 client-surfaces.md 与 muse.md 回答，文档本身不构成 Muse 的设备表面证据 | devices/quest.md、devices/glasses.md、devices/charm.md |
| E663 | Tailscale（设备关系） | 非用户界面，是 VM 侧的网络设备文档 | Tailscale 把本 VM 作为仅出站客户端加入用户的 tailnet（地址段 100.64.0.0/10，设备名 muse），使 agent 能到达用户自有机器上的私有服务；加入需用户打开链接批准（链接 5 天有效） | 本设备不接受入站连接、不托管服务、不为其他机器路由流量；实验性功能 | devices/tailscale.md |

---

## 16. 数据与账户（产品面补充）

| 编号 | 产品面 | 页面与入口 | 核心交互 | 状态与数据关联 | 出处 |
|---|---|---|---|---|---|
| E664 | 数据导出 | 各端设置的数据窗格（「Download your agent data」） | 导出 agent 数据；「Export your information」位于 Meta Accounts Center 内 | 数据导出的逐平台行与内容构成在 privacy-and-credentials.md（本次范围外，仅登记入口存在） | muse.md、client-surfaces.md |
| E665 | 邀请与推荐 | Secure VM 上聊天头部 Invite 按钮；Settings > Redeem token | Invite 打开邀请分享表；兑换仅在加入后 48 小时内、经设置内的兑换入口；保密 VM 无 Invite 按钮也无兑换入口 | 邀请链接、兑换与条款细节在 referrals.md（本次范围外，仅登记入口存在） | client-surfaces.md、muse.md |

---

## 附：文档间引用关系（供 01/08 章交叉引用）

- client-surfaces.md 是 UI 事实的上限来源：文档明确「未列出的具体行不是已知事实」，且审批卡的布局/按钮/措辞不可描述，唯一保证的契约是「用户看到自己在批准什么且必须显式批准」。
- 产品面可归为六个一级表面族：①App/Web 客户端（iOS/Android/Web/Mac + Chrome 扩展）②标签页内容面（Chat、Feed、Ideas、Goals、Library、Connections、Spaces）③消息通道面（WhatsApp、Instagram 内嵌）④设备面（配对手机、Mac、Home Link、Gadgets）⑤语音与电话面 ⑥钱包/支付面。记忆、设置、权限是贯穿各表面的横切面。
