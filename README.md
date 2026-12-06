# ESR 中文知识库（供 AI 远程拉取）

《暗黑破坏神 2》大型 Mod「东日 / Eastern Sun Resurrected（ESR）」的群内问答知识库。
全部条目以中文为主、英文原名括注，来源为官方站 `easternsunresurrected.com/zhCN` 及本机 mod 数据表（3.3.04），已按同款流程校对定稿。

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

## 文件清单（27 个）

| 类别 | 文件 |
|---|---|
| 官方链接 / 综合指南 | `official_links.md`（官方站 26 个子页按 7 主题分组）、`mod_gameplay_guide.md`（以本机 3.3.04 为准的 8 模块游玩梳理） |
| 物品图片索引 | `item_image_index.md`（物品代码 → 图片，含 1104 装备代码 + 48 宝石 + 94 符文）＋ `images/` 目录 600 张 WebP |
| 独特装备 | `unique_weapons.md`、`unique_armors.md`、`unique_others.md`、`unique_mythicals.md` |
| 符文之语与宝石 | `runewords.md`、`gems.md`、`gemwords.md`（宝石之语 737 条） |
| 盒子公式与道具 | `cube_recipes.md`（美化版）、`cube_recipes_official.md`（官方 3.6 版）、`materials.md` |
| 技能系统 | `skill_information.md` |
| 终局内容 | `endgame_maps.md`、`ascendancy_challenges.md` |
| 升华职业 / 专精 | `ascendancies.md`、`specializations.md` |
| 装备强化 | `anointments.md`、`corruptions.md`、`sanctifications.md`（圣化 651 条）、`hero_banners.md`（英雄旗帜升级 12 条） |
| 击杀记录 / 武器精通 | `kill_ledger.md`、`weapon_mastery.md` |
| 通关地图 / 套装 | `maps.md`、`sets.md` |
| 运维 / 插件工具链 | `ESR-D2RLoader-全局插件知识库-2026-12-05.md`（本机插件快照，路径已全部相对化，非游戏属性问答内容） |

根目录另有 `persona_prompt.md`（群机器人的人设与回答规则），可按需连同知识库一起拉取。

## 物品图片怎么用

`knowledge/images/` 下有 **600 张 WebP 物品图**（共约 5 MB），`item_image_index.md` 给出物品代码到图片文件的映射。

```bash
# 例：查 02h（Judgement Blade）长什么样
curl -L https://raw.githubusercontent.com/kamesama-zh/esr-kb/main/knowledge/images/items_weapon_sword_two_handed_sword.webp
```

图片来自插件 `esr-wiki-overlay`（本机 `d2rloader/plugins/esr-wiki-overlay/images/`），原图为 PNG，仓库内为 WebP q90（体积约为 PNG 的 29%，肉眼无差异）。

> **两个易错点**：
> 1. 索引「图片」列给的是**不带扩展名**的文件名，拼 URL 时要加 `.webp`（本机原图是 `.png`）。
> 2. 插件自带 `web-base-art.txt` 与 `web-unique-art.txt` 两张映射表，**对同一代码的图片有 574 处不同**。
>    索引正文采用前者（精确模型），后者是同族代表图。冲突清单见索引附录。
>
> 另有 12 种特殊宝石（Frozen Soul / Shadow Quartz 等，共 36 个代码）插件**未提供任何图片**，索引中已标注，不要编造。

> 注意：盒子公式有两个来源并存。`cube_recipes.md` 为 d2r 美化版，`cube_recipes_official.md` 为官方 3.6 版，
> 后者含「龙之石强化 / 改造 / 底材升级变更」三个新增章节。两处不一致时应并列标注来源，不要混搭。

> 版本基线提醒：本机 mod 为 **3.3.04**（`d2rloader/metadata.json` 与 `esr_launcher_manifest.json` 一致），
> 官方站首页标示 **3.11**，`modinfo.json` 另写 3.2.09 —— 三方不一致。
> 涉及数值的条目一律**以本机 3.3.04 数据表为准**，官方站仅作名词/结构参考。

## 更新

本地由 `build_bilingual.py` 生成并定稿后，同步到 `knowledge/`，提交并推送到 `main` 分支即可。
