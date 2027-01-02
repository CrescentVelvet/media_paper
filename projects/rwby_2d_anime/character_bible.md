# RWBY 3D→2D 日系重绘同人动画 · 人设与流程手册 v3

> 非官方、非商业、不仿冒官方的同人创作。风格：**日系重绘（《RWBY 冰雪帝国》/ Ice Queendom 路线）**，峰哥 2027-01-02 定。
> 项目目录：`projects/rwby_2d_anime/`（仅存档 Markdown）；图片 / 视频 / 提示词在 `D:\dataset\歌曲动画\rwby_2d_anime\`，不入 git。
> 核对日期：2027-01-02。归档目录命名与既有项目对齐：`下划线连接 + anime 结尾`（原 `rwby_2d_pv` 已改名）。

## 0. 流程（S0–S8，带闸门）

| 阶段 | 产出 | 闸门 |
|---|---|---|
| S0 风格定版 | 1 张 style frame | 描边/色板/阴影层数肉眼可判一致 |
| ~~S1 拉片规范~~ | **已跳过（2027-01-02）**：原作 3D 与 2D 节奏不一致，不照搬 3D 分镜 | — |
| S2 剧情与桥段 | 分段大纲 + 每段打戏规则表 | 每段说得出「谁借什么力、造成什么位移」 |
| S3 人设图 | 三视图 / 表情 / 持武器 + 不持武器两套 | 五处硬指标逐条打勾 |
| S4 分镜表 | 逐镜首尾帧 + 时长 + 运镜 + 音效窗 | 打戏镜无尾帧 = 不许进下一阶段 |
| S5 关键帧出图 | 首/尾帧成图 | ImageGen 额度跑完，不占可灵灵感值 |
| S6 480p 草稿 | 可灵 4.5 preview 草稿 | 每段先审，失败只重做该段 |
| S7 审片闸门 | 打戏物理 + 连续性验收 | 窗口期内通过才升清 |
| S8 升 1080p + 后期 | `draft_to_final` + 配音/BGM/字幕 | 保留同人声明 |

## 1. 官方参考来源（已抓取，2027-01-02）

- **角色立绘**：《RWBY 冰雪帝国》官网角色页 `https://anime.team-rwby-project.jp/en/character`，每角色 `character0.png`（464×866 RGBA）。
- **武器**：
  - 新月玫瑰 — 白底多角度 render（`refs/weapon_crescent_rose_render.jpg`）+ 红黑结构拆解图（`weapon_crescent_rose_blueprint.png`，制作社区结构图，非官方设定稿）
  - Myrtenaster — 细剑 render（`weapon_myrtenaster_ref.jpg`）
  - Gambol Shroud — 三形态灰底设定图（`weapon_gambol_shroud_ref.jpg`）
  - Ember Celica — **官方武器图已补齐（2027-01-02）**：rwby.fandom 武器页图库 5 张（`refs/weapon_ember_celica_EmberActive.png` 拳套激活态 / `_EmberInactive.png` `_EmberInactive2.png` 手镯形态 / `_EmberShotgunArm.png` 开火态 / `_Ember_celica_v7_trailer.png` 手臂佩戴），拼板 `refs/refboard_ember_celica.jpg`
- 出图规则：**角色图必须带官方立绘作参考**；武器图必须带对应武器参考；带武器的组合图用「立绘 + 武器」并排参考板（`refs/refboard_*_char_weapon.jpg`）。
- ⚠️ 一张参考板方案更稳：同时传 2 张图（立绘 + 武器）会报 `Maximum call stack size exceeded`。
- ⚠️ **大图（4MB+ PNG）做参考图会触发同一报错**：先压成 ≤1MB 的 jpg（宽 1400px 即可）再传。

## 2. 四色硬指标（来自官方立绘 + rwby.fandom 词条）

| 角色 | 官方立绘要点（Ice Queendom 版） | 武器 | 战斗驱动 |
|---|---|---|---|
| Ruby | 黑短发（长度到下巴、发尾带红）、银灰瞳、**红色大兜帽斗篷**（银色十字扣）、高领黑连衣裙+红边、红色系带腰封、**红系带黑靴**、袜在膝下由黑渐红、玫瑰徽章腰扣 | 新月玫瑰（狙击镰刀） | 后坐力当推进器 |
| Weiss | 白长发偏侧马尾 + 银白小冠饰、淡蓝眼、**白色露肩连衣裙**（红领结、裙边白蕾丝）、白长靴；**不画脸疤**（决定见「2.1」） | Myrtenaster 细剑（六槽尘晶） | 符文反弹 + 击剑芭蕾 |
| Blake | 黑长发、琥珀眼、**头戴黑蝴蝶结（藏猫耳）**、黑色挂脖短衫 + 白色马甲、黑紫长袜、黑短靴 | Gambol Shroud（大鞘 + 短刀枪） | 残像骗招、闪避后反击 |
| Yang | 金长发、紫眼、橙围巾、棕色短外套、黑短裤、橙袜 + 紫腿巾、棕长靴、**黄色拳套式护甲（Ember Celica）** | Ember Celica 双拳套 | 受击蓄能双倍返还 |

- ~~注：Weiss 的疤此前在官方立绘上未画出、标为【待核实】；峰哥已定「保留，左眼、从上往下划过、淡淡一道」→ 已落实。~~
  **2027-01-02 更新：这道疤最终决定放弃。** 原因：① 官方 Ice Queendom 重绘立绘本来就没画（疤是 3D 原版 White Trailer 的设定）；② 疤要求「细、淡、只有半只眼睛长」，在 480p 草稿和远景里会糊成杂线；③ 同人辨识点是白发侧马尾+白裙+红领结，疤属硬核考据细节。两版人设页已回退为无疤版，带疤版移入 `_deprecated/`。

## 3. 产物清单（`D:\dataset\歌曲动画\rwby_2d_anime\`）

### s0 风格样张
| 文件 | 内容 | 状态 |
|---|---|---|
| `S0_style_frame_ruby.png` | 第一版（无参考图） | ❌ 作废 |
| `S0_v2_ruby_officialref.png` | 第二版（带官方立绘参考） | ✅ style frame 定版候选（已过峰哥验收） |

### s1_char 人设页（2496×1664，3/2 宽幅）
| 文件 | 形态 | 状态 |
|---|---|---|
| `CHAR_ruby_sheet_nowpn_v1.png` | 不持武器：正/侧/背 + 3 表情 | ✅ |
| `CHAR_weiss_sheet_v1.png` | 不持武器：白裙（**无疤版，最终采用**） | ✅ |
| `CHAR_weiss_sheet_wpn_v1.png` | 持 Myrtenaster（**无疤版，最终采用**） | ✅ |
| `CHAR_blake_sheet_v1.png` / `_wpn_v1` | 不持武器 / 持 Gambol Shroud | ✅ |
| `CHAR_yang_sheet_v1.png` | 不持武器 | ✅ |
| `CHAR_yang_sheet_wpn_v2.png` | 持 Ember Celica（**拳套形态 v2**） | ✅ 2027-01-02 重出 |
| `CHAR_ruby_sheet_wpn_v1.png` | 持 Crescent Rose | ✅ |

### s1_weapon 武器设定图（2688×1536）
| 文件 | 内容 |
|---|---|
| `WPN_crescent_rose_v2_fixed.png` | 新月玫瑰（方向已镜像校正，刃口与官方同向） |
| `WPN_myrtenaster_v1.png` | 细剑 Myrtenaster（六槽彩色尘晶） |
| `WPN_gambol_shroud_v1.png` | Gambol Shroud（鞘 + 短刀两件） |
| `WPN_ember_celica_v2.png` | Ember Celica **v2：拳套形态**（金色手背+指节甲、黑手套手指、指节间银白枪管、手背红外壳方块；一只握拳一只张开手掌） |

### 参考板 / 归档
- `refs/refboard_*_char_weapon.jpg` / `refboard_ember_celica.jpg`：角色立绘、武器并排参考板（供后续出图复用）；Yang 专用 `refboard_yang_char_weapon_v2.jpg`（拳套 v2）。
- `_deprecated/`：作废稿（`CHAR_weiss_sheet_v2_scar.png`、`CHAR_weiss_sheet_wpn_v2_scar.png`（带疤版，2027-01-02 弃用）、`CHAR_yang_sheet_wpn_v1.png`、`WPN_ember_celica_v1.png`、`CHAR_ruby_sheet_v1.png`、`WPN_crescent_rose_v1.png` 等）。

## 4. 待办

- [ ] 峰哥确认 S0 v2 可作 style frame（色板/描边锁定）
- [ ] S2 剧情分段大纲 + 打戏规则表
- [ ] S4 分镜表 → S5 关键帧 → S6 480p 草稿

## 5. 踩坑记录

- **武器不像的根因**：第一版无武器参考图。补官方武器 render 后，新月玫瑰结构才对齐（红黑弯月刃 + 银白刃口 + 转轴 + 对侧小钩 + 黑杆红轨 + 尾部配重）；**还需镜像校正**（生成结果与官方左右相反）。
- **Ember Celica 是拳套不是护腕**（2027-01-02 返工）：v1 画成了带炮筒的前臂护甲 → 峰哥指出。官方词条改写：`a pair of Dual Ranged Shotgun Gauntlets`，激活时覆盖手与手背并延伸成护甲；**银白枪管藏在食指与中指指节之间**（`aligned between the knuckles of the index and middle finger`），金色拳套 + 黑色手套 + 红色弹仓/扳手。重画 v2 时把 **官方 fandom 武器渲染图拼成参考板**喂给 ImageGen，才定下拳套形态；`CHAR_yang_sheet_wpn_v2.png` 同步重出。
- **Weiss 疤的三次反复（2027-01-02）**：① 官方立绘没画 → 标注【待核实】；② 峰哥一度决定保留 → 加了疤（v2_scar）；③ 峰哥复核后嫌「太长、太明显」，最终**放弃这道疤**，回退到无疤的 v1。教训：**细节是否进最终版要看它在目标分辨率下是否成立**——480p 草稿里半只眼睛长的淡疤只会糊成杂线，不值得为它反复出图。带疤版留 `_deprecated/` 备查。
- **两张参考图报错**：改为「立绘 + 武器」拼成一张参考板（image 1）后成功。
- **大参考图报错**：4MB+ PNG 直接当参考会 `Maximum call stack size exceeded`，先压 ≤1MB jpg。
- 归档目录命名：`rwby_2d_anime`（下划线 + anime 结尾，与既有项目对齐）。
