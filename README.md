# ESR 中文知识库（供 AI 远程拉取）

《暗黑破坏神 2》大型 Mod「东日 / Eastern Sun Resurrected（ESR）」的群内问答知识库。
全部条目以中文为主、英文原名括注，来源为官方站 `easternsunresurrected.com/zhCN`、本机 mod 数据表（3.3.04）、
以及本机游戏内 Wiki 插件 `esr-wiki-overlay` 的全量本地化数据（`wiki-data.txt`，114406 行）。

> **重要**：旧攻略站 `d2r.dpdns.org` 已失效 —— 其全部路径现在都返回同一份 494 字节空壳页
> （`<title>ESR Website</title>`，正文无实质内容）。请勿再引用该域名下的任何链接。

## 用途

供 AI（AstrBot / RAG / 其他 agent）通过 HTTPS raw 链接直接拉取，**公开仓库、无需鉴权**。
`manifest.json` 提供机器可读的文件索引（含中文名、简介、行数、字节数、raw 链接）。

## 拉取方式

```bash
# 单个文件
curl -L https://raw.githubusercontent.com/kamesama-zh/esr-kb/main/knowledge/cube_recipes.md

# 批量：先取索引，再按 raw_url 逐个下载
curl -L https://raw.githubusercontent.com/kamesama-zh/esr-kb/main/manifest.json
```

## 文件清单（41 个）

### 图文合一表（图 + 属性，查装备首选）

| 文件 | 内容 |
|---|---|
| `unique_items_visual.md` | **1106 件独特装备**，每件 = 图片 + 底材 + 需求等级 + 完整属性；13 分类 |
| `item_bases_stats.md` | **822 件底材**数值表（护甲 316 / 武器 506），按族分组 |
| `runewords_visual.md` | **474 条符文之语** / 301 个唯一名称，按 8 部位分节 |
| `gemwords_visual.md` | **1408 条宝石之语** = 21 名称 × 8 部位 × 6 档品质 |
| `set_items_visual.md` | **342 件套装部件**，按套装名分组，含套装加成 |
| `runes_visual.md` | **95 颗符文**，每颗按「武器组 / 头盔组 / 防具组」三组列效果 |
| `item_image_index.md` | **物品代码 → 图片**映射（1104 装备 + 48 宝石 + 94 符文）＋ `images/` 661 张 WebP |
| `item_affixes_guide.md` | **物品词缀全表**，按 116 个 Group 聚合去重（22872 → 2416 行） |

### 机制与流程

| 文件 | 内容 |
|---|---|
| `newbie_guide.md` | 游戏内 Wiki 入门 21 节：起步 / 重置 / 战役 / 捡什么 / 镶嵌 / 锻造 / 地狱生存 / 终局路线 |
| `mod_gameplay_guide.md` | 以本机数据表反向梳理的 8 模块机制说明（数值最准，需一定基础） |
| `damage_scaling.md` | **伤害加成归属**：哪些技能吃哪种加成（**四层判据**：`skills.txt` 的 `EType` → `missiles.txt` 的 `EType`+`ApplyMastery=1` → **`EMin`/`EMax` 伤害池是否非空** → `SrcDam`），含「月爆 Moonstorm 吃不吃魔法伤害」判定案例（结论：**不吃**——无伤害池，`ApplyMastery` 空转；`passive_mag2_mastery` 走 `op=11` 只加 `magicmindam`/`magicmaxdam`） |
| `endgame_progression.md` | 升华 15 职业 5 阶 + 18 张终局地图 + 灵魂容器 + 武器精通 + 击杀记录 + 专精（含 33 张立绘/BOSS 图；升华 Tier 2-5 按官网 3.6 口径） |
| `endgame_special_craft.md` | 腐化 / 祝福 / 圣化 / 英雄之旗全结果，**按装备部位分表** |
| `class_crafting.md` | 9 职业 × 10 部位的职业手工装备配方与属性（含 80 张图） |
| `merc_and_oskills.md` | 16 种雇佣兵技能组合 + O-Skill 说明 |
| `monster_affixes.md` | **怪物词缀（按代码实质表现）**：精英 13 条 + 冠军 5 条；「击中时施放」通道、各词缀实际数值、仆从生效差异、与经典 D2 的 9 条经验冲突。不采信 `monumod.txt` 错位的注释列 |
| `version_policy.md` | **版本口径与知识记录**：三条版本线（mod 本体 3.3.04 / kahaik 改版 / 群文件 v8.2）、下载地址、适配游戏本体、旧说法标注规则、AI 应答纪律。**回答版本/下载类问题的唯一依据** |
| `skill_information.md` | 技能系统 |

### 官方站中文对照（旧有，与上面互为交叉验证）

| 类别 | 文件 |
|---|---|
| 官方链接 | `official_links.md`（官方站 26 个子页按 7 主题分组） |
| 独特装备（纯文本） | `unique_weapons.md`、`unique_armors.md`、`unique_others.md`、`unique_mythicals.md` |
| 符文之语与宝石 | `runewords.md`、`gems.md`、`gemwords.md` |
| 盒子公式与道具 | `cube_recipes.md`、`cube_recipes_official.md`（官方 3.6 版）、`materials.md` |
| 终局内容 | `endgame_maps.md` |
| 升华职业 / 专精 | `ascendancies.md`（升华唯一权威源，含 Tier 1-5 挑战与 15 职业配方）、`specializations.md` |
| 装备强化 | `anointments.md`、`corruptions.md`、`sanctifications.md`、`hero_banners.md` |
| 击杀记录 / 武器精通 | `kill_ledger.md`、`weapon_mastery.md` |
| 通关地图 / 套装 | `maps.md`、`sets.md` |
| 运维 / 插件工具链 | `ESR-D2RLoader-全局插件知识库-2026-12-05.md`（本机插件快照，非游戏属性问答内容） |

根目录另有 `persona_prompt.md`（群机器人的人设与回答规则），可按需连同知识库一起拉取。

## 物品图片怎么用

> **架构（2026-12-07 调整）**：AstrBot 知识库是**向量化**的，**读不了图片**。
> 因此知识库文件里**不再放 `![]()` 图片**，只写纯文本图片名
> （`- **图片**: items_weapon_sword_long_sword`），由 **AstrBot 插件**按名字取图并发送。
> 图片文件仍存于 `knowledge/images/`（661 张 WebP / 7.47 MB）。

**知识库侧**：每个物品条目有 `- **图片**: <名>` 字段（共 7301 处图片名引用，全部经校验存在）。

**插件侧**：拼地址发送

```
https://raw.githubusercontent.com/kamesama-zh/esr-kb/main/knowledge/images/<图片名>.webp
```

图片来自插件 `esr-wiki-overlay`，原图为 PNG，仓库内为 WebP q90（物品图约 PNG 的 29%，立绘/BOSS 图约 10%，肉眼无差异）。

> **易错点**：
> 1. 图片名**不带扩展名**，拼 URL 时要加 `.webp`（本机原图是 `.png`）。换图床只需改插件里的 base，知识库不用动。
> 2. 插件自带 `web-base-art.txt` 与 `web-unique-art.txt` 两张映射表，**对同一代码的图片有 574 处不同**。
>    索引正文采用前者（精确模型），后者是同族代表图。冲突清单见索引附录。
> 3. **珠宝（17 件）与 12 种 ESR 专属宝石**（Frozen Soul / Shadow Quartz / Bitter Peridot 等）
>    游戏内**本来就没有独立图标**，知识库里不写图片字段，插件收到无字段时不要发图，**不要编造文件名**。
> 4. 命名不一致已处理：蓝宝石图名是 `saphire`（非 `sapphire`）、黑曜石用 `onyx`。

## 数据来源与口径

本库有**三条互相独立的来源**，遇到不一致时按下面的优先级判断：

| 来源 | 覆盖范围 | 可信度 |
|---|---|---|
| 本机 `data/global/excel/*.txt` | 全部数值 | **最高**（游戏实际读取的数据） |
| 本机 `esr-wiki-overlay/wiki-data.txt` | 图文、流程、词缀 | 高（游戏内置 Wiki，与客户端同版本） |
| 官方站 `easternsunresurrected.com/zhCN` | 名词、结构、中文译名 | 中（版本可能超前） |

> 版本基线提醒：本机 mod 为 **3.3.04**（`d2rloader/metadata.json` 与 `esr_launcher_manifest.json` 一致），
> 官方站首页标示 **3.11**，`modinfo.json` 另写 3.2.09 —— 三方不一致。
> 涉及数值的条目一律**以本机 3.3.04 数据表为准**，官方站仅作名词/结构参考。

> **三条版本线（务必分清，详见 `version_policy.md`）**：
> ①**mod 本体（原版）3.3.04** —— Celestialray 维护，下载地址
> https://github.com/CelestialRayOne/Eastern_Sun_Resurrected/releases ；
> ②**群内实际游玩版** —— kahaik（群管理，QQ 1003203029）在 mod 原版基础上小修小改的优化版，对应 mod 3.3.04；
> ③**群文件分发包** —— 命名规则为「mod 版本号 + 发包迭代号」，当前最新 **v8.2 本体 + v8.2 补充更新**（两个包都要下），存放于群文件。
> 适配游戏本体：以 **3.3.93847** 为主，**3.2.92777** 也可使用。

> 盒子公式有两个来源并存。`cube_recipes.md` 为 d2r 美化版（**老版本美化版口径**），`cube_recipes_official.md` 为官方 3.6 版，
> 后者含「龙之石强化 / 改造 / 底材升级变更」三个新增章节。两处不一致时应并列标注来源，不要混搭。

## 更新

本地由 `build_bilingual.py` 生成并定稿后，同步到 `knowledge/`，提交并推送到 `main` 分支即可。
图文表由 `_gen_*.py` 系列脚本从 `wiki-data.txt` 生成，重新生成后需同步刷新 `manifest.json` 的 `bytes` / `lines`。
