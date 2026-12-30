# 《奇蛋物语》同人动画短片（可灵 4.5 Preview）

> 非官方、非商业、不仿冒官方的同人创作。定位：用可灵 4.5 Preview（`kling-video-v4_5_preview`）文生视频，一次直出画面 + 中文女声旁白 + 背景音乐 + 音效的 15 秒短片。
> 仓库内**只存档 Markdown 笔记**；图片 / 视频 / 音频 / 提示词 / 抽帧 / 参考板全部在 `D:\dataset\歌曲动画\wonder_egg_pv\`，不入 git。

## 文档

| 文件 | 内容 |
|---|---|
| `character_bible.md` | 人设与设定手册：大户爱硬指标（钴蓝短发 + 呆毛 + 空心三角发夹 + 右金左蓝异色瞳 + 亮黄向日葵卫衣）、宁瑠 / 璃夏、表账里账、蛋与场景设定、**§5.3–5.4 敌人（视而不见 / 奇凶）与 ep1 桥段（2026-12-27 核对修正）**、第 1–3 集速查、素材索引 |
| `character_notes.md` | 第 1–3 集人设/场景核对初版笔记（结论已并入上表，保留核对轨迹与来源链接） |
| `ep01_faithful_plan.md` | **EP01「孩子的领域」忠实分镜方案 v4（已锁定）**：21 段 × 15 s ≈ 5′15″、桥段全留、中文配音；原作逐场核对表（16 场）、被推翻的旧稿点、分镜表、中文台词清单、尺度约束、成本与制作路径 |
| `series_outline.md` | **剧集走向大纲 v1**：四阶段制作流程（S0 大纲→S1 分镜→S2 关键帧→S3 视频，阶段闸门与回退规则）；EP01 留给后续的 4 个钩子；**A×B 合流已拍板**（单元剧外壳 + 小糸线暗线） |
| `ep02_outline.md` | **EP02「看客」分集大纲 v1（S0 已锁定）**：A×B 合流第一集；水濑栞人设、大礼堂 / 看客 / 奇凶「镜头之墙」、与 EP01 的镜像结构、21 段骨架、台词定稿、声音设计、尺度约束、小糸照片钩子（候选 A：小糸也买过蛋） |
| `ep02_storyboard.md` | **EP02「看客」逐段分镜（S1 已过审；S2 定妆 v2 修订已出、待审）**：21 段逐段首帧/分镜时间轴/台词时间窗/声音/风险；通用锚点、台词总表、S2 关键帧清单；**§9 S2 出图记录（v2：D2 单手举机 v3 / D3 重出 v2b / D4 方案 A；含 D2「屏幕朝外」设计备注与手姿修订理由）** |
| `ep01_s2_prompts.md` | **EP01 S2 定妆提示词草稿 v1（待审，未出图）**：D1–D12（角色 5 + 场景/道具 7）可复制 prompt；顺带补齐「爱的定妆 / 扭蛋机 / 工具柜 / 校舍走廊」的库存缺口，EP02 可反向复用 |
| `storyboard_longform.md` | ⚠️ 已作废（历史稿）：长片分段脚本 v3「看见」11 段 × 15 s；已被 `ep01_faithful_plan.md` 取代 |

## 当前进度（2026-12-27）

| 阶段 | 状态 | 说明 |
|---|---|---|
| v1 样片生成 | ✅ 已出片 | `kling-video-v4_5_preview`，15.04 s / 848×480 / 24 fps / H.264 + AAC 立体声 44.1 kHz；消耗 60 积分（余约 135.8）。generationId `AXx4akCaXlk9aNzultNHUHI6Uwi-Pqy_Vm-qCAD6tcHpKaIvttd3pMb5_PtijSrIB22s5MIT` |
| v1 质检 | ✅ 通过（带偏差） | ASR 复核四句旁白与脚本一致；片名「奇蛋物语」原生渲染正确；画面含平台水印（AI生成 / 可灵 AI 4.5 Preview）。**人设错误**：棕发、双琥珀瞳、米白卫衣、百褶裙，均为正片所无 |
| 正片人设核对 | ✅ 完成 | 依据官方设定稿 + 第 1–3 集公开截图，见 `character_bible.md` |
| v2 提示词 | ⏸ 弃用 | 原 15 s 单条「蛋碎·梦境」脚本；因改为长片分段 + 双世界主旨，未提交 |
| v3 长片分段方案 | ⚠️ 作废 | 11 段版与正片第 1 集多处不符（名台词、久留美造型、鞋柜人数、卷纸轴等），已由 v4 取代 |
| v4 EP01 忠实方案 | ✅ 已锁定 | 21 段、桥段全留、中文配音；按“大纲→分镜→关键帧→视频”四阶段推进，未生成视频、余额 135.8；详见 `ep01_faithful_plan.md` |
| v5 剧集大纲 | ✅ 已拍板 | `series_outline.md`：走 **A×B 合流**（单元剧外壳 + 小糸线暗线）；EP02–EP05 四个单元 + 每集一块小糸碎片，EP06 主线集，EP07 finale |
| v6 EP02 大纲 | ✅ 已锁定 | `ep02_outline.md`：标题「看客」；栞设定 / 奇凶「镜头之墙」/ 破局机制「抬头→表情包失效→砸大屏」/ 照片候选 A / 现实段只留母亲+电视 / 爱的自白在 E02-12，均按推荐定 |
| v7 EP02 分镜 | ✅ S1 已过审 | `ep02_storyboard.md`：21 段首帧 + 时间轴 + 台词时间窗；S1 小改：E02-09「这边！」改由爱说、兜帽在 E02-08 交给栞、照片中蛋为淡粉、小糸只给侧影 |
| v8 EP02 S2 定妆（首轮） | ⚠️ 已废弃（被 v9 取代，存 `v1/`） | ImageGen 4 张，2688×1536，不耗可灵积分。D1 栞三视图+3表情 ✅ ｜ D2 看客 3 姿态 ⚠（双手捧举＋指尖搭屏，像"捧发光牌子"）｜ D3 镜头之墙 ⚠（平面贴纸感、中央屏缺大字块、不够真实震撼）｜ D4 旧大礼堂 ❌（屏幕朝入口非舞台） |
| v9 EP02 S2 定妆修订 | ⏳ 待审（v2 已出） | ImageGen 出 5 张（含 1 张试作弃用），不耗可灵积分。D1 沿用 ｜ **D2 v3 改右手单手竖举手机**（拇指扣边框、四指托背、屏面无手指；§9 记「屏幕朝外＝以屏代脸」设计理由与代价）｜ **D3 重出 v2b 正稿**（极低机位、手臂+手机层层叠叠成墙、中央十几倍巨竖屏＝模糊侧影+粗大假字块、前景 2 个极小少女背影作尺度参照；纯墙无人物版 `v2a` 在 `alt/`）｜ **D4 按方案 A 重出 v2**（机位在舞台台口朝观众席看，每张座椅一部亮屏手机、屏幕全部朝镜头＝朝舞台） |
| v10 EP02 S2 模型试跑 | ⏳ 待审（5 张全存 `alt/`，正稿未动） | MiniMax H3 带 D1 参考重跑 D2 ⚠（西装回炭深灰、头部无脸成立，但**手指压屏面**复发→不采用）｜ **可灵 v4 `kling-image-v4` 同提示词跑 D1–D4**：**D2 ✅ 本轮最成功**（炭深灰西装、右手单手竖举、食指贴右边框不压屏、冷白光斑自然，可与默认 v3 二选一）；D1 ✅ 可用（表情全对，但画风更粉、头发过肩偏长，默认版更贴设定）；D3 ⚠（中央屏=清晰少女侧脸**无假字块**、手墙变放射状规则臂阵、皮肤偏 3D）；D4 ⚠（丝绒做旧极好，但每张手机屏都是同一张"五点光斑"图案，一眼复制粘贴） |
| 旧讨论稿记录 | 历史 | 2026-12-27 02:25：名台词更正为「我已经怒不可遏了！」；久留美造型补正（栗红侧扎长发 + 黄蝴蝶结 + 蓝眼 + 灰白衬衫制服）；补回萤火虫→扶梯→扭蛋机、老师家访、卷纸轴成嘴、视而不见"只追蛋中少女"机制；21 段 × 15 s ≈ 5′15″，见 `ep01_faithful_plan.md`。未提交生成，余额仍 135.8 |

- v1 样片可凭 workRef `AWJXsv4j9mXITLHBRu1QBHzMDltlpjfi5pEllVEVKZXQa_9kI7MEiyJ6IocrofToSHkpYQDH` 升 1080p，`canUpscaleFinal=true`，截止 2027-01-09 17:51（+08:00）。
- 下一步：等用户审 S2 定妆 v2 正稿与 v3 模型试跑（重点：D2 用默认 v3 还是可灵 v4）→ 过审后出 S2 第二批首帧 F01–F21（＋F21b）；EP01 的定妆图与首帧（S2，ImageGen 不耗积分）可并行。**可灵积分 135.8 未动**（可灵 4.5 Preview 15 s / 480p = 60 积分/段；ImageGen 约 5–10 积分/张，不占可灵积分）。

## 素材目录（`D:\dataset\歌曲动画\wonder_egg_pv\`）

| 路径 | 内容 |
|---|---|
| `wonder_egg_pv_480p.mp4` | v1 成片样片（10.7 MB） |
| `cover.jpg` / `frames/` / `contact_sheet.jpg` | 封面、11 张关键帧、抽帧总览 |
| `audio.wav` | 从成片抽出的单声道 16 kHz 音轨（ASR 用） |
| `prompt.txt` / `prompt_v2.txt` | v1 已提交提示词 / v2 修订提示词（弃用） |
| `prompts_v3/seg01–seg11` | v3 长片 11 段提示词（每段一个 txt，15 s 用） |
| `storyboard_longform.md` | v3 长片分段脚本副本 |
| `generation_plan.json` / `delivery_manifest.json` | 生成计划、交付清单（含 QC 记录） |
| `refs/` | 14 张筛选重命名参考图 + 2 张标注参考板（`refboard_ai_ohto.jpg`、`refboard_others_world.jpg`） |
| `searched-images_raw/` | 网络搜索原始截图（未筛选） |
| `*.miora` | WorkBuddy 画布文件 |
| `ep02/s2/sheets/` | EP02 定妆第一批 D1–D4 正稿（v2 修订：D2 v3 / D3 v2b / D4 v2，PNG 2688×1536）、`D1–D4_prompt.txt`、总览 `D_overview.jpg`；`v1/` 首轮原图与提示词；`alt/` 弃用/备选（D2 v2 试作、D3 v2a 纯墙无人物）；`alt/ab_minimax_h3/` 模型 A/B 试测（MiniMax H3：首轮 2 张 + v4 带 D1 参考的 D2 1 张 + 提示词）；`alt/kling_v4/` 可灵 v4 同提示词试跑 D1–D4 4 张（2720×1536）；`ep02/s2/preview/` 小图预览 |

## 主要来源

- MAL 专题（大户爱官方设定稿）：https://myanimelist.net/featured/2379/What_Made_Wonder_Egg_Priority_Such_a_Special_Anime_Part_1
- 百度百科 WONDER EGG PRIORITY：https://baike.baidu.com/item/%E3%80%8AWONDER%20EGG%20PRIORITY%E3%80%8B/53956463
- Fandom：https://wonder-egg-priority.fandom.com/wiki/Ai_Ohto ；Seeno Evils：https://wonder-egg-priority.fandom.com/wiki/Seeno_Evils
- 萌娘百科「奇凶」：https://mzh.moegirl.org.cn/%E5%A5%87%E5%87%B6
- 腾讯新闻《这部新番建议晚上别看…》(2021-01-13)：https://news.qq.com/rain/a/20210113A0BLZ200
- 腾讯新闻《在这9分剧里,你可能会看到你自己》(2021-04-21)：https://news.qq.com/rain/a/20210421A01WH100
- 萌娘百科「我已经怒不可遏了」：https://zh.moegirl.org.cn/%E6%88%91%E5%B7%B2%E7%BB%8F%E6%80%92%E4%B8%8D%E5%8F%AF%E9%81%8F%E4%BA%86
- 萌娘百科「西城久留美」：https://zh.moegirl.org.cn/%E8%A5%BF%E5%9F%8E%E4%B9%85%E7%95%99%E7%BE%8E
- 腾讯新闻《一集拿下9.3分,这部新番太好看了》(ep1 剧情解说)：https://so.html5.qq.com/page/real/search_news?docid=70000021_694600bfef539752
- 阿正说动漫《这部新番,让我感受到了久违的新鲜感》：https://www.gamersky.com/Item/1361749.aspx
- QooApp 第一弹 PV 角色图：https://news.qoo-app.com/post/215265/
- TVGuide 分集简介：https://www.tvguide.com/tvshows/wonder-egg-priority/episodes/1000964800
