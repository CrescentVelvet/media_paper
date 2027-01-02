# RWBY 3D→2D 日系重绘同人动画

> 非官方、非商业、不仿冒官方的同人创作。风格：**日系重绘（《RWBY 冰雪帝国》/ Ice Queendom 路线）**，峰哥 2027-01-02 定。
> 仓库内**只存档 Markdown 设定与大纲**；图片 / 视频 / 提示词在 `D://dataset//歌曲动画//rwby_2d_anime//`，**不入 git**。

## 文档

| 文件 | 内容 | 状态 |
|---|---|---|
| `character_bible.md` | 四色官方硬指标、武器参考来源、S0/S3 产物清单、踩坑 | ✅ v3 |
| `story_outline_s2.md` | **S2 剧情分段大纲 + 打戏规则表**（四色规则卡、组合技、逐段大纲、对手设定、预算与待拍板） | ⏳ v1 待审 |

## 当前阶段

**S3 人设已定版 → S2 剧情大纲 v1 待审**

| 事项 | 状态 |
|---|---|
| S0 风格定版（style frame） | ✅ 已过峰哥验收：`s0/S0_v2_ruby_officialref.png` |
| S3 人设页 ×8（持武器 / 不持武器） | ✅ 已定版（Weiss 的疤已放弃；Yang 拳套已改回拳套形态） |
| S3 武器设定图 ×4 | ✅ 已定版（新月玫瑰 / Myrtenaster / Gambol Shroud / Ember Celica） |
| S2 剧情大纲与打戏规则表 | ⏳ v1 已落盘，5 项待拍板（`story_outline_s2.md` §8） |

## 素材目录（`D://dataset//歌曲动画//rwby_2d_anime//`）

| 路径 | 内容 |
|---|---|
| `refs/` | 官方立绘 ×4、官方武器参考 ×N、参考板 `refboard_*.jpg` |
| `s0/` | style frame（v1 作废 + v2 定版候选） |
| `s1_char/` | 人设页 ×8（正/侧/背 + 表情；持武器 / 不持武器各 4） |
| `s1_weapon/` | 武器设定图 ×4 |
| `_deprecated/` | 作废稿（含带疤版 Weiss、v1 武器图等） |

## 踩坑记录

- 带 2 张参考图 → `Maximum call stack size exceeded`；**4MB+ 大图当参考也会触发**。对策：压 ≤1MB 的 jpg，或拼成一张参考板。
- 武器「不像」的根因是没喂官方武器参考图；补图后结构才对上。
- 官方 Ice Queendom 立绘的武器区可以直接从官网页面抓（`character0.png` 464×866 RGBA）。
- rwby.fandom 站 curl/urllib 直连 SSL 握手失败，**WebFetch 能通**；要图片直链走 MediaWiki API（`api.php?action=query&generator=images&titles=...`）。
- 归档目录命名：下划线连接 + `anime` 结尾。
