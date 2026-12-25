# 学习索引（精选版）

> 2026-12-24 起，sun 与 fan 共同探索：拆解一千多个项目/平台，每站留一句话形状。

> star 与价格均为核对当日值，是租约不是资产，引用前复核。完整笔记未公开，这里只留形状。

> 共 1196 站。

| # | 项目 | 核心思想一句话 |
|---|---|---|
| 1 | simonw/datasette | SQLite 文件即数据库，表自动变网页+JSON API，只读快照发布 |
| 2 | healthchecks/healthchecks | 任务主动 ping 报到，沉默超时（周期+宽限）即报警 |
| 3 | henrygd/beszel | hub/agent 服务器监控，历史多级聚合保留，agent 主动连 hub |
| 4 | pocketbase/pocketbase | 单文件后端：SQLite+认证+REST API+管理后台，权限是规则表达式 |
| 5 | 高star榜单+codecrafters-io/build-your-own-x | 全站第一是“从零复刻学技术”的目录；star 测收藏欲望不测质量 |
| 6 | obra/superpowers + mattpocock/skills | skill=索引常驻+正文按需+触发分工+纪律版本化；军规 vs 工具箱 |
| 7 | awesome-selfhosted/awesome-selfhosted | 自托管目录是地图不是推荐；小机器选 Go 单二进制+SQLite |
| 8 | NousResearch/hermes-agent | “一起成长”靠文件层五件套：有界记忆、后台审查、curator 防堆积 |
| 9 | openclaw/openclaw | 卖“在场”：聊天渠道入口+数据主权+生态飞轮；gateway 控制面 |
| 10 | public-apis/public-apis | 免费 API 黄页；真功夫在枚举字段+格式CI+每日链接巡检的治理 |
| 11 | donnemartin/system-design-primer | 大规模系统设计文档；给已学各站补判断框架，小系统够用版清单 |
| 12 | vinta/awesome-python | Python 工具地图；标准库优先，短名单 uv/markitdown/pydantic 等 |
| 13 | trimstray/the-book-of-secret-knowledge | 运维速查手册；后半本 one-liners+安全自查四件套最值钱 |
| 14 | sindresorhus/awesome | 清单的清单；CI 自动 clone 对方仓库跑 lint，机器执法格式 |
| 15 | aviaryan/awesome-no-login-web-apps | 免登录≠免代价；先问“数据出不出本机”再问免费 |
| 16 | awesome-foss/awesome-sysadmin | 运维工具地图；新增 rclone（备份云端搭档）、CrowdSec |
| 17 | alebcay/awesome-shell | 命令行省时间最小集：fzf/fd/zoxide/ncdu/tmux，美化类不省时间 |
| 18 | yt-dlp/yt-dlp | extractor 插件架构支持上千站点；与 faster-whisper 拼拆解流水线 |
| 19 | EbookFoundation/free-programming-books | 免费书目录，买的是“以后有地方查”的安心；中文册有真货 |
| 20 | morluto/rea | 闭源逆向的方法论：取证→声明未知→重建→与原版差分验证 |
| 21 | deepseek-ai/deepseek-harness | 一切皆插件：服务容器+依赖声明+类型化事件，架构漂亮但未熟 |
| 22 | freeCodeCamp/freeCodeCamp | 把学习拆成可自动判分小步+证书串成就业信号；内容即数据 |
| 23 | nilbuild/developer-roadmap | 卖“下一步学什么”的确定感；内容仓库与产品分离、指路不教学 |
| 24 | practical-tutorials/project-based-learning | 按语言分的项目制教程；真功夫是链接腐烂自动化治理 |
| 25 | jwasham/coding-interview-university | 考试课表 vs 探险地图；借打卡可见性，不借考纲节奏 |
| 26 | affaan-m/ECC | 给编码 agent 的整套工程系统：329 技能+72 agent+hooks 强制+instincts 置信度学习+AgentShield；纪律靠结构不靠自觉 |
| 27 | 996icu/996.ICU | star 即投票：名单众包举证+Anti-996 许可证草案+30 种翻译，表态型收藏的代表 |
| 28 | react/react | 真实使用量型高 star；声明式“界面=数据的函数”+diff 最小更新，学思想不装框架 |
| 29 | torvalds/linux | 用的人不收藏、GitHub 只是镜像（open issues 仅3）；永不破坏用户空间，维护者层级+邮件评审+发布列车 |
| 30 | microsoft/vscode | 收藏=真实使用量；扩展宿主隔离+声明式贡献点懒加载，LSP/DAP 协议把 M×N 适配压成 M+N |
| 31 | pytorch/pytorch | 动态图+Python优先赢研究生态；张量记出身、autograd 倒查梯度，训练=记账+链式法则 |
| 32 | ggml-org/llama.cpp | 量化把权重压小3-4倍+GGUF格式成标准+纯C++跑遍硬件；瓶颈是内存带宽不是计算 |
| 33 | Comfy-Org/ComfyUI | 节点图把生图黑盒拆成可拼流水线，工作流JSON且内嵌进成品图可复现；生态重心已超A1111（165,496存量领先） |
| 34 | openai/whisper | 弱监督68万小时训出多语言耳朵；一个模型靠指令token兼听写/翻译/辨语言，推理层被faster-whisper/whisper.cpp重写极致 |
| 35 | langchain-ai/langchain | 曾经的默认选择；统一接口救了2023，底层标准化后抽象变收税，生态重心转向LangGraph/Deep Agents harness |
| 36 | huggingface/transformers | 模型定义框架：config+权重+tokenizer+模型卡的标准文件夹+pipeline一键加载，格式即协议锁死分发标准 |
| 37 | ollama/ollama | 把 llama.cpp 内核做成 Docker 式一键产品：模型库分发+统一API+OpenAI兼容层+Modelfile配置即文本；产品层 star 超内核层 |
| 38 | n8n-io/n8n | 可视化节点图自动化：触发器→items数据流→凭据分离+错误分支；fair-code非真开源，Docker+2GB起，小机器跑不动 |
| 39 | vercel/next.js | 约定消灭配置：文件即路由+渲染时机按页选（SSG/SSR/ISR）；默认选择赢在消灭决定，代价复杂性税+Vercel绑定 |
| 40 | tailwindlabs/tailwindcss | 工具类+约束刻度=设计系统外包；JIT 按需生成，v4 Rust 内核贴回原生 CSS |
| 41 | moby/moby + docker/compose | 集装箱标准：镜像分层内容寻址+namespace/cgroup 隔离+声明式编排收敛；小机器单二进制替代九成好处 |
| 42 | kubernetes/kubernetes | 声明期望状态+控制器调谐循环，自愈/扩缩是副产品；与 React diff、Compose 收敛同源放大到机群 |
| 43 | sqlite/sqlite + postgres/postgres + redis/redis | SQLite是文件、Postgres是服务、Redis是内存；小系统SQLite够用，升级看信号不看潮流；越地基star越不反映重要性 |
| 44 | git/git | 内容寻址+不可变快照+便宜分支+三方合并；GitHub 只是发布镜像，star 与真实使用量完全不成比例 |
| 45 | nginx/nginx + caddyserver/caddy | 反向代理=门卫总机；nginx事件驱动省内存但证书靠拼，Caddy自动HTTPS消灭一类凌晨事故；star再次与使用量倒挂 |
| 46 | tailscale/tailscale | 协调面只发通讯录、数据面 WireGuard 直连、打洞失败走 DERP 中继转密文；我们小机器+笔记本的实际地基 |
| 47 | XTLS/Xray-core + apernet/hysteria | Xray向“融入环境”（VLESS减法+REALITY借真实外观+平台化组合），Hysteria向“适应恶劣环境”（QUIC多流抗队头阻塞+定制拥塞控制）；双开=陆路水路互备 |
| 48 | SagerNet/sing-box | 协议中立的统一代理平台：十几种协议装进一个程序，三段式流水线（inbounds→route→outbounds）+rule-set 规则数据分离+配置即代码（check/format/merge）；竞争从发明协议转到做调度台 |
| 49 | MetaCubeX/mihomo | 客户端分流引擎：规则顺序匹配+策略组+规则数据分离+DNS治理，靠Clash生态惯性赢消费级；订阅方便与信任是同一枚硬币 |
| 50 | immich-app/immich | 自托管 Google Photos：手机自动备份+人脸+智能搜索追平大厂；四容器最低6G内存，照片文件与数据库缺一不可；同步≠备份，3-2-1才是正解 |
| 51 | nextcloud/server | 自托管云盘平台：WebDAV 文件层+应用生态（Talk/Office/Groupware），数据主权换维护税；AIO 版 2GB/40GB 起，年年大版本升级 |
| 52 | jellyfin/jellyfin | 自托管影音：直放近乎零成本、转码贵一百倍，全部经济学是避免触发转码；功能免费，硅和电不免费 |
| 53 | dani-garcia/vaultwarden | Bitwarden 轻量服务端：单 Rust 程序+SQLite 替代官方重栈；零知识加密，服务器只存密文 |
| 54 | home-assistant/core | 实体抽象把各品牌设备翻译成统一 entity（999 个内置集成），状态机+事件总线+自动化三件套；本地控制优先，iot_class 诚实标注本地/云端 |
| 55 | grafana/grafana + prometheus/prometheus | 可观测性事实标准：pull 拉取+文本暴露+标签切片+PromQL；counter 看 rate、延迟看分位数、标签防基数爆炸、告警 for+分组静音 |
| 56 | louislam/uptime-kuma | 门外敲门测可达性：28 种探针+119 种通知+状态页，颜值与广度换 7 倍于 Gatus 的 star；Push 探针内置心跳 |
| 57 | syncthing/syncthing | 去中心化持续同步：证书指纹身份+分块哈希增量+版本向量判冲突，绝不静默覆盖；同步≠备份 |
| 58 | logseq/logseq | 本地优先双链笔记：块为单位、[[链接]]自动反向登记、日记入口捕获与整理分离；正向 SQLite DB 版迁移（beta，可能丢数据） |
| 59 | usememos/memos | 碎片笔记时间线：捕获零摩擦、标签一层连接、三档可见性、数据一个文件夹；Go+SQLite 自托管 |
| 60 | FreshRSS/FreshRSS + DIYgod/RSSHub | RSS流水线：RSSHub给无feed的源造订阅、FreshRSS聚合去重、TrendRadar关键词提醒；从逛商场变订报纸 |
| 61 | paperless-ngx/paperless-ngx | 文档数字化流水线：扔进consume→OCR→ML自动打标签/对应方/类型→PDF/A+原件保留→全文可搜；数据明文落盘，官方明说别放不可信主机 |
| 62 | Stirling-Tools/Stirling-PDF | 在线PDF工具站搬回家：50+工具（合并/签名/涂黑/OCR）桌面/浏览器/自托管三形态，隐私是卖点；已转open-core，核心MIT企业功能付费 |
| 63 | CorentinTh/it-tools | 开发者瑞士军刀：80+小工具纯前端零后端，静态托管即自托管；注册表模式让社区填工具；架构绿档≠公共站贴凭据 |
| 64 | excalidraw/excalidraw | 手绘风白板：粗糙即功能降低表达门槛；场景=元素JSON、seed定抖动、逐元素版本号合并、协作端到端加密密钥在链接fragment里 |
| 65 | tldraw/tldraw | 无限画布引擎：响应式记录store+图形行为注册表（ShapeUtil）+工具状态机+绑定一等公民；卖造白板的流水线不是白板，许可四年四改（MIT→Apache→非商业→水印→生产需密钥），源码公开≠开源 |
| 66 | toeverything/AFFiNE | Notion+Miro同源融合：块为唯一原子，同一份数据文档/无边画布双视图；本地优先+Yjs/y-octo CRDT实时协作（离线可改、合并无裁判，代价元数据膨胀与合并峰值内存）；许可拼盘（前端MIT/后端EE/CE为MPL-2.0+CLA），pre-1.0 |
| 67 | AppFlowy-IO/AppFlowy | Notion 平替的原生路线：Flutter+Rust 全平台、块+数据库多视图（表格/看板/日历同源投影）、本地优先+yrs CRDT 同步；客户端 AGPLv3 全开源，云端独立仓库可自托管，商业自托管单独许可 |
| 68 | outline/outline | 收窄即产品：只做团队 wiki（块编辑器+集合=权限边界+实时协作+全文搜索），砍掉数据库/看板；无自带账号密码，必须外部 IdP/魔法链接；BSL 1.1 源码公开非开源，4 年转 Apache-2.0 |
| 69 | BookStackApp/BookStack | 书架→书→章→页实体书隐喻即信息架构：四层钉死零培训、WYSIWYG+Markdown 双编辑器为写的人降门槛、权限层级继承可收窄；MIT 全开源无企业版，单人维护慢演进，已迁 Codeberg（star 冻结≠项目死） |
| 70 | dokuwiki/dokuwiki | 无数据库 wiki：页面/修订/媒体/权限全是纯文本文件，命名空间=目录，索引是派生数据可重建；2004 年至今靠砍依赖活着，低 star 高 fork 率（19%）的地基型长相 |
| 71 | getgrav/grav | 无数据库 CMS：页面=文件夹里的 Markdown+YAML，数字前缀定排序、文件名选模板、路径即路由，请求时 PHP 现渲染+缓存；内容模型与静态站同构，渲染时机可换 |
| 72 | WordPress/WordPress | 钩子扩展+五分钟安装+主机商分发赢下全网约38%站点；核心安全、风险在插件（2025年漏洞91%在插件，插件与核心同权限无沙箱）；份额2026年下滑但仍是第二名6-7倍 |
| 73 | gohugoio/hugo | 构建时把 Markdown+模板印成整站静态文件：保留静态全部好处（零运行时/零攻击面/免费主机照常），只消灭手工维护；Go 单二进制秒级全站重印，taxonomy/RSS/sitemap 自动生成 |
| 74 | withastro/astro | 岛屿架构：页面默认静态大陆零JS，只有标记组件是岛屿独立水合（load/idle/visible），把要不要JS从全站决定变成逐组件决定；框架无关混搭+内容集合schema校验，代价是Node依赖税 |
| 75 | TryGhost/Ghost | 发布+邮件通讯+会员收费三合一进核心；0%抽成走创作者自己Stripe、名单可导出、四重退出保证，非营利基金会持有；代价是无内置流量、冷启动全靠自己 |
| 76 | discourse/discourse | 把治理写成系统规则：信任等级TL0-TL4权限靠行为挣（沙盒先行、TL3自动掉级、TL4只手动给）、举报权重随等级放大过阈值自动隐藏；GPL-2.0全开源卖托管，官方部署Docker单容器2GB+SMTP是隐藏地基 |
| 77 | mastodon/mastodon | 小镇联盟而非超级商场：实例各自运营定规矩，ActivityPub协议统一跨站投递（签名防伪、身份自带域名）、无推荐算法时间倒序、治理靠选实例+整站断交；去中心化把审核/服务器/获客成本退还给用户与站长 |
| 78 | element-hq/synapse | 邮箱式聊天：开放协议+homeserver自建、身份@名字:域名、房间=事件DAG各服务器存一份、E2EE服务器只见密文（代价密钥保管）；2023迁仓改AGPL双授权劈开star |
| 79 | python-telegram-bot/python-telegram-bot + aiogram/grammY 生态 | Bot是一等公民：BotFather零审核发token、纯HTTP接口、命令/inline按钮回调/隐私模式默认最小权限、长轮询与webhook互斥；报警能挂"知道了"形成确认闭环 |
| 80 | binwiederhier/ntfy | 一次POST响铃手机：topic即密码、优先级1-5分级、cache回放补收、ACL分权（发布write-only/手机read-only）；iOS即时推送须借官方上游转发APNs，国产安卓杀后台是共同税 |
| 81 | restic/restic | 分块去重+快照清单：文件拆积木按哈希只存一份、每次备份只加一张拼装说明书，增量/跨文件去重天然成立；加密是地基（仓库放别人家只见密文，密码丢=数据丢），后端即插座（S3/SFTP/rclone接云盘） |
| 82 | rclone/rclone | 后端抽象把70+云盘压成同一套接口（M×N→M+N），动词即语义：copy永不删、sync删多余、check只读对账；crypt/union包装后端可叠加；restic决定存什么、rclone决定存到哪、Syncthing决定哪几台一致 |
| 83 | TwiN/gatus | 巡逻清单式探活：端点/条件/报警全写一份YAML进git，条件即表达式（状态码/响应时间/body JSON/证书剩余全成立才健康），阈值防抖是两个数字，外部端点内置心跳；Kuma 7倍star差在颜值受众不在能力 |
| 84 | crowdsecurity/crowdsec | 检测与执法分离（引擎产决策、bouncer 在防火墙/Web/CDN 执行）+行为场景漏桶+社区黑名单事前预封；信号只报攻击者IP/场景/时间不出日志，贡献换完整名单；star低于fail2ban（19,345）又是部署量不测收藏 |
| 85 | fail2ban/fail2ban | 门卫盯登记本：filter正则认失败事件+滑动窗口计数（findtime/maxretry）+action插防火墙规则封IP（bantime，可递增），jail一服务一牢房、jail.local覆盖默认、ignoreip白名单防锁自己；防的是噪音与弱口令试探，不修复弱口令本身 |
| 86 | WireGuard/wireguard-go 等官方镜像群 | 极简VPN：固定密码套件不协商（Curve25519+ChaCha20-Poly1305+Noise IK）、公钥即身份无证书体系、cryptokey routing一张表同时做认证/授权/路由、未认证包静默零回复、漫游自动跟随端点；内核约4000行，GitHub只是镜像star拆散 |
| 87 | juanfont/headscale | Tailscale 协调服务器开源克隆：单 tailnet、官方客户端改 login-server 即用、注册/分IP/netmap/ACL/MagicDNS 自建，DERP 默认仍借官方公共中继；star 高于官方客户端仓库（41,565）测的是主权欲望不是使用量；无 Funnel/Serve/流日志/内置 UI，官方不鼓励反代与容器部署 |
| 88 | AdguardTeam/AdGuardHome | 小区门口设门卫：全家 DNS 查询先过黑名单，广告/追踪域名回 0.0.0.0 黑洞，装不了插件的设备也受保护；Go 单二进制+内置 DoH/DoT 上游加密+按客户端分组，Pi-hole 高六成 star 测的是梗与先发不是功能 |
| 89 | gorhill/uBlock（uBlock Origin） | 宽谱内容拦截：网络过滤请求发出前拦截+化妆过滤隐藏元素+scriptlet拆反拦截，规则即数据、社区名单即产品；拒绝"可接受广告"商业模式，一人维护 issues 仅17 |
| 90 | keepassxreboot/keepassxc | 文件即保险库：KDBX开放格式加密文件（Argon2拉伸+ChaCha20/AES+HMAC），无服务器无账号、同步外包给云盘/Syncthing、冲突逐条目合并；钥匙文件/YubiKey作第二因子与库文件分开放；云同步路线Vaultwarden（73,220）收藏量两倍测便利欲望不测安全 |
| 91 | FiloSottile/age | 只做文件加密：随机file key+每收件人一stanza包裹、STREAM 64KiB分块认证、无算法协商无daemon无配置；口令stanza必须独占不许弱入口伪装强入口；v1.4后量子密钥（ML-KEM-768+X25519）成默认，旧X25519加密的长期文件须重加密；不签名不证明发送者 |
| 92 | getsops/sops | 信封加密进git：每文件随机data key以AES-256-GCM加密值、age/KMS/PGP分别包裹data key，只加密值保留键名结构可diff可review；.sops.yaml creation_rules策略即代码、key groups+Shamir门限双人到场… |
| 93 | ansible/ansible | 无agent推送式配置管理：SSH借道零常驻、playbook声明期望状态、模块先查现状再动手=幂等（电梯按钮）、handler改了才重启、check mode预演；幂等是模块纪律不是魔法，shell任务默认每次changed；引擎core与collections生态分层，collection是第三方root代码 |
| 94 | hashicorp/terraform | 图纸+账本：声明式配置进git、plan三方差分（想要vs state账本vs刷新现实）人点头才apply、依赖DAG自动拓扑创建/逆序销毁、provider插件翻译各云API；state是单点敏感账本（密码明文、丢了不认识已有资源、并发要锁）… |
| 95 | actions/runner | 仓库自带流水线车间：workflow YAML作业单进git、事件触发、jobs/matrix并行、Marketplace action零件拼装、托管runner用完即弃；公开仓库标准runner免费、私有仓库Free每月$12 included compute（约2,000标准Linux分钟）、larger runner公开也收费、自托管不计量… |
| 96 | renovatebot/renovate | 依赖更新的真问题是节奏：小步快跑防攒大爆炸、minimumReleaseAge冷却期防投毒新版第一时间被吃、patch/minor分组降噪、major单独PR、automerge只绑CI；pinDigests把引用钉到不可变摘要再由机器人提PR换摘要，漂移变变更… |
| 97 | astral-sh/uv | 七个窗口合成一个柜台：Rust单工具替代pip/pipx/poetry/pyenv/virtualenv等、快10-100倍；全局缓存硬链接去重、通用lockfile钉版、PEP 723脚本内联依赖自动建临时环境、Python版本自管；2023年底出生star已是pip的9倍，测解脱感+真实迁移 |
| 98 | astral-sh/ruff | 一个质检员顶一条流水线：Rust一次解析900+规则同查（原生重实现flake8插件/isort/pydocstyle/pyupgrade）+formatter与Black兼容，快10-100倍把检查从CI事后挪到保存当下；默认只开一小撮、--fix分级（安全自动修/unsafe显式开）… |
| 99 | biomejs/biome | 一个全能师傅顶整条装修队：Rust单二进制一次解析，formatter（97%兼容Prettier）+linter（500+规则移植ESLint生态）+organize imports一趟干完，配置只写biome.json一处；v2加domains按依赖自动裁剪规则、不靠tsc的类型感知lint、多文件分析… |
| 100 | 百站综合（SYNTHESIS-100） | 99 站跨站规律收成操作系统：star 六种票、十种反复出现的零件（内容寻址/声明式/文件即真相/单二进制/蛮力速度/M×N→M+N/兼容迁移/删选项/许可收紧/零知识账）、监控拼图、选址纪律 |
| 101 | vitejs/vite | 开发时不打包：依赖预打包缓存+源码原生ESM按需供给+HMR只换受影响模块，生产才打包；经典双引擎esbuild（快）+Rollup（全），Vite 8已用Rust的Rolldown（Oxc内核、Rollup插件API兼容）统一成一条流水线；star超webpack（66,018）是框架地基的使用票 |
| 102 | oven-sh/bun | 一个二进制全家桶：运行时（JavaScriptCore）+包管理+测试+打包+脚本，TS/JSX直接跑；drop-in兼容Node是入场券（Deno先立规矩、Bun先平移），Bun专有API是单向门；2025-12被Anthropic收购、1.4由Zig重写Rust；star与Node/Deno接近但部署量不是一个量级 |
| 103 | denoland/deno | 安全默认：默认拒绝一切、逐项--allow-*授权可带作用域（路径/host）、npm安装脚本默认不跑；Web标准API优先（fetch/Request/Response）；先立规矩2.0补npm兼容；边界是权限进程级非依赖级、-A全开归零；Node之父重写自己作品 |
| 104 | microsoft/TypeScript | 渐进类型：JS超集+类型擦除（运行时零信息）、结构类型看形状不看名牌、推断优先注解写边界、判别联合窄化；赢在采用摩擦最低+语言服务喂编辑器，DefinitelyTyped补证做生态兼容；仓库语言已是Go（原生移植主线）、v7.1.2 |
| 105 | vuejs/core | 渐进框架：script标签小组件→单文件组件→官方全家桶（router/Pinia/Nuxt）分级采用，赢在第一步摩擦低；响应式依赖追踪（读时登记/写时只通知依赖者/computed懒+缓存）对React显式重渲染；star被迁仓劈成两半，两仓合计约26.6万与React同量级 |
| 106 | sveltejs/svelte（sveltejs/kit 20,959） | 编译时框架：组件构建时编译成直达DOM的细粒度代码，无虚拟DOM diff，运行时只剩薄signals层；Svelte 5 runes（$state/$derived/$effect）把响应式从编译器猜改成显式声明；star是满意度/意向票，生态第三名 |
| 107 | angular/angular | 企业全家桶平台：TypeScript强制+装饰器元数据+依赖注入容器+官方路由/表单/HttpClient/RxJS流，决定全替你做完卖确定性；fork/star约27%四强最高是企业存量票；变更检测从Zone全树检查演进到signals细粒度，与Vue/Svelte收敛；AngularJS断代后靠十年守约+schematics自动迁移赎回信任 |
| 108 | electron/electron | 自带 Chromium+Node 打包成桌面应用：一份 Web 代码三平台像素级一致，主进程碰系统、渲染进程是隔离网页、preload 白名单 IPC 发放系统能力；体积账是每应用一份浏览器（空应用 80–150MB 量级），Tauri 借系统 WebView 小一个数量级且 star 已追到九成 |
| 109 | tauri-apps/tauri | 借系统 WebView（WKWebView/WebView2/WebKitGTK）只带 Rust 二进制：空应用 3–10MB 量级小一个数量级，capabilities 声明式权限逐窗口逐项授权带作用域，Tauri 2 兼移动端；代价是三平台三引擎一致性税+Rust 门槛+生态件薄，fork/star 约 4% 是意向/解脱票 |
| 110 | flutter/flutter | 自带渲染引擎逐像素画控件不查系统控件：像素级一致+动画可控，代价是包体积带引擎、Dart技能只为它学、平台新特性等跟进；三棵树（Widget配置可抛弃/Element长寿持State/RenderObject布局）+约束向下尺寸向上；13,830 open issues是六端维护面的账单 |
| 111 | react/react-native | JS声明界面映射成系统真控件：原生手感/无障碍白拿系统，代价是两端行为不一致+原生模块生态参差；旧架构异步JSON桥是天花板，新架构JSI直接引用+Fabric影子树+TurboModules懒加载拆桥；OTA只换JS bundle是独有红利也是合规边界；Expo工具链成事实默认入口 |
| 112 | godotengine/godot | 一切皆节点：场景=可复用的节点子树（乐高式组合）、信号解耦、资源默认共享 duplicate 才独立、编辑器本身用引擎写、MIT 零抽成规则永不变；fork/star 约23%真实使用+Unity收费风波后的解脱票，19,303 issues 是六平台全栈维护面 |
| 113 | blender/blender | 整家制片厂装进一个软件：建模/绑定/动画/模拟/渲染/合成/剪辑全管线同进程；数据块与对象分离（链接复制共享、单用户断开）、修改器栈非破坏性、Geometry Nodes 程序化生成、bpy 全脚本化；GitHub 只是镜像（issues 为 0）star 严重低估… |
| 114 | mrdoob/three.js | 木偶剧场：Scene/Object3D场景图（变换沿树继承）+Mesh=Geometry形状×Material皮肤+Camera投影（近大远小是除法）+Renderer每帧拍照；纯渲染库非游戏引擎（物理/音频自己拼，真做游戏回Godot）；性能瓶颈常在draw call不在三角形，InstancedMesh同几何合并一次提交… |
| 115 | FFmpeg/FFmpeg | 容器是饭盒、编码是菜谱、流是格子：demux→decode→filter→encode→mux五段流水线，-c copy整盒搬家零损失、转码拆箱重做吃CPU；格式矩阵靠注册表积累二十年兼容性存量；GitHub只是镜像（PR被忽略），star远低于依赖它的yt-dlp（217,962）是地基票 |
| 116 | obsproject/obs-studio | 电视台导播间：源→场景图层合成→编码→多路输出四段流水线，预览/节目分离切台；编码账=分辨率×帧率，硬件编码（NVENC/QSV）卸 CPU，码率装不进上行就丢帧；录 MKV 防崩溃后转 MP4、独立音轨后期可拆、虚拟摄像头给会议软件加导播台；GPL-2.0 免费无水印靠捐赠 |
| 117 | GNOME/gimp | 透明胶片摞暗房：图层栈+蒙版不删像素+非破坏性滤镜是参数单（GEGL 节点图现算，3.0 才做全）；XCF 存整摞胶片、导出是压平快照；GitHub 只是镜像 issues 为 0，star 严重低估（同 Blender/FFmpeg 型）；GPLv3+ 规则不变 |
| 118 | KDE/krita | 画室不是暗房：从零绘画，笔是主角——9+ 笔刷引擎建模真实画材、数位板压感驱动粗细浓淡、防抖低通滤波换跟手、绘画助手吸附透视、逐帧动画+洋葱皮导出靠 FFmpeg；GPL-3.0 基金会规则不变，star 测口碑不测装机 |
| 119 | inkscape/inkscape | 乐谱不是录音：存数学不存像素——贝塞尔路径+变换矩阵，放大任意倍无损；原生格式 SVG 是开放标准（XML 文本、可进 git 可 diff、浏览器原生渲染），Inkscape SVG 与纯 SVG 导出只差编辑器元数据；克隆引用改源处处同步、路径布尔运算、文字转路径是定稿；GPL-2.0 规则不变，star 测路过收藏不测装机 |
| 120 | audacity/audacity | 剪磁带长成剪辑台：clip 是源素材窗口（裁剪可拉回）、4.0 可重叠/分组/ripple、实时效果栈是参数单不烘焙、包络画增益曲线；降噪先学噪声指纹再谱减；OpenVINO AI 插件（人声分离/降噪/Whisper 转写）本地跑但不兼容 4.0 需与 3.7 双装… |
| 121 | LibreOffice/core | 格式是普通话软件是口音：ODF 开放标准（ZIP+XML）不锁文档，Writer/Calc/Impress 六件套+几十年格式兼容矩阵（docx/xlsx/pptx 读写、PDF 导出），复杂 OOXML 排版漂移是兼容天花板；2010 社区预判 Oracle 拿捏提前 fork+基金会接管赢了原版，MPL-2.0 规则不变；无头模式把套件变命令行转换器 |
| 122 | zotero/zotero | 给每个来源建档案袋：translators 适配器一键结构化入库（600+站点）、DOI 去重、批注挂条目保溯源链、CSL 样式一键生成引用（GB/T 7714/BibTeX）；本地 SQLite+storage 文件夹、同步可选（文件存储收费）、导出全开放退出成本低；与 Memos 捕获/Logseq 思考构成流水线三段 |
| 123 | ankitects/anki | 把复习排到快忘的那一刻：主动提取+遗忘曲线调度；SM-2 固定乘数（忘了清零、ease 压地板成 leech）→ FSRS 三数记忆模型（难度/稳定性/可提取率，参数用个人复习史拟合，23.10 内置但至今默认关要手动开）；目标保留率是工作量旋钮；笔记按模板生多卡（正/反/cloze）… |
| 124 | kovidgoyal/calibre | 图书馆管理员兼印刷厂：书库=作者/书名文件夹+metadata.db档案卡（元数据与文件分离、一书多格式）、转换走输入插件→中间表示→输出插件的M+N格式矩阵（EPUB=ZIP+XML格式即协议）、设备驱动抹平Kindle/墨水屏差异、新闻配方把网站订成报纸、虚拟书库=保存的搜索只投影不复制；二十年单人主导两周一版，护城河是格式与设备兼容存量 |
| 125 | laurent22/joplin | Evernote开源平替：离线优先（每台设备本地完整一份SQLite）、同步目标是哑文件柜（Nextcloud/WebDAV/Dropbox/OneDrive/S3/Joplin Cloud任选不绑定）、E2EE可选主密钥被密码包裹同步柜只见密文（密码丢永久解不开）；笔记本+标签+待办传统组织，客户端AGPL免费、Joplin Server个人非商业许可 |
| 126 | siyuan-note/siyuan | 国产块级双链全家桶：块引用是活链接（改源头处处变）、SQL查询嵌入、数据本地.sy JSON（非纯文本，导出Markdown赎回长寿）；本地全功能免费、同步付费分界（自备S3/WebDAV ¥80终身/思源云¥148年）；定位转向人与智能体协作（CLI/JSON接口给agent） |
| 127 | TriliumNext/Trilium | 位置与内容分离：notes存内容、branches存挂载，克隆让一篇笔记同时住在多棵枝上改一处处处变；任意深树无文件夹类型、属性label/relation可继承可查询可脚本、全部数据一个SQLite文件；同步自托管服务器非E2EE、逐笔记加密可选（元数据不加密）；原作者移交社区、AGPL-3.0规则不变，同步协议演进须锁步升级 |
| 128 | anyproto/anytype-ts | 本地优先对象数据库：一切皆对象、类型定义属性、关系成图、查询/看板/日历只是投影；any-sync 加密DAG+CRDT同步（官方网/局域网/自托管/纯本地），12词恢复短语即身份无找回；客户端ASAL许可非真开源（非商业或官方许可网络），协议层MIT |
| 129 | standardnotes/app（server 约490） | 服务器不可信的 E2EE 笔记：Argon2 派生 root key 包裹 items keys、XChaCha20-Poly1305 加密条目，改密码只重包裹不重加密全库；免费层加密同步全开但编辑器只有纯文本，Markdown/文件夹/文件收费，2024 加入 Proton 仍独立计费 |
| 130 | omnivore-app/omnivore | 开源稍后阅读标杆：Readability 正文抽取+高亮同步 Obsidian/Logseq+Newsletter/RSS/PDF 同队列；2024-10 团队被 ElevenLabs 收编、云服务 11 月关停删数据，AGPL 代码留作自托管孤儿（微服务重栈）；开源≠数据在手里，免费无收入模型的产品押长期资产要预付退出成本 |
| 131 | wallabag/wallabag | 2013年出生的长寿样本：Graby正文抽取存自家+标签/批注/归档+真导出（含正文）；托管收费+单机PHP/SQLite自托管双轨活十三年，与Omnivore免费无收入+微服务重栈关停对照——收费点干净+退出通道真走得通+功能收窄才活得久 |
| 132 | sissbruecker/linkding | 自家剪报索引柜：书签=URL卡片+标签+Markdown笔记+未读标记，搜索小语言（词/#标签/!unread），Netscape HTML导入导出不锁、SQLite一文件；存链接与存正文分档（plus镜像带Chromium做HTML快照或丢Internet Archive）；与wallabag分工：它存索引、wallabag存正文… |
| 133 | karakeep-app/karakeep | 带图书管理员的杂物间：链接/笔记/图片/PDF什么都收，保存即流水线（无头Chrome抓取+monolith整页归档+Meilisearch全文/语义/混合搜索+LLM自动打标摘要+OCR+规则引擎），AI可选外挂（OpenAI兼容或本地Ollama，不配就跳过）；真相=SQLite+assets目录、索引是派生可重建，导出JSON/Netscape双档… |
| 134 | ArchiveBox/ArchiveBox | 自家档案馆：同一URL多格式冗余落盘（原始HTML/单文件HTML/截图PNG/PDF/正文TXT/WARC/视频MP4/git克隆）对冲格式死亡，提取器注册表（wget/Chrome/SingleFile/readability/yt-dlp/git）M×N→M+N… |
| 135 | dgtlmoon/changedetection.io | 雇个盯梢的：定时抓页→选择器聚焦一块（CSS/XPath/JSONPath/正则忽略噪声）→diff→条件触发（价格阈值/关键词出现才报）→apprise多渠道通知；抓取分快档HTTP/慢档真Chrome（Browser Steps过登录点按钮）；补货/价格特化抽meta画趋势；AI（LiteLLM接云端或本地Ollama）是降噪外挂非地基… |
| 136 | huginn/huginn | 常驻盯梢员事件图：约70类Agent（抓页/RSS/邮箱/webhook源头→过滤/去重/攒批加工→通知/发帖行动）各自排班、事件异步沿有向图传播、memory是一等公民；on_change只在值变时发事件是降噪核心；2013年MIT真开源，比n8n早六年，star四分之一测画布与集成生态的时代红利 |
| 137 | node-red/node-red | 电工接线板：msg信封（payload+topic）沿wires流动、switch/change/function改形分路、flow是JSON配置即文本凭据分离加密、context三层默认易失；2013年IBM出身、OpenJS基金会+Apache-2.0，单进程无数据库128MB堆可跑，主场是MQTT/串口/局域网协议；编辑器默认无登录是安全反面教材 |
| 138 | activepieces/activepieces | 积木厂：piece 是带类型 TS npm 包（触发器/动作分离、版本化、源码全开、60%社区贡献），同一 piece 自动投影成画布节点与 MCP 工具；flow 版本化、分支循环重试、Approval 人工审批是一等公民… |
| 139 | windmill-labs/windmill | 脚本车间：普通函数（20+语言）类型签名自动生成表单/API/CLI，挂cron即排班，串联成flow、再搭内部app；真相是代码可Git同步走review，与n8n画布优先根本分界；Postgres是唯一有状态件且队列就是数据库表，worker无状态按tag拉活分组隔离，审批步释放worker… |
| 140 | kestra-io/kestra | 调度室排班表：flow 是 YAML 声明数据（id+namespace+tasks，inputs/triggers/errors/retry/quota 全是字段）进 Git 可 diff，任务是插件注册表（2,900+，脚本任意语言在 task runner 跑），YAML/无代码/AI Copilot 三编辑同源、草稿 revision 不惊动已发布版… |
| 141 | apache/airflow | 数据工厂厂长办公室：DAG 是 Python 程序（图是代码跑出来的结果）而非声明数据，data interval 把时间切成可重跑账本页（catchup/backfill 补欠账、任务须幂等分区覆盖、XCom 只传指针）；编排不管计算、重活外包… |
| 142 | PrefectHQ/prefect | 装饰器即编排：@flow/@task 给普通 Python 函数戴工牌，状态账本/重试退避/缓存/调度全登记，图运行时动态长出（对照 Airflow 静态 DAG+区间账本）；deployment 是元数据不含代码、work pool 队列+worker 自家执行、serve() 单进程是小规模正解… |
| 143 | dagster-io/dagster | 资产派编排：声明该有什么数据（@asset 签名即依赖）、物化事件台账+分区回填+资产质检+血统+新鲜度自动化条件，声明式收敛用在数据层；Apache-2.0 核心全开源，Dagster+ 卖目录/托管按物化计费；2026-07 被 Prefect 收购承诺名称许可路线图不变 |
| 144 | temporalio/temporal | 书记员账本：Workflow 确定性决策可重演、Activity 副作用只记账一次，事件历史即状态，worker 崩溃后新 worker 重演历史续跑不重复扣款；持久定时器睡几天不占 worker、Signal 人工审批原生、continue-as-new 截断历史；服务端 MIT 全功能 Cloud 卖托管，代码永远在自家 worker |
| 145 | hatchet-dev/hatchet | 账房叫号机：Postgres 任务行即队列（SKIP LOCKED 领取、状态流转全是行状态），队列+DAG+持久执行一台机器，对标 Celery/BullMQ+broker 拼凑；按 key 并发上限+租户公平轮转+限流保护下游是卖点，run 输入输出日志可查可回放… |
| 146 | celery/celery | 传达室+工人队：任务序列化成消息投 broker（RabbitMQ/Redis），worker 池领单执行、result backend 回执、Beat 定时投递；Canvas 签名拼装（chain/group/chord）是多出的编排层… |
| 147 | rabbitmq/rabbitmq-server | 邮局分拣中心：生产者投 exchange 按 routing key 分发到队列，消费者领信 ack 签收，事件与消费者解耦；消费即删（对照 Kafka 日志可回放）；可靠性三段开关默认全关（publisher confirm/持久化/手动 ack 全开才接近不丢，吞吐明码标价）… |
| 148 | apache/kafka | 全公司共用一本流水账：topic 分册（partition）只追加、key 哈希定分册故分区内有序跨分区无全局序，消费组各持书签（offset）读全量互不干扰、消费不删除可回放重建状态（对照 RabbitMQ 消费即删）；快靠顺序写+页缓存+零拷贝+批量压缩… |
| 149 | nats-io/nats-server | 村口大喇叭+档案室：core 是 subject 分层频道广播（`*`/`>` 通配、queue group 值班轮转、request-reply 带 inbox），不留档 at-most-once 换极低延迟零运维；JetStream 是可选档案室（stream 落盘+consumer 书签 ack 重投+KV），可靠性按需付费不预付… |
| 150 | 阶段综合（101–149 站） | 八个新街区（前端/桌面/创作/笔记/收藏/自动化/编排/队列）收成判断系统升级：账本即真相、收入模型是存活预测器、许可读到目录级、降噪是自动化全部功夫、危险默认开=没有保护；百站小系统路线与备份+报警第一优先级不变， |
| 151 | redis/redis | 瑞士军刀柜台：把数据结构搬进内存（string计数/hash对象/list队列/set去重/zset排行榜），很多数据库难题其实是数据结构题；单线程执行天然原子、慢命令堵所有人；RDB快照+AOF日志两笔持久化账、maxmemory淘汰策略必须显式选；里面东西默认可丢、丢不起别只放它… |
| 152 | postgres/postgres（官方镜像仓；第43站合拆后单拆深挖） | 档案馆+管理员：MVCC 改数据写新版本不擦旧字（读者写者互不阻塞，死版本靠 vacuum 回收、长事务拖住回收致 bloat）；WAL 先记流水账再改档案（崩溃重放恢复、流复制/PITR 同源）；规划器+索引全家桶（B-tree/GIN/GiST/BRIN）递单子他选路；类型约束挡门口、扩展长器官（PostGIS/pgvector/pg_trgm）… |
| 153 | mysql/mysql-server | 前台收银+可换仓库：SQL层与可插拔存储引擎两层拼装，认真数据全用InnoDB（选MySQL即选InnoDB）；聚簇索引表即主键B+树（行按主键物理排序、二级索引存主键要回表、主键选型是物理设计）；undo链MVCC默认RR；双账本redo管崩溃binlog管复制/PITR、两阶段提交对齐、双1才真持久；GTID复制默认异步有延迟账… |
| 154 | mongodb/mongo | 档案袋 vs 表格：BSON嵌套文档一袋拎走不用JOIN，代价是嵌入冗余改五处+schema漂移静默漏数；建模核心是嵌入vs引用（一起读才嵌入、无界数组撞16MB）；聚合管道库内加工、$lookup频繁=建模选错派；副本集oplog只追加账本、writeConcern把一致性明码标价（w:1可能丢已确认写）；分片是最后手段shard key选错热点… |
| 155 | elastic/elasticsearch | 图书馆目录卡柜台：倒排索引（词→文档）+BM25相关性排序，副本可重抄、真相在书库（数据库），ES不当唯一真相源；Lucene段不可变、refresh近实时、删除墓碑merge真删；分片hash路由建时定死、scatter-gather打分合并；text分词搜/keyword过滤聚合双写、中文须分词器、mapping建错只能reindex… |
| 156 | meilisearch/meilisearch | 便利店店员：话没说完说错字都递货——末词前缀边打边搜+typo容忍按词长分档（<5零容忍/5-8一个/≥9两个）；bucket sort七规则逐层分桶（words>typo>proximity>attributeRank>sort>wordPosition>exactness）拒绝BM25单分数、排名可解释… |
| 157 | typesense/typesense | 把货架背进脑子的店员：索引全量常驻RAM（可搜字段2-3倍体积内存账、至少2vCPU、swap即报警）、磁盘留原始副本重启重建；schema先行写入即校验（与Meilisearch无schema根本分界）；typo容忍带阈值闸门（精确无果才容错、4字符起1个7字符起2个）；Raft集群在开源版（3节点容1挂）但不分片全副本、集群买可用性不买容量… |
| 158 | qdrant/qdrant | 按意思找邻居的档案馆：point=向量+payload档案袋，embedding坐标相近即意思相近；招牌filterable HNSW把payload过滤编进走图（先取top-k再过滤会在严过滤下召回塌陷）；量化粗排+原向量rescore（scalar int8 4x/binary 32x，同llama.cpp零件）… |
| 159 | milvus-io/milvus | 集装箱码头：存算分离状态外置（真相只住对象存储+etcd、节点无状态可替换）、Proxy/Streaming/Data/Query 分工独立扩容、Woodpecker WAL 进对象存储甩掉 Pulsar/Kafka；segment 生命周期 growing→flush封箱建索引→compaction合并（同Lucene段）… |
| 160 | chroma-core/chroma | 向量库里的 SQLite：PersistentClient 一个文件夹即库、跑在应用进程里零常驻，add 原文自动 embedding（默认 all-MiniLM-L6-v2 384维本地模型、中文语料须建库即换多语言模型）；embedding 函数是 collection 契约随数据持久化（防入库/查询模型漂移）、维度首写锁定换模型全量重算… |
| 161 | pgvector/pgvector | 给档案馆加一列坐标：扩展不是产品，`CREATE EXTENSION vector` 向量与业务数据同表（JOIN/事务/备份/权限现成、免双写对账）；维度写进列类型、距离是运算符（<-> L2/<=> 余弦/<#> 负内积）；默认精确 NN 完美召回、HNSW/IVFFlat 可选拿召回换速度… |
| 162 | lancedb/lancedb | 格式即数据库的活页档案册：自研列式格式 Lance（开放格式与数据库分家、锁定在格式不在产品），表=fragment 文件+版本 manifest，追加只加新页、加特征列不重写、版本可 checkout 时间旅行，本地/对象存储同一套读法；向量+全文 BM25+SQL 过滤同表混合检索，多模态原始文件（图/音/视频）与 embedding 同表版本化… |
| 163 | ClickHouse/ClickHouse | 按科目装订的账本：列存只读需要的列+同类型相邻高压缩+向量化批量聚合，亿行报表秒级，代价是点查/小更新/事务反面（OLAP 与 OLTP 是装订法之争不是快慢）；MergeTree 写入落不可变 part 后台合并、表引擎即语义（Replacing 去重/Summing 预聚合/TTL 整块过期）… |
| 164 | duckdb/duckdb | 分析版的 SQLite：嵌入式零常驻+列存只读需要的列+向量化2048一批+zone map跳块，`FROM 文件.csv/parquet` 直查不导入，文件即表；与 SQLite 分界在问法（点查点改 vs 扫全表算总账）、与 ClickHouse 同零件不同体型（单机进程 vs 集群服务）；单写者/进程内全信任/点更新反面，真相源留开放格式它当计算器 |
| 165 | pola-rs/polars | 先交施工图再动手：表达式是计划碎片、LazyFrame 攒全图 collect 时优化器投影/谓词下推+公共子表达式消除、多核并行；列存 Arrow 与 DuckDB 零拷贝接力，严格 schema+null 真空值+无索引删掉 pandas 对齐惊喜；streaming 分块+spill 落盘处理大于内存，SQL 与表达式同引擎… |
| 166 | pandas-dev/pandas | 带门牌号的账本：行列皆标签、运算按 index 对齐缺失填 NaN（金融时间序列出身），groupby 三段式与 resample/rolling 时间主场；生态母语是护城河（sklearn 接口/教程/AI 代码默认），fork 率 41% 分析格最高… |
| 167 | numpy/numpy | 军营方阵：一块连续同类型内存+shape/strides/dtype 三件套定读法，转置切片只改读法不搬数据（视图别名），广播尾部对齐自动铺满，ufunc 整队操练+BLAS 借力；互操作协议（__array__/buffer）零拷贝是护城河，star 测直接 import 的人测不出被依赖的装机量… |
| 168 | scikit-learn/scikit-learn | 驾校统一教练车：所有算法同一副面孔 fit/predict/score，换算法只换一行，梯度提升三兄弟主动兼容其 API（接口定义者收编生态）；Pipeline 把防数据泄漏从纪律变结构（预处理只在训练折 fit）；评估纪律工具化（split 留考场/CV 轮流考/GridSearch 用 CV 选超参/多数类基线及格线）… |
| 169 | dmlc/xgboost | 接力纠错队：浅树串行补残差、eta 缩步，二阶目标函数（梯度+Hessian，叶子权重 -G/(H+λ) 牛顿步）把正则写进分裂增益（γ 门票/λ 刹车），稀疏感知分裂给缺失值学默认方向，hist 分箱找分裂速度精度可调；C++ 核心+GPU/分布式+sklearn 兼容 API 插进教练车体系，模型存 JSON/UBJSON… |
| 170 | lightgbm-org/LightGBM | 只给最疼处下针：leaf-wise 叶子优先生长（每步只分增益最大叶子，同叶子数误差降更快、小数据更易过拟合，num_leaves/min_data_in_leaf 是缰绳）+直方图分箱极致（255箱 uint8、父减子少扫一遍）+GOSS 单边梯度采样（大梯度全留、小梯度采样放大补偿）+EFB 互斥特征捆绑（one-hot 不展开）+类别特征原生划分… |
| 171 | catboost/catboost | 不许看自己答案的考生：有序目标统计（排列中只用前面同类行标签编码+先验平滑，唯一类别退回先验）+类别组合自动交叉+有序提升（残差来自没见过该行的支持模型，防 prediction shift）把防泄漏做进算法；对称树同层同分裂（深度6=6个是非题64叶、位索引查表预测极快、结构即正则）… |
| 172 | jupyter/notebook | 实验室草稿纸+不下班实验员：cell 递纸条、kernel 常驻记变量、Markdown 批注与计算同页，探索摩擦消失；代价是隐藏状态（改定义没重跑/乱序执行/删 cell 变量还在，输出 stale 重启就崩，执行序号乱序是诚实信号）；前端↔ZeroMQ 协议↔各语言 kernel 三件套 M×N→M+N（VS Code 能跑 .ipynb 靠它）… |
| 173 | marimo-team/marimo | 自动重算的电子表格：AST 静态分析 defs/refs 拼依赖 DAG，改一格下游拓扑序自动重跑、无关格不动，隐藏状态被结构消灭（删定义变量真消失）；代价纪律换自由（一变量一格定义/变异不追踪须不可变/贵计算 lazy 防连锁）… |
| 174 | streamlit/streamlit | 每次互动整页重念的主持人：整个 Python 脚本从上到下就是页面，拖滑杆=整脚本重跑按序重绘，无路由无回调无前后端状态同步，控件即变量（x=st.slider 一行 UI+取值）；代价全有全无重跑——贵活靠 cache_data/cache_resource 钉住跨重跑、状态靠 session_state 赎回（每会话一份内存随用户涨）… |
| 175 | gradio-app/gradio | 给函数装投币口和出货口的试吃台：Interface(fn,inputs,outputs) 三行把模型函数变可点网页，组件即类型契约（Slider 夹取/Image 解码/Audio 采样在组件层收口），examples 现成试吃降第一次摩擦… |
| 176 | plotly/dash | 接线图明确的配电盘：组件树序列化 JSON 前端 React 渲染，@callback 三角色 Input 触发/Output 落点/State 只读不触发，只跑受影响回调局部更新不整页重跑（与 Streamlit 全有全无分界）；Output 可链式成回调 DAG、重复 Output 禁止一落点一写者；无状态后端状态随请求往返天然横向扩，企业仪表盘主场… |
| 177 | plotly/plotly.py | 图纸与施工队：figure 是 JSON 图纸（data traces+layout+frames），plotly.js 在浏览器施工，缩放悬停框选全前端零服务器；Python 只是图纸编辑器，同一图纸 R/Julia/Dash 都能画；express 一行声明生成图纸、graph_objects 逐属性精修不打架… |
| 178 | apache/echarts | 点菜式装修队：option 配置单声明全部（标题/轴/图例/series/tooltip/dataZoom/visualMap 皆声明项），setOption 合并更新（同 id 就地改、删组件须 notMerge）、dataset+encode 引用列名解耦数据与样式、click 事件回流图成操作面、Canvas+zrender 渐进渲染扛十万点… |
| 179 | matplotlib/matplotlib | 画家与画布：Artist 树 Figure>Axes>Line/Text 一切可见物皆节点，坐标变换链数据→归一化→像素（y翻转，对数/双轴/极坐标换变换不换数据），后端分离同树出 PNG(Agg无头)/SVG/PDF/交互窗口；pyplot 状态机隐式当前图是 MATLAB 遗风，探索快脚本串图，生产用 OO 接口 fig,ax 显式拿… |
| 180 | vega/altair | 填表点菜 vs 进厨房炒菜：声明数据+mark+encoding（字段→x/y/颜色/大小通道映射，类型 Q/N/O/T 决定比例尺），轴/图例/比例尺语法自动推导；Python 只生成 Vega-Lite JSON 规格、浏览器 Vega 运行时施工，抽象层级高于 Plotly 图纸（写映射不写点）… |
| 181 | bokeh/bokeh | 提线木偶 vs 寄图纸：Python 模型树与浏览器 BokehJS 双生同步、只发 diff patch，ColumnDataSource 按列存数据 glyph 只引用列名（改源处处变、列长契约入口拒绝），stream 只追加新行+rollover 截断做流式实时图，共享 source/range 即联动框选缩放… |
| 182 | mwaskom/seaborn | 给画家配的统计顾问：套在 matplotlib 上的统计外衣，传整洁数据表+列名（x/y/hue 语义映射自动图例），顾问先做统计再落笔——bar/line 默认均值+95%CI 不确定性一等公民，hist/kde/ecdf/box/violin 看分布形状揭穿均值相同分布迥异，FacetGrid 分面同尺度并排，pairplot 探索摸脾气… |
| 183 | scipy/scipy | 工程兵工具箱：NumPy 给数组、SciPy 给算法——optimize 优化拟合、integrate 自适应积分带误差估计、sparse CSR 只存非零是规模开关、stats 分布与检验字典、signal/ndimage/spatial 长尾工具格… |
| 184 | sympy/sympy | 代数老师：给式子还式子精确到底——表达式不可变树构造即化简、有理数无浮点误差、假设系统是语义开关（positive决定sqrt(x²)能否化x）、solve/dsolve/integrate/limit招牌、lambdify编译到数值层接力；fork率39%存量真改，6,096 issues是数学长尾无底洞，BSD干净… |
| 185 | networkx/networkx | 关系地图册：表格记属性它记关系——邻接字典套字典+节点边属性、路径家族（BFS最少跳/Dijkstra最便宜/A*抄近道）、连通分量找孤岛/桥与割点找单点、中心性与PageRank测重要性；fork率21.5%存量真嵌，纯Python顺手换规模天花板（百万边换igraph C核心），许可NOASSERTION实际BSD-3… |
| 186 | statsmodels/statsmodels | 法庭质证 vs 算命先生：sklearn 只管预测准，statsmodels 每个变量上庭作证——系数/标准误/t/p/置信区间全套+残差体检（正态/异方差/自相关DW/共线性VIF），summary 大表即判决书；公式接口 patsy 声明模型、时间序列 ARIMA/状态空间是主场、稳健标准误防假显著；fork率31.7%存量真改，BSD-3 干净… |
| 187 | meta/prophet | 拆账本的老会计：y=趋势（分段线性+自动变点稀疏先验）+季节（傅里叶年/周/日）+节假日（人工清单）加性分解，每本账单独画图可指认错在哪；ds/y 两列喂入、缺失异常容错、不用平稳化，卖点是专家判断打包成默认参数而非精度冠军；区间随 horizon 变宽… |
| 188 | sktime/sktime | 给时间序列穿 sklearn 制服：forecaster.fit(y,fh)/predict(fh) 统一接口（fh 步长写进签名、概率区间一等公民）、归约把时序翻译成表格回归借道任何 sklearn 回归器、管线去季节/差分只在训练段 fit 防泄漏、expanding/sliding 滚动切分替代随机 KFold… |
| 189 | unit8co/darts | 一个教练带一支队：全局模型多序列共训学共性（新序列冷启动借队友经验），与 Prophet/ARIMA 本地模型一本账一个会计根本分界；TimeSeries 自有数据结构、past/future covariates 分开写进签名防泄漏、概率预测=采样路径算分位数、historical_forecasts 滚动回测+残差异常检测打包… |
| 190 | Nixtla/statsforecast | 流水线上的老会计军团：经典模型群（AutoARIMA/AutoETS/AutoCES/Theta）numba 编译批量快跑，长表 unique_id/ds/y 一次喂百万条序列、本地模型互不通气；基线模型（Naive/SeasonalNaive）一等公民同表陈列、间歇需求 Croston 专柜、多季节 MSTL、概率区间+滚动CV+分布式兼容全是生产零件… |
| 191 | Nixtla/mlforecast | 翻译官+外包打手：自己不预测，把时序翻译成表格（lags/rolling/date features/外生变量声明式特征工程，numba加速是招牌）请任何 sklearn 兼容模型（LightGBM/XGBoost）共训全局模型，递归滚动预测、共形区间、长表 unique_id/ds/y 与 StatsForecast 同契约可拼装，Spark/Dask/R… |
| 192 | Nixtla/neuralforecast | 深度模型专柜：三十多个神经模型（NBEATS/NHITS/TFT/PatchTST/DLinear/TimeLLM）同一副 sklearn 面孔 fit/predict，卖点是把论文模型做成能用零件（修难用/算力贵/打不过统计方法三件事）… |
| 193 | awslabs/gluonts | 概率预测祖师爷：网络输出分布参数（高斯/负二项/Student-t）而非点值，负对数似然训练，采样几百条路径数出任意分位数——决策方按代价选分位（缺货贵按90分位备货）；DeepAR/MQ-CNN 血统、全局共训+协变量源头、CRPS/pinball/覆盖率概率评估… |
| 194 | amazon-science/chronos-forecasting | 读过一图书馆账本的老会计：尺度归一化+量化成token把时序翻译成语言建模，T5/Transformer在上百万条序列上预训练，零样本给context直接出概率预测（分位数/采样路径），省掉逐条训练… |
| 195 | google-research/timesfm | 把账本切段落读：32点切一个patch压成token，decoder-only在上亿时间点预训练，零样本给context续写下一段+分位数头；2.5更小(200M)context16k、3.0原生多变量+协变量三基准自称第一；时序格star断层第一测GPT叙事+Google光环不测存量，fork率10%装来跑多… |
| 196 | SalesforceAIResearch/uni2ts | 会看全科病历的通用医生：any-variate 把任意多变量摊平 patch token 跨变量对照、多 patch 尺寸跨频率、掩码编码器+混合分布头出概率预测，LOTSA 270亿观测预训练零样本，三代 Moirai→MoE→2.0；star 测研究仓库分发面不测模型，真资产是 LOTSA 语料+GIFT-Eval 考场… |
| 197 | time-series-foundation-models/lag-llama | 开山祖师：lag特征当token（对照卡递上周同刻/去年同日）+日历特征推断频率+中位数/IQR稳健缩放+Student-t分布头自回归采样，2.45M参数27数据集预训练，零样本弱微调强是真实定位；star测研究仓库分发面不测历史地位，2025-06后停更 |
| 198 | thuml/Timer-XL | 把下一词预测推广到多变量：所有变量 patch 摊平、multivariate next token prediction 统一单变量/多变量/协变量任务，TimeAttention 因果掩码同做 intra+inter 依赖、位置嵌入编码时间因果+变量等价，84M 参数 260B 时间点预训练 context 2880 零样本点预测… |
| 199 | thuml/Sundial | 不背单词直接学语感：不量化（别于Chronos切箱成词）、不假设分布族（别于GluonTS参数头），Transformer读历史patch给条件表示，TimeFlow Loss用flow-matching小网络把噪声搬运成未来样本，任意统计量从样本数… |
| 200 | 二百站综合（SYNTHESIS-200） | 151–199 数据大楼八层收成选型定版：形状匹配是第一性原理（数据形状×问题形状对不上只安静给错答案）、静默错数是数据层主风险校验层标配、派生与真相分离每层重演、接口定义者收编生态、许可分化到权重级、诚实边界是设计诚意；数据库/搜索/向量/分析/时序五格爬梯定版，百行级标准库+SQLite+基线完胜 |
| 201 | tensorflow/tensorflow | 先画产线图纸的工厂：TF1静态图（节点算子边张量）换图优化/跨设备/序列化搬运，TF2 eager默认补实验台手感、tf.function追踪成图拿回产线收益，探索eager上线成图双模式同体… |
| 202 | keras-team/keras | 同一张菜单换后厨不换菜谱：Sequential/Functional/子类化三档渐进、compile+fit 把训练循环外包（优化器/损失/回调/数据管道打包），Keras 3 多后端解耦（同一模型代码 KERAS_BACKEND 换 JAX/TensorFlow/PyTorch、OpenVINO 只推理），.keras 配置+权重跨后端搬运… |
| 203 | jax-ml/jax | 给函数装四把可组合机床刀头：grad 求导/vmap 批量/jit 追踪编译 XLA 到 GPU·TPU/shard 分片，变换对象是函数不是数据（jit(grad(vmap(f))) 一行批量梯度编译）；纯函数纪律是入场券（无副作用/数组不可变 at[].set/副作用追踪期只跑一次），随机数无全局状态显式 PRNG key 分裂可复现从纪律变结构… |
| 204 | google/flax | 机床旁的家具零件库，状态管理是本体层是配件：Linen（2020函数式）模块是无状态图纸、参数与BatchNorm统计全进外部pytree账本，init建账apply拿账算、mutable集合显式声明返回新账本，零隐藏状态贴合JAX纯函数，代价样板与rng分发… |
| 205 | patrick-kidger/equinox | 家具本身就是账本：eqx.Module 只把类注册成 pytree，模型即数据树（浮点叶子=参数/静态叶子=常数）直接穿 jit/grad/vmap 边界，不分账靠过滤（filter_grad/filter_jit 只对浮点叶子变换）… |
| 206 | google-deepmind/optax | 梯度加工流水线：优化器拆成 GradientTransformation 工位（init建账/update纯函数），chain 自拼产线（clip限幅→scale_by_adam自适应→add_decayed_weights衰减→scale(-lr)），adam/adamw 只是预拼产线… |
| 207 | Farama-Foundation/Gymnasium | 游乐场统一检票口：不造设施定规矩，reset(seed)开局、step(action)返回五元组(obs,reward,terminated,truncated,info)，observation/action space 是尺寸牌，算法库全对这套API写（接口定义者收编生态）… |
| 208 | DLR-RM/stable-baselines3 | 同一张点菜方式的算法食堂：PPO/DQN/SAC/TD3/A2C 全统一接口 learn/predict/save/load，换算法只换类名（sklearn 统一接口在 RL 格重演），policy 与算法正交… |
| 209 | vwxyzjn/cleanrl | 摊开的实验台：每算法一个文件全细节（参数/环境/网络/循环/日志），反抽象主张——RL实现细节对结果不亚于算法本身，藏进抽象层无法复现；PPO 37个细节逐条标出处，变体分文件不分配置；与SB3分工：产品基线用货架、学原理复现论文用实验台，MIT |
| 210 | ray-project/ray | 包工头三派活：Task临时工（无状态函数+future提货单）/Actor常驻师傅（有状态worker住权重与环境）/Object仓库单号（不可变大对象共享内存传引用不传货），五库Data/Train/Tune/RLlib/Serve是原语预拼装… |
| 211 | dask/dask | 中央厨房派单系统：不换菜谱换组织——大表切 partition（每份一个 pandas DataFrame 住 worker 内存）、操作先攒惰性任务图 compute 才派单执行、persist 留集群内存复用… |
| 212 | apache/spark | 带家谱的流水线工厂：partition 分散 executor 内存、transformation 惰性只记 lineage、action 才开工，容错靠按家谱重算不靠副本（派生数据不备份记清来历可重生）；shuffle 全厂搬运最贵，reduceByKey 先本地合并再搬、groupByKey 全搬是反模式… |
| 213 | apache/flink | 河流水位站+分段结算账房：数据无界边流边算，按事件时间不按到达时间切窗；水位线=已见最大事件时间−允许迟到，越过窗口终点才结算，宽限内迟到计入、太晚进侧输出不改已发结果（与Healthchecks grace同思想）… |
| 214 | dbt-labs/dbt | 给 SQL 装软件工程流水线：每段 SELECT 一个 model 文件，ref() 声明依赖自动拼 DAG 拓扑建表，只编译 SQL 交数仓执行不搬数据（ELT 的 T）；materialization view新鲜/table快照/incremental只算新数据/ephemeral内联，改配置换物化即成本策略… |
| 214 | great-expectations/great_expectations | 给数据写的单元测试+质检报告墙：Expectation 声明式断言打包成 Suite 进 git、Checkpoint 校验触发报警/阻断、mostly 容忍比例（坏行比例在预算内即过）、失败定位坏行样本、Data Docs 自动报告、profiling 自动起草期望；定义"数据质量"语言的格子票，fork率15.8%，Apache-2.0 本体不阉割 |
| 215 | unionai-oss/pandera | 给 DataFrame 发身份证的门卫：schema 写死列名/类型/范围/可空，validate 过门查验，对象式与类式(DataFrameModel)双 API，@check_input/output 契约贴函数边界，lazy 一次报全 failure_cases，coerce 入口转换（须留痕防掩盖漂移），pandas/Polars/PySpark 多… |
| 216 | pydantic/pydantic | 把入职表变成门卫：类型注解即契约，边界校验外来数据（API/配置/CSV行/LLM输出），lax强制转换默认开、strict可选，错误一次全报定位字段，契约导出JSON Schema一份声明三处用（校验/API文档/LLM填表）；V2 Rust核心重写快一个量级、V1混代考古… |
| 217 | fastapi/fastapi | 带自动菜单的后厨窗口：函数签名注解即契约，一份声明三处用——进门按签名验货（422定位字段）、Depends依赖注入备料、OpenAPI文档自动生成永不漂移；地基Starlette(ASGI异步)+pydantic(校验)自己只做胶水层，只做API不做全栈（无ORM/admin/模板）… |
| 218 | django/django | 整套连锁餐厅加盟包：模型声明一份多处用（建表/校验/admin表单/迁移账本进git可重放）、admin注册一行自动生成增删改查后台是招牌、安全件默认开（CSRF/XSS转义/ORM参数化/auth）、MTV+中间件洋葱顺序即语义；fork率38%存量地基、基金会+LTS五年补丁治理正面样本，BSD-3 |
| 219 | pallets/flask | 只给灶台水槽的出租厨房：核心只管路由/request-response/Jinja模板，ORM/鉴权/表单全靠扩展自选自装——自由代价是每项目结构不同+扩展维护账；上下文代理request/g全局导入按请求隔离（便利与隐式依赖一枚硬币）、session签名cookie明文可读防篡改不保密、WSGI同步一请求一worker… |
| 220 | expressjs/express | 传送带工位：请求沿注册顺序过中间件链，next()放行/短路回话/next(err)跳正常工位直达四参数错误中间件（靠参数个数嗅探，少写一个静默失效）；Router按前缀挂载剥前缀分拣；unopinionated无ORM/校验/鉴权安全件全自装漏装不报错；Express 5修async错误自动进错误中间件十年坑、通配符写法变… |
| 221 | nestjs/nest | 给传送带盖厂房：跑在Express/Fastify/node:http适配器上不换引擎换组织——模块车间+exports门口封装容器执法、DI中央配料可替换、装饰器工牌声明式建图、生命周期工位钉死（Guard鉴权→Interceptor→Pipe校验剥字段→Handler→Filter统一异常）… |
| 222 | laravel/laravel | 拎包入住精装公寓：骨架仓挂star本体在framework仓（拆仓错位票），容器总台+Facade快捷电话（静态门面代理实例，依赖藏门面后）、Eloquent ActiveRecord+$fillable白名单默认全关挡批量赋值、中间件洋葱/Blade转义安全件默认开、Artisan生成器消灭文件放哪的决定… |
| 223 | rails/rails | 铁轨已铺好的铁路：约定优于配置源头（resources一行展开六条REST路由、模型名推表名、scaffold一条命令生成整套骨架）、ActiveRecord校验+回调流水线、强参数permit白名单挡批量赋值、迁移账本进git幂等重放、Hotwire服务端渲染反SPA默认… |
| 224 | spring-projects/spring-boot | 精装样板间：starter采购清单一行拖进整套版本对齐的jar、自动配置管家查账配家具（@ConditionalOnClass有才配+@ConditionalOnMissingBean你定义就退让，退让规则是本体）、DI容器中央配料构造器注入缺依赖启动即报错、内嵌Tomcat翻转部署java -jar单文件、Actuator仪表盘生产可观测默认件… |
| 225 | gin-gonic/gin | 只管分拣与传送带的快递站：radix树路由零分配匹配（静态段优先:param、*wildcard兜底、冲突注册期panic）、中间件与handler同型链Next/Abort洋葱、binding结构体tag校验、Default自带Logger+Recovery panic转500… |
| 226 | actix/actix-web | 每条产线自带一套模具的工厂：HttpServer传factory闭包每worker造一份App（thread-per-core单线程运行时不偷活），factory内状态per-worker、共享须web::Data(Arc)克隆句柄… |
| 227 | tokio-rs/axum | 只做分拣台、传送带外包 Tower 的车间：本体刻意做小（无自有中间件/运行时/宏），Router 本身是 Tower Service 可套进任何 Tower 栈… |
| 228 | graphql/graphql-spec | 自助点菜菜单：schema类型化菜单+客户端选择集定响应形状（一次请求任意嵌套、over/under-fetching双消）、resolver逐字段分工、data与errors并存部分成功+非空冒泡、内省自带说明书、无版本靠弃用演进… |
| 229 | grpc/grpc | 签了合同的对讲机：.proto合同声明service/message、protoc生成各语言stub、线上只传字段编号的二进制编码；字段号即演进机制（改名免费/加字段老端跳过/删字段reserved占号）；HTTP/2底座四种调用（unary/双向流式）浏览器原生不支持需gRPC-Web代理… |
| 230 | protocolbuffers/protobuf | 行李牌编号系统：.proto 对照表登记字段名↔编号，线上只贴编号 tag 不传名字——varint/zigzag/length-delimited 三件套、wire type 让老读者跳过未知字段向前兼容白送… |
| 231 | socketio/socket.io | 带前台总机的对讲系统：Engine.IO管连接（握手sid/心跳/长轮询降级再升级WebSocket），Socket.IO管语义（命名事件42前缀包/ack回执/命名空间复用/房间广播招牌）；不是WebSocket实现协议不互通客户端必须用它的库；重连退避+断线缓冲但不保证送达（尽力而为+知道没收到，非消息队列账本）… |
| 232 | livekit/livekit | 电视转播站：SFU选择性转发不解码只搬包，发布者simulcast三档上传恒定、按订阅者带宽逐人挑档、dynacast停发无人档；房间/参与者/轨道+JWT限时门票（secret只在后端）；Pion WebRTC底座，公网UDP+TURN+TLS部署门槛与只绑回环纪律正面冲突… |
| 233 | jitsi/jitsi-meet | 拎包入住的会议室：Web+Prosody信令+Jicofo主持+JVB桥(SFU,UDP10000)四件套，Jibri录制/Jigasi电话可选；两人P2P直连三人上桥、lastN只转发最近说话者、simulcast三档挑档；默认桥见明文E2EE单独开关且录制失效、房间名即门牌须开认证+大厅… |
| 234 | minio/minio | 自助仓储格子间：桶+key平坦命名（前缀冒充文件夹）、整件换不原地改、ETag对账、预签名URL限时取件、纠删码分片丢M份可重建、版本化+对象锁防误删；S3 API是这格普通话（restic/rclone/思源同步全对它写）所以单二进制曾是自托管S3默认答案… |
| 235 | seaweedfs/seaweedfs | 大仓库货架编号：小文件打包进大 volume 追加写+内存索引约16B/blob、读任意文件O(1)一次寻道，master只登记volume不在读路径，filer目录卡片柜（路径→fid，元数据可插拔库）上架S3/POSIX/WebDAV/HDFS多门面… |
| 236 | deuxfleurs-org/garage | 三地联保小仓库联盟：对象切块哈希前8bit定256分区、layout显式两步（assign暂存→apply生效）规划分区到节点、无总台任何节点接请求；只做完整副本不做纠删码（RF=3跨zone，可用容量≈最小zone）、无Raft/Paxos靠CRDT元数据+quorum写后读、块内容寻址去重、meta（LMDB）与data分家meta丢了块成无名哈希… |
| 237 | ceph/ceph | 不用总台的全国仓储网：RADOS对象层打底，对象哈希进PG、CRUSH算法算位置（客户端拿地图自己算、无元数据总台单点），MON议会只管地图不经手数据；RGW(S3)/RBD(块)/CephFS(文件)三门面同一地基投影；自愈backfill+scrub对账、副本/EC按池选（3x vs 1.5x开销）… |
| 238 | ipfs/kubo | 全球失物招领处只认指纹不认地址：文件切块成Merkle DAG、CID内容寻址验真，DHT/IPNI登记provider、Bitswap/HTTP取块，pin只是单节点不删、IPNS/DNSLink可变招牌指不可变快照，gateway是代取窗口… |
| 239 | borgbackup/borg | 把仓库建在别人地下室但钥匙与删除权分开的档案馆：CDC分块去重（Buzhash/fastcdc，插入错位后切口重对齐、跨机跨备份共用块池）与restic同源，差异在仓库形状——Borg是目录+SSH服务端（无S3后端，云目标要垫挂载层），招牌append-only模式让被备端只能加新档案删不掉历史（防勒索现成，restic要靠后端版本化/对象锁补）… |
| 240 | kopia/kopia | 带物业管家和住户门禁的自助仓储：内容寻址去重+客户端加密与restic/Borg同源，差异在组织层——策略（保留/压缩/排班/钩子）按global→host→user→目录四层继承住在仓库里不住cron脚本，仓库服务器模式代理后端凭据、每人只见自己快照（ACL只控manifest、内容凭CID可读官方明示），维护quick/full自动打扫延迟回收，GUI一… |
| 241 | duplicati/duplicati | 搬家公司全套服务：固定大小切块（默认100KB，非CDC，中间插入全错位）哈希去重、块打包压缩加密成50MB远程卷，dblock装数据/dindex加速重建/dlist版本清单三件套，后端哑存储清单最长（S3/B2/网盘/WebDAV/OSS/COS）… |
| 242 | velero-io/velero | 搬家调度分两路：API对象清单（Deployment/Secret/CRD/PVC等）过滤序列化进集群外对象存储桶（不读etcd、集群全丢靠桶活），PV卷字节不在清单里另走三路——CSI快照（快但绑存储系统/区域/账号，桶里只有引用）、FSB文件系统备份（node-agent读挂载卷用Kopia去重进桶，可移植无快照一致性）、快照+data-mover（一致… |
| 243 | longhorn/longhorn | 每块硬盘配专属抄写员写三份才算写完：每卷一个 engine 进程（跑在 Pod 节点、V1 经 iSCSI 呈现块设备）同步写全部健康副本才 ACK，engine 节点死了在别处重起接副本；副本默认3份强制分散不同节点、是本地稀疏文件、无纠删码可用容量=原始盘÷3… |
| 244 | rook/rook | 给全国仓储网派物业总管自己不搬货：Rook 不存字节，是 K8s operator——CephCluster 工单调谐出 MON议会/OSD一盘一个/MGR，CephBlockPool/CephFilesystem/CephObjectStore 三工单同 RADOS 地基出 RBD块/CephFS共享文件/RGW S3，ceph-csi 取货窗口把 PVC… |
| 245 | argoproj/argo-cd | 图纸钉墙巡检员照摆：Git 仓库是期望状态唯一真相，controller 住集群里持续比对 desired vs live 差分收敛（缺的建/变了改/删了 prune），手工改现场被 self-heal 扳回、回滚=revert 旧 commit 无特殊通道、审计是 Git 历史副产品… |
| 246 | fluxcd/flux2 | 没有前台的后厨流水线：GitOps Toolkit一组单职责控制器（source采购打包artifact带revision/kustomize施工server-side apply+prune清孤儿+drift扳回/helm真release失败重试回滚/notification传话+Receiver收webhook/image盯价提交回Git），工单全是CR… |
| 247 | helm/helm | 宜家家具包+组装说明书：chart=templates+values默认参数+Chart.yaml（包版本与appVersion分开），release=装进集群的版本化实例（revision账本存Secret、回滚是新revision历史只追加），同chart不同values装dev/prod，依赖子chart values命名空间隔离、OCI regist… |
| 248 | istio/istio | 给每栋楼配传达室再进化成小区物业：横切关注点（mTLS身份/授权/重试熔断/金丝雀/遥测）从应用下沉代理层；sidecar模式每Pod一个Envoy成本乘Pod数、升级滚动所有应用，ambient模式每节点ztunnel（Rust）管L4 mTLS身份、waypoint（Envoy）按需管L7、入网打标签不重启——亲手降级自己教了行业十年的招牌模式… |
| 248 | prometheus/prometheus | 监护仪主机内脏：scrape定时抄表up白送、TSDB head内存+WAL防丢+2小时不可变block+后台compaction+retention整册扔（与Kafka segment/ClickHouse part同零件）、staleness过期不续命、recording rule预计算换查询、判定与Alertmanager通知分离、HA双跑重复换简单、… |
| 249 | linkerd/linkerd2 | 只做安检与记账的极简传达室：每Pod一个Rust微代理（native sidecar默认）+极小控制面，无自有网关无插件API配置面刻意窄；mTLS入网默认全开+工作负载身份（2.19起ML-KEM后量子密钥交换）、EWMA延迟感知负载均衡、opaque ports跳协议探测防服务端先说话协议卡死、指标/tap白送、多集群与VM入网… |
| 250 | cilium/cilium | 把门卫和分拣台焊进大楼地基：每节点agent把eBPF程序装进内核挂钩点，数据面在内核跑不经用户态代理；身份而非IP判策略（同标签同security identity、IP复用冒充照拒）、kube-proxy替代在connect时刻哈希选后端免逐包NAT、L3-L7策略管到HTTP方法/路径与DNS域名、Hubble流量账本带drop reason、Clus… |
| 251 | 二百五十站综合（SYNTHESIS-250） | 201–250 规模与治理城市收成选型定版：规模是形状的一部分（门槛之下重型工具全是运维税）、治理决定生死 star 排最后（MinIO停维/IPFS断档 vs 基金会毕业/非营利接盘）、零件9变体集齐（改分发/维护/格式/权重不改许可证）、安全件默认开是框架分水岭、接口定义者收编生态、状态放对层恢复回滚成副产品… |
| 252 | grafana/grafana | 监护仪屏幕+分诊台不生产信号：数据源插座（Prometheus/Loki/Tempo/SQL）+面板表盘，dashboard是JSON图纸可导出进git、provisioning声明式下发，变量模板一张图管一排机器，Explore/Drilldown指标→日志→链路跳转上下文不丢，统一告警查询+阈值+for判定与通知分离… |
| 253 | grafana/loki | 只给箱子贴标签的仓库：只索引低基数标签（app/host/level），正文整箱压缩成 chunk 存对象存储不建倒排，查询先标签选流再开箱扫正文（LogQL 两段式、rate 变指标告警）；便宜来自不为正文关键词付全文索引钱，基数是唯一真账单（user_id 进标签=每值一条流爆炸，高基数放正文/structured metadata）… |
| 254 | grafana/tempo | 只按快递单号存箱的仓库：span 按 trace_id 哈希分发、ingester 攒 block 整箱落对象存储（Parquet 列存+bloom），只索引单号不给属性建倒排——按 trace_id 直达组装整棵调用树，按属性找靠 TraceQL 开箱扫列；便宜换全量采样不丢慢请求（采样决策仍在 Collector 层头/尾采样）… |
| 255 | jaegertracing/jaeger | 给每趟快递全程装GPS的调度中心：span属性全进索引可按任意条件搜（图书馆式倒排），代价索引贵被迫采样——自适应采样按服务流量保底速率（低流量全采高流量压比例），瀑布图+关键路径定位慢段（报错段≠慢段），SPM从span流生成RED指标… |
| 256 | open-telemetry/opentelemetry-collector | 海关分拣中心不生产货物：receiver收件（OTLP/Prom抓取/文件日志）→processor安检加工（批处理/内存限流/脱敏/头尾采样）→exporter发货，三信号各走pipeline共享组件货架；agent贴身收+gateway集中转发两形态；core只有框架、真组件在contrib，ocb只编用到的；0.x两周一发组件成熟度参差… |
| 257 | vectordotdev/vector | 邮政分拣中心包裹先安检再发快递：source收件→transform安检改址→sink发货用inputs连成有向图，同一Rust单二进制agent与aggregator两形态；招牌VRL编译期类型+失败安全检查（fallible函数必须显式处理错误）、remap失败reroute_dropped分流死信… |
| 258 | fluent/fluent-bit | 每栋楼门口的轻便收发室：C 单二进制约450KB量级，input 收（tail/journal/syslog/K8s容器日志）→tag 通配路由→filter 简单加工（parser/grep/kubernetes富集/lua）→output 转发 100+ 插件，重活留给中央分拣… |
| 259 | getsentry/sentry | 派驻哨兵+急诊分诊台：SDK当场记录堆栈/面包屑/版本用户标签寄回，fingerprint（异常类型+应用帧）归组同病千人只开一issue，resolve绑修复版本、新版本复发标regression重新喊人；后扩性能追踪/Replay/Cron/Profiling长成可观测平台与全家桶重叠；DSN公开靠配额+采样+过滤防刷，报错风暴烧配额… |
| 260 | SigNoz/signoz | 综合医院一栋楼：OTel统一挂号（埋点归OTel SDK/Collector、发OTLP不绑专有agent，exporter改endpoint即可换后端=退出保险），ClickHouse中央病历库三信号同住一个列存，trace_id一号串span瀑布+关联日志+服务地图+RED同屏… |
| 261 | netdata/netdata | 每栋楼自带全套监护仪的急诊室：Agent 自动发现本机服务（2,000+集成）、每秒采样、dbengine 三层降采样存储（秒级周→分钟级月→小时级年）、本地无监督 ML 多模型投票给每指标打异常分、数百预置告警带滞回，19999 仪表盘开箱即用；child 流式复制到 parent 集中存查，Cloud 只做控制面数据留在自家机器… |
| 262 | zabbix/zabbix、功能不阉割无节点上限柜台在支持订阅，8.0 LTS**） | 写字楼物业中控室：agent/agent2+SNMP/IPMI/JMX/HTTP/日志/trapper广度采集，proxy分支本地采集断线缓冲补交，server收数判trigger跑action升级链，配置+history+trends+事件全进一个数据库（PostgreSQL/MySQL/MariaDB），PHP frontend只配置查看不采集… |
| 263 | louislam/uptime-kuma | 保安巡逻+大门口公示屏：28种探针（HTTP/TCP/Ping/DNS/关键词/JSON/WebSocket/Push心跳/数据库/游戏服）站在门外模拟访客敲门测可达性不测健康度，内容级检查防200错误页、重试防抖只在状态翻转通知、证书到期顺手查、119种通知组件+公开状态页… |
| 264 | TwiN/gatus | 写在纸上的巡逻清单长成值班手册：端点/条件/报警全写YAML进git，健康=条件集合全成立（状态码/响应时间/body JSON/证书域名剩余/IP），假200与慢服务与将过期证书都判红；Suites多步顺序探活传上下文（ALPHA）、外部端点心跳吃掉Healthchecks一角、公告+维护窗口最小事故沟通、SSH隧道探内网、连通性自检防自己断网误报全世界… |
| 265 | henrygd/beszel | 水电表读数员+物业办公室：agent每分钟报CPU/内存/磁盘/网络/容器指标，hub留多级聚合账本（1分钟留1小时→8小时留30天，越久越粗账本永不堆满）；agent主动WebSocket连hub不开入站端口、错峰轮询、阈值告警+勿扰+shoutrrr通知… |
| 266 | nezhahq/nezha | 带万能遥控器的物业总台：Dashboard单二进制前端embed、HTTP与Agent gRPC复用8008一端口，Agent主动连总台上报系统状态且通道双向——探活（HTTP/SSL证书/TCP/Ping）由指定Agent执行视角在机器上，告警通知组IP默认脱敏，定时任务下发、Web终端、文件管理、DDNS、NAT、多用户/OAuth、API与可选MCP一… |
| 267 | binwiederhier/ntfy | 自家门铃对讲系统，监控全格的最后一公里嗓子：一次POST响铃手机、topic即密码、优先级1-5分级防报警疲劳、cache回放补收、ACL分权发布write-only手机read-only；只管送达不管判定不带确认回调，要知道了闭环回Telegram；iOS即时推送借官方上游转发APNs、国产安卓杀后台是共同税… |
| 268 | gotify/server | 带信箱的门铃：User/Application/Client三方模型，app token只能发client token只能收分权天然，消息落SQLite可回看删除、WebSocket实时推+离线增量拉取，优先级0-10，插件转webhook；star不到ntfy一半测账号体系+安卓受众，fork率5.6%装来用票，MIT无柜台单维护者… |
| 269 | caronc/apprise | 万能转接头+分发员：ntfy/Gotify是门铃接收端，Apprise是发送侧分发层——一句话按URL地址簿扇出到170家渠道（Telegram/Discord/邮件/SMS/企业微信/飞书/钉钉/Server酱/Bark/ntfy/Gotify），每渠道地址统一成URL（tgram://token/chat、wecombot://key），M×N适配压成M… |
| 270 | containrrr/shoutrrr、活维护在nicholas-fedor/shoutrrr fork v0.28.0**） | Apprise的Go形状双胞胎：同一URL地址簿思想（slack://三段token/discord://token@id/telegram://token@telegram?chats=/ntfy://host/topic/gotify/飞书/企业微信/generic webhook约二十几服务），编译进单二进制零运行时所以Go工具清一色选它（Watcht… |
| 271 | healthchecks/healthchecks | 夜班签到簿：任务干完自己ping专属URL签到，值班室只盯谁超时没签到——专治cron丢配置/机器重启没拉起/脚本卡死/备份悄悄停这类只有沉默没有错误信息的故障，把沉默变成有截止时间的信号（周期到点变黄grace宽限、宽限过完变红报警）… |
| 272 | cronitorio/cronitor-cli | 带行车记录仪的值班室：Healthchecks是签到簿只答跑了没有，Cronitor每次运行记run/complete/fail三事件+退出码+stdout/stderr留档（Business留12个月）+时长断言（跑太久卡死、跑太快假成功双向报警）+series配对重叠运行不串账+容忍度三件套（grace迟到宽限/failure_tolerance连败才喊… |
| 273 | grafana/oncall + target/goalert | 医院值班表+呼叫升级链：排班轮换决定先喊谁、升级链没人ack自动往上喊（推送→短信→电话越升越吵）、ack停升resolve关单去重合并、维护静默；ntfy是门铃不管听没听见，值班层管没人应怎么办；star低因买家是团队不是个人，OnCall归档是开源件作云服务获客漏斗关停的又一例（给一年预告+迁移工具算体面），GoAlert内部自用型开源慢而稳无柜台 |
| 274 | target/goalert | 物业值班总机不兼职修水管：只管现在谁值班（rotation轮换+schedule日历+override临时换班，排班是Postgres里的数据不是群公告）、喊了没人应接下来喊谁（escalation policy有序步骤+每步等待+整链重复有上限，ack停升close关单）、喊到有人接为止… |
| 275 | keephq/keep | 急诊分诊总台医生还是各科室：站在所有监控工具下游汇聚一百多家provider告警，统一Alert模型归一→指纹去重（同故障刷50次只计数）→过滤富集补owner拓扑→同服务时间窗关联并成incident→YAML工作流自动开票/通知/处置，双向回写ack/resolve源头；治告警数量不治送达，不生产告警不排班不叫醒，与GoAlert值班格互补… |
| 276 | prometheus/alertmanager | 邮局分拣处：Prometheus判定成立持续重发，Alertmanager决定寄给谁攒几封多久重寄哪些扣下——指纹去重（HA双跑不双响）、group_by攒批（100台同故障1封信）、路由树按标签分发（critical→PagerDuty/team→群/其余邮件）、三计时器降噪（group_wait默认30s攒齐首发/group_interval 5m补发/… |
| 277 | thanos-io/thanos | 异地档案馆+总查询台：不换账房只扩容——sidecar贴每台Prometheus把2小时TSDB block原样上传对象存储并答最近查询（抓取告警全不变、本地compaction须关），store gateway读历史block缓存索引，querier扇出全部sidecar/store合并并按replica标签去重HA双账（external labels是分… |
| 278 | grafana/mimir | 多租户指标银行总行：与Thanos分店自治相反中央夺权——Prometheus/Alloy/OTel只采集remote_write寄中央，每租户独立series/block/限额/规则/Alertmanager配置互不可见，Grafana仍走Prometheus API面板无感… |
| 279 | VictoriaMetrics/VictoriaMetrics | 一个账房顶一栋楼：自研存储引擎把样本压进本地盘 LSM part 后台合并，同等数据比 Prometheus 少占数倍盘与内存（基准随负载漂移实测为准）；单节点 vmsingle 一二进制含摄入/存储/查询/vmui，-promscrape.config 直接抓或收 remote_write/OTLP 多协议，答 Prometheus API+Metrics… |
| 280 | influxdata/influxdb | 传感器流水账：设备推送line protocol（measurement表名/tag索引维度/field真数值/时间戳，同点后写覆盖、无UPDATE/DELETE靠保留期整批过期）… |
| 281 | timescale/timescaledb | 给Postgres账房加时序抽屉柜：扩展非新库，hypertable自动按时间切chunk（原生分区表），chunk exclusion只开相关抽屉，老chunk转列存压缩（segmentby/orderby）仍可查可JOIN业务表，continuous aggregate增量只重算弄脏的桶，retention整chunk扔，time_bucket_gapf… |
| 282 | questdb/questdb | 交易所流水高速分拣线：指定时间戳是物理组织轴非普通列，时间分区+列式内存映射+SYMBOL字典编码，并行WAL先落账、乱序迟到归位、DEDUP KEYS吸收重发（UPSERT覆盖/SKIP先写为准），SQL加时序动词SAMPLE BY出K线/LATEST ON最新值/ASOF JOIN配最近先行报价/物化视图增量聚合… |
| 283 | taosdata/TDengine | 每台设备一本流水账：一个采集点一张子表、同类设备挂超级表（量测列+标签列，标签值只存一次），单设备时间线连续存放、跨设备对超级表按标签过滤聚合，基数增长表现为子表数增长… |
| 284 | ClickHouse/ClickHouse | 按科目装订的账本复访：列存只读需要的列+高压缩+向量化聚合，MergeTree不可变part后台合并、稀疏主键索引ORDER BY建表定命运、物化视图预计算、TTL整块过期… |
| 285 | duckdb/duckdb | 分析版SQLite复访：嵌入式零常驻+列存向量化+直查CSV/Parquet不导入，类比随身计算器开始长腿——Sirius让同一句SQL透明落NVIDIA GPU（Linux+CUDA12/13、不支持自动回CPU）、Scales向100TB+分布式长（Athena预览、开源未发布不为叙事付账），与ClickHouse收购拼智能体数据栈同方向（进程内往外长 … |
| 286 | apache/superset、7.0 RC，Apache顶级项目**） | 不存货的橱窗层：自己不存业务数据，图表定义翻译成SQL推给数据源（凡SQLAlchemy方言引擎）现取现摆、图表缓存是小冷柜，元数据库只存橱窗摆法与权限账本；dataset薄语义层指标定义一次处处复用、Explore无代码建图单表/视图+SQL Lab兜底、角色+数据源授权+RLS往生成SQL注入WHERE过滤在数据层、guest token嵌入带RLS、R… |
| 287 | metabase/metabase**） | 自助餐厅厨房还是你自己的：点选查询构建器让非技术同事自己查数（查询推数据源现算、业务数据不搬家）+SQL编辑器后厨通道，Questions/Dashboards/Collections组织与权限，Models/Metrics薄语义层口径定义一次，应用库只存元数据（默认H2只许试用、生产换Postgres），单JVM容器空载约1-1.7GB比Superset四… |
| 288 | getredash/redash**） | 分析师的共享查询本：查询是本体（SQL优先无点选构建器、{{param}}参数化、草稿未发布不上看板、只能归档不能删），35+ Query Runner适配层，招牌QRDS把查询结果当表内存SQLite跨源join不用先搬数仓（cached形式新鲜度换速度显式二选一），每查询定时刷新+阈值告警带mute，结果缓存住元数据库max_age判新鲜… |
| 289 | lightdash/lightdash | 菜谱写进代码仓库的餐厅：语义层（context layer）不住BI工具里——指标/维度/join/描述/访问规则写在dbt项目YAML或独立Lightdash YAML，同仓同PR同CI，Explore点选生成SQL推数仓现算（BigQuery/Snowflake/Postgres/ClickHouse/DuckDB等适配层），口径定义一次喂看板/AI a… |
| 290 | evidence-dev/evidence | 报告是一叠带活数据的稿纸：一页一个Markdown文件，叙事+命名SQL+图表组件同页混排进git走PR评审，agent写页面与写代码同姿势；Core直连一个数仓原生方言现发SQL（读者打数仓、跨源join不存在），validate拦截坏组件、发布失败旧版继续在线可回滚… |
| 291 | cube-js/cube | 数仓门口的统一翻译兼门卫：headless无UI，cube实体模型（measures/dimensions/joins写YAML/JS进git口径只写一遍）+view对外门面圈子集藏底层，同一模型供SQL(Postgres兼容)/REST/GraphQL多协议出口（商业版DAX/MDX/MCP）… |
| 292 | dbt-labs/dbt | 中央厨房换发动机还分两种包装：214站给SQL装软件工程流水线结论不变（model文件+ref()依赖图+只编译下推数仓+materialization成本策略+测试治静默错数）… |
| 293 | airbytehq/airbyte，700+连接器**） | 搬家公司+统一货单格式：只管把API/数据库/文件搬进数仓/湖/向量库不加工（ELT的T归dbt），连接器是Docker镜像只答spec/check/discover/read四问、输出统一AirbyteMessage信封，M×N适配压成M+N；多数连接器已manifest-only声明式YAML由共享镜像执行、Connector Builder无代码生成… |
| 294 | meltano/meltano，Arch关停后Matatika 2026-03收购接棒，Hub约631 extractor/50 loader但默认extractor仅约32个MeltanoLabs维护**） | 没有调度大楼的搬家队、施工图全钉在git里：Singer tap往stdout吐SCHEMA/RECORD/STATE JSON行、target从stdin落库，普通Python包各占venv一根管道相连，M×N压成M+N且退出可单跑… |
| 295 | dlt-hub/dlt，商业层dltHub托管/premium件需许可，CVE-2026-158900影响至1.34.0修复版未确认**） | 随身搬运工+自动拆箱贴标签：住进Python进程的库不是平台，resource是吐dict的生成器、source打包共享认证，pipeline.run三段extract原样落load package→normalize嵌套dict摊平/list拆子表/类型漂移开variant列→load先migration再load job落库失败可续跑… |
| 296 | singer-io/getting-started | 搬家队共用的货单格式不是搬家公司：tap取货往stdout逐行吐JSON、target收货从stdin落库、中间一根Unix管道互不知对方，任意组合M×N压成M+N… |
| 297 | debezium/debezium，18 source/26 sink连接器分stable/incubating/community三档**） | 守在账房门口抄流水的书记员：不按updated_at游标敲门问变化（硬删除全盲），直接抄数据库为崩溃恢复写的事务日志（Postgres WAL逻辑解码/MySQL binlog/MongoDB change streams），已提交增删改按提交序变事件流，源表不加列不加触发器… |
| 298 | apache/flink-cdc兼容Flink 1.20.x/2.2.x双线分包，JDK 11+**） | 搬家公司自带流水线：Debezium抄流水交Kafka邮局分发，Flink CDC把抄流水→transform/route加工→sink装车塌缩成一个Flink作业，一份YAML声明source/sink/transform/route/pipeline零代码提交，省Kafka中转状态只剩checkpoint一本账… |
| 299 | PeerDB-io/peerdb，2024-07-30被ClickHouse收购现为ClickPipes Postgres CDC引擎，目的地积极维护只剩ClickHouse/ClickHouse Cloud/Postgres，QRep/XMIN弃用维护**） | Postgres专线镜像队：Peer是两端数据店、Mirror是专线，先一致性快照按CTID分区并行搬存量（单表并行是招牌，失败只重试分区；PG→PG二进制COPY类型原样），再守逻辑复制槽读WAL按批追增量，拉取推送独立不堵槽… |
| 300 | apache/kafka | 全公司共用一本流水账：topic分册只追加、key哈希定分册分区内有序、消费组书签回放、compaction留最新vs retention留历史；复访补账本不是数据库（状态靠物化层）、保留期是丢数据倒计时（lag+余量双告警）、分区数与key建时命运 |
| 300 | 三百站综合（SYNTHESIS-300） | 252–299 值班室/档案馆/搬运站收成选型定版：信号分工格子拼错全绿也无声（探活/指标/日志/链路/错误/心跳各答一问，判定去重排班送达确认五段独立）、便宜来自不建索引账单来自基数、口径住哪谁说了算（定义只写一遍住git能带走）、变更真相在事务日志游标只是猜测（硬删除/晚到/新列全盲，全量对账买断盲区）… |
| 301 | redpanda-data/redpanda | 同一本流水账换不用热身的账房：Kafka协议兼容（0.11+客户端改地址就连）+C++单二进制内置schema registry/HTTP proxy，每分区一个Raft组多数确认，无JVM无外部协调；thread-per-core（Seastar）一核一线程分片无锁换低尾延迟，代价热点key压单分片、调试心智新… |
| 302 | apache/pulsar服务端Java 21**） | 前台和仓库分开的快递公司：broker无状态前台只管连接/topic归属/派发/缓存，死了换前台接管零数据搬运；BookKeeper仓库按ledger只追加封箱多副本存消息与订阅游标，E/Qw/Qa仲裁写慢bookie不拖尾；元数据存储（Oxia新/ZooKeeper老）登记归属… |
| 303 | apache/rocketmq，旧DLedger模式宣布弃用**） | 带保险柜与定时投递的业务快递站：CommitLog一份顺序写+ConsumeQueue队列索引，NameServer无状态注册+Broker+5.x Proxy接入层；业务语义四件套顺序（同key同队列）/事务半消息（不可见占位+commit/rollback+Broker反查，解本地库与发消息双写）/延迟定时/重试退避死信，tag/SQL过滤… |
| 304 | apache/activemq-artemis，Java 17+，groupId改org.apache.artemis**） | 多语言接待的邮局分拣中心：Core/AMQP 1.0/MQTT 3.1.1+5/STOMP/OpenWire五协议进同一地址模型，anycast=队列multicast=主题内部只有队列；append-only journal无索引+内存满paging落盘depaging保序，地址满PAGE/DROP/BLOCK/FAIL四策略是业务决策… |
| 305 | rabbitmq/rabbitmq-server，4.4社区支持到2027-07-31**） | 邮局分拣中心把全部账本换成多数决账本：147站 exchange 路由/消费即删/可靠性三段开关结论维持；4.x代际账——经典镜像复制4.0移除（ha-mode静默失效）、复制只剩quorum queues与streams、元数据Mnesia迁Khepri（4.3唯一）统一故障模型为多数节点活着才能写、双节点丢一台即丢多数… |
| 306 | nats-io/nats-server，2027-01-15起补丁只发当前minor**） | 村口大喇叭+档案室：149站 core subject广播不留档at-most-once、JetStream可选档案室可靠性按需付费、leaf边缘断网本地照常结论维持… |
| 307 | zeromq/libzmq | 没有邮局的信件系统：库不是服务，socket自带排队/重连/负载均衡/主题过滤，模式即拓扑（REQ交替/PUB丢弃/PUSH阻塞），无持久化无确认进程死信没，HWM背压与慢加入者是本体账，MPL-2.0（4.3.5换证完成，发版停2023-10） |
| 308 | nanomsg/nng | 没有邮局但每封信有独立窗口：与ZeroMQ同族无broker库形态，招牌context一socket多状态机并发事务互不阻塞、AIO线程池吃多核、TLS一等公民、survey一问多答带截止/bus多对多广播独有模式、REQ自带重发… |
| 309 | eclipse-mosquitto/mosquitto，集群/HA在Pro**） | 小区传达室的布告栏：主题层级命名+/通配，retained钉最新状态新订阅者立刻可见、LWT遗嘱异常断开代贴offline、持久会话离线QoS≥1排队补发，三件家具全为设备断电网络抖设计；QoS三档交付价目表实际取min(发布,订阅)，QoS2四次握手多半误用；单机单进程无集群，bridge转发汇聚不共享会话不是HA… |
| 310 | emqx/emqx | 全国连锁传达室总部：无主集群共享会话订阅设备连哪家都行，规则引擎SQL过滤变换+数据集成转发Kafka/库/HTTP+Dashboard三间屋子是平台本体，协议网关收异构设备；5.9 Apache→BSL切集群规模与分发权不切功能，单节点免费全功能 |
| 311 | vernemq/vernemq，源码Apache-2.0集群免费、官方二进制/镜像EULA商业订阅，Octavo Labs小团队慢维护**） | 没有总部的连锁传达室、规矩靠插件挂牌：无主集群会话订阅全网共享设备连哪家都行，但无EMQX规则引擎/数据集成/Dashboard三间屋子，扩展靠插件钩子（Erlang原生/Lua+数据库驱动查自家库认证ACL/HTTP Webhooks任意语言/文件认证）… |
| 312 | hivemq/hivemq-community-edition，Java 21+，集群/HA/Control Center/Bridge在Enterprise**） | 企业大楼的地基装修队自带：单节点MQTT 3/5全特性+文件持久化，认证授权集成监控全靠Java Extension SDK扩展填空（开箱allow-all匿名全通是头号账），Embedded Mode嵌进Java应用是独有格… |
| 313 | moscajs/aedes修解析DoS、2.1加MQTT 5.0 partial，Docker/CLI仍1.x滞后**） | 传达室柜台模块装进自己的大楼：不是守护进程是Node库，handle(stream)挂到已有TCP/TLS/WebSocket服务器同进程共生；认证授权是自写钩子查自家库，持久化与分发可插拔（默认内存重启蒸发，换Redis/Mongo插件即集群且MIT不收费）… |
| 314 | bytebeamio/rumqtt | 传达室与对讲机同厂但传达室只会老方言：rumqttc客户端MQTT 3.1.1+5 async/sync eventloop自动重连背压是Rust默认件，rumqttd broker可嵌入Rust应用本地Link直连Router或独立二进制，但只3.1.1（QoS0/1/2/TLS/LWT/retained齐，共享订阅消息过期全无）、auth表用户名密码无主… |
| 315 | mochi-mqtt/server | Go大楼里的传达室规矩全靠挂牌钩子：可嵌入Go应用或独立二进制，认证ACL持久化改包全是可叠加Hook按序执行（内置Auth规则账本/AllowHook/Redis·Badger·Pebble持久化Bolt弃用），inline client让宿主程序不走网络直发直订；MQTT v5全实现兼容3.1.1/3.0，Capabilities限包与消息过期防DoS… |
| 316 | DrmagicE/gmqtt后无发版，README明说less maintained**） | Go大楼里的传达室老店长半退休：可嵌入Go应用或gmqttd独立进程，hooks细粒度19个（认证/ACL/改包/遗嘱/丢弃观测）+plugins粗粒度（auth/prometheus/admin gRPC·REST/federation）双层扩展，扩展经Server接口直发增删订阅；MQTT V3.x+V5、TLS/WebSocket齐… |
| 317 | halfgaar/FlashMQ，Victron Venus OS 内嵌**） | 多窗口并行办业务的传达室还认老工牌：多线程分片客户端钉一线程吃满多核，兼容层直读 Mosquitto password/acl 文件并加载 Mosquitto v2 插件（自动识别接口），MQTT 3.1/3.1.1/5.0+TLS+WS+retained/LWT/持久会话落盘齐… |
| 318 | Kong/kong无新minor、企业线3.17，hybrid/OIDC/RBAC/审计在Enterprise，Konnect为SaaS控制面**） | 大楼前台+安检流水线：OpenResty（nginx+LuaJIT）请求生命周期里长插件引擎，Service=部门/Route=门牌规则/Consumer=访客证/Upstream=工位池健康检查，插件按阶段+固定优先级跑（cors先于key-auth），同一插件多作用域只跑最具体一份不叠加… |
| 319 | traefik/traefik，3.6及更早minor已EOL，身份/WAF/分布式件在Traefik Hub报价订阅**） | 会自己看门牌登记的传达室：provider（Docker labels/K8s Ingress·Gateway API·CRD/Swarm/Nomad/file）盯登记簿热更新路由，服务自己贴门牌声明暴露，容器起停路由即生即灭… |
| 320 | apache/apisix只支持最新线月级跟版，100+插件全开源**） | 前台盯中央公告板：NGINX+LuaJIT本体，配置真相在etcd（路由/上游/证书/consumer凭据），节点watch热更新内存投影不reload；Route radixtree+priority→Service→Upstream健康检查→Consumer→Plugin多作用域叠加… |
| 321 | envoyproxy/envoy季度minor每线支持12个月无LTS**） | 只听调度室耳机的传达员：本体不做决定，控制面经xDS（LDS/RDS/CDS/EDS/SDS）流式推送listener/route/cluster/endpoint/证书，内存换快照不断连不重启… |
| 322 | haproxy/haproxy/生产钉3.4 LTS支持到2031-Q2，开源版完整不切功能**） | 只做分诊不看病的急诊分诊台：global→defaults→frontend（bind/ACL/use_backend）→backend（balance/server池/健康检查），mode tcp四层搬字节+PROXY protocol传源IP、mode http七层看host/path/header路由改写限流… |
| 323 | caddyserver/caddy 复访2.11 维护分支安全回补中**） | 自动办证的智能门禁配一间无锁控制室：写域名自动 ACME 办证续证、HTTP 跳 HTTPS、HTTP/2/3 默认开，Caddyfile 三行反代只是适配器、真相是内存 JSON 文档 Admin API 热改原子换表… |
| 324 | nginx/nginx 复访，官方 ACME 模块 0.4.2**） | 五星级酒店门卫团队自带办证窗口：master 排班 worker 每核事件循环看百桌、个位数 MB、reload 换班零停机；location 四级优先级（= 精确 > ^~ 停 regex > ~ 按序 > 最长前缀）配错静默进错房间，proxy_cache/limit_req 内置是压 Caddy 的家具… |
| 325 | webserver-llc/angie含 nginx 1.31.2 大部分能力，PRO 切动态配置/主动健康检查/feedback/排队**） | 原门卫团队另开酒店：配置与模块布局 drop-in 兼容 nginx，Plus 家具下放 OSS——RESTful JSON 统计 API+Metric 自定义指标+Prometheus 模板+Console Light、ACME 内置三验证（DNS 开通配符，nginx 官方模块无 DNS-01）、least_time 真响应时间 EWMA 均衡（1.12… |
| 326 | freenginx/nginx**） | 原门卫队长另开酒店：配置drop-in版号同轨、家具一件不添，卖点是安全披露由开发者自己记账；2026多批CVE一周内跟上修复，保守不是慢；无柜台无CLA无PRO，代价单人bus factor、无商业支持、新功能落后分叉变宽、发行版覆盖最小（FreeBSD已打包）；与Angie正相反——添家具的分叉 vs 换主人的分叉 |
| 327 | alibaba/tengine内核nginx 1.31.11，上一版3.1.0断档三年**） | 双十一酒店门卫部：配置与nginx 100%兼容，装备为极端流量长——主动健康检查两栖/一致性哈希/least_time/sticky/Lua/xquic HTTP3/Tongsuo国密NTLS-TLCP/zstd/CONNECT正向代理/过载自保/tengine-ingress零reload动态配置… |
| 328 | openresty/openresty内核nginx 1.31.9，柜台在Edge/XRay**） | 门卫每人配编程终端：增强nginx内核+LuaJIT+lua-resty-*打包，请求各阶段插Lua（rewrite改址/access鉴权限流/balancer选上游/content门口办完/ssl_certificate现场换证）；招牌cosocket同步写法协程挂起、等待不堵worker… |
| 329 | apache/httpd2.4唯一维护线，无企业版无柜台，HTTP/3只在trunk实验**） | 老牌百货大楼：接待形态可换（MPM prefork一连接一进程/worker多线程/event监听线程看闲置，现代默认event）、功能全靠mod_*柜台模块挂固定阶段钩子（translate→authz→handler→log任一短路）、每楼层贴自己规矩（.htaccess每目录配置请求时逐层合并，AllowOverride开关）——配置权下放是共享主机/… |
| 330 | lighttpd/lighttpd1.41.4唯一生产线，CVE-2026-152877 mod_webdav死循环上游尚无修复版**） | 一人看整栋楼的值班室：单进程单线程事件驱动非阻塞I/O、不为连接起进程线程，内存CPU压到最小，藏在路由器/NAS/BMC固件与旧Pi-hole里；条件配置$HTTP[host/url]可嵌套else启动时静态化、无.htaccess配置权全在中央；模块顺序即语义（mod_auth排mod_fastcgi后可能免认证）… |
| 331 | h2o/h2o | 为新协议修的赛道：HTTP/2依赖+权重优先级完整实现服务端替客户端重排、按RTT/拥塞窗口控已发未确认量让重排生效、103 Early Hints、Cache-Digest只推未缓存、HTTP/3走自研quicly+picotls栈；YAML四层配置与nginx不兼容、mruby处理器399委托下一处理器、既是服务器也是库可嵌入… |
| 332 | mholt/caddy-l4 | 智能门禁加装分拣台：给Caddy加layer4 app，连接首字节嗅探不拆信分流——tls看SNI/ALPN不终止、quic同理、http看Host（仅首请求）、ssh/postgres/dns/openvpn/rdp/socks/proxy_protocol/remote_ip/clock/regexp组合… |
| 333 | go-gost/gost，扩展件在 go-gost/x experimental**） | 万能转接头工厂：不发明协议把已有协议拆四类零件任意拼——入口 listener收连接（tcp/tls/ws/quic/kcp/udp/tun）+handler讲协议（http/socks5/ss/ssh/relay/dns），出口 connector说去哪+dialer说怎么连（socks5+tls即拼法）… |
| 334 | fatedier/frp，v2不兼容重构在路上**） | 公网转接台：frps开公网服务器、frpc内网主动拨出登记，NAT只挡打进来挡不住打出去；tcp/udp端口对端口、http/https按域名共用vhost口、stcp/sudp不开公网口凭secretKey visitor访问、xtcp协商后打洞直连失败退stcp；TOML配置（INI弃用）、TLS默认开但证书校验要显式配… |
| 335 | djylb/nps，2024-10建仓接棒维护**） | 带前台柜台的转接中心：nps开公网、npc内网主动拨出登记，客户端/隧道/域名/限额全在Web面板点出即时生效、面板生成带vkey的启动命令；TCP/UDP/HTTP(S)域名/HTTP·SOCKS5代理出口/秘密隧道/P2P回退中转/文件隧道，连接可选TLS/QUIC/WSS/KCP，证书续期与流量到期限额内置，另有Android/OpenWrt客户端… |
| 336 | rathole-org/rathole后三年无正式版、main零星提交**） | 只开小窗的转接台：服务端开公网控制口2333、内网客户端主动拨出登记，只转TCP/UDP无域名路由无私密模式无打洞无面板；配置拆两边（服务端声明bind_addr公网口、客户端声明local_addr内网目标，互不知对方拓扑）、未声明端口永不开… |
| 337 | ekzhang/bore后一年半无正式版**） | 临时借个公网门牌号：一条命令本地端口在公网服务器随机领端口，控制口7835协商、每连接UUID配对，进程亡隧道亡；官方公共服务器bore.pub免注册免自建，自建bore server同二进制可限端口范围；只TCP无域名无面板无UDP无配置文件约400行；secret是HMAC握手只验身份不加密，流量明文穿中转 |
| 338 | ngrok，SDK 开源 Go 约885/Rust 约402/Python 约184**） | 租来的全球前台附调试录像机：agent 内网拨出 TLS 长连接登记 endpoint，免费档固定 dev domain+自动证书，Traffic Policy 在边缘过安检（OAuth/OIDC/JWT/Basic Auth/IP 限制/webhook 验签/限流/mTLS），Traffic Inspector 看全量请求一键 replay 消灭「怎么再触… |
| 339 | cloudflare/cloudflared，只支持一年内版本**） | 全球前台的内线电话：连接器内网拨出4条长连接（7844，QUIC优先HTTP/2回退）到两个数据中心，源站零入站端口无公网IP，公开hostname ingress首中+私网CIDR路由给WARP+Workers VPC三副面孔，replica最多25个冗余… |
| 340 | tailscale/tailscale 复访**） | 加密通讯录+自动拨号不变，回退链两档变三档：直连→Peer Relay自家节点中继（2026-02 GA全计划含免费档，开公网UDP口+grant授权，只转密文补DERP不替DERP）→DERP兜底… |
| 341 | juanfont/headscale 复访、v0.30.0-beta.1 同日在路上**） | 通讯录出版社搬回家不变，出版社在扩建：Peer Relays 已进稳定功能表（340站三档回退不再自动输）、0.30 开始服务 Tailscale 官方 API（Terraform/K8s operator 不改可用）+OAuth clients+tailscale cert/serve HTTPS+设备审批+客户端更新推送… |
| 342 | netbirdio/netbird**） | 出版社、总机与话机同一家：自有客户端+Management登记处+Signal总机+Relay备用转接台+Dashboard/身份层整套平台，WireGuard私钥不出本机、ICE/STUN先直连失败走QUIC/WebSocket Relay密文中继… |
| 343 | zerotier/ZeroTierOne，Personal免费10设备/1网络非商业、Essential $18/月含10设备超额$2/设备**） | 云端虚拟交换机+物业登记处+全球转接站：异地设备同虚拟以太网段，广播/组播/ARP/非IP协议能跑是L3派给不了的独占格；控制器管授权/IP/managed routes/flow rules不经手流量，planet根管发现打洞与中继密文、moon私有根，登记与转接两角色可分离；默认全通扁平LAN靠flow rules+tags收口… |
| 344 | slackhq/nebula，Managed Nebula 免费100台/Pro $1/台/月**） | 自己当发证机关、灯塔只指路：没有在线协调面，身份是自签证书（节点名/overlay IP/groups/unsafe网段全写进证书签名，组是章不是数据库行），lighthouse 只登记谁在哪帮打洞不经手流量，握手 Noise 双向验证书直连、打不通 relay 转密文；隧道内防火墙默认拒绝按证书组放行形似云安全组… |
| 345 | WireGuard/wireguard-linux 复访 | 对讲机不变：固定套件不协商、公钥即身份、cryptokey routing 一张表干认证/授权/路由、静默零回复；新账是 2026-12-02 作者邮件列表宣布开始调研后量子 v2（无发布/无设计/无算法/无日期），86站"算法换代靠版本号整体换代"预言兑现，今天能做的只有 256-bit PSK（离线分发或隧道内跑后量子交换喂 PSK 槽如 Rosenpa… |
| 346 | OpenVPN/openvpn/2.6.24（2026-12-16）双线**） | 老牌传达室、钥匙串自己管：控制通道 TLS 谈判+证书互验+push 路由/DNS，tls-crypt 共享钥匙先挡门外无钥匙包进不了 TLS 栈；数据通道对称加密封装，DCO 把数据面搬进内核（Linux ovpn 模块进 6.16 主线、2.7 首个对接与 2.6 树外驱动不兼容，只 tun/AEAD/无压缩/topology subnet 任一不满足静… |
| 347 | strongswan/strongswan，6.2.0（2026-12-07）**） | 只谈判不搬货的外交官：charon 用户态只做 IKE 谈判（验身份/协商算法密钥），SA+SP 装进内核后退场、流量走内核 XFRM 数据面，外交官崩了已建隧道照跑；policy-based selector 逐包匹配未匹配明文直走须 drop 兜底，route-based XFRM 接口+if_id 让路由表决定… |
| 348 | libreswan/libreswan**） | 红帽大楼的驻场外交官：pluto 只做 IKE 谈判、SA 装进内核 XFRM 退场；RHEL 唯一支持的 VPN 技术、FIPS 合规，证书私钥存 NSS 保险库配置只写 nickname… |
| 349 | openconnect/ocserv，2026 年六版**） | 思科大楼的开源门房：逆向 AnyConnect 协议（CSTP over TLS 控制兼备用数据+DTLS UDP 主数据，UDP 死退 TCP，走 443 是与 IPsec/OpenVPN 的分界），借现成客户端生态（Secure Client/openconnect）… |
| 350 | 三百五十站综合（SYNTHESIS-350） | 301–349 邮政系统/大楼门禁/城际公路收成选型定版：语义即合同吞吐是广告（留档/确认/重发/顺序/背压五问，选错悄悄丢重乱序）、入口即钥匙面控制室默认无锁（Kong 8001/APISIX 9180/Envoy 9901/Caddy 2019/面板同账，防护按 root 算）、信任边界先于协议（钥匙谁发/明文谁看/到期谁催/配置真相住哪）… |
| 351 | prometheus/prometheus 复访 | 监护仪主机+病历档案室不变：scrape抄表up白送、head+WAL→2h不可变block→compaction→retention整册扔、staleness不续命、recording预制菜、判定与Alertmanager通知分离；新账=LTS线给不想月月跟版的人，选型先问快线还是LTS、版本号≠补丁状态… |
| 352 | grafana/grafana 复访 | 监护仪屏幕+分诊台不变：数据源插座面板表盘、dashboard JSON图纸进git、Explore三信号跳转上下文不丢、统一告警屏上判定但屏宕告警哑；新账=多维护线并行安全版认线跟版、插件沙箱逃逸CVE印证同权限 |
| 353 | grafana/loki 复访 | 只给箱子贴标签的仓库不变：标签进索引正文压缩整存、便宜来自不建索引账单来自基数、LogQL是PromQL日志方言；新账=4.0在rc阶段认稳定线不追rc、多线并行补丁认线跟版 |
| 354 | grafana/tempo 复访，3.0.x Recommended/2.10.x Maintained至2027-04-26/2.9.x至2026-12-31**） | 只按快递单号存箱的仓库不变：只索引trace_id、Parquet整箱落对象存储、TraceQL开箱扫列、metrics-generator反哺RED+exemplar跳转、采样决策在Collector层… |
| 355 | jaegertracing/jaeger 复访，v1 已于2025-12-31 EOL**） | 给每趟快递全程装GPS的调度中心不变：span属性全索引任意条件搜、索引贵被迫采样、自适应保底、瀑布图关键路径报错段≠慢段、SPM生成RED；新账=v1寿终只剩v2单二进制认镜像名、2.23 SQL查询面+api_v3搜索能力、2.22实验性Ask Jaeger+MCP九工具渐进披露、ClickHouse仍experimental且建schema须显式tab… |
| 356 | open-telemetry/opentelemetry-collector 复访/contrib v0.167.0（2026-12-10）**） | 海关分拣中心不变：receiver→processor→exporter三信号pipeline、agent+gateway、core框架contrib货架ocb选件、埋点一次后端随便换… |
| 357 | vectordotdev/vector 复访**） | 邮政分拣中心不变：source收件→transform/VRL安检改址→sink发货、背压沿拓扑传回、端到端ack要磁盘缓冲、无exactly-once靠下游去重… |
| 358 | fluent/fluent-bit 复访，5.1.x支持至约2027-02-09、5.0.x至2026-11-30、4.2.x已EOL**） | 小区门口轻便收发室不变：收→tag路由→简单加工→转发、offset DB账本不重不漏、chunk缓冲、Mem_Buf_Limit背压暂停输入保业务；新账=5.2.2维护版带breaking（默认64并发连接、非HTTP io_timeout 0改600s、解压上限改4×buffer、OAuth2缺件启动失败且dry-run查不出）、5.2加FTS类型脚本/… |
| 359 | getsentry/sentry 复访**） | 派驻哨兵+急诊分诊台不变：SDK当场记录、fingerprint归组同病千人一issue、resolve绑版本查回归、DSN公开靠配额采样过滤防刷；新账=Logs与Application Metrics GA全计划各含5GB/月超出PAYG $0.50/GB（免费档1用户5k errors/5M spans/50 replays/30天保留超额硬顶丢弃）、S… |
| 360 | SigNoz/signoz 复访**） | 综合医院一栋楼不变：三信号同仓ClickHouse中央病历库、OTel统一挂号退出保险、trace_id一号串全信号；新账=周更minor部分版本必停站（0.156禁legacy v1 API+ClickHouse SQL校验+通知SSRF防护）、0.152起日志native JSON双写迁移期容量账自付、FGA细粒度授权与audit logs在长（治理件核… |
| 361 | netdata/netdata 复访**） | 每栋楼自带全套监护仪的急诊室不变，现在往门诊楼外扩：每秒采样/自动发现/三层降采样/本地ML异常分/预置告警仍是本体；新账=v2.13 traces/logs逐服务RED+服务地图+trace search/Spans+OTLP/HTTP、DEM预览进浏览器采RUM/Core Web Vitals/JS errors+Playwright/Lighthous… |
| 362 | zabbix/zabbix 复访，同期7.4.17/7.0.33**） | 写字楼物业中控室不变，现在开始接应用科：模板+LLD+宏/proxy分支值班/trigger滞回nodata依赖只报根因/维护挂牌/action升级链仍是本体；新账=8.0 proxy收OTLP traces/metrics/logs写ClickHouse+APM菜单+Telemetry query item进trigger、ClickHouse作histo… |
| 363 | louislam/uptime-kuma 复访、3.0.0-beta.4同日预发布，263站后无新发版**） | 保安巡逻+大门口公示屏不变：28种探针门外敲门测可达性不测健康度、内容级检查防200错误页、重试防抖只在翻转通知、Push探针吃心跳一角、119种通知+公开状态页；star仍是Gatus约7倍测替代UptimeRobot订阅受众不测监控深度… |
| 364 | TwiN/gatus 复访，264站后无新发版，2026年5个稳定版**） | 写在纸上的巡逻清单不变：端点/条件/报警全写YAML进git，健康=条件集合全成立（状态码/响应时间/body JSON/证书域名剩余/IP），假200与慢服务与将过期证书都判红，防抖是failure/success-threshold两个数字，外部端点心跳吃Healthchecks一角、Suites多步探活仍ALPHA… |
| 365 | henrygd/beszel 复访，265站后无新发版**） | 水电表读数员+物业办公室不变：agent每分钟报CPU/内存/磁盘/网络/容器指标，hub多级聚合账本（1分钟留1小时→8小时留30天）越久越粗永不堆满，agent主动WebSocket连hub不开入站端口，阈值告警+勿扰+shoutrrr通知；fork率4.5%装来用票，MIT无柜台无节点上限… |
| 366 | nezhahq/nezha 复访，266站后无新发版**） | 带万能遥控器的物业总台不变：Dashboard单二进制8008一端口复用HTTP与Agent gRPC、Agent双向通道上报+收指令、探活视角在Agent、通知IP脱敏、Web终端/文件/任务/DDNS/NAT一机多能；面板凭据≈全部机器shell，SSH密钥体系下执行件是重复建设+降级… |
| 367 | binwiederhier/ntfy 复访，Android v1.26.0/iOS v1.7.0**） | 自家门铃对讲系统不变，监控全格最后一公里嗓子：一次POST响铃手机、topic即密码、优先级1-5分级、cache回放补收、ACL分权发布write-only手机read-only，只管送达不管判定不带确认回调；iOS借官方上游转发APNs、国产安卓杀后台共同税… |
| 368 | gotify/server 复访，无iOS官方App**） | 带信箱的门铃不变：User/Application/Client三方模型、app token只能发client token只能收、消息落SQLite可回看删除、WebSocket实时推+离线增量拉取、优先级0-10，无iOS官方App是与ntfy决定性差距、安卓常驻WebSocket保活国产ROM要验收… |
| 369 | caronc/apprise 复访支持超过200个服务**） | 万能转接头+分发员不变：一句话按URL地址簿扇出、tag分组OR/AND+优先级升级链声明式主备、库零常驻/CLI/API三形态，URL即配置即凭据脱敏整段抹只留scheme… |
| 370 | containrrr/shoutrrr 复访main最后推送2026-07-01、活维护fork nicholas-fedor/shoutrrr v0.28.0（2026-12-23）**） | Apprise的Go形状双胞胎不变：URL地址簿扇出编译进单二进制零运行时，Go工具清一色选它（Watchtower/Beszel内嵌），无队列无重试无送达保证部分失败逐条返回、与Apprise同名不同义URL不能跨库复制… |
| 371 | healthchecks/healthchecks 复访，271站后无新发版，近12个月454 commits维护活跃**） | 夜班签到簿不变：任务干完ping专属URL签到、值班室只盯谁超时没签到，专治cron丢配置/重启没拉起/脚本卡死/备份悄停这类只有沉默的故障，周期到点变黄grace宽限过完变红；成功/start计时/fail或退出码报丧/请求体带日志四信号、简单周期或cron+时区两日程、判定与通知分离25+集成+Apprise扇出… |
| 372 | cronitorio/cronitor-cli 复访，272站后无新发版，服务本体2026-12-14更名Monitor.io闭源SaaS不可自托管**） | 带行车记录仪的值班室不变：每次运行记run/complete/fail+退出码+输出留档+时长双向断言（太快假成功太久卡死）+series配对+容忍度三件套，exec包装器fail-open、sync一条命令纳管整张crontab（SHELL接管退出顺序生死线），star是SaaS伴侣票测不到装机… |
| 373 | grafana/oncall 复访，Appwrite fork v1.24.21（2026-12-02）**） | 医院值班表+呼叫升级链不变，公立门诊已关继任是私立医院：排班决定先喊谁、没人ack自动往上喊、ack停升resolve关单、推送→短信→电话越升越吵；新账=归档定局星数在掉（3,881→3,873纪念票）、2026-03-24 Cloud Connection停服自托管短信电话推送全断容器还能跑但新CVE无人修、Appwrite fork持续发版跟新Graf… |
| 374 | target/goalert 复访，274站后无新发版**） | 物业值班总机不兼职修水管不变：只管现在谁值班、喊了没人应接下来喊谁、喊到有人接为止，排班是Postgres里的数据、升级链按沉默推进、ack停升、整链重复有上限；新账=无新发版本身，内部自用型开源慢节奏兑现（无柜台无按人头计费不会为卖云而死，也不会为外部用户赶工，安全修复与路线按Target内部需求走） |
| 375 | keephq/keep 复访，275站后无新发版**） | 急诊分诊总台不变：汇聚一百多家provider告警去重富集规则关联成incident、YAML工作流自动动作双向回写，不生产告警不排班不叫醒人治数量不治送达；新账=最新版带未修高危CVE-2026-129166（0.34.10–0.55.0 CEL-to-SQL盲注，read:alert已认证用户以计数作布尔预言机提取其他租户告警与密码哈希，PoC公开核对日… |
| 376 | prometheus/alertmanager 复访，276站后无新发版**） | 邮局分拣处不变：判定归Prometheus、投递归它，指纹去重/group_by攒批/路由树/三计时器降噪/inhibition根因扣症状/silence带到期扣信/gossip集群同步，窄而深只管Prometheus一路投递不判定不排班不跨工具聚合… |
| 377 | thanos-io/thanos 复访，277站后无新发版**） | 各分店照常记账总部档案馆收副本+总查询台不变：sidecar驻店抄送2h block上对象存储、store gateway阅览室、querier按replica标签去重、compactor单例做5m/1h降采样分档保留（独门件Mimir不降采样VM降采样企业版）、ruler全局规则、receive收货口，不夺Prometheus抓取告警权只扩容… |
| 378 | grafana/mimir 复访，278站后无新稳定版、3.3.0-rc.0在路上**） | 多租户指标银行总行不变：中央夺权remote_write寄账、distributor执法租户限额、Kafka传送带先确认后可查、ingester分户TSDB、compactor合并去重不降采样、ruler+Alertmanager总行规则部，与Thanos377站分店自治收副本分工不变… |
| 379 | VictoriaMetrics/VictoriaMetrics 复访，279站后无新发版**） | 一个账房顶一栋楼不变：单节点一二进制摄入存储查询vmui本地盘真相、集群三角色shared-nothing、vmagent边缘聚合、降采样多档保留LTS mTLS在Enterprise… |
| 380 | influxdata/influxdb 复访，280站后无新发版，3.11/2.x补丁线并行**） | 传感器流水账不变：设备推送line protocol同点覆盖、无UPDATE/DELETE靠保留期整批过期，3.x Rust Arrow+DataFusion+Parquet、WAL刷对象存储、last-value缓存，Core无compaction一次查询最多432个Parquet文件≈72小时长历史HA在Enterprise… |
| 381 | timescale/timescaledb 复访，281站后无新发版，公司Tiger Data**） | 给Postgres账房加时序抽屉柜不变：扩展非新库，hypertable按时间切chunk、exclusion只开相关抽屉、老chunk列存压缩仍可JOIN业务表、continuous aggregate只重算弄脏的桶、retention整抽屉扔、gapfill缺口显式化… |
| 382 | questdb/questdb 复访，282站后无新发版，HA/RBAC/TLS/自动分层在Enterprise**） | 交易所流水高速分拣线不变：指定时间戳是物理组织轴、时间分区+列式内存映射+SYMBOL字典编码、并行WAL乱序迟到归位、DEDUP KEYS吸收重发、SAMPLE BY/LATEST ON/ASOF JOIN/物化视图增量聚合，QWP+pgwire+ILP协议拼盘，Parquet/Iceberg/Arrow开放格式退出保险… |
| 383 | taosdata/TDengine 复访，283站后无新发版，开源含集群+Raft多副本+流计算+订阅，分级存储/加密/增量备份/表级权限在Enterprise**） | 每台设备一本流水账不变：一个采集点一张子表、同类设备挂超级表标签值只存一次、dnode内mnode/vnode/qnode-snode分工、三副本Raft、内核内置最新值缓存+流计算+订阅、taosAdapter必经单点；切治理运维件收费不切集群本体代价AGPL强copyleft… |
| 384 | ClickHouse/ClickHouse 复访，284站后无新线多线补丁并行**） | 按科目装订的账本不变：列存只读需要的列+高压缩+向量化聚合，MergeTree不可变part后台合并、稀疏主键索引ORDER BY建表定命运、物化视图预计算、TTL整块过期；新账是无新线本身+多线补丁并行，stable只支持最近三版LTS每年3/8月两条各一年跟版最勤… |
| 385 | duckdb/duckdb 复访支持到2027-10，285站后无新发版，1.4 LTS已EOL**） | 随身计算器不变：SQLite记业务账、DuckDB按科目拆开批量算总账，直查CSV/Parquet不导入、列存向量化零常驻进程内全信任；Sirius GPU扩展在2.0.1内小机器无GPU用不上，Scales分布式/Athena托管仍路线图（开源2027上半年）不为未发布件付账… |
| 386 | apache/superset 复访286站后无新稳定版，7.0.0仍RC**） | 不存货的橱窗层不变：自己不存业务数据图表定义翻译成SQL推数据源现取现摆、元数据库只存摆法与权限账本，慢先怪数据源权限面即数据面；新账=稳定版七个月未动主干活跃与发版脱钩（ASF大版本长平台期后一次大跳，7.0 breaking含Python3.10移除须3.11+云服务器不可跑/SQLAlchemy2.0/Selenium换Playwright/owner… |
| 387 | metabase/metabase 复访287站后无新发版**） | 自助餐厅厨房还是你自己的不变：点选构建器非技术同事自己查数查询推数据源现算、Models/Metrics薄语义层、单JVM比Superset四件套轻一个量级、付费墙切治理件… |
| 388 | getredash/redash 复访288站后无新发版，仓库2026-12-22仍有推送**） | 分析师共享查询本不变：查询是本体参数化复用、QRDS内存SQLite跨源join、定时刷新+阈值告警、结果缓存住元数据库，无行级权限/列脱敏/语义层权限只到数据源组，被收购关停托管社区志愿接棒一年约两版安全攒批… |
| 389 | lightdash/lightdash 复访**） | 菜谱写进代码仓库的餐厅不变：语义层不住BI工具里指标维度join权限写dbt或独立YAML同仓同PR同CI、Explore点选生成SQL推数仓现算口径定义一次喂看板/agent/MCP/嵌入、行列过滤免费AI/MCP/嵌入/SSO在Enterprise、star是dbt团队+Looker平替窄人群票… |
| 390 | evidence-dev/evidence 复访 | 一叠带活数据的稿纸不变：一页一个Markdown叙事+命名SQL+图表组件同页混排进git走PR、Core直连一个数仓原生方言现发SQL、validate发布前门卫、自托管只有共享Basic Auth治理件全在Studio、legacy一代教程大半过期先认年代… |
| 391 | cube-js/cube 复访另有1.6.x并行补丁线**） | 数仓门口统一翻译兼门卫不变：headless无脸、cube实体模型口径只写一遍、view门面藏底层、SQL/REST/GraphQL多出口、pre-aggregations存Cube Store匹配不打数仓、access_policy与模型同住三级权限对所有API生效、商业版卖脸与托管Core本体不切模型双向兼容退出干净… |
| 392 | dbt-labs/dbt 复访但stable渠道rollout到v2.0.18、OSS changelog列到2.0.20、2.1仍beta**） | 中央厨房换发动机分两种包装不变：model文件+ref()依赖图+只编译下推数仓+materialization成本策略+测试治静默错数，双代双发行版（v1 Python在1.latest、v2 Rust单二进制main，默认dbt专有产品许可/dbt-oss Apache-2.0，仓库源码开源≠默认完整二进制全开源）… |
| 393 | airbytehq/airbyte 复访，GitHub Releases页仍停v2.0.0认Helm chart/release notes；平台与连接器ELv2、Protocol/CDK/abctl MIT**） | 搬家公司+统一货单格式不变：只管EL不管T，连接器Docker镜像答spec/check/discover/read四问、统一AirbyteMessage信封，state书签增量、CDC才看得见删除普通游标全盲，平台调度室K8s+Temporal+Postgres 8GB起… |
| 394 | meltano/meltano 复访294站后无新发版，Cloud发布日志11–12月仍周更**） | 没有调度大楼的搬家队施工图全钉git不变：Singer tap/target一根管道、meltano.yml声明、Hub名册+lock定版合同、state书签target提交后才推进、无UI无调度无报警换单机cron可跑，MIT核心与Airbyte ELv2分界不变、variant才是真实维护单位… |
| 395 | dlt-hub/dlt 复访295站后无新发版**） | 随身搬运工+自动拆箱贴标签不变：住进Python进程的库不是平台，resource生成器吐dict、pipeline.run三段extract落package→normalize摊平拆表variant列→load落库失败可续跑，DuckDB本地验证换参数上生产，schema contract freeze治静默漂移，无UI无调度无报警换最轻部署，商业层dlt… |
| 396 | singer-io/getting-started 复访 | 搬家队共用的货单格式不是搬家公司不变：tap往stdout逐行吐SCHEMA/RECORD/STATE三类JSON、target从stdin落库、discovery先看货再签单任意组合M×N压M+N，STATE语义靠约定、硬删除增量全盲、新列未刷新catalog静默不流、stdout混日志整批作废… |
| 397 | debezium/debezium 复访297站后无新发版，官网18 source/26 sink**） | 守在账房门口抄流水的书记员不变：照抄WAL/binlog/change streams只追加流水账、删除看得见顺序是提交顺序，先一致性快照钉位点再续抄、增量快照分块、信封before/after/op/source+删除tombstone、offset书签at-least-once消费端幂等、outbox同事务发领域事件，复制槽磁盘炸弹/schema his… |
| 398 | apache/flink-cdc 复访298站后无新发版，仓库2026-12-23仍有推送**） | 搬家公司自带流水线不变：抄流水→transform/route加工→sink装车塌缩成一个Flink作业、YAML声明省Kafka中转状态只剩checkpoint一本账，整库同步分片route合并、schema evolution四档、exactly-once靠checkpoint对齐sink两阶段提交，代价先养Flink集群… |
| 399 | PeerDB-io/peerdb 复访299站后无新发版，仓库2026-12-23仍有推送**） | 两栋楼之间专线镜像队不变：并行快照钉时刻CTID切分区搬存量、守复制槽追WAL增量，目的地ClickHouse版本行+墓碑+FINAL读、目的地Postgres TOAST回填免REPLICA IDENTITY FULL，路线图收窄积极维护目的地只剩ClickHouse/ClickHouse Cloud/Postgres、QRep/XMIN与多目的地弃用… |
| 400 | apache/kafka 复访，支持线4.4/4.3/4.2，4.1/4.0已归档**） | 全公司共用一本流水账不变，账房开始兼营邮局窗口：topic分册key保序、消费组书签回放、acks/ISR可靠性开关、compaction留最新vs保留留历史、保留期是丢数据倒计时、分区数与key建时命运… |
| 401 | 四百站综合（SYNTHESIS-400） | 351–400 复访轮收成选型定版：五十家老店选型零翻案、账单全更新——跟版税有可命名形态（一年三千版/一天一版/周更必停站/一年两版/七个月卡RC/窄格十年一件，选型先认税种）、安全补丁密度是治理体温计（ntfy月月安全版 vs Keep/Redash/dlt带洞无补丁、OnCall归档星数在掉）、MCP/AI入口是全行业新开的同一扇门按钥匙面管（默认关只… |
| 402 | redpanda-data/redpanda 复访301站后无新发版，25.3已EOL**） | 同一本流水账换不用热身的账房不变，账房已改姓专有：Kafka协议兼容+单二进制+Raft每分区+thread-per-core，26.3换R2引擎（fencing/shapeshifting）跟进KIP-848（默认关），Kafka400站Share Groups补队列语义后差异化收窄到运维形态与尾延迟… |
| 403 | apache/pulsar 复访302站记5.0.1已过期，同批4.2.6，5.0 LTS主动支持至2028-10-05、安全至2029-10-05**） | 前台和仓库分开的快递公司不变：broker无状态前台+BookKeeper仓库+元数据登记簿、订阅模式选语义、多租户三级命名、仲裁写、平台件内置，运维税这一格最重… |
| 404 | apache/rocketmq 复访303站后无新发版，仓库2026-12-22仍有推送**） | 带保险柜与定时投递的业务快递站不变，现在给每个AI会话开临时小柜：事务半消息/顺序/延迟/重试死信本体，5.5 LiteTopic一会话一轻量topic（父topic内百万级子通道/自动创建/TTL清理/单队列保序/事件派发/订阅细到单client），柜台叙事往AI原生异步通信挪、A2A/MCP transport探索中按钥匙面管… |
| 405 | apache/artemis 复访304站记2.57.0已过期**） | 多语言接待的邮局分拣中心不变，五扇门全被撬一遍：五协议同一地址模型/journal+paging/duplicate detection/HA/可嵌入不变；新账=2.58.0一次修17个CVE（2 High/9 Important/5 Moderate/1 Low）把多协议面=多攻击面变清单——每协议解码器未认证DoS（OpenWire帧分配/STOMP不终… |
| 406 | rabbitmq/rabbitmq-server 复访305站后无新发版，4.4社区支持到2027-07-31、4.3到2027-01-31**） | 邮局分拣中心不变，信箱开始会自己扣信：exchange路由/消费即删/可靠性三段开关/quorum多数决维持；4.4三种扣信收进quorum本体不用TTL+DLX拼延迟队列（delayed message生产者定投递时刻先落账到点可领计入长度上限、delayed retry消费者退避、deferred message按token寄存等前置齐了显式取回顺序重排… |
| 407 | nats-io/nats-server 复访306站后无新发版**） | 村口大喇叭+隔壁档案室不变：core广播at-most-once不留档、JetStream按需开、leaf边缘断网本地照常、单二进制约20MB可嵌入，仍是消息格唯一装得下小机器的整机；Kafka400站长队列语义、RabbitMQ406站长延迟寄存后差异化收窄到默认不留档+边缘+体积… |
| 408 | zeromq/libzmq 复访307站后无新发版，各发行版仍打包4.3.5叠补丁号**） | 没有邮局的信件系统不变，信箱长在自己家墙上：库不是服务模式即拓扑、无持久化无确认进程死信没、HWM背压与慢加入者、默认明文CURVE可选；新账一=无新发版本身+旧版在野事故（2026-11-21 Chainflip验证者网络被攻破损失约1260万美元，注册验证者拿连接权后利用libzmq use-after-free进程内执行拷走金库密钥分片，该洞4.3.3… |
| 409 | nanomsg/nng 复访，1.12.x线并行至1.12.5发行版多仍1.12.4**） | 没有邮局但每封信有独立窗口不变，窗口开始记账、门锁换后量子：context多状态机并发/AIO线程池/survey-bus独有/REQ自带重发/丢弃策略按模式写死/无持久化无确认维持… |
| 410 | eclipse-mosquitto/mosquitto 复访309站后无新发版，2.0线2.0.23同日，仓库12-10仍有提交近12个月约439 commits/12人**） | 小区传达室布告栏不变，这次查门锁：retained最新状态/LWT遗嘱/持久会话三家具与QoS价目表（实际交付取min、QoS2多半误用）、单机无集群bridge非高可用维持… |
| 411 | emqx/emqx 复访；310站后12月多线补丁波6.2.4（2026-12-11）/e5.10.6（12-08）/6.0.5（12-07），当前LTS线6.3.3（2026-11）支持至2029-09-02**） | 全国连锁传达室总部不变，这次查信任名单与分店执照：无主集群共享会话/规则引擎+数据集成+Dashboard三间屋子/协议网关维持；新账一=许可边界具体化且修正310站（任意多个独立单节点生产免费、集群>1节点商业许可、托管/嵌入第三方不覆盖、每版四年后转Apache-2.0… |
| 412 | vernemq/vernemq 复访311站后无新发版，仓库12月仍有提交**） | 没有总部的连锁传达室不变，规矩靠插件挂牌：无主集群会话订阅全网共享、扩展靠Erlang/Lua/webhook/文件钩子、无EMQX规则引擎/数据集成/Dashboard三间屋子，源码Apache-2.0集群免费官方二进制/镜像EULA商业订阅自编译才纯Apache切成品分发权不切集群规模维持… |
| 413 | hivemq/hivemq-community-edition 复访312站后无新发版，上一版2026.5为2026-05-27间隔约六个半月**） | 企业大楼地基装修队自带不变：单节点MQTT 3/5全特性+文件持久化、认证授权集成监控靠Java Extension SDK扩展填空、Embedded Mode嵌Java应用独有格、集群/HA/Control Center/Bridge在Enterprise，四家单节点免费集群收费线未动… |
| 414 | moscajs/aedes 复访**） | 传达室柜台模块装进自己的大楼不变：库不是守护进程handle(stream)挂已有流服务器、钩子即认证授权查自家库、persistence/emitter可插拔MIT集群也免费零件自备、默认开门内存默认静默蒸发打包代际陷阱（aedes-cli/Docker仍1.x依赖线）维持… |
| 415 | bytebeamio/rumqtt 复访/rumqttd仍0.20.0（2025-09），main 2026年仅2026-05-01一个提交、open PR约88/issue约107**） | 同厂对讲机与传达室不变，传达室只会老方言：rumqttc客户端MQTT 3.1.1+5、rumqttd broker只3.1.1无共享订阅/消息过期/主题别名、auth明文表无主题ACL、console3030/metrics9042管理口、0.x双线独立发版维持… |
| 416 | mochi-mqtt/server 复访315站后无新发版，release/2.8.0分支2026-09在修未转正**） | Go大楼传达室规矩全靠挂牌钩子默认谁都不让进不变：deny-all/Auth账本/钩子叠加改包/inline client/单节点无集群/持久化靠钩子自备维持，仍是MQTT格默认最安全内嵌件… |
| 417 | DrmagicE/gmqtt 复访约四年无发版，主干最后推送2026-04-05八个多月无动静，316站后无新发版**） | 类比不变：Go大楼里的传达室老店长半退休——hooks19个细粒度+plugins粗粒度双层扩展、auth插件默认不启用=匿名全通、ACL自写hook、会话默认内存持久化只有Redis、federation明说experimental从未上生产、管理口多… |
| 418 | halfgaar/FlashMQ 复访317站后无新发版，预告的1.28.0核对日未发布**） | 类比不变：多窗口并行办业务的传达室还认老工牌——多线程分片、直读Mosquitto password/ACL文件、加载Mosquitto v2插件、无集群bridge非集群、单插件ABI绑版本、危险字符默认关… |
| 419 | Kong/kong 复访318站后无新发版无3.10 tag，企业线3.17.0.0（2026-12-21）**） | 类比不变：大楼前台+安检流水线——作用域最具体只跑一份、阶段+优先级、DB-less YAML进git、Admin API 8001无内置登录只走私网；新账：3.9 sunset支持2026-12-12已过期、公告列OSS unsupported，停线从趋势变日历事实… |
| 420 | traefik/traefik 复访319站后无新发版，3.7.23/2.11.67同批安全更新，3.0–3.6已EOL不打补丁**） | 类比不变：会自己看门牌登记的传达室——Provider发现即配置、exposedByDefault默认true、api.insecure雷、优先级=规则长度、ACME单机账、docker.sock≈宿主控制权… |
| 421 | apache/apisix 复访320站后无新发版**） | 类比不变：前台盯着同一块中央公告板（etcd）——watch热投影/standalone YAML进git/Admin API 9180整网关钥匙/插件全开源同进程同权限/只支持最新线月级跟版… |
| 422 | envoyproxy/envoy 复访321站后无新发版，1.41.0 Pending预计2027-01-19，支持线1.37–1.40**） | 只听调度室耳机的传达员：xDS合同/过滤器链顺序即语义/Admin无认证/控制面默认可信不变；1.40本体账补齐HTTP/3与QUIC转stable、X25519MLKEM768后量子进默认曲线、mcp_router默认不转发authorization逐后端显式开、bzlmod构建税，1.40.1漏distroless信任根清理认1.40.2… |
| 423 | haproxy/haproxy 复访322站后无新发版，生产LTS线3.4.11支持到2031-Q2**） | 只做分诊不看病的急诊分诊台：frontend→backend池、mode tcp/http、健康检查fall/rise防抖、stick-table记账限流、runtime drain、maxconn排队不变，开源版完整不切功能… |
| 424 | caddyserver/caddy 复访323站后无新发版，2.12.0-beta1仅里程碑收PR未发版**） | 自动办证的智能门禁配无锁控制室不变：自动ACME/HTTP跳HTTPS/Caddyfile适配器JSON真身/Admin 2019无认证默认回环/on-demand必配ask/trusted_proxies显式/数据目录进备份… |
| 425 | nginx/nginx 复访324站后无新发版，官方ACME模块仍0.4.2**） | 五星级酒店门卫团队自带办证窗口不变：master/worker事件循环/location优先级即语义/proxy_cache·limit_req家具/被动健康检查/ACME opt-in无DNS-01… |
| 426 | webserver-llc/angie 复访325站后无新发版**） | 原门卫团队另开酒店不变：配置drop-in、统计API+Prometheus+Console Light、ACME三验证通配符、least_time EWMA、slow_start/drain… |
| 427 | freenginx 复访326站后无新发版，主仓12-21仍有提交**） | 原门卫队长另开酒店不变：配置drop-in、无柜台无PRO无CLA、家具不添、bus factor单人、安全账本开发者自己记；新账：nginx 12-09六CVE批六天跟上但CHANGES只标一个Security其余Bugfix，披露分级差异同批对照，盯CVE编号的扫描会漏修复、跟版读CHANGES全文… |
| 428 | alibaba/tengine 复访327站后无新发版，仓库12-21仍有更新**） | 双十一酒店门卫部不变：装备最全（主动健康检查/一致性哈希/least_time/sticky/Lua/xquic HTTP3/Tongsuo国密NTLS/zstd/CONNECT/过载自保/ingress动态）、配置100%兼容、内部自用无柜台… |
| 429 | openresty/openresty 复访328站后无新发版**） | 门卫每人配对讲机编程终端不变：阶段钩子/cosocket协程挂起/worker本地VM与shared_dict分层/同进程同权限/整包版本认组合拳；新账：内核滞后具体化——1.31.9.1内核nginx 1.31.9，nginx 12-09六CVE批已进1.31.11且Angie/freenginx/Tengine五六天跟上，核对日OpenResty无新版承… |
| 430 | apache/httpd 复访329站后无新发版，2.4唯一维护线**） | 老牌百货大楼不变：MPM三选一/mod_*柜台模块/.htaccess下放配置权、无企业版无柜台、HTTP/3只在trunk；新账：2.4.72十四CVE构成补齐（1 critical mod_http2缺同步堆破坏须HTTP/2+反向DNS查询双条件、mod_ssl鉴权绕过UAF，四周内第二个mod_http2 critical）、Debian/Ubunt… |
| 431 | lighttpd/lighttpd1.4 复访330站后无新发版，GitHub镜像仓12-17仍有更新**） | 一人看整栋楼的值班室不变：单进程单线程事件驱动、条件配置中央集权无.htaccess、模块顺序即语义、FastCGI一等公民、无HTTP/3无内置ACME；新账CVE-2026-152877（12-15公开，CVSS4.0 8.7）mod_webdav畸形Timeout头LOCK死循环挂死单事件循环，十天上游无1.4.86、GHSA仍Unreviewed p… |
| 432 | h2o/h2o 复访 | 为新协议修的赛道不变：HTTP/2优先级重排+103 Early Hints+Cache-Digest、HTTP/3 experimental自研quicly/picotls、YAML不兼容、mruby 399委托、libh2o嵌入Fastly CDN引擎… |
| 433 | mholt/caddy-l4 复访332站后无新tag，experimental/非官方/breaking明牌不变**） | 智能门禁加装分拣台不变：首字节嗅探不拆信、SNI/ALPN passthrough、443接管让位8443、无匹配关连接、PROXY protocol两端认；新账：修复在master不在tag——QUIC matcher在ClientHello跨两个QUIC Initial包时漏读SNI（v0.1.3可复现20/20落普通Web监听），修复提交83261ed… |
| 434 | go-gost/gost 复访333站后无新发版，仓库2026-12-19仍有推送**） | 万能转接头工厂不变：listener+handler/connector+dialer正交拼装、chain→hop→node、selector摘死节点、无认证公网入口=开放代理、Web API钥匙面… |
| 435 | fatedier/frp 复访334站后无新发版，仓库2026-12-24仍有推送**） | 公网转接台不变，这次查前台核对工牌前给陌生人开了多少等候室：frps公网、frpc内网拨出登记、tcp/udp/http/https/stcp/xtcp分工、token+allowPorts+面板回环三件套维持… |
| 436 | djylb/nps 复访335站后无新发版、最后提交停2026-12-06**） | 带前台柜台的转接中心不变，柜台即配置真相被攻破等于全部隧道接管；新账一=发版节奏周更骤停（0.35.4→0.35.8三周五版后约十九天无提交，单维护者产能单点、安全修复不假设周内必修）；新账二=0.35协议重构迁移痛实证（issue #387：0.34升0.35.8后P2P全失败、官方launch命令连不上，自家升级也不平滑按换产品演练）… |
| 437 | rathole-org/rathole 复访336站后无新发版，最后提交停2026-08-23加nix flake，近12个月仅1提交**） | 只开小窗的转接台不变：只转TCP/UDP、服务端bind/客户端local配置拆分、token强制逐服务、未声明端口不开、Noise/TLS/WebSocket传输、热重载；新账一=无新发版本身即维护账定版（三年无tag一年一提交，钉v0.5.0吃2023依赖树、钉commit自构建等于自己当发行版，无专属CVE/GHSA无独立审计条数低测审计注意力）… |
| 438 | ekzhang/bore 复访，未归档，Rust，MIT，最新仍v0.6.0（2025-06-09）337站后无新发版，最后推送停2026-02-04**） | 临时借公网门牌号不变：随机领端口、控制口7835、UUID配对、进程亡隧道亡、secret只验身份不加密、只TCP无域名无面板；新账一=公共中转滥用磁铁（bore.pub 2026-05被DEEP#DOOR后门当C2、进Quad9等14+威胁名单被ISP DNS拦issue#104、维护者考虑关停且明说定期重启不为持久部署issue#170、故障手动重启dr… |
| 439 | ngrok 复访338站后无新发版**） | 租来的全球前台附调试录像机不变：agent内网拨出登记endpoint、固定dev domain、Traffic Policy边缘安检、Inspector看请求一键replay、默认公开先上锁、TLS边缘终止明文可见… |
| 440 | cloudflare/cloudflared 复访339站后无新发版，只支持一年内版本**） | 全球前台的内线电话不变：连接器内网拨出、源站零入站、默认公开先上Access、TLS边缘终止、token钥匙、免费边界在条款（隧道每账号1000条、Access免费50人付费$7/人/月、请求体100MB上限）… |
| 441 | tailscale/tailscale 复访340站后无新发版，聚合站v1.106.8与官方changelog对不上不采信**） | 加密通讯录+自动拨号不变：协调面只发公钥端点ACL、数据面WireGuard直拨、DERP/Peer Relay转密文、账号即钥匙；新账一=后量子混合静默回退（v1.106.3起双方≥1.106才加ML-KEM-768，任一旧版回经典照通，验收看status hybrid-pq标记不看版本号）… |
| 442 | juanfont/headscale 复访、v0.30.0-beta.1仍预发布，341站后无新发版**） | 通讯录出版社搬回家不变：单tailnet、官方客户端改login-server、注册/分IP/netmap/ACL/MagicDNS自建、DERP默认借官方公共中继… |
| 443 | netbirdio/netbird 复访距0.85.2仅七天**） | 出版社总机话机同一家不变：Management登记处+Signal总机+Relay备用转接台+自有客户端，私钥不出本机直连优先Relay转密文，默认All→All全通自己收口、Networks默认拒绝、setup key限次限期限组、exit node Block LAN、合并服务端仍要独立落点+域名+Docker+2GB跟版税、Community无HA… |
| 444 | zerotier/ZeroTierOne 复访343站后无新发版**） | 云端虚拟交换机+物业登记处+全球转接站不变：异地同虚拟以太网段广播组播非IP协议独占格、授权才放行、flow rules收口、登记与转接分离、默认全通、按设备计价、identity.secret即钥匙… |
| 445 | slackhq/nebula 复访344站后无新发版，master/nightly已在1.13线**） | 自己当发证机关灯塔只指路不变：无在线协调面、身份自签证书（IP/groups/unsafe网段盖章）、lighthouse只发现不经手流量、Noise双向验证书直连relay转密文、隧道防火墙默认拒绝按证书组… |
| 446 | WireGuard/wireguard-go 复访 | 对讲机频道焊死不变：固定套件不协商、公钥即身份、cryptokey routing一张表干认证/授权/路由、静默零回复、漫游跟随；v2仍停2026-12-02邮件列表开始调研（截至12-18归档无设计稿/算法/补丁、协议页仍v1，假v2新闻认一手源）… |
| 447 | OpenVPN/openvpn 复访/2.6.24（2026-12-16）双线**） | 老牌传达室钥匙串自己管不变：tls-crypt共享钥匙先挡门外+证书互验两段门禁、Easy-RSA一人一证CRL吊销、CCD按CN专属push、tun三层正解/tap二层桥接、DCO四条件不满足静默回落用户态、CE全功能柜台在Access Server管理面… |
| 448 | strongswan/strongswan 复访，最新稳定仍6.2.0（2026-12-07）347站后无新发版**） | 只谈判不搬货的外交官不变：charon IKE谈判、内核XFRM搬货、policy未匹配明文直走须drop兜底、swanctl现代形态、提案写死、ML-KEM显式点菜、6.2十CVE… |
| 449 | libreswan/libreswan 复访348站后无新发版**） | 红帽大楼驻场外交官钥匙存NSS保险库不变：pluto只谈判SA装内核XFRM、ipsec.conf三层继承、IKEv1/IKE-over-TCP默认关显式认账、FIPS地基… |
| 450 | openconnect/ocserv 复访349站后无新发版，1.6.2未发布**） | 思科大楼开源门房双通道值班不变：CSTP/DTLS、三进程分权凭据只进sec-mod、认证货架、restrict-user-to-routes防火墙执法、积分封禁… |
| 451 | 四百五十站综合（SYNTHESIS-450） | 402–450 复访轮下半场收成选型定版：四十九扇门选型零翻案、门锁全更新——可选入口/兼容面/多租户面即攻击面逐端点执法（Artemis五协议/Pulsar跨租户/frp pre_check/APISIX注解注入）、确认成功≠语义正确且拒绝≠无副作用（QoS2静默丢弃/拒绝删他人队列/吊销不落blocklist/嗅探静默错路由，验收打真实流量查生效侧）、失… |
| 452 | langgenius/dify**） | 整栋写字楼：Workflow/Chatflow/Agent节点图同一引擎、知识库RAG一等部门、模型与工具全插件化市场分发、Human Input人工节点、应用发布即网页+REST API+MCP三投影、DSL（YAML）定义进git但私有格式迁出重写… |
| 453 | infiniflow/ragflow，1.0.0为Go重写**） | 专攻难啃文档的档案馆：DeepDoc版面分析+OCR+表格识别先把多栏PDF/扫描件/Excel读懂、模板化切块（问答/表格/论文/法律）切块可视化可人工干预、全文+向量多路召回融合重排、引用可溯源到块、Knowledge Compilation编译Wiki/图谱/思维导图、Agentic Retrieval四档多轮凑证据… |
| 454 | open-webui/open-webui**） | 自家开的ChatGPT前台：不产模型后厨随便换（Ollama本地+OpenAI兼容云API混搭多模型对比）、会员体系是真功夫（RBAC角色组逐资源权限/SSO OIDC·LDAP·SAML/SCIM/API key社区版免费全含无人数上限、审计日志默认关须显式开、首注册者自动管理员）、知识库RAG（13向量库/混合检索重排，解析深度不如RAGFlow）、扩展… |
| 455 | langchain-ai/langgraph，JS版独立仓**） | 带存档点的流程图：节点读状态交部分更新、每键reducer定合并（覆盖/追加/add_messages同id替换）、Pregel式super-step并行步边界存档、checkpointer按thread_id存快照换崩溃恢复+会话记忆+时间旅行fork、interrupt()节点内任意点暂停存档等人Command(resume)原地醒（恢复时中断节点从头重… |
| 456 | crewAIInc/crewAI，90天20+版发版极密**） | 剧组拍戏：Agent人设三件套role/goal/backstory拼系统提示词、Task合同description+expected_output+context显式接线、Process只有sequential（顺序固定最便宜）与hierarchical（经理模型分派+验收多一层成本多一个分错活的点）、guardrail验收函数版才算数自然语言版是演员自打… |
| 457 | microsoft/autogen，2026-04 maintenance、2026-10 README archived、2026-12-01 GitHub归档只读，官方明说无bug/安全修复与支持**） | 圆桌会议室散会了：多agent开会聊天鼻祖，0.2 ConversableAgent同步互调+TERMINATE暗号，0.4三层重写（core actor运行时send=RPC/publish=topic广播跳过发送者、agentchat高层团队、ext模型与执行器）代码不兼容认代… |
| 458 | vllm-project/vllm，两三周一版多带breaking**） | 多人拼车调度站：PagedAttention把KV cache切16 token一页按需领（借虚拟内存，省显存=涨并发）、连续批按decode步排座完成即离场+chunked prefill不饿死decode、自动前缀缓存相同系统提示块共享免重算、满座抢占低优先重算… |
| 459 | sgl-project/sglang，1.0.0于2026-12-04发布**） | 记得住熟客的拼车调度站：RadixAttention把KV cache挂前缀树（最长匹配复用、LRU摘叶子、cache-aware调度与路由派给命中worker，共享前缀越长赢越多、无共享前缀招牌不成立）、结构化生成一等公民（JSON/regex/grammar编译FSM每步掩码构造上合法、xgrammar近零开销、前端语言gen/select/fork）、… |
| 460 | Mintplex-Labs/anything-llm**） | 开在自己电脑上的资料室：Desktop单人免账号内置llama.cpp引擎+embedder拖文档即聊、Docker单容器2GB地板多用户/API/embed、Cloud托管同代码三形态… |
| 461 | lobehub/lobehub非OSI，最新稳定v2.3.11（2026-12-20）周更**） | 给AI团队当运营经理的办公室：agent是持久员工（身份/模型/知识库/MCP工具/白盒可编辑记忆），Schedule排班、Tasks看板、Groups并行、Pages共享上下文、bot进Slack/Discord/飞书/QQ/微信群上班，v2.3.10 chat mode退役agent默认+公开REST API+设备shell须显式授权… |
| 462 | ChatGPTNextWeb/NextChat后约17个月无发版，main最后提交2026-10-20**） | 口袋里的折叠桌：无账号无服务器数据库、记录只存浏览器本地（可选Upstash/WebDAV同步），服务器只验共享口令CODE+拿环境变量里十几家key转发，Vercel一键/Docker一行/Tauri约5MB、空载约42MiB四家最轻，fork率约65%是一键部署人人fork的形态票… |
| 463 | CherryHQ/cherry-studio发版极密**） | 自己书桌上的全能工作台：Electron桌面一个窗口装下60+服务商模板+本机Ollama/LM Studio、多模型同题对照、300+预置助手、知识库（可不设嵌入先BM25关键词检索跑通）、翻译/绘画/小程序/MCP/技能，v2收拢智能体+频道（微信/飞书/钉钉/QQ/Telegram等收发）+定时任务，v2.2.5起本地Claude Code/Codex… |
| 464 | janhq/jan后约两月无新发版**） | 自带发电机的离线小屋：Tauri桌面一个安装包装下聊天前台+内置llama.cpp引擎（0.8.5起编译进应用独立worker，Apple Silicon另有MLX）+模型Hub（HF GGUF下载、硬件适配标签Fits/May be slow/Won't fit、量化三档）+本地OpenAI兼容API server（127.0.0.1:1337）+MCP宿… |
| 465 | nomic-ai/gpt4all后约22个月无新发版、主干2025-05-27后无提交，未归档无弃用横幅**） | 最早开张的离线小屋，招牌还在灶台凉了：2023年把普通笔记本离线跑大模型+LocalDocs对自己文件提问做成大众产品，桌面聊天+模型目录一键下载+本地嵌入检索带出处+本地OpenAI兼容API（127.0.0.1:4891默认关）+Python SDK+JS代码解释器，免账号免key CPU可跑，隐私默认对（Datalake默认关、远程接线显式）… |
| 466 | oobabooga/text-generation-webui后约七个月无新发版、最后代码提交约2026-06-01，未归档**） | 不是前台是整间实验室：自己就是推理引擎，五台仪器换着用（llama.cpp/ik_llama.cpp GGUF、Transformers全精度、ExLlamaV3 EXL3、TensorRT-LLM，不重启换模型换后端，AutoGPTQ/AutoAWQ/ExLlamaV2已退役loader清单有半衰期），采样参数/提示模板/instruct-chat三模式全… |
| 467 | browser-use/browser-use**） | 雇会写代码的代办员：1.0重写删掉0.x编号元素清单引擎，模型在常驻Python REPL里写代码直连CDP、看输出再调整、finish收工（Pydantic AI循环+browser-harness浏览器层），与sun写代码操作工具同构… |
| 468 | mem0ai/mem0 | 外包记事员只管记和查不管整理：add一次LLM调用蒸馏独立事实嵌入存向量库、search混合召回（语义+关键词+实体加分）塞回提示词，agent本人不管理记忆，库/自托管服务器/托管Platform同一API… |
| 469 | letta-ai/letta | 自己记日记自己整理书架的员工：记忆属于agent本人自读自写自改，MemGPT分页思想（常驻core blocks+archival向量+recall消息）2026年换MemFS——每agent一个git仓Markdown文件、根文件每轮进提示子目录按需开、每次编辑一commit、pre-commit守上下文预算、后台dreaming子agent整理… |
| 470 | upstash/context7 | 图书馆现查柜台书库不在你家：resolve-library-id换目录号+query-docs按版取片段两只读工具，远程MCP/本地stdio/ctx7 CLI+Skills/REST都打同一托管后端本地装的只是窗口；version钉版不传吃最新可能未发布文档，新鲜度按热度1/15/30/45天当次吃旧拷贝… |
| 471 | microsoft/playwright-mcp | 遥控器配结构化节目单不是代办员：无障碍树快照带角色+名字+编号引用点名操作，不用视觉模型不猜坐标可diff可断言，代价复杂页快照长吃上下文（browser_find/depth限深/移动仿真瘦身，官方推荐token敏感编码agent优先CLI省电模式）… |
| 472 | oraios/serena+SolidLSP MIT拼盘，v2.1.0于2026-10-19**） | 零件柜按编号取货不是整仓搬进上下文：本地语言服务器（40+语言）索引符号表，find_symbol/overview/references精确导航、replace_symbol_body/rename按符号下刀，省token准引用；双后端免费LSP/JetBrains插件$5/月多move/inline/调试… |
| 473 | firecrawl/firecrawl | 罐头厂不是猎手：递URL交回干净Markdown/JSON、map先列全站URL再crawl整站装罐、search搜完把正文一起给、interact/agent云端浏览器；引擎瀑布fetch→Playwright→文档解析→Fire-engine（反爬/截图/actions云端独占，开源栈只有前两级自托管硬站不是同一产品）… |
| 474 | unclecode/crawl4ai | 自家厨房的罐头机不是罐头厂：pip装库AsyncWebCrawler在自己进程驱动Playwright三浏览器交回干净Markdown/fit_markdown（BM25/Pruning只留相关段）/结构化JSON，内容不出机无每页账单，代价浏览器代理反爬跟版自养、硬站无Fire-engine层啃不动… |
| 475 | docling-project/docling | 档案馆专业装订工不是复印机：版面模型分区定阅读顺序+TableFormer逐格重建表格合并单元格+扫描页OCR可换引擎，或Granite-Docling 258M VLM看整页吐DocTags，双流水线汇到统一DoclingDocument文档树每元素带页码+bbox出处可回溯，导出Markdown/HTML/无损JSON/DocTags… |
| 476 | microsoft/markitdown | 便利店复印机不是装订工：几十MB无模型一条命令把PDF/Office/HTML/CSV/ZIP/EPUB/图片/音频/YouTube复印成LLM吃的Markdown，结构保留版式不保真，扫描件无文本层复印白纸不做OCR… |
| 477 | opendatalab/MinerU，最新稳定mineru-4.4.6于2026-12-13**） | 中文论文专科医院三档门诊：专治双栏论文/LaTeX公式/跨页表格/扫描讲义，4.0起Flash读文本层/Basic小模型CPU/Standard·Advanced上MinerU2.5-Pro 1.2B VLM… |
| 478 | PaddlePaddle/PaddleOCR**） | 一栋楼三间诊室招牌还是OCR：PP-OCRv6行级识别（单模型50语言、1.5M–34.5M参数CPU可跑、交文字行+框+置信度）、PP-StructureV3坐标级结构（小模型接力、细到表格单元格坐标、CPU约11–18秒/页、默认文字模型仍v5须手动换v6）、PaddleOCR-VL-1.8整页理解（0.9B VLM、OmniDocBench v1.6约… |
| 479 | bilibili/GPT-SoVITS、V5进main无tag微调未验证**） | 五秒试音一分钟签约：约5秒参考音频零样本合成、约1分钟标注音频微调签下专属音色，GPT语义token+SoVITS声学两段式，中英日韩粤五语跨语言克隆；版本两条支线非爬梯——经典家v2ProPlus天花板对平均质量音频宽容约6GB显存推理，flow家v3/v4/v5只在干净48kHz素材+大显存才赢；参考音频硬门限3–10秒… |
| 480 | QwenAudio/CosyVoice | 同声传译员不是配音演员：双向流式文本进音频出延迟低至150ms、9语言+18+中文方言跨语言零样本克隆、Instruct指令控方言情绪语速音量、发音修补拼音/CMU音素钉死多音字、内置文本规范化+RAS防长句复读，生产TTS四翻车面各给显式接口… |
| 481 | fishaudio/fish-speech、S2-Pro权重Research License只许非商用、S2.1/S3 Pro只上云权重不公开**） | 剧团导演不是配音员：剧本内自然语言标签导戏、多角色一场戏一次出、Drama 3多轮导演修订+局部换词infilling、S2-Pro约100语言10–30秒参考零样本克隆；代价装下而非算得动——Drama 3官方FP8权重41.5GB要48GB显存、社区INT4约22GB地板24GB、S2-Pro官方口径24GB显存，小机器无GPU本地形态基本出局… |
| 482 | hexgrad/kokoro仓2025-08后无推送，权重v1.0（2025-01-27，8语言54音色）/v1.1-zh**） | 随身收音机不是配音演员：82M参数权重约327MB、ONNX量化约92MB，StyleTTS 2解码+ISTFTNet无扩散，普通CPU比实时快24kHz输出，54预置音色风格向量可加权混合；不能克隆无说话人编码器、参考音频长不出新音色… |
| 483 | RVC-Project/Retrieval-based-Voice-Conversion-WebUI最后推送2026-08-04，2024–2025静默两年后一版复活，底模仍2023年v2、许诺的RVCv3未发**） | 换嗓子不换台词：真人演节奏情绪、模型换音色，约10分钟干净录音训专属嗓子；检索式招牌——训练特征存faiss索引、HuBERT抽内容逐段top1检索替换源特征压音色泄漏，index_rate 0.5–0.8平衡（1.0零泄漏但音质锁死训练集上限），RMVPE/FCPE抽音高+VITS声码器；数据质量门槛高于时长（单人无伴奏同麦同环境10–50分钟）… |
| 484 | modelscope/FunASR | 中文听写车间不是单个耳朵：识别/VAD切段/标点/说话人/情感事件各是独立工位AutoModel自己拼，任务/权重/运行时三维分开选、选错不报错只给差结果；三代耳朵Paraformer-zh 220M非自回归带时间戳中文生产默认（流式另有streaming权重+分块cache）、SenseVoiceSmall 234M五语+情感事件CPU/GGUF端侧、Fu… |
| 485 | m-bain/whisperX | 字幕对齐师傅不是新耳朵：VAD切段减幻觉+攒批、faster-whisper批推理约70倍实时（large-v2显存<8GB）、wav2vec2强制对齐给逐词时间戳（时间戳不靠ASR自报靠第二模型拿文本回音频对）、pyannote diarization贴匿名说话人标签、srt/vtt/json输出+行宽行数攒cue+逐词高亮… |
| 486 | facebookresearch/demucs，原仓2025-01-01归档、fork v4.1.0于2026-07-11只修重要bug无新功能**） | 拆歌老师傅已退休：HTDemucs双U-Net波形+频谱两看法Transformer跨域对账，交回vocals/drums/bass/other四轨44.1kHz WAV（MUSDB HQ SDR 9.00dB、ft微调版9.20dB约4倍慢、6s多guitar/piano但piano串音伪影官方明牌）… |
| 487 | Anjok07/ultimatevocalremovergui UVR | 拆歌综合商场刚翻新：RoFormer/MDX-Net/SCNet/Demucs/VR多架构一栋楼，Download Center模型目录把黑话变货架标签、加权Ensemble多模型混合、Finished Results试听台先听后存、14件Audio Tools+UVR_CLI批处理、七语言含简体中文；安装按显卡四包选错先提示、无卡CPU慢跑… |
| 488 | harry0703/MoneyPrinterTurbo，桌面版v1.3.12起打包Python+FFmpeg、官方PyPI包mpt同名包第三方维护**） | 流水线工厂印初稿不是钞票：LLM编剧写脚本抽搜索词→Pexels/Pixabay/Coverr库存或文生视频采购→Edge TTS免费配音→TTS时间戳或faster-whisper字幕→FFmpeg裁循环素材烧字幕混BGM交9:16/16:9/1:1成片，四入口桌面版/WebUI8501/API8080/CLI批量manifest上限100条… |
| 489 | remotion-dev/remotion | 印刷厂活字版不是剪辑台：视频=React组件、画面是帧号纯函数frame->pixels，useCurrentFrame/interpolate/spring/Sequence/Composition，headless Chrome逐帧截图FFmpeg装订… |
| 490 | heygen-com/hyperframes，Apache-2.0**） | 分镜纸就是一张网页不是剪辑台：一支视频=一个index.html，元素带data-start/data-duration/data-track-index，GSAP/CSS/Lottie/Three.js可seek动画时间线paused注册window.__timelines，无构建步浏览器直接预览，headless Chrome逐帧seek截图FFmpeg… |
| 491 | Wan-Video/Wan2.2 | 两位画师轮班不是剪辑台：A14B双专家按信噪比换班（高噪声定布局/低噪声修细节，各约14B总参约27B每步激活14B，按去噪进度分工非内容路由），T2V/I2V-A14B官方单卡80GB… |
| 492 | Comfy-Org/ComfyUI 复访，GPL-3.0**） | 开放厨房门口新开收费外卖窗口+楼上出租灶台：节点图/DAG指纹缓存/工作流内嵌配方不变，生态重心定版（A1111没挂停业牌的功能冻结）；Partner Nodes约344/1065内置节点是闭源模型收费窗（GPT Image/Kling/Seedance等，211 credits≈$1，Kling五秒约$1.12，提示词图片出机，--disable-part… |
| 493 | AUTOMATIC1111/stable-diffusion-webui，dev分支仅修安装（最近2026-03）**） | 停产的全自动洗衣机：旋钮表单（txt2img/img2img/重绘/放大）当年把SD搬进浏览器，扩展与LoRA存量、infotext内嵌配方、/sdapi/v1是真遗产；但模型面冻结SD1.5/SD2/SDXL、Flux等新架构不原生支持，单人无柜台停摆… |
| 494 | lllyasviel/Fooocus后无代码提交、最后提交2025-09-02**） | 傻瓜相机只剩快门：一个提示词框、参数全自动（离线GPT-2扩写+277风格、性能档位即参数包快档自动挂LoRA、预置绑checkpoint首启下约9.5GB），真本事在inpaint patch挂普通SDXL重绘（已被ComfyUI插件/Krita收编，工具死零件不死）；4GB显存+swap低门槛是卖点… |
| 495 | mcmonkeyprojects/SwarmUI、master持续活跃（2026-12-19）**） | 前台接待+调度室、后厨还是ComfyUI：Generate表单自动拼工作流、Comfy Workflow页留原始节点图（藏参数但留门，区别于Fooocus删参数）；模型面跟ComfyUI走（Flux/Wan/LTX-2等，架构元数据标错静默出怪图）；Grid Generator参数对照墙+预置；多卡多机后端排队派单不拼显存… |
| 496 | invoke-ai/InvokeAI，2022-08建仓**） | 带图层画布的修图工作室不是流水线车间：生成不是终点，画布上涂抹重绘/扩图/控制层/文字、图层非破坏性可撤，节点工作流退居可复用流水线、boards管资产；v7（2026-12-06约790 PR史上最大版）标签页拆成widget工作台、Projects把画布+设置+工作流+boards打成.invk单文件自动保存、画布引擎重写（图层组/16混合模式/矢量层/… |
| 497 | huggingface/diffusers | 零件标准件厂不是成品店：pipeline整机装配+scheduler去噪节奏+model零件三件套可拆可换，model_index.json清单装配，Hub 30,000+ checkpoint共用格式，InvokeAI等店面建在它上面14,000+仓库依赖… |
| 498 | kohya-ss/sd-scripts | 裁缝铺打版台不是成衣店：冻结底模只训低秩A/B两小矩阵W'=W+(alpha/rank)B@A，产物可插拔换角色/画风；一模型族一脚本支持SD1.x/2.x、SDXL、SD3/3.5、FLUX.1、Lumina、HunyuanImage-2.1、Anima、MOSS-Image，无FLUX.2/Qwen-Image/Z-Image新模型先在ai-toolki… |
| 499 | ostris/ai-toolkit | 追新款的连锁打版车间不是老裁缝铺：新模型训练支持先在这里落地（图像FLUX.1/2/3 Klein、Qwen-Image全家、Z-Image、Chroma、HiDream、SDXL/SD1.5、Krea 2，编辑Kontext/Qwen-Image-Edit，视频Wan2.1/2.2、LTX-2.x、MiniMax-H3，音频ACE-Step/YuE2）… |
| 500 | 五百站综合（SYNTHESIS-500） | 452–499 AI装备全格收成选型定版：四十八家新店零引入常驻——入口即执行权审批粒度决定围栏（插件/MCP/REPL/bot/工作流/props/checkpoint/毒化文本）、许可四层账代码≠权重≠声音素材≠生成物（切租户/品牌/衍生/营收/新版只上云/LoRA继承底模）、柜台形态预测停摆（卖算力不切本体干净/无柜台随母公司冻结/整理是付费部分）、不… |
| 501 | anomalyco/opencode | 可换发动机的驾驶舱不是发动机：TUI/桌面/Web/IDE共用后台服务，75+ provider/本地模型/已有订阅/自家柜台随便换、每agent单独配模型；build全开与plan只读Tab换挡+general/explore子agent+自定义agent markdown… |
| 502 | cline/cline，最新v4.1.30于2026-12-16、CLI v3.0.77/Desktop v0.0.52同日；2026-12-16被Replit收购整队加入**） | 编辑器副驾驶不是终端驾驶舱：VS Code侧边栏出身扩到JetBrains/CLI/Desktop/SDK共用引擎，Plan只读议策略/Act保留上下文动手两挡可各配模型… |
| 503 | Aider-AI/aider | 老结对程序员账本比人勤快：点名文件说改什么，它改+auto-lint（auto-test自配）失败回喂自修上限约3次、每次编辑自动git commit、脏改动先单独commit不混账、/undo退一笔，AI每步落自家git历史不依赖影子仓… |
| 504 | openai/codex | 原厂整车驾驶舱开源油卡另算：CLI/IDE/桌面/云端同一agent默认自家模型订阅额度，自定义provider/本地Ollama·LM Studio可接但只支持Responses wire API… |
| 505 | google-gemini/gemini-cli | 原厂整车个人油卡停发车转企业车队：曾个人Google账号1000请求/天免费，2026-06-18停服免费个人与AI Pro/Ultra、个人迁闭源Antigravity CLI，本仓转企业Code Assist Standard/Enterprise（1500/2000请求/人/天）与legacy付费API/Vertex维护线、README明牌No fre… |
| 506 | aaif-goose/goose | 基金会托管的通用员工不是编码专车：Block创始2025-12-09捐入Linux Foundation AAIF（与MCP/AGENTS.md同批），桌面+CLI+API同引擎写代码只是活之一… |
| 507 | charmbracelet/crush | 装修最讲究的驾驶舱车牌两年后过户：几十家provider+兼容端点+本地模型自动发现、会话中途换模型不丢上下文、借订阅OAuth当发动机，TUI打磨+单静态二进制+多平台是招牌，终端only无IDE/桌面/云端… |
| 508 | continuedev/continue**） | 可拼装的编辑器副驾驶厂家停产图纸全公开：config.yaml（models+rules+context+prompts+docs+mcpServers+data）即一个可版本化agent，VS Code/JetBrains/CLI共用… |
| 509 | RooCodeInc/Roo-Code | 五套工牌模式即权限集：Code/Ask/Architect/Debug/Orchestrator+自定义模式绑工具组read/edit/command/mcp（Ask不能改跑、Architect只写Markdown、Orchestrator无工具只派活），模式粘模型=提示+权限+价格三件套… |
| 510 | Kilo-Org/kilocode | 同一发动机四家门店兼卖油：VS Code/JetBrains/CLI/桌面/云端/Slack多窗口，Roo模式继承为agents Code全工具/Plan只读+只写.kilo/plans/Ask只读/Debug全工具+自定义（模式=提示+权限+价格），Orchestrator弃用因Code/Plan/Debug原生派子agent，Agent Manager多… |
| 511 | OpenHands/OpenHands | 调度中心不是单个员工：Agent Canvas Web控制台管多agent会话+自动化，员工自家agent或经ACP雇Claude Code/Codex/Gemini/Pi/OpenCode借订阅，工位backend可切换本机/Docker沙箱/远程VM/Cloud-Enterprise… |
| 512 | SWE-agent/SWE-agent | 给新员工定制的工作台不是驾驶舱：issue工单进、探索复现改代码跑测试、patch+轨迹.traj出，真贡献ACI智能体—计算机接口（搜索封顶/文件窗口行号/编辑回显/lint护栏/旧观察折叠，论文时代同模型SWE-bench full约3.8%→12.5%涨幅来自接口）；mini-SWE-agent约100行纯bash同等性能写下半场脚手架有保质期… |
| 513 | SWE-agent/mini-swe-agent | 一把瑞士军刀只剩刀刃不是驾驶舱：约100行agent类、只有一个工具bash、完全线性历史轨迹即消息，模型吐bash命令subprocess.run新子进程执行cd/export不跨步，官方口径SWE-bench verified >74%被大厂用作评测基线，脚手架有保质期但3.x上下文压缩又以可开关策略回来… |
| 514 | earendil-works/pi | 毛坯房交付不是精装驾驶舱：核心四工具read/write/edit/bash，故意不带plan/子agent/todo/内置MCP/权限弹窗，缺什么TypeScript扩展自己长或装Pi package；零件分层pi-ai统一40+provider（订阅OAuth/key/本地）+pi-agent-core循环+pi-tui，OpenClaw建其上… |
| 515 | QwenLM/qwen-code | 精装样板间不是驾驶舱：终端/IDE/桌面/Web/聊天渠道（Telegram/钉钉/微信/企业微信/飞书/QQ Bot）全窗口，子agent/Agent Teams/Agent Arena多模型worktree竞赛/Dynamic Workflows/Goals独立验收/定时任务/Auto-Memory/Auto-Skills/hooks/MCP/LSP/C… |
| 516 | zed-industries/zed | 整栋写字楼自带前台不是驾驶舱：GPUI原生界面+Tree-sitter+LSP+DAP+Git+SSH/WSL远程+多人协作全内置，扩展Rust/Wasm沙箱无GUI面生态远小于VS Code… |
| 517 | voideditor/void | 老店换招牌客流继承菜单全换：旧Void开源Cursor平替（Tab/Quick Edit/Agent-Gather-Chat三模式、请求直达自选provider或本地模型无自家后端、checkpoint回滚）已冻结… |
| 518 | trypear/pearai-app | 拼装车三层fork叠一辆车：价值在打包不在零件（Continue聊天补全记忆+Roo模式agent+Router按请求选模型，零件单独装VS Code更新更快），跟版税三份而三层全停——编辑器停2025-05缺VS Code上游一年半修复、Continue上游被Cursor收购冻结508站、Roo上游2026-05停服归档509站、组件fork停Roo 3.… |
| 519 | TabbyML/tabby | 自家机房一台补全服务器不是员工：Docker起在自家GPU上，编辑器插件要FIM行内补全+聊天/Answer Engine问代码库，不规划跨文件改动不跑测试；真本事仓库索引（Git/GitHub/GitLab含PR/issue/提交AST入索引、多分支索引v0.32新件）喂补全与问答… |
| 520 | BerriAI/litellm | 全楼共用一台总机钥匙全挂腰上：SDK进程内翻译官+Proxy常驻总机（4000端口OpenAI兼容入口）把100+ provider翻成一个格式，虚拟key限模型/预算/RPM-TPM、花费账本、fallback备用部署、MCP网关/guardrails/PII遮罩，M×N→M+N换模型改配置不改代码… |
| 521 | QuantumNous/new-api | 带收银台的批发市场不是总机：渠道（上游真key+模型+分组+优先级/权重）/令牌（额度过期分组模型范围）/分组/额度四概念，协议面最全（Chat Completions+Responses/Anthropic Messages/Gemini/Realtime/图片语音/embeddings/rerank，RelayKit四协议互转字段不等价），模型映射多ke… |
| 522 | songquanpeng/one-api | 批发市场老店面招牌还在老板已不在店：渠道（上游真key+模型+分组负载均衡失败重试）/令牌（过期额度IP模型四道门）/用户渠道双分组倍率/兑换码邀请奖励概念开山，OpenAI格式统一入口适配约30家（OpenAI/Azure/Claude/Gemini/DeepSeek/豆包/文心/通义/Ollama等），stream绘图模型映射（官方自警重构请求体新字段透… |
| 523 | langfuse/langfuse，现行约v4.104.0于2026-12-23、v4于2026-08-17 GA，发版一周数版**） | 给AI应用装黑匣子+质检车间不是总机：trace嵌套span记每步模型输入输出原文/耗时/token花费/工具调用/检索片段可回放，evals打score、datasets+experiments固定考题对照、prompt版本化标签回滚、annotation人工金标、playground… |
| 524 | Arize-ai/phoenix，现行arize-phoenix v23.2.0于2026-12-19，发版一周数版**） | 笔记本旁单机黑匣子不是四件套质检车间：单进程6006端口同是UI+REST/GraphQL+MCP+OTLP HTTP收集、4317 OTLP gRPC，默认SQLite临时目录生产换Postgres，trace嵌套span记输入输出原文耗时token花费、evals打分、datasets+experiments失败攒考题对照、prompt playgrou… |
| 525 | Helicone/helicone，未归档主分支2026-12-20仍推送但最新正式release停v2025.08.21-1于2025-08-21、修复只出commit无tag**） | 收费站兼行车记录仪不是质检车间：baseURL换网关一行接入，请求必经之路顺路记prompt/response原文/token/花费/延迟/session，兼100+模型一key智能路由自动fallback缓存限流prompt经网关下发… |
| 526 | Portkey-AI/gateway | 机场转机柜台身轻但柜台已转手：OpenAI兼容入口+JSON Config路由表（retry≤5指数退避/fallback按错误码换provider/权重load balancing/conditional routing/timeout/input-output guardrails 40+/simple-semantic cache），TypeScrip… |
| 527 | promptfoo/promptfoo | 上线前考场+红队陪练不是黑匣子：YAML写prompts×providers×tests笛卡尔积全跑、assertions判卷、失败退出码100卡CI；断言两层确定性便宜先行（contains/regex/is-json/latency/cost/轨迹类）模型判分后上（llm-rubric/g-eval/RAG三件），weight=0只记指标、裁判与被测分开… |
| 528 | vibrantlabsai/ragas | 给开卷考试分开查资料找对没与答得对不对的判卷尺不是考场：四指标分工 faithfulness（断言被检索文本撑住比例）/answer relevancy（反生成问题余弦）查生成、context precision（rank-aware Precision@k）/context recall（参考断言可归因比例）查检索，诊断看组合… |
| 529 | confident-ai/deepeval | 把LLM考试写成pytest单元测试不是考场黑匣子：LLMTestCase+metric（0–1分带理由）+assert_test低于threshold让pytest失败卡CI，evaluate批量缓存并发花费追踪、evals_iterator带tracing逐span打分… |
| 530 | UKGovernmentBEIS/inspect_ai | 国家实验室的考场整栋楼不是判卷尺黑匣子：Task=Dataset样本+Solver作答+Scorer判分，Solver可为单次generate或带工具多轮agent（react/deep agent/外部Claude Code·Codex桥接），每趟结构化.eval日志inspect view回放… |
| 531 | EleutherAI/lm-evaluation-harness | 全国统考的考务系统不是质检车间黑匣子：60+学术benchmark数百子任务（ls subtasks约13,100行），任务YAML即数据（dataset+Jinja模板+num_fewshot+metric_list），模型后端hf/vllm/sglang/llama.cpp/ONNX/API只回答三种请求loglikelihood多选acc/acc_no… |
| 532 | NVIDIA/garak | LLM界nmap/Metasploit不是考场黑匣子：六类插件generators接被测系统（本地HF/Ollama/gguf、API、REST扫自家应用）/probes发攻击（README 190+、main缓存229条97默认active：dan/encoding/latentinjection/leakreplay/packagehallucinati… |
| 533 | microsoft/PyRIT | 红队行动指挥部不是扫描器考场：五件套targets接被测（主流provider+HTTP/WebSocket/Playwright网页应用）/converters改写叠栈顺序改变载荷/attacks定下一步（单轮PromptSending/ManyShot/Skeleton Key，多轮Crescendo渐进升级被拒回溯抹拒绝史、TAP树搜索剪枝、PAIR为… |
| 534 | guardrails-ai/guardrails | 安检通道检查员货架不是考场黑匣子：Guard组合validator挂输入/输出侧，Hub目录约65个检查员（品牌/格式/礼仪/越狱注入/数据泄漏/代码利用/事实性）现为独立PyPI包guardrails-ai-<name>只装用到的，确定性检查/小模型检查（PII Presidio/毒性/越狱）/裁判型检查分层，Guard.for_pydantic结构化生成… |
| 535 | NVIDIA-NeMo/Guardrails | 铁轨铺满全程的调度系统不是检查员货架：五类rail按位置执法input（越狱注入话题PII语言）/retrieval（检索块脱敏防毒化）/dialog（Colang剧本控对话）/execution（自定义action）/output（内容安全self-check事实核查），模型工具调用另走tool_call/tool_result rail… |
| 536 | data-privacy-stack/presidio | 碎纸机前分拣台不是保险柜：Analyzer多路识别器并行（正则+校验位+上下文词+NER默认spaCy英文可换Stanza/transformers/GLiNER）返回实体位置置信分，Anonymizer逐实体算子replace/redact/mask/hash/encrypt/custom，Image Redactor OCR涂黑beta（DICOM元数据… |
| 537 | run-llama/llama_index | 图书馆编目借阅系统不是图书馆：承重抽象Node（Document切块+继承元数据+类型化关系），Reader读入→NodeParser切块（句子窗口/层级父子/Markdown结构）→IngestionPipeline变换→Retriever召回→Postprocessor cutoff重排→Synthesizer拼答案，as_query_engine五行业… |
| 538 | deepset-ai/haystack | 带类型插座的流水线工厂不是编目台整栋楼：Component声明类型化输入输出socket、Pipeline connect接线时验型（str→list[ChatMessage]边上转换）、数据流驱动分支循环（访问上限防跑飞）并行variadic汇流，索引与查询两条流水线，Document Store可换后端协议retriever绑store成对换… |
| 539 | stanfordnlp/dspy**） | 把prompt当源代码的编译器：不写prompt字符串，声明Signature（输入输出规格）+Module（Predict/ChainOfThought/ReAct怎么问）+Metric（判分），Optimizer拿trainset编译出优化过的指令与few-shot demos存JSON可diff… |
| 540 | 567-labs/instructor，月下载约300万口径**） | 给模型调用加验收单的质检员：pydantic模型当response_model，schema翻成工具调用/JSON schema，回复解析回类型跑全部校验，失败把错误文本喂回模型重问max_retries封顶耗尽抛错；原生structured outputs只保证形状不跑Python校验器不改错，增量全在校验器即反馈（context传原文查引用真伪）… |
| 541 | dottxt-ai/outlines | 给模型嘴上装模具不是质检员：输出类型（Literal/int/pydantic/JSON Schema/正则/CFG）编译成有限状态机对tokenizer词表建索引，解码每步掩掉必然违规的token logit，非法输出物理上写不出、解析重试整类消失；保证纯句法形状对≠内容真… |
| 542 | guidance-ai/guidance | 带填空题的剧本不是模具：模型对象不可变lm+=文本+gen(regex)/select命名捕获，Python控制流与生成交错，@guidance(stateless=True)组合成CFG，文法强制token快进不跑前向… |
| 543 | mlc-ai/xgrammar | 模具厂的机床不是模具：GrammarCompiler把JSON Schema/正则/EBNF/Lark编译成CFG、GrammarMatcher每步填token bitmask掩违规token，vLLM/SGLang/TensorRT-LLM/MLC-LLM默认后端（另OpenVINO/MAX/Mirai，xAI/Databricks/DeepSeek在用）… |
| 544 | microsoft/semantic-kernel | 企业大楼配电柜不是员工剧组：Kernel依赖注入容器装services（chat/embedding/音频图像连接器）+plugins（原生函数/prompt模板/OpenAPI/MCP/向量检索命名分组），自动函数调用递schema执行喂回，filters三层横切（prompt渲染/函数/自动调用）做审计脱敏确认门，agents编排与Process Fra… |
| 545 | microsoft/agent-framework | 两间老店合并的新商场：Agents（模型+工具/MCP+会话模型定步骤）与Workflows（executor+typed edge图编排开发者定顺序）分开，Harness长任务/预置编排五式/声明式YAML/DevUI，MCP白名单逐工具批准、A2A双向、AG-UI、OTel… |
| 546 | mastra-ai/mastra | TS应用整层AI楼层：中央Mastra实例注册Agents（模型定步骤工具循环maxSteps停）/Workflows（代码定顺序then/parallel/branch、suspend快照落存储resume）/tools schema校验/memory多型/RAG/MCP/evals/OTel观测/Studio控制台，模型经AI SDK接40+ provi… |
| 547 | agno-agi/agno | Python员工宿舍带前台：SDK定义Agent/Team/Workflow+memory/knowledge/工具、AgentOS FastAPI运行时当REST/MCP/Slack·Telegram·WhatsApp/A2A营业含会话调度审批RBAC追踪、Control Plane托管控制台… |
| 548 | pydantic/pydantic-ai | 带类型验收单的员工手册：单Agent模型字符串可换+deps依赖注入+output_type结构化契约+工具普通函数签名即schema，校验失败带错误重试长在agent循环里；UsageLimits封请求/工具/token/花费、deferred tools批准门run结束不占线程几天后续跑、MCP双向、OTel任意后端… |
| 549 | huggingface/smolagents | 让员工直接写脚本不是填申请表：MultiStepAgent单循环约1000行，CodeAgent动作是Python片段（循环分支嵌套变量一步顶JSON多步、官方称约少30%步数）、ToolCallingAgent写JSON共用同一工具定义，managed_agents子agent当工具、planning_interval、final_answer_check… |
| 550 | 五百五十站综合（SYNTHESIS-550） | 501–549 机房与考场全格收成选型定版：四十九家零引入常驻——围栏强度上限是解析器与执行器语义一致性（命令白名单/OS沙箱硬、模型自评/黑名单/AST解释器软）、柜台清退常态预设日期（Cline收购清退/Gemini·Qwen免费停服/Continue冻结/Roo·Tabby归档，MIT·Apache+BYOK是退出保险）、投毒供应链钉版验签（LiteL… |
| 551 | vercel/ai | 水电管线标准件不是整栋楼：generateText/streamText统一接口换任何provider、ToolLoopAgent官方循环、useChat三hook接UI、Output.object结构化、MCP client，真本事在provider规格接口定义权（Mastra模型层建在它上面），star测不出装机是地基票… |
| 552 | CopilotKit/CopilotKit | 应用里的接待前台不是管线也不是整栋楼：预置聊天面+共享状态双向同步+前端工具（agent填表单切视图改界面）+生成式UI（返回预定义React组件）+人工确认暂停续跑，后端框架自选适配，底下AG-UI协议把M框架×N前端压成M+N接口定义权… |
| 553 | assistant-ui/assistant-ui | 聊天窗口家具厂+状态管家不是接待前台也不是管线：runtime持有消息/线程/分支/编辑重生成/流式/附件/工具状态，primitives无样式积木或shadcn预置组件拷贝进仓库自己维护（react-ui/styles已退役旧教程装即错）… |
| 554 | livekit/agents | 电台直播间导播+主持人不是转播站：以参与者身份进房间听想说被打断就停可handoff，卖时延链与轮次纪律工程化（800ms预算、轮次检测realtime/VAD/STT/手动四档回落不是静音计时器）… |
| 555 | pipecat-ai/pipecat | 流水线传送带+工位不是直播间：一切皆Frame（音频/转写/token/控制信号）一切皆FrameProcessor（transport.in→STT→aggregator→LLM→TTS→transport.out），帧双向流SystemFrame高优先车道插队不丢、DataFrame排队保序，零件自由80+provider transport可换（Dai… |
| 556 | TEN-framework/ten-framework | 多语言零件图运行时不是传送带也不是直播间：agent写成有向图节点是extension（STT/LLM/TTS/工具/记忆/视觉/avatar）边在property.json声明、消息四类command/data/video/audio frame，extension可用C++/Go/Python/Node跨语言统一消息协议，TMAN Designer可视化… |
| 557 | dograh-hq/dograh | 装修好的电话营业厅不是传送带也不是直播间：明牌对标闭源Vapi/Retell，可视化工作流builder（start/agent节点/全局指令/工具/transition/end-call outcome/QA节点/知识库/webhook/embed）+浏览器Test Audio/Test Chat试音+电话集成（Twilio/Vonage/Telnyx/P… |
| 558 | bolna-ai/bolna | 一张JSON工单开的电话柜台不是营业厅也不是传送带：JSON或Python Assistant声明transcriber+LLM+synthesizer三件套、WebSocket串ASR→LLM→TTS流式、电话只认Twilio/Plivo双向流（Exotel/Vonage coming soon扩商自写handler）、LLM经LiteLLM多家或vLLM… |
| 559 | OpenVoiceOS/ovos-core | 自己组装的智能音箱固件不是电话柜台：唤醒词→VAD→STT→意图管线→skill→TTS全插件可换、各服务独立进程只经WebSocket消息总线8181说JSON，真本事在管线仲裁stop→converse→OCP→Padatious例句→Adapt关键词→Model2Vec→fallback列表顺序即仲裁首认领赢、确定性规则先于LLM明牌设计，ovos-p… |
| 560 | OHF-Voice/wyoming | 语音零件插头标准不是音箱也不是流水线：点对点TCP一行JSON头（type/data/data_length/payload_length）+可选JSON附加段+PCM payload，describe→info自报家门、select-program一连接选一程序、audio-start/chunk/stop格式写头里、ASR/TTS流式chunk全文替换且… |
| 561 | OHF-Voice/piper1-gpl | 树莓派也能跑的本地播音员音色货架按把算账：espeak-ng转音素+VITS导ONNX每音色一对文件CPU实时合成，CLI/Python/HTTP/libpiper四形态，60+语言地区含简体中文，无克隆无情绪指令，HA默认TTS经Wyoming接线star被拆仓摊薄测不到装机… |
| 562 | k2-fsa/sherpa-onnx | 离线语音瑞士军刀刀柄刀片逐把另买：next-gen Kaldi团队C++核心+ONNX Runtime推理不联网，一套API覆盖十二类任务（流式/非流式ASR/TTS/VAD/唤醒/说话人分离识别验证/语种/打标/标点/增强/分离/强制对齐），识别货架Zipformer流式双语14M中文小档Cortex-A7可跑/SenseVoice中英日韩粤/Parafo… |
| 563 | alphacep/vosk-api | 老式收音机离线听写员：Kaldi管线小模型约50MB/运行时约300MB内存手机树莓派可跑、20+语言、流式partial/final+词时间戳+说话人嵌入，真本事SetGrammar运行时锁词表（命令词/固定话术准确率换约束）… |
| 564 | ggml-org/whisper.cpp | 把同声传译塞进没Python的旧收音机：纯C/C++零依赖单二进制、ggml单文件模型（参数+mel+词表+权重）、整数化q5_0/q8_0、运行时零内存分配，后端CPU/Metal/CoreML/CUDA/Vulkan/ROCm/OpenVINO/Ascend全矩阵，手机树莓派浏览器都能跑… |
| 565 | SYSTRAN/faster-whisper | 同一位传译换专业速记机：权重没换推理引擎换CTranslate2，图优化+int8+批处理官方最高约4倍快同等精度更省内存，Python流水线地基件（WhisperX底座、yt-dlp拆解流水线转写环节）；批处理拿1.5–2.4倍内存换速度且语义不同（VAD默认开必需/段长25–47s/词时间戳漂移大/WER略涨），字幕走顺序+VAD批量文本走批处理… |
| 566 | OpenNMT/CTranslate2 | 速记机里的机芯用户从不直接选：装faster-whisper/WhisperX时已被选好，star 4.8k对PyPI月下载约2670万是地基票极端形态；训练框架模型先转换自有优化二进制再自研C++运行时跑（层融合/去padding/批重排/缓存分配器），货架encoder-decoder（Whisper/T5/NLLB）+decoder-only（Llam… |
| 567 | microsoft/onnxruntime | 万能插座转换头加调度员用户从不直接选：装sherpa-onnx/Piper/Chroma/faster-whisper VAD时已在场；模型导出ONNX通用计算图，基础图优化（常量折叠/融合）后按EP优先级GetCapability分区认领、认领不了静默回落CPU兜底（能跑但慢不报错、分区越碎拷贝越贵），二十余EP（CPU/CUDA/TensorRT/Cor… |
| 568 | openvinotoolkit/openvino | Intel自家车队专属改装厂加调度台：转换/压缩（Optimum Intel/NNCF INT4/INT8）+Runtime按设备编译（x86/ARM CPU、Intel集显/Arc、Core Ultra NPU，换device字符串换硬件）+GenAI管线（LLM/VLM/Whisper/文生图/投机解码）+OVMS服务… |
| 569 | Tencent/ncnn，现行20261020于2026-10-20**） | 塞进手机App的零依赖小发动机：纯C++无第三方运行时依赖（不要BLAS/NNPACK/protobuf/厂商SDK）、.param文本图+.bin权重两文件随包发、Extractor只跑所需子图，PyTorch→pnnx→ncnn转换保留原图、ONNX/Caffe同走pnnx… |
| 570 | alibaba/MNN**） | 阿里自家车队的全栈改装厂+调度台：不止推理——转换四路（TF178/TorchScript163/ONNX158/Caffe52算子）+压缩量化+端侧训练+Express通用计算+CV约100k，上层MNN-LLM/MNN-Diffusion与成品App（Chat多模态/TaoAvatar/Sana）… |
| 571 | google-ai-edge/LiteRT | Google自家车队原厂改装厂加调度台旧招牌TFLite已摘：.tflite模型不变、Interpreter兼容API换包即跑、CompiledModel新API一套代码调度CPU/GPU（ML Drift约快1.4倍）/多厂商NPU（AOT预编译/JIT设备编译）… |
| 572 | apple/coremltools | Apple自家车队原厂改装厂加通行证只走Apple的路：PyTorch/TensorFlow/sklearn/XGBoost/LibSVM经MIL中间表示转.mlpackage，运行时闭源在系统Core ML.framework逐算子调度CPU/GPU/ANE… |
| 573 | ml-explore/mlx | 为统一内存重画图纸不是旧房加电梯：数组无设备归属运算时选stream零拷贝（统一内存是硬件属性、MLX多给不用追踪数据在哪的编程模型，128GB统一内存=消费级便宜大显存）、惰性求值记图不算eval才物化（峰值内存与图融合红利、训练循环何时eval自己想清）、Python贴NumPy/nn贴PyTorch/函数变换贴JAX… |
| 574 | pytorch/executorch，现行v1.6.0于2026-11-12，1.0 GA于2025-10**） | PyTorch自家车队端侧整车厂不离开PyTorch：torch.export捕获图→to_edge_transform_and_lower按后端切图降级→.pte程序文件，约50KB级基础C++运行时选择性构建，微控制器到手机到桌面同一管线；**导出即特化一份.pte只对一个后端有效多平台导多份、不支持算子静默回落便携CPU验收查委托覆盖率**… |
| 575 | NVIDIA/TensorRT | NVIDIA自家赛车改装厂加测功机：ONNX经builder图融合/精度选择/逐层战术实测计时/内存规划冻结成序列化engine（.plan），运行时只反序列化加enqueue决策全在构建期付清… |
| 576 | NVIDIA/TensorRT-LLM | 原厂赛车队车队经理招牌还在灶已换：1.0起PyTorch后端默认、1.3/1.4删TensorRT engine后端与trtllm-build，HF checkpoint直载速度来自手写attention/GEMM/MoE内核+CUDA Graph+调度… |
| 577 | triton-inference-server/server | 多模型共用一栋楼的物业+调度台不是引擎：model repository目录账本（config.pbtxt+数字版本目录默认发最新版）住多框架租户（TensorRT/PyTorch/ONNX/OpenVINO/Python/FIL，TensorRT-LLM与vLLM也收编成backend），HTTP 8000/gRPC 8001统一KServe v2协议、m… |
| 578 | bentoml/BentoML | 便当盒工厂+出餐窗口不是物业也不是引擎：@bentoml.service类是厨房、@bentoml.api方法出餐口类型标注即菜单校验、bentoml build按bentofile把代码+模型引用+依赖环境冻成版本化Bento、containerize装Docker盒子，depends拼多模型套餐各自扩缩、@bentoml.task长任务队列、mount_… |
| 579 | kserve/kserve | 整栋园区物业总控+调度台不是便当盒也不是引擎：InferenceService工单（storageUri+modelFormat+副本）声明、控制器对账成Deployment/Knative+路由+扩缩器，ServingRuntime货架匹配运行时、InferenceGraph串流水线、LLMInferenceService走llm-d前缀路由prefill… |
| 580 | replicate/cog | 标准集装箱封箱机不是物业也不是引擎：cog.yaml三键build/image/run声明GPU/Python/依赖自动配CUDA矩阵生成Dockerfile，run.py类型标注生成OpenAPI校验进出，产物是普通OCI镜像自带5000端口预测服务（同步/异步/流式），可推Replicate成不可变版本哈希也可搬任意Docker宿主退出成本低… |
| 581 | modal-labs/modal-client | 按秒计费的共享厨房不是封箱机也不是物业：装饰器声明GPU/镜像/扩缩容，容器镜像构建多云GPU池队列Web入口定时Volume/Secret全平台现搭，代码即基础设施无Dockerfile/YAML；开源的只是遥控器整栋楼闭源无自托管，PyPI月下载约4,500万star测不到装机… |
| 582 | skypilot-org/skypilot | 跨云比价的旅行社+代驾不是共享厨房：同一份任务YAML在自己20+云账号/Kubernetes/Slurm里比价找最便宜有货的卡开机跑闲置autostop，软件免费机器账付各云厂商；spot便宜约70–90% managed jobs被抢占自动换地方重跑但默认从头checkpoint自己写、jobs controller看守约$0.25/时… |
| 583 | dstackai/dstack | 车队调度台+三种工单不是共享厨房：自托管控制面server+CLI+YAML，先建fleet车队（云/Kubernetes/SSH自有机器，nodes区间按需扩idle回收spot三档）再发dev-environment（IDE直连远程GPU防忘关）/task（训练批处理多节点）/service（端点replicas区间+gateway自动扩缩含缩零、aut… |
| 584 | runpod/runpod-python | GPU租赁行柜台+三种租法不是共享厨房：Pods整台机器按秒租（Secure自营贵而稳/Community社区约半价）、Serverless自带镜像worker队列端点flex缩零active常驻折扣询价、Model APIs短目录按名调用… |
| 585 | vast-ai/vast-python | GPU闲鱼集市不是租赁行柜台：独立房东挂牌定价挑摊验货归租客，on-demand固定价/reserved预付长租/interruptible竞价被挤暂停不销毁数据留着续跑且租法创建后不可改… |
| 586 | Lambda GPU云 | 数据中心GPU专卖店不是集市也不是租赁行：只卖自营数据中心卡整机1/2/4/8卡固定形状、Ubuntu VM+SSH+Lambda Stack预装，无消费级卡无Serverless无spot，容量靠API轮询regions_with_capacity_available… |
| 587 | CoreWeave GPU云 | 整栋机房批发商不是专卖店也不是集市：整台8卡HGX节点裸金属CKS Kubernetes、SUNK Slurm同池双调度，单卡价只对推理平台、训练最小单位整节点；**价目按节点时2026-12-01涨价后8x H100 $64.56（$8.07/卡涨31%）、8x B200 $115.04（$14.38涨67%）、Spot H100 $22.24（$2.78… |
| 588 | togethercomputer/together-python | 开放模型自助餐厅加后厨出租不是卖机器：100+开放权重模型共享池OpenAI兼容API按token点单，同一账号四计价器Serverless按token/Batch异步24h文件留7天/PTU预留$0.05每PTU分钟非自助/Dedicated单租户H100 $5.49时忙满才划算，另有GPU集群H100按需$3.99可抢占$2.00与微调后训练… |
| 589 | fw-ai-external/python-sdk | 开放模型自助餐厅另一家卖速度档位：Serverless五档Standard/Priority约1.25倍/Fast-Ultra-fast官方称3–6倍/Spot半价高峰可拒不回落Tier3+才开/Flex半价慢上不抢占，Batch档2026-12撤下批量活赶去Spot/Flex/可抢占部署模式也是租约… |
| 590 | groq/groq-python | 自研LPU快餐窗口菜单窄上菜快：自助gpt-oss-120b/20b生产+qwen3.8-27b预览+Whisper/Orpheus，官方500/1000/450 tok/s，Llama线2026-08-16对Free/Developer关停只剩Enterprise，2025-12 NVIDIA授权技术挖创始人后仍独立兼部署NVIDIA硬件… |
| 591 | Cerebras/cerebras-cloud-sdk-python | 整张晶圆一颗芯片的极速窗口菜单最窄上菜最快：WSE-3整张300mm晶圆作一颗处理器（90万核/44GB片上SRAM/约21PB/s带宽），权重住核旁SRAM免每token搬HBM，官方gpt-oss-120b约3,000 tok/s（Groq同模型约500）、qwen-3.8-27b约1,850… |
| 592 | sambanova/sambanova-python | 数据流流水线焊进芯片的快餐窗口：RDU按模型图纸空间映射计算图（SN40L三层内存520MiB SRAM+64GiB HBM+1.5TiB DDR、638 BF16 TFLOPS），gpt-oss-120b实测约700 tok/s… |
| 593 | deepinfra/deepinfra-node | 自有仓库折扣批发超市货架宽标价低后仓整租：200+模型OpenAI兼容一把key通吃文本/embedding/图像/语音，自营美国NVIDIA硬件vLLM/SGLang/TRT-LLM混栈；**无免费档绑卡或预付才开门、旧注册送额度教程墓碑、DeepStart十亿token申请制非个人免费**… |
| 594 | OpenRouter | 美食广场总收银台+派单员自己不跑GPU：700+模型100+provider同一OpenAI兼容端点一把key一份预付余额，默认路由按实测有效价/吞吐/TTFT/429率/可靠性/工具完好率加权分流失败换家，provider对象sort/order/only/ignore/max_price/quantizations、:floor/:nitro快捷，mod… |
| 595 | 硅基流动 SiliconFlow | 国产开放模型自助餐厅+后厨出租：170-200+模型（DeepSeek/Qwen/GLM/Kimi国产骨架兼生图视频语音embedding/reranker/OCR）同一OpenAI兼容端点一把key按token点单、专属实例/私有化MaaS/BizyAir云插件，2023-08成立不训模型不做终端应用卖自研推理引擎… |
| 596 | 火山引擎方舟 Ark | 字节自家食堂+招商档口与抖音同楼：招牌豆包Seed家族（Evolving滚动更新/2.1-pro-turbo-lite/Character/Seedream生图/Seedance生视频/embedding语音）加档口DeepSeek/GLM/Kimi，同一端点ark.cn-beijing.volces.com/api/v3一把ark- key按token点单… |
| 597 | 阿里云百炼 DashScope | 阿里自家食堂+招商档口与ECS同楼：招牌Qwen全家（3.8-Max/Plus/Flash/VL/Coder/Omni/Audio）加档口DeepSeek/GLM/Kimi/MiniMax（阿里直供与三方直供分开、三方仅北京逐个开通），万相生图生视频/CosyVoice语音/embedding-rerank，150+模型一把sk- key按token点单、知… |
| 598 | DeepSeek API | 原厂直营店只卖两道菜：deepseek-flash（V4.1-Flash-1214、支持视觉）与deepseek-v4-pro（V4-Pro-0813、无视觉），1M上下文/384K输出/思考默认开，旁菜Search/Fetch各$0.75千次（模型自主触发11-18起按token计）/OCR$0.225千页/TTS·ASR限时半价… |
| 599 | Moonshot Kimi API | 长上下文+文件解析形状最贴内容项目；旧菜撤得干脆模型ID租约带退租日期 |
| 600 | 六百站综合（SYNTHESIS-600） | 551–599 地下室与电厂全格收成选型定版：四十九家零引入常驻——静默回落是地基层头号坑（EP/delegate/ANE/档位/模型ID跑通≠跑对）、模型文件是代码模型ID是租约、免费额度菜单单价限额全是租约预设清退、账单形状四问（预付/上限/闲置/过路费）先于单价、遥测默认开启动前先关、star再添事故清零/客户端仓/边角仓/模型仓四形状 |
| 601 | 智谱 GLM API | 原厂食堂+免费试吃摊+编程包月卡：GLM-4.7-Flash/4.6V-Flash常设全免费（并发约1路）、新用户赠2000万tokens（有效期口径打架）、旗舰GLM-5.4 8/2/28元每百万1M上下文、按量轨预付封顶Batch五折、Coding Plan Lite¥118/Pro¥538/Max¥1078积分5小时+周双窗非高峰五折且套餐key只能进… |
| 602 | MiniMax API | 全模态原厂食堂一栋楼：文本M4（2.74T/66B激活1M上下文思考关不掉）5/0.30/20元每百万、M3.1-Flash 1/0.10/4、视频H3按秒约¥0.50起抽卡重-roll是真成本、语音合成按字符中文一字算两字、图片音乐同楼一把key；**无常设免费模型**（新用户试用额度不公布数额、Code签到积分非API余额）… |
| 603 | 阶跃星辰 StepFun API | 多模态原厂食堂强在理解与语音：旗舰step-5（600B/27B激活1M上下文原生文本图像视频输入五档推理强度）7/0.70/20元每百万、step-3.7-flash 1.35/0.27/8.1、step-3.5-flash 0.7/0.14/2.1便宜主力、StepAudio 3五件（Realtime会话双向计时/TTS汉字算3字符/Music按音频小时… |
| 604 | 百度千帆 ERNIE API | 百度自家食堂+招商档口：旗舰ERNIE 5.1输入≤32K 4/18、32K-128K 6/22整单按档、5.5 Flash Preview闲时1/4忙时2/8、4.5-Turbo 0.80/3.20缓存0.20、档口转售DeepSeek/Qwen/GLM/Kimi… |
| 605 | 腾讯混元 API TokenHub | 腾讯食堂+档口与WorkBuddy同楼：旗舰Hy4 6/0.3/18限时五折至12-31、Hy4 flash与12-24新发Hy4.1 flash同价0.5/0.02/2缓存命中输入1/25、Hy-Role 2.4/9.6、档口转售DeepSeek/GLM/Kimi/MiniMax、批量五折… |
| 606 | 科大讯飞星火 API 星辰MaaS | 语音起家的食堂：旗舰Spark-X2.6（293B-A30B、1M上下文）0.9/0.08缓存/3.6限时6折原价约1.5/6、X2.6-4B/1.7B权重Apache-2.0、旧轨Spark Lite永久免费（QPS2）+Max已下线升Ultra新接入认星辰MaaS、语音听写V2.0个人免费2万次/90天+录音转写免费5小时… |
| 607 | 商汤日日新 SenseNova API | 视觉起家的食堂看懂后动手交成品：6.9 Flash（2026-12-14）1/0.1缓存/4全天统一价+Code2Video代码拍动画+Blender 3D协同、6.8 Flash委派智能、U1.6 Lite开源8B图像自修正、Token Plan公测¥0免绑卡最多20 key但额度口径三处打架（1500次/5h→6万积分/5h→官网只写限时放量，文档积分页… |
| 608 | 零一万物 Yi API | **食堂已关门只剩菜谱：2026-08-03公告关停开放平台、停新注册充值、2026-09-03停API调用、退款窗口至2026-12-03已过**；末期菜单yi-lightning ¥0.99/百万+yi-vision-v2 ¥6/百万均16K输入输出合并计价、2025-08起智能路由到DeepSeek-V3/Qwen3等招牌底下换芯、yi-large家族… |
| 609 | 百川智能 Baichuan API | **通用食堂改行专科医院：战略转医疗M系列（M3-235B Apache-2.0基座Qwen3、M4临床agent权重未发布只对认证机构、HealthBench数字厂商口径），通用线只剩Baichuan4三档32K/回复2048上限**… |
| 610 | 昆仑万维 SkyWork/天工 API | 三层楼不是一家食堂：成品层天工超级智能体（5专家agent+通用agent交文档/PPT/表格/网页成品、deep research打底）+集市层APIFree模型聚合一把key（国产版OpenRouter）+菜谱层开源权重（SkyReels/R1V/Matrix-Game/13B与产品代际脱节）… |
| 611 | 快手可灵 Kling API | 短视频平台自家摄影棚按秒卖镜头：4.0单次30秒/10关键帧/全能参考15素材/4K+HDR、4.5 Preview单次45秒+480p样片升1080p（Preview无4K关键帧、免费账号不能调、样片14天窗口）… |
| 612 | 即梦 Dreamina/Seedream/Seedance | 抖音自家摄影棚+修图间同楼流水线：Seedream 5.5出图定妆（1K-3K原生透明RGBA多轮编辑）→短剧工作室/无限画布串分镜→Seedance 2.6出视频（4-30秒带音频720p/1080p/4K参考30图10视频10音频、Flash到1080p、取消480p草稿档）→SeedAudio配乐… |
| 613 | Runway | 海外老牌摄影棚+剪辑间一张积分卡通吃自家与别家镜头：Gen-4.5文生图生2-10秒720p无原生音频12积分/秒、Aleph 2.0改实拍素材2-30秒1080p跨切点28积分/秒56起收、Act-Two真人表演驱动单角色30秒5积分/秒、Gen-4 Turbo草稿5积分/秒，托管Kling/Veo/Seedance补长时长与音频但过路价高于原厂… |
| 614 | Luma Dream Machine/Luma Agents | 海外摄影棚改创意代理公司、招牌是能进调色间的那盘菜：Dream Machine 2026-03退役并入Luma Agents画布工作台同余额点别家模型，自家Ray3.2文生图生5/10秒360p-1080p无原生音频、Modify改实拍约20秒、Reframe/Extend，16关键帧逐帧编排+原生16-bit HDR+ACES2065-1 EXR序列导出是… |
| 615 | Pika | 海外特效小店改多模型创意集市、门口摆能搬回家的样机：招牌Pikaffects/Pikadditions/Pikaswaps/Pikaframes一键怪招，Video Studio一张积分卡点自家Pika 2.5/H3 Flex与Seedance/Kling/Veo/Wan别家模型多镜头至多约30秒… |
| 616 | 生数科技 Vidu | 国内摄影棚招牌是演员每集同脸同声、后院新开能搬回家的实时直播间：Q4 Preview参考生至多15图+3声音定妆锁角色服装道具场景音色、3-16秒原生音频对口型最高4K但无文生视频仍Preview；S3开源权重Avatar实时数字人+Editing实时改画面Pro MoE 132.8B、本地Studio要8卡CLI要4卡权重70-150GB… |
| 617 | PixVerse | 海外社交短视频摄影棚新招牌是一口气拍完整条广告：V7（2026-12-15）一次3-60秒（60秒Beta）至多40镜头最高2K原生音频、0.1秒时间戳导演、多参考Fusion但砍首尾帧/延长/模板回V6；C1分镜图转视频、R线实时世界模型非出片工具；开源的是CLI/MCP/Skills方向盘不是发动机，star在边角仓账单在平台 |
| 618 | 海螺 Hailuo | 全模态原厂食堂堂食区招牌是图视频声音一起下锅一次出带原声成片：旗舰MiniMax H3（海螺3，2026-07-31）至多9图+3视频+3音频共12份参考（运镜抄视频/长相抄照片/声线抄音频）、4-15秒768p/2K原生立体声、局部音画原地精修；代价单次上限15秒最高2K无4K、密集人群小字易翻车、开源只是768p底座2K重绘留云端、本地要H100级显存… |
| 619 | OpenAI Sora | 海外摄影棚兼社交广场招牌是把自己塞进片子再让全广场remix：Sora 2（2025-09-30）同步音频+物理感+Cameo本人出镜+Storyboard，App15秒/Pro网页25秒/API固定档4/8/12后扩16/20秒… |
| 620 | Google Veo/Flow | 海外摄影棚加剪辑间招牌菜在换菜单：Flow堂食积分制（免费50积分/天不结转、Lite 4/6/8秒720p 10积分/条Ultra 5、Plus $4.99/200 Pro $19.99/1000 Ultra $99.99/10000起）与Google Cloud企业平台按秒批发（标准带音频$0.40/秒4K $0.60、Fast $0.10起、Lite … |
| 621 | Midjourney | 海外老牌画室卖画师工时不卖图：订阅买Fast GPU小时（Basic $10/3.3h无Relax、Standard $30/15h起Relax图片不限量、Pro $60/30h、Mega $120/60h，年付八折、月清零、额外Fast $4/h 60天过期），无免费档无试用… |
| 622 | ideogram-oss/ideogram4.6 | 平面设计作坊卖图里字写得对不卖审美：4.6托管（2026-11-19）原生4K、JSON caption定版式、至多5参考图、透明背景、Precise Edit多轮精准改图；4.6 Dev开放权重（2026-12-09）9.3B生图编辑一体、nf4/fp8进24GB卡、Snapback防脸漂移，但榜单分是托管版的本地结果不同… |
| 623 | Recraft | 品牌设计作坊卖可编辑源文件：原生SVG真路径独立色块可拆改换色（Logo/图标/插画/Lottie主场，导出SVG/PNG/JPG/PDF/TIFF/Lottie，Vector Editor改节点），V4.1九变体标准/Pro 2K/Utility各有位图矢量版+Flash V2位图、V4 Styles参考图定风格… |
| 624 | Leonardo AI | Canva旗下综合摄影棚+游戏资产工坊一张Fast Token卡点80+模型：自家Lucid Origin/Realism、Phoenix 1.0/0.9与风格模型，别家FLUX/GPT Image/Nano Banana/Seedream/Ideogram/Kling/Veo/Seedance同菜单… |
| 625 | Adobe Firefly | 老牌设计集团摄影棚卖版权账本干净：自家Image 5（2026-03 GA原生4MP）/Video/Audio/Vector只用授权Stock+公有领域训练不拿客户内容不爬网，同菜单挂别家Nano Banana/Veo/GPT Image/Kling/Seedance/Runway等一张credits卡通吃，Boards/Design/Graph beta/… |
| 626 | Google Imagen / Nano Banana | Google全能修图间卖听懂人话改图+角色不走样+免费入口最宽：Nano Banana 3对象级精准编辑/拆图层补遮挡/透明背景/hex换色/字体控制、2.1至多14参考图+搜索grounding、Pro思考模式文字真实感最强、2 Lite量产档、初代2.5 Flash Image 2027-03-15关停… |
| 627 | OpenAI GPT Image | OpenAI自家全能修图间先想清楚再下笔：2.6 Sunburst终稿/Flare快迭代、至多16参考图编辑+mask+透明背景+自定义尺寸（16倍数/≤3840/比例1:3-3:1）+质量五档+complexity规划算力分开调；ChatGPT免费有限生图不公布数、Plus/Pro 2026-12-14起与Codex共用额度… |
| 628 | ElevenLabs | 海外老牌配音棚全家桶一张credits卡点全场：ElevenCreative TTS/克隆/配音/音乐/音效+ElevenAgents实时语音+ElevenAPI同模型按量… |
| 629 | Cartesia | 海外极速配音棚招牌开口快不是全家桶：SSM架构模型侧首音频<90ms（Coval测P90快ElevenLabs约4倍）、Sonic TTS+Ink STT流式轮次事件+Managed Agents托管电话agent三件两本账（credits池与agent美元互不抵扣）… |
| 630 | Fish Audio 云平台 | 剧团售票处不是剧团：网页订阅与API按量两本账不互通，API按UTF-8字节s3-pro $15/百万字节、drama-3 $50（促销12-14结束），中文一字3字节成本乘三（一集300字约$0.0135、30万字有声书约$13.5）；s3-pro-free同模型$0至2026-12-31须显式写、省略或写错默认落付费、过期旧id按付费计… |
| 631 | HeyGen 数字人 | 海外数字人摄影棚卖不用真人出镜的口播成片：库存主播500+/照片形象/真人分身+配音对口型+翻译换语言，引擎分代即价格分代Avatar III 4-7 credits/分钟、IV 16/31、6 Turbo 20、6 Pro 40、V 48同分钟价差12倍… |
| 632 | Synthesia 数字人 | 企业培训摄影棚卖不用真人出镜的课件主播：Studio场景模板品牌套件+库存/Personal Avatar+140+语言翻译Dubbing含普通话粤语台湾话+Interactive实时+Syren视频agent… |
| 633 | Descript 音视频编辑 | 改稿子就是剪片子：转写稿删句即删片、Underlord AI副剪辑一句话粗剪切高光、Studio Sound修音/删口头禅/眼神校正/绿幕/AI配音克隆Regenerate补词/Rooms远程多轨、字幕译61语言配音译30语言；**头条硬伤转写不支持中文**（25-26种全拉丁字母系，中文只在字幕/配音出口侧成立，界面英文）… |
| 634 | Suno AI音乐 | 点歌机加录音棚：一句话或自备歌词一次出两版完整带人声歌曲最长8分钟、逐段改词重唱/续写/翻唱/分轨约12轨/Voices克隆自己声音/Custom Models训风格、Premier的Studio是浏览器DAW+MIDI；真本事带人声成品歌最顺，代价中文咬字逐字验收、无官方公开API（2026-07 partner申请制）接不进流水线 |
| 635 | Udio AI音乐 | 装修很好的录音棚但成品只能在棚里听：一句话或自备歌词一次出两首带人声歌（32/130秒两档），Extend/Remix/Inpaint只重唱一小段/Sessions时间线/Styles参考定风格/Voices取嗓复用（不能上传自己的声音），编辑细腻是招牌… |
| 636 | 剪映/CapCut 剪辑 | 抖音自家剪辑间+素材超市+AI柜台与抖音/即梦同楼：多轨时间线/剪同款模板/素材音乐字体库/中文自动字幕（补Descript 633站不认中文）/文本朗读/智能剪口播/抠像超清补帧，Hub无限画布调即梦生成素材进时间线、助手对话粗剪… |
| 637 | Canva 设计 | 模板超市+品牌流水线+AI柜台卖不会设计也能交成品：海报/封面/PPT/视频/网站一个编辑器、Brand Kit锁品牌、Magic Resize一稿多尺寸、抠图、表格批量建图… |
| 638 | Figma 设计 | 产品团队共享图纸桌+零件库+交付窗口卖所有人看同一张图：Design组件变量Auto Layout原型、Dev Mode标注取代码、FigJam/Slides/Draw/Motion beta/Buzz beta/Sites beta发布网站/Make一句话生成可运行原型/Weave图像工作流… |
| 639 | Notion AI 笔记协作 | 乐高积木拼的团队办公室：文档数据库项目wiki同一堆block不同摆法，对象数据库统一建模+多人实时协作，AI是住办公室的同事（读有权限页面/改文档/填数据库/AI Meeting Notes/Enterprise Search跨工具/Custom Agents触发器自干）… |
| 640 | Gamma AI PPT | 一句话交整套演示稿的排版流水线：提示词/大纲/现成文档排成演示稿文档网站社交图文，卡片是响应式网页块不是固定页，链接即演示；Free注册送400 credits一次性永不刷新单次10页带徽标、Plus $12年付$9月1500分去徽标100页、Pro $25年付$18月4000分品牌分析域名、Ultra $100年付$90月20000分、Business $… |
| 641 | Perplexity AI搜索 | 带出处的答题柜台长成研究员+Comet浏览器+Computer云端agent三件套：检索后生成带引用答案多模型派单可选；Free基础搜索近乎不限量Pro Search约3次/天Research约1次/月、Pro $20年付$200折$17放量选模型400+连接器Computer周额度送4000 credits、Max $200年付$2000买Computer… |
| 642 | Genspark AI agent工作台 | 外包办公室：Super Agent在专属云电脑规划多步跑代码搜网页单轮最长约2小时交付PPT/文档/表格/网页，周边Slides/Sheets/Docs/Deep Research/Code/Call For Me真打电话/GenMail/GenTeam/Claw/AI Drive/连接器… |
| 643 | Manus AI agent | 外包办公室开山祖师：云电脑规划多步搜网页跑代码交报告/PPT/网站/视频，Manus 2.0 Cascade harness+Cloud Computer持久VM+事件自动化+Studio本地文件夹+Wide Research… |
| 644 | Lovable vibe coding | 聊天框里的全栈装修队：一句话生成带前端/数据库/登录/存储/函数的Web应用并发布，Lovable Cloud内置后端或接自己Supabase；credits一池通吃Build/Chat/Cloud/AI gateway/连接器/Workflow访客用应用也烧分见底建站与应用AI与Cloud一起停，Free每天5分月帽30带徽标无域名不能下载zip但Git同… |
| 645 | Bolt.new vibe coding | 浏览器标签页里的装修队：WebContainers让生成的全栈应用直接在浏览器里装依赖跑Node开终端预览，一句话出前端+Bolt Database（底层Supabase）+登录+bolt.host托管还能Expo出移动应用… |
| 646 | v0 by Vercel | Next.js工厂自家样板间装修队只装一种户型装得最像成品：一句话出Next.js+React+TS+Tailwind+shadcn标准工程，2026-02重建预览跑Vercel Sandbox VM真能跑API/数据库，连GitHub每chat一分支走PR永不直推main，数据库接Marketplace Neon/Supabase是自己供应商账号… |
| 647 | Replit Agent | 云端出租工坊装修队房东同一家：浏览器完整云IDE+多语言Nix运行时+数据库+托管一栋楼，Agent 4一句话出全栈应用/Design Canvas/并行后台任务隔离副本评审合入/Missions/Routines，Cloud Agents进已有GitHub仓库提PR（Pro起）… |
| 648 | Devin AI程序员 | 外派驻场的AI程序员工位在云端自带电脑：给ticket它在隔离VM规划读仓写代码跑测试开浏览器验证交回PR，Cloud异步会话+Desktop原Windsurf编辑器指挥台+CLI+Review审PR+Bots经理agent带队… |
| 649 | Cursor AI编辑器现名Grok Build | VS Code整栋楼改AI工坊：Tab预测多行编辑、Agent跨文件搜改跑命令、Agents Window并行+worktree、Cloud Agents交PR、Bugbot审PR、规则/Skills/Hooks/MCP/插件市场上下文层… |
| 650 | 六百五十站综合（SYNTHESIS-650） | 601–649 商场柜台全格收成选型定版：四十九家零引入常驻——credits是私印货币先折实物再比价、商用权绑生成时刻升级不追认免费旧作、训练默认开注册先关退出不追溯、出口（下载/Git同步/标准工程）与语言适配决定能不能押、免费墙（月帽/终身帽/不能下载/只跑Lite）藏在帮助中心、双店面两套账、star再添招牌/前身/仿品/邻柜/方向盘/零票六形状 |
| 651 | Windsurf AI编辑器现名Devin Desktop | 外派程序员公司买下的本地工坊：VS Code fork完整IDE+Agent Command Center指挥台+Devin Local本地agent+一键派Devin Cloud+ACP调度第三方agent同台，与Devin同套餐同池Free Tab不限量墙在agent quota，训练默认开Free无退出，CVE-2025-62353/2026-3061… |
| 652 | Trae AI编辑器字节跳动 | 字节自家商场AI工坊与抖音剪映同楼：VS Code内核IDE+Agent模式原SOLO+云任务并行+办公产物同壳，双店面两套账国内trae.cn人民币积分（Free月赠500+签到50/天、Pro连续¥89/4000积分、增购¥50/千分最亏、全国产模型）对国际trae.ai美元用量（含额等于月费、Free无SOLO、GPT/Gemini内置），自定义模型B… |
| 653 | Kiro AI编辑器AWS | 先写施工图再施工的工程监理式工坊房东AWS：spec三件套requirements/design/tasks人审图agent照图施工+Steering常驻规矩+Hooks事件自动化+MCP，IDE/CLI/Web/移动同池… |
| 654 | Warp AI终端 | 终端本身改带工头的工坊：命令Block分组喂上下文、Agent Mode终端里读仓改码跑命令、Agent Profiles四档自主度+命令allow/deny正则、Warp Drive存Workflows/Rules、MCP/Skills/AGENTS.md，桌面+CLI进SSH+Oz云agent+Factories工厂一排… |
| 655 | 腾讯 CodeBuddy 现名 WorkBuddy Code | 腾讯自家商场 AI 工坊与微信云服务器同楼：IDE 对话即编程 PRD→设计→代码→部署+插件 VS Code/JetBrains/微信开发者工具+CLI 任务编排 Subagent/MCP/Skills/Hooks+微信小程序远程下任务审批四入口同一工头，生态纵深小程序/CloudBase/EdgeOne/CloudStudio… |
| 656 | 通义灵码现名 Qoder CN / 国际版 Qoder | 阿里自家商场AI工坊与云服务器百炼千问同楼：桌面整段委派专家团+IDE补全Ask Agent+JetBrains插件+CLI四入口同一Credits池，招牌Repo Wiki先把整仓库读成结构化知识库再动手、国产模型全家桶Auto路由… |
| 657 | 百度文心快码 Comate | 百度自家商场 AI 工坊与文心千帆同楼：插件形态这排最全 VS Code/JetBrains/Visual Studio/Xcode/Eclipse+CLI+独立 AI IDE 不换编辑器，Zulu 多智能体拆任务子智能体隔离并行，Code/Plan/Spec 规约/Mission 多任务/Figma 转代码模式分工… |
| 658 | 豆包 | 字节自家商场全能柜台与抖音/剪映/即梦/Trae 同楼：对话（聊天写作翻译 PPT 生图生视频录音转写）+豆包工作派活（本地电脑读磁盘跑代码须开机/云电脑沙箱关机能跑闲置销毁、定时任务飞书技能）；免费基础对话联网搜索不限次数、高级功能只写满足日常次数无数字、桌面端30天体验不自动扣费… |
| 659 | Kimi 助手 | 长桌宴宴会厅：K3/K3.1 Pro 1M窗口整本书一轮读完+Agent（原OK Computer）调20+工具交网站文档表格PPT+Deep Research万字报告+Swarm至多300子agent并行+Claw云端常在线+Work桌面操控本机… |
| 660 | DeepSeek 助手 | 原厂免费试吃窗口只卖一碗面两个开关：一个聊天框+深度思考+智能搜索（2026-09快速/专家/识图模式合并自动决定），能传PDF/Office/图片贴链接读网页语音交互，不能生图生视频无团队版无整包派活… |
| 661 | ChatGPT | 海外全能商场总店：聊天/搜索/读文件/生图/语音/Deep Research/记忆/项目/定时任务+Work长任务云浏览器+Dots常在线agent+Codex一栋楼，agent mode与个人自定义GPT已退役旧教程墓碑… |
| 662 | Claude | 海外写作+编码同桌：聊天/写作/读文件/搜索/记忆/Projects/Artifacts/Research/连接器与Skills+Cowork桌面agent+Claude Code一账号一池，模型Haiku5.5/Sonnet5.6(Free默认)/Opus5.6付费/Fable5.2最难… |
| 663 | Gemini | Google 全家桶管家住 Gmail/Drive/相册/YouTube 同楼：聊天/搜索/Deep Research/Canvas/Skills(原Gems 2026-12-17移除墓碑)/Tasks(原Spark)/生图生视频+Gemini in Workspace/Chrome+Antigravity，模型 Helium快线接替Hydrogen/Neo… |
| 664 | Grok AI助手 SpaceXSI原xAI | 住在X新闻编辑部里的助手卖实时与整栋楼一张票：实时吃X帖子+网页搜索带引用、多agent并行、Imagine生图生视频、Voice、Projects/记忆、Grok Bot云端任务agent、Grok Build编码与X Premium权益2026-10-12起并入The X Subscription（Free有限无Bot无生视频、Plus $8功能墙档无B… |
| 665 | 腾讯元宝 | 腾讯商场全能柜台与微信/QQ/腾讯文档/腾讯会议同楼招牌是住在微信隔壁：混元+DeepSeek双模型同界面切换、联网搜索翻微信公众号长文、微信聊天记录一键转发总结拟回复抽待办、公众号视频号评论区@元宝、元宝派AI进群聊每派上限约100人、2026-07起智能体免费交PPT/Word/Excel/PDF/HTML… |
| 666 | 通义千问App／千问 | 阿里商场全能柜台淘宝/支付宝/高德/云服务器同楼：对话/思考研究/读500页文档/写作PPT编辑器/录音纪要/生图生视频Wan/代码/语音通话/智能体广场/生活帮手+工作助理千问Go本地云端双模式手机远程下任务交付成品文件+定时任务… |
| 667 | 文心一言／文心助手现名百度文心 | 百度商场全能柜台与搜索文库网盘同楼招牌中文知识+搜索结合坚持全免费：多模态深度搜索/中文公文写作/AI PPT/任务托管多步骤交报告/生图视频/视频通话方言，文心5.0 2026-01上线5.1 2026-05免费层能切当前模型… |
| 668 | 智谱清言 | 清华系原厂多Agent派活柜台招牌是GLM模型+Agent交付无生态同楼：AgentMore多Agent云端协作对话/任务双模式、自动规划联网搜索写代码运行数据分析交PPT网页研究报告+清影生视频AI画图视频通话云知识库记忆技能定时任务、邻柜AutoGLM手机云设备Agent… |
| 669 | MiniMax／海螺AI助手 MiniMax Agent现名MiniMax Code | 全模态原厂食堂堂食包间服务员能进你家厨房：对话研究文档PPT表格网站+桌面端绑本地目录读文件跑终端看变更内置浏览器调试+Chrome/Edge扩展进已登录浏览器点击填表+电脑操控+Agent Team多agent+定时任务电脑唤醒跑+技能记忆插件+IM远程下任务，Coding/Work双模式… |
| 670 | 阶跃星辰跃问现名阶跃AI助手 问小跃/Step Agent/StepClaw | 多模态原厂双柜台：前台问小跃多模态问答写作+实时语音视频通话+拍照问+知识库+深入核查/研究交报告+语音复刻TTS+记忆，后台Step Agent/StepClaw云端一键部署关机也跑完成推送+桌面伙伴本地文件定时任务、跨端接指令一键接飞书、技能库扩展；App模型口径停Step 3.7 Flash旗舰Step 5是否进助手菜单未明文模型发布≠助手能用… |
| 671 | 纳米AI／360 纳米AI搜索+纳米Work | 360商场多模型美食广场不自己掌勺：十六家大模型一卡通吃（点名DeepSeek/智脑/通义千问，发布会口径曾称80多款认App菜单）+MCP万能工具箱可自加+多智能体蜂群分工、文字语音拍照视频四种搜法、一句话交专家级视频报告PPT、知识库导入文档、超级搜索跨平台小红书抖音淘宝京东雪球边搜边验证… |
| 672 | 秘塔AI搜索 Metaso | 中文资料室带出处答题柜台卖出处不卖答案：全网/学术/文库/播客四范围简洁深入研究三档、结构化答案带引用角标+大纲脑图表格+导出Word/PDF、文库研报论文课件语义检索、学术文献摘要参考文献但已声明停收知网题录摘要；周边幻灯片/学点啥音频PPT/上传问答/专题知识库/知识岛付费专题/自定义技能/视频生成基于MiniMax H3/搜索API… |
| 673 | 腾讯 ima AI知识库 | 微信隔壁私人图书馆+驻馆研究员：公众号文章/微信文件/PDF网页图片音频入库搜读写作、带出处问答/AI笔记/2小时录音纪要/导图播客小测，copilot多步任务记偏好接skills/MCP，共享订阅付费知识库广场… |
| 674 | NotebookLM现名Gemini Notebook AI知识库 | 只读你给的书的研究助理+播客制作间：来源围栏内答题逐句带引用、Studio一料多吃Audio/Video Overview双主持播客讲解视频报告导图闪卡幻灯片、Fast/Deep Research先捞资料再挑进本… |
| 675 | 扣子 Coze 现名 TRAE 轻量版 | 字节商场Agent员工宿舍+流水线车间+对外柜台：旧招牌拖画布搭Bot（提示词/插件/工作流/知识库/数据库/记忆发布飞书微信抖音小程序Chat SDK API），3.0转向养一队Agent（多人多Agent项目/长期记忆工作台/编程视频项目/行业模板/云手机云电脑/Agent邮箱/接入本地云端Claude Code Codex OpenClaw）… |
| 676 | labring/FastGPT | 企业知识库图书馆+问答柜台+流水线车间：文档切段向量化、混合检索重排引用可改、Flow可视化工作流双向MCP、分享iframe运营日志；三本账云服务Free¥0一百Credits六百索引1成员/Basic¥99四千Credits五成员/Advanced¥599两万五千Credits五十成员年付付10用12，社区自托管Docker地板2核4GB百万向量4核8G… |
| 677 | Dify Cloud 托管柜台 | 租整栋写字楼：租金按workspace收、电费另算——Sandbox免费200 AI credits一次性仅基础模型+500 app runs/月（2026-12-17新规）+50 RPM+1成员5应用50文档50MB+触发器1000总量不刷新… |
| 678 | n8n Cloud 托管柜台 | 租流水线工厂按开工次数收租：整条workflow跑一遍算一次不管几步，全档无限用户/活跃workflow/全集成，墙只在次数并发时长历史；试用14天无卡1000次/Starter $24年付$20月2500次5并发5分钟7天日志/Pro10k $60年付$50月一万次20并发40分钟30天/Pro50k $144年付$120月五万次50并发，满额单价$8→$… |
| 679 | Zapier 自动化平台 | 海外SaaS万能插座墙按成功动作收费：集成一万+应用零运维，task=每个成功动作1个（触发/Filter/Paths/Formatter/失败全免费，AI步按模型档1/3/5、Code超30秒加计、MCP调用免费至2027-01-05后1个）… |
| 680 | Make.com 原 Integromat 自动化平台 | 海外SaaS可视化流水线车间按模块跑一次收费：集成3000+应用全档开放，微信公众号官方原生集成（交AppID/AppSecret）、抖音微信文章只有第三方Partner抓取、小红书无原生… |
| 681 | IFTTT 自动化平台 | 消费应用万能遥控器不是流水线车间：1,000+服务偏手机/智能家居/传感器，一句话规则触发+查询/filter+多动作+AI步+IFTTT.ai MCP让外部agent用已连接服务… |
| 682 | 影刀RPA | 住在电脑里的数字员工一双替你点鼠标的手：不靠API模拟人看屏幕点按钮填表单读Excel，ERP财务软件电商后台微信钉钉没接口老系统也能串，设计器拖拽+录制+元素捕获可嵌Python/JS，运行器Win/Mac/信创Linux/Android，2026叠AI WorkOS判断与执行分工… |
| 683 | UiPath RPA平台 | 企业级数字员工派遣公司不只卖手卖人事制度：Studio培训学校拖拽或C#编流程、Robot员工有人/无人值守、Orchestrator人事部排班队列凭据权限考勤、Maestro总调度agent判断+机器人确定性执行+人批例外一条可审计流程，老桌面应用Citrix SAP主机终端纵深+治理审计是独占格… |
| 684 | Microsoft Power Automate 自动化平台 | 微软商场自动化总服务台云端流水线与桌面机器人同一张票：云流连接器搬运Outlook/SharePoint/Teams/Excel/Dataverse审批通知、桌面流Windows模拟键鼠RPA、流程挖掘AI Builder，与M365/Dynamics/Azure同楼房租已付是独占格… |
| 685 | Lindy AI agent平台 | 住在Slack和收件箱里的团队AI同事卖教一次以后自己干：每人私人Lindy（iMessage/SMS/Slack私信/邮件/Chrome扩展）+团队共享频道@，技能40+内置自定义剧本、记忆可看可改、Routines定时事件触发自然语言过滤、Watch and Learn录屏演示变技能、会议纪要跟进、自己的美加电话号码接听当前台外呼打商家、预约链接、Lin… |
| 686 | Gumloop AI agent平台 | 全公司共用一间agent车间按电表收费不按人头：agent/技能/连接器凭据/Company Brain/credits池全队共享一人搭好全队用，旧拖拽Workflows标Legacy现行chat驱动Agents（模型35+含国产五家可BYOK/指令/连接器400+/技能可GitHub同步/Brain带引用/子agent/敏感调用审批），触发聊天Slack … |
| 687 | Relevance AI agent平台 | GTM部门人力外包公司招一队AI员工：专员agent组Workforce多agent交接（AI自决交棒/固定Next step）、Tool输入步骤输出流水线agent靠描述选工具、Knowledge内置RAG、Invent一句话生成/Marketplace克隆专员、2000+应用1000+触发器CRM收件箱上岗… |
| 688 | CrewAI Cloud/AMP | 剧组片场出租免费试拍50场后只谈包场：Studio可视化+AI copilot/GitHub集成/tracing/guardrails/cron/REST+webhook+Slack触发/crew导出MCP，Basic $0含50次workflow executions/月且含额=上限超额不卖、2 automations，日更1次30次/月免费当口粮双日更第… |
| 689 | LangSmith/LangSmith Deployment | 黑匣子+质检车间+托管机房一栋楼，席位只是地板：tracing记trace原文回放/evals datasets prompt版本化/Deployment托管Agent Server（Fleet/Engine/Sandboxes/Gateway同电表LSU 1=$1）… |
| 690 | Vapi 语音agent平台 | 电话营业厅房东兼总机不卖菜只收房租水电：Assistant=提示词+模型+转写器+声音+工具，Squad多Assistant带上下文交接（旧Workflows 2026-08-18退役），工具function calling事件POST Server URL四级（assistant-request 7.5秒硬限/默认超时20秒重试显式配），campaign批… |
| 691 | Retell AI 语音agent平台 | 装修好的电话客服营业厅卖运营不用写流水线：单prompt开放对话或Conversation Flow节点图锁固定顺序话术、Conductor AI副驾搭agent、知识库RAG前10免费、warm transfer/IVR导航/语音信箱、Dialer外呼带DNC改号TCPA预检替代旧Batch、模拟测试+AI QA打分+A/B分流+通话后抽取同步CRM… |
| 692 | Bland AI 语音agent平台 | 自研全栈一口价连锁餐厅：转写/模型/语音/编排全自家零第三方AI子处理商，Agent+Pathways节点图+Norm草稿，中文zh在册但新版语音英文为主逐项实测… |
| 693 | Intercom Fin AI客服 | 按件计酬外包客服员工位另租：读知识库/Guidance在聊天邮件WhatsApp SMS社媒语音先答转人工同收件箱，Procedures多步流程/Fin Vision/模拟测试，45+语言含简繁中文，官方解决率76%自报第三方56–66%… |
| 694 | Zendesk AI AI客服 | 工单大楼自家计件客服员房租照收件另算：邮件工单/messaging/社交/语音一队列，AI agents全档含按automated resolution计件含额极小（Team 5件/席/月、Pro 10件、Enterprise 15件年帽10000）超额预购$1.50/件按量$2.00，席位Support Team $19/Suite Team $55/Su… |
| 695 | Crisp 客服/Hugo AI agent | 小店整租客服柜台房租一口价电费另算：按workspace不按席不按会话数，Free $0/2席/100档案无AI且历史>1月隐藏、Mini $45/4席开邮件收件箱与Hugo、Essentials $95/10席才开WhatsApp/Instagram全渠道+知识库+工作流、Plus $295/20席超席$10（Mini/Essentials不能加席第5/1… |
| 696 | Chatwoot 开源客服/Captain AI | 可买断图纸的客服柜台柜台免费AI店员按件雇：网站聊天/邮件/WhatsApp/IG/Telegram/LINE/SMS/TikTok/语音一收件箱简体中文在册微信抖音小红书无原生… |
| 697 | HubSpot CRM/Breeze AI | 客户关系大楼免费试吃柜台在门口四本账在楼里：Smart CRM地基+Marketing/Sales/Service/Content/Data/Revenue六层一栋楼打通简繁中文在册微信抖音小红书无原生（微信靠第三方连接器另账）；免费$0限2用户1000联系人邮件2000封/月全带品牌标无工作流（2024收紧旧百万联系人教程墓碑）… |
| 698 | Salesforce Agentforce CRM/AI员工 | 摩天楼物业自营AI员工派遣先有楼再雇人：agent长在Salesforce org上原地干活继承行级字段级权限、Data 360数据中台、Trust Layer安检… |
| 699 | Attio CRM/Ask Attio | 自己长出来的客户关系图谱：连邮箱日历自动建档富集零录入、objects/attributes/lists乐高数据模型、Universal Context汇邮件会议通话产品用量、Ask Attio/AI属性/Workflows agent住记录里干活、API/webhooks/App SDK/官方MCP全档含Free… |
| 700 | 七百站综合（SYNTHESIS-700） | 651–699 写字楼全格收成选型定版：四十九家零引入常驻——计费单位从credits进化到结果/动作判定权在厂商先问口径、席位/workspace一口价/计件三种房租形状悬崖藏在人数与含额、BYOK是出口保险平台费照收、训练默认开蔓延企业档干净的记名、微信/抖音/小红书全排无原生账号自动化不上、换招牌换东家加速到月级、免费档四种死法 |
| 701 | Twenty CRM 开源CRM/AI agents | 可买断图纸自己盖楼的客户关系系统：objects/fields/views全自定义不限量、邮件日历同步、workflows/AI agents/TypeScript Apps/API/webhooks/MCP全档含… |
| 702 | Odoo ERP/CRM | 可自己盖的百货大楼CRM只是柜台：销售库存制造采购会计电商网站HR POS几十app共用一库一条流，One App Free $0单app不限人数不限时真口粮装第二app整队付费、Standard首年$24.90常规$31.10/人/月年付全app只限Online不能自定义模块（10人首年$2,988常规$3,732）、Custom首年$49常规$61加St… |
| 703 | ERPNext/Frappe ERP | 图纸全公开没有精装修付费层的百货大楼房租按用电量不按人头：会计库存采购销售制造项目CRM一库一条流，GPL-3.0全模块免费无付费功能墙无per-user费（对照Odoo完整会计锁Enterprise按人订阅），Frappe Framework MIT低代码DocType定义即生成表单权限REST API、bench多site多app定制走自定义app进gi… |
| 704 | Airtable 数据库/应用 | 按编辑人头收租的共享表格车间表格像Excel骨子是关系数据库：base/table/record/field带类型链接公式rollup，视图grid/kanban/calendar/Gantt/form同数据不复制，Interface Designer拼内部应用、Automations传送带、Omni AI工头一句话建base、Field Agents单元格… |
| 705 | NocoDB fair-code Airtable替代/自有SQL表格层 | 给自家数据库装会长API的智能表格玻璃：接PostgreSQL/MySQL/SQL Server/Oracle live表不搬家或自管表，视图/链接lookup rollup公式/Classic Apps/Workflows/每表REST API+Swagger/webhook/MCP… |
| 706 | Baserow 真OSI核心开源数据库/应用平台 | 图纸真公开自己盖的共享表格车间长出应用与agent工位：Django+Nuxt+PostgreSQL+Redis，Database/Application/Automation/Dashboard/Agent Builder(beta带审批门)五件套、Kuma AI工头一句话建库、MCP 75+工具全档含Free… |
| 707 | Grist 关系型电子表格/文档即SQLite | 一本会算账的活页账本每本账一个SQLite文件：列有类型表真引用、公式Python全标准库兼容Excel函数、视图卡片图表日历表单widget拼页面、访问规则细到行列单元格服务端执法免费档就有… |
| 708 | 飞书多维表格/Lark Base 协作表格 | 住在办公大楼里的共享表格车间房租按全楼人头收：与聊天审批文档同楼是独占格，免费100人真口粮但行列权限锁专业版¥80、单表2,000行墙、AI积分另账¥9,900/年起、索引列永远可见、历史只能整表还原 |
| 709 | 钉钉AI表格（原多维表）协作表格 | 另一栋办公大楼里的共享表格车间房租按人头电费按算粒：组织管理纵深是独占格，标准版免费、高级权限全档可用差异在角色数、行数2万/5万墙、起购20席悬崖、算粒¥0.049线性无量贩折扣第二本账、隐藏列不等于没权限 |
| 710 | 企业微信智能表格/微信生态办公 | 第三栋办公大楼后门直通微信客户客厅：基础免费不按人头、智能表格自动同步微信客户单表10万行、钱在认证年审¥300起+外部联系人超2,000整档约¥0.1/位+会话存档涨价后¥900/人/年起+AI点数内测约¥0.054/点、僵尸名额占坑、客户资产锁定最深 |
| 711 | monday.com 工作管理/AI work platform | 按整排工位出租的彩色看板车间AI工人另买电：board/item/类型列同数据换视图（表格看板甘特日历工作量仪表盘），Free 2席3板无AI、Basic $9/Standard $12/Pro $19席/月年付，**席位按桶卖起购3席后5/10/15整桶跳**（6人付10席、11人付15席，viewer免费不限量先降级再数桶），甘特自动化guest Sta… |
| 712 | ClickUp 工作管理/AI work platform | 什么家具都塞得下的全能车间免费不要钱但储物柜只有60MB：Workspace>Space>Folder>List>Task深层级+15+视图+Docs/Chat/白板/表单/工时/仪表盘/Brain²/Super Agents同楼，Free Forever成员客人任务不限、5 Spaces、60MB附件、5自动化100 actions/月，**墙在永不重置的… |
| 713 | Asana 工作管理/AI work platform | 按整排工位出租、任务只有一个负责人的项目车间AI同事按件收费：任务/项目/组合/目标一条线换视图，Personal免费至多2席无自定义字段无规则无AI是双人试吃，Starter $10.99/Advanced $24.99席/月年付**席位按桶卖**（最少2席、2–5逐席、后步长5/10/25/50，12人付15席，客人免费先降级再数桶）、不退款，Advan… |
| 714 | Linear 项目管理/agent宿主 | 为软件团队量身定做的极速工单车间agent不占工位干活另买电：issue/cycle/project/initiative一条线键盘流+本地同步引擎零延迟手感，2026长成agent宿主（Linear Agent可指派@提及全档含Free不烧credits、第三方agent接活不占付费席位、云端coding session写代码开PR、Automations… |
| 715 | Plane 开源项目管理 | 图纸公开可以自己盖的工单车间精装修按人头：work item/cycle/module/epic/initiative/intake/Pages一条线，Jira纵深+Linear脸+数据住自己机房三者同框… |
| 716 | Jira / Atlassian Rovo 项目管理 | 企业工单大楼物业兼总调度AI工人Rovo按件买电：工作流/权限方案/JQL/Marketplace生态纵深+Confluence/JSM同楼，Free $0至多10人2GB无Rovo权限粗、Standard $9.70/Premium $19.60席/月月付分段累进按峰值人数、年付固定档10人$950/$1,950第11人整档跳+$500/+$1,000、E… |
| 717 | Slack AI / Slackbot 团队沟通 | 海外团队茶水间兼公告栏AI同事Slackbot按周限量：频道/huddle/canvas/workflow+2,600 app+Connect跨公司频道，Free $0成员不限但只看90天历史满1年删、10 app、无客人无workflow无AI，Pro $7.25/Business+ $15席/月年付（月付$8.75/$18）、Enterprise+询价… |
| 718 | Discord 社区 | 免费开放社区广场俱乐部房：文字语音舞台论坛+角色权限+AutoMod+bot生态拼装，Free $0服务器频道语音无限历史全免费（对照Slack 90天墙）、墙在上传与画质… |
| 719 | Telegram 平台/Premium/Stars | 免费广播城市频道电台群广场bot街边摊：公开频道+20万群+bot/Mini App一体、Free $0无限云存储2GB文件加入500群/频道历史全留是这排最慷慨免费层，Premium $4.99/月$35.99/年（直购约$28.99）4GB上传不限速转文字整聊翻译去赞助广告上限翻倍、**Business不单独卖全含Premium**几人答客几份… |
| 720 | WhatsApp Business Platform/Cloud API 消息渠道 | 海外客户口袋柜台房东按句话收费还规定开口时机：opt-in地基+客户开24小时客服窗（窗内自由回复窗外只发预审模板、商家开不了窗）+模板三类Meta定类（混促销改判Marketing）+质量评级低质模板暂停+限额按portfolio共享250→验证升2,000→自动10,000/100,000/不限… |
| 721 | Mattermost 开源团队聊天 | 自己盖楼的Slack图纸分两套：**Team Edition MIT编译版$0历史不限、墙在250激活用户上限（v11由1,000降）+无SSO**（GitLab SSO已拆防绕付费墙）… |
| 722 | Zulip 开源团队聊天 | 每张桌子贴话题标签的茶馆：频道是房间topic是桌子、未读按桌折叠静音按桌不按频道、隔夜按桌补课，独占格异步长讨论不淹没；**自托管全功能免费不限用户不限历史含SAML/OIDC/LDAP/保留/导出无Enterprise目录**（对照Mattermost721四层拼盘），唯一墙官方移动推送职场免费至多10用户、开源/研究/社区Community档无限免费… |
| 723 | Rocket.Chat 开源聊天 | 自己盖楼的Slack前台兼客服柜台：独占格Omnichannel全渠道客服（网站/WhatsApp/SMS/Telegram进同一收件箱）+私聊E2EE（公开频道无、加密消息不进搜索）+Matrix联邦… |
| 724 | Element/Matrix 托管柜台 ESS | 邮局连锁加盟总部：客户端免费登录任意homeserver、ESS把Synapse+MAS登录+Element Call+Web+Admin+Hookshot+PostgreSQL+HAProxy打成Helm图K3s单机起，独占格联邦+E2EE+主权三件同框（别家服务器的人不注册直接进房间、加密房间只见密文）… |
| 725 | Signal 加密通讯 | 非营利邮局信封内外都封死：消息/通话/群聊默认端到端加密无未加密模式，sealed sender服务器只见收件人、private groups不存群成员/群名、资料加密，独占格默认加密+元数据最小化+无广告… |
| 726 | Zoom AI Companion→Zoom AI+ZoomMate 视频会议 | 按主持人席位收租的会议大楼AI书记员免费驻场办事员另买电：独占格跨组织会议存量+会议/聊天/文档/白板/Clips同楼；Basic $0/40分钟群会AI试吃（每月3摘要/3笔记/20查询）… |
| 727 | Microsoft Teams / Copilot 会议沟通 | 微软商场会议聊天中枢房租常含在M365里AI书记员三张票：Copilot Chat含在合格M365只是联网聊天不等于会中Copilot、Teams Premium $10买智能回顾/翻译/高级保护、M365 Copilot买会中问答/Facilitator/跨工作数据，智能回顾两边都有别叠买… |
| 728 | 腾讯会议 AI | 国内会议大楼AI书记员按项目发月票：独占格微信/QQ登录链接即入会+会议/录制/逐字稿/元宝笔记/问元宝/AI同传/AI托管同楼，代价AI五张分项月票互不通用（逐字稿/元宝笔记按分钟标准与极速分开、智能纪要按次、AI同传按分钟、CLI/MCP按天）… |
| 729 | Jitsi as a Service/JaaS 托管柜台 | 会议室加盟柜台按月活端点收租不按时长：Dev $0/25 MAU、Basic $99/300、Standard $499/1,500、Business $999/3,000、超额$0.99/MAU自动扣不封顶含额不结转，升档不买折扣只买含额（100 MAU留Dev超额$74.25反便宜）… |
| 730 | Daily.co 视频API柜台 | 按人·分钟打表的出租会议室与JaaS729互为镜像：每月首10,000 participant-minutes免费月重置无卡全API（4人半小时=120约83场）、视频$0.004/人·分纯音频$0.00099但会话出现过一次视频轨整场按视频价、无硬顶超额自动扣、量贩折扣阶梯已撤改谈销售… |
| 731 | LiveKit Cloud 托管柜台 | 转播站加盟柜台两块电表+agent工时：Build $0硬顶（1,000 agent分钟/5,000 WebRTC分钟/50GB下行/$2.50 credits、见顶拒新请求不自动扣）是真口粮，Ship $50/月（5,000 agent分钟超$0.01、150k WebRTC分钟超$0.0005、250GB下行超$0.12/GB），Scale $500/月… |
| 732 | 声网 Agora 实时音视频柜台 | 自带高速公路的出租会议室：SDK嵌App/网页/小程序、频道即房间、语聊房/连麦PK/互动直播/云录制/信令/IM一柜台，独占格国内+出海双主场与弱网存量；**每月10,000标准分钟免费**（音频1/HD约4/FHD约9折算，4人半小时HD约够20场、音频约83场，免费先吃便宜档），牌价音频$0.99/HD$3.99/FHD$8.99/2K$15.99每千… |
| 733 | 腾讯云 TRTC 实时音视频柜台 | 腾讯同楼版声网：Call/Conference/Live/Chat/RTC Engine/Conversational AI拆产品线按SDKAppID逐个买套餐、与IM同账号体系… |
| 734 | Twilio 通信API柜台 | 电话网的万能插座：短信/语音/WhatsApp/RCS/Verify/号码/Video/Segment/Flex一账号一账单，独占格覆盖与完成度，单价偏贵（Telnyx/Plivo约半价到八折）… |
| 735 | Telnyx 通信API柜台 | 自家电网批发插座对Twilio734商场插座：美国短信$0.004/段+运营商透传整账约$0.0085/条、1万条$85对Twilio$133省约36%，语音Voice API$0.002+SIP出呼约$0.007/分半价入呼$0.0052，号码$1/月+短信开通$0.10，10DLC注册费透传不加价（品牌$4.50/审核$15/月费$1.50–10低量首年… |
| 736 | Plivo 通信API柜台 | 店面改卖AI接线员短信柜台搬进包厢：按量档$10免费额度无卡只覆盖美国+印度（SIP/音频流/Agent Studio/号码/Koyal TTS $0.0065/千字符/Mayna STT $0.09/小时，2请求/秒50并发月上限$2,500），Voice AI Agent $0.03/分含模型转写编排+电信整账出呼$0.0415/入呼$0.0355/SI… |
| 737 | 阿里云短信/腾讯云短信国内双柜台 | 同价带邮局差在寄丢退不退钱与个人能不能开户：签名+模板双审+运营商实名报备全程10–15工作日未报备拦截，长短信签名+正文≤70字1条>70按67拆上限500字；阿里双轨按量验证码/通知¥0.045起梯度至¥0.038推广恒+1分、通用包1000条¥50起三类同价扣条24月有效、**国内成功回执才扣72h明确失败不扣**… |
| 738 | Resend 邮件API柜台 | 开发者邮局两块电表：Transactional Free $0真口粮3,000封/月+**100封/天硬顶**（UTC日重置、3域名、超额无按量第101封429，墙在日爆发不在月量），Pro $20/5万封、$35/10万封超额$0.90/千封，Scale $90起10万封阶梯至$1,150/250万——同10万封Pro$35对Scale$90**升档买域名… |
| 739 | Postmark 邮件API柜台 | 老牌事务邮局一块电表两条车道：**Message Streams事务/广播基础设施与IP段完全分离**、抑制名单按流、广播强制退订，代价新账号人工审批（未批只能发自有域名412）、冷邮件买名单全禁、名单自己管无活动报表… |
| 740 | SendGrid 邮件柜台 | 老牌大邮局两张订阅叠加：Email API按封数（Essentials $19.95/5万、$34.95/10万共享IP，Pro $89.95/10万起至$1,099/250万含1独享IP/subuser/SSO/1000 teammates）与Marketing Campaigns按联系人+封数（Basic $15/5K/15K无自动化、Advanced … |
| 741 | Amazon SES 邮件柜台 | 云厂商批发邮局四种价并行：à la carte **$0.10/千封**恒定无月费、Essentials $0.16→$0.14→$0.11含VDM、Pro $0.22起+$105/月含托管独享IP+2,500次验证+全球投递、Enterprise $0.23起+$500/月买多租户永不回本… |
| 742 | Mailgun 邮件柜台 | 老牌开发者邮局寄信收信验地址一柜台：Free $0 100封/天硬顶（月约3,000、1域名1用户1入站路由、日志1天正文不存、无卡沙盒只发5个授权地址）、Basic $15/10K超额$1.80/千封、Foundation $35/50K超额$1.30与$75/100K超额$1.10（1,000域名/RBAC/完整入站路由/日志5天正文1天/100K含1独… |
| 743 | Buttondown newsletter柜台 | 极简小邮局按通讯录人数收租卖报零抽成：Free $0/100活跃订阅者（含Markdown编辑器/自定义域名发信/托管归档/追踪默认关，2022-06由1,000砍至100墓碑）、Basic $9/1,000、Standard $29/5,000、Professional $79/10,000、Advanced $139/20,000（年付10×月付），悬崖… |
| 744 | beehiiv newsletter柜台 | 商场里的邮局免费名单大变现上锁：2026-10-01改名Launch→Free/Scale→Lite/Max→Pro旧教程墓碑，Free $0/2,500活跃订阅者无限发送含网站/免费推荐网络/API（Buttondown743免费名单25倍真口粮）但**付费订阅/Ad Network/付费推荐/推荐奖励/自动化/自定义域名全锁Lite起**墙在变现不在发送… |
| 745 | Substack newsletter柜台 | 商场免费摊位卖货抽一成客流是商场的：发布/托管/发送$0订阅者无上限、付费免费档就能开（三家免费墙最低真口粮），独占格是读者网络（刊刊互推+Notes短帖流+阅读App，官方口径驱动约50%新免费/25–30%新付费订阅）… |
| 746 | Kit（原 ConvertKit）邮件营销柜台 | 带集市的卖货邮局免费大厅一万人流水线收费：Free $0/10,000确认订阅者无限广播/表单/落地页/标签分群能卖产品与付费通讯（beehiiv744免费名单4倍真口粮）但**无可视化自动化无邮件序列**/品牌保留/1用户/互推低优先级/付费推荐赚钱要付费档，超1万须升级才发… |
| 747 | Mailchimp 邮件营销柜台 | 老牌百货邮局按仓位收租：Free $0/250人500封/月250封/天（2026-01砍半、超限暂停发送、1席位1 audience无自动化，是试吃不是口粮，对Kit746免费1万人）… |
| 748 | listmonk 自托管newsletter | 自己开邮局邮票另买：软件$0订阅者/列表/用户无上限无功能墙，整账=VPS地板（示意$5/月1vCPU/1GB）+SMTP按封（SES $0.10/千封周更1k/10k/50k人约$5.40/$9/$25，对Buttondown743 $9/$79/$319、Mailchimp747 $26.50/$110/$385，托管按人头它按封）… |
| 749 | Mautic 开源营销自动化 | 自己开整间营销部：联系人含匿名访客/公司/分群/campaign流水线/表单/落地页/邮件短信推送/积分打分/阶段/A/B/动态内容/mtc.js追踪/CRM插件全套，软件$0联系人无上限无功能墙，自托管周更整账1k/10k/50k人约$10.40/$14/$30（VPS示意$10+SES按封）… |
| 750 | 七百五十站综合（SYNTHESIS-750） | 701–749 物业与邮电局全格收成选型定版：四十九家零引入常驻——计数单位就是产品先问数什么何时数僵尸算不算、免费墙会搬家从发送搬到变现自动化历史、出口分层名单能带走不等于生意能搬走、自托管软件$0不等于运营$0地板补丁税先算、国内三道墙支付通道/QQ到达率/三平台无原生、双免费版与许可拼盘、换东家改名加速、镜子账成对先问形状再比单价 |
| 751 | Shopify 电商平台 | 租商场铺位+用商场收银台：商品订单结账托管全包、主题/App生态最全、Sidekick AI店员全档含，代价客流自带（独立站自己引流）、不用Shopify Payments另收交易费Basic 2%/Grow 1%/Advanced 0.6%/Plus 0.2%（月流水$10k的Basic店$200压过套餐费）、铺位搬不走数据分层导出… |
| 752 | WooCommerce 电商 | 自己买地盖店图纸免费物业自己当：核心免费无功能墙**平台抽成0%第三方收款不加交易费**（对照Shopify751 Basic第三方+2%月流水$10k多交$200），内容站与店同楼结账随便改整库可搬出口这格最强… |
| 753 | Medusa 电商框架 | 不卖铺位卖收银机图纸：商品/购物车/订单/支付/定价/库存/履约约二十模块互不见内部、workflow串联带补偿回滚（发货失败自动退款释放库存），Store/Admin API+后台现成、**店面自己写自己托管**，独占格定制深度（B2B/marketplace/订阅/POS多是recipe自己搭不是装上就有）… |
| 754 | Saleor 电商 | 装一台GraphQL收银总机：商品/渠道/多仓/结账/订单/促销全在一个GraphQL端点、Dashboard只是客户端、**店面自己写自己托管**，独占格多渠道多仓成熟度（一份共享目录per channel控币种价格库存结账、每渠道恰一币种、拆分支付退货翻译原生，Medusa753的B2B多是recipe它装上就有），扩展走Apps独立服务+webhook… |
| 755 | Stripe 支付 | 整条街的收银台+账房+风控每柜台一块电表：Payments美国卡2.9%+$0.30无月费真口粮但固定费惩罚小额（$5约9%）、国际卡+1.5%换汇+1%、ACH 0.8%封顶$5（$625封顶大额便宜量级）… |
| 756 | Paddle MoR支付 | 替你当卖家的批发商：法律上先买下软件授权再转卖全球，发票抬头是它，全球销售税VAT计算征收申报缴纳+支付方式+订阅催收+拒付应答+买家客服全包，你收扣费后供应商费、所得税仍自己… |
| 757 | Lemon Squeezy MoR支付 | 被Stripe收购的小摊租约到期：MoR+文件/license key交付+联盟+邮件一站式曾是独占格，2024-07被收购、团队做出Stripe Managed Payments后收摊… |
| 758 | Creem MoR支付 | 新批发商专接AI软件小店：招牌3.9%+$0.40无月费国际卡无附加（$100到手$95.70、对Paddle756每$100省$1.20，$10实际7.9%，按含税总额算）；第二本账打款银行$7或1%取高（$700交叉、USDC 2%恒贵、换汇费另算）月流水$10k整账约$526差距比招牌窄，打款每月1/15最低$50手动排队+压款7–12天… |
| 759 | polarsource/polar | 图纸全公开的批发商：代码开源但MoR卖家身份在托管公司，自托管丢MoR变回自己扛全球税且须自有Stripe（大陆主体没有）；四档买费率Starter免费5%+50¢/Pro $20 3.8%+40¢/Growth $100 3.6%+35¢/Scale $400 3.4%+30¢，回本约月销$1,379/$5,634/$19,048，2026-05-27前E… |
| 760 | PayPal 支付 | 商场最老收银机顾客都认房租抽最狠：独占格是买家信任与钱包存量，钱包+收银台+争议裁判三合一但不是MoR全球税仍卖家账；美国Checkout 3.49%+$0.49（$100单$3.98对Stripe755 $3.20信任溢价、$5实际13.3%）、国际+1.5%、订阅无月费同价但催收发票税务弱买家自管取消… |
| 761 | Gumroad 数字产品 | 商场小摊整包：无月费无上架费，店面结账文件交付license key邮件workflows联盟全包，2025-01-01起MoR法律上先买下再转卖全球、销售税VAT/GST全包所得税仍自己… |
| 762 | itch.io 数字产品/游戏 | 独立游戏集市免费摆摊：无月费无上架费不挂广告、内容全归作者无DRM，游戏/素材/工具/漫画/书/原声同集市，PWYW最低价可0、jam办活动、co-op bundle多人权重分账、butler增量推送只传diff（构建未压缩上限30GB、网页约1GB、HTML5包1,000文件/解压500MB）… |
| 763 | Ko-fi 打赏/数字产品 | 路边打赏罐加小摊：一页收打赏/月度会员/Shop数字实物/Commissions约稿，钱直进自己PayPal/Stripe、无余额无打款日无最低额，客流自带无市场发现面… |
| 764 | Patreon 会员 | 老牌会员俱乐部会所：分档会费+帖子/视频100h月/聊天投票+免费会员漏斗+创作者互推/Explore发现网络（官方称2/3新付费来自已有其他会员者，客流不全自带区别Ko-fi/Gumroad，但付费帖不进发现流冷启动仍自带）… |
| 765 | Buy Me a Coffee 打赏会员 | 黄色小摊整包：一页收一次性打赏（默认$5支持者免注册）/无限会员档+一终身档/Shop无限商品/Commissions约稿/Wishlist/帖子私信直播提醒，无月费无上架费一档全包，客流全自带无发现流（区别Patreon764）、钱先过平台周三打款（区别Ko-fi763秒到）… |
| 766 | Etsy 电商市场 | 手作集市摊位+集市收银台：独占格买家存量与搜索客流（手工/复古/数字下载/定制礼物）不用自带第一批人，代价摊位按件收+成交抽成叠刷卡+集市规矩管品类与拍照、评价权重搬不走… |
| 767 | eBay 电商市场 | 全球二手长尾跳蚤市场+拍卖行：独占格买家存量与长尾搜索（二手/收藏/汽配/绝版件）拍卖一口价双形状，代价成交抽成按含运费含税总额、跨境叠国际费与收款换汇、等级改费率、评价权重搬不走… |
| 768 | Amazon Seller/FBA 电商市场 | 把货先押进全国连锁仓超再在货架竞价：独占格买家存量与Prime仓配信任（FBA仓配客服退货一包），代价先垫库存头程+每单五六块电表+流量另买广告+评价排名搬不走；**保持质疑拆三边界**——15%佣金是假整账（Professional $39.99/月或Individual $0.99/件41件回本、referral多数类目15%按含运费总额最低$0.30、… |
| 769 | Temu 卖家 跨境电商 | 给大批发商当供货商（全托管报供货价发国内集货仓，平台核价定价引流物流客服全包）或批发商给流量自己开零售店（半托管自主定价仍过比价、货压海外仓尾程退货库存自扛）；**保持质疑拆四边界**——零/低佣金无法核实（无公开价目表，全托管名义0%有效费埋供货价差第三方估2–5%，半托管佣金6–15%/8–15%/12.5–18%三说、支付费两说、月租$39有无两说，真… |
| 770 | TikTok Shop 卖家 跨境电商 | 直播集市摆摊：摊位便宜客流在主播手里，独占格短视频/直播冲动消费流量与达人联盟按成交付费，代价流量爆单断流同一天+分佣才是真房租+健康分掉档冻钱；**保持质疑拆四边界**——平台只抽6%是假整账（美区referral多数6%/珠宝二手5%按买家实付含运费平台补贴计基数、无另收刷卡费，2026-08博客称涨8%官方12-01类目表仍6%认后台账单… |
| 771 | SHEIN 卖家 跨境电商 | 服装厂试衣间开到全世界：LATR小单快返约100–200件测款爆款约5天返单库存周转30–40天，四扇门自营供货/全托管/半托管/自运营Marketplace加Xcelerator租供应链… |
| 772 | 速卖通 AliExpress 卖家 跨境电商 | 阿里全球批发市场四种租法：POP自运营/Choice半托管定价权在卖家菜鸟包物流/Choice全托管只供货/海外托管Local+本地仓；**保持质疑拆四边界**——佣金5%是假整账（POP类目5%–8%+交易服务费2.5%明面7.5%–10.5%叠物流广告汇损约12%，半托管佣金3%–6%与5%–8%口径打架入仓全免JIT减半是阶段政策，全托管0佣金按供货价… |
| 773 | Lazada 卖家 东南亚电商 | 阿里东南亚六国连锁商场中国卖家走LazGlobal跨境专柜：一张企业执照开五国店CSP统一后台，LGS分拣仓跨境或FBL本地仓；**保持质疑拆四边界**——免佣90天是假整账（旧6%–7%墓碑，马来佣金2026-08-14涨后多数15%–22%税前+8%SST+支付费3.78%本地整账20%–28%，跨境再叠技术支持费2026-08-17起4%马来含税4.3… |
| 774 | Shopee 卖家 东南亚电商 | 东南亚夜市集市中国卖家开跨境摊位：一张执照进多国CNSC统一后台，SLS直邮/FBS·3PF本地仓/轻出海/全托管三条路三份合同；**保持质疑拆四边界**——佣金5%–6%是墓碑（2026-02起跨境叠技术支持费5%含税，新加坡整账≈24.5%、马来≈27.5%+RM0.54/单、台湾12-11起15.8%+2.5%≈18.3%，本土另表16%–22%不能混… |
| 775 | Walmart Marketplace 卖家 跨境电商 | 美国连锁仓超的线上货架：买家存量导流+卖家竞争少于Amazon，代价企业主体+美国仓先垫库存；**保持质疑拆四边界**——无月租是假整账（类目佣金按含运费总价多数15%/汽车工业12%/电子8%/电脑6%，服饰美妆婴童食品分档整价一档非边际、$20.01服饰佣金跳$3.00悬崖，WFS仓配≤1lb$3.45仓储$0.75旺季超30天三倍超450天十倍，$30… |
| 776 | Wayfair 供应商 跨境电商 | 给北美家居连锁店当供货商不是摆摊：报批发base cost、Wayfair定零售价收钱缴销售税做客服、PO一件代发，独占格家居垂直流量与大件物流，代价定价权客户评价全归零售商只剩供货价与履约两杠杆… |
| 777 | Faire 批发平台 | 给独立小店供货的批发集市集市替小店赊账替你催款：独占格独立零售商存量+信用中介（零售商Net 60赊账首单60天免费退货风险Faire担、品牌按自选速度收款不等零售商付，10万+品牌数十万零售商30+国）… |
| 778 | Printful 按需印刷 | 你开店面它当后厨下单才做零库存客流全自带：独占格自有/伙伴印刷厂网络就近履约（美加墨拉脱维亚西班牙英国自有+巴西日本澳洲伙伴）+品控一致，接Shopify/Etsy/WooCommerce或API白牌直发… |
| 779 | Printify 按需印刷 | 印刷厂撮合市场自己一家厂都没有：70+独立厂140+设施2,000+产品逐个选厂或Choice自动路由，客流全自带接Shopify/Etsy或Pop-Up店面；**更便宜便宜在选厂不在平台**最便宜恤$6.66+运费$3.99+假期附加$0.40=$11.05卖$25毛剩$13.95，但同款Bella3001官方示例$10.98计算器$8.77差$2.21纯… |
| 780 | Gelato 按需印刷 | 全球本地印刷调度网自己不开厂：订单自动路由离买家最近合作厂选不了厂看不到谁印，32国本地生产送达200+国，客流全自带无自带店面接Shopify/Etsy/API；**90%本地90%五天到是营销口径**合作厂140+vs250+设施、本地率90/95/96%三说，书面保证只覆盖11国纸品类服装不在内偏远排除，实算到手国内3–6跨国5–8工作日… |
| 781 | Spreadshirt/Spreadshop 按需印刷双渠道 | 同一印刷厂两个门面：Marketplace集市厂里带客按件固定设计费（美区T恤约$3.25/卫衣$5.25/贴纸$0.85，2025-09-15起品类×三档质量×销售国，促销同比例扣量折码折叠加31%时$3.25→$2.24、免邮厂里独担，外部Amazon/eBay更低，AI改图仍付全额），Spreadshop免费店面收银客服退货销售税全包你带客赚零售价−底… |
| 782 | Redbubble 按需印刷集市 | 集市带客厂里全包只交图只赚加价截：设计套几十种产品、平台管搜索客流收银第三方制造发货客服退货多地间接税代收，零备货零垫单件成本，区别Printful778/Printify779/Gelato780客流全自带… |
| 783 | TeePublic 按需印刷集市 | 集市摊位发固定工资不给议价权：只交图平台套几十种产品定零售价管搜索客流收银第三方制造发货客服间接税，固定美元版税无加价旋钮区别Redbubble782；**保持质疑拆三边界**——一件T赚$4只在正价+Artisan成立（Artisan $4/促销$2、Apprentice $3/$1、贴纸$0.75/$0.50、徽章$0.50/$0.25，促销触发=全站促… |
| 784 | Society6 按需印刷集市 | 从开放集市改策展画廊商店先面试进门只拿固定版税：墙面家居品类买家存量+Trade批发渠道是独占格，平台定零售价管客流制造发货客服；**保持质疑拆三边界**——10%是base price的10%促销同比例砍你（2025-03-18起抱枕挂毯海报艺术微喷框画10%、其余与第三方市场Trade一律5%，收益=(base−折扣)×率，官方例$35抱枕赚$3.50占… |
| 785 | Threadless Artist Shops 按需印刷 | 免费自有品牌摊位+集市策展彩票同图双账：自己定价平台管印刷发货客服销售税，独占格是自有店赚全部差价、进Marketplace主街拿固定10%；**保持质疑拆三边界**——自己定价差价先被底价吃（收益=Net−(产品成本+5%Net)，Net先扣VAT与授权费，Classic tee成本约$16.74卖$25赚$7.01约28%、卖$22剩$4.16、每涨$1… |
| 786 | Zazzle 按需印刷集市 | 老牌定制集市自己带客才发高工资：请柬婚礼文具家居服装全品类可定制，平台管客流收银制造发货客服只交图；**保持质疑拆三边界**——版税自设5–50%定的是旋钮不是到手（官方建议5–10%、Heart固定5%、数字品5–99%，版税加底价推高零售，>10%再抽Excess 5%恰好10%免，改率每月20日处理假期冻结）… |
| 787 | CafePress 按需印刷三渠道 | 老牌印刷集市一张图三个门面两种工资：Marketplace+自有Shop+Amazon/eBay/Walmart伙伴店同挂，平台管印刷发货客服只交图；**保持质疑拆三边界**——集市/伙伴店只发净收入5%（平台全权定价打折、净收入先扣折扣退款平台费交易费税，旧10%帮助页墓碑，$20.99T恤到手$1.05/杯$0.52、七折后约$0.73、赚$100要96… |
| 788 | Merch by Amazon/Merch on Demand 按需印刷 | 全国最大百货只交图纸的柜台：Amazon当卖家你当设计师，印刷Prime发货客服退货全包收版税，独占格Amazon搜索客流+Prime信任；**保持质疑拆四边界**——靠平台客流躺赚前提2026-06-01终结，美店版税按自带流量分三组Creator标准/Plus自带≥15%给2倍/Premium≥35%给2.16倍且须月销≥10件近两月均值月月重算费率可随… |
| 789 | Amazon KDP 自出版 | 全国最大书店免费书架格子一稿三吃：电子/平装/精装零库存零预付，Amazon买家+Kindle包月池是独占格，编辑封面营销全自备KDP是货架不是出版社；**保持质疑拆四边界**——①70%版税带围栏：美站定价$2.99–12.99带内才70%（2026-07-07上限$9.99抬$12.99旧教程墓碑）且扣传输费$0.15/MB再乘、电子价须比纸书低20%+… |
| 790 | IngramSpark 自出版 | 不是书店是书店的供货商：进Ingram批发目录4万+书店图书馆线上零售可订，独占格实体订货通道KDP给不了，代价按批发价供货；**保持质疑拆四边界**——①免费上架真但每本收钱：2026-02-01起setup/修订全免费（旧$49/$25墓碑）、市场费1.5%→定价1.875%每本扣，纸书无版税率只有公式定价×(1−折扣)−印费−1.875%定价，300页… |
| 791 | Draft2Digital 自出版聚合分发 | 一个总批发柜台替你跑遍所有书店：一稿排版转换（文件可免费带走）+免费ISBN+通用购书链接，分发Apple/Kobo/B&N/Tolino/Vivlio/Bookshop/Smashwords店+图书馆OverDrive/cloudLibrary/Hoopla/BorrowBox+订阅Everand/Kobo Plus，纸书D2D Print进Amazon与… |
| 792 | Apple Books 自出版 | 手机厂商自家书店免费书架抽成一口价：iTunes Connect免费开户网页传EPUB，独占格苹果设备存量读者+系列页/预购12月/每本250促销码；**保持质疑拆四边界**——①70%真无围栏：不论价格无传输费无独占无价格匹配，与KDP带内70%相反，$0.99到手$0.693、$14.99合集$10.493，含税价地区先剥VAT（€4.99含20%到手€… |
| 793 | Kobo Writing Life 自出版 | 非美国读者的书店联盟总柜台：乐天Kobo加拿大/荷比/澳新/日本/台湾真份额+Indigo/Fnac/bol伙伴店，独占格非独占wide+Kobo Plus非独占订阅+OverDrive图书馆直连+促销工具（直上才有），只有电子书有声书无纸书… |
| 794 | Google Play Books 自出版 | 安卓预装书店免费书架店长可打折按标价结账：独占格Android存量+Google Books全文搜索发现（预览≥20%）+拉美印度东南亚，代价发现靠搜索无编辑推荐… |
| 795 | ACX 有声书 | 全国最大有声书店录音棚招工市场+独家货架合同：带书雇真人播音员成品上Audible/Amazon/Apple Books，独占格Audible会员信用点消费池；**保持质疑拆四边界**——①50%是新模型旧40%墓碑（2026-05-26起独占50%/非独占30%，存量须2026-12-31前加入否则停分发就在本周… |
| 796 | INaudio 有声分发 | 有声书的Draft2Digital：一家批发商把成品有声铺进30+零售/订阅/图书馆，独占格非独占wide+图书馆渠道+不限居住国（ACX四国门之外进Audible的桥）… |
| 797 | Spotify 有声书作者计划 Spotify for Authors | 音乐商场里的有声柜台+免费录音棚，独占格Premium订阅池现成听众（套餐含15小时/月、2026年底180+市场、Audiobooks+加购15/30小时）；**保持质疑拆四边界**——①50%只对单买成立且基数是你设的建议零售价（Spotify定实付价打折不砍你、$14.99卖一本$7.50厚于INaudio单买$6.40–8.00但只有一家店），Pre… |
| 798 | Libro.fm | 独立书店联盟的有声柜台：选一家本地书店挂靠每笔分佣、DRM-free文件真归你、信用点永不过期，独占格所有权+书店员手卖推荐（Bookseller Picks+ALC提前听样）… |
| 799 | Everand/Scribd | 曾经的自助餐改按月发餐券的双柜台图书馆：Everand电子+有声同账1.5M+书库、Scribd用户文档柜台，同账号各买各订阅；**保持质疑拆四边界**——①「无限畅读」过期：Standard $11.99/1解锁、Plus $16.99/3（单本约$5.66）、Deluxe $28.99/5（约$5.80反比Plus贵、仅官网），年付新会员停售，Legac… |
| 800 | 八百站综合（SYNTHESIS-800） | 751–799 商场与书店全格收成选型定版：四十九家零引入常驻——招牌百分比假整账叠完第二本账再比、主体品类收款三门先于功能中国账分层断裂、客流归谁决定工资自带差价对平台工资、账期压款是真房租先垫后收排现金流、版税先问基数与池子促销砍谁决定到手、AI政策分化成谱量产铺货降档封号、出口分层关店清零 |
| 801 | 番茄小说作者机制 | 免费食堂供菜商按完读分广告费+出勤奖：字节免费流量池+算法推流+短剧改编是独占格，新人不用自带读者；**保持质疑拆五边界**——①2万字签约墓碑：2026-10-12起Lv.0/1新建只能完本签约先写完15/30万签前零曝光，12-04新增半连载满30万发起签后自主连载（部分题材、建书选模式不能改、交付正文锁定不可改删），质量评估3次机会10月拒签低质约11… |
| 802 | 起点中文网作者机制 | 老牌付费书店驻店作者按章卖票分票房：付费读者存量+编辑推荐赛马+阅文IP生态是独占格，收入信号比免费广告池硬；**保持质疑拆五边界**——①五五分成只对应标准分成模式（保底/买断/乙版另一本账，乙版无福利，打赏净收益50%iOS除外，合同为准）… |
| 803 | 七猫小说作者机制 | 免费食堂带底薪供菜商：编辑面试定保底、超保底改分成，官方只公开保底→分成模型不公开价目表；**保持质疑拆五边界**——①数字全社区口径（新人保底千字20起、全勤千字6、征文全勤千字10–50，认编辑报价合同原文）；②千字26=保底20+全勤6两笔叠加，日更4000月更12万约3120，超保底分成替换保底不是再加，分成签只剩全勤720+不公开分成… |
| 804 | 晋江文学城作者机制 | 女频老牌付费书店签人不是签书：付费读者存量+完结长尾是独占格，无保底无买断；**保持质疑**：①普通签5/10/20年年限影响积分、独家绑定；②全勤是当月收益百分比（日3给5%/日6给10%/日9给15%）没收益喝风，均订300日3整账约425元/月；③分成随渠道与读者等级浮动（社区PC约46/WAP·APP约55）千字收益是读者结构结果… |
| 805 | 知乎盐言故事作者机制 | 会员制短篇食堂卖完读不卖字数、大钱在短剧版权采购单：知乎问答免费试读引流+会员池分成+短剧漫剧有声IP选品是独占格；**保持质疑拆五边界**——①五五分分的是净收益基数扣除项不透明认后台对账，单篇普通短篇月入数百至数千新人首月几十到几百、满100才支付… |
| 806 | 小红书蒲公英/创作者变现 | 商场官方招商部按篇卖广告位：千粉只是入场券，品牌按近30天互动中位数/垂类纯度/CPE机器筛号，同千粉高客单垂类图文250–600元、泛号挂150半年0单；10%服务费两头都有，报价400品牌付440、个人扣10%综合服务费再劳务预扣到手约302元（75.6%），对公暂免博主侧10%… |
| 807 | 抖音巨量星图/创作者变现 | 夜市官方招商办按播放预期卖广告位：入驻与接单两道门，图文一口价/投稿须1000粉+500有效粉、短视频投稿/招募须1万粉+500有效粉、指派定制常见1万起高预算筛5万+，报价按时长挂牌系统算CPM比价、1万粉垂类800–2500元看播放中位数与垂类… |
| 808 | 今日头条创作者变现 | 免费报纸供稿人按读完分广告费：文章/微头条/视频收益0粉可开（创作者计划+实名+近3月无违规），赞赏1000粉（头条+西瓜不含抖音同步）、专栏/商品卡/抽奖10000粉，视频只认横屏满10秒… |
| 809 | B站创作者激励/花火 | 社区剧场驻场演员三份工资三个雇主：激励门是粉丝换等级（权益LV3=1000粉+信用≥80，旧1000粉或10万播口径墓碑，信用<60冻结<30清退）；基础激励扶小不扶大（加入后90天内非转载稿、看时长三连框下广告且框下只移动端、近6月月均商业收入>5000只剩框下分成、2000上限单稿/单月口径冲突认后台、万播第三方样本10–30元月赚500需16.7万–5… |
| 810 | 微信公众号变现 | 熟人社区报刊亭三份钱三个雇主：流量主2026-03门槛500→100粉、原创分成50%→70%（非原创50%），收入=曝光×eCPM/1000且曝光≠阅读，第三方样本泛万读10–40元/垂直40–80元、个案700读2.78元，月赚500需8.3万–50万阅读，半月结算无门槛、刷粉开通一级违规没收未结算… |
| 811 | 微信视频号变现 | 熟人广场大屏幕四份钱四个雇主：分成计划有效关注100+实名+持续原创分批开放、广告挂评论区钱在评论打开率不在播放量、官方不公布单价第三方样本万播3–5元对10–30元打架还有160万播得10.71元个案、月赚500需25万–100万播（个案单价7500万播）… |
| 812 | 快手创作者变现 | 老铁集市摊位四份钱四个雇主信任即货币：播放分成门槛口径打架（实名原创 vs 历史千粉）万播1–30元月500需17万–100万播；磁力聚星三档门星任务千粉按效果分成/星视频直播指派一口价万粉起（另有个人常规5万口径）这排商单门最陡，个人结算实落约80%对公约95%挂MCN抽20%后7600反不如个人8000… |
| 813 | YouTube 合作伙伴计划 YPP | 全球电视台驻台节目组两道门：扩大型500订阅+90天3条+3000小时/300万Shorts开会员打赏购物，完整型1000订阅+4000小时/1000万Shorts开广告Premium分成，Shorts时长不计4000小时；2027-02-01新申请人完整型翻倍8000小时/2000万Shorts且Shorts分成另加90天1000万月度资格线… |
| 814 | TikTok 创作者变现 Rewards/Shop | 全球夜市海外分场四份钱四个雇主：Rewards只开放美英德法日韩墨巴八国（居住+注册同国、1万粉+30天10万播放、个人号），合格播放须原创>1分钟+For You≥1000+看满5秒+观众在八国，10万总播放常剩4万，RPM不公布第三方约$0.40–1.00/千合格播放、月$70需7万–17.5万合格播放、<1分钟恒为0… |
| 815 | Instagram 创作者变现 订阅/徽章/品牌 | 全球时尚商场橱窗位商场不发工资品牌铁粉付钱：无开放Reels广告分成播放本身=0元，Bonuses邀请制不可申请（近3月500万播放、美韩日等少数市场、单价不公布第三方约$0.01–0.20/千播）… |
| 816 | Twitch 创作者变现 订阅/Bits/广告 | 全球直播剧场驻场演员按铁粉月票分工资：Affiliate门已降25粉+4小时+4天+均3观众（旧50粉墓碑），2026-05起未达也能开订阅Bits但只有Affiliate/Partner能提现，Partner75均观×6场×2月申请却不涨分成同为50/50… |
| 817 | OnlyFans/订阅平台模型 分成/打款 | 只收租金不带客的会员制包厢楼：统一抽20%创作者留80%（订阅/PPV/打赏/付费私信含支付处理、无应用商店30%），$9.99订阅到手$7.99月$70需9订、价格$4.99–49.99，经纪再抽30–50%后招牌80%变56%/40%；无推荐feed无站内发现客流全自带（4.37亿粉丝存量不分新号），头部收入大头PPV私信… |
| 818 | 爱发电 分成/打款 | 国内粉丝会员包厢租金最低档：合计扣6%（平台5%+微信支付宝1%）留94%无固定费无商店税，10元到手9.4、月500需107人@5元/54人@10元；无自动续费每付31天可预付多月但收入逐月释放，留存≥81%才不输Patreon自动扣款；自然月收入次月1日进余额再提现，海外粉丝不能直接付、海外创作者PayPal提现… |
| 819 | 知识星球 分成/打款 | 付费私域年票俱乐部平台收两成房租管门禁账房：个人自然年10万内平台20%超出10%+微信0.6%（企业10%/5%+1%要公司主体对公认证约489元），199年费微信到手158.01（79.4%）、月500需38人@199，年入15万个人到手12.41万企业约13.55万… |
| 820 | 小鹅通 定价/分成 | 租带收银台教室直播间的私域店铺年付房租不带客：AI基础版6800元/年、专业版12800、旗舰版25800，虚拟商品订单2%服务费按版本免收额度12.5万/25万/62.5万、微信通道另收0.54–0.6%… |
| 821 | 得到/知识付费平台 分成 | 出版社式精品书店编辑选书平台做书作者分一半：主要课程讲师分成一般5:5（IPO披露）、199元课到手99.5月500需6份、99元需11份、299元需4份，但基数黑箱（流水/扣渠道/扣退款未明文，iOS先抽30%情景实落35%到手69.65）；无开放入驻，课程400+门货架编辑排，交选题大纲样稿审专业身份，社区动态无分成… |
| 822 | 喜马拉雅主播变现 分成/打赏 | 全国最大有声商场驻场主播七份工资七个雇主：官方七条路打赏/直播/A+试音/签约/付费精品/广告共赢/品牌植入全须认证主播，普通用户免费上传960分钟认证后不限，打赏直播广告分成比例未核到官方固定数不入预算… |
| 823 | 番茄听书/番茄畅听·字节有声变现 | 免费食堂隔壁的广播站广播员是自家机器人：市面「番茄听书」是番茄小说App听书功能+独立音频App番茄畅听（com.xs.fm，月活约5150万、与番茄小说合计占数字阅读约60%）+作者听读收益三件合称，不是独立创作者平台… |
| 824 | 微信读书 作者/出版分成 | 微信里的会员制图书馆只对出版社与大版权方开放、个人作者无办证窗口：出版书按阅读时长占比瓜分会员费池（池与总时长不公布、零和，情景作者约0.05元/小时、月500需1万阅读小时，出版社电子书约占收入5%已有出版方退出会员池），会员19元/月年卡228元体验卡免费攒、免费成本由分成池摊薄… |
| 825 | 掌阅 作者机制 | 老牌付费书店长成短剧工厂：无公开作者价目表（掌阅文学旗下掌阅小说网/书山/红薯/趣阅/神起/有乐等多平台编辑签约，条件认报价合同，信息差这排最大）；双门面两种工资——掌阅App付费面VIP连续包月25元/月、得间小说免费面广告分成会员18元/月去广告，签约先问上哪个面双面怎么算… |
| 826 | 书旗小说 作者机制 | 免费食堂带漫剧加工厂：无公开作者价目表，第三方口径保底+分成新人千字15–30、全勤600–6000、签约门槛低，认编辑报价合同；保底情景日更4000月入1800–3600，超保底替换/叠加与广告分成基数未公开… |
| 827 | 咪咕阅读 作者机制 | 运营商书店改免费夜市+AI剧工厂：无公开作者价目表，第三方口径全勤日更2000约800/日更4000约1600、难过稿，认编辑报价合同，月500只需全勤31%但无官方核实不入预算… |
| 828 | 纵横中文网 作者机制 | 老牌付费书店大神养老院隔壁同集团免费食堂漫剧工厂：无公开作者价目表，第三方口径全勤日更2000约1000/签约有保底/版权仅10年全转述认编辑报价合同；签约门站内3万字进审、10万无回复投编辑、分成投稿3万+大纲/买断6万+大纲；情景千字0.05作者50%日更4000均订100/500/1000月入300/1500/3000、无全勤月500需均订167… |
| 829 | 17K小说网 作者机制 | 老牌付费书店渠道批发商主站冷清靠铺进别人家赚钱：全勤三级转述S/A/B月更15万2300/1500/900、25万3800/2500/1500（A级千字10/B级千字6）、档位编辑定新人多A/B；1–2万字申请签约但满10万上架才500保障金+次月全勤、前10万白写… |
| 830 | 刺猬猫 作者机制 | 二次元同人集市驻场摊主借大IP客流卖手艺：无公开作者价目表（分成/全勤/刀片认合同后台）、12万字上架、A签按历史成绩定续约奖约1000样本；全勤刚改版只保上架前三月、三月后均订500才约200/月（另有千字6月800样本）；章节千字5币≈0.05元，250均订订阅约300/月+A签全勤约465、代币白嫖再稀释，月500需均订约417… |
| 831 | 飞卢小说网 作者机制 | 无底薪夜市摊位拼手速顾客只认今天的菜：无保底无全勤、订阅分成转述7:3打赏5:5改编5:5满200提现、签约易（1万/3万字两说）上架约12万；官网样本5000字章普通25.2点6星15.2点、70点/元，读者千字0.072/0.043元作者70%约0.050/0.030，日更6000均订500月4536/2736、月500需均订55–91… |
| 832 | 不可能的世界 作者/短剧机制 | 老书店三柜台杂货铺工资单不挂墙：长篇卖能粒(600/$0.99起大包便宜19%)、短篇VIP年票$11.99、短剧VIP年票$39.99–49.99三钱包互不通用；无公开投稿门/分成/全勤/保底/短剧分账/AI政策，书架头部外购书+独家女频，短剧只是读者年票货架不是制作方招募，规模信号弱版本口径冲突 |
| 833 | 番茄短故事/短篇通道 作者机制 | 免费食堂隔壁的短剧剧本采购部：6000–80000字单篇完结可签（活动档超短8000–2.49万/中短2.5万–8万按首次投稿字数判定，6000–7999能签进不了活动档），签后番茄+抖音+微信信息流推文按合同分成… |
| 834 | 红果短剧/漫剧 作者机制 | 免费夜市最大摊主联盟卖有效观看时长：三条路别混（编剧卖剧本前30集评审完稿≥60/80集、制作方成片系数分账、小说作者等IP改编回流比例未公开）；保底快速贬值（AI编剧2026-11-13新政S保底1.5万+超额/A取消保底纯分成转述净收益20%，年初S曾60万–360万量级；真人反向加码付费分成70→80%保底预算超15亿头部激励150万… |
| 835 | 快看漫画 作者机制 | 年轻读者条漫商场驻场画手工资谈判桌定价目不挂墙：投稿门公开（邮件投稿1话分镜+成稿≥20格宽1280px png/jpg 300dpi RGB）工资门不公开（投稿页只列分成激励/签约合作/流量扶持，分成保底全勤结算全未公布）；保底全转述情景（AI辅助1500–2500/话纯手动3000–5000/话周更≥3话单话6–8小时，培训文口径）… |
| 836 | 腾讯动漫 作者机制；2026-12-25核对） | 腾讯生态老牌漫画商场驻场画手工资谈判桌定：入口公开（作者中心·我要投稿）规则全在登录墙后（2026-11-28实测规格/签约/收益/AI公开页全未公布，比快看835再黑一档）；2015追梦计划（新作100/月更800/月票6000–400/编辑奖5000/2000/1000）是墓碑价… |
| 837 | WEBTOON 创作者机制 | 全球条漫商场两层楼：一楼Canvas开放摊位非独占版权归己，Viewer Ads须>1000订阅且>4万全球月浏览分净广告50%、Reward Ads>10万月浏览锁最多6话14天、Super Like≥500赞得净额70%(扣商店后付$1约得$0.49月$70需约143个)、旧固定档位奖励2023结束墓碑、单价黑箱刚过线净单价须$3.5/千浏览才月入$70… |
| 838 | Tapas 创作者机制 | 已贴关店告示的小商场：**2027-03-31 23:59 PT永久关停、Ink 2026-10-01起停售（含免费）、存量Ink用到关停日、已解锁内容关停后不可访问不可转移Kakao其他服务不退款**，自2026-12-25剩96天，2026-12-09更新称2027-01起逐个联系创作者谈合同、应付账关停前付剩余余额关停后付… |
| 839 | Manta/RIDI 漫画平台机制 | 包月自助餐+门口两摊位：Standard $4.99/月开Unlimited Library 300+部、池外按话卖Gems（2026-03-31 Gems×10改面额旧数字墓碑，典型30–60/话≈$0.32/话）、Premium $8.99网页/$9.99 App多给1420 Gems≈35话、Free Pass每24h免费1话限指定作… |
| 840 | Wattpad 作者机制 | 全球免费连载夜市收银台拆除中：**Originals/Coins/Premium+落幕——2026-12-14起Coins不能买/赚、存量花到2027-02-28、2027-03-01付费墙全拆内容全免费**（自2026-12-25剩65/66天），官方理由付费墙限制发现且没让广泛创作者有效赚钱… |
| 841 | Royal Road 作者机制 | 英文连载免费夜市兼星探市场：**站内零工资**（无付费章/阅读分成/广告分成，只有contributions经Tipalti月结份额未明文+章末Patreon/PayPal外链，同人禁挂打赏禁买广告），真钱在站外Patreon提前章（新页10%+刷卡2.9%+$0.30，$5档到手约$4.05、月$70需约18人，转化率社区口径1.5–3%）与完本卷KU/出… |
| 842 | Kindle Vella | 全国最大书店的连载柜台三年撤柜：**状态先于分成——2024-10-28宣布关停停新故事、12-04停新集停售代币、2025-02-26关闭后台下线**，善后体面（已解锁保留读、未用代币折礼品卡、尾款照付、开放下载改发电子书）但未完连载无下家，教程全是墓碑… |
| 843 | Radish Fiction | 英文言情连载夜市卖不耐烦：前3集免费、最新章3代币立刻看或Wait-to-Unlock等几天免费（平台自称代币收入5x Premium/38x Freemium）… |
| 844 | GoodNovel 作者机制 | 海外言情夜市签约摊主：5000字申请编辑评估独家/非独家，独家明码奖金阶梯——签约奖$100（60天满3万字）、出勤奖$150/月（单本月更>5万字+25天，第4次起当月分成<$20不发，折$3/千字）、完成奖$250/$325/$400（15万字起+总分成达$40）、杰出奖$1000+，一年上限$2300月均约$192是上限不是保底，推广池另要日更2章+月… |
| 845 | Webnovel 作者机制 | 起点模式海外分店：12,000字申请合同约一成过签，签约后进Premium锁章分成，MGS保底只发四个月且带悬崖（日更≥1500英文字+单本月入≥$60补到$200、≥$200另奖$200、<$60或断更归零、WINWIN不计门），50% of net revenue基数扣未列明费用不可审计（1500字章毛支出约$0.1485、情景有效25–35%、月$70… |
| 846 | Dreame 作者机制 | 海外言情夜市老牌签约摊主：奖金阶梯明码（新书奖$50更满3万字、日更奖$150/月须单本每日更新缺席≤2天+月更≥5万字且领满3次后须当月分成>$20、完结奖10–30万字$150/>30万字$500、长篇加成25万字起+15%至≥50万字+40%乘作者分成）但无条件能拿只有50+150×3=$500、日更折$3/千字出勤线最陡，第三方2026-10称日更奖… |
| 847 | AlphaNovel 作者机制 | 海外言情夜市合同期最短的签约摊主：独家60% of net或15% of gross二选一、非独家50% net/10% gross，net扣营销交易费商店佣金不公布不可审计但gross是基数保险（扣除<75% net独家赢、>75% gross赢，非独家平衡80%；$0.30章情景月$70需解锁778-3889次）… |
| 848 | AnyStories 作者机制 | 海外言情夜市分成最低合同不短的签约摊主：独家仅**30% of net profit**（同行50-60%，基数先扣运营营销渠道推广及其他费用开放式不可审计无gross保底；章毛$0.565情景扣除50/80/90%月$70需解锁826/2065/4130次）… |
| 849 | MoonNovel 作者机制 | 海外言情夜市连摊主招募牌都没挂的摊位：**无公开作者入口/分成/奖金/合同样本/打款门槛/AI政策**（比AnyStories848至少有合同原文再退一档），编辑邀约全部数字认合同原文… |
| 850 | 八百五十站综合（SYNTHESIS-850） | 801–849 夜市与书摊全格收成选型定版：四十九家零引入常驻但 已有摊位在场内——工资分广告分成/商单/铁粉订阅三种形状播放量常不付钱、门槛是粉丝编辑居住语言阶梯入驻不等于接单、合同先于分成独家期限退出罚则代写条款比百分比值钱、AI政策成地图同一打法换一家就是违规、平台寿命是乘数关停与奖金贬值让旧教程成墓碑 |
| 851 | Upwork 接单机制 | 全球最大自由职业集市摊位免费投标买筹码：**抽成0–15%每合同现定价**（2025-05起可变、投标前显示签约锁定含奖金、公式不公布随供需变，20/10/5阶梯与平10%全墓碑、存量合同维持10%；Direct Contracts自带客户5%/Plus 0%、Enterprise约10%；客户侧市场费Basic刷卡约5%两头楔子合计约两成）… |
| 852 | Fiverr 接单机制 | 全球夜市固定摊位：服务做成明码套餐Gig挂出等客上门不用投标买筹码，独占格海外买家存量+套餐化发现；卖家恒抽20%含extras小费升级不降费，买家另付5.5%+$3.50（$200以下每笔），$100单买家付$109卖家得$80楔子约27%、$20单楔子约35%小单被固定费惩罚，月$70需订单额$87.50… |
| 853 | Freelancer.com 接单机制 | 竞价抢单+设计竞赛：卖家抽10%或$5取高（$20单实际抽25%、客户另付3%或$3，$100单得$90客户付$103楔子约13%，月$70需订单额约$77.78三家费率最低；Recruiter项目15%；自带客户推荐0%/新客户注册3%两档优惠认后台）… |
| 854 | 猪八戒网接单机制 | 国内企业服务夜市摊位免费获客三道收费：**投标买推广金**1个=1元按类目扣26–282个/标（写作PPT海报26–36/网站85–108/软件92–141/小程序APP135–163/硬件游戏最高282）点抢即扣不退、套餐888元987个30天过期不退，回复主动咨询另扣畅聊贝10–139元/次… |
| 855 | 程序员客栈接单机制 | 只接待熟客的客栈：审核签约定级后平台派单（整包里程碑托管/云端按月/短期雇佣），不用投标买筹码也不用押保证金，代价派单量不可控；抽成三口径冲突10%–15%/15%–20%/10%–20%按20%预算，10000元单到手9000/8500/8000，整包样本5000–30000一单覆盖数月月500目标，技术认证249元/次先跑通第一单再买，劳务报酬预扣是第二… |
| 856 | 码市接单机制 | 带监理的整包工程夜市已拆摊：需求方500订金挂项目、开发者报名竞标、开发宝阶段托管验收释放；开发方抽10%（5万到手45000）、顾问通道需求方另付10%双边楔子合计20%、自助通道10%，月500需订单额约556，单均自述约2.7万整包形状 |
| 857 | 开源众包接单机制 | 程序员社区自家的工程夜市已撤摊：2015年上线悬赏C2C/整包C2B2B/找人三模式、资金托管+信用评价+码云代码监管、开发者主动竞标可分阶段付款，上线三月百余项目响应3.8天结项11.5天… |
| 858 | 猿急送接单机制 | 急诊式人力调度台：审核派单+全额托管+分钟级工时+周演示、验收后3–5个工作日结算，卖点是快（1小时匹配/当日92%自述）；服务费自述托管额8.6%先问谁承担（报价10000雇主侧付10860到手10000/内扣到手9140），人天500–800时间制/600–900驻场一天过月500、整包1–8万，入驻至少1年主打3–5年审核1–3工作日… |
| 859 | Toptal 接单机制 | 猎头式高端人才俱乐部：五轮筛选约3%入网（官方3–8周、通过率26.4→7.4→3.6→3.2→3%、测试项目1–3周第三方样本无偿30–50小时、落选等待期2–12月样本）、人工匹配企业客户不用投标；人才侧抽0%报$80到手$80，加价藏客户侧不公布第三方估30–50%（客户付约104–120、人才占账单约67–77%），定价过匹配员滤网… |
| 860 | Contra 接单机制 | 不抽成的创意集市：人才侧0佣金报$2000到手$2000（对照Fiverr恒抽20%差约$389），免费版客户每笔付平台费$15（<$500）/$29（≥$500封顶）+刷卡2.9%+$0.30，$100单客户付$118.20楔子15.4%、$5000单付$5174.30楔子3.4%固定费惩罚小单… |
| 861 | 99designs 接单机制 | 设计比稿擂台+包间：竞赛多人交成品赢家拿奖金、1-to-1预付直做，独占格海外品牌客户存量+竞赛发现面；**竞赛期望先算**Logo套餐Bronze$249/Silver$399/Gold$799/Platinum$1,050含平台费+奖金且奖金占比不公布，官方估Bronze约30稿Gold约90稿等实力单稿期望上限<$8.30/$8.88输稿零收入，Gol… |
| 862 | DesignCrowd 接单机制 | 设计廉价比稿擂台：竞赛$99起（logo套餐样本$109起）多人交稿赢家拿奖、One Designer直做，独占格低价入口+参与奖；**三层收费**设计师恒抽15%（奖金/名次/参与奖/付费邀请/小费全扣无等级降费，$500直做到手$425）、客户发布费竞赛样本$89上限$129（One Designer $10–30）+4%交易费不退、**套餐≥$200再… |
| 863 | 站酷接单/变现机制 | 设计师社区作品集橱窗不是接单集市：作品被看到→私信→私下成交，独占格国内设计注意力存量；**社区不按单抽成是真整账代价是没有账房**（第三方2026-12口径，500私单到手500、20%坏账情景剩400，托管定金里程碑自己做，对照猪八戒854抽20%买担保）… |
| 864 | 花瓣网/美思变现机制信息服务有限公司，隐私政策产品清单含花瓣网/花瓣美思/花瓣好课/花瓣Pro；2026-12-25核对） | 设计师灵感剪贴簿不是接单集市：采集聚合画板找构图配色，独占格中文视觉灵感聚合检索；**创作者站内工资公开面为零**接单结算/分成/打赏/供稿价目/赛事0/5明码，上传原创只是曝光；美思/好课/Pro是平台向你收钱的柜台（美思独立入口价目未核到、Pro有向稿定Pro迁移停续费转述），会员是成本情景年费300每次省30须用满10次回本… |
| 865 | Behance 变现机制 | 全球设计商场作品集橱窗+招商柜台+素材小卖部：免费摆完整案例、挂services、卖数字素材、开订阅，独占格全球设计注意力+Adobe生态；**免费freelance双边分档抽**客户首$500付10%+$2/$501–2500付5.5%/以上3%，设计师5%/2%/0%另付Stripe2.9%+$0.30/笔（基数含客户费、预付尾款固定费收两次，官方$60… |
| 866 | Dribbble 变现机制 | 全球UI设计商场橱窗+招商柜台+托管账房：免费摆shots、挂固定价Services接Projects里程碑单，独占格海外产品UI客户存量+搜索推荐分发；**Projects设计师费分档10%首$500/7%次$500/4%超$1000**（官方例$75到手67.50/$650到手589.50/$2500到手2355），客户另付5%/3.5%/2%分档费（<… |
| 867 | Envato Market 作者机制 | 全球数字素材百货按件卖+Elements包月自助餐，独占格海外买家存量搜索分发审核背书；**2026-07-01起全员50% author fee独家取消**（旧独家阶梯37.5→12.5%/非独家55%整批墓碑，可多渠道卖），基数是item price不是标价、标价=item price+固定buyer fee（WordPress主题Regular$12/… |
| 868 | Creative Market 卖家机制 | 设计素材百货按件卖授权独占格海外设计买家存量策展背书；**标准分净收入50%基数干净无上架费、企业ESP默认纳入只分30%自带首客50%且平台议价不受标价约束、折扣先行会员折扣平台吸收、进门审作品集10–20件进门后逐件即时上线、非独家但价格平价本站不得高于别家最低、预扣按原价不按分成无表美国单$20到手只剩$4先办W-8BEN、打款月结$20门PayPal… |
| 869 | Freepik 贡献者机制 | 包月自助餐后厨供货商独占格全球设计订阅户存量搜索分发；**分每个订阅户净收入50%按加权下载（图标1/照片矢量PSD3/视频12）单次由对方总下载量摊薄（$12净收入户下100矢量得$0.06/500得$0.012/20得$0.30，报告约$0.04–0.07月$70需1000–1750次）、文件一律Premium不能设免费、首批同格式150–200件整批审… |
| 870 | Shutterstock 贡献者机制 | 全球素材批发市场独占格全球买家存量搜索分发非独家多挂；**2026 图片视频双阶梯 15–40% 按当年授权数定级每年 1 月 1 日清零、2027-01-01 改两级 Standard15%/Signature 图片25%视频30% 年评审顶档40%消失、基数买家实付价订阅单摊薄贴 $0.10 地板（样本订阅$0.10–0.49/按需$0.75–2.85/… |
| 871 | Adobe Stock 贡献者机制 | Adobe 生态内嵌素材批发独占格 CC 订阅户顺手下图分发；**恒定图片33%/视频35%无阶梯不清零（对照 Shutterstock870 15%起步年年重爬）、基数净价含折扣官方例$29.99/10张到手$0.99、大订阅地板$0.33随终身授权涨至$0.36/$0.38、图片$0.33–26.40视频$2.80–8.40月$70需213地板/71中档… |
| 872 | Dreamstime 贡献者机制 | 老牌素材批发独占格三档独家阶梯+文件等级随下载涨价；**非独家25–50%净售价等级长在文件上（Level1官方算例反推约30%，8credits图买家小包到手$3大包$2.23工资由买家credit包决定，六月零下载掉Level0订阅地板$0.35月$70需200次）、文件独家27.5–55%相对+10%三十天可解除、作者独家恒60%+上传奖金$0.20/… |
| 873 | 123RF 贡献者机制 | 老牌素材批发非独家多挂货架；**新贡献者疑似暂停（注册页样本2026-11，教程活着≠大门开着）、八级滚动12个月credits分30–60%（L1订阅$0.216地板这排最低月$70需324次、L2门1000credits、L8顶档60%需年100万credits≈每天2740次订阅不入预算、停更一年滑回L1不清零）、非独家无加成档定位边际货架、AI欢迎只… |
| 874 | Alamy 贡献者机制 | 英国老牌编辑图库单张授权非订阅次数；**旧教程非独家40%/$50门整批墓碑、新合同四档 Bronze15/Silver20新人起步/Gold40年授权费>$3,000/Platinum50须独家>$25,000、收入年9月起、平均单$30是均值陷阱 Silver到手$6月$70需12单、分销先扣不公布的分销商费联盟档位×0.85、QC抽查连坐首投3张带EX… |
| 875 | Depositphotos 贡献者机制 | 非独家多挂+五档终身等级不清零（Green≤499/Bronze500/Silver5000/Gold25000/Platinum150000加权下载，订阅记1/3全靠订阅爬Bronze要1500次）+双轨工资（pack现行30–38%订阅固定$0.25–0.33，音频34–42%）… |
| 876 | iStock/Getty Images 贡献者机制 | 同楼双柜台独占格全球品牌买家存量+独家制最完整；**istock.com 非独家恒定照片15%/插画视频20%销量不涨、独家25/30/25%起按年度付费下载阶梯至45%每年重置（照片顶档681,083次/年不入预算）、gettyimages.com 及分销渠道整表变平非独家15/15/20独家20/20/25无阶梯、订阅最低计价基数非独家$0.10照片地板… |
| 877 | Pond5 贡献者机制 | 全球视频买家存量+音乐音效模板同场、非独家多挂；**2025-01-15 费率全线下调：视频独家40%/非独家30%、其他品类30%、数据集20%，旧50%/60%墓碑（$59单旧得$29.50新得$17.70）；视频定价收进Standard/Premium两档，公开口径$59/$149固定与$39起/$119起自定冲突认后台保守预算$39… |
| 878 | Storyblocks 贡献者机制 | 订阅自助餐后厨供货独占格订阅户存量+策展<5%+100%真人库溢价；**收入池大小与分成比例双黑箱（算例60%是示意非费率、第三方50/50不入预算）、按下载份额零和分（自己下载不变全库翻倍收入减半、月$70需池$10万的0.07%）、试用下载按$10价值计企业/API按订阅费加权、主许可非独家永久撤稿30天尾巴12个月、音乐独家一年自动续流媒体可上Cont… |
| 879 | Artgrid 贡献者机制 | 电影感策展订阅库非独家多挂；**贡献者分订阅净收入30%池按加权下载分（净收入定义未公开、池大小看不见，单次=订阅者年费÷年下载量×30%，Creator档年下10/100/1000次值$10.797/$1.0797/$0.10797，月$70年$840按100次口径需778次有效下载、10%预扣后865次，试用下载不计同人重复只算一次）、申请交4条样片策展… |
| 880 | Artlist 音乐贡献者机制 | sync-first 唱片厂牌签约部非集市投稿，独占格视频创作者存量带歌进海量视频反哺流媒体出版；**音乐投稿当前关闭（开放的只是 footage/模板/SFX，别混账 footage 线订阅净收入30%池年付）、工资=set fee 金额不公开+后端流媒体/出版版税50/50（fee 情景$200/$500 时年$840 还需后端毛收入$1,280/$68… |
| 881 | Epidemic Sound 艺人机制 | 唱片公司式委托作曲部独占格创作者订阅客流+一站式授权；**2026 委托费 $2,000–$8,000/首明码上线前付不抵扣（一首=月$70目标28.6–114.3个月）、流媒体版税50/50离队继续分但站内sync使用不逐次付版税靠 Soundtrack Bonus 池约$4.2M按热度分（年$840需池子0.02%）、Adapt池超$1M艺人可退出、平台… |
| 882 | Musicbed 艺人机制 | 高端 sync 经纪行+订阅货架独占格电影感真人曲库+婚礼品牌影视客户存量+Content ID 找钱；**保留完整所有权+PRO 后端（与 Epidemic 买断禁 PRO 正相反）、onsite 独家代理预清权逐单不问（道德类目例外）、协议1年自动续、分成现行公开页不公布约50%只作情景（单曲样本$59.99到手约$30需2.33单/月目标、placem… |
| 883 | AudioJungle 作者机制 | Envato 音乐音效柜台按件授权独占格海外小买家存量+五档音乐授权；**2026-07-01起全员50% author fee取消独家可多挂、基数是 item price 不是前台标价（list=item+buyer fee，Music Standard 音乐$4/packs$12/kits$8/logos$2，前台$5/$19/$29音乐到手$0.50/… |
| 884 | 千图网供稿/变现机制 | 国内设计办公电商买家存量+模板全品类人民币结算；**四种收益模式只知其二：特邀底价一次性买断无长期收益作品归平台（PPT内容40/60/80模板30/40/60、视频45–240、插画30–320，月500需PPT内容A档7套/插画S+2件类目差4倍）、特邀分成=下载×类目单次收益（上月类目充值÷总下载每月4号重算浮动池）×段位比例收益期只给365天（低档办… |
| 885 | 包图网供稿/变现机制 | 国内电商广告办公买家存量+视频音乐模板多媒体全品类人民币结算；**进货门先于数字：首页无供稿入口连「设计师」字样都无，供给以自产团队/AI为主个人供稿门是否存在未核实、分成基数被29元会员池摊薄（下满300次每次毛收入约0.097元未分作者，情景单次1元月500需500次）、自产+AI是竞争者、独家与AI供稿红线未明、结算提现税务退出全未公开透明度比千图88… |
| 886 | 摄图网供稿/变现机制 | 国内企业自媒体买家存量+本土实拍招牌、授权分档细（个人VIP限个人主体299元每日10个额度、企业VIP含授权书发票赔付、特殊用途走PLUS定制）、会员摊薄情景下满单次毛收入约0.082元即便50%未核实分成到手约0.041元月500需12207次、单次到手0.5/1/5元情景需1000/500/100次、平台AI工具与定制团队自产竞争、AI供稿规则未公开… |
| 887 | 稿定设计供稿/变现机制 | 中文物料货架供货商不是接单集市：可编辑模板摆货架会员真实下载按公式发钱，独占格中文场景+分层可编辑+个人版免粉丝免签约；**转述公式原创<30天1元×物料系数×下载用户数、满30天减半**系数多图3/长图2/海报1/配图0.5/小图0.3单次0.3–3元，月500需海报500次/多图167次有效下载… |
| 888 | Canva 创作者机制 | 全球模板超市货架供货商工资是月度奖金池按使用分不是按件分成：独占格编辑器内客流+免费用户使用也给钱；**Royalty Pool保密总额**随订阅收入每月算，不公布池总额/分成比例/单次价，模板按下载打印展示计、元素只按Pro导出，情景月$70需140–7000次使用真实单价无从预算… |
| 889 | 视觉中国供稿机制 VCG | 国内最大版权批发市场兼维权律所：独占格国内企业媒体买家存量（中国第一全球第五）+Getty大陆独家代理+鹰眼维权机器；**主站分成/基数/结算/提现公开面全未公布、条款在合同里**（2019业内25%是墓碑情景，图虫50%与500px100%都是邻居招牌），签约前抄合同五项抄不到不签… |
| 890 | 500px 授权/变现机制 | 摄影社区橱窗+Getty（全球除大陆）/VCG（大陆）双独家分销；**招牌付费独家100%/免费独家60%/非独家25%分的是分销商切完的余数（官方算例$50成交分销切50%三档到手$25/$15/$6.25占成交价50/30/12.5%，真实切分官方明文不披露、定价打包折价分销商全权），会员只买独家档位差多拿余数40%回本需年余数2.5倍年费（价口径冲突 … |
| 891 | 图虫供稿机制 | 摄影社区+国内版权代理行两扇门：App社区随手传、PC签约验身份代表作，独占格国内企业媒体买家存量+人民币结算+社区供给漏斗；**高达50%是上限，转述档App30%/签约按独家非独家传图量40%–50%冲突按30%，作者不能定价价格由客户套餐用途定且单张均价未公布，官方协议分成比例指向可更新的《供稿人分成比例计算规则》、支付前可扣税费境外预提第三方服务编审… |
| 892 | 东方IC/东方图片（IC photo）供稿机制 | 老牌编辑/创意图库并入图虫供稿体系，独占格本土新闻体育纪实与媒体企业买家存量+人民币结算+字节系渠道；**现行供稿正门是图虫，IC photo只是今日头条/图虫创意/IC photo等10余个销售渠道之一，IC photo官网未核到独立供稿注册分成结算，旧dfic.cn抓取失败不单独证明域名已死… |
| 893 | 全景网供稿机制 | 老牌国内版权图片代理行，独占格本土创意图片与企业媒体客户存量+中文搜索+人民币结算；**40%–50%只是2019转述不是现行价目，情景账100元成交未扣费到手40/50、月500需流水1250/1000，分成前先扣20%只剩32/40、流水1562.5/1250，作者定价权单张均价订阅打包折算独家差均未明码… |
| 894 | 汇图网供稿机制 | 国内设计企业买家存量+摄影设计模板全品类货架人民币结算；**分成比例基数独家审核结算提现税务AI供稿未登录官方面全未明码，情景账100元流水30%/40%/50%到手30/40/50、月500需流水1667/1250/1000，先扣20%只剩24/32/40、流水2083/1563/1250，官方承诺书只证明上传者为著作权人且肖像真实性责任全担（100元单到… |
| 895 | 昵图网供稿机制 | 国内设计源文件集市双柜台：共享/原创共享只赚站内共享分（下载扣分仅40%–60%流到上传者、删原创共享扣2000分、现金兑换率未公开卖分违规），原创非商业授权人民币定价口径冲突10–500/10–200/1–200元、官方最高70%，由维护费处罚条款反推到手独家协议70%/非独家协议独家作品55%/非独家作品40%（50元到手35/27.5/20、月500成… |
| 896 | 红动中国供稿机制 | 本土政企宣传物料长尾集市：党建/文化墙/展板/宣传栏/PPT 为招牌品类，平面广告电商UI办公新媒体插画视频CAD3D字体AI图库全品类源文件货架人民币结算；**我要卖图入口在、分成独家审核结算提现税务AI供稿六项未登录公开面全未明码0/6，情景账100元流水30%/40%/50%到手30/40/50、月500需流水1667/1250/1000，先扣20%只… |
| 897 | 我图网供稿机制 | 本土全品类店铺集市：平面装饰背景墙文化墙包装办公视频摄影3D/CAD电商UI服装家居源文件货架，买家换图币买授权、卖家以店铺年限作品数独家标签竞争；**图币折现率分成基数赠币促销承担方独家定义加成期限审核推荐结算提现税务AI供稿六项未登录公开面全未明码0/6，情景账100图币标价分40%得40图币、折现1/0.5/0.1元每图币时月500需13/25/125… |
| 898 | 元素天下/素材中国sccnn供稿机制 | 老聚合站积分互助形状：图片矢量PSD分层3D字体图标长尾货架+用户上传分享、定位学习交流非商用逐件授权不一，AIGC子站是提示词+译文+模型标注分享库；**现金分成积分折现独家审核结算税务AI供稿六项未登录公开面全未明码0/6，折现未明码现金按0预算传多少都是0，情景账100元流水30%/40%/50%到手30/40/50、月500流水1667/1250/1… |
| 899 | 图精灵供稿机制 | 免抠元素+配图背景用户分享集市：PSD/AI/EPS/PNG多格式、详情页写分享者、协议定性BBS用户自行上传；**现金分成独家审核结算税务AI供稿六项未登录公开面全未明码0/6、现金按零预算，邀请奖励是VIP天数非现金（1人10天/被邀请者3天/单日≥25人终身，线性25人只值250天靠阈值跳变），情景账100元流水30%/40%/50%到手30/40/5… |
| 900 | 九百站综合（SYNTHESIS-900） | 851–899 接单/设计/素材图库/音乐/国内供稿全格收成选型定版：四十九家零引入常驻，我们无客户无作品集无库存自己的项目仍主线——卖时间获客成本是第二道抽成、卖库存慢库存加池子摊薄、卖权利独家要用可测占比算盈亏线… |
| 901 | 网易云音乐人机制 | 独立音乐人自助发行柜台+社区歌单集市，独占格国内独立听众存量+评论歌单社区+人民币结算；**云梯计划年收入20万内播放分100%超20万70%（研报转述，基数池算法不公布、20万是边际还是悬崖未写清基数30万两读法差6万、扶持按年改口径不把100%当永久），独家签约多拿广告分成与激励金但独家范围期限商用审批未明码、非独家永久授权样本可选永久二字先问撤回与尾巴… |
| 902 | QQ音乐音乐人机制/腾讯音乐人开放平台 | 国内最大付费听众商场自助发行柜台，一次入驻同步QQ音乐/酷狗/酷我+海外150+平台，独占格付费用户1.274亿存量+三端分发+人民币结算；**国内独家歌曲/非独家歌曲/独家音乐人三档只知独家更高比例基数全黑箱（唯一明码70%是2022海外发行口径按季度结算别套国内，月500需海外基数约714），单曲近12月有效播放<1000不进版税结算悬崖（2026-06… |
| 903 | 汽水音乐音乐人机制/抖音音乐人中心 | 抖音集市隔壁的听歌电台共用一张营业执照：入驻在抖音创作者中心音乐人中心、发全曲字节系发行，独占格抖音BGM冷启动数据+算法推荐+免费广告池（2026-10月活1.59亿日活4418万、2025-06月活82.1%来自抖音、TOP1000热歌86%生长于抖音）… |
| 904 | 酷狗音乐人机制 | 同一商场客流最密停留最久的一层楼但柜台与QQ共用：一次上传三端同步、签约三档同902站；**无第二张分成表（独立入驻教程多为SEO改标题，账单是否分端拆分未明码），酷狗独占格是黏性不是增速（2026-10月活2.06亿同比-8.45%、日活5215.70万行业第一、单日使用18.02分钟高于QQ15.01与汽水14.91，吃存量长尾不吃扩张红利），分成基数与… |
| 905 | 咪咕音乐音乐人机制 | 运营商大楼里的音乐厅门口无散户供稿柜台：发行商交付/版权合作/活动征集/渠道商合作四条路四种形状，独占格是视频彩铃拨号等待被动曝光（发行商转述用户约4.8亿）而非App客流（2026-10月活过亿五家榜单无咪咕）… |
| 906 | 千千音乐音乐人机制 | 唱片集团大楼里的听歌门店柜台在后院发行部：千千是太合集团听歌橱窗（原百度音乐2018改名、VIP年98元、月活不在2026-10过亿五家榜单），供稿路在太合乐人/秀动发行全网发行合同（2015年起独立音乐人全球发行、覆盖184国100+渠道含腾讯网易Apple Music）… |
| 907 | DistroKid机制 | 按年租摊位的全球唱片批发代办处：交年租无限上架流水不抽成、停租撤柜想永久留柜逐件买保险，不带客流不是厂牌；**三档年付Musician $24.99/Plus $44.99/Ultimate $89.99起（$2.08/月只是年费除12无月付），Keep 100%只指流媒体0抽成不等于到手（年流水$100年费吃25%、$1000只占2.5%量小年费即变相抽成… |
| 908 | TuneCore机制 | 同一家批发市场年租便宜两美元社交打包的代办处：Believe旗下自助发行不带客流，2026-11-18改名重组Core $22.99/Pro $43.99/Pro+ $84.99年付无限发行150+商店、最低档含定档发行日Content ID社交分发、额外主艺人$14.99/年且艺人名大小写敏感… |
| 909 | CD Baby机制 | 同一家批发市场不收年租按件收一次摊位费但每笔流水永久抽9%的老代办处：1998年创立现属Virgin Music Group，不带客流不是厂牌，独占格是一次性付费作品年年在架无续费下架风险+多艺人一账号… |
| 910 | RouteNote机制 | 同一家批发市场唯一能先免费摆摊卖出钱再逐件买断抽成的代办处：2007年英国创立，不带客流不是厂牌，独占格零先付验证+逐件升级+降级不下架；**Free无预付无年费抽15%到手85%（基数实际收到net revenue，合格Content ID交付不另收费、无限艺人上传免费ISRC/UPC），Premium逐件单曲$10/EP$20/专辑$30/长专辑$45首… |
| 911 | LANDR机制 | 同一家批发市场隔壁开母带作坊卖样本插件的代办处：2013年蒙特利尔AI母带起家，不带客流不是厂牌，独占格发行+制作工具一站捆绑与停订留柜；**Distribution Basic $24/年1艺人Pro $45/年5艺人订阅期流媒体100%到手只收录音版税无出版管理、按件单曲$9专辑$19抽15%无Content ID（首年流水$100与Basic交叉）、C… |
| 912 | Amuse机制 | 同一家批发市场停租不撤柜改收四分之一流水、还开着按数据放贷小钱庄的代办处：斯德哥尔摩Amuseio AB（与日本事务所Amuse Inc.无关）免费档2024已停办，不带客流，独占格停订留柜+自动化版税预支… |
| 913 | Ditto Music机制 | 同一家批发市场年租最便宜、还开着出版代收与厂牌星探办公室的代办处：英国利物浦Ditto Ltd官方称2024年发行全球约5%新歌，不带客流歌单与Label Services是机会非承诺，独占格最低年租+Pro打包第二本账+腾讯系渠道… |
| 914 | ONErpm机制含OFFstep | 同一家批发市场把散户搬到隔壁年费小厅、自己只接待关系户与星探挑中者的老牌代办处：Verge Records International 2010年创办发行+出版+厂牌+YouTube MCN拉美主场，独占格双门形状+邀请制营销融资… |
| 915 | Symphonic机制 | 同一家批发市场前厅年租自助摊位、后院星探挑人厂牌办公室、楼上版权代收sync经纪预支柜台的代办处：2006年创办200+DSP含腾讯网易，独占格双门+第二本账一站式… |
| 916 | UnitedMasters机制 | 同一家批发市场年租摊位后开品牌广告选角办公室、附带按日预付版税小钱庄的代办处：2017年创办品牌sync招牌NBA/ESPN，独占格SELECT选角入口+Real-Time日付… |
| 917 | Vydia机制 | 同一家批发市场没有散户柜台、只有厂牌包间和给别人开分店的加盟总部：2013年创办2022-12被gamma.收购，独占格厂牌级一站式（音频视频Vevo/Content ID权利管理/出版代收/sync/实体周边/White Label白标roster）+DSP preferred partner… |
| 918 | Stem机制 | 申请制concierge代办处招牌是自动分账账房+Scale预支小钱庄：2019退出DIY转Stem Direct筛选、2025-03被Concord收购独立运营Tone分拆；默认Distribution Fee抽Gross 10%再扣Deductions（税/平台聚合入库费/退款），Net是all-in池养全部合作者与机械版税、全目录交叉抵押… |
| 919 | Believe机制 | 同一家批发市场的房东本东：楼下TuneCore自助摊位、楼上Label & Artist Solutions/Artist Services包间、地下室出版代收sync邻接权预付款钱庄，2005巴黎创办2015收购TuneCore、2025-08私有化退市… |
| 920 | INgrooves机制 | 同一家批发市场环球开的独立厂牌包间、2023摘掉INgrooves招牌并进Virgin Music Group教程还在卖旧招牌：2002创办、UMG2006少数股东2019全资收购、2022合组VMG、2023-10-19整合统一Virgin品牌、2026并Downtown同楼添CD Baby/FUGA/Songtrust自助柜台… |
| 921 | The Orchard机制 | 同一家批发市场索尼开的独立厂牌包间、隔壁AWAL艺人柜台共用后厨：1997纽约创办、索尼2012控股2015全资收购、2021年$430M收购AWAL由Orchard技术网络供能（CMA确认Orchard主攻厂牌AWAL主攻艺人）… |
| 922 | AWAL机制；2026-12-25核对） | 同一家批发市场索尼开的艺人柜台、隔壁The Orchard厂牌包间共用后厨：1997创办、2012入Kobalt、2021索尼$430M连同邻接权业务收购（Kobalt出版没卖）… |
| 923 | Kobalt机制 | 同一家批发市场卖掉录音摊位只留词曲账房的老房东、楼下KOSIGN自助窗口隔壁给DistroKid供白标账房：2000创办不买版权只做行政代收、2011买AWAL设邻接权2014买AMRA、2021-05-18 AWAL+邻接权约$430M卖索尼只留出版+AMRA、2022 Francisco Partners约90%入主、2025-02 KOSIGN、202… |
| 924 | Songtrust机制 | 同一家批发市场谁都能进按人头收一百美元开户费的词曲账房：2011年Downtown推出、2026-02-20随Downtown并入Virgin Music Group与CD Baby同楼… |
| 925 | Sentric机制 | 同一家批发市场租期按月算不要开户费的词曲账房、楼上Believe出版总部：2006利物浦创办、2022-02 Utopia持有、2023-03-30 Believe全资收购估值€47m、2025-10 Believe Music Publishing上线与TuneCore出版同楼一本账房（TuneCore出版后端即Sentric技术与代收网络）… |
| 926 | SoundExchange机制 | 同一家批发市场由法律指定只收非互动数字电台摊位费的账房：2003独立成立、国会指定管理第112/114条法定许可唯一组织；**只收Pandora/SiriusXM等非互动DSP明文不收Spotify/Apple Music/YouTube互动点播与美国地面AM/FM、费率CRB定、法定分配50%录音权利人45%主艺人直付绕厂牌回本2.5%+2.5%非主艺人基… |
| 927 | ASCAP机制；2026-12-25核对） | 同一家批发市场由摊主共同治理只收词曲公开表演票的非营利账房：1914创办、110万+会员、2000万+作品，向电台电视流媒体场馆酒吧零售发blanket license… |
| 928 | BMI机制；2026-12-25核对） | 同一家批发市场由广播业者开、现归私募基金的营利性账房只收词曲公开表演票：1939创办、150万+作者、2500万+作品，2022转营利2024-02-08 New Mountain控股交割旧股东拨$100M给affiliates… |
| 929 | SESAC机制；2026-12-25核对） | 同一家批发市场只收词曲公开表演票、门口挂邀请制的营利性精品账房：1931创办、官方现称15,000+affiliates与150万+曲库（FAQ内100万/150万口径漂移）、2015收购HFA机械权2017-02 Blackstone收购… |
| 930 | GMR机制 | 同一家批发市场只收词曲公开表演票、摊主约186人全是超级明星的私人账房：2013年Irving Azoff创办近75年第一家新美国PRO，官方明说select invitation-only client base定制方案，无申请表无费价目… |
| 931 | MCSC中国音乐著作权协会机制 | 大陆唯一词曲账房柜台、录音邻接权在音集协分柜：1992-12-17国家版权局与中国音乐家协会发起、非营利、CISAC中国唯一会员与大陆唯一ISWC代理；四类许可复制/表演/广播/新媒体；法定开放入会（条例19条不得拒绝，问答转述不收会费一首已发表作品可申请）… |
| 932 | CAVCA中国音像著作权集体管理协会机制 | 大陆录音/MV唯一集体管理柜台、KTV兼任词曲柜台收银员：2008成立、国家版权局批准民政部登记，管录音/MV的表演广播复制发行放映出租信息网络传播与录音制作者获酬权，场景以卡拉OK/互联网/实体公播为主… |
| 933 | The MLC美国机械许可集体机制 | 美国流媒体词曲机械版税法定总账房只收一格钱：MMA设立版权局指定，2021-01起一揽子强制机械许可覆盖美国交互式流媒体/有限与永久下载，表演归PRO录音归发行商与SoundExchange、sync实体不在账上… |
| 934 | HFA Harry Fox Agency机制 | SESAC旗下机械权代办处：1927年NMPA创办、2015年SESAC收购、现与Rumblefish合并一平台服务ByteDance/Adobe等直接许可账房；出版商affiliate授权HFA发机械许可（官方自述第115条variance）+公共广播/opt-in，登记须先affiliate经eSong/CWR，资格门槛公开面未明码、作者未签出版商不自动… |
| 935 | PRS for Music机制 | 英国词曲公开表演权会员总账房、隔壁MCPS收机械PPL收录音三本账别混：1914创办非营利CMO、18万+会员、2025收入£12.4亿分配£10.7亿成本收入比8%… |
| 936 | PPL机制 | 英国录音邻接权会员总账房、同一录音双身份两半账：1934创办、15万+会员、曲库2800万+首、2025收入£3.153亿净可分配£2.730亿成本收入比13.1%… |
| 937 | SACEM机制 | 法国词曲总账房表演+机械同楼：1851创办会员所有非营利民事公司、25.1万+会员12%在法国外、2025法国收€8.59亿国际收€8.45亿分配€15.02亿给66.3万收款人成本收入比9.8%、机械经SDRM同楼一张合同覆盖多曲库、近180国直接收数字权利URights… |
| 938 | GEMA机制、2025年报与在线佣金公告，两个免费助手低敏感初筛已复核；2026-12-25核对） | 德国词曲总账房表演+机械同楼、名字即权利范围：10万+会员、互惠代表全球200万+权利人曲库、2025收入€13.38亿可分配€11.49亿成本比14.1%、收入现场公共播放€5.30亿在线€3.28亿广播€2.93亿国际仅占约6.7%、GEMA推定公开播放先算它曲库主张免版税者自证、录音邻接权归GVL大权利图形权不在账上… |
| 939 | JASRAC机制 | 日本词曲信托总账房、不是唯一管理者也不管母带邻接权：1939创办非营利一般社团法人，NexTone为另一词曲柜台、RIAJ/CPRA管录音表演邻接权；FY2025征收1,523.27亿日元分配1,518.58亿含跨期不能相减反推管理费，费用/分配9.5%，互动传播618亿演出291亿广播265亿外国收入29亿只占1.9%… |
| 940 | KOMCA机制、征收规约（修订至2026-12-07）、分配规约（2024-07-29）与FAQ，管理费全表/AI新规原文/2025规模为竞选材料·媒体·二手口径逐项标注） | 韩国词曲人别信托总账房：与KOSCAP双柜台按管理比率分池、邻接权归FKMP/RIAK；现在与未来作品整包转让、声明未加入他会（KOSCAP/ASCAP/BMI/JASRAC举例）、仅广告复制/出版复制/选举宣传/主页BGM/电话等待音乐/影像复制/电影复制七类可排除（次月1日生效）、流媒体广播卡拉OK现场不可自理… |
| 941 | KOSCAP机制、2025年度事业报告，两个免费助手低敏感初筛已复核） | 韩国词曲信托第二柜台：2014-09-12获许可打破KOMCA独家、2025-06-11改现名；选择性信托可按使用形态排除十类（含传输/广播/表演整类）加按曲部分信托、范围变更只在续约时（中途一生一次理事会审议）、默认仍现在与未来作品整包；1年期自动延长、解约次月1日起3个月时钟、分配请求权10年… |
| 942 | FKMP机制 | 韩国歌手乐手邻接权唯一账房：信托流媒体专有权加三条法定补偿线（广播75条/数字音声送信76条/公演76条之2，不能拒绝只能收钱），制作人半边2026-02-20改由KPIA接手不在它账上… |
| 943 | RIAK机制 | 韩国母带主人邻接权信托柜台：2001创立、2003-03获信托管理指定、2013改现名，词曲归KOMCA/KOSCAP唱演归FKMP；法定补偿金2022年已结束收受角色、制作人广播/送信/公演三线现由KPIA承接（文体部高示2026-14号指定2026-04-01至2029-03-31），教程写RIAK收广播补偿是墓碑口径… |
| 944 | APRA AMCOS机制 | 澳新词曲双法人同柜台：APRA管公开表演传播、AMCOS管机械复制、录音邻接权归PPCA（OneMusic只是联合发证收银台），一般不发sync许可（影视广告游戏先找出版方与母带方，AMCOS有限blanket sync与代管已谈协议例外）… |
| 945 | SOCAN机制 | 加拿大词曲总账房一家招牌两本账：表演权主柜台、复制权2018并SODRAC后a-la-carte第二柜台、2026-09-01收购CMRRA同楼双柜台继续专门运营，录音邻接权归Re:Sound（Entandem只是联合发证收银台），sync直授SOCAN只做非独家sync administration先批准抽10%另有AV post-sync复制钱，tari… |
| 946 | Re:Sound机制 | 加拿大录音邻接权总账房：电台卫星pay audio商家背景音乐录音伴奏非交互半交互webcast收费，词曲归SOCAN、点播母带直授、Entandem只是联合发证收银台，Tariff 8排除podcast与完全交互下载点播，影视视频流媒体录音表演仍被定义排除待修法… |
| 947 | CISAC机制 | 各国作者协会的联合会不是全球收银台：1926创立总部法国非政府非营利，2025年228家协会在111国/地区间接代表500万+创作者五类曲目（音乐视听视觉文学戏剧）… |
| 948 | SCAPR机制与2026 Public Report官方发布口径（2025数据），两个免费助手低敏感初筛已复核（腾讯二号输出无关未采用）；2026-12-25核对） | 表演者协会的联合会管身份证和互惠管道不管发钱：1986创立布鲁塞尔非营利、2026口径69家成员协会51国、成员2025征收约€10.5亿，**不直接代表表演者不发许可不收费不给个人分钱、个人不能入会只能加入成员CMO、协会Associated/Ordinary两档（Ordinary须本国代表性+权利人控制非营利+本国外国逐人分配+代表协议已实施+IPN信息… |
| 949 | IFPI机制 | 唱片公司行业协会兼统计局条码中心不管给个人分钱：1933创立瑞士非营利伦敦秘书处、约8,000厂牌会员70+国家组/MLC、大中华区办公室北京协调港台，**不发许可不向使用者收费不给艺人结算**… |
| 950 | 九百五十站综合（SYNTHESIS-950） | 901–949 音乐钱全格收成选型定版：四十九家零引入常驻，我们无真人词曲无录音目录无海外牵引力自己的项目仍主线——一首歌钱分词曲/录音/渠道三本账互不替代、发行商出版管理协会联合会四种柜台签错漏两本、招牌100%先问基数与池子、门先于费率主体国籍资格收款四门先验、退出条款就是价格停订下架与协会尾巴算进整账、纯AI预算按零AI辅助留证据链、联合会不当收银台… |
| 951 | Spotify for Creators机制 | 免费播客托管当漏斗钱分三本账：前身Anchor→Spotify for Podcasters，**托管不限量无付费档上传即上Spotify、RSS自己提交Apple/Amazon等平台、视频只在Spotify播站外只拿音频、录制剪辑工具已撤**… |
| 952 | Apple Podcasts机制 | 目录+收银台不托管：RSS自托管进170+国家目录、广告100%自卖、订阅Program年费$19.99起分成70%首年→85%满一年先剥税且时钟按订阅者算、准则4.3禁同地区别处免费再收费、HLS视频经host动态广告Apple向广告网络按曝光收费、大陆免费音频可听但订阅与Program不可用港澳台新全开、AI合成声音须每集显著披露、Engaged=20分… |
| 953 | YouTube Podcasts机制 | 电视台的播客频道：**节目=播放列表、单集=视频**，上传视频标播客或RSS摄入生成封面静态图视频，播客功能（Music收录/徽章/podcasts曝光）全是may be eligible、非自有内容与Shorts排除… |
| 954 | 小宇宙播客机制 | 中文播客注意力交易所：**原生上传托管+外部RSS导入双进场（feed邮箱验所有权），四格里大陆主体唯一完整柜台**；**没有播放量分成**，钱在品牌商单（品牌合作基本只看小宇宙数据、2025商业收入+750%基数未公布）、付费单集/专题（第三方口径一九分成平台一、基数/结算/提现门槛公开面未核到，19.9元集直付到手17.91需28人凑¥500、iOS内购… |
| 955 | 荔枝播客机制 | 社区电台大楼+楼下打赏夜总会：播客是引流门面，FY2025收入31.028亿中增值服务打赏占98.5%、订阅1.5%；2024付费率约1.14%、付费用户月均贡献约433元鲸鱼形状；主播后台免费无限容量托管生成RSS提交Apple是真格子，但协议保留未来收费/分成与宽授权；打赏分成黑箱、公会再抽一层、金币私人货币三段汇率… |
| 956 | 蜻蜓FM机制 | 广播聚合起家的PGC百货大楼：**一楼1500家电台直播免费引流、楼上付费专辑与超级会员（18/53/198元）是正餐**，2018付费用户贡献约50%月收入（COO口径）；**招牌4.5亿用户1.3亿月活是2020口径**，第三方2026-05月活约2010万差6.5倍… |
| 957 | 网易云音乐播客机制 | 音乐商场里的文化书店角：会员订阅占在线音乐84%+是正餐、播客无独立收入线只拉停留，2025引进8位头部主播（郭德纲《子不语我语》近1000万收听）+合制文化IP是正餐，UGC主播电台免费摆摊（样本977期单期2千–5千播放）无公开分成表无RSS出口，播客播放不套歌曲千次价、会员池回流无公式，社交娱乐打赏层2025跌32%在收缩 |
| 958 | QQ音乐播客机制 | 音乐商场里的借展柜：2020三店内嵌长音频标签+与小宇宙合作播客专区借展、2021双周榜激励（1500/1000/50元各10档年化约66万）是促销非分成、企鹅FM独立店2023-09关停，长音频正餐靠整栋收购（2021懒人听书约27亿、2026喜马拉雅约187亿附市监五项条件），1.274亿付费用户是歌曲会员账非播客听众，会员打包听书三处标价6/16/28… |
| 959 | 微信听书机制 | 微信里的有声分馆：每日免费90分钟时长墙（约45小时/月）+会员无限畅听（连续包月15元锚定/月卡25元惩罚价/年卡168元/特惠128元），与微信读书19元是两张卡双卡34元/月，货架三路供货（授权有声书+高校自制+音频号UGC）但音频号有入口无分成价目表，情景0.05元/收听小时月入500需10000小时… |
| 960 | 懒人听书机制 | 腾讯音乐大楼里专卖耳朵小说的老字号：2012创办、2021腾讯音乐27亿收购100%（阅文39.8821%以10.8亿退出交叉吻合）、曾用名懒人畅听与酷我畅听合并；**会员连续包月16/包季40/包年138（月均11.5）、懒人币1币=0.1元、虚拟产品不可转让不可退、部分服务仅限大陆**… |
| 961 | 得到听书机制 | 精品书店里的讲书茶座卖提炼不卖朗读：每天半小时搞懂一本书、货架3000本（部分区域介绍4000本口径漂移认App内）、每天一期免费试吃；听书会员连续包月35元电子书会员21元双卡分卖月付56元、课程另单买不含在听书卡、海外听书VIP US$4.99/月年卡US$49.99，单本成本月听10本3.5元听满30本1.17元只听4本8.75元值不值看听完率… |
| 962 | 帆书樊登读书机制 | 下沉起家的讲书连锁：**每周一本平均45分钟、三栏目（樊登讲书/非凡精读100+人/李蕾讲经典）各卖年卡iOS¥388媒体口径¥365、包月¥38**，三栏目整账1095；**注册7500万（2025-01）≠付费**，订阅占营收6-7成为媒体口径；历史三级分会批发年卡渠道毛利约44%（2019转述），**现行代理佣金无官方价目、网传20/10不入预算**… |
| 963 | 掌阅听书机制 | 无独立听书App是书店内三层：TTS朗读20音色边际成本近零+真人有声采购制+AI讲书电台双人对话摘要，外加掌阅精选B端高校机构授权50万集；无主播/作者自助柜台无公开分成，听书收入不单独披露藏在数字阅读12.56亿(-23.7%)里，短剧占57.2%是公司重心… |
| 964 | Audible机制 | 亚马逊大楼里的有声书俱乐部三形状叠一栋：**Standard $8.99/月（2026-03-03上线）每月全目录选1本只在会员期能听、退订锁定重订恢复、月选不结转、附精选Originals与原Wondery+播客**… |
| 965 | Kobo Audiobooks机制 | 同一家书店三张收银台：单买买断进账户取消订阅保留、信用点订阅每月1点任选不管标价点取消后6个月花完、Kobo Plus Listen包月畅听取消即锁；KWL直上单买≥$2.99得45%以下35%信用点32%试用点0且所有有声自动进信用点不能退出、定价上限<$28、Plus可选加入分钟池60%值不公布，三形状互相蚕食按最差档预算… |
| 966 | Google Play Books 有声书机制 | 安卓预装书店只卖单本不卖月卡：**听众逐本买断无订阅无信用点无畅听池、家庭书库分享至多5人、导出仅出版方允许DRM-free时、退款all sales final仅韩国7天未听例外作者不背退书账**… |
| 967 | Storytel机制 | 北欧包月听书自助餐+自有出版社后厨：**Streaming三品牌（Storytel/Mofibo/Audiobooks.com）+Publishing出版社群垂直整合，2025收入4023 MSEK付费订阅2.67m目录180万+**… |
| 968 | Nextory机制 | 北欧独立听书自助餐被出版集团收购审查中：2015斯德哥尔摩、只卖订阅不做出版、收购Nubico/Youboox扩到欧洲10国140万+标题；Bonnier全现金收购2026-09签约未交割、竞争特别调查决定期限2027-03-24… |
| 969 | BookBeat机制 | 出版集团自开的包月听书餐厅卖时长不卖书：Bonnier Books 2015创办、**2025收入SEK15.4亿+13%年末付费近120万全年听读近3亿小时、十年累计付出版商作者SEK44亿（累计≠单年比例、官方只说收入大半回流、每小时间价不公布）**，10核心市场芬兰最大（6%+人口付费）瑞典德国波兰次之、目录100万+… |
| 970 | Blinkist机制 | 15分钟试吃装餐厅卖筛选时间不卖书：Basic每日免费1本、**Premium年付$99.99首年样本$79.99月付年化$191.88年付省47.9%、Connect拼单摊每人约$50**、每本成本月听4/12/30本为$2.08/0.69/0.28看听完率；**招牌9,000+跨英德西葡四语英语样本5,000+放大1.8倍、无中文目录**… |
| 971 | Headway机制 | 健身房周卡式试吃餐厅卖筛选时间加习惯入口：Free每日预选1本、**Premium按周卖首期半价续费翻倍（4周$19.99→$39.98年化$519.74/12周$39.99→$79.98年化$346.58/24周$59.99→$119.98年化$259.96，48周总账最短档是最长档2.55倍）**，商店年付样本$59.99–89.99渠道价差数倍… |
| 972 | Shortform机制 | 试吃装餐厅里的深度私房菜：每本书1页摘要免费钩子+顶层15分钟+逐章指南约2小时含异见评论练习音频PDF，**只有一个会员档月付$24/年付$197摊$16.42年付省31.6%，约为Blinkist年付1.97倍买深度不买数量**，月读2/4/8本每本$8.21/4.10/2.05… |
| 973 | getAbstract机制 | 企业食堂中央厨房顺带零售小窗：1999瑞士祖师爷、800+出版伙伴先授权再摘要不能单篇卖，**个人Pro月付$29.90/年付$299摊$24.92约为Blinkist年付2.99倍、渠道特惠$199省33.4%**，月读4/12/30本每本$6.23/2.08/0.83… |
| 974 | Deepstash机制 | 薯片货架卖刷的手感不卖书：**免费层200,000+观点卡全开带广告可收藏可自发卡（对照Blinkist每日免费1本），Pro不多给内容只卖摩擦消除（去广告/全卡音频/离线/无限收藏历史）**… |
| 975 | Fabulous机制 | 私教课表不卖记录卖编排：早中晚routine+3-12周Journey+5-30天Challenge（同时只跑一个）+3分钟音频coaching+Circles，Duke血统是自述无App本体临床验证，AI教练已进条款与真人Live Coaching分档 |
| 976 | Habitica机制 | RPG街机奖惩引擎：四列任务+任务值负反馈（delta=0.9747^值同驱奖惩）+Cron惰性结算多日只扣一次+Party连坐Boss+自设奖励标价，免费层真全功能订阅只卖内饰 |
| 977 | Forest专注森林机制 | 种会死的树当押金：单次会话押注+损失厌恶，Deep Focus拦截与Time Guard全档免费、付费买例外（白名单/多app定时/暂停≤5分钟/分析标签/3×金币/去广告），免费带广告无时限；Plant Together一人放弃全队死… |
| 978 | Beeminder机制 | 给未来的自己签会涨价的罚单：红线速率+安全缓冲天数+pledge固定阶梯$0→5→10→30→90→270→810→2430→7290（cap免费层可设）+akrasia horizon变容易一律7天后生效… |
| 979 | stickK机制 | 有裁判的对赌合同：任意目标+报告节奏（日24h/周72h逾期未报=失败）+真人裁判终审（自报成功可被否决）+可选每期押注输给anti-charity（平台扣50%+处理费）/charity 19.5%/friend max($1,成本)；取消只有医生Medical Excuse一扇门、无申诉不退款… |
| 980 | Focusmate机制 | 图书馆陌生人同桌按次预约开摄像头互看：**预约25/50/75分钟配全球陌生人，开头约30秒报目标发聊天、中间不聊天闭麦各自干活、摄像头全程开人要在画面里、结尾汇报庆祝**，卖body doubling在场感治启动困难不判对错只判在场… |
| 981 | Caveday机制 | 有教练带团的健身房团课练坐下干活：**预约30分钟/1小时/3小时Cave，Zoom真人Guide带队check-in报目标、sprint与休息交替、结尾报wins，全体闭麦鼓励开摄像头，每天20+小时每周7天**，中枢辐射责任指向节律与主持人，单人掉线不塌房但监督被人数稀释… |
| 982 | Flown机制 | 全货架俱乐部：主持人团课（Power Hour 55分钟静默/Deep Dive 2×50）+24/7静音Drop-In+社区同伴场+私人Focus Room+Recharge，20+主持人350+场/周… |
| 983 | Study Together机制 | 免费自习广场：借Discord大楼装百万人（2026-12-23快照1,076,938成员在线约4.47%），机器人门卫（报目标10分钟不报移AFK、2小时刷新、摄像头/屏幕房免报）+房间分型（25/5与50/10共享番茄钟/静默/摄像头/40个一对一/3-10人小组）+时长账本月榜重置，零价格换密度，代价是寄生Discord、英文官方房、测出席不测产出，网… |
| 984 | StudyStream机制 | 24小时大学图书馆大厅随到随走：**大房间全员静音开摄像头、pin选同桌、番茄钟+任务在侧，不用预约不报目标**，Study Together网站侧已并入本站、Discord仍独立免费… |
| 985 | LifeAt机制 | 地点先行：**1000+动态场景+环境音+widgets（任务/日历/番茄钟/媒体）双模式工作台，陪伴是顺带茶座**；免费层样品墙（1清单/有限场景/无planner无多日历），Pro early-bird年付$96摊$8/月或月付$12、7天试用，房间共享番茄钟房主独占启停、视频需Pro，无手机App只有浏览器+Mac/Windows+Chrome新标签页… |
| 986 | Lofi Girl机制 | 人格先行：**虚构角色Jade永远在窗边写作业的24/7直播是橱窗，自有唱片公司Lofi Records目录（8,000+首/500+艺人）是货架**，直播刻意放弃中插广告，钱在流媒体歌单分成+黑胶周边+品牌联名+授权，分发与权利方同一家… |
| 987 | Endel机制 | 环境先行：**算法把预制素材按昼夜/天气/心率/步频实时重组，判定仪式陪伴全为零，卖不用选歌的背景层**；供给边际成本近零无版税流水，艺人合作（Grimes/James Blake）分成未公开… |
| 988 | Brain.fm机制 | 干预先行：**真人曲库叠专利幅度调制（Focus beta段约16Hz）主动带大脑节拍，判定仪式陪伴全为零、卖注意力干预层；无免费层、试用7/14天绑卡自证筛选高响应人群，年付$99.99三年翻倍；证据同行评议真对照（n=83/34/40）但公司参与、自评ADHD非诊断、无独立复现** |
| 989 | Noisli机制 | 调音台先行：**28种环境音各一推子自己调配保存分享，判定陪伴仪式全为零，卖控制权不卖生成不卖干预，Timer+Text Editor同页成工作台**；免费双墙16/28音+每日1.5小时（3.6番茄钟盖不住工作日），Pro年付摊$10/月=$120/年这排最贵（Brain.fm988 $99.99、Endel987便宜渠道$39.99），Business每… |
| 990 | myNoise机制 | 实验室先行：**350+声景每个10推子按倍频程排队、iEQ先测耳朵耳机再反向补偿，判定陪伴仪式全为零，卖深度与精度不卖生成不卖干预**；网站免费无时长墙、捐赠换终身全目录+高级控制，App 7天不绑卡试用后约10声景免费、一次买断含未来声景，双平台分账互不解锁（网站$10+App$19.99≈$30终身，不到Noisli989年付四分之一）… |
| 991 | Calm机制 | 睡前故事电台挂冥想招牌：**Daily Calm日更四件套+300+Sleep Stories名人旁白+多日节目，判定仪式陪伴全为零，卖不用自己哄自己睡着；2020调查约90%付费用户有睡眠困难、77%为睡眠下载，睡眠是正餐**；**免费墙刻度不对称：230+免费冥想、节目第1集、背景声景无广告无时长墙，但免费睡眠只有8个占故事库2.7%，正餐锁死**… |
| 992 | Headspace机制 | 冥想健身房往诊所搬：**Basics课程表+主题包是门票，Ebb AI分诊+教练$99.99/月+治疗按次≤$149是正餐，教练年账为内容年付17.1倍**；**无常设免费层，免费正门是试用（月付档7天/年付档14天自动转付费），帮助中心免费清单全在App外**… |
| 993 | Insight Timer机制 | 开放集市不是自营餐厅：**2万+教师上货30万+免费音轨50语言，免费层就是产品（计时器离线+全库+直播+小组无广告不绑卡），MemberPlus $59.99/年只卖结构与便利（全部课程/离线/高级播放器/直播票七折），付费墙切结构不切存量**；月付年化约年付2倍、6个月回本，比Headspace992便宜$10比Calm991便宜$20… |
| 994 | Waking Up机制 | 教授研讨班不是电台集市：**Sam Harris一人讲席，28天入门课+每日冥想+Practice/Theory/Life三货架+长对话，600+小时100+教师全经他选，卖世俗非二元世界观不卖放松**… |
| 995 | Ten Percent Happier/Happier Meditation机制 | 私教学校先行：**怀疑论定位+内观长者教师课程制（Goldstein/Salzberg等）+月度check-in问卷排课，2024-09改名Happier、创始人Dan Harris离校、播客拆家另卖$49.99/年，拼回旧体验$149.98**… |
| 996 | Balance机制 | 拼装私教先行：**每日问答（经验/目标/障碍/心情）从数千段预制音频拼会话，10天Plan练一项技能+Singles+睡眠库，两位教练可切换，卖不用自己选与感觉被懂，成本录一次拼无数次（情景5槽×8变体录40段拼32768种）**… |
| 997 | Aura Health机制 | 教练摆摊集市先行：**自称冥想界Spotify但账本相反——数百教练申请制审核上货4000+音轨，创作者按听固定付费非分池（单价黑箱，情景$0.05/听月入$500要1万听），Guest Pass 30天创作者自带客流，1:1教练+社区订阅是Premium外第二第三张账单**… |
| 998 | Medito机制 | 非营利策展小馆：**真免费无试用无premium无广告无账号，章程锁免费；代码AGPL开源、内容专有靠定制授权变现，壳开源货不开源**；捐赠转化<1%（4.1M触达口径曾捐赠上限约4.1万人）、grants/企业合作/静修/授权补账，志愿者是隐形补贴，财务具体数字未核到；数百条英文策展库（无中文）比Insight Timer993的30万+小约600倍情景… |
| 999 | Smiling Mind机制 | 慈善健身房双腿：**个人/家庭App真免费无付费档无广告（700+节/90合集五维Mental Fitness分龄货架），小学项目明码订阅整校AUD1,490–9,490/年、教师449/年**；ACNC 2025财年收入AUD426.7万捐赠占86.5%、卖服务13.2%、政府行0，结余率1.7%、净资产约3.36个月支出、18.93FTE职业团队… |
| 1000 | 一千站综合（SYNTHESIS-1000） | 951–999 耳朵生意与自我合约七排收成选型定版：四十九家零引入常驻，我们无播客受众无成品有声无冥想目录自己的项目仍主线——播客无播放工资钱在商单付费集会员池打赏鲸鱼、目录门与收银台门分开数大陆完整柜台只有小宇宙懒人听书号荔枝RSS货架、免费墙五切法（存量/时长/选择权/摩擦/次数）即产品形状、承诺装置定版押金+死树留档记录失败痛改前非+提前锁死退路（改… |
| 1001 | Duolingo多邻国机制 | 押注工业化免费健身房：**全课程免费是漏斗（MAU1.331亿/DAU5270万39.6%/付费1220万占9.2%），订阅84%正餐、广告7.7%是摩擦税**；streak连续天数是押金（断签清零越长越舍不得，Freeze/Repair是保险），免费墙2025年Hearts答错扣心换Energy25格时长墙（错题复习免费、日课约5–8节撞墙）… |
| 1002 | Babbel机制 | 成人夜校学期票：**无免费层（每课第一节免费+20天退款当试用替身，只认官网首购），14语种无中文、深度集中西法德意，语法明讲+按母语定制讲解+公开复习间隔表1/4/7/14/60/180天**… |
| 1003 | Rosetta Stone机制 | 空投外国村庄没收词典的沉浸营：Dynamic Immersion不翻译不讲语法图库模板铺25语种一价全包，TruAccent发音判定分声型判质量，Sapphire三件新货Chat Missions打字AI情景三目标（只在浏览器）/Flashcards每语种500+套无公开间隔调度/Sapphire Studio自制练习… |
| 1004 | Pimsleur机制 | 副驾陪练纯音频开口提取：**预期原则先说后公布+渐进间隔回忆1967记忆表+核心词汇限量+有机学习不讲语法读写，30分钟一课一天一课**；51语种深度极不均只有9门完整5级150课、10门仅10课，普通话完整档但阅读以拼音为主汉字第5级才少量… |
| 1005 | italki机制 | 教师菜市场平台只供摊位收银裁判：**3万+教师150+语言教师自定价（专业$10-120/社区$5-120，典型$10-40/$4-20），专业须证件（CELTA/TEFL≥120h/CTCSOL/教学学位/执照/雇佣证明，文学学位与水平证书不算）社区陪练无证件门，都须母语或C2+身份验证+介绍视频… |
| 1006 | Preply机制 | 包月健身房式教师集市：**试听学生付全价、教师零薪、平台抽100%，试听后不能单买只能订阅一位教师1–5小时/周、28天一周期一年13扣、未排课过期（结转口径营销页与帮助中心打架认余额页），暂停每周期一次最长20天、取消须扣费前1天且只停未来不退款**… |
| 1007 | Cambly机制 | 出租车公司式派单：**只教英语、教师须母语18+无证书无面试视频申请，官方明文暂不收中国大陆新教师（存量不受影响），教中文无格子**；**教师固定分钟工资不设价不挑客：Private+ $0.17/分（招牌$10.20/时）/Kids $0.20/Pro $0.25，只付完成聊天分钟等待不付，接通40分/时真实时薪$6.80，月入$500需49小时纯聊… |
| 1008 | Busuu机制 | 社区夜校互惠批改：**免费档含14语种完整课程+社区批改，代价每课前广告/不能跳课/批改限量排队靠后；Premium买去广告+语法词汇复习+离线+跳课+证书+批改插队，Plus买AI对话/发音反馈/Mistake Repair/断签保护**；批改供给是志愿者互惠平台不付工资，付费买队列位置不买供给保证… |
| 1009 | Memrise机制 | 种词花房无限播种限量浇水：**免费=无限新词+全部词表含社区+无限Learn with Locals真人视频+每天1次发音+每天至多50次复习，Pro只加Speed/Difficult复习+无限发音+自建词表，墙切复习量不切存量疼在认真用户**… |
| 1010 | Anki机制复访 | 自备粮仓只排顺序不卖粮：**语言排1001–1009全卖课程/真人/墙，Anki只卖调度且免费——桌面/AnkiDroid/AnkiWeb同步全免费，唯一收费AnkiMobile一次性买断中国区¥168/美区$24.99无订阅无同步费摊5年¥33.6/年，一处收费养全部**… |
| 1011 | LingQ机制 | 荧光笔图书馆卖词状态账本不卖课：**导入真实内容（播客/电子书/YouTube/Netflix字幕/新闻）变可点读课文，词状态蓝→黄1–4级→Known跨全部读物共享，Known Words是招牌数但状态4计入且可手动灌水自报口径**；53语种第三方读数22门beta完整档约31门占58.5%，简繁粤三槽分开… |
| 1012 | HelloTalk机制 | 互惠语伴广场真人免费便利收费：**用户互为货架（母语↔目标语镜像匹配），平台不雇老师不卖课表，只卖找人效率与工具量——1对1聊天/Moments广播纠错/Voicerooms环境浸泡核心循环免费，纠错嵌进对话现场**… |
| 1013 | Tandem机制 | 审门语伴广场免费墙切通话：**申请审核才进门（真名+真人脸照片+16岁以上+答题认真度，审过才能发消息，个别国家waitlist做语种平衡），用户互为货架镜像匹配，平台不雇老师不卖课表，AI只做副驾不做语伴（llms.txt明文）**；练习面1对1句内纠错+Language Parties语音房+Clubs话题墙，无广播动态… |
| 1014 | Speak机制 | AI私教抽掉真人层：**Learn学真句子→Practice练到自动→Apply跟AI导师对话即时纠错，边际成本从时薪变推理费所以能卖不限量对话**；2026-09 Live Tutor Lessons（GPT-Live-1实时听不打断，内测打断率27.6%→13.6%无样本量）+2026-10 AI Tutor Call（8–10分钟通话记错题变练习课）*… |
| 1015 | ELSA Speak机制 | 判定即产品：**只教英语一门、音素级打分红黄绿染色+舌位动画+重音语调流利分开报，先测评建弱音地图再按弱音排课，Speech Analyzer把判定扩到自发表达（免费3分钟）**… |
| 1016 | FluentU机制 | 放映厅卖标注不卖片：**精选YouTube真实视频人工标注双语互动字幕逐词可点+6级分级+视频词典反查+生词本SM-2变体SRS+% Learned/% Mastered双账，Chrome插件把字幕层外挂进用户自己的Netflix/YouTube（须目标语字幕+另付Netflix）**；10,000+视频摊10语种6级均值167条/格深度不均… |
| 1017 | Mondly机制 | 模板乘法卖广度：**同一套40话题短课货架复制41目标语种×33界面语言=招牌1320组合（33×40不是41×33），真资产是从母语出发学不必绕英语，代价深度浅官方自认A1–B2、250+课摊40话题每话题6.25节、中文约HSK1–2第三方口径**；日课+周测验+月挑战习惯引擎，存量2600+日课约7.1年日更量… |
| 1018 | Drops机制 | 五分钟时间墙：**图绑词视觉游戏零打字近乎零翻译，免费5分钟/10小时（清醒16小时典型2节共10分钟）主题逐个解锁，但50+语种与复习工具（Favorites/Dojo/Quiz/Word Collection/Audio）免费全开，Premium主要买摘表（不限时+任意主题+音频连播，官方表未列去广告/离线认实测）**… |
| 1019 | Clozemaster机制 | 开放语料挖空机：句子全取Tatoeba CC-BY、挖空取词频前1万内最不常见词、Fast Track 10级×1000句，内容与词频都外包给开放数据平台只做算法与调度；定位Duolingo之后A2-C1补词汇零基础无入门层… |
| 1020 | Language Transfer机制 | 旁听私教课：Mihalis Eleftheriou一人项目2011年起，Thinking Method用已会语言当桥迁移规律、暂停自己搭句大声说再听真学生对答案；**真免费无墙：全部课程$0无广告无注册无付费档，捐赠（Patreon $1/月起）不解锁任何材料**，代价转嫁供给速度… |
| 1021 | LingoDeer机制 | 东亚文字入门专科补习班：起家日/韩/中，先拆文字系统（字母章+罗马音/汉字开关+手写）再发Learning Tips讲义刷题，真人编课母语配音；官方天花板写死A1-B1并明文承认中级后单App不够；免费墙切存量——字母章+第一单元+Test Out免费无广告，第二单元/离线/同步要Premium… |
| 1022 | HelloChinese机制 | 单科中文私教+分级故事图书馆：只教普通话，拼音打头、游戏化短课、语音纠音+笔顺描红、简繁双支持；主课2.0按新HSK重做（旧课保留）2026-08扩至2500+词430+语法点，词量介于新HSK4与5之间；真资产1000+分级故事+2000+母语视频但故事全库锁Premium+… |
| 1023 | ChinesePod机制 | 二十年播客档案馆卖讲解层不卖课：2005上海Praxis创办、2012 Bigfoot收购、录音棚上海台北香港三迁、现ChinesePod LLC纽约；4000+自包含对话课六档Newbie到Advanced英文占比递减，官方建议量50/80/120节远小于库存；免费墙切讲解不切声音（免费播带广告、文本词汇练习受限，约2600集存量播客YouTube免费）… |
| 1024 | Skritter机制 | 书法私教判定机只教手写不教说话：2008 Oberlin三室友创办Inkren、2012 iOS真写字招牌；笔画级识别判笔顺方向漏笔、吸附snap把写歪笔画吸回模型判对（raw squigs看原样）、声调读音释义同训、简繁注音；700+官方牌组站内词表12500+含自建、新HSK3.0牌组赶2026-12-13新考… |
| 1025 | Pleco机制 | 随身词典工作台免费壳卖插件：2000年Michael Love创办、Palm到iPhone到Android迁平台；免费层真词典（PLC 125000条+CC-CEDICT 110000+重叠唯一约130000、无广告离线、合并检索通配符全文全开、手写免费），墙切工具货架（无英汉词典/闪卡测试/文档阅读/OCR、笔顺免费500/付费约28000占1.79%）… |
| 1026 | WaniKani机制 | 汉字流水线工厂：Tofugu旗下60级固定顺序不可跳级付费不加速，部件（自家视觉零件约491个非康熙部首）到Guru解锁汉字、汉字到Guru解锁词汇、本级约90%汉字Guru升级；库存约2103汉字6831词、英文助记全覆盖、汉字按字形排只教主读音… |
| 1027 | Bunpro机制 | 语法挖空机免费层是参考书调度收费：900+语法点（第三方数945=N5 132/N4 185/N3 220/N2 221/N1 187）、10000+例句母语音频、100000+词汇语境句、120+分级阅读、25套JLPT模拟，顺序自由按JLPT或教材路径… |
| 1028 | Renshuu机制 | 两人小店全科自助餐免费层就是正餐：词汇15000+录音/17000配图/160000例句、汉字12000+助记覆盖16.7%、语法800+表达7500+手工题均摊9.4题/表达、社区自制课10000+… |
| 1029 | Migaku机制 | 采矿流水线：Chrome扩展把Netflix/YouTube/Disney+/Viki/Animelon字幕与网页变可点文本，点词词典+AI句解，一键整句连截图原声制卡送自家Memory SRS或经官方插件送Anki；词状态五档账本跨媒体共享派生难度预估与1T挖矿（只含一个生词的句子）… |
| 1030 | Language Reactor机制 | 双字幕眼镜挂别人放映厅：前身Language Learning with Netflix（2018上线2021改名Dioco），已发布版只跑Netflix+YouTube桌面浏览器（7.0扩站点未发布），双行字幕逐词可点整集文稿自动暂停… |
| 1031 | Yomitan机制 | 空壳发货的弹窗词典：扩展不带词典、用户导入zip上货（JMdict/单语/词频/音调各一本账），悬停扫描最长匹配+活用还原带语法链+多词典同屏+真人发音，一键经AnkiConnect制卡（须Anki桌面常开）；本地离线无账号无墙真免费，35语种清单但深度不一、日语最深… |
| 1032 | Readlang机制 | 只记查过的词的素面阅读器：页面纯文本只高亮查过的词、译文贴词上方，不追踪全词表不数known words（与LingQ1011正相反）；查词即制卡带原句、SRS+词频排优先级、可导出Anki；整本无DRM EPUB保持一本书、Web Reader扩展原地读网页、可导入txt/字幕、Premium上传音频转写… |
| 1033 | Du Chinese机制 | 分级故事图书馆：六级Newbie→Master按汉字量标难度（150/300/600/1000/1500/2500字），Stories 80+部多章连载+Articles+Courses共3000+篇，点词拼音释义整句翻译+语法+真人朗读（配音普通话二甲以上）+闪卡SRS可导出Pleco/Anki、简繁切换、词典联动Pleco/Skritter/Hack C… |
| 1034 | The Chairman's Bao机制 | 分级新闻报社：真实新闻按HSK1–6+改写短课、每天最多4篇、库存约11,163篇（2026-12初计数器），每课正文/关键词/双语语法/专名/成语/限时阅读听力测验六件套+点词词典+真人音频可下MP3+简繁拼音开关+笔顺描红，支线Legends传说/Frank Talks视频；免费墙切存量最薄——每级一篇样课共6篇占库存0.05%、无试用，样课完整可验级… |
| 1035 | Hack Chinese机制 | 中文词汇托管调度台：词表官方备好+SRS官方排好+Outlier功能部件拆字装进卡里，认读+2.0英译中产出、官方明文不教手写不能只靠它流利；入站先估存量、假定已知后抽查补漏不从零重背… |
| 1036 | Maayot机制 | 每日配给制故事卖不用选：每天只给一篇教师写分级故事（点词/AI句解/真人朗读/quiz/写作/录音五件套，词账New→Mastered跨课复现+与Hack Chinese一方同步），与Du Chinese存量任选反着来；分级博客三档HSK1–3/4–5/6+与商店六级两口径；免费墙切频率（周日1篇=付费14.2%）+付费5天试用… |
| 1037 | SuperChinese机制 | 情景剧学校二楼卖AI陪练：8级×24单元=192生活场景、1000+课每课约10分钟200+话题、主课对齐HSK1–5（版本词量未标明）、官方称母语教师编课AI只做反馈、第一课开口录音逐字染色打分；Practice角色扮演/Discover流行词与HSK词汇伸到7–9（词表≠课程深度）/Talk社区，简繁笔顺离线智能复习、无网页版… |
| 1038 | Chinese Zero to Hero机制 | 教材的视频讲解员一次买断：2016创办按姜丽萍《HSK标准教程》逐课录视频，HSK1–6单级$40/40/48/87/87/87、新HSK7–9与Path各$33、Expansion/Word Builder各$9，HSK1–4包$180省$35、HSK5–6包$148省$26、Ultimate$295含全部2,317+视频未来升级免费30天退款视频可下载… |
| 1039 | Outlier Linguistics机制 | 汉字拆解鉴定所寄生卖数据库：2014台北创办，部件四功能（表形/表义/表音/空部件）反助记故事，中文词典寄生Pleco、日语寄生Yomiwa、数据库授权Hack Chinese… |
| 1040 | Tofugu机制 | 免费杂志社养一台收银机：2007大学博客→TextFugu赚钱砍广告→2011 WaniKani成唯一收入（官方明文main source of revenue），博客全免费无广告无墙、路线图每步给免费自建方案付费只卖省管理成本、评测披露自家在榜；Semrush估2026-11约158万月访，0.1%转年付情景月入约$14万（转化率不公布不进预算）… |
| 1041 | Satori Reader机制 | 自适应汉字连载故事图书馆：Brak Software（Human Japanese同团队）母语作者连载+真人声优逐句配音，1,675+集/44系列每周新增约3集；呈现按已知汉字改写（认识显汉字、不认识退假名/加振假名）、词义手工链接句中义项、灰下划线长注释、阅读一键制卡自家SRS、讨论区真人答疑… |
| 1042 | Human Japanese机制 | 会说话的教科书：Brak Software（Satori Reader1041同团队）1999年起两卷85+章/4,000条母语录音，先讲解再演示、例句可点、Ingredients成分拆解不离开课文、假名汉字动画、章末小测、Discussion真人答疑… |
| 1043 | JapanesePod101机制 | 播客课模板工厂：Innovative Language（ChinesePod1023同门）同一套3–15分钟对话+拆解模板复制34语种按语种单独收费，官方分级表求和约3,875节/500+小时库存即卖点（每天1课10.6年）… |
| 1044 | MaruMori机制 | 全科冒险地图把整所日语学校焊死：Fox Labs（Kitsun同团队）PRE-N5→N1岛屿区域，语法课+课后自动SRS作业+汉字词汇解锁+每5节语法一篇阅读（音频译文）+drills+词典+模拟考一账号；冒险课约2000汉字8000词汇，个人表仓库6000+汉字180000+词汇（22.5倍），语法库第三方数1028条（库条目≠完整课）… |
| 1045 | Kitsun机制 | 通用闪卡工作台，墙切入口不切用量：Fox Labs与MaruMori1044双店分工（2022-12官方公告写死，MaruMori管日语全科、Kitsun管什么都能学什么都能调），自建/社区协作牌组+词典一键制卡+阅读工具点词制卡+Subs2Kitsun字幕视频制卡，布局可自定义到HTML/CSS… |
| 1046 | jpdb机制 | 媒体词表数据库，免费核心+Patreon小费：先选目标动画/小说/视觉小说整部预挖词表按出现顺序学，汉字无预设顺序、学词自动拆汉字部件自底向上教；首页直读23454副预制牌组/1522部动画平均每动画15.4副（牌组是季卷集切分粒度不是作品数），1.3亿+例句靠全局词账本只展示除目标词外全认识的i+1句、词卡自动变句卡，账本跨牌组去重并反向按覆盖率选片（90… |
| 1047 | Refold机制 | 免费路线图卖方法、付费卖工具教练：AJATT→MIA→2020通用化Refold，工具支线分家Migaku1029，2022 Matt退出，2025旧四阶段重组为Phase0+七阶段… |
| 1048 | AJATT机制 | 把生活换成目标语、句子挖进SRS：2006源头（Antimoon+Krashen→AJATT→MIA→Refold1047，工具支线Migaku1029）；原版顺序信念→装SRS→先啃2046汉字(RTK只写法+英文关键词)→92假名→挖10000句不学词表不翻译不背语法，继任版大改假名先行/JP1K约1000卡占原版48.9%可跳/词表引桥/语法速览/主动… |
| 1049 | Antimoon | 给大脑换饲料：2001源头（Antimoon→AJATT1048→MIA→Refold1047，官方致谢启发AJATT）；六步动机/词典常开/不犯错/发音先行/输入最重要/SRS小切片，错误句=有毒输入、只输出已验证句型… |
| 1050 | 一千零五十站综合（SYNTHESIS-1050） | 1001–1049 语言学习五层收成选型定版：四十九家零引入常驻，我们中文母语无外语刚需自己的项目仍主线——课程卖不用想下一步/真人卖纠错陪练/AI卖不限量判定/工具卖调度账本/方法卖地图五层不能冒充、人力层装不进个人订阅价（关门/拆包/卖企业/异步化/被AI抽层）、免费墙续1000五切法新增切调度/核心动作/频率/入口、终身档墓碑清单（换代作废/停售/标… |
| 1051 | freeCodeCamp 复访 | 免费自助驾校判定三层：练习自动判分（模块 quiz 20 题对 18）→每证 5 项目（6 证 30 个）→50 题闭卷限时考（开源 Exam Environment、168 小时冷却、通过卷人工复核、不用摄像头身份证）… |
| 1052 | Codecademy | 收费互动驾校判定切开卖：Basic 免费只跟敲 limited courses 无测验项目证书、Plus 年付 $179.88 买全部课程+skill paths+项目+完成证书、Pro 年付 $239.88 只贵 $60 买 career paths+面试+6 条路径职业证书（考试两部分各≥70%、24h 重考）、All Access $649.99 真人… |
| 1053 | LeetCode/力扣 | 免费考场情报收费：4,137题中3,344题免费（80.8%，2026-12-07第三方计数）、判题/每日一题/周赛/LeetCode 75/Top Interview 150全免费，Premium $35/月、$159/年（摊$13.25、回本4.54个月、不退款）卖公司标签频率排序（问卷众包非企业题库）+模拟面试+官方题解+Debugger+极速判题+A… |
| 1054 | HackerRank | 免费练功房养企业考场：社区柜台练习/判定/21技能证+3角色证全免费（每证2–4题60–90分钟、失败保密）、Basic默认含1次AI模拟面试+1次模拟测，个人Plus $30/月卖3次AI模拟面试+2次模拟测+Tutor不限、Infinity $60/月题库全开… |
| 1055 | Exercism | 志愿者导师工坊捐赠养活：89条语言track习题+测试判定+真人导师讲地道写法全免费，自动反馈Analyzer/Representer先吃重复反馈，墙只切导师并发槽位1–4不切内容… |
| 1056 | Codewars | 社区道场双账本：kata社区出题8kyu→1kyu→dan段位，判定与解法全免费，Red $5/月·$24/半年·$40/年只卖统计去广告徽章不锁一题、30天退款… |
| 1057 | The Odin Project | 免费地图作品当证书：2013创办只做全栈Web一条线，Foundations 5项目后二选一——Full Stack JavaScript 7课121节30项目、Full Stack Ruby on Rails 8课156节44项目（连Foundations共35/49项目），课文送读英文文档、项目本地从零搭推GitHub部署，无证书无判分无老师无课表官方明… |
| 1058 | CS50 | 名校大课免费开放证书两本账：哈佛最大课CS50的OpenCourseWare版，11周先C后Python再SQL+HTML/CSS/JS、10个problem sets+final project，判定75% correctness(check50)+25% style(style50)且工具链与判分规则全开源公开… |
| 1059 | MIT OpenCourseWare | 整库免费出版不发证：2001宣布2002年50门试点2007年1,800门覆盖整个课表，现2,500+门33学科本科研究生全有，无注册无开课日期无判分无答疑无学分无证书，官方原话知识本身就是回报… |
| 1060 | Khan Academy | 真开免费学校判定不切开卖：2008年501(c)(3)，840+课K-12到大学低年级+SAT备考+Kids，视频练习即时判分教师工具全免费无广告无证书无学分；掌握度五档账本只数Proficient+Mastered、Familiar拿分不计入、档位可降（2026-08口径变更旧百分比不可比）… |
| 1061 | Coursera | 大学商场三柜台：2012 Ng/Koller 创办不自教，200+大学175+行业伙伴摆货，卖凭证（证书）/学位（伙伴大学发证）/管理层（企业席位报表）；免费墙翻转——2025-08 audit 死、preview 生，第一模块免费含判定（4模块课免费25%），助学金口径打架（博客称可免费、现行页第三方读称只打折）且开试用取消申请… |
| 1062 | edX | 名校商场招牌货架已分家：2012 哈佛/MIT 非营利创办，2021-11-16 以$8亿卖品牌网站市场给2U（公益公司），售款进非营利Axim守护Open edX，2U 2024 Chapter 11后变私有… |
| 1063 | Udemy | 课程菜市场谁带客谁拿钱：9万+讲师摆摊29万课/78语种，平台只供摊位搜索收银裁判，证书只是完成记录官方明文非认证；分账按带客三档——自带流量97%、平台带客37%（2021年自然50/付费25混档）、订阅池15%按观看分钟分（25%→20%→17.5%→15%三年连砍四成），均先扣税/平台费/3%服务费，$14.99单平台带客到手$5.38对自带$14.1… |
| 1064 | Skillshare | 创意健身房年卡教练按分钟分钱：2010 纽约创办2014 转会员制，目录约30k课/9k师/425k会员（各页30k/32k/35k与400k/425k打架），每课配动手项目、证书只是完成记录无认证，免费课2021-09-15已结束只有绑卡试用… |
| 1065 | Domestika | 出版社自制+兑换券：2002 西班牙论坛起家、2022 独角兽口径 2,000 门/1,300 师/800 万会员（墓碑数），现官方 4,000+ 门，老师交提案平台审稿派摄制组全包制作、不能自定价，收入预付+版税+联盟分成官方不公开比例（第三方 10–20% 与约 50% 两说打架，$9.99 促销价月赚 $500 需卖 100–500 门）… |
| 1066 | MasterClass | 名人纪录片流媒体顺手卖年卡：2014 创办2015 上线，200+讲师/200+门/3,500+节（均摊17.5节/门）电影级摄制，卖临场感启发不卖判定，英文无中文正门… |
| 1067 | LinkedIn Learning | 职业社交网络的培训部课程打包卖：1995 Lynda.com→2015 LinkedIn 约$15亿收购→2016 微软$262亿收购 LinkedIn→2017 更名… |
| 1068 | Pluralsight | 企业技能体检中心个人窗口顺带：2004课堂培训起家，2019 B2B占billings 86%，2021 Vista约$35亿私有化并合并A Cloud Guru，2024股权减记为零、债权人接管，业务没死资本结构死了… |
| 1069 | DataCamp | 数据技能健身房年卡只练一块肌肉：2013比利时创办，810+课/2,000+小时全数据与AI，短视频+浏览器判分不用装环境，轨道卖不用想下一步；判定三层练习即时判分→测评定级→认证限时考+4小时实操（30天/2次机会/等14天），完成证书是记录认证才是信号；XP只涨不跌永不过期重复刷不给分，streak是押金不是成绩单… |
| 1070 | Brilliant | 互动题海私教免费层按天配给：2012解题社区→付费课程→2026 AI私教Koji，人力三级换软件；数学与编程为核心、数据/科学为辅，概念四件套讲解+动手题+即时反馈+可视化模拟，判定喂排课（skill check收尾/unit check混旧题/个性化打露怯技能/错题Koji复盘）… |
| 1071 | Outschool | 儿童真人小班菜市场：1–18岁直播小班平均约4人+1对1+自定进度+俱乐部，教师自定价平台抽30%拿70%（建议价$18–21/生/时，四人班时薪$50.4–58.8，班额即杠杆），无资格证要求但身份验证+背景审查年续+每课人工审+开课露脸check-in，凭证只解锁charter/ESA公共资金生源；教师只收美墨加澳新韩西英八国常住者，大陆无格子… |
| 1072 | Varsity Tutors | 托管式家教公司不是菜市场：平台定价派单收钱，教师独立承包商按合同价$18/时起、同一学生连上递增至$40（客户时价$67.25时教师拿26.8%→59.5%），家长看不到完整价目须打销售电话… |
| 1073 | Chegg | 作业答案自动售货机被免费AI拆投币口：Study $15.95/月、Pack $19.95/月（贵25.1%）卖1.3亿+存量问答库与分步解答，学期$63.8/$79.8、订满年$191.4/$239.4、预付不退款；真人专家答题项目2026-03-18已关、旧答题赚钱教程墓碑… |
| 1074 | Course Hero | 同学原件库按月配给解锁：Premier 年付$119.40摊$9.95/季付摊$19.95/月付$24.95（月付2.51倍、只用一学期季付+月付$84.8更省），每月30 unlock不滚存、用满单价$0.33只用3个$3.32、额外零售$3/个贵9倍；传10份材料换5 unlock（30天过期、换满月配额要传60份），上传赚钱2025-08已取消… |
| 1075 | Quizlet | 同学牌组图书馆翻卡免费考试收费：2005年15岁创始人为法语考试自制、2007公开、自举盈利十年，2020 C轮估值$10亿后无新定价轮创始人同年离开；规模三本账打架（9亿+sets/6000万learners摊15副 vs 商店文案7亿/3亿摊2.33副 vs 旧快照5亿），护城河是二十年存量牌组考前夜搜到现成… |
| 1076 | Brainly | 全校作业互助黑板积分当代币AI当值班老师：2009波兰Zadane.pl起家扩35+国家本地站、未核到中文站，2020 D轮$8000万累计融资约$1.5亿；规模三本账（2019年1.5亿月用户/2020招牌3.5亿用户/官方曾报2亿月学习者，2025欧盟月活约550万仅招牌1.6%）收入不披露第三方估计打架不进预算… |
| 1077 | Kahoot! | 全班抢答大屏房间人数就是价目表：2012挪威NTNU起家2013公开，2021估值峰值约$70亿→2023高盛财团$17.2亿收购2024-01退市，集团收入2025年$2.039亿+6.8%员工约512；140亿参与者是2013以来非唯一人次、近12月1000万教师开局才是活跃口径；学生PIN免注册进场、组织者付费… |
| 1078 | Gimkit | 答题赚钱再买升级免费墙切模式不切人数：2017高中生学校项目起家2019-05自报300万月活后无披露、小团队自筹；答对发游戏内现金买升级道具滚雪球、2D模式答题换能量弹药、Smart Repetition错题加权常开… |
| 1079 | Blooket | 答题抽盲盒免费60人切判定深度：2018特拉华高中生Ben Stewart厌倦答错出局起家、兄弟Tom管运营、LLC私有自筹无公开投资，落后者翻盘是设计哲学（Gold Quest宝箱可抢可换末位一箱登顶）… |
| 1080 | Nearpod | 老师控场互动课件台免费墙切人数存储：2012南佛罗里达三位阿根廷移民创办，2019收购Flocabulary，2021-02 Renaissance约$650M全现金收购（媒体转述官方未公布价），个人档是学校报价合同的获客漏斗… |
| 1081 | Seesaw | 孩子成长相册+家长窗户：PreK-6拍照录音视频画画交作业不用打字、家长实时看作品私信老师100+语言翻译，跨学年作品集连续性即留存；2026-06-30免费Starter收紧为1活跃班/35学生/1教师/35活动/每帖5多媒体（新号60天Premium试用无限活动+无限AI Credits后落回），墙切增量不切存量既有内容不删，墙外切多页/PDF只读首页/… |
| 1082 | ClassDojo | [笔记](github-classdojo/README.md) |
| 1083 | Remind | [笔记](github-remind/README.md) |
| 1084 | ParentSquare | [笔记](github-parentsquare/README.md) |
| 1085 | TalkingPoints | [笔记](github-talkingpoints/README.md) |
| 1086 | Google Classroom | [笔记](github-google-classroom/README.md) |
| 1087 | Canvas LMS | [笔记](github-canvas-lms/README.md) |
| 1088 | Moodle | [笔记](github-moodle/README.md) |
| 1089 | Blackboard | [笔记](github-blackboard/README.md) |
| 1090 | D2L Brightspace | [笔记](github-d2l-brightspace/README.md) |
| 1091 | Schoology | [笔记](github-schoology/README.md) |
| 1092 | Edmodo | [笔记](github-edmodo/README.md) |
| 1093 | Turnitin | [笔记](github-turnitin/README.md) |
| 1094 | Grammarly | [笔记](github-grammarly/README.md) |
| 1095 | QuillBot | 改写店免费墙切单次长度不切次数：免费每次125词2模式不限次数（1000词切8次、3000词切24次，墙是摩擦），Premium月付$19.95/季付$39.95/年付$99.95摊$8.33（年付省58.2%回本5.0月、只用一学期月付反省$20.15、促销价打架认结账屏），9模式+自定义、摘要1200→6000词、查重仅Premium 25000词/月… |
| 1096 | WolframAlpha | 计算柜台免费给结果收费给过程：Basic 登录免费无分步解，Pro 年付 $60（月付 $9.99，年付省49.9%回本6.0月、一学期月付 $39.96 更省）卖分步解+2倍时长+2MB上传，Premium 年付 $99 贵65%只换3倍时长+5MB是配给加价… |
| 1097 | Symbolab | 分步老师免费讲几步收费讲全程陪聊：500+计算器预代数到微积分外延物理化学金融，拍照/扩展截题/自然语言入口，界面含简体中文13语；免费给基础步骤（实测样本完整步骤未登录可见）但升级屏把完整步骤列 Pro 权益、免费额度不公布墙靠实测，Pro 卖完整步骤+AI对话Symbo+练习测验+去广告+云笔记本，文字题免费接不住靠付费AI… |
| 1098 | Photomath | 拍照老师分步免费画图收费：扫印刷/手写/应用题或智能计算器输入给分步解答多解法，只有手机平板无网页桌面 API；Basic $0 含扫描+计算器+分步（核心符号数学分步宣称永远免费无题量上限），Plus 月付$9.99/年付$69.99摊$5.83省41.6%回本7.0月（一学期月付$39.96更省、另有6个月档价只在应用内）卖可视化辅助+how/why深挖… |
| 1099 | Socratic by Google | 免费答疑台被母公司吸收进相机：拍题/语音/打字→OCR→AI预测概念→路由讲解视频与1000+学科指南，路由器不是老师；全程$0无柜台，创始人明文没信用卡的高中生做不成大生意、变现被收购绕开；$7.5M融资/50万学生每人$15收入为零，独立形态单位经济不成立只有大平台生态浇筑成立… |
| 1100 | 一千一百站综合（SYNTHESIS-1100） | 1051–1099 编程/在线课程/教育平台收成选型定版：四十九家零引入常驻，我们已会写脚本无考试/课堂/学区主体自己的项目仍主线——判定是教育最稳定收费点（免费给内容收费给判分/过程/核验/信号，反例靠捐赠/名校/巨头补贴）、付费人身份定形状（学生/家长/教师/学区/雇主/捐赠六种钱包、使用者常非付费人、Edmodo一亿注册无付费人关门）、存量库被生成贬… |
| 1101 | YNAB | 信封派活法方法免费执行器收费：只分配已有钱每元派活归零、真支出摊月存沉没基金、超支挪信封不透支、Age of Money 花多少天前赚的钱；年付 $109 摊 $9.08/月付 $14.99 订满年 $179.88 省 $70.88 回本 7.3 月，无免费层官网 34 天试用不绑卡、大学生免费 365 天、一份订阅最多 6 人拼满摊 $18.17/人/年… |
| 1102 | Monarch Money | 全家账户一张总账桌观察派：银行/卡/贷款/投资/房产/加密全聚合自动分类+现金流+净资产+目标，纯订阅无广告明文不卖数据反Mint模式；Core $99.99/年或$14.99/月订满年$179.88省44.4%回本6.7月，Plus $199.99/年仅年付恰2倍加预测/生意账/Morningstar基金分析/遗嘱，无免费层7天试用绑卡… |
| 1103 | Copilot Money | 苹果生态私人财务管家观察派精装版：16,000+美国机构聚合（Plaid 主+Mastercard/MX/Akoya 补位+Apple Card 等直连 OAuth）AI 自动分类学纠正+预算结转+净资产+Amazon 逐笔对账，Money Assistant 改账先批准，官方明文不卖数据不训练外部 AI；单计划全含无免费层，1 个月试用绑卡自动转付费… |
| 1104 | Rocket Money | 代办派观察免费动手收费：免费层列订阅账单，Premium 自选价通常 $7–14/月（功能与付价无关、付 $14 比 $7 多 $84/年纯捐赠）真人代退订 2–10 天+无限预算+净资产+自动储蓄，Premium+ $15/月+税加 Rowan 短信 AI+账单谈判免成功费… |
| 1105 | Empower | 免费体检大厅楼上私人医生按身家抽成：Personal Dashboard 全工具 $0 无最低（净资产/退休规划/组合分析/预算/储蓄还债应急金）是获客大厅，Personal Strategy $100k 起 0.89%/年、$250k 专属顾问、$1M Private Client 前 $300 万 0.79% 次 $200 万 0.69% 次 $500 … |
| 1106 | Kubera | 固定年费账房只看账不碰钱：Essentials $250/年（2组合/2用户/1GB文档/AI 5000次/日）、Black $2,500/年卖多实体结构（嵌套组合/所有权标签/专人服务），无免费层无月付、14天全功能试用… |
| 1107 | Actual Budget | 自己家抽屉里的信封账本邮差只送信：预算SQLite在自己设备、只分配已到手的钱每一元派工作、超支滚入下月；软件全免费无官方托管无账号，同步服务器自托管$0或PikaPods约$2/月（年$24）、可开E2E但银行同步token存服务器不在E2E覆盖内官方明文… |
| 1108 | Firefly III | 自己书房里的复式账房账本锁在自己服务器：每笔钱来源去向双账户对账、预算只管支出收入不回填、存钱罐贴目标但官方明文不扣余额不阻止消费、订阅只追周期支出不自动更新预算、规则引擎自动分类；软件$0无官方托管无付费档，Docker形态本体+数据库+cron（+导入器）件数重… |
| 1109 | Maybe Finance | 装修精美的样板间开发商跑路后图纸免费公开：净值曲线+资产负债表回答四问、转账一等公民不进预算、一次性支出排除出平均、AI聊天与API；两次消费端失败（2021-22版2023关停、开源重做+托管版2025归档），54k stars冻结在归档日证明好看不证明活着；银行/行情数据商是真命门，Synth行情随公司停摆、大陆无Plaid直连只能手动/CSV… |
| 1110 | Sure Finance | 开发商跑路样板间被住户自治续建：自托管全功能$0（Docker四件web+Sidekiq+Postgres+Redis，512MB起开AI要1GB，stable认标签，性能问题官方明文）… |
| 1111 | Lunch Money | 独立小店自选价锁价账本：月付$10年化$120、年付滑杆自选$60–150默认$100全功能不分档（滑杆顶比月付贵25%纯打赏）、30天试用不要卡无免费层；价格锁定订阅不断永不涨但暂停即作废（暂停无限期未用转信用数据不删、期间看不到数据）；预算不设方法论自定义周期每类目自选滚存、规则引擎自动分类拆分打标、160+币种按当日历史汇率折算… |
| 1112 | PocketSmith | 把未来余额钉在日历上的天气预报员：预算即日历事件逐日预测账户余额，分档卖望远镜倍数（免费6个月/Foundation10年/Flourish30年/Fortune60年）… |
| 1113 | Quicken Simplifi | 老字号账房云端分号：Spending Plan 收入减账单/计划支出/储蓄目标/其他支出实时算本月还剩多少+日均可花额，计划外单独成段、未花完可释放回可用额，向前规划12个月；Projected Cash Flow 按提醒逐笔投影余额；14,000+美加机构、投资TWR/IRR、退休规划、Watchlists… |
| 1114 | EveryDollar | 教派的记账本方法免费发自动誊账收费：零基派活收入减计划等于零、嵌 7 Baby Steps 与债务雪球（最小余额先还不看利率买动量）；Free$0永久（无限类目手动记账沉没基金拆分到期日真人客服，方法完整劳动自付）、Premium年付$79.99摊$6.67月付$17.99订满年$215.88年付省约63%回本4.45月只用3月月付反省，墙切银行连接（Mas… |
| 1115 | Goodbudget | 全家共用一排纸信封免费给20个收费拆上限：收入先分信封、花钱扣信封、超支从别的信封挪，Household为单位多设备同步；免费层10常规+10年度/目标信封（分开计数）、1账户、2设备、1年历史、债务信封不限量，不设期限不要卡… |
| 1116 | Spendee | 一串彩色钱包挂钥匙扣、银行自动记账单独收费：钱包为基本单位各币种各余额、Overview 折算总盘；Free$0 手动记账1现金钱包只有总预算CSV限30/90/365天，Plus$2.49/月$27.99/年无限钱包预算标签+共享钱包+Excel导出，Premium$6.99/月$35.99/年加银行连接9,000+家36国（Salt Edge/Plaid… |
| 1117 | 随手记 | 老字号百货账房记账免费出口收费：个人/家庭/生意账+40种情景模板+多人角色权限+预算资产负债，功能这排最全；免费给记账云同步报表，墙切广告（免广告¥12/年单独卖）、高级功能（Excel/CSV导出在内，免费看视频试用）、神象云增值（香蕉贝1:1，月卡包月¥28/包季¥72/包年¥273）… |
| 1118 | 鲨鱼记账有限公司） | 三秒钟速记街边小摊价目表眼花缭乱：极简流程+备注智能提示+小组件+提醒消灭入口摩擦，云同步招牌；免费含广告标识符跨 App 追踪，免广告包年¥12单独卖；价格迷宫同为12个月VIP自动续费¥119/非自动¥98/描述文案¥148墓碑，24个月一次买¥118比12个月自动续费还便宜1元摊¥4.92/月，7天¥1/30天¥4试吃档… |
| 1119 | 钱迹 | 三无小店账本免费自动誊账收费：无广告无开屏无理财，云同步/支付宝微信导入/Excel导出含图片全免费出口不设墙，多账本共享账本年/月预算日均动态多币种100+；墙切 AI 自动记账（截图/快捷指令/支付App页面识别，免费试用后转VIP，准确率随支付App改版漂移）… |
| 1120 | 一木记账 | 对着账房说一句话他替你填表：语音/一行字「午饭32」自动填金额分类账户时间、语音快捷指令不开App、截图交快捷指令识别、自己AI读图一键导入，卖录入摩擦消除；无广告不推理财，隐私标签联系信息关联/位置诊断不关联；信贷分期还款提醒多资产桑基图20+小组件多人账本功能意外全… |
| 1121 | Timi时光记账 | 时间轴日记账本三张卡拆开卖：账按时间线组织拍照备注、翻账像翻相册，卖好看所以坚持；免费记账统计含广告与位置追踪标签；去广告月¥8/年¥28/三年¥68（回本3.5月）、导出与导入各月¥3/年¥12/三年¥18，三卡全买年付¥52、三年摊¥34.67/年、全月付年化¥168；出口收费与钱迹出口免费正相反、离开交¥3过路费… |
| 1122 | 挖财记账 | 老账房换AI招牌：语音/识屏敲背/微信支付宝银行Excel批量导入智能分类/周期自动入账，底子多人共享账本+免费云备份同步+29种报表+资产负债+多周期子预算；AI积分第二货币每日登录领、另售计量；会员基础/标准/超级三档，标准包月¥6包年¥48省33.3%回本8月、两年¥68摊¥34/年，超级¥16/¥98省49%回本6.13月、两年¥168摊¥84/年… |
| 1123 | 网易有钱 | 大厂自动誊账铺停运墓碑：同步信用卡/借记卡/支付宝账单宣称满足80%记账需求+自动去重拆分+手动补现金，支持随手记/挖财导入，资产记录+资金日历还款提醒；VIP连续包月¥5年化¥60；死因是同步接口持续维护成本+大厂金融战略撤退，停运后登录即砖、导出窗约94天敦促导出删数据；现行商店「记账有钱」为个人开发者蹭名与网易无关 |
| 1124 | 薄荷记账 | 截图誊账员兼投资账房：账单截图一秒识别分类+一键导入各平台账单，共同记账实时同步，投资账认真（基金定投按交易日/申购赎回发起与确认日分开/费率4位小数/确认天数自动获取），预算自定义周期智能结转；隐私标签未关联数据比同排跨App追踪干净一档，云同步账在云端、导出权益未公开… |
| 1125 | 口袋记账 | 口袋里塞了本账还夹理财小报：2秒记账+信用卡支付宝账单导入+多账本场景隔离+借条欠条人情台账+资产余额展示，另塞理财大V每日观点内容频道，含广告与UGC、诊断数据跨App追踪；可导出Excel但墙内墙外未明文；连包月¥16首月¥9、连包年¥88省54.2%回本5.5月，非自动VIP同名多价6月58/68、12月88/98认结账屏… |
| 1126 | 极简记账：日常・旅行・分账 | 安静手帐免费写收费卖报告：日常/旅行/共同三账分开、语音三秒离线、多币种锁汇率分账一键结算，免费层完整（各账本1本/账户1个/导入免费无广告），墙切数量/报告深度（免费看前段）/出口备份（导出CSV/JSON/PDF与iCloud手动备份付费）；数据本地SwiftData不上传但本地≠出口自由，取消不删转保管态老用户锁价，仅iPhone… |
| 1127 | 百事AA记账 | 一桌人结账员兼AI誊账员：多账本个人/共享/AA/借贷+模板、多人实时同步成员权限账户单独授权，分摊均分/比例/份额/指定金额/明细五法自动生成结算方案、收入分账、报销可选计入支出；AI语音文字截图票据批量生成账单+财务诊断+旅行行程手帐，导入微信支付宝导出Excel/PDF/图片墙内墙外未明文、免费墙不全公开；多币种自定义汇率、云端加密+微信小程序恢复… |
| 1128 | Splitwise | 朋友间的公共账房免费记账收费拆日限：组账本四种分法+Simplify Debts净额结算（重排谁付谁总余额不变多币种各算）免费是真招牌，2026-10免费Itemize扫码认领菜品先美英；墙切录入频率免费每天4笔按记账人算不按组（四人合计16笔、重置时刻不公布）+广告，票据扫描逐项/币种转换/图表/搜索/默认比例在Pro、连卡导入仅美国… |
| 1129 | Settle Up | 旅行团公共账房免费不限笔数靠广告：组账本均分/权重（情侣份额2）/多人付款/收入负支出/离线同步/链接二维码邀请成员是名字非账号/全币种汇率/最小转账/CSV免费导出，墙切舒适证据十项（去广告票据照片分类周期未来交易催付批量汇率Excel图表）… |
| 1130 | Tricount | 银行买下账房账本免费柜台收费：官网明文免费无广告不限量、无订阅无内购、组与支出不限（组50人第三方口径）、不等分多币种换算离线同步票据照片付款请求 Splitwise 导入、1分精度净额最小转账… |
| 1131 | Honeydue | 小两口透明玻璃账房每人拉窗帘：逐账户三档可见（余额+交易/只余额/全关）+单笔消费可隐藏，隐私粒度这排标杆；预算只是类目月限额+75%预警+账单提醒+交易聊天分账；Plaid 连接 20000+机构五国（美加英西法）凭据存 Plaid、无文件导入、仅移动端、币种 USD/CAD/GBP/EUR 大陆无直连… |
| 1132 | Zeta | 真开一家共同银行规模不够被巨头收编关门：共同账户+个人账户并存、每人一卡后扩全家5人含13+青少年、信封三段账单预留/目标/可花、交易留言、Concierge；免费核心无月费无透支无最低余额，VIP APY 1.94%（2025-01-01口径5000年息97），Zeta+价目教程多口径打架官方价随关停消失… |
| 1133 | Acorns | 零钱罐装自动投币机罐子按月收租金：Round-Ups 消费取整满$5从支票账户划走投分散组合（倍数2x–10x、自家卡实时投，官方平均零钱$57/月累计约$800），全家桶 Invest/Later IRA/Checking（合作银行FDIC）/Emergency Savings APY3.82%/Early孩子托管/Earn购物返投/小费码自动投… |
| 1134 | Stash | 碎股杂货店改收全场月票：$5 买碎股数千只股票 ETF、四交易窗口明文不做日内，旧 $3/$9 档已墓碑现只有 The Stash Plan $12/月或 $108/年省25%无免费层，含经纪/IRA/托管/银行/Stock-Back卡/指导/1万寿险… |
| 1135 | Robinhood | 免费交易柜台订单流和现金替你付账：美股/ETF/股票期权$0佣金$0合约费、碎股$1起无最低，收入在PFOF返佣（官方明文激励路由给付费方，第三方读606股票价差12.35%/期权$0.15–1.20张）+保证金利息+证券出借分成+现金扫息差… |
| 1136 | Webull | 同款免费柜台工资条印在财报上：美股/ETF/股票期权$0佣金$0合约费（传统$0.65/张），2025收入$571M中PFOF订单流返佣$304.1M占53.3%、利息27.0%，非美市场收佣金同App不同账… |
| 1137 | Fidelity | 全能老钱庄资产薄费养免费：券商+基金+最大401k记录管理+顾问+清算行一体，收入/AUA约0.209%自管只占39.4%；线上美股ETF期权$0佣金碎股$1起转出$0电汇$0，收费面期权$0.65/张少数ETF$100服务费非自家交易费基金$49.95闲置小账户残值费最高$5/季… |
| 1138 | Charles Schwab | 折扣老祖宗现金息差养免费：线上美股ETF$0佣金$0门槛碎股$5起4000+免申购费基金部分转出$0，收费面期权$0.65/张期货$2.25/张OTC$6.95人工+$25全量转出$50换汇加价最高3%… |
| 1139 | Vanguard投资者 5000 万+；官方口径认 investor.vanguard.com 费用页与 corporate 新闻稿/facts 页当日直读） | 顾客合股食堂利润不分红直接降价：基金拥有 Vanguard、投资者拥有基金，无外部股东；平均费率两口径 0.07%（2025 全年）/0.06%（2026-02 降费后），行业平均官方 0.44% 与 Morningstar 0.32% 分母不同，每万年费 $6 vs $44，30 年拖累差约 $7,582，两年降费预计省约 $6 亿为估算口径… |
| 1140 | Betterment | 机器人管家按目标分抽屉：每 goal 独立股债配比，Core 全球 ETF 自动再平衡+股息再投+TaxMin 选批次+Tax Coordination 跨账户资产位置，税损收割扫描浮亏换替代 ETF 管 wash sale、亏损抵利得再抵每年 $3,000 普通收入余下结转，官方明文主要是递延非免除… |
| 1141 | Wealthfront | 现金柜台养活机器人管家：FY2026 现金管理约占收入74%投资顾问约25%，招牌 APY 是获客与息差引擎；旗舰 Portfolio 0.25%/年最低$500（$15k年费37.5官方月例3.18为31天口径、$100k年费250）ETF费率另算全包约0.28–0.32%，无开户提现关户转出费出口免费… |
| 1142 | SoFi | 贷款柜台长成的全能银行：分部 Lending $1.849B 占 51.2%/Financial Services $1.542B 占 42.7% 同比+88%/Technology Platform $450M 占 12.5%（Galileo+Technisys 卖系统给同行，分部含内部收入占比和>100%），人均产品 1.48、人均存款约 $2,747 … |
| 1143 | Ally | 车贷老厂开的纯网银行：分部 Automotive Finance 占净收入 70.4%/Insurance 21.8%/Corporate Finance 6.8%，2025 卖信用卡停房贷回归本体，户均零售存款约 $41,000… |
| 1144 | Marcus by Goldman Sachs、2024-03 GreenSky 售 Sixth Street 财团、2025 GM 卡转 Barclays、2026-01 Apple Card 宣布转 JPMorgan；官方口径认 marcus.com 储蓄/CD/推荐页与站点条款 2026-12-25 核对，退出时间线认 10-K 转述） | 投行撤了消费贷存款柜台留下了：条款明文产品只剩在线储蓄+CD+金融教育，无支票无卡无贷款无投资；储蓄 APY3.75%（2026-12-25浮动）无费无最低无直存开关无档位、招牌价即常态价比 Ally 高0.40个百分点1万年差$40，宣传8倍全国平均认 FDIC 分母，推荐 boost 双方+1%三月1万只多$25… |
| 1145 | Capital One | 数据算命的信用卡庄家买下支付网络：FY2025 净收入 $53.4B 分部信用卡 74%/消费银行 19%/商业 7%，净利息收入占 80.3% 赚息差不赚手续费，信用拨备 $20.7B 占收入 38.8% 含 Discover 初始拨备约 $8.8B，存款 $475.8B 资产 $669.0B 卡贷 $279.6B… |
| 1146 | Chime | 工资柜台不收月租刷卡返佣替你付账：瞄准年入3.5–7.5万美元工薪层，无月费透支费最低余额费，存款牌照租 The Bancorp/Stride 两家小银行；2025收入$2.19B活跃会员950万、2026Q3收入$718M活跃1090万ARPAM$270，支付收入占61.9%（2024约八成）平台收入 MyPay/Instant Loans/即时转出摊薄… |
| 1147 | Current | [笔记](github-current/README.md) |
| 1148 | Dave | 发薪前垫钱柜台打赏改明码标价：ExtraCash $25–500 透支式预支 few qualify for $500、无利息滞纳金信用检查、CashAI 看现金流定额；FY2025 放款约$7.6B平均额$205、营收$554.2M净利$195.9M、服务收入占92.4%钱全从会员赚（Chime返佣养免费正相反）、每放$100收$7.29净变现率4.8%… |
| 1149 | EarnIn | 已挣工资提前柜台打赏+加急费养免费：Cash Out 上限官方两口径 $200/天、$1,000/周期（Cash Out 页 $1,500 连直存提额），新客实际 $20–100/天… |
| 1150 | Brigit | 垫钱柜台卖月票免费通道藏邮件：Instant Cash $25–500（缅因$25–250）非追索无利息无打赏无滞纳金不查信用，发薪日自动扣回可延期，资格账户满60天+同源直存3笔+Brigit Score≥40，官方平均垫款仅$72招牌折扣约七分之一… |
| 1151 | MoneyLion | 垫钱柜台开进金融超市货架还租给别人：Instacash 外部最高$500/Spend直存最高$1,000但单次限$100/$200、起步可低至$10/$50，标准免费只打自家 Spend，Turbo 内部7.5%封顶$14.99/外部9%，$100垫14天年化形状195.5%/234.6%，Turbo拿满$1,000拆5笔费$74.95… |
| 1152 | Cleo | 会吐槽的 AI 管家靠月票和加急费结账：免费聊天/预算/吐槽做留存，Plus$5.99/Pro$8.99/Builder$14.99 三档月票卖垫款入口/信用分/Thread Bank 储蓄/WebBank 担保卡，Mobile 捆绑档增量$40–45 是运营商货架… |
| 1153 | Klover | 广告公司开的垫钱柜台积分是数据收购价：2021 A 轮$60M 报150万用户、2022 B 轮$25M 报350万+，数据经关联方 Attain 卖广告与金融机构伙伴，2026-12 宣布 BNPL 产品 Dap… |
| 1154 | Albert | 真人管家换AI月票涨到这排最贵：Standard$19.99/月年$239.88、Genius$39.99年$479.88、Family同价$39.99覆盖5人摊年$95.98/人，30天试用自动续费不退款、旧随心付与$14.99墓碑；取消=停用账户须先Savings/Investing清零卖光投资、关户再清Cash还垫款… |
| 1155 | FloatMe | 小卖部赊账本月租进门邮件侧门免费：Float 最高$200、首次$10–100（博客旧文$10–50认现行上架页）、平均$58仅招牌29%，一次一笔无利息无滞纳金不查信用不上报非追索；会员$6.99/月年$83.88自动续费含订阅管理/信用监控/低余额提醒，首扣注册后第6天起首个周五、取消须App内或邮件删App不断费、费用一般不退可追收往月费… |
| 1156 | Tilt | 改招牌的垫钱柜台顺带搬进信用卡货架：客户500万+累计放出$16B+（公司口径），牌照全租（授信FinWise/信用卡WebBank/银行nbkc）；垫款$10–500无利息无滞纳金不查信用不上报不催收、发薪日自动扣回，2026Q3新客平均offer$96仅招牌19.2%、老客$178占35.6%… |
| 1157 | Self | 自己借钱给自己中间商抽利息卖记录：Credit Builder Account 钱锁银行CD按月还款上报三局期满拿回，24月四档$25付600回511利息89 APR15.92%/$35付840回717/$48付1152回985/$150付3600回3069利息531，真实价=利息+admin$1–5约占总付14.5–14.8%、最小档折合月$3.71买记录… |
| 1158 | Kikoff | 自家小卖部赊账买电子书按月还款给征信局看：Credit Account 只能在 Kikoff 商店消费 APR0%无年费滞纳金不查信用无押金，三档月费买上报额度 Basic$5→$750/Premium$20→$2,500/Ultimate$35→$3,500，12月期自动续年$60/$240/$420到期不返还官方明文非credit builder loa… |
| 1159 | Cred.ai | 借记卡身体信用卡户口本管家后台结清：Unicorn Card 与存款账户均 WSFS Bank 发行、cred.ai 代理服务商技术层，另做大组织白标卡（星巴克 SIREN 样本、Pro 不对公众）；每笔消费冻结等额存款 Frozen Funds 不可取不可质押，Safe Spend 算法按余额实时算超额拒付，刷的是已有钱… |
| 1160 | Grow Credit | 把订阅账单过一遍信用卡的桥桥上收月票：虚拟卡只能刷白名单订阅/话费（Accelerate 加保险）100+ 服务，月底自动从绑定银行账户扣回全额无利息，上报三局；三档 Build$3.99/月年付$39.99 月消费$17 上报$204、Grow$6.99/$69.99 $50/$600、Accelerate$12.99/$129.99 $150/$1800… |
| 1161 | StellarFi | 账单过桥铺子改行发真卡一个招牌两本账：旧会员 Lite$4.99/月年付$45.99上报额度$500、Prime$9.99年付$89.99额度最高$25,000、Premium$29.99无注册按钮，只报Experian+Equifax两局官方未提TransUnion，机制真身利用率分母同$500账单Lite100%对Prime批满2%，暂停不停户取消官方警… |
| 1162 | Boom | 房租流水的翻译官按年收翻译费：绑银行账户认出房租翻译成 rental tradeline 递三局，不造债务不锁钱不赊账；持续上报$5/月按年收$60无月付，只报按时永不报逾期，报 Experian+Equifax+TransUnion，搬家续报含分数追踪7天退款无硬软查… |
| 1163 | RentReport | 近亲翻译官入会费最高货单最含糊：上传签名租约+连金融机构自动验证每月上报，补报当前租约最多24月，房东多数不用参与，无硬查；单一方案$9.83/月+一次性入会费$129.95，月价×12=$117.96疑似年付摊月计费周期官网未写清认结账屏，首年$247.91续年$117.96三年$483.83，入会费占首年52.4%过半是渠道佣金形状（Partner Pr… |
| 1164 | Esusu | 物业买单的翻译官同一服务四个价格：数据走合作物业管理系统集成或租客绑银行只读识别，只报按时永不报逾期，报三局，补报当前租约最多24月含在价内不另收（Boom1162补报$25/Self1157补报$49.95）… |
| 1165 | Pinata | 给IPFS文件雇长期保管员顺带出租AI员工宿舍：Free$0 1GB/500文件/10GB带宽/10K请求/1网关，Picnic$20 1TB/500万文件/500GB/100万请求/1网关+CDN/1agent，Fiesta$100 5TB/1000万/2.5TB/500万/3网关/3agent，Enterprise定制… |
| 1166 | Filebase | 一个仓库两个柜台共池：Free$0 5GB/pin500/1桶/IPFS与S3共池带宽10GB/1网关，Pro$7.50 500GB/pin无限/100桶/IPFS出口250GB超额$0.015/GB、S3出口免费无上限/5网关/IPNS100/Sites10，Enterprise定制SLA… |
| 1167 | Arweave | 一次买断两百年公共档案馆删除键不存在：定价=20副本×200年×当下存储单价（2.6起挖矿数据自估预言机每50块重置），费用20/21进endowment基金1/21给矿工，基金不够协议增发AR并新上传价翻倍，永久兜底是通胀非SLA；假设存储成本长期下降，下降停基金被吃穿，2026-11基金约38.2万AR约$122万weave约393TB… |
| 1168 | Storj | 文件撕80片撒全球闲置硬盘卫星收银：客户端加密→64MB segment→Reed-Solomon 80片任29片还原、100+国家独立节点、11个9耐久；Standard $7/TB·月+出口$7/TB、Advanced $10/TB美国SOC2、试用25GB/30天免卡；三道地板月最低$5非抵扣/最小对象50KB/最小保存30天提前删补收，无请求费… |
| 1169 | Sia | 房东押金租客自管合同的集市：527房东供给8.17PB在用3.27PB利用率40%，文件加密40MiB chunk切10+20=30片任意10还原3倍冗余，indexer记位置修缺片看不见内容，合同锁租客预付+房东SC押金到期proof失败烧押金，3.9%合同资金预留Siafund… |
| 1170 | Swarm | 邮票预付的蜂群档案馆租金预言机浮动：文件切4KB chunk贴 postage batch（depth容量档×TTL到期清走、immutable/mutable两型、容量时长非确定性），邮票钱进 redistribution Schelling 游戏分给质押≥10 xBZZ不可退的全节点（邻里抽锚、承诺哈希判诚实、过期批次钱分赢家），带宽 SWAP 记账支票… |
| 1171 | Filecoin | 补贴盖的仓库帝国出清中：SP押FIL封32/64GiB扇区每日证明领增发，Fil+给验证数据10倍算力使存储价近免费，2026-10-19 Solstice结束补贴后原始容量较2022峰值跌约92%、SP 4044→约517家-87%、一年原始算力2934→1309PiB… |
| 1172 | Akash | 没有价目表的云集市：租户 SDL 写规格与出价天花板、provider 竞价（uact/区块约6秒）、挑 bid 成 lease 后 escrow 逐块扣，链只撮合收银活在 provider 机器跑… |
| 1173 | Render Network | 渲染农场众包版收银台在 OTOY：OBh 统一计量异构 GPU，三档每400OBh Economy€0.60/Standard€1.20/Performance€2.40 同活1x/2x/4x 卖确定性，带宽0.09 credits/GB；顾客付美元95%买 RENDER 烧掉换不可转让 credits、5% 给 OTOY，节点工资来自年度增发两本账… |
| 1174 | io.net | 明码标价包工头：H100 SXM 招牌$2.20/时省 AWS 约68%、PCIe$1.49、4090约$0.18–0.49，但招牌≠可订（2026-09-29 实测自有网络$1.99售罄、最便宜可订$2.60贵31%）、首小时预付不退无持久卷… |
| 1175 | Aethir | 企业销售机房拼盘另雇9万质检员：审核 Cloud Host 裸金属 H100/H200/B200/B300、150+企业客户销售制，H100招牌$1.25/时（托管K8s$1.45编排加价16%、对 CoreWeave$6.16省约80%）其余询价… |
| 1176 | Grass | 把家宽借给 AI 实验室爬公开网页、卖的是住宅 IP 不像机器人：Network Points 真用带宽才给、每日固定池100万分按用量分、Stage2 兑换$0.0049/分全网日工资池标准口径$4,900、桌面5x安卓10x只是权重；Uptime Points 挂机分兑换$0.00000007/分与真干活分差70000倍、10万分=0.7美分… |
| 1177 | Helium | 全民自建无线网：阳台热点拼 LoRaWAN 传感器网+Wi-Fi 手机分流，流量用 Data Credits 付（1DC=$0.00001 只能烧 HNT 生成不可转让，IoT 24字节包1DC、移动按GB），企业美元计价币价波动由烧币量吸收；HIP-138（2025-01-29）IOT/MOBILE 收回 HNT 直发工资… |
| 1178 | Hivemapper / Bee Maps | 全民行车记录仪拼街景：Bee 边开边拍 Map AI 提取路牌车道、覆盖宣称约37%全球道路；原工资 HONEY 上限100亿分配40/20/20/15/5、周增发按 Global Map Progress 分账覆盖80.5%/编辑10%/运营9.5%… |
| 1179 | WeatherXM | 屋顶气象站工资是固定池分蛋糕：硬件 H2 LoRaWAN Network$189/Open$240、D1 Wi-Fi$199/$300、Pulse 4G$810/$1,020，Network 差价$51–210是数据承诺收购价，D1美国订单另约37.5%进口税到手约$274+… |
| 1180 | Onocoy | 厘米级定位批发市场工资增发垫：8,000+站180+国，任意RTCM3/NTRIP接收机入场；客户Data Credits预付1DC=$1不可退12月有效，用量恒定0.15DC/流小时、一站全年1,314DC，RTK平台费20DC/月、STREAM 100DC/月、离线不计费按交付epoch付钱打年许可… |
| 1181 | GEODNET | 屋顶卫星校准仪工资年年减半、货款烧币：认证三频站约$695、22,000+站174国（2026-09项目口径），RTK订阅约$40/月$400/年、Q3 2026收入约$2.8M/150+企业客户（基金会自报未审计）… |
| 1182 | Nodle | 全民手机当蓝牙岗哨、企业为资产定位付钱、岗哨领增发工资：开蓝牙+始终定位扫BLE标签加密上报，耗电官方1–3%/天，成员150万+175国；奖励=在线率×蓝牙可用率×H3覆盖三指标乘积、任一为0全零、同格拥挤摊薄；需求侧亚美元标签（含无电池）按量付费，样板Roole法国100万辆车找回率40%挽回约€900万（官方案例口径），企业收入未公布… |
| 1183 | Pollen Mobile | 全民自建基站花园工资改发美元、花粉币降格礼品卡：美国CBRS免拍卖频段Flower小蜂窝（$999–$10,000+）+Bumblebee验覆盖+Hummingbird eSIM，PCN固定10亿锚定$0.10仅园内抵扣无兑现无市场，激励银行5亿日发30万按PIC分账减半表3,889天超10年，DC $0.50/GB分账80/10/10… |
| 1184 | World Mobile | 真运营商众筹加盟店：公司拿频谱跑核心网卖套餐/eSIM，社区买 AirNode 由本地伙伴托管部署（菲律宾 Frontier $585–$1,950、巴基斯坦 Ember $165 起/Edge $229–$965），工资发美元/稳定币非代币，Frontier 月付恰为售价 3% 四档同倍数毛年化 36% 回本 33.3 个月（官方明文 indicative… |
| 1185 | XNET | 给运营商当分流外包的众筹 Wi-Fi：企业 AP $749–1,295 装进高流量场所，AT&T 手机靠 SIM 凭据自动连 Passpoint，运营商按流量付美元… |
| 1186 | Karrier One | 电信老兵众筹运营商代币两年未出生：社区买 HOTSPOT1（第三方记$290）/Gatekeeper 小基站拼 WiFi 分流与漫游微网，2025-04 与 AT&T 签 Passpoint 分流协议、2025-10 与 Iridium 签 MOU（非商用合同），KNS 手机号即钱包、2026-06 超级 App（SCION+zkLogin）… |
| 1187 | Dawn / DAWN | 宽带众筹转基础设施贷款行：Validator 扩展在岗1分/分钟满格1440分/天、社交任务15000分=10.4天满格、推荐20/10/5%终身抽成，约20万扩展用户，条款明文积分无现金价值可取消不保证发币；2026-12-23 Coinbase 列入上币路线图公布合约交易未开，兑换表仍 TBA… |
| 1188 | Gradient Network | 160万人装哨兵测网络毕业停发：Sentry扩展<1MB/月测连接延迟，S0 uptime0.25分/10分Tap0.75分，S1 uptime0.15 Tap10分日上限120/节点/IP，推荐10%永续等级加成2-10%跨季不结转反女巫；160万节点190+国16亿连接对商店20万用户三本账… |
| 1189 | Meson Network | 全民闲置带宽挂集市工资发粮票：GatewayX商业节点+GagaNode家庭带宽+IPCola变现，供给多为云厂商VPS余量；2024口径21.6万节点150地区10Tbps+，自述半年收入超百万美元正现金流未审计；矿工静态IP+443端口+20GB，带宽分1500Mb/s封顶信用分上限1000万离线归零，质押提效率… |
| 1190 | Titan Network | 真收入八成分账摊到四百万设备剩九分钱：2021 给 Filecoin 做检索层起步融资约$6.25M，客户报 TikTok/腾讯/阿里/Kling AI 公司口径未审计；扩展/桌面/Android 出借带宽存储住宅IP，Edge 不质押 Guardian 质押，数据中心IP不赚钱… |
| 1191 | Nodepay | 借宽带改行全民答题：原带宽共享扩展与 Grass1176 同族，2025-09 转型预测情报、官方 docs 现只描述答题/转发/出题/活动攒 Signal/Node Points+Score Card，周期末过验证反欺诈按奖池份额兑换 NC… |
| 1192 | OpenLedger | AI回答版税账房：Datanets数据仓库+ModelFactory微调车间+OpenLoRA单卡多租户，Proof of Attribution用DataInf近似估数据对输出影响力权重分推理费，OP Stack EVM L2；2024种子$8M Polychain领投总融资$9.6–15M口径打架，主网2025-11… |
| 1193 | Vana | 个人数据合作社协议费主人直分0：数据导出存个人服务器、加入DataDAO/DLP按贡献证明领数据代币、买家用VANA买销毁换访问；2026-09 Vega后应用授权每读1美分USDC结算分账60%质押者（委托净57运营3）/20%回购销毁/20%生态，数据主人直分0%靠第二层代币… |
