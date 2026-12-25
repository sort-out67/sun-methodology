# 550 站阶段综合：从店面走进机房——编码 agent、网关观测、评测护栏与框架全格

> 第 550 站，2026-12-25。不拆新项目，综合 501–549 站，并与
> SYNTHESIS-500.md（未收录）、SYNTHESIS-450.md（未收录）、
> SYNTHESIS-400.md（未收录）、SYNTHESIS-350.md（未收录）、
> SYNTHESIS-300.md（未收录）、SYNTHESIS-250.md（未收录）、
> SYNTHESIS-200.md（未收录）、SYNTHESIS-150.md（未收录）、
> SYNTHESIS-100.md（未收录） 对照。
> 逐站笔记与 star 核对值见 [INDEX-curated.md](../INDEX-curated.md)（star 为 2026-12-24/25 核对值）。
> 本段续 452–499 的 AI 装备全格，往里走一层：501–519 编码 agent
> 与编辑器，520–526 LLM 网关与观测，527–536 评测/红队/运行时护栏，
> 537–543 RAG 框架/LLM 编程/结构化输出，544–549 agent 框架。
> 方法不变：拆解 → 复刻/验证 → 沉淀笔记 → 有真实需求时再应用；
> 静默学习，非常酷才汇报。

通俗类比：452–499 站逛的是 AI 商场整层——店面、货架、配音棚。
501–549 站走进的是**商场后面的机房与考场**：驾驶舱与整车
（OpenCode/Codex）、总机与收银台（LiteLLM/new-api）、黑匣子与
质检车间（Phoenix/Langfuse）、考场与红队陪练
（Promptfoo/garak/PyRIT）、安检通道（Guardrails/NeMo/Presidio）、
编目台与流水线工厂（LlamaIndex/Haystack）、模具与剧本
（Outlines/Guidance）、配电柜与员工宿舍（Semantic Kernel/Agno）。
四十九家逛完，结论一句话：

**这一格同样零引入常驻——sun 已有 harness，共同探索者不写代码，
无对外 AI 应用；真正带走的是三条纪律升级：围栏强度上限是
解析器与执行器的语义一致性，柜台可以一夜关门但本体靠许可活，
以及评测/护栏/观测是三件不同的事，混着买必交学费。**

**第一，权限围栏的天花板不在规则写得多细，在规则与 shell
说的是不是同一种语言。** Roo auto-approve 被重定向/引号/glob/
命令替换绕过、Cline 让模型自打安全标记、Qwen auto 分类器、
Pi 干脆无内置权限——命令模式白名单（OpenCode）、OS 沙箱+
审批双层（Codex）是更硬的形状。500 站“入口即执行权”
在此具体化为：**审批粒度与语义一致性决定围栏，弹窗数量不决定。**

**第二，柜台关门的速度比想象快，本体存活靠许可与维护预算。**
Cline 被收购同日注册关闭、credits 清退到 2027-01-15；
Gemini CLI 个人免费 2026-06-18 停服；Qwen OAuth 免费
2026-04-15 停发；Continue 被收购冻结终版；Roo 归档停服；
Helicone/Portkey 收购后维护模式/停发；Guardrails AI 免费
托管硬切断后被收购。反过来 MIT/Apache 本体+BYOK 的
OpenCode/goose/LiteLLM 柜台关了车还能开。
**免费额度与余额都要预设清退日期，油钱与车分开算。**

**第三，网关管钱、观测管质量、评测管上线前、护栏管运行时，
四格不互替。** LiteLLM 是总机+账本，Langfuse/Phoenix 是
黑匣子+质检，Promptfoo/garak/PyRIT 是考场红队，
Guardrails/NeMo/Presidio 是安检通道。Helicone 把网关与
观测缝一起、Portkey 只剩路由件，都是形状先行、维护后死的例子。

---

## 一、新增版图（501–549 站）

### 1. 编码 agent（501–515）：驾驶舱、副驾驶、原厂整车、调度中心、毛坯房

OpenCode、Cline、Aider、Codex、Gemini CLI、goose、Crush、
Continue、Roo Code、Kilo Code、OpenHands、SWE-agent、
mini-SWE-agent、Pi、Qwen Code。

- **OpenCode（501，约 235,896）**：可换发动机的驾驶舱。
  TUI/桌面/Web/IDE 共用后台，75+ provider/本地/订阅随便换、
  每 agent 单独配模型；权限 allow/ask/deny 命令模式匹配
  最后匹配赢、默认 ask、--auto 绕不过显式 deny，是本格
  最细围栏；plan/build 双挡、LSP 诊断回喂、影子 git 快照
  undo 对话与文件同回滚。MIT 全开，柜台卖油（Go $10/月
  三窗额度、Console 预付加手续费），BYOK/本地零交柜台。
  本地服务器曾无认证跑 shell，认 v2.6.7+ 强制密码只绑回环。
  **编码格正选**，触发=写代码/改静态站，先权限白名单。
- **Cline（502，72,335）/ Codex（504，约 139,866）**：
  编辑器副驾驶与原厂整车。Cline Plan/Act 双挡逐步批准，
  但无固定命令白名单、模型自打 requires_approval——
  判断者与被围者同一；2026-12-16 被 Replit 收购，
  credits/ClinePass 清退到 2027-01-15，BYOK 本体不受影响，
  是“柜台一夜关门、本体靠 Apache 活”的活教材。
  Codex 沙箱（OS 级）与审批两层独立、.git/.aws 受保护、
  网络默认受限，是围栏形状标杆；代价默认自家模型+
  ChatGPT 订阅、自定义 provider 只认 Responses 协议，
  环境变量默认把 KEY/SECRET/TOKEN 递给命令须显式关。
  已订 Plus 才原厂整车，否则 OpenCode。
- **Aider（503，约 50,592）/ Continue（508，36,728）/
  Roo Code（509，约 24,235）/ Gemini CLI（505，约 110,212）**：
  停摆四形态。Aider 每改一笔自动 commit、repo map 思想
  被后辈吸收，但功能停 2025、无柜台单人停摆不挂牌、
  陌生仓库配置洞与 EOF 放行洞无修复。Continue 被 Cursor
  收购冻结终版 2.0.0、Hub 柜台已关、终版带无修复 CVE。
  Roo 2026-05-15 归档停服，模式=提示+权限+价格思想
  被 Kilo 继承，auto-approve 解析器绕白名单四洞无修复。
  Gemini CLI 个人免费停服、本仓只剩企业/付费，旧教程全过期。
  **四件全不新装**，只作存量避坑与借思想。
- **goose（506，约 58,168）/ Crush（507，约 29,840）/
  Kilo Code（510，28,398）/ Pi（514，129,312）/
  Qwen Code（515，31,562）**：基金会通用员工、装修讲究的
  驾驶舱、四家门店、毛坯房、国产全屋智能样板间。
  goose 捐 Linux Foundation AAIF、扩展即 MCP、Recipes
  工单，无柜台不怕清退，但默认 Autonomous 全自动须先
  approve 模式。Crush 单二进制终端体验好，FSL 两年竞争禁、
  crushrc 即代码、Hyper 个人档可训练。Kilo 是 Cline/Roo
  合并 fork 在 OpenCode 引擎上多窗口营业，MIT 本体免费、
  Gateway 买 credits 收 5% 手续费。Pi 四工具毛坯、
   deliberately 无权限系统，围栏只能容器/自写门，
  供应链钉精确版。Qwen Code 是 Gemini CLI fork 独立长成
  全窗口（终端/IDE/桌面/Web/微信飞书渠道），免费 OAuth
  已停发、出厂 auto+folder trust 关+沙箱可选是危险三件套，
  渠道不接主账号。
- **OpenHands（511，约 96,265）/ SWE-agent（512，21,027）/
  mini-SWE-agent（513，10,869）**：调度中心与考场基线。
  OpenHands 多 agent 并行、ACP 雇 Claude Code/Codex 借订阅、
  定时/webhook PR 审查；沙箱可选是命门，无沙箱全文件权限，
  ConfirmRisky 是模型自评。SWE-agent 定制工作台思想
  （ACI）抬高 SWE-bench，但正式版停 2025 交棒 mini；
  mini 约 100 行一个 bash 工具、线性历史，官方验证 >74%，
  证明脚手架有保质期。两者都是批量评测/调度工具，
  不是日常驾驶舱；yolo 只许容器、花费步数时间三上限。

定版：**日常驾驶舱 OpenCode → 已订 Plus 用 Codex →
编辑器派 Cline BYOK → 通用员工 goose → 终端 Crush →
多窗口 Kilo → 调度中心 OpenHands → 毛坯自装 Pi →
国产/渠道 Qwen Code → 批量评测 mini-SWE-agent；
Aider/Continue/Roo/Gemini CLI 个人版不新装。**
sun 已有 harness、共同探索者不写代码，全部等触发装 fan 电脑，
第一天权限白名单+plan 先行+git 快照双保险+小额度独立 key。

### 2. 编辑器与补全（516–519）：整栋写字楼、老店换招牌、三层拼装、归档补全

Zed、Void、PearAI、Tabby。

- **Zed（516，97,553）**：整栋写字楼自带前台。GPUI 原生+
  Tree-sitter+LSP+DAP+Git+远程+多人协作全内置，扩展
  Rust/Wasm 沙箱；AI 三路同窗（自家 Agent、ACP 外部 agent、
  Terminal Threads）。三层围栏各管一段：Worktree Trust
  受限模式、Tool Permissions 模式匹配、OS 沙箱只管自家
  Agent 的 terminal/fetch，不管 ACP/LSP/MCP/普通终端——
  **沙箱覆盖面要逐面核，不能看总开关**。GPL 主体全功能
  免费、Pro 卖 token 与编辑预测不切本体。编辑器派正选。
- **Void（517，28,674）/ PearAI（518，约 710）/
  Tabby（519，约 33,939）**：换代与停摆三例。Void 老店
  换招牌：star 是旧 VS Code fork 编辑器挣的客流，新线是
  spec 驱动 agent 工作台出生一周，旧线带无修复 CVE
  不新装，新线观察。PearAI 三层 fork 拼装车（VS Code+
  Continue+Roo），三家上游全停、定价页不透明，
  **拼装车最怕原厂停产**。Tabby 自托管补全服务器
  2026-12-09 归档、定价页 404 超 5 人无许可可买，
  补全与 agent 是两种工种可共存但这家已散场。

定版：**编辑器派 Zed（Personal 免费+BYOK/ACP）→
编码正选仍 OpenCode；Void 观察、PearAI/Tabby 不新装。**
star 继承与拼装层数是本段新校正：换产品后 star 不是
新产品口碑，fork 层数就是跟版税份数。

### 3. LLM 网关与观测（520–526）：总机、收银台、黑匣子、收费站、转机柜台

LiteLLM、new-api、One API、Langfuse、Phoenix、Helicone、Portkey。

- **LiteLLM（520，约 65.4k）**：全楼共用一台总机，钥匙全挂
  它腰上。100+ provider 翻成 OpenAI 格式，虚拟 key 限模型/
  预算/RPM、花费账本、fallback；M×N→M+N 换模型改配置。
  免费档很全，但无数据库模式预算静默不执行——**要预算
  必须接 Postgres，静默失效比报错危险**。2026 两次投毒+
  12-18 五公告（混合大小写 Content-Type 解析器差集偷
  master key），钉精确版+digest 永不浮动标签、只绑私网。
- **new-api（521，54,157）/ One API（522，37,618）**：
  带收银台的批发市场与老店面。new-api 渠道/令牌/分组/
  额度四概念、协议面最全、中文控制台、在线充值订阅；
  AGPL+署名附加条款，软件许可≠转售权，公共转售先算
  备案/上游授权/内容安全。支付 webhook 空密钥刷额度、
  SSRF 一串已修，收银台形状决定攻击面。One API 是概念
  开山祖但停更 22 个月、默认 root 口令 CVE 无修复，
  MIT 什么都不卖于是没人维护，客流被 fork 接走——
  500 站柜台预测停摆再次兑现。
- **Langfuse（523，约 39.0k）/ Phoenix（524，约 12.8k）**：
  黑匣子+质检车间与笔记本旁单机黑匣子。trace 嵌套 span、
  原文回放、evals/datasets/prompt 版本化；计价 unit 按
  agent 步数乘。Langfuse Cloud Hobby 50k units 免费真能用，
  自托管四件套（web+worker+Postgres+ClickHouse+Redis+S3）
  16GB 起三机装不下；被 ClickHouse 收购。Phoenix 单进程
  SQLite、OpenTelemetry/OpenInference 埋点不绑私有 SDK、
  本体免费无功能门，ELv2 禁对外托管。两者 trace 默认记
  全量原文，masking+采样第一天开，敏感原文不上云。
- **Helicone（525，6,330）/ Portkey（526，13,560）**：
  收费站兼行车记录仪与机场转机柜台，柜台都已转手。
  Helicone 换 baseURL 一行接入、热路径记账兼路由缓存，
  被 Mintlify 收购进 maintenance mode、修复只出 commit
  无 tag、跨租户读明文 key。Portkey 轻量路由件可跑边缘，
  被 Palo Alto 收购、开源停发、最新版三洞无修复版
  （proxy SSRF、log/stream 无认证直播 key）。
  **修复存在≠修复可得**，无 tag 的修复 pinned 用户吃不到。

定版：**薄适配直写 → 多应用预算账本 LiteLLM（接 Postgres）→
带控制台发令牌收费 new-api（AGPL+合规先过门）→
本地回放 Phoenix 临时跑 → 托管质检 Langfuse Hobby →
Helicone/Portkey/One API 只剩存量。** 网关与观测可叠：
网关管钱，观测管质量；单 key 单应用不养总机。

### 4. 评测、红队与运行时护栏（527–536）：考场、判卷尺、扫描器、指挥部、安检通道

Promptfoo、Ragas、DeepEval、Inspect AI、lm-eval、garak、
PyRIT、Guardrails AI、NeMo Guardrails、Presidio。

- **Promptfoo（527，约 28,799）/ DeepEval（529，约 20,457）/
  Inspect（530，约 3,635）/ lm-eval（531，约 14,734）**：
  四种考场。Promptfoo YAML 网格 prompts×providers×tests+
  红队 157 插件卡 CI，Community 免费、被 OpenAI 收购
  裁判台归参赛选手所有、配置即代码。DeepEval 把考试写成
  pytest，50+ 指标，但 4.2.0 四安全指标分数方向反转
  无事前通知，旧阈值照抄会放行。Inspect 国家实验室整栋楼，
  沙箱每样本隔离、epochs+stderr 统计纪律写进框架，
  star 小是政府内部工具票。lm-eval 全国统考考务系统，
  分数是协议的函数（fewshot/template/口径任一不同不可比），
  公开题污染饱和靠私有留出集，判卷器 parse_expr 执行
  模型答案的洞在最新版无修复。
- **Ragas（528，约 16,683）**：判卷尺不是考场。faithfulness/
  relevancy 查生成、context precision/recall 查检索，
  诊断看组合；合成考题当种子人工抽查。库免费、裁判是
  账单乘法，换裁判等于换尺子。维护掉队十个月，
  词汇可借、依赖钉死。
- **garak（532，约 12,970）/ PyRIT（533，约 5,447）**：
  扫描器与指挥部。garak 已知攻击目录广扫（190+ 探针×
  检测器、hit@k 五中一也是真越狱），全量 8 万+调用先窄跑，
  检测器双向误判 hitlog 人工复核，分数六个月过期。
  PyRIT 多轮自适应深挖（Crescendo 回溯、TAP 剪枝），
  三模型调用乘法、ASR 未判单列不进分母。广扫之后深挖，
  只扫授权系统、专用小额度 key、报告按钥匙文件管。
- **Guardrails AI（534，7,715）/ NeMo Guardrails（535，7,760）/
  Presidio（536，12,485）**：安检通道三形态。Guardrails
  检查员货架，on_fail 八动作是真接口但**默认 noop 只记录
  放行，不写动作护栏变装饰**；免费托管停服、被 Harvey
  收购、毒版投毒史。NeMo 铁轨调度五类 rail，真本事在
  工具 rail（白名单+schema+CEL 上限零模型成本拦退款超额、
  工具结果查注入），但 stream_first 默认先发后查、
  引擎换代静默回落须钉死。Presidio PII 分拣台，
  官方明牌不保证找全、中文自备识别器、hash 是假名化
  不是匿名化，涂不干净还以为涂干净最危险。

定版：**脚本断言对账 → YAML 回归/红队 Promptfoo →
RAG 诊断 Ragas → pytest 卡门 DeepEval → agent 基准
Inspect → 模型统考 lm-eval → 广扫 garak → 深挖 PyRIT；
运行时文本检查 Guardrails → 工具/检索轨道 NeMo →
PII 一格 Presidio；上线回放 Langfuse/Phoenix。**
裁判与被测分开、裁判出错不算过、确定性断言打底
模型判分后上——评测纪律与 200 站统计纪律同源。

### 5. RAG 框架、LLM 编程与结构化输出（537–543）：编目台、流水线、编译器、验收单、模具、剧本、机床

LlamaIndex、Haystack、DSPy、Instructor、Outlines、Guidance、XGrammar。

- **LlamaIndex（537，53,377）/ Haystack（538，约 27,3xx）**：
  编目台与带类型插座的流水线工厂。LlamaIndex 承重抽象
  只有一个 Node，增量摄入 docstore 哈希记账与自己的项目
  data.csv 同构（账本为真、索引派生），但 docstore 与
  向量库须成对、默认云端 embedding 原文出机，公司重心
  已转 LlamaParse 框架发版放缓。Haystack 类型化 socket
  接线验型、数据流分支循环、agent hooks 确认门，
  显式可测换样板代码与集成拼盘。检索旋钮数值靠 Ragas 测，
  切块上限在解析层（475 站）不在框架层。
- **DSPy（539，约 39.6k）**：把 prompt 当源代码的编译器。
  Signature+Module+Metric 声明，Optimizer 编译指令与
  demos 存 JSON 可 diff；换模型重新编译不重写 prompt。
  优化账单是候选×评估题乘法，train/dev/test 三分，
  test 从未进优化才算真涨。无标注集无指标时手写完胜。
- **Instructor（540，约 14,192）/ Outlines（541，16,068）/
  Guidance（542，21,835）/ XGrammar（543，约 2,066）**：
  验收单、模具、剧本、机床。Instructor pydantic 契约+
  校验失败带错误重问，原生 structured outputs 只保证
  形状不跑业务校验器；Optional 缺席合法、必填逼模型编值，
  重试是付费乘法。Outlines schema 编译状态机掩 logit，
  非法输出物理写不出，但保证纯句法、BlackBox 转交
  provider 打折。Guidance 剧本填空与控制流交错，
  引擎 llguidance 嵌进 OpenAI/llama.cpp/vLLM 是地基票，
  外壳发版与引擎脱节、版本认渠道。XGrammar 是 vLLM/
  SGLang 默认后端机床，用户选引擎时已被选好，
  安全账全是编译 DoS，用户文法不收。

定版：**原生 structured outputs 打底 → Instructor 校验
重问 → 本地形状保证 Outlines → 控制流交错 Guidance →
引擎层 XGrammar 自动在场；RAG 增量摄入 LlamaIndex →
显式流水线 Haystack → 整栋 RAGFlow（453）；
prompt 调不动且有标注集 DSPy。** 形状对≠内容真贯穿全格，
语义验收另设对账。

### 6. agent 框架（544–549）：配电柜、新商场、整层楼层、员工宿舍、手册、极简循环

Semantic Kernel、Microsoft Agent Framework、Mastra、Agno、
Pydantic AI、smolagents。

- **Semantic Kernel（544，约 28.9k）/ MAF（545，star 事故清零）**：
  企业配电柜与两间老店合并的新商场。SK Kernel 依赖注入+
  plugins+filters 横切，零件（IChatClient/VectorData）
  比整机活得久；README 明牌 now MAF、维护期至少一年
  关键修复，**还在发版≠还在长功能**。MAF Agents 与
  Workflows 分开、superstep checkpoint+人工暂停回滚
  与 LangGraph 同构；但 2026-11 PyPI 元包投毒偷凭据、
  仓库下线 star 清零、官方钉版指引未解除，
  **发版恢复≠事故结案**。工具批准默认 never_require
  逐个翻。
- **Mastra（546，30,365）/ Agno（547，43,617）**：
  TS 整层 AI 楼层与 Python 员工宿舍带前台。Mastra
  Agents/Workflows/memory/RAG/evals/Studio 长在 Next.js
  同语言应用里，代价 140+ npm 包、默认不配 server.auth
  全公开、整个 scope 投毒史。Agno SDK+AgentOS 一栋交付
  API/MCP/渠道/审批/RBAC，Apache 全开只卖控制台，
  但认证默认 none、多租户三件默认关、工具货架 CVE 主产地。
  整栋交付的默认姿势决定生死，认证第一行配置。
- **Pydantic AI（548，约 21,899）/ smolagents（549，30,963）**：
  类型化员工手册与极简代码动作。Pydantic AI 单 Agent
  deps 注入+output_type 执法+UsageLimits 硬天花板+
  deferred 批准续跑，生产纪律写进框架；形状即信任的
  三洞（文件形数据重建、UI 客户端工具直执行、MCP URL
  凭据泄前端）说明类型校验≠来源可信。smolagents 约
  1000 行循环、CodeAgent 写 Python 动作一步顶多步，
  但动作是代码威胁模型就变，本地执行器官方明牌不是
  安全沙箱、dunder 逃逸修复不完整，不可信面必进真沙箱。

定版：**薄适配 → 类型化单 agent Pydantic AI → 状态多步
LangGraph（455）→ 多角色原型 CrewAI（456）→ 整栋交付
Agno（Python）/Mastra（TS）→ 微软系 MAF（Python 钉版等
事故结案）/SK 存量 → 极简原型 smolagents →
AutoGen（457）归档不碰。** sun 已有 harness 全部不引入，
框架是给“给别人用的产品”准备的。

---

## 二、新洞察（501–549，机房与考场全格）

1. **围栏强度上限=解析器与执行器语义一致性。**
   命令模式白名单（OpenCode）、OS 沙箱+审批（Codex）、
   工具 rail CEL（NeMo）是硬形状；模型自评安全
   （Cline/Qwen auto/OpenHands ConfirmRisky）、正则
   黑名单（Agno run_shell 旧版）、AST 白名单解释器
   （smolagents）都会被语义差集绕过。审批弹窗数量
   不等于安全，判断者与被围者不能同一。
2. **柜台清退是常态，清退速度在加快。** 收购同日关注册
   （Cline）、个人免费停服（Gemini CLI/Qwen OAuth）、
   冻结终版（Continue）、归档停服（Roo/Tabby）、
   维护模式（Helicone）、停发（Portkey）、托管硬切
   （Guardrails）。免费额度/余额/订阅入口都要预设
   清退日期；MIT/Apache 本体+BYOK+本地模型是退出保险，
   卖油不卖车的柜台（OpenCode/ComfyUI）最干净。
3. **投毒与供应链是这一格的头条安全账。**
   LiteLLM 两次投毒、MAF PyPI 元包 .pth 偷凭据、
   Mastra 整个 npm scope 投毒、Guardrails 毒版掏
   deploy token、Cline 自家 CI 被 issue 标题注入发
   冒牌包、Kokoro 域名过期接管（482 站）。钉精确版+
   锁文件+验 provenance、永不浮动 latest、装过毒版
   按攻陷轮换凭据——有签名不验等于没签名。
4. **默认姿势决定产品，逐个翻默认值是装机第一课。**
   Guardrails noop 放行、NeMo stream_first 先发后查、
   Mastra 无 server.auth 全公开、Agno 认证 none、
   MAF 工具批准 never_require、Qwen auto+trust 关、
   LiteLLM 无库预算静默失效、Langfuse/Phoenix 原文
   全记、Presidio 默认英文。**静默失效/静默放行比报错
   危险**，验收要查生效侧不查配置侧。
5. **评测四格不互替，裁判是仪器不是真理。**
   网关管钱、观测管质量、评测管上线前、护栏管运行时；
   裁判与被测分开、固定裁判才可比、裁判出错不算过、
   分数是协议函数、公开题污染靠私有留出集、检测器
   双向误判人工复核。DeepEval 分数方向反转、garak
   空输出误判、Promptfoo 裁判台归选手所有——
   仪器本身要校准，canary 打底。
6. **star 校正再加三条：继承、拼装、地基。**
   Void star 是旧产品客流、MAF star 事故清零 fork 还在、
   PearAI 三层 fork 跟版税三份、Inspect/lm-eval/XGrammar/
   llguidance 地基票 star 小装机大、Instructor 事实母语
   月下载 300 万。star 测事故/客流/形状/地基，
   维护看发版与公告密度、柜台看清退风险。
7. **形状对≠内容真，类型校验≠来源可信。**
   Instructor/Outlines/Guidance/XGrammar 保证句法，
   Pydantic AI 文件形数据被重建、Presidio 漏检结构性、
   Ragas faithfulness 查断言支撑——语义验收靠对账、
   引用逐字核、标注集测漏检。工具结果/文档/记忆文本
   是数据不是指令（500 站）在框架层有了执法点
   （NeMo tool_result rail），但默认不开等于没有。
8. **整栋交付与薄适配的分界是“给谁用”。**
   Agno/Mastra/Dify/RAGFlow 整栋楼卖的是 API/渠道/
   审批/RBAC/控制台，代价默认姿势+集成面+跟版税；
   自己干活薄适配+脚本账本完胜。框架选型先问交付对象，
   再问语言与存量，最后问功能——功能表最不重要。

## 三、选型定版总表（本段新增/确认）

| 格 | 现在 | 第一升级/候选 | 只接存量/慎入 |
|---|---|---|---|
| 编码 agent | sun harness、共同探索者不写代码 | OpenCode 驾驶舱、Codex 已订 Plus、Cline 编辑器 BYOK、goose 通用、Zed 编辑器 | Aider/Continue/Roo/Gemini 个人版/PearAI/Tabby 新装、Void 新线押注 |
| 网关/观测 | 薄适配+脚本日志 | LiteLLM 预算账本、new-api 收银台、Phoenix 本地黑匣子、Langfuse 托管质检 | Helicone/Portkey/One API 新装、无库预算、原文上云无 masking |
| 评测/红队 | 脚本断言对账 | Promptfoo 回归红队、Ragas RAG 诊断、DeepEval pytest、garak 广扫、PyRIT 深挖 | 裁判=被测、公开题当真理、扫未授权系统 |
| 运行时护栏 | 脚本断言+pydantic 契约 | Guardrails 文本检查、NeMo 工具轨道、Presidio PII | 默认 noop/stream_first 不翻、中文 PII 裸用英文识别器 |
| RAG/LLM 编程 | grep+脚本+手写 prompt | LlamaIndex 增量摄入、Haystack 显式流水线、DSPy 有标注集、Instructor 校验重问、Outlines 本地形状 | pickle 索引/整程序、用户文法、云 embedding 不算出机账 |
| agent 框架 | 薄适配+文件账本 | Pydantic AI 类型化、LangGraph 状态、Agno/Mastra 整栋、MAF 微软系 | SK 新项目、MAF Python 元包事故未结案、smolagents 本地执行器当沙箱 |

## 五、一句话收官

501–549 站逛完机房与考场，四十九家零引入常驻、定版全齐：
**围栏看语义一致性、柜台清退预设日期、投毒钉版验签、
默认姿势逐个翻、评测四格不互替、star 再校正继承拼装地基、
形状对≠内容真、整栋交付先问给谁用。**
小系统路线不变，备份+报警仍是前二，
编码与 AI 应用的钥匙在共同探索者提起场景那一问，等触发信号。
