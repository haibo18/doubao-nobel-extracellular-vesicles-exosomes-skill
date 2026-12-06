# 细胞外囊泡（外泌体）作为细胞间通讯载体

- 日期 / date: 2026-12-06 14:08 (Asia/Shanghai)
- 学科 / field: 生理学或医学 (Physiology or Medicine)
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

细胞外囊泡（extracellular vesicles, EVs）是细胞释放到胞外、由脂质双层包被的异质性膜颗粒，包括内体来源的外泌体（exosomes）与质膜出芽形成的 ectosomes / 微囊泡等。它们长期被视为细胞碎片或代谢废物，后被确认为一类独立的细胞间通讯方式，可在细胞间转运蛋白、脂质与核酸（mRNA、miRNA、其他 RNA 片段及 DNA）。

公开综述与原始论文记录的里程碑（详见 References）：

- 1946 年 Chargaff 与 West 报道血浆超离沉渣具促凝活性；1967 年 Wolf 在电镜下观察到血浆中被称为“血小板尘”的颗粒。
- 1983 年，Harding 等（Stahl 实验室）与 Pan & Johnstone 在绵羊网织红细胞成熟模型中，观察到转铁蛋白受体经多泡体（MVB）随囊泡释放；1987 年 Johnstone 等将这类囊泡命名为 exosome。
- 1996 年 Raposo 等发现人、小鼠 B 淋巴细胞分泌的 EV 携带 MHC-II 分子，并可启动 MHC-II 限制性 T 细胞应答，确立了 EV 的细胞信号功能。
- 2007 年 Valadi、Ekström、Bossios、Lötvall 等在 Nature Cell Biology 9:654–659 证明肥大细胞外泌体携带 mRNA 与 miRNA，被受体细胞摄取后可在其中发挥功能，并提出“exosomal shuttle RNA”概念。
- 国际细胞外囊泡学会（ISEV）MISEV 2018 / 2023 指南以 EV 作为通用术语；由于溯源常难判定，推荐按大小（sEV <200 nm、lEV >200 nm）与生化特征做操作性分类，而非仅凭“exosome”等历史术语下定义。

需要区分：2013 年诺贝尔生理学或医学奖（Rothman、Schekman、Südhof）表彰的是细胞内囊泡运输的调控机制；本课题关注的是 EV 介导的细胞间通讯，二者范畴不同。

## 待解命题

核心开放问题：在何种条件下，供体细胞释放的 EV 能被特定靶细胞选择性摄取，其货物（蛋白、脂质、核酸）在受体细胞中稳定存留并产生可重复的表型调控；这种通讯在生理稳态与疾病（免疫调控、肿瘤微环境、神经—体液信号、组织修复）中的因果作用，仍有待定量、可复现地建立。

形式化表述见 Topic.lean 中的开放目标（当前以 True 占位，未做严格数学刻画）。

## 预期贡献

- 理论：厘清 EV 生成、分选、靶向、摄取与货物释放的分子路径，区分“功能性通讯”与“被动脱落 / 制备污染”。
- 转化：液体活检（血液、尿液等体液中的 EV 作为疾病标志物）、无细胞治疗（工程化 EV 递送蛋白、核酸或小分子）、再生医学与药物载体设计。

## 局限与风险

- 证据强度：EV 分离纯化（超速离心、密度梯度、过滤、PEG 沉淀、层析等）与表征（NTA、DLS、电镜、标志蛋白）尚未完全标准化；不同方法所得制备物纯度与组成差异较大，部分早期“功能”结论可能受共沉淀脂蛋白或蛋白聚集体干扰。
- 争议：EV 内 RNA 与受体细胞中检测到的变化之间，因果关系与剂量—效应关系在多项研究中尚未闭环；批次、供体个体差异与储存条件影响可重复性。
- 术语与溯源：内体来源与质膜来源在实验上常难区分，MISEV 建议慎用“exosome”狭义标签。
- 临床阶段：多数 EV 诊断与治疗应用仍处于临床前或早期临床，疗效、安全性、规模化制备与质量控制尚待验证。

## 关键资料 References

1. Couch Y. et al., A brief history of nearly EV-erything — The rise and rise of extracellular vesicles, Journal of Extracellular Vesicles, 2021. https://isevjournals.onlinelibrary.wiley.com/doi/10.1002/jev2.12144
2. Exosomal circular RNAs: Biogenesis, effect, and application in cardiovascular diseases, PMC9395648（发现史：Pan & Johnstone 1983；Johnstone 1987；Raposo 1996；Valadi 2007）. https://pmc.ncbi.nlm.nih.gov/articles/PMC9395648/
3. Characterizing Extracellular Vesicles and Their Diverse RNA Contents, PMC7379748（五十年历史地标；Raposo 1996 MHC-II；Valadi / Ratajczak / Skog 的 RNA 转移）. https://pmc.ncbi.nlm.nih.gov/articles/PMC7379748/
4. Extracellular miRNAs: From Biomarkers to Mediators of Physiology and Disease, Cell Metabolism, 2019（Valadi et al., 2007, Nat. Cell Biol. 9:654–659 出处）. https://www.cell.com/cell-metabolism/fulltext/S1550-4131(19)30384-5
5. van Niel G., D’Angelo G., Raposo G., Shedding light on the cell biology of extracellular vesicles, Nature Reviews Molecular Cell Biology 19:213–228, 2018. https://www.nature.com/articles/nrm.2017.125/
6. Critical Review of the Evolution of Extracellular Vesicles’ Knowledge: From 1946 to Today, PMC8232679（MISEV 2018 术语与表征指南）. https://pmc.ncbi.nlm.nih.gov/articles/PMC8232679/
7. The role of exosomes in immunopathology and potential therapeutic implications, PMC12398553（MISEV2023 sEV / lEV 分类；2013 年胞内囊泡运输诺奖边界说明）. https://pmc.ncbi.nlm.nih.gov/articles/PMC12398553/

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：与中文章节逐条对齐的英文摘要。
- Topic.lean：Lean 4 开放命题 stub。
- lakefile.toml：Lake 项目配置，lean_lib 名 NobelDaily。
- lean-toolchain：固定 Lean 4 工具链版本。
- .gitignore：忽略构建产物与清单。
- CHANGELOG.md：版本变更记录（中英双语）。

## 诚实边界

- “有望获奖”是基于公开研究热度、影响力与里程碑进展的选题判断，不构成获奖预测，也不代表本仓库提出原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 是开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 许可

Apache-2.0 License.
