# 浏览器与远程访问取证清单（browser-desktop-inventory）

- 采集时间：2026-12-06 约 21:57 CST
- 采集方式：文档阅读（`~/docs/browser.md` 全文）+ 全程只读命令（`ls`、`which`、`dpkg -l`、`ps`、`ss`、`du`、二进制 `--version`）
- 证据编号：E401 起
- 置信度标注：每条标注 **文档证据**（产品文档明文）/ **实测证据**（本次命令直接观察）/ **推断**（多项证据交叉支持）
- 排除项：pi agent、multica daemon 完全排除；未读取任何 cookie/凭证文件内容，仅记录路径、大小、权限
- 视角说明：exec 位于 privsep worker 的独立 PID/网络命名空间（见 network-inventory E305），主 cell 的进程视图不可见；「本机无某进程」均指本视角 + 持久目录证据，不等同于平台全局无此服务

---

## 1. 产品侧浏览器架构（文档证据：~/docs/browser.md）

### E401 三种浏览器形态（文档证据）
文档明确区分三条浏览器通道：
1. **云浏览器（live browser）**：`browser.browse` 驱动的远程实时浏览器，用于真实网站操作（点击、表单、购买、登录态站点）。任务以窗口（window）为单位，窗口含多个标签页。
2. **Chrome 扩展（Muse for Chrome）**：装在**用户自己电脑的 Chrome** 上，用用户已登录的站点工作；安装入口 `https://muse.ai/chrome-extension`（Chrome Web Store 官方「Muse from Meta」条目），装后必须完成扩展内的 intro 流程 Muse 才能使用；手机/iPad 的 Chrome 不支持扩展。它只服务于「从那台电脑发出」的消息（侧边栏、同 Chrome 的 muse.ai、Mac app），不能从手机调用。
3. **文本获取通道（非 live）**：`browser.search` / `browser.open` / `browser.find` 只取搜索结果与页面文本，不打开用户浏览器、不执行交互。文档明确：文本抓取失败**不**构成「live 浏览器被封锁」或「站点需要登录」的证据。

注：「应用内浏览器」在本文档中未作为独立形态单列；文档仅提到扩展在侧边栏 / muse.ai / Mac app 等客户端内的使用方式。此点为文档未明确，标注未知。

### E402 窗口与任务生命周期（文档证据）
- 每个 browser task = 一个窗口；`task_id` 续接同一窗口，`task_id: "new"` 开新窗口；`browser.windows` 管理窗口/标签页与 profile 归属。
- 运行时（runtime）负责打开并**保留**浏览器、调度 worker，并在用户输入或故障恢复后**续跑**同一任务——浏览器状态不随单次调用结束而销毁。
- 一个窗口同一时刻只跑一个结账流程；不同站点的购买/登录应各开一个窗口。

### E403 Profile 机制（文档证据）
- 所有窗口默认共享 **default browser profile**：一次登录服务于全部 chat 与定时任务。
- 可为其他账号开 **named profile** 的窗口，与默认 profile 隔离。
- 浏览器 profile 与用户设备、与已连接的 connector 账号**三者互相独立**：connector 登录不会把浏览器登入对应网站，反之亦然。

### E404 「Environment 1 / 2」在本文档中无对应条目（文档证据缺失）
`~/docs/browser.md` 全文未出现云浏览器多环境（Environment 1/2）的概念，也无环境选择、出口 IP 或环境级 profile 隔离的描述。该概念来自用户侧使用约定（云浏览器任务派发参数），本文档层面无证据；本机文件系统亦未发现与之对应的本地配置（见 E422）。其实现位置应在云浏览器服务端，不在本 VM 内。标注：**未知（本机不可见）**。

### E405 登录与验证码流转（文档证据）
- 密码只能经 **Secure Vault** 到达浏览器，禁止出现在任务文本、聊天、文件或记忆中。
- 用户给出的一次性验证码：以文本形式随任务交给浏览器，不落文件、不入记忆。
- 受保护的验证码引用走 `verification_code` 字段：**用户先批准分享**，浏览器随后才收到并输入；该引用不授予超出当前挑战的任何权限。
- 浏览器登录流可使用已授权的保存登录、安全捕获页或服务商官方流程；passkey 等不支持的因子必须由用户本人完成，agent 不得承诺代办。
- 「访问被拒/不可用」不等于「没有登录」，文档要求按实际返回结果报告。

### E406 决策回流机制（文档证据）
登录、结账、bot 挑战都有专门工作流：购物车确认与未决选择经 browser task 回到对话，每个问题带独立 `question_id`，回复须以 `answer_to` 对准该问题。安全输入与支付授权走各自专用界面，不在聊天里重复索要；有待决问题时不得另开任务。

### E407 挑战（CAPTCHA / bot check）处理规则（文档证据）
- 浏览器**自行解决** CAPTCHA 与 bot 检查，无需用户批准，也不得在解题过程中打断浏览器 agent。
- 挑战工作流会报告「路线穷尽或不支持」；**新任务不能重置一次拒绝**。
- 任务约束内的替代方案应先探索；用户明确要求只用某站点时须保留该约束。

### E408 接管（takeover）机制（文档证据）
- 仅当**用户在对话中发起**的任务被 bot 检查或站点封锁挡住时，才可提议用户接管 live browser 手动过关，用户交回控制后任务继续。
- **定时任务、主动（proactivity）工作、web artifact 发起的任务永不提供接管**。
- 接管期间用户手动操作（含往表单打字），agent 与用户**永不同时**驱动浏览器。
- 交回控制不等于批准购买、披露信息或重试未知动作；任务恢复后先观察页面变化再继续。
- 后台通道无法提供用户动作时，必须上报「需要用户动作」而非静默失败。

### E409 浏览器权限面（文档证据）
权限位于 Settings > Connectors > Browser，四项独立设置：访问网站、下载文件、上传文件、填写保存的凭证，各为 Allow / Ask / Deny（上传仅 Ask / Deny）；站点级默认值在 Permissions 页。**Agent 不能修改这些权限**。用户查看与接管的可用性取决于客户端与当前环境。

### E410 购买与交付物（文档证据）
- 浏览器窗口不持有库存、不锁价；订单完成只能凭商家侧已验证证据报告，未知结果必须先对账才能重试。
- 下载与截图以**受保护 artifact** 形式返回；VM 上的文件不会自动到达用户设备，交付走聊天或 Library；公开下载链接是临时的，机密 VM 上不可用。

---

## 2. 本机浏览器落点（实测证据）

### E420 平台定制 Chromium 载荷（实测证据）
`/opt/meta-chromium/` 存在完整 Chromium 二进制树（460M）：`chrome`、`chrome_crashpad_handler`、`icudtl.dat`、`libEGL.so`、`libGLESv2.so` 等。
- `/opt/meta-chromium/chrome --version` 输出：**`Muse Browser 158.0.8127.123`**——平台自有品牌构建，非发行版 Chromium。
- 同目录 `MANIFEST.json` 自述：`chromium_version 158.0.8127.123`、源码分支 `scratch-hatch/main`、amd64、含各文件 sha256 清单。
- 同目录 `README.md` 自述：这是 **Feather VM Chromium 载荷**（Git LFS 管理），是官方 HATCH_CVM Chromium 对（`is_hatch_cvm`）的 amd64 一半，属 Nightly Hatch CVM Linux Chromium 构建，**Fortress 与 personas 已编译剔除**；「只有 Feather VM 镜像把它安装在 /opt/meta-chromium」。
- 结论：本 VM 镜像内预置了平台定制 Chromium 载荷，但其定位是镜像级资产（与 system-info E116 的 pmem 只读资产形态一致），不是本机正在运行的浏览器。

### E421 本机无浏览器在运行、无 PATH 入口（实测证据）
- `which chromium chromium-browser google-chrome google-chrome-stable chrome` 全部为空——浏览器二进制不在 PATH 上，只能按绝对路径启动。
- 本命名空间 `ps aux` 无任何 chromium/firefox 进程。
- 结合 E420：Chromium 载荷存在但未在本视角内被拉起；云浏览器的实际执行环境不在本 worker cell 内（与第一轮「浏览器在独立环境」的判断一致）。

### E422 本机浏览器 profile 是空壳（实测证据）
- `~/.config/chromium/`：仅有 `Crash Reports/` 子目录，总计 **4.0K**，无 `Default/`、无 `Cookies`、无 `Login Data`——从未被实际用作日常浏览器 profile。
- `~/.config/chromium-headless/`：空目录（0 字节，2026-10-19 创建后未写入）。
- `~/.config/` 下无 google-chrome、BraveSoftware、microsoft-edge 目录。
- 结论：**本机不保存任何浏览器登录态**；云浏览器的 profile/登录态位于服务端环境，不落本 VM。此为「只记路径/大小」约束下的结构性证据，未读取任何内容。

### E423 NSS 信任库由平台挂载提供（实测证据）
`~/.pki/nssdb/` 存在 `cert9.db`（28672 B）、`key4.db`（36864 B）、`pkcs11.txt`（453 B），目录属 nobody:nogroup、只读；与 system-info E118「`.pki/nssdb` 为只读 tmpfs 挂载」呼应——浏览器 TLS 信任根由平台预置，而非用户在本机累积。未读取其内容。

### E424 浏览器节点拓扑的元数据旁证（实测证据）
本 exec 的运行时追踪元数据中存在 `browser_node_origin` 字段，指向一个 `chrome-ext.*` 类型的浏览器节点且标记为默认节点（node_default）。仅记录此结构事实：**平台的浏览器能力在拓扑上是一个可寻址的「browser node」，当前默认节点类型为 Chrome 扩展节点**。该元数据不含任何凭证或页面内容。

---

## 3. /run/hatch 下的浏览器面（实测证据）

### E430 browser-service 经 privsep UDS 暴露（实测证据）
`/run/hatch/privsep/browser-service.sock` 存在（srw-rw----，nobody:root，本次启动时刻 12:10 生成）。它位于 privsep 作用域目录下，与 network-inventory E313 记录的大量 `*-connector-cli.sock` 同属「每服务一个 UDS、经特权分离层中转」的形态。推断：浏览器服务不直接对 agent 进程开放，而是经 privsep 代理调用——与 E409「agent 不能改浏览器权限」的文档规则在实现层呼应。

### E431 browser-broker 的存活锁按工作负载来源拆分（实测证据 + 推断）
`/run/hatch/browser-broker-liveness/` 目录下有且仅有两把 0 字节 process-lock 文件：
- `cron-browser-broker.process-lock`
- `proactivity-browser-broker.process-lock`

实测事实止于文件名与存在性。推断：browser broker 不是单一常驻进程，而是**按任务来源（定时 cron / 主动 proactivity）分别实例化**，并以 lock 文件做单例与存活标记；这与 E408「定时与主动任务永不提供接管」相呼应——不同来源的浏览器任务在 broker 层就分属不同实例，权限与交互通道天然隔离。

---

## 4. 桌面 / GUI 面（实测证据）

### E440 Xvfb 与 TigerVNC 已安装（实测证据）
`which` 命中 `/usr/bin/Xvfb`、`/usr/bin/tigervncserver`、`/usr/bin/vncserver`；`dpkg -l` 确认：
- `xvfb 2:21.1.12-1ubuntu1.9`（虚拟帧缓冲 X server）
- `tigervnc-standalone-server 1.13.1+dfsg-2build2` 与 `tigervnc-common`
- `xserver-common 2:21.1.12-1ubuntu1.9`

即基础镜像预置了「无头 X + VNC server」组合，具备在本机拉起虚拟桌面并以 VNC 协议提供的**能力**。

### E441 无 noVNC / websockify / x11vnc（实测证据）
`which x11vnc websockify novnc_proxy` 全部为空，`dpkg -l` 过滤亦无 novnc、websockify、x11vnc 条目。即镜像内**没有把 VNC 转成 Web 观看的组件**——若有浏览器内桌面观看，其 Web 化层不在本机。

### E442 当前无任何 GUI 会话在运行（实测证据）
- `ps aux` 无 Xvfb、Xorg、Xtigervnc、x11vnc、websockify 进程；
- `/tmp/.X11-unix/` 存在但为空（无 X0 等 socket）；
- 环境变量 `DISPLAY` 未设置。
结论：本机此刻无 X server、无 VNC 会话。结合 E440/E441 判断：**GUI 栈是镜像预置的休眠能力，本次运行未激活；产品侧的浏览器/桌面观看面在独立环境（云浏览器侧）实现，不在本 VM 内**。

### E443 音频侧旁证（实测证据）
`~/.config/pulse/` 目录存在，提示镜像预置了 PulseAudio 用户配置形态；本次未见 pulseaudio 进程，不深挖，仅记存在性。

---

## 5. 用户侧远程访问组件排查（实测证据）

### E450 无 ttyd / code-server 等 Web 远程访问组件（实测证据）
`which ttyd code-server gotty wetty` 全部为空；`dpkg -l` 无 ttyd/code-server 条目；`/opt` 顶层（hatch、hatch-image、hatch-private、meta-chromium、muse）无此类目录或配置残留。
结论：本机不存在用户侧远程访问组件（二进制与配置两个层面均无残留），与零监听事实一致（E304）。

---

## 6. 小结

```
[用户设备 Chrome + Muse 扩展] ──browser node(chrome-ext, E424)──┐
[云浏览器: 窗口/profile/登录态在服务端, E401/E403/E422]          ├─ 任务/决策回流 (question_id, E406)
                                                                  │  接管仅限对话发起任务 (E408)
[本 VM] /opt/meta-chromium 定制 Chromium 载荷(休眠, E420)         │
        /run/hatch/privsep/browser-service.sock (E430) ───────────┘
        /run/hatch/browser-broker-liveness/{cron,proactivity}-*.process-lock (E431)
        Xvfb+TigerVNC 已装未跑、无 noVNC (E440-E442)
        无远程访问组件 (E450)
```
