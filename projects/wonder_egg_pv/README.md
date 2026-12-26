# 《奇蛋物语》同人动画短片（可灵 4.5 Preview）

> 非官方、非商业、不仿冒官方的同人创作。定位：用可灵 4.5 Preview（`kling-video-v4_5_preview`）文生视频，一次直出画面 + 中文女声旁白 + 背景音乐 + 音效的 15 秒短片。
> 仓库内**只存档 Markdown 笔记**；图片 / 视频 / 音频 / 提示词 / 抽帧 / 参考板全部在 `D:\dataset\歌曲动画\wonder_egg_pv\`，不入 git。

## 文档

| 文件 | 内容 |
|---|---|
| `character_bible.md` | 人设与设定手册：大户爱硬指标（钴蓝短发 + 呆毛 + 空心三角发夹 + 右金左蓝异色瞳 + 亮黄向日葵卫衣）、宁瑠 / 璃夏、表账里账、蛋与场景设定、**§5.3–5.4 敌人（视而不见 / 奇凶）与 ep1 桥段（2026-12-27 核对修正）**、第 1–3 集速查、素材索引 |
| `character_notes.md` | 第 1–3 集人设/场景核对初版笔记（结论已并入上表，保留核对轨迹与来源链接） |
| `storyboard_longform.md` | **长片分段脚本 v3「看见」**：11 段 × 15 s（约 165 s），每段 1–2 个分镜；双世界镜像结构（现实霸凌 ↔ 蛋世界战斗），逐段画面 / 旁白 / 声音，跨段一致性与拼接方案；配套提示词在素材目录 `prompts_v3/` |

## 当前进度（2026-12-27）

| 阶段 | 状态 | 说明 |
|---|---|---|
| v1 样片生成 | ✅ 已出片 | `kling-video-v4_5_preview`，15.04 s / 848×480 / 24 fps / H.264 + AAC 立体声 44.1 kHz；消耗 60 积分（余约 135.8）。generationId `AXx4akCaXlk9aNzultNHUHI6Uwi-Pqy_Vm-qCAD6tcHpKaIvttd3pMb5_PtijSrIB22s5MIT` |
| v1 质检 | ✅ 通过（带偏差） | ASR 复核四句旁白与脚本一致；片名「奇蛋物语」原生渲染正确；画面含平台水印（AI生成 / 可灵 AI 4.5 Preview）。**人设错误**：棕发、双琥珀瞳、米白卫衣、百褶裙，均为正片所无 |
| 正片人设核对 | ✅ 完成 | 依据官方设定稿 + 第 1–3 集公开截图，见 `character_bible.md` |
| v2 提示词 | ⏸ 弃用 | 原 15 s 单条「蛋碎·梦境」脚本；因改为长片分段 + 双世界主旨，未提交 |
| v3 长片分段方案 | ✅ 已写，待确认 | 11 段 × 15 s「看见」（`storyboard_longform.md` + `prompts_v3/seg01–seg11`）；2026-12-27 二次核对修正：视而不见＝黑西装红面具持刀小怪、奇凶＝无脸女学生（短发持斧）、开门即校舍、洗手间破蛋、工具柜、天台小糸石像、圆珠笔化战锤；余额 135.8 仅够先做 2 段 |

- v1 样片可凭 workRef `AWJXsv4j9mXITLHBRu1QBHzMDltlpjfi5pEllVEVKZXQa_9kI7MEiyJ6IocrofToSHkpYQDH` 升 1080p，`canUpscaleFinal=true`，截止 2027-01-09 17:51（+08:00）。
- 下一步：用户确认 v3 方案后，先做 S01 / S02（每段 60 积分）；详见 `storyboard_longform.md` §4–§5。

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

## 主要来源

- MAL 专题（大户爱官方设定稿）：https://myanimelist.net/featured/2379/What_Made_Wonder_Egg_Priority_Such_a_Special_Anime_Part_1
- 百度百科 WONDER EGG PRIORITY：https://baike.baidu.com/item/%E3%80%8AWONDER%20EGG%20PRIORITY%E3%80%8B/53956463
- Fandom：https://wonder-egg-priority.fandom.com/wiki/Ai_Ohto ；Seeno Evils：https://wonder-egg-priority.fandom.com/wiki/Seeno_Evils
- 萌娘百科「奇凶」：https://mzh.moegirl.org.cn/%E5%A5%87%E5%87%B6
- 腾讯新闻《这部新番建议晚上别看…》(2021-01-13)：https://news.qq.com/rain/a/20210113A0BLZ200
- 腾讯新闻《在这9分剧里,你可能会看到你自己》(2021-04-21)：https://news.qq.com/rain/a/20210421A01WH100
- QooApp 第一弹 PV 角色图：https://news.qoo-app.com/post/215265/
- TVGuide 分集简介：https://www.tvguide.com/tvshows/wonder-egg-priority/episodes/1000964800
