# 《独立游戏英雄传说》全盘编审裁决与本轮持续写作总账（2026-12-13）

© 2026 洪荒行者。All Rights Reserved.

> **Status: AUTHOR_REVIEW_PENDING（Lane C 编辑审阅与持续写作交付总账）。**
>
> 本文基于 2026-12-13 对仓库 `TrojanFighter/IndieGameLegendaryHeroes` 全部 29 个 Open/Draft PR、本地 16 项未提交改动、8 套本地校验脚本及现行 14 篇 Profile + 7 篇 Chapter 的完整审计形成。本文**不改变任何 canonical Case / Evidence / Claim 事实状态**，所有新增与升级正文均落盘于独立本地分支 `book/manuscript-continuous-writing-20261213`（基于 `origin/main` `8e46c1f`），保留 `main` 原版供作者逐篇 A/B 验收。

---

## 一、本地 16 项未提交改动审计与归档裁决

2026-12-13 开工审计时，主工作区停在旧分支 `codex/agent-entrypoint-20261031`（HEAD `8e46c1f` 与 `origin/main` 一致），其上存在 16 个已修改但未提交文件：

1. **Lane B（10 个文件）**：`CASE-030《重装前哨 / Team Ranger》` 从 `SKELETON` 补证升级为 `RESEARCHING`（`last_verified: 2026-12-09`）、关联 `C013`，并同步更新 `README.md`、`cases/README.md`、`cases/BACKLOG.md` 与 `metadata/*.json`（使全库 63 案全部达到 `RESEARCHING`，`0 SKELETON`）。
2. **Lane A / 双语（4 个文件）**：`translations/en/README.md`、`translations/en/CONTRIBUTING.md`、`translations/en/cases/CASE-001-ftl.md` 与 `translations/manifest.json` 从 `STALE` 刷新为 `DRAFT`。
3. **Lane A / 工具（2 个文件）**：`tools/reader_layer_lint.py` 排除 `book/profiles/README.md`；`.gitignore` 删除两行过期 Obsidian 注释。

**技术核查结论：**
- 经逐字节 SHA-256 核验，工作区 `translations/manifest.json` 登记的 `README.md` 源哈希（`533dd0d9…2554d2`）精确对应**修改 CASE-030 之后的 `README.md`**，而非 `origin/main` 版本（`a8ad45d8…8cc43bb`）。若将译文改动单独切回 `origin/main`，`translation_lint.py` 会立即报 `STALE`。
- **处置结果**：已将这 16 个文件原样无损提交至独立本地分支 `wip/local-case030-i18n-lint-20261213`（commit `44f0add`），全套本地 lint（`research_lint --strict`、`reader_layer_lint`、`translation_lint`）与 `pre-commit` guard 全部通过。
- **建议操作**：作者审阅 `44f0add` 后，可先合并 CASE-030 补证 + `reader_layer_lint.py` 修复，再紧接合并译文更新（或作为单一说明跨 Lane 原因的收口 PR 推送）。

---

## 二、远端 29 个 Open/Draft PR 总编裁决表

按 2026-12-13 实时 `gh pr list` 与 `gh pr checks` 核验结果，将全部 29 个未合并 PR 分为五类裁决：

### A. 建议直接合并（READY_TO_MERGE，共 6 个）

全部 `MERGEABLE` 且 CI 全绿、范围清晰、无跨 Lane 污染：

| PR | 分支 | 更新日 | 文件数 | 审阅意见与合并优先级 |
|---|---|---|---:|---|
| **#353** | `chatgpt/editorial-skill-audit-only-20261209` | 12-09 | 2 | **P0 优先合并**：确立外部写作 Skill 默认 `AUDIT_ONLY`、引文 `SOURCE_LOCKED`、禁止借“声线蒸馏”重构真人的编辑合同，是后续与 DSH 等多端协同的规则底线。 |
| **#349** | `research/china-retro-lineage-player-literacy-20261103` | 11-05 | 11 | 中国研究线《老中不玩：视觉审美优先、选择性复古与中文参与》，含反例核验与中文语言参与对照，CI 全绿。 |
| **#346** | `research/make-ui-not-ai-method-2026-10-22` | 10-22 | 2 | 明确把 `Make UI, Not AI` 边界限定于未来 HTML 阅读器 UI，与书稿正文写作解耦，小且干净。 |
| **#342** | `chatgpt/high-concept-theme-agency-comparators-20261011` | 10-12 | 4 | `RN-056` 高概念题材—能动性矩阵，范围聚焦。 |
| **#338** | `chatgpt/slavic-highfleet-systemic-concept-20261011` | 10-11 | 4 | 斯拉夫姊妹篇 `SLAVIC-018 HighFleet`，目录隔离完整。 |
| **#144** | `research/china-creator-to-infrastructure-20261008` | 10-07 | 4 | 中国创作者向基础设施转换研究，无冲突。 |

### B. 书稿候选：作者验收或已在本轮精修晋级（AUTHOR_REVIEW / PROMOTE，共 3 个）

| PR | 分支 | 更新日 | 状态 | 审阅裁决 |
|---|---|---|---:|---|
| **#352** | `devin/1794673189-spiderweb-new-draft` | 11-14 | Open / PASS | **底稿扎实、术语偏密**。Fact Lock 与 Fidelity Readback 规范且无倒退，但正文中英文研究词（fit / lock-in / switching cost / back catalog）密度偏高。**本轮已在其史实边界基础上完成去术语化传记重写**，落地为 `book/profiles/spiderweb-jeff-vogel.md` 供作者验收；若作者采纳新版，可关闭 #352 或仅留档对照。 |
| **#351** | `devin/1794668763-gunpoint-pilot` | 11-14 | Open / PASS | **方向正确但仅覆盖前 3 节（第 13–41 行）**，另有一处 `NEEDS_VERIFY`（TBW“就按那个不同方式来”原稿无引号，不应加直接引语引号）。建议作者确认风格后，由下一轮扩展至 `gunpoint.md` 全文并去掉该处引号，再正式替换。 |
| **#336** | `trial/ftl-narrative-candidate-a-20261011` | 10-10 | Draft / PASS | **跨 Lane B+C**：除 3 篇 FTL 候选与素材包外，同时修改了 `evidence/CASE-001-ftl-source-ledger.md`（+36 行）。建议先把 `CASE-001` 证据补录拆出单合，再由作者盲审 FTL 候选正文。 |

### C. 已被后续 PR 取代，建议关闭（SUPERSEDED_CLOSE，共 1 个）

| PR | 分支 | 状态 | 理由 |
|---|---|---|---:|
| **#333** | `trial/kenshi-narrative-candidate-a-v4-20261011` | Draft / PASS | `main` 已合入 PR #334（`Kenshi v5`，commit `fe6bffb`），v4 已被正式取代，建议关闭以减少分支噪音。 |

### D. 必须返工、修 CI 红灯或拆解重切基线（REWORK_REQUIRED，共 12 个）

| PR | 状态与问题 | 明确返工要求 |
|---|---|---|
| **#308** | Draft / **CI FAIL `private-content-guard`**（70 files） | **硬阻断**：必须排查触发私有内容守卫的具体命中项，修正边界并按专题拆分，严禁绕过守卫。 |
| **#344** | Open / **CI FAIL `lint`×2**（2 files，CASE-031） | 修复 `research_lint` / `research_evidence_lint` 报错后复审。 |
| **#311** | Open / **CONFLICTING**（44 files，跨 Lane） | 混杂 `reader/index.html`、工具脚本、18 份证据账本与正文改稿；按 2026-10-11 总编决定拆分为“证据补录 / 工具修复 / 正文修订 / reader 原型”四条独立 PR，不直接强合。 |
| **#312 / #313 / #314 / #317 / #318** | Draft / 堆叠在 #311 之上 | 不能在 #311 未拆前合并。高价值项须从最新 `main` 单独重切：① **#313**（CASE-051 Zach Barth 2017 暂停与微软面试补证，先清 E006/E011 同源重复）；② **#312+#318**（证据计数脚本修复）；③ **#314**（Zach 改稿此前已被判 `REVISE_AGAIN`：修正 Ironclad 时点歧义、删除冗余解释与口号收尾，且须后于 #313 证据落库）。 |
| **#291** | Open / **CONFLICTING**（92 files，跨 Lane） | 63 案全量入库包过大且与 `main` 冲突，必须按主题分批拆小并重跑全量 lint。 |
| **#150 / #147 / #142** | Open / **CONFLICTING**（10 月初旧研究分支） | 先逐项核对核心结论是否已被后续 PR 吸收；未吸收部分从最新 `main` 重切干净分支。 |

### E. 待完善后转 Ready 的研究 Draft（DRAFT_PENDING，共 7 个）

`#350`（人文教育与游戏作者跨国比较，7 files，PASS，最接近可合）、`#340`（斯拉夫创作者动机）、`#329`（PvE/PvP 成对比较）、`#328`（比较意图与反例保留门）、`#324`（CASE-034 物理破坏证据）、`#287`（中国农民发明家史料）、`#85`（斯拉夫生态归档，53 files 建议拆小）。

### F. 另记 1 项 Lane B 本地校验警告（不越界修复）

本地运行 `python tools/research_evidence_lint.py` 退出码为 0，但检出 **18 条 warning**，全部集中在 `evidence/CASE-016-early-id-software-source-ledger.md`（E020–E037 缺少可解析的 `Source class` 字段）。按 Lane 分离纪律，登记交由 Lane B 专项修复，不在本轮书稿分支混改。

---

## 三、全书文本体检与本轮持续写作交付方案

对 `main` 现有 7 篇 Chapter（共约 4.1 万字符）和 14 篇 Profile 逐篇通读后，识别出阻碍成书的四个核心短板，并在本分支 `book/manuscript-continuous-writing-20261213` 集中推进解决：

### 短板 1：全书缺少“头与尾”
- **新增序言**：`book/chapters/00-preface-who-could-not-afford-to-make-games.md` — 《序言：那些本来“做不起游戏”的人》，立住全书总问题、六部人生链读法与反成功学边界。
- **新增尾声**：`book/chapters/08-epilogue-pricing-a-choice-without-a-standard-answer.md` — 《尾声：在没有标准答案的时代，把一次选择算清楚》，收束欧美、斯拉夫与中国对照样本，把书稿交回 2026 年读者的真实抉择。

### 短板 2：两篇核心支柱章节严重单薄（体量不足其余章节一半）
- **重度扩写升级 `book/chapters/02-buy-time-before-betting-your-life.md`**（基线 `8e46c1f`，原 98 行 / 3,425 字符）：在保留 FTL / Kenshi / Psyonix / early id 全部已核事实基础上，纳入 `Stardew Valley`（伴侣收入+兼职剧场引座员）、`Hollow Knight`（储蓄+伴侣全职工作+阿德莱德生活成本+Indie Fund）、`despelote`（孵化器网络+非稀释补助买 vertical slice→发行商）、`Red Hook / Darkest Dungeon`（育儿、房贷、无薪开发与发售前现金逼近底线），构成真正完整的风险与时间账本比较。
- **重度扩写升级 `book/chapters/07-success-buys-the-next-question.md`**（基线 `8e46c1f`，原 69 行 / 3,318 字符）：在保留 Subset / thatgamecompany / early id→Quake / Zachtronics 全部已核事实基础上，纳入 `The Witness`（前作留存收益自筹购买专家能力）、`House House`（公共资助+发行商→爆款→留存收益允许下一作试错）、`Playdead`（两作成功仍难抵消共同创始人治理与时间偏好冲突）、`Spiderweb`（三十年复利变成 Queen's Wish 转型税）、`Croteam`（保留技术底座改写产品语法、多年后另阶段换引擎的分期逃逸），补足压轴终章的重量。

### 短板 3：7 篇全书核心锚点人物在 `book/profiles/` 长期空白（且中国案例为 0）
本轮严格基于已核 canonical `cases/` 与 `evidence/`（零新增未核事实、零脑补细节），新增 7 篇完整人物传记，使 `book/profiles/` 从 14 篇扩充至 **21 篇**：

| 新建 Profile | 消费权威档案 | 填补的全书核心位置 |
|---|---|---|
| `book/profiles/lucas-pope-papers-please.md` | `CASE-003` + Ledger | Part I/II/V：大厂 AAA 老兵转个人作者的真正可迁移资产（工具、砍功能、公开验证与再就业退路） |
| `book/profiles/brendan-greene-pubg.md` | `CASE-032` + Ledger | Part IV：`Chapter 04` 明确点名缺失的“重组技术窗口”主锚（DayZ/Arma mod → H1Z1 → Bluehole 商业放大） |
| `book/profiles/factorio-wube.md` | `CASE-035` + `CASE-055` + Ledgers | Part IV/V/VI：不理想众筹转官网付费 Alpha + 强工程团队的技术止损纪律（与 `Limit Theory` 形成镜像对照） |
| `book/profiles/brigador-stellar-jockeys.md` | `CASE-026` + Ledger | Part III/V/VI：全书反复引用的头号“强执行但首发失败”市场可读性反例及 Up-Armored 修正史 |
| `book/profiles/sultans-game-double-cross.md` | `CASE-038` + Ledger | **首篇中国工作室 Profile**：从 200 人商业手游公司收缩后，老兵如何按已有能力反推项目、借既有小说种子对齐并直面人力透支代价 |
| `book/profiles/spiderweb-jeff-vogel.md` | `CASE-058` + Ledger | Part VI：在 PR #352 事实锁基础上重构为去术语化的完整人物传记（三十年 CRPG 复利与 `Queen's Wish` 转型账） |
| `book/profiles/croteam-talos-principle.md` | `CASE-060` + Ledger | Part VI：十余年 FPS 工作室如何保留底座改写产品语法、并在 2020 收购后另一制度阶段替换引擎的成熟逃逸对照 |

### 短板 4：入口索引同步与多端协同准备
- 同步更新 `book/README.md`、`book/chapters/README.md`、`book/profiles/README.md`、`book/START-HERE.md`、`book/EDITORIAL-INDEX.md`，使全部 9 篇章节（序言 + 01–07 + 尾声）与 21 篇人物传记均可一键可达并通过 `reader_layer_lint.py`。

---

## 四、给后续协同作者（含 DSH 等）的接力边界

本轮完成后，后续与 DSH 等协同推进下一轮精修时，建议按以下清晰边界分工（避免重复劳动或踩踏事实源）：

1. **审稿与保真核查（默认 `AUDIT_ONLY`）**：优先对本轮新增的 7 篇 Profile 与扩写后的 Ch00 / Ch02 / Ch07 / Ch08 执行独立双向 Fidelity Readback，检查是否存在隐性因果滑移、术语偏密或时效边界遗漏；仅输出具体句段批注，经作者确认后再改写。
2. **既有旧稿的定向精修队列**（本轮未触碰，留待下一轮分篇打磨）：
   - `book/profiles/stardew-valley.md`（51 行）、`undertale-toby-fox.md`（49 行）、`hollow-knight-team-cherry.md`（41 行）——先由 Lane B 补足同期访谈与时间线证据，再扩写；
   - `book/profiles/gunpoint.md`——承接 PR #351 试点，决定是否扩至全文并修正 TBW 引号；
   - `book/profiles/zach-barth-zachtronics.md`——待 Lane B 先合入 #313 的 `CASE-051` 补证，再做两段窄幅修订；
   - `book/chapters/01`、`03`、`04`、`05`、`06`——结合本轮新增的 7 篇 Profile 与 Ch02/Ch07 节奏，统一打磨过渡与去重复免责。
3. **Lane B 补证优先项**：修复 `CASE-016` E020–E037 source class 告警；处理 #344 lint 与 #308 guard；从 `main` 单独拆合 #313（CASE-051）与 #336 中的 `CASE-001` 证据补录。

---

## 五、本轮全部新稿与改写稿的 Fact Lock 与 Fidelity Readback 总表

> 本节在全部篇目落盘并完成终审回读后填充完整核验状态。所有修改仅限 `book/` 读者层；`cases/`、`evidence/`、`claims/`、`metadata/`、`schemas/`、`tools/` 零改动。

| 交付文件 | 类型 | 消费权威档案 | Baseline SHA | Fidelity Readback 状态 | 作者验收 |
|---|---|---|---|---|---|
| `book/chapters/00-preface-who-could-not-afford-to-make-games.md` | 新稿 | 全书 `BOOK-ARCHITECTURE` / 既有章节 | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/chapters/02-buy-time-before-betting-your-life.md` | 扩写升级 | `CASE-001/002/004/012/015/016/023/062` | `8e46c1f` | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/chapters/07-success-buys-the-next-question.md` | 扩写升级 | `CASE-016/020/047/051/052/056/057/058/060` | `8e46c1f` | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/chapters/08-epilogue-pricing-a-choice-without-a-standard-answer.md` | 新稿 | 全书已核案例与 `TEMPORAL-VALIDITY` | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/profiles/lucas-pope-papers-please.md` | 新稿 | `CASE-003` + Ledger | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/profiles/brendan-greene-pubg.md` | 新稿 | `CASE-032` + Ledger | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/profiles/factorio-wube.md` | 新稿 | `CASE-035` + `CASE-055` + Ledgers | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/profiles/brigador-stellar-jockeys.md` | 新稿 | `CASE-026` + Ledger | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/profiles/sultans-game-double-cross.md` | 新稿 | `CASE-038` + Ledger | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/profiles/spiderweb-jeff-vogel.md` | 新稿（精修 #352） | `CASE-058` + Ledger | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
| `book/profiles/croteam-talos-principle.md` | 新稿 | `CASE-060` + Ledger | 新增 | `PRESERVED`（待终审确认） | `AUTHOR_REVIEW_PENDING` |
