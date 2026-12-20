# 05 · 网络架构与浏览器 / 桌面环境研究

> 证据基线：`evidence/network-inventory.md`（E3xx）、`evidence/browser-desktop-inventory.md`（E4xx），辅以 `evidence/system-info.md`（E1xx）、`evidence/filesystem-inventory.md`（E2xx）。
> 等级标注：**已验证** = 命令输出或文档明文直接确认；**高可信推断** = 多项证据交叉支持；**未知** = 本视角不可见或文档未载。
> 敏感信息纪律：代理凭证等一律不写明文（证据采集时已打码，本文保持）。
> 排除项：pi agent、multica daemon 为用户自装组件，不分析、不归因（E324）。
> 视角约束：网络取证位于 privsep worker 的独立网络命名空间（E305），与主 runtime cell 不是同一命名空间。主 cell 的监听与连接画像本视角不可枚举，涉及处均标注。

---

## 1. 内部网络结构：单 veth 接入 + 网关三合一

### 1.1 接口与寻址（已验证）

worker 命名空间内只有两个接口（E301）：`lo` 与一条 veth `host0@if3`（对端在父命名空间，`link-netnsid 0`）。无 eth0、无网桥、无 tun/tap——这是 cell 式接入而非完整 VM 网卡视图。

- IPv4：`198.19.0.2/30`（E302）。/30 点对点小子网只容纳 .1（网关）与 .2（本机）两个地址，没有同网段邻居，天然无二层横向面。
- IPv6：ULA `fd8b:4f84:7d32:99::2/64` + link-local（E302）。
- 198.19.0.0/15 是 RFC 2544 基准测试保留段，被借作内部 cell 寻址，**不可路由到公网；本机没有任何公网地址**（E302）。
- 默认路由仅一条：`default via 198.19.0.1 dev host0`（v6 网关同址 `fd8b:4f84:7d32:99::1`）；`ip rule` 只有 local/main/default 三条默认规则，无策略路由、无多表分流（E302/E320）——所有出站决策被结构性地汇聚到网关一点。

### 1.2 网关三合一：路由 + DNS + 正向代理（已验证）

veth 对端的平台网关（`198.19.0.1`，v4/v6 的 MAC 同为一实体，E303）同时承担三个角色：

| 角色 | 证据 |
|---|---|
| 默认网关（唯一路由出口） | E302/E320 |
| DNS 服务器（`nameserver 198.19.0.1` 与 `fd8b:4f84:7d32:99::1`，`options edns0 trust-ad`；本机无本地 DNS 缓存服务） | E306 |
| 正向代理主机（`hatch-egress-proxy` 主机名直接解析到 198.19.0.1，端口 3128，形态与 Squid 类代理一致） | E307/E309 |

配套的静态化设计（已验证）：`/etc/hosts` 由 spawnd 静态渲染、自述「权威且完整、不与 rootfs 继承项合并」（E307）；`/etc/resolv.conf` 同为 spawnd 管理、只读 bind-mount 进 cell（E322）；NSS 解析顺序为 `files dns`（E308）。一个真实的工程修正值得记录：`/etc/hosts` 把本机名 `htch-runtime` 映射到 `127.0.1.1`，文件注释明说这是为了避免 sudo/systemctl 的主机名规范化向出口网关发 DNS 查询而卡死约 30 秒——内部机器名网关无法解析（E307）。

### 1.3 零监听的执行面（已验证）

worker 命名空间内 TCP/UDP 监听为**零**（`ss` 与 `/proc/net/{tcp,udp}` 双路确认，E304）：工具执行环境默认不对任何方向提供网络服务面。防火墙规则在本命名空间不可见（无 CAP_NET_ADMIN，E319），但结合零监听、强制代理与代理可拒绝连接三项证据，平台的网络管控主要实现在**网关与代理层**而非 cell 内防火墙（高可信推断，E319）。

---

## 2. 出站收口与 egress 审批链

### 2.1 强制代理收口（已验证）

- 环境变量层：`http_proxy`/`https_proxy`/`ALL_PROXY`（含大小写共六个变量）全部指向网关 3128 代理且**带凭证认证**（凭证值不记录，E309）；`no_proxy` 仅豁免环回、网关与本机自身地址（E309）；`NODE_USE_ENV_PROXY=1` 使 Node 运行时同样服从 env 代理，另有成体系的 CA 变量（`SSL_CERT_FILE`、`NODE_EXTRA_CA_CERTS`、`CURL_CA_BUNDLE` 等，E309）。
- 实测闭环：经 env 代理 `curl https://api.ipify.org` 返回出口公网 IP 为 Cloudflare 地址段；同一时刻唯一 ESTAB 连接是本机 v6 地址 → 网关 :3128（E311）。两次连接快照中，本命名空间 100% 的对外 TCP 流量对端都是网关代理，**无任何直连公网的连接、无入站连接**（E312）。
- 出口 TLS 信任根：`/run/hatch/egress-tls/` 下有平台 CA 与 ca-bundle 两份文件（仅确认存在，E310）。结合 CA 变量体系，推断出口代理具备 TLS 拦截/重签能力、客户端预置该 CA 信任之——此点为文件名 + 变量体系的推断，未做 TLS 层实测（E310）。

### 2.2 审批链（已验证存在，流程细节部分推断）

出口治理不是只有代理，还有独立的审批面，全部经 UDS 暴露（E313）：

- `sentinel/http-api.sock`——哨兵（出口治理）API；
- `sentinel/daemon-egress-approvals.sock`——出口审批（daemon 侧）；
- `sentinel/egress-approvals-admin.sock`——出口审批（管理侧）；
- `daemon/egress-approvals-events.sock`——出口审批事件通道。

即 egress 决策被拆成「哨兵裁决 + 双侧审批通道 + 事件广播」的结构：daemon 发起、管理侧批准、事件 socket 分发结果（角色分工为高可信推断，依据 socket 命名与分置；审批的触发条件、默认策略与超时行为本次未取证，未知）。

**审批链真实生效的旁证（已验证，E317）：** 用户自建的长连接服务其出站连接也要穿过 egress 网关，曾被出口代理以 **403 拒绝**而立即退出——任何用户侧长连接，在平台眼里同样是出站流量、同样受策略裁决。这是 egress 收口无例外的最硬证据。

---

## 3. 入站：默认关闭，无原生入站通道

**已验证（E304/E450）：本机无原生入站通道。** worker 命名空间 TCP/UDP 监听为零（E304）；`ttyd`、`code-server`、`gotty`、`wetty` 等 Web 远程访问组件的二进制与配置均不存在（E450）；远程登录类 systemd 单元全部闲置（E149）。

平台侧的远程交互（浏览器任务、聊天、文件交付）走的是服务端通道，不经过本 VM 的任何监听端口。用户若在持久层自建需要长连接的服务，其出站连接同样要穿过 egress 网关并受策略裁决，曾有被出口代理以 403 拒绝的实案（E317）。

---

## 4. 内部通信：Unix Socket 面（已验证）

平台内部服务间通信几乎全部走 UDS，路径集中于 `/run/hatch/`（E313/E314）。这是本机网络架构里与 TCP 面完全平行的一整套「内网」：

| 类别 | Socket（节选） | 说明 |
|---|---|---|
| 控制面 | `daemon/http-api.sock`、`sandbox-api/api.sock` | hatch daemon 的 HTTP API 与沙箱 API |
| 数据面 | `postgres/.s.PGSQL.5432` | 本地 PostgreSQL 仅经 UDS，无 TCP 5432（E314） |
| 模型面 | `proxy/inference.sock`、`sandbox/space-inference.sock`、`space-media.sock`、`space-web-search.sock` | 推理与空间（Space）类服务代理 |
| 治理面 | `auth/authd.sock`、`safety/security.sock`、`sentinel/*`（见 §2.2） | 认证、安全策略、出口治理 |
| 平台面 | `telemetry/telemetry.sock`、`memory/memory.sock`、`blob-proxy/blob.sock`、`noded/{control,ephemeral,http-api}.sock`、`rescue/rescue-signal.sock` | 遥测、记忆、对象代理、节点运行时、救援信号 |
| 网关面 | `gk-proxy/gk.sock` | 快照中 ESTAB 连接数最多（E314） |
| 特权面 | `privsep/browser-service.sock`、`privsep/*-connector-cli.sock`（逾百个） | 经 privsep 中转的浏览器服务与每连接器一个的隔离执行通道（E313/E430） |

活跃连接画像（E314）显示 ESTAB 集中于 gk-proxy、postgres、telemetry、inference、authd——即平台的数据面（DB、推理、遥测、认证）在 cell 内部全部经 UDS 完成，与「TCP 监听为零」（E304）互为印证。设计含义（高可信推断）：UDS 天然带文件系统权限边界（目录/属主即访问控制），且不经过网络栈，平台以此在「同机多服务」场景里同时获得隔离与低开销；代价是这套拓扑只在本机文件系统视角内可观测，跨机扩展需另设通道（未知）。

---

## 5. 网络通信架构图

```mermaid
flowchart TB
    subgraph Internet["公网"]
        USER["用户设备<br/>(浏览器 / Chrome 扩展)"]
        WEB["任意网站 / API"]
    end

    subgraph PlatformSvc["平台服务端（不在本 VM 内）"]
        CLOUD["云浏览器环境<br/>窗口 / profile / 登录态 (E401/E403/E422)"]
        RT["Runtime 调度<br/>任务保留与续跑 (E402)"]
    end

    subgraph VM["Cloud Hypervisor 微 VM (E105)"]
        subgraph Cell["runtime cell (nspawn 风格, E322)"]
            MAIN["主会话面<br/>平台与用户服务"]
            subgraph Worker["privsep worker 命名空间 (E305)"]
                EXEC["工具执行面<br/>TCP/UDP 监听 = 0 (E304)"]
            end
            UDS["UDS 控制面 /run/hatch/*.sock<br/>daemon · sandbox-api · authd · sentinel<br/>inference · postgres · telemetry (E313/E314)"]
            BROWSVC["privsep/browser-service.sock (E430)<br/>browser-broker 按来源分实例 (E431)"]
            CHROMIUM["/opt/meta-chromium 定制 Chromium<br/>载荷休眠, 本机未运行 (E420/E421)"]
            GUI["Xvfb + TigerVNC 已装未跑<br/>无 noVNC (E440-E442)"]
        end
        GW["平台网关 198.19.0.1 (veth 对端)<br/>路由 + DNS + 正向代理 :3128 三合一 (E302/E306/E309)"]
    end

    USER -.->|"浏览器任务 / 决策回流 question_id (E406)"| RT
    RT -.-> CLOUD
    CLOUD -.->|"任务通道 (服务端侧, 本机不可见)"| BROWSVC
    EXEC -->|"全部 HTTP(S) 出站<br/>env 强制代理 + 凭证 (E309)"| GW
    MAIN --> GW
    GW -->|"经 egress 审批链 sentinel (E313)"| WEB
    EXEC ---|"内部服务调用"| UDS
    BROWSVC --- UDS
    CHROMIUM -.->|"未激活"| GUI
```

> 图中实线为已验证链路；虚线为服务端侧通道（本机不可见，依据文档证据 E401/E402/E406 与结构旁证绘制）。网关与 VM 的宿主侧关系（veth 对端实体）为 E303 已验证的邻居事实，其宿主实现未知。

---

## 6. 浏览器三形态：架构与登录态存放

### 6.1 三条通道（文档证据，E401）

产品文档明确区分三条浏览器通道，形态与信任域各不相同：

1. **云浏览器（live browser）**：平台服务端的远程实时浏览器，用于真实网站操作（点击、表单、购买、登录态站点）。任务以窗口（window）为单位、窗口含多标签页；每个 browser task 对应一个窗口，运行时负责保留浏览器状态并在用户输入或故障恢复后续跑同一任务，状态不随单次调用销毁（E402）。
2. **Chrome 扩展（Muse for Chrome）**：装在**用户自己电脑**的 Chrome 上，用用户已登录的站点工作；只服务于「从那台电脑发出」的消息，手机端 Chrome 不支持扩展、也不能从手机调用（E401）。运行时拓扑元数据旁证（E424）：平台把浏览器能力抽象为可寻址的「browser node」，当前默认节点类型即 chrome-ext 节点。
3. **文本获取通道（非 live）**：search/open/find 只取搜索结果与页面文本，不打开用户浏览器、不执行交互；文档明确其失败不构成「live 浏览器被封锁」的证据（E401）。

注：所谓「应用内浏览器」未在产品文档中作为独立形态单列，文档仅提到扩展在侧边栏、muse.ai、Mac app 等客户端内的使用方式——此点文档未明确，标注**未知**（E401 注）。

### 6.2 Profile 与登录态：不在本 VM（已验证）

- 云浏览器侧：所有窗口默认共享一个 default profile，一次登录服务于全部聊天与定时任务；可另开 named profile 做账号隔离；浏览器 profile 与用户设备、与 connector 账号三者互相独立（E403）。
- 本机侧的结构性证据（E422）：`~/.config/chromium/` 仅有 Crash Reports 子目录、总计 4.0K，无 Default 目录、无 Cookies、无 Login Data；`~/.config/chromium-headless/` 为空目录。**本 VM 不保存任何浏览器登录态**，云浏览器的 profile 与登录态位于服务端环境，不落本机。
- 「Environment 1 / 2」多环境概念在产品文档中无对应条目，本机文件系统亦无对应配置（E404）——其实现应在云浏览器服务端，本机不可见，标注未知。用户侧已知事实仅为两个环境的出口网络属性不同（住宅 IP 与机房 IP 之别），属使用层观察，不改变「实现位置不在本 VM」的结论。
- 凭证流转纪律（文档证据，E405）：密码只能经 Secure Vault 到达浏览器；一次性验证码以受保护引用经用户批准后由浏览器侧接收输入，不落文件、不入记忆。NSS 信任库由平台以只读 tmpfs 挂载预置（E423），不是用户在本机累积的信任根。

### 6.3 决策回流与接管（文档证据，E406/E408）

- 登录、结账、bot 挑战都有专门回流工作流：未决选择以独立 `question_id` 回到对话，回复须以 `answer_to` 对准；安全输入与支付授权走专用界面，不在聊天里索要（E406）。
- CAPTCHA/bot 检查由浏览器自行解决，无需批准；一次拒绝不能靠新任务重置（E407）。
- 接管（takeover）仅限**用户在对话中发起**且被封锁挡住的任务；**定时任务、主动任务、web artifact 发起的任务永不提供接管**；接管期间 agent 与用户永不同时驱动浏览器（E408）。这一规则与 §6.4 的 broker 分实例在实现层互为表里。

### 6.4 Broker 按角色（任务来源）拆分（实测 + 推断）

- 实测（E430/E431）：`/run/hatch/privsep/browser-service.sock` 存在，浏览器服务经 privsep 中转而非对 agent 进程直开；`/run/hatch/browser-broker-liveness/` 下有且仅有两把进程锁文件——`cron-browser-broker.process-lock` 与 `proactivity-browser-broker.process-lock`。
- 推断（E431）：browser broker 不是单一常驻进程，而是**按工作负载来源（定时 cron / 主动 proactivity）分别实例化**，以 lock 文件做单例与存活标记。不同来源的浏览器任务在 broker 层即分属不同实例，权限与交互通道天然隔离——这正是 E408「定时与主动任务永不提供接管」在实现层的落点：不是运行时判断要不要给接管，而是那类 broker 实例根本没有接管通道。
- 未知：对话发起任务对应的 broker 实例未在本机留下同类锁文件证据（其 broker 可能不在本 VM 或以其他形态存在），不臆测。

### 6.5 本机 Chromium 载荷与休眠 GUI 栈（已验证）

- **定制 Chromium 载荷（E420）**：`/opt/meta-chromium/` 有完整 Chromium 二进制树（约 460M），版本自报 `Muse Browser 158.0.8127.123`，平台自有品牌构建；其 README 自述为 Feather VM Chromium 载荷、属镜像级资产。但本机无任何 chromium 进程在运行、二进制不在 PATH 上（E421），`~/.config/chromium` 是空壳（E422）——定性为**镜像预置的休眠载荷**，云浏览器的实际执行环境不在本 worker cell 内。
- **GUI 栈（E440–E442）**：基础镜像装有 Xvfb（虚拟帧缓冲 X server）与 TigerVNC server，具备「无头 X + VNC 提供」的**能力**；但**没有 noVNC / websockify / x11vnc**——把 VNC 转成 Web 观看的组件不在本机。当前无任何 X/VNC 进程、无 X socket、`DISPLAY` 未设置。结论：GUI 栈是镜像预置的休眠能力，本次运行未激活；产品侧的浏览器/桌面观看面在云浏览器侧实现，不在本 VM 内。音频侧仅见 PulseAudio 用户配置目录存在、无进程（E443），仅记存在性。

### 6.6 剪贴板与事件转发：可知与未知

| 项 | 状态 | 说明 |
|---|---|---|
| 浏览器任务内的点击/表单/键盘输入 | 已验证（文档层） | 由云浏览器/扩展通道内的浏览器 agent 执行（E401/E406），其事件注入实现（CDP 或其他协议）在本机无证据，未知 |
| 用户接管期间的输入 | 已验证（规则层） | 用户手动操作、与 agent 互斥（E408）；底层事件通道未知 |
| 本机剪贴板（X11/VNC 剪贴板同步） | **未知** | GUI 栈未激活（E442），无从观察；VNC 协议本身具备剪贴板通道属协议常识，但本机无运行实例可证 |
| 截图/下载的交付 | 已验证（文档层） | 以受保护 artifact 形式返回，VM 文件不自动到达用户设备（E410） |
| 本机与云浏览器之间的事件转发通道 | **未知** | 本机仅见 privsep 的 browser-service.sock 一个落点（E430），其上协议与转发路径未取证 |

---

## 7. 本篇核心结论

1. **网络管控的支点是网关而非防火墙**：单 veth /30 接入把 cell 的全部出站汇聚到一个三合一网关（路由 + DNS + 带凭证正向代理），再叠加 sentinel egress 审批链（UDS 双侧审批 + 事件通道），形成「结构收口 + 策略裁决」的双层治理；连用户自建长连接服务的出站连接都曾被 403 拒绝，无一例外（E317）。
2. **入站默认关闭**：平台原生通道全部走服务端（浏览器任务、聊天、交付），本 VM 零监听、无原生入站面（E304/E450）；用户自建长连接服务的出站连接同样受 egress 裁决（E317）。
3. **浏览器与桌面能力「资产在本机、执行在云端」**：登录态与 profile 全部在服务端（本机 profile 是 4.0K 空壳，E422），broker 按任务来源拆实例以实现接管权限的天然隔离（E431）；本机只有休眠的定制 Chromium 载荷与 Xvfb/TigerVNC 能力件（无 noVNC），本次运行从未激活（E420/E440–E442）。
