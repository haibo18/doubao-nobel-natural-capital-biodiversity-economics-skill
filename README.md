# 自然资本与生物多样性经济学：包容性财富核算框架（Dasgupta）

- 日期 / date: 2026-12-06 02:09 (Asia/Shanghai)
- 学科 / field: Economics（经济学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

主流国民核算长期以国内生产总值（GDP）衡量经济活动与成功，但 GDP 只核算当期产出，不核算资产存量的折旧——包括自然生态资产的损耗。在这个框架下，砍伐林地建设商场会在 GDP 中计入产出资本增加，却不记录吸收碳、保持水土、提供传粉生境的自然资本损失。长期以来，生态系统提供的调节与维持服务（气候调节、水文循环、土壤肥力、传粉、病虫害控制等）大多不进入国民统计，也难以由私人部门排他性地获取回报。

Partha Dasgupta 自 1980 年代起在剑桥发展环境与资源经济学、福利经济学与发展经济学的交叉研究，把自然视为嵌入经济体、需要跨代管护的资产存量，提出以自然资本（natural capital）和包容性财富（inclusive wealth）为核心的框架：判断发展是否可持续，应同时核算生产资本、人力资本与自然资本三类资产的总量与变化，而不是只看当期产出。其里程碑工作之一是受英国财政部（HM Treasury）委托、2021 年 2 月 2 日发布的独立评估《The Economics of Biodiversity: The Dasgupta Review》（《生物多样性经济学：达斯古普塔评估》，约 600 页），把生态学与地球科学的认识与经济学、金融学的资本核算原则结合起来，讨论人类与自然之间需求与供给的平衡、成功指标的改变以及制度变革。

关键研究者与机构（据公开资料）：

- Sir Partha Sarathi Dasgupta：1942 年 11 月 17 日生于达卡（Dacca，英属印度，现孟加拉国），剑桥大学 Frank Ramsey 经济学荣休教授；研究领域涵盖环境与资源经济学、发展经济学、福利经济学、人口与技术变迁经济学。
- 合作脉络：其关于财富与可持续性测量的代表性合作论文包括 Arrow、Dasgupta、Goulder、Mumford、Oleson（2012）发表于 Environment and Development Economics 的《Sustainability and the measurement of wealth》。

已公开可查的学术荣誉包括：Volvo Environment Prize（2002）、John Kenneth Galbraith Prize（2006）、Zayed International Environment Prize（2011）、Blue Planet Prize（2015）、Tyler Prize（2016）、Kew International Medal（2021）；2023 年获授英国爵级大十字勋章（GBE）并被联合国命名为 Champion of the Earth；他是英国皇家学会院士、不列颠学院院士，并为美国国家科学院外籍院士、美国艺术与科学院院士。公开检索未发现其获得诺贝尔经济学奖的记录。

## 待解命题

核心待解问题（朴素表述）：能否在一个把自然作为资产存量纳入核算的框架里，给出可操作、可跨代比较的包容性财富指标，使生态系统的损耗与修复被计入财富变化，并据此判断经济发展是否可持续、哪些投资与政策能够提升当代与后代的福祉？

在该框架中，包容性财富可朴素地记为三类资本之和（纯文本记号）：

- W = K_produced + K_human + K_natural
- 其中 K_produced 为生产资本（厂房、道路、设备等），K_human 为人力资本（教育、健康、技能），K_natural 为自然资本（生态系统、生物多样性、矿产、水与大气环境容量等）。

模型需要处理的结构性难点包括：自然资本的度量与定价、生态系统服务的非排他性与公共品属性、跨代贴现与伦理权重、生物物理阈值与不可逆性，以及数据不足条件下的稳健核算。本仓库的 Lean 文件仅以占位命题形式记录这一开放目标，并不声称已完成任何形式化证明。

## 预期贡献

若该类自然资本核算与可持续性框架被进一步完善与稳健化，其理论与应用价值包括：

- 为超越 GDP 的进步度量提供资产存量口径的核算基础，支撑包容性财富指标进入国民账户与政策评估；
- 为保护区、生态修复、传粉与水文等调节服务投资的成本收益比较提供框架；
- 支持改革有损自然的补贴、引导面向自然的投资与企业自然相关财务披露；
- 为生物多样性公约、生态系统生产总值（GEP）等政策与统计实践提供经济学理论支撑；
- 推动环境与资源经济学在估值方法、不确定性与跨代福利分析上的方法论进展。

## 局限与风险

- 自然资本与生态系统服务的估值存在方法论争议：部分服务难以定价，把存在价值、文化价值与神圣价值货币化的可行性与伦理边界仍有讨论。
- 框架依赖资本理论与社会成本收益分析，相关建模假设、贴现率选择与福利加总方式会影响结论；不同假设下财富核算与可持续性判断可能存在差异。
- 生态系统存在非线性、阈值与不可逆变化，生物物理边界与未来不确定性难以被静态资本模型完整刻画。
- 估值与核算受数据质量、监测覆盖与地区异质性限制；跨国与跨代比较的口径尚不一致。
- 本仓库不主张该框架的任何结论已被本仓库证明；相关经验与政策结论以原始文献与后续同行研究为准。

## 应用场景与政策/分析流程

典型分析与政策流程（非生产工艺，指核算与决策流程）：

1. 界定核算边界：明确纳入的生态系统、物种与环境容量，区分供给、调节、文化与支持服务；
2. 盘点三类资本存量与变化：采集生产、人力与自然资本的存量、损耗、修复与投资数据；
3. 评估生态系统服务及其价值：结合生物物理观测与经济估值，标注不可估值项与不确定性；
4. 核算包容性财富及其跨代变化，判断是否满足可持续性条件；
5. 对比政策与投资方案（保护、修复、补贴改革、自然相关披露等）对财富与福祉的影响，形成决策依据。

应用领域包括国民财富核算与 GEP 统计、生态保护与修复投资评估、自然资源与环境政策、企业自然相关信息披露，以及国际生物多样性谈判的经济支撑。

## 关键资料 References

- University of Cambridge, Faculty of Economics: Professor Sir Partha Dasgupta 主页与荣誉列表. https://www.econ.cam.ac.uk/people/academic/partha-dasgupta
- HM Treasury (2021). The Economics of Biodiversity: The Dasgupta Review — Headline Messages. https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/957629/Dasgupta_Review_-_Headline_Messages.pdf
- Royal Society. The economics of biodiversity: The Dasgupta Review. https://www.royalsociety.org/news-resources/projects/biodiversity/economics-biodiversity/
- University of Cambridge, Faculty of Economics Impact: Natural Capital. https://www.econ.cam.ac.uk/impact/impact-natural-capital
- Annual Review of Resource Economics (2023). Sir Partha Dasgupta: Meeting the Challenges of Environmental and Development Economics. https://www.annualreviews.org/content/journals/10.1146/annurev-resource-102422-092155
- University of Cambridge. Beyond GDP: Time to measure inclusive wealth and revolutionise economics. https://www.cam.ac.uk/stories/beyondGDP
- Arrow, K. J., Dasgupta, P., Goulder, L. H., Mumford, K. J., Oleson, K. (2012). Sustainability and the measurement of wealth. Environment and Development Economics.（卷期页码以原始期刊为准，本仓库未另行核验。）

避让说明：气候与环境经济学方向已有诺贝尔经济学奖得主（例如侧重碳排放定价与气候综合评估模型的 Nordhaus 等）；本课题聚焦自然资本、生物多样性与包容性财富存量核算，与气候碳定价建模相区分，不重复申报已获奖方向。公开检索未发现 Dasgupta 获得诺贝尔经济学奖的记录。

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 开放命题占位（未证明，云端未编译验证）。
- `lakefile.toml`：Lean 工程配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略构建产物与清单文件。
- `CHANGELOG.md`：变更记录（中英双语）。

## 诚实边界

- 「有望获奖」是基于公开研究热度、影响力与既有学术荣誉的选题判断，不构成获奖预测，也不代表本仓库取得了原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 表示开放目标，不代表已完成证明。
- 本仓库不写入或存储任何凭证、令牌或密码；相关引用以 References 所列公开来源为准。

## 许可 / License

本仓库源码与文档采用 Apache-2.0 许可证（Apache License, Version 2.0）。
