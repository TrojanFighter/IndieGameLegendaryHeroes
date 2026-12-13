# CASE-030 Evidence Ledger — 重装前哨 / Team Ranger

- Last verified: 2026-12-09
- Status: RESEARCHING — PRIMARY & MEDIA SOURCES RECOVERED
- Case: [CASE-030](../cases/CASE-030-outpost-infinity-siege.md)
- [未核原稿存档](../sources/research-intake/CASE-030-outpost-infinity-siege-unverified-20261005.md) 保留旧分支说法供对照，不承担事实证明。既有 `E001`–`E005` 编号继续保留为未核线索指针（现已被 `E007`–`E012` 实证来源取代）；新核验来源使用 `E007`–`E012`。

## E001 — 早期人数与 prototype（旧线索，已被 E007 替代）

- Source class: H — unverified research-intake lead; superseded by E007.
- Source locator status: SUPERSEDED_BY_E007（原 `https://youxiputao.com/article/24303` 于 2026-12-09 访问返回 HTTP 404；原文已由游戏葡萄搜狐号官方转载 E007 核回）。
- Confidence: UNKNOWN（单独条目不作为证明，事实请引用 E007）。
- Claim use: 仅保留历史编号追溯；不再单独引用。

## E002 — 制作人复盘（旧线索，已被 E010 替代）

- Source class: H — unverified research-intake lead; superseded by E010.
- Source locator status: SUPERSEDED_BY_E010（原 `https://youxiputao.com/article/26272` 于 2026-12-09 访问返回 HTTP 404；原文已由游戏葡萄 TapTap 官方号与网易号转载 E010 核回）。
- Confidence: UNKNOWN（单独条目不作为证明，事实请引用 E010）。
- Claim use: 仅保留历史编号追溯；不再单独引用。

## E003 — 公司组织归属（旧线索，已被 E008 替代）

- Source class: H — unverified research-intake lead; superseded by E008.
- Source locator status: SUPERSEDED_BY_E008（原文已由游戏葡萄搜狐号官方转载 E008 核回）。
- Confidence: UNKNOWN（单独条目不作为证明，事实请引用 E008）。
- Claim use: 仅保留历史编号追溯；不再单独引用。

## E004 — 公司管理层生产说明（旧线索，已被 E009 / E011 替代）

- Source class: H — unverified research-intake lead; superseded by E009 and E011.
- Source locator status: SUPERSEDED_BY_E009_E011。
- Confidence: UNKNOWN（单独条目不作为证明，事实请引用 E009 / E011）。
- Claim use: 仅保留历史编号追溯；不再单独引用。

## E005 — 留存指标反思（旧线索，已被 E012 替代）

- Source class: H — unverified research-intake lead; superseded by E012.
- Source locator status: SUPERSEDED_BY_E012。
- Confidence: UNKNOWN（单独条目不作为证明，事实请引用 E012）。
- Claim use: 仅保留历史编号追溯；不再单独引用。

## E006 — Steam 当前平台身份与发售日期

- Source class: P0 — platform listing.
- Title: 重装前哨 / Team Ranger — Steam store / app details。
- Author / Institution: Valve / Steam；商店元数据由项目方提供。
- Publication date: 2024-03-26（API `release_date` 字段；商店动态字段不代表历史全部版本）。
- Accessed: 2026-12-09
- URL: https://store.steampowered.com/app/1566690/
- API: https://store.steampowered.com/api/appdetails?appids=1566690&l=schinese
- Source-derived fields:
  - Name = `重装前哨`；
  - Developer = `Team Ranger`；
  - Publisher = `Lightning Games`；
  - Release date = `2024 年 3 月 26 日`。
- Confidence: HIGH for current platform fields and listed release date.
- Boundary: 不证明历史股权、融资金额、雇佣关系、早期或峰值人数，也不能单独说明发行方具体投入了多少人力或预算。

## E007 — 2022 同期采访：制作人十年履历、前作停项与“6人10个月”原型验证

- Source class: P0/P1 — contemporaneous developer interview (2022-09).
- Title: 6人研发10个月，这款「奇葩」的UE5游戏满足了玩家的幻想？
- Author / Institution: 严锦彦 / 游戏葡萄（搜狐号官方账号转载）
- Publication date: 2022-09-29
- Accessed: 2026-12-09
- URL: https://www.sohu.com/a/589103416_204824
- Archive note: 原稿曾引用 `https://youxiputao.com/article/24303`，2026-12-09 实测返回 HTTP 404；搜狐号“游戏葡萄”保存完整正文与署名。
- Source-derived facts:
  - TeamRanger 被称为吉比特旗下的一支团队；制作人“吉他果”（李秋果）截至 2022 年采访入行第十年；
  - 职业前史：最早在尚游端游 MMO《诺亚传说》任策划，后先后加入 Gameloft 与谷得游戏，参与买断制动作手游《十三煞》（TapTap 6.7 分）；后带团队加入吉比特；
  - 2018 年团队在吉比特制作 4V4 IO 游戏《砰砰小怪兽》（TapTap 测试 9.2 分），因版号寒冬无法正式上线，且团队长期满编导致多阶段人员冗余、成本高昂，项目停止开发；
  - TeamRanger 初创时原有伙伴部分并入美术中台或其他团队，一度仅吉他果一人；随后他找来 Gameloft 时期认识的程序“墨墨”，两人从 Unity 转向 UE4，用 10 个月制作《生化危机》风格动作冒险《梦神计划：序章》（Steam 82% 好评率，但未达公司立项标准）；
  - 吸取《梦神计划》一次性箱庭/剧情资源消耗过高的教训后，转向可重复游玩的生存+射击+RTS+塔防《重装前哨》；最初团队仅 6 人、没有美术（直接使用商业素材），用敏捷方式 10 个月迭代 8 个玩法版本，并主动制作宣传视频统一方向；
  - 2022 年初首曝视频在无预热宣发和活动节点下在 B 站突破百万播放；至 2022-09 采访已正式立项并招聘概念设计、地编等资深人才。
- Confidence: HIGH for timeline, prior projects and team statements as reported contemporaneously.
- Boundary:
  - “6 人”是立项前原型期核心人数，不代表正式立项后及发售时总规模；
  - B 站百万播放量不等于愿望单、留存或商业销量；
  - 具体开发预算与个人薪酬未公开。

## E008 — 2023 发行负责人采访：Team Ranger 内部创业归属、愿望单构成与发行边界

- Source class: P0/P1 — publisher executive interview (2023-08).
- Title: 连续赌赢两个爆款，背靠国内大厂，起底一家低调的全球发行商
- Author / Institution: 严锦彦 / 游戏葡萄（搜狐号官方账号转载）
- Publication date: 2023-08-23
- Accessed: 2026-12-09
- URL: https://www.sohu.com/a/714300076_204824
- Source-derived facts:
  - 采访对象胡江洋 2019 年受雷霆 CEO 翟健邀请加入，创建并负责雷霆 PC 主机发行品牌 Lightning Games（团队自身在雷霆内部定位为需自负盈亏的“内部创业团队”，初期维持 6 人以内，后扩充至 13 人）；
  - 关于《重装前哨》的组织身份，胡江洋原话表示：“严格意义上来说，它不算是我们部门、团队的自研，它属于吉比特雷霆另一个内部创业团队。制作人李秋果和我是前后脚过来的，在《重装前哨》之前，他们做了一款恐怖射击游戏，当时就是我们团队做的发行。”
  - 发行合作并非强制绑定：胡江洋称内部自研项目“如果觉得内部的发行服务不好，也可以去找其他发行商”；
  - 截至 2023-08，《重装前哨》已宣布跳票至 2024 年 2 月（最终 2024-03-26 发售，见 E006），主要因研发对视觉要求严格及 UE5 引擎性能优化难度高；
  - 当时游戏 Steam 愿望单接近 40 万（位列国产游戏第二），其中“只有 20% 多是中国大陆用户”；胡江洋并称其团队对各平台视频结构做过研究，这也是《重装前哨》B 站视频在无辅助推广下获数十万、上百万播放的原因之一。
- Confidence: HIGH for attributed executive statements and contemporaneous 2023-08 wishlist composition claim; MEDIUM on the independent causal weight of publisher video optimization versus product concept.
- Boundary:
  - 40 万愿望单与海外占比来自发行负责人在 2023-08 采访中的口述，未附 Steam 后台截图审计；
  - 内部创业团队的股权激励、分成与内部结算规则未公开。

## E009 — 2024-03 吉比特业绩电话会议：卢竑岩首谈《重装前哨》口碑问题与不减人力

- Source class: P0/S1 — listed-company earnings-call transcript summary by industry press.
- Title: 吉比特卢竑岩：优化“小步快跑”研发策略；不会减少《重装前哨》开发人力
- Author / Institution: 游戏日报（责任编辑：鸡腿）
- Publication date: 2024-03-29
- Accessed: 2026-12-09
- URL: https://news.yxrb.net/2024/0329/3913.html
- Source-derived facts:
  - 在 2024-03-29 吉比特 2023 年财报后电话会议上，董事长卢竑岩直言《重装前哨》刚上线后“目前数据和口碑都不太好，具体的数据不太适合透露”；
  - 其总结与制作人沟通后的三点问题：1）团队较新、用 Unreal 引擎驾驭难度高，前期出现卡顿优化问题；2）产品设计节奏有问题，“玩家玩起来不太爽”；3）宣发素材和 PV 容易误导玩家，“让玩家觉得货不对板”；
  - 卢竑岩明确表示项目组正在优化、“人力也不会减少”，并称对团队本身仍比较看好；
  - 在回答公司总体“小步快跑”策略时，卢竑岩表示今后立项环节要更谨慎，“未来我们会要求玩法本身要能承受住更深的养成线，把能解决长留问题作为一个基本要求”。
- Confidence: HIGH for management's immediate post-launch public diagnosis.
- Boundary:
  - 电话会议未披露《重装前哨》具体销量、成本或单项目损益；
  - “承受更深养成线与长留问题”是针对吉比特整体立项策略的回答，与单机买断制制作人在 E010 对“硬套留存”的反思之间存在重要制度张力，不得合并为单一主张。

## E010 — 2024-10 制作人复盘访谈：商业手游标准导致“思路变形”、管理尺度失配与《重装前哨2》

- Source class: P1 — developer postmortem interview (7 months after launch).
- Title: 从备受期待到首发崩盘，上市公司董事长却对制作人说：咱都没垮
- Author / Institution: 严锦彦 / 游戏葡萄（TapTap 官方版主发布；网易号同步转载）
- Publication date: 2024-10-25
- Accessed: 2026-12-09
- URL: https://www.taptap.cn/moment/599101926432312276
- Secondary mirror: https://www.163.com/dy/article/JFCHS8R805268BP2.html （原稿引用 `https://youxiputao.com/article/26272` 于 2026-12-09 返回 HTTP 404）。
- Source-derived facts:
  - 发售前曾达 Steam 愿望单国产游戏第二（报道称仅次于《Party Animals》）；发售后首日评价“褒贬不一”，最低好评率一度跌至 27%，至 2024-08“重返黎明基地”大更新后回升至 66% 褒贬不一；
  - 李秋果复盘三大核心问题：
    1. **宣发与开局体验错位：** 2022 首曝后发现大场面最吸量，后续宣传刻意放大规模化塔防场面，导致玩家忽略生存标签、以为更像塔防爽游，进游戏前期却大量在阴暗房间与野外捡垃圾；
    2. **品质打磨与被迫上线：** 前期已跳票两次，且团队担心超过立项开发周期被砍，遂未继续延期也未改发 EA（认为当时已非 EA 阶段、且团队实力成本难承受正式版更高预期、亦担心背负“EA 跑路”恶名）；首日出现两个严重崩溃，“基本十个玩家里有两个玩家玩不了”；
    3. **商业化与手游指标导致“思路变形”：** 因是公司第一款买断制单机、缺少经验与考核标准，制作人继续按商业手游立项标准（留存数据、在线时长、小步快跑测试数据验证）推进；为提高留存和在线时长证明项目前景，扩大生存占比并反复拉长循环，“玩家留存和游戏时长都在提升，但实际上游戏内容量并没有多少变化，这就意味着游戏变肝了”；项目会上亦曾设想过“长流数据”与未来商业化；
  - **团队扩张与管理失配：** 早期 6 人阶段约 80% 内容由制作人手搓；扩充到约 30 人规模后仍保持“80% 时间做业务、20% 时间做管理”，信息同步不足，部分成员被动按“那是秋果想要的”执行；
  - **公司支撑与续作：** 2019 年李秋果向卢竑岩提出启动单机方向，双方共识为锻炼团队能力与建立口碑；上线第二天卢竑岩表态“投资人没有垮”、保留团队；经历风波后团队约 90% 成员留下继续开发《重装前哨2》，2024-10 时团队正筹备将规模扩充到比此前的 30 人更多，但亦面临有经验单机人才难招、期望薪资仍对标手游高峰期的问题。
- Confidence: HIGH for producer's own causal diagnosis, process history and approximate team-scale anchors.
- Boundary:
  - 系发售七个月后的当事人自述复盘，难免存在事后结构化；
  - “约 30 人”与“90% 留下”为口述概数，尚缺完整 credits 与逐月 headcount 表；
  - 制作人主动承担“很多压力都是自找的”，但仍不能单凭此访谈定量拆解“主观沿用旧标准”与“公司隐性考核预期”各占多少权重。

## E011 — 2024-10 吉比特三季报沟通：公司大盘口径与继续支持《重装前哨2》

- Source class: S1/P0 — financial press coverage of Q3 2024 earnings call.
- Title: 面对业绩下滑，吉比特董事长回应质疑：“我没有躺平”
- Author / Institution: GameLook
- Publication date: 2024-10-30
- Accessed: 2026-12-09
- URL: http://www.gamelook.com.cn/2024/10/557110/
- Source-derived facts:
  - 吉比特 2024 年 1–9 月总营收 28.18 亿元（同比下降 14.77%），归母净利润 6.58 亿元（同比下降 23.48%）；同期境外营收 3.69 亿元（同比增长 99.57%），财报口径提示“考虑研发成本，海外游戏业务整体尚未产生盈利”；
  - 卢竑岩在业绩会上重申公司不走买量路线、坚持围绕制作人热爱立项；即使在《重装前哨》商业表现未达预期后，因团队总结经验并有信心改善，公司仍支持《重装前哨2》；
  - 卢竑岩同时指出公司部分自研项目扎堆回合制 MMO 与放置修仙，“受到公司以前产品影响”，未必出自制作人真热爱。
- Confidence: HIGH for listed-company financial figures and management statements.
- Boundary:
  - **严格财务边界：** 28.18 亿元营收与“境外业务整体尚未盈利”均属上市公司多项目汇总口径，**严禁**据此反推《重装前哨》单项目开发成本或亏损额。

## E012 — 2025-03 卢竑岩长访谈：“放养式”管理与“4/2/1 留存兜底标准”的系统性复盘

- Source class: P1/S1 — founder/chairman long-form interview (2025-03).
- Title: 吉比特董事长卢竑岩回应一切：没有大裁员，我没躺平
- Author / Institution: 托马斯之颅、严锦彦 / 游戏葡萄（腾讯新闻官方账号发布）
- Publication date: 2025-03-01
- Accessed: 2026-12-09
- URL: https://news.qq.com/rain/a/20250301A067F800
- Source-derived facts:
  - 卢竑岩公开反思吉比特过去在鼓励自下而上立项时采取“放养”方式：主观上为避免老板喜好干扰制作人而几乎不设系统性评审，客观上只设置相对较低的留存兜底标准（如“4、2、1”：次留 40%、七留 20%、月留 10%）；
  - 结果发现：“很多制作人都需要标准，来告诉自己‘我过了一关，我的项目是安全的，我是可以继续做下去的’。所以，当公司的标准只有留存指标的时候，他们就只关注留存。”制作人一旦测出尚可的留存数据便不敢大改，或模仿高留存设计，最终做出缺乏核心趣味的产品；
  - 同时指出自己长期假设制作人拥有同等安全感，但实际许多一线员工和制作人缺乏安全感，老板随口建议也容易被当成指令执行而导致“动作变形”；
  - 2025 年初吉比特重启项目评审会、收紧同质化在研项目，并明确公司认可三类成功标准：好玩且商业成功、好玩但收支平衡甚至微亏、以及技术探索型项目。
- Confidence: HIGH for company-level governance mechanism and evaluation failure diagnosis.
- Boundary:
  - 本访谈复盘的是吉比特全公司多条产品线的共性研发管理问题，并非《重装前哨》单项目的专题复盘；
  - 需与 E010 交叉对照：E012 说明公司确有“以留存作客观安全线”的制度环境，E010 说明单机制作人在缺少买断制标尺时同样主动沿用了该标准，两者共同构成组织客观标准缺失与个体主观沿用之间的互动证据。
