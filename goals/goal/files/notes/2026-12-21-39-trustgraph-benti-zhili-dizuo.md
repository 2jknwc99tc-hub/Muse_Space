# TrustGraph：给AI装一套本体驱动的治理底座

- 记录日期：2026-12-21（北京时间）
- 标题：TrustGraph：给AI装一套本体驱动的治理底座
- 来源：微信公众号 智透圈（原创标注，无独立作者姓名），发布于 2026-12-20 22:33
- 原文链接：https://mp.weixin.qq.com/s/ogxZGAl_Y_-_ZjUzyUa9HA
- 主题标签：本体、TrustGraph、治理底座、GraphRAG、溯源、策略引擎、开源

## 一句话

TrustGraph 不是又一个 GraphRAG 库，而是可自托管的企业 AI 底座：把本体做成整个 AI 栈的约束层——抽取按本体校验、检索按类型过滤、执行按策略放行、答案按溯源回链；工程完成度在同类开源项目中偏上，代价是架构重、版本面乱、社区薄、部分治理能力未完工。

## 关键点（转述，非原文照抄）

1. **开篇定位**：文章以项目 README 的主张切入：模型输出带概率性，但承载它的基础设施应当确定、可控。作者把 TrustGraph 界定为把本体、知识抽取、图与向量存储、混合检索、智能体编排、权限策略、审计溯源、API 与 UI 收进同一系统的开源项目，仓库为 github.com/trustgraph-ai/trustgraph，强调它不是又一个 GraphRAG 库，而是可自托管的企业 AI 底座，差异化押在本体与治理闭环而非检索算法。
2. **基本数据**：星标 3,596、Fork 437、Watch 29；未关闭 issue 23、未关闭 PR 3；主语言 Python，Apache-2.0；创建于 2024-07-10，最近提交 2026-12-18。官方站 trustgraph.ai、文档 docs.trustgraph.ai、镜像在 Docker Hub 的 trustgraph 账号下、配置向导 config-ui.demo.trustgraph.ai。
3. **要解决的问题**：作者转述项目对现有智能体栈的批评：生产环境出问题常源于两点——系统对业务缺乏共同理解（即没有本体），且上下文四散。文档在向量库、提示词在代码、业务规则在工作流工具、权限在 API 网关，出错或泄密时既无法拦截也无法追因。TrustGraph 的做法是把本体、抽取事实、业务逻辑、工作流、提示词、配置、安全策略与审计记录放进同一引擎并统一版本化。六条主张为：本体归用户所有并以开放标准定义实体/关系/规则，用于引导抽取、拒绝违规事实；单一状态源，避免多库同步；本体、数据、提示词、逻辑均可多版本并行以便灰度；答案自动回链原文、页码、本体规则、提示词版本、工作流与策略；权限细到每条事实与每次远程查询，而非网关粗粒度开关；模型与部署自由，支持任意 LLM 与 Docker/Podman/Kubernetes、云或本地。
4. **四层架构**：自下而上：(1) 数据与摄取层——Docling 解析 PDF、DOCX、XLSX、PPTX、HTML、Markdown、CSV 与图片，另含结构化数据与受策略约束的远程数据源；(2) 本体与上下文层——版本化本体、OntologyRAG、免 Schema 的 GraphRAG、BM25+向量+交叉编码器重排的混合 DocumentRAG、可搬移的上下文包；(3) 智能与治理层——ReAct、Plan-then-Execute、Supervisor 三种智能体编排、细粒度策略引擎、本地决策打分、端到端审计；(4) 应用层——REST、WebSocket、MCP Server、SPARQL 1.1、Python SDK、命令行、IAM 与多租户、React 组件库。底层以消息总线解耦（Apache Pulsar 或 RabbitMQ，Kafka 尚在实验）；存储用 Cassandra 存超图、Qdrant 或 Milvus 存向量、S3 兼容对象存储存文档。作者提醒这不是单机玩具，最小环境容器数即达两位数。
5. **摄取与结构化**：Docling 把文件拆为页、段、表、图、块并保留版面与来源位置，抽取环节再决定这些块变成何种知识。仓库有 132 个 OpenAPI/AsyncAPI 规格，把文档流、查询、集合管理、IAM、导入导出写成契约，便于二次开发。
6. **本体如何约束抽取**：与把本体当说明书的项目不同，TrustGraph 让本体进入流水线：抽取时以本体子集构造提示词，产物须通过类、属性、domain/range、子类关系校验，不合规者不予落库。理由见其 docs/tech-specs/ontorag.md：无约束抽取易产生互相不一致的三元组，OntoRAG 以向量相似度为每个文本块动态选取相关本体子集再约束产出。标准支持包括：RDF（含 RDF-star 与命名图，支撑超图、跨维关系、版本、流程、语言标签与数据类型）；OWL/RDFS（版本化类与属性及抽取校验）；SHACL-AF（策略化查询过滤与远程取数治理）；PROV-O（抽取血缘与查询推理轨迹）；SPARQL 1.1（跨命名图查知识、逻辑、配置、溯源、策略）；Turtle/Trig/N-Quads 导入导出保留命名图；MCP 做智能体集成。
7. **三种 RAG**：三者内建于同一份数据、可同时运行，区别在上下文形态：Document RAG 靠向量相似度、上下文为孤立文本块，适合语义搜索；Graph RAG 沿图关系行走、上下文为相连实体，适合复杂关系；Ontology RAG 按 Schema 检索、上下文为带类型的对象/属性/关系，适合兼顾关系与类型精确的场景。作者指出图底部的精度滑杆正是卖点——精度档位可选。GraphRAG 另有可操纵遍历：种子实体、语言过滤、rdf:type 过滤、逐跳指令（限定类型、关系、命名图），叠加语义过滤与重排；被指令剪掉的边不进入打分且在解释轨迹中注明，意在解决图铺大后走偏、且错路径无法复盘的老问题。
8. **治理与溯源**：策略引擎有实际代码：作者查阅 trustgraph-flow 下 execution/policy/evaluator.py，共 574 行，流程为先组装请求与用户上下文（角色、授权、委托等）再裁决。五级裁决：ALLOW、FILTER、REQUIRE_APPROVAL、INLINE_POLICY、DENY；三级披露：SILENT、OPAQUE、TRANSPARENT；四种脱敏：strip、mask、generalise、synthetic-replace。五个检查点接入执行核心：plan-preflight、step-ingress、artifact-ingress、step-egress、artifact-egress。拒绝提示随披露级别分级，SILENT 只给笼统的无法完成，TRANSPARENT 才交代命中的规则；策略动作本身写成可被 SPARQL 查询的 explain 三元组。溯源分三层：为何被选中（哪一步选了该边、命中概念与分数、推理说明）、如何抽出（抽取子图中的引用三元组、生成活动、所用模型与本体、抽取器版本）、来自何处（源文档、页、块、时间、命名图）。实现上 GraphRAG 流程以 question、grounding、exploration、focus、synthesis 五类 PROV-O 三元组写入独立命名图，分离来源图与检索图。
9. **智能体与执行核心**：两套机制：智能体编排器含 ReAct、Plan-then-Execute、Supervisor/Subagent 扇出，由 meta-router 选模式，每次迭代写 PROV-O 三元组；执行核心中 Planner 把自然语言目标拆成带类型的步骤 DAG，Orchestrator 流式执行，Action Worker 分发步骤，可选插入 Policy Engine 与 Verification。docs/tech-specs/execution-core-spec.md 定义三种运行模式：plan-execute（从目标出发）、execute-plan（直接给计划，便于测试与外部规划器）、第三种名称在页面截断显示，未能完整读出。Action Worker 内置 26 个能力处理器（检索、合成、SPARQL、MCP 工具、远程动作、脱敏、重排等）并支持远程动作服务，仓库中的 ERP 财务示例即经此接入。本地决策方面，Decision Scoring 跑在 ONNX Runtime 上，官方数字约 35 毫秒/次；Cloze Classification 为可自动训练的 DistilBERT 分类器，用于卡点判断，避免每个决策都调用大模型。
10. **作者自核的仓库规模与活跃度**：以下为作者整包下载后本机统计，非抄 README：文件 2,130 个、Python 文件 1,284 个；非测试代码约 125,466 行、测试代码约 122,586 行、测试文件 354 个；Markdown 612 个，其中 docs/tech-specs 下 139 个 OpenAPI/AsyncAPI/领域规格、技术规格正文 46 篇，另有 9 种语言机器翻译；13 个可独立发布的 Python 包（base、flow、cli、docling、ocr、cloze、laya、span、vertexai、bedrock、embeddings-hf、mcp 与元包）；trustgraph-flow 暴露 82 个服务入口，trustgraph-cli 有 136 条 tg-* 命令；网关 63 个 dispatch 模块（覆盖 triples、SPARQL、GraphQL、rows、向量、本体、策略、编排器等）；flow 包直接依赖 32 个第三方库（含 rdflib、pulsar-client、pymilvus、qdrant-client、scylla-driver、mcp、fastembed、flashrank 等）；全库 TODO/FIXME 仅 8 处。版本面：PyPI 稳定版 3.1.2、3.2.0 停在 b14，PyPI 累计 623 个版本与预发布，仓库 tag 至 v3.2.0-beta14，GitHub Release 页则停在 v2.8。活跃度：近 12 周周提交数为 13、13、9、8、4、1、19、9、29、24、30、98，最近一周明显放量、似在收尾 v3.2；贡献者 47 人、合计约 1,755 次提交，其中两人占约九成。
11. **局限（作者逐条点名）**：(1) 功能只做一半：其 execution-policy-verification.md 自承 REQUIRE_APPROVAL 已定义但无代码处理，generalise 脱敏亦未实现；(2) 发布面混乱：Release 页 v2.8、PyPI 稳定 3.1.2、tag 到 3.2 beta14，另有十几个 release/v2.x–v3.1 分支并存；(3) 中文文档不可作权威：docs/tech-specs/zh-cn 为机器翻译 Beta，architecture-principles.zh-cn.md 还留有未解决的 Git 冲突标记；(4) 宣传与实物不符一处：README 列 @trustgraph/portal 为 npm 交付包，但 npm 上只有 trustkit、client、react-provider、react-state 等；(5) 架构重：Pulsar/RabbitMQ+Cassandra+Qdrant/Milvus+S3+多租户 IAM，本地约十来个容器，小项目属过度配置；(6) 人少：两账号占九成提交，其余 45 人多为个位数贡献，社区未形成惯性；(7) 缺公开对照评测：有 benchmark 目录，但无与微软 GraphRAG、LightRAG 的对照数据，效果需自测。
12. **上手路径**：官方建议不克隆仓库，直接运行配置向导 npx @trustgraph/config，生成 docker-compose 或 Kubernetes 资源；它在当前目录产出 deploy.zip（含 docker-compose.yaml 或 resources.yaml）与 INSTALLATION.md，也可用浏览器版配置向导。完整路径：入门 docs.trustgraph.ai、API 与命令行 docs.trustgraph.ai/reference、部署 docs.trustgraph.ai/deployment、源码 github.com/trustgraph-ai/trustgraph、Python 包 pypi.org/project/trustgraph、社区 Discord（discord.gg/sQMwkRz5GX）。
13. **结语判断**：作者认为其定位清晰：既非通用智能体框架也非纯检索库，而是把本体做成整个 AI 栈的约束层——抽取按本体校验、检索按类型过滤、执行按策略放行、答案按溯源回链。工程完成度在同类开源项目中偏上（约 12 万行非测试代码配约 12 万行测试、139 个接口规格、策略与溯源落到具体文件），代价是架构重、版本面乱、社区薄、部分治理能力未完工。适用场景为金融、法律、合规等要求事实落在受控本体内、答案能追到原文页码与规则版本的团队；只想要轻量问答者看完架构图即可放弃。

## 核实补记（2026-12-21 上午，Peanut 对照 GitHub 仓库页）

- 仓库页当时显示：Stars 3,603（文章记 3,596）、Forks 438（文章记 437）、Watchers 28（文章记 29）、Apache-2.0、创建于 2024-07-10——基本数据与文章一致，差值是这两天的正常变动。
- 仓库根目录可见 12 个 trustgraph-* 包目录（base、bedrock、cli、cloze、docling、embeddings-hf、flow、laya、mcp、ocr、span、vertexai）加 trustgraph 元包，与文章“13 个可独立发布的 Python 包”对得上。
- 仓库页 commits 显示 1,821，文章记贡献者合计约 1,755 次提交——两者口径不同（仓库总提交数 vs 贡献者统计），不互相否定；“两人占九成”仍为作者自核，未独立核实。
- 代码行数、测试规模、策略引擎行数等作者本机统计仍未独立核实，周五简报引用时保留这一标注。

## 提醒

- 本文是智透圈对开源项目的深读，仓库规模与活跃度数字为作者自核（整包下载本机统计），未由我独立核实；官方数字（如 Decision Scoring 约 35 毫秒/次）为项目自述。
- 浏览器无法逐字转录全文（版权限制），返回的是逐节详细转述；本笔记是转述的转述，与原文隔了两层，引用细节请以原文链接与仓库为准。执行核心第三种运行模式名称、两处列举尾部在页面截断，未读出；10 张图英文小字部分未逐字转录。
- 本文件只存要点转述，不存原文全文。

## 与 Nakamura 现有工作的关联

- **与第三十四篇同属智透圈深读系列**：第三十四篇 Open Ontologies 把“可信”拆成证据、检查器、定理；这篇 TrustGraph 把本体做成约束层，抽取校验、策略裁决、溯源回链——两篇合起来是“结论可核查”加“过程可治理”。
- **与第三十八篇版图呼应**：版图右上角高表达力且高可移植只有 W3C 老标准；TrustGraph 直接建在 RDF/OWL/SHACL/PROV-O/SPARQL 之上，是往右上角走的开源尝试，代价是架构重、社区薄。
- **与第三十六篇呼应**：Databricks 把上下文层做成平台产品并开源；TrustGraph 是可自托管的同类底座，差异在本体约束抽取与细粒度策略，相同在 MCP 消费接口与治理叙事。
- **与第三十五篇呼应**：第三十五篇说构建方式是“LLM 提案、本体（与人）验证”；这篇的抽取校验不合规不予落库，就是验证环节的代码形态。
- **与第二十篇呼应**：第二十篇说运行期稀缺的是校验带宽；这篇的本地决策打分（约 35 毫秒/次）与 Cloze 分类器，是把卡点判断从大模型挪到本地小模型，省校验带宽。
- **对知域灵枢与智能体平台的直接用处**：五级裁决、三级披露、四种脱敏、五检查点，是可对照借鉴的策略机制清单；局限清单（功能做一半、版本面乱、缺对照评测）是评估开源底座时的检查表。
