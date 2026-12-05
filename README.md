# ESR 中文知识库（供 AI 远程拉取）

《暗黑破坏神 2》大型 Mod「东日 / Eastern Sun Resurrected（ESR）」的群内问答知识库。
全部条目以中文为主、英文原名括注，来源为攻略站 `d2r.dpdns.org` 及官方 3.6 更新页，已按同款流程校对定稿。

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

## 文件清单（24 个）

| 类别 | 文件 |
|---|---|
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

> 注意：盒子公式有两个来源并存。`cube_recipes.md` 为 d2r 美化版，`cube_recipes_official.md` 为官方 3.6 版，
> 后者含「龙之石强化 / 改造 / 底材升级变更」三个新增章节。两处不一致时应并列标注来源，不要混搭。

## 更新

本地由 `build_bilingual.py` 生成并定稿后，同步到 `knowledge/`，提交并推送到 `main` 分支即可。
