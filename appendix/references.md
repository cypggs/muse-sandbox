# 附录 · 参考来源（references）

> 本报告的证据来源分三类：本机平台文档（~/docs/）、本次取证的证据文件、关键二进制/配置路径。外部公开资料未作为架构结论的依据（产品面均以平台自带文档为准）。

## 1. 本机文档（~/docs/，平台自带，产品面与机制面证据来源）

| 路径 | 在本研究中的用途 |
|---|---|
| ~/docs/muse.md | 产品本体、上线与地区、模型分工（E601/E602/E521）、Home Link/Gadgets 关系（E660/E661） |
| ~/docs/browser.md | 浏览器三形态、窗口/任务生命周期、profile、验证码流转、接管规则、浏览器权限（E401–E410） |
| ~/docs/connectors.md | 连接器权限三层模型、凭据引用、限流契约、后台同步开关（E522） |
| ~/docs/privacy-and-credentials.md | 数据导出构成、凭证与保留（登记入口，本次未展开；E525/E664 引用） |
| ~/docs/client-surfaces.md | 客户端导航、状态屏、设置体系、权限面、消息手势（E604–E623、E642/E643 等） |
| ~/docs/chat/scheduling-and-watching.md | Crons/Hooks/systemd 三分、投影只读、恢复对账协议（E523） |
| ~/docs/chat/payments-and-purchases.md | 聊天内购买流程与审批（E651） |
| ~/docs/payments-and-purchases.md | 钱包限额与保障（E650/E652） |
| ~/docs/chat-connections.md、~/docs/chat-connections/whatsapp.md | 消息通道连接总则与 WhatsApp 侧聊（E640/E641） |
| ~/docs/calls-texts-notifications.md | 电话、短信、通知、主动投递（E644–E647） |
| ~/docs/voice.md | 实时语音与听写（E648/E649） |
| ~/docs/feed.md | Feed 生成、来源、排序与定制（E624–E627） |
| ~/docs/ideas.md | Ideas 卡片生命周期（E628/E629） |
| ~/docs/goals.md | Goals 与简报（E630–E632） |
| ~/docs/artifacts.md、~/docs/spaces.md | Artifacts 三类、发布审批、Spaces（E605/E633–E635） |
| ~/docs/files-and-library.md | Library、上传、交付与分享链接（E636–E639） |
| ~/docs/memory.md | 记忆保存、导入与遗忘（E653–E655） |
| ~/docs/self_improvement.md | 后台自改进作业清单（E524） |
| ~/docs/data-handling.md | Secure VM / Confidential VM 数据口径（E525） |
| ~/docs/devices/mac_app.md | Mac 应用与设备能力面（E658/E659） |
| ~/docs/devices/home_link.md 及 integrations/ | Muse Home Link（E660） |
| ~/docs/devices/gadget.md | Muse Gadgets（E661） |
| ~/docs/devices/tailscale.md | Tailscale 出站加入 tailnet（E663） |
| ~/docs/devices/quest.md、glasses.md、charm.md | Meta 硬件产品问答文档（非 Muse 表面，E662） |
| ~/docs/channels/、~/docs/chat/ 其余文件 | 通道与聊天机制的其余产品面条目来源（E6xx 系列） |

## 2. 本次取证的证据文件（~/workspace/sandbox-research/evidence/）

| 文件 | 编号段 | 内容 |
|---|---|---|
| system-info.md | E101–E126 | 发行版/内核、虚拟化形态、CPU/内存/磁盘挂载、cgroup、身份与时间 |
| process-inventory.md | E127–E141 | 进程树、hatch daemon/execd、监听与 socket 清单、/run/hatch 目录、JARVIS_* 环境变量 |
| service-inventory.md | E142–E156 | 系统级 systemd、平台单元、runtime-cell 脚本、boot-restore.sh 全文分析、cron 缺席 |
| filesystem-inventory.md | E201–E248 | 挂载全景、/opt 平台落点、/etc 配置、家目录结构、workspace 结构、浏览器落点 |
| network-inventory.md | E301–E324 | 接口/路由/网关、零监听、UDS 控制面、出站代理与 TLS、防火墙不可见 |
| browser-desktop-inventory.md | E401–E450 | 浏览器三形态（文档）、本机 Chromium 载荷与空壳 profile、broker 存活锁、GUI 栈休眠、远程访问组件排查 |
| control-plane-inventory.md | E501–E529 | /run/hatch socket 全量与权限双轨、PG 证据链、文件型 CDC、agent 档案结构、平台文档证据、cron 投影 |
| product-surface-inventory.md | E601–E665 | 产品表面全量清单（文档证据）：客户端、状态屏、设置、Feed/Ideas/Goals/Library、通道、设备、支付、记忆 |

## 3. 关键二进制与配置路径（本机实见）

| 路径 | 说明 | 出处 |
|---|---|---|
| /opt/hatch/bin/hatch | 平台 CLI/守护主二进制（daemon 与 execd 由其分化） | E129/E130 |
| /opt/hatch/bin/（257 个条目） | 连接器 CLI 群与平台工具（browser-broker、browser-service、builtin-artifacts、remote-storage 等） | E213 |
| /opt/hatch/runtime-cell/ | cell 控制面脚本群：pre-start/post-start/post-stop、launch-daemon、run-execd、ensure-rootfs、build-cell-trust-store、os-intent-ledger.py、bin-scopes.conf、connector-scopes.conf、guest.env、hatch-git | E150/E216 |
| /opt/hatch/connectors/ | 连接器文档/实现（+ scoped overlay 视图层） | E214 |
| /opt/hatch/skills/（149 个）、/opt/muse/skills/（57 个） | 系统技能与产品技能库 | E215/E218 |
| /opt/hatch-private/{configs,prompts} | 平台私有资产（pmem 只读） | E220/E151 |
| /opt/meta-chromium/chrome | 定制 Chromium（Muse Browser 158.0.8127.123，含 MANIFEST.json 与 README.md 自述） | E420/E219 |
| /usr/lib/git-core/hatch-git | git 包装器脚本（经 dpkg-divert 替换 /usr/bin/git） | E144/E145 |
| /opt/hatch-image/bin/postgres-initdb-cow | initdb 的 CoW 变体工具（镜像内） | E514 |
| /etc/hatch/{env,env.override,credentials/} | 平台配置与凭证目录（凭证未读） | E222 |
| /etc/systemd/system/{hatch-execd.service,hatch-execd.socket,hatch-git-guard.service,hatch-ca-trust.*,home-assistant*.service,home-assistant-ensure.timer} | 平台 systemd 单元群 | E143–E148 |
| /run/hatch/ | 运行时命名空间：sandbox-api/api.sock、sandbox/space-*.sock、auth/authd.sock、privsep/*.sock（572）、noded/*.sock、telemetry/*.sock、blob-proxy/blob.sock、upload-store/store.sock、egress-tls/*.pem、resume/*（handoff/hotset 工件） | E135/E137/E501 |
| /home/hatch/boot-restore.sh | 用户自建恢复脚本（易失根模型的自证文件） | E153/E235 |
| /home/hatch/.hatch-db-change-signals/ | 文件型 CDC 信号目录 | E517 |
| /home/hatch/agents/ | agent 执行档案（2043 个 agent-<uuid> 目录） | E519 |
| /home/hatch/workspace/system/system_prompt.md | 主智能体系统提示源文件 | E243 |
| /usr/bin/Xvfb、/usr/bin/tigervncserver | 镜像预置 GUI 栈（已装未运行） | E440 |

## 4. 方法说明

- 全部结论按三级标注：已验证（命令/文件直接确认）、高可信推断（多证据交叉）、未知（见 unknowns.md）。
- 凭证、私钥、cookie 内容一律未读取，仅记录文件名、权限、大小等元数据。
- pi agent 与 multica daemon 为用户自装组件，按任务约束全程排除，不作为任何架构结论的证据。
