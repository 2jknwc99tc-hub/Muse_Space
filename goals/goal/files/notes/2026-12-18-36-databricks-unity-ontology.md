# Databricks Unity Ontology：为企业 AI 打造开放、受治理的上下文层

- 记录日期：2026-12-18（北京时间）
- 标题：Databricks Unity Ontology：为企业 AI 打造开放、受治理的上下文层
- 来源：微信公众号 智透圈（原创标注），无独立作者姓名，发布于 2026-12-18 06:59；文章自述译自 Databricks 官方博客关于 Unity Ontology 发布的文章
- 原文链接：https://mp.weixin.qq.com/s/Go0b690TmfXTCsNYKT-0qw
- 主题标签：本体、上下文层、Databricks、Unity Catalog、MCP、智能体治理、开放标准

## 一句话

Databricks 把 Genie Ontology 更名为 Unity Ontology 并内建于 Unity Catalog：企业 AI 的主要缺口不是模型能力，而是业务上下文；上下文与数据共用同一套域、标签和权限治理，任何兼容 MCP 的智能体都可检索受治理上下文并回写新学到的知识，本体随 Unity Catalog OSS 开源。

## 关键点（转述，非原文照抄）

1. **核心要点**：Genie Ontology 更名为 Unity Ontology，内建于 Unity Catalog，数据所用的业务域、标签和权限同时治理业务上下文；支持开放标准；任何兼容 MCP 的智能体都可检索受治理上下文，并把新学到的知识回写；Ontology Manager 已正式可用，作为领域专家和上下文工程师探索、治理、改进智能体所学知识的统一控制面。
2. **问题背景**：企业 AI 的主要缺口不是模型能力，而是缺少业务上下文。模型能推理、编码、编排流程，却常需猜测企业实际运作方式。文中称 Genie Ontology 今年曾使部分智能体的准确率翻倍、token 使用量最高减少 50%。上下文孤岛正成为新的数据孤岛；文中引 Databricks AI Index 数据称 75% 的企业已使用两个或更多智能体框架。主张建设企业级共享本体，以提高准确率、降低 token 成本，并把上下文与数据放在同一保护和治理框架中；错误上下文和上下文泄露都会损害智能体。
3. **开放与治理并重**：上下文应归客户所有，可连接全部数据、与所有智能体协作，通过 OWL、RDF 等开放标准保持可携带；同时接受与数据同等强度的治理。Unity Ontology 定位为由 Genie Ontology 演进而来的企业上下文层。
4. **本次发布内容**：随 Unity Catalog OSS 开源 Unity Ontology；Ontology Manager 正式可用；Unity Ontology MCP 与 API，使智能体能检索并回写知识；Ontology Management API，使本体可按代码方式管理；支持 RDF、OWL、OKF、Ossie 等开放标准的导入导出。
5. **构建方式**：延续 Genie Ontology 的原则——自动构建本体、与数据共同治理、供所有智能体使用。知识主要从企业数据以及人和智能体使用数据的方式中学习和推断，而非完全依赖人工建模。上下文与数据位于同一治理体系。
6. **Ontology Manager**：正式可用，提供统一视图，展示本体已知内容及智能体如何使用这些知识，允许团队与智能体协作丰富本体，同时控制哪些知识可被智能体使用。主要功能包括：按业务域和子域浏览全账户本体，区分学习所得知识与受治理知识且可追溯来源；用 Genie Code 提议域结构、起草 Pages；在一个队列中审核、编辑和发布智能体起草的 Pages；查看引用本体知识的智能体对话量、最常被引用知识和主要贡献者；获得应创建的域、应加入或扩大共享范围的资产等建议，并按潜在影响的对话数排序；管理外部 BI 工具和文档来源连接及接入管道状态。管理职责可按业务域下放给最熟悉该领域的专家，避免依赖中央团队。
7. **自我改进机制**：任何兼容 MCP 的智能体，包括 Claude、ChatGPT 及企业自建智能体，都可检索本体知识并回写反馈和新知识；使用越多，本体越丰富。Ontology MCP 同时提供检索与贡献工具，可提交反馈、补充或修正信息，使单个智能体学到的知识沉淀为全企业可复用的本体知识。
8. **财务示例**：财务分析师询问上一季度 EMEA 净收入留存率（NRR）时，智能体先调用 ontology_search，获得按 OntoRank 排序的结果，包括经财务部门批准的 NRR 定义 Page、引用相关 Metric View 并说明计算方法的 Snippet 等；再调用 ontology_submit_feedback，报告实际使用的知识及其有用程度；当分析师补充“Q2 之后对比时排除已剥离的比荷卢实体”这一新规则时，智能体调用 ontology_create_page，将其保存为草稿 Page，交财务域 steward 审核发布。知识不再困在单个智能体内，而是在本体中累积。
9. **企业全域地图**：Unity Ontology 从 Databricks 内外的结构化和非结构化数据中捕获、推断业务定义、规则与关系。Unity Search（原 Genie Search）在索引企业内容时保留源权限；通过 MCP 同时开放 Unity Search 与 Unity Ontology，智能体可查找相关内容。Unity Gateway 治理实时 MCP 连接，提供集中可见性、审计和运行时护栏。组合后，智能体既理解业务如何运作，也能受治理地访问实际工作发生之处。
10. **治理与可追溯性**：独立上下文层会迫使组织维护两套权限和策略，增加敏感业务知识暴露风险。Unity Ontology 直接建在 Unity Catalog 中，Domains、Pages、Metric Views 使用与数据和 AI 资产相同的治理构件；为表、Metric Views 等设置的域、标签和权限可同步适用于上下文。每条上下文保留出处，包括受治理 Pages、指标定义和学习所得 Ontology Snippets，专家可检查来源并核实智能体答案依据。配合 Unity Gateway，安全与合规团队可控制可连接的智能体和模型、执行运行时策略、监控用量与成本。
11. **开放标准与可携带性**：业务上下文是企业重要资产，若锁在单个智能体或专有系统中，更换模型或工具时可能需重建。Unity Ontology 允许任何 MCP 智能体连接，也可通过 Ontology Management API 编程访问已建模知识，并支持开放标准和格式的导入导出，以降低锁定风险。
12. **以代码管理**：Ontology Management API 让团队把本体内容纳入与代码相同的版本管理、评审和自动化流程。文中 Python 示例演示财务团队从受源码管理的指标定义读取 NRR 文档，通过 POST 请求创建状态为 DRAFT 的 Page，并设置所属 finance domain、显示名和同义词 NRR。
13. **开源发布**：回顾 2024 年开源 Unity Catalog，认为仅有开放表格式不足以避免围墙花园，企业上下文层本身也需开放。Unity Ontology 的初始开源实现发布在 Unity Catalog OSS 的 ontology 分支，包含：Domains、Pages 完整 CRUD API 和精简的 Ontology Snippets 模型（Snippet 是可评审并提升为受治理 Page 的原始知识）；批量接入 API，供团队和合作伙伴为外部 SaaS 与企业工具构建连接器，导入并同步 Snippets 和 Pages；开放的 Ontology MCP 工具，用于搜索、检索 Pages/Snippets、检查资产元数据、起草 Pages 和提交反馈；轻量级 Ontology Manager UI，用于在 Unity Catalog OSS 中探索本体。不做成独立项目，是为了避免再次把上下文与数据分开治理，并使开源版与托管版共享“一次定义、处处生效”的治理模型。
14. **上手方式**：现有 Genie Ontology 用户已被视为正在构建 Unity Ontology，既有 Snippets、Metric Views、Domains 和 Pages 延续使用。建议从 Discover 页面或 Genie 的 Ontology 标签打开 Ontology Manager；按 MCP 工具文档连接智能体；按 API 参考以代码方式管理本体；探索 Unity Catalog 开源 ontology 分支。未来数月还会继续扩展。
15. **常见问题**：Unity Ontology 是建在 Unity Catalog 中的开放、受治理企业 AI 上下文层，让所有智能体共享对企业的理解，并从数据及人们使用数据的方式中学习。现有 Genie Ontology 即转为 Unity Ontology，既有资产原地延续。非 Genie 的 MCP 智能体也可使用。安全性来自 Unity Catalog 的域、标签和权限；学习所得 Snippets 继承来源资产权限，每次请求按调用者访问权校验。开源版位于 Unity Catalog OSS 分支，含核心数据模型与 API、批量连接器接入 API、MCP 工具和 Ontology Manager UI。

## 提醒

- 本文是智透圈对 Databricks 官方博客的翻译，厂商自述；“准确率翻倍、token 最高减少 50%”“75% 的企业已使用两个或更多智能体框架”均为文中所引 Databricks 自报数字，未独立核实。
- 浏览器无法逐字转录全文（版权限制），返回的是逐节转述；本笔记是转述的转述，与原文隔了两层，引用细节请以原文链接与 Databricks 官方博客为准。
- 正文 6 张图主要是英文产品界面截图或动图，小字号 UI 文字多数不可可靠辨读，未逐字转录；图注主旨已纳入转述。
- 本文件只存要点转述，不存原文全文。

## 与 Nakamura 现有工作的关联

- **本体线的大厂商落地**：第三十四、三十五篇之后，本体线从开源项目深读（Open Ontologies）、概念解析（动态本体）走到数据平台龙头的产品发布——上下文层被当作企业级基础设施来做，且随 Unity Catalog OSS 开源。
- **与第三十四篇互补**：这篇解决“智能体懂不懂业务”（上下文供给与治理），第三十四篇解决“结论可不可信”（证据链与三档判决）；三档话术补的正是后者。
- **与第三十五篇呼应**：第三十五篇说动态本体是运行时语义系统、构建方式是“LLM 提案、本体（与人）验证”；这篇的 Snippet（学习所得）提升为受治理 Page、智能体起草 Pages 进审核队列，就是这套范式的产品形态。
- **与第二十篇呼应**：第二十篇说运行期稀缺的是校验带宽；这篇把审核队列、steward 分域治理做成 Ontology Manager 的核心功能——校验带宽被产品化了。
- **与第二十五篇呼应**：第二十五篇说业务建模不可避免、本体按需建模；这篇的自动学习加人工审核，是降低建模成本的一条路线，但治理成本（第三十五篇局限一、二）仍在。
- **对知域灵枢与智能体平台的直接用处**：上下文与数据共用一套治理构件、MCP 检索加回写、Snippet 到 Page 的提升通道，都是可对照借鉴的机制；引用数字时注明厂商自报。
