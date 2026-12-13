# 130 案研究深化、Lane B 证据债清零与交互式矩阵产品设计规格

© 2026 洪荒行者。All Rights Reserved.

- Status: `DESIGN_BLUEPRINT / AUTHOR_REVIEW_PENDING`
- Date: `2026-12-13`
- Scope: 严格遵循“Lane C 发现问题登记移交、不擅改研究层”边界，基于 `metadata/research-stats.json` 实测快照（130 案、15 条 Claim），系统输出 **130 案研究成熟度深化规划、Lane B 证据台账修正总账、Failure Workshop `FW-006`–`FW-012` 待建专题规格**，以及**下一代零依赖交互式《独立游戏生产史图谱浏览器》静态网页产品规格**。

---

## 一、130 案与 15 条 Claim 现状体检与深化路线图

依据实测快照 [metadata/research-stats.json](../../metadata/research-stats.json)：
- **Case 层（130 案）**：状态 `RESEARCHING=129`、`SKELETON=1`（`CASE-030`）；证据强度 `high=89`、`medium=40`、`low=1`；解释重要度 `critical=58`、`high=71`、`medium=1`。
- **Claim 层（15 条）**：`SUPPORTED=10`、`UNVERIFIED=4`、`WEAK=1`；证据强度 `medium=10`、`low=5`。

### 1. 优先清零的三类研究债（移交 Lane B 分批推进）

1. **唯一 `SKELETON` 破冰（`CASE-030 Outpost: Infinity Siege / Team Ranger`）**：
   - 目标：完成独立资格审计（工商/母公司归属、核心前史、范围膨胀与发售反馈），不预设企业内部负例结论；达标后由 `SKELETON` 升至 `RESEARCHING`，使全库 130 案清零骨架状态。
2. **40 份 `medium` 证据强度档案定点补强（优先补“账本与外围缺口”）**：
   - 优先挑选其中已进入 S 级出版候选的案例，围绕 `OPEN-QUESTIONS.md` `OQ-007`（资本时点/控制权/回收）与 `OQ-009`（发行商能力采购编码）补入一手 GDC 复盘、财务/税务披露或官方博客，把 `medium` 升为 `high`。
3. **4 条 `UNVERIFIED` + 1 条 `WEAK` Claim 升级验证**：
   - 针对尚未达 `SUPPORTED` 的命题，禁止靠再堆正面爆款凑数；按 [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md) 要求，优先从已有 130 案和固定队列笔记（`031`/`033`/`045`/`055`）提取反例、分母与条件边界，决定升级为 `SUPPORTED`、`CONTESTED` 或改写命题边界。

---

## 二、本轮亲核原件暴露的 Lane B 证据台账修正总账

以下问题均在本轮 Lane C 原件核读与 pre-commit 检查中实测发现，为严守研究/编辑边界未直接修改历史台账，现统一打包移交 Lane B 建小 PR 逐项清零：

| 优先级 | 涉及对象 | 实测发现的问题 | 建议 Lane B 动作 |
|---|---|---|---|
| **P0** | `CASE-062` Red Hook | 亲核一手 GDC 2018 现场报道（Alex Wawro，Game Developer，2018-03-20，含 50 万美元要约与房贷争论关键细节）尚未入账；旧台账 `E003`（RPGWatch）、`E005`（RPG Informer，404）、`E006`（Gamespresso，403）存在失效或访问阻断 | 补录 Alex Wawro 报道为 `E007`；为 `E003`/`E005`/`E006` 补存 Wayback Machine 镜像链接并标注 `E005` 孤数弃用边界 |
| **P0** | `CASE-050` Nomada Studio | 每次 `pre-commit`/`pre-push` guard 均触发两条非阻断 `REVIEW-004` 提示（`cases/CASE-050-nomada-gris-neva.md:280` 与 `evidence/CASE-050-nomada-gris-neva-source-ledger.md:19`） | 核查该两行触发原因，在不改变事实前提下规范格式或确认豁免 |
| **P1** | `CASE-058` Spiderweb | 台账 `E010` 记发表日为 `2021-08-23`，实读 Substack 原页标为 `Aug 17, 2021` | 核对发帖/修订时间戳并统一台账日期 |
| **P1** | `CASE-038` 苏丹的游戏 / `CASE-003` Papers, Please | 触乐 2025-04-14 原页偶发 502；`CASE-003` `E002` 原链稳定性待加固 | 补录权威镜像或存档日期快照 |
| **P1** | `CASE-016` Early id Software | 早期台账 `E020`–`E037` 存在历史 source class 细化空间（区分访谈、纪录片与事后回忆录） | 按 `AGENTS.md` 第 3 节规范重标视频/演讲/书籍类证据等级 |
| **P2** | `translation_lint.py` 3 条 `STALE` 告警 | 源自既有基线与 `wip/local-case030-i18n-lint-20261213` 归档分支的英译哈希差（0 errors） | 待作者裁定 WIP 分支合并策略后统一同步双语译文哈希 |

---

## 三、Failure Workshop 扩建蓝图：`FW-006` ~ `FW-012` 七份待建失败专题规格

当前 [failure-workshop/README.md](../../failure-workshop/README.md) 已有 `FW-001`–`FW-005`。在 130 案新样本支撑下，建议将以下 **7 类高频、高杀伤力失败机制**沉淀为独立 Failure Workshop 解剖文件（避免读者只在成功故事里学到半截经验）：

| 编号 | 拟建专题 | 锚定核心实证案例 | 核心解剖命题 |
|---|---|---|---|
| `FW-006` | **众筹超募综合症：毛额如何变成范围爆炸器** | `CASE-068` Broken Age、`074` Shovel Knight、`107` Mighty No. 9、`117` Hyper Light Drifter | 拆解“扣税/平台费/实体回报/多平台承诺”四重黑洞，建立“账面众筹 × 60%”保守净额公式 |
| `FW-007` | **爆红后的架构债与组织重构泥潭** | `CASE-017` Among Us、`076` 太吾绘卷、`066` Earthblade | 为何“原本能跑的小作”一旦销量翻百倍、团队扩编，旧代码与旧流程会瞬间反噬 |
| `FW-008` | **EA 社区治理失守与情绪化公关危机** | `CASE-089` 鬼谷八荒（反例） vs `CASE-122` 修仙模拟器、`086` No Man’s Sky（翻盘对照） | 对比“私域/合规冲突 + 情绪对线”与“沉默高频兑现更新”的口碑弹性差异 |
| `FW-009` | **发行商解体、渠道关停与失权自救** | `CASE-114` Rain World（Adult Swim 关停失权多年）、`067` VIDEOBALL、`029` 边境 | 发行合约中的“IP 回收条款、平台后台权限、解约触发器”生存底线 |
| `FW-010` | **合伙人股权、控制权与对赌退出纠纷** | `CASE-056` Playdead、`087` Subnautica / Krafton、`088` Disco Elysium / ZA/UM | 为什么“理念相同的好朋友”在赚钱后最容易因少数股权、IP 归属与 Earn-out 撕裂 |
| `FW-011` | **高口碑商业失败与品类不可读陷阱** | `CASE-026` Brigador、`048` The Magic Circle、`067` VIDEOBALL | 为什么“同行称赞、评分很高”依然无法换来自然销量与多人在线密度 |
| `FW-012` | **技术强项变陷阱：无止损的引擎与完美主义黑洞** | `CASE-054` Limit Theory、`125` FEZ 五年地狱、`121` 风来之国六年失控 vs `055` Wube 止损对照 | 区分“为体验服务的自研工具”与“吞掉交付日期的技术自嗨” |

---

## 四、下一代静态离线交互产品规格：《独立游戏生产史图谱与故事矩阵浏览器 v2》

当前单文件离线 HTML（`独立游戏英雄传说-Fusion增订审阅本.html`）已完美解决“离线连读全书”需求。下一步面向中国开发者社群与开源仓库读者，可基于仓库既有 JSON 真相源打造零后端、单目录静态网页应用（可部署 GitHub Pages 或双击本地打开，**严守零外部 CDN 依赖**）：

### 1. 数据流架构（单一真相源，拒绝手抄二次维护）
- **输入真相源**：直接由构建脚本读取 `metadata/cases.json`、`metadata/claims.json`、`metadata/research-stats.json`、`book/STORY-MATRIX.md` 与 `book/profiles/*.md` 索引，编译生成内嵌 JSON 数据块，保证与仓库 100% 同步。
- **元数据扩展建议（向后兼容可选字段）**：后续在 `cases.json` 中可选增量编码 `region`（中国大陆/台湾/东亚/北美/欧洲/全球南方）、`identity_class`（`INDIE` / `NON_INDIE_COMPARATOR` / `TRANSITION`）、`runway_types[]`、`periphery_types[]`、`life_routes[]`，驱动前端精准过滤。

### 2. 四大核心交互视图设计
1. **视图一：130 案多维交叉筛选器（Matrix Explorer）**
   - 左侧芯片筛选项：身份红线（默认高显区分独立 vs 企业对照，永不混排）、地区、资金跑道类型、发行/外围模式、关联 Claim（C001–C015）、证据成熟度。
   - 右侧实时卡片墙：每张卡片只露 4 项硬事实（团队核心/外围、跑道、核心机制、最大代价/边界），点击弹出完整传记与研究台账回链。
2. **视图二：双案并排对照台（Side-by-Side Comparator）**
   - 允许读者任意勾选 2 个 Case（或一键加载内置经典对照，如“修仙模拟器 vs 鬼谷八荒”、“Dave the Diver vs 戴森球”、“Wube vs Limit Theory”、“World of Goo vs Shovel Knight”），自动生成 6 行结构对照表，强化“没有万能配方，只有条件差异”的认知。
3. **视图三：开工前五维诊断器（Interactive Self-Audit）**
   - 把 [Life Routes 2.0 蓝图](blueprint-life-routes-and-diagnostic-system-2026-12-13.md) 中的五维 15 题做成纯前端本地运算表单（**数据不出浏览器、不上传任何隐私**），提交后不打励志分数，而是直接标出触发的红灯维度并推送对应的 3 篇反例传记与 1 份 Failure Workshop 解剖。
4. **视图四：Claim 证据图谱（Evidence Graph）**
   - 选中任意一条核心命题（如 `C002` 跑道、`C007` 降本重构、`C010` 市场即生产），以双栏并列展示“支持案例”与“反压力/边界案例”，让读者直观看到每一条道理的适用边界而非盲信金句。

### 3. 工程验收硬门（供后续前端实现阶段照单检查）
- 纯静态 HTML/CSS/JS，零第三方 CDN、零追踪脚本、本地 `file://` 直接可用；
- 强制视觉红线：所有 `NON_INDIE_COMPARATOR` 与 `SKELETON` 卡片带显式徽标与警示底色，不可与正式独立英雄混色展示；
- 任何链接变动均通过仓库相对路径与存在性脚本校验，与 `tools/research_lint.py` / `tools/reader_layer_lint.py` 零冲突。
