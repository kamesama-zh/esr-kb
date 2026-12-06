# 官方资料库 推荐链接总表

> **用途**：本文件是知识库的「链接基准表」。凡回答中需要给出官方页面入口时，一律以本表为准，不再使用已失效的旧攻略站地址。
>
> **核对时间**：2026-12-06
> **链接基址**：`https://easternsunresurrected.com/zhCN`
> **可达性**：下表 26 个页面已逐条实测返回 HTTP 200（含带空格需 URL 编码的两个页面）。
> **站点当前版本**：官网首页标示 **3.11**（本机 mod 为 **3.3.04**，版本差异见文末「待核对项」）。

---

## 0. 关于旧链接的失效说明（重要）

| 项目 | 实测结果 | 结论 |
|---|---|---|
| 旧攻略站 `https://d2r.dpdns.org/` | 返回 200，但内容只有 494 字节的空壳页（`<title>ESR Website</title>`，正文无实质内容） | **已失效**，不可再作为数据来源 |
| 旧站子路径（`/pages/maps/`、`/pages/gems/`、`/ascendancies` 等） | 全部返回同一份 494 字节空壳页 | **全部失效**，包括带 hash 的 SPA 路由 |
| 旧站 hash 路由（如 `/#/vessel-of-souls`） | 页面无实际内容，SPA 资源已不可用 | **全部失效** |

因此，凡此前知识库中以 `d2r.dpdns.org` 标注来源、或人设提示词中引导用户访问 `d2r.dpdns.org/#/...` 的条目，**均已改指官方站对应页面**。

> 说明：`d2r.dpdns.org` 原本是官方数据的第三方镜像/攻略展示站，其数据本身源自官方；官方站现已提供结构更完整的简中页面，故统一以官方站为准。

---

## 1. 装备与物品数据

| 链接名称 | 目标页面 | 简要说明 |
|---|---|---|
| **武器** | `https://easternsunresurrected.com/zhCN/weapons.htm` | 全部武器基底数据表：普通/扩展/精英三阶的伤害、需求、力量敏捷加成、攻速、孔数上限、等级需求。33 张表 / 852 行 |
| **护甲** | `https://easternsunresurrected.com/zhCN/armors.htm` | 全部护甲基底：头盔/胸甲/盾牌/手套/靴子/腰带，含防御、格挡、需求、孔数。15 张表 / 444 行 |
| **前缀** | `https://easternsunresurrected.com/zhCN/prefixes.htm` | 魔法前缀完整清单，含词缀等级、可用物品类型、数值区间。69 张表 / 8044 行（体量最大） |
| **后缀** | `https://easternsunresurrected.com/zhCN/suffixes.htm` | 魔法后缀完整清单，字段同前缀。68 张表 / 15376 行 |
| **品质词缀** | `https://easternsunresurrected.com/zhCN/quality_affixes.htm` | 按品质（魔法/稀有/合成等）划分的词缀池与可用范围。55 张表 / 2446 行 |
| **暗金武器** | `https://easternsunresurrected.com/zhCN/unique_weapons.htm` | 全部暗金武器，含基础属性与变量区间。34 张表 / 627 行 |
| **暗金护甲** | `https://easternsunresurrected.com/zhCN/unique_armors.htm` | 全部暗金防具。15 张表 / 423 行 |
| **其他暗金** | `https://easternsunresurrected.com/zhCN/unique_others.htm` | 戒指、项链、护身符、珠宝等非武器防具类暗金。25 张表 / 163 行 |
| **神话暗金** | `https://easternsunresurrected.com/zhCN/unique_mythicals.htm` | 终局最高阶暗金（Mythical），仅终局地图掉落，含专属机制说明。5 张表 / 50 行 |
| **套装** | `https://easternsunresurrected.com/zhCN/sets.htm` | 全部套装：单件属性 + 部分/全套加成，按职业分表。9 张表 / 240 行 |

---

## 2. 宝石、符文与镶嵌

| 链接名称 | 目标页面 | 简要说明 |
|---|---|---|
| **宝石/符文** | `https://easternsunresurrected.com/zhCN/gems.htm` | 宝石与符文的镶嵌加成，按武器/头盔/护甲三种位置分列数值。1 张表 / 534 行 |
| **宝石之语** | `https://easternsunresurrected.com/zhCN/gemwords.htm` | Gemwords（宝石组合成词）全部配方与效果。1 张表 / 738 行 |
| **符文之语** | `https://easternsunresurrected.com/zhCN/runewords.htm` | Runewords 全部配方：符文顺序、可用底材、完整属性。2 张表 / 411 行 |

---

## 3. 合成与制作系统

| 链接名称 | 目标页面 | 简要说明 |
|---|---|---|
| **魔盒配方** | `https://easternsunresurrected.com/zhCN/Eastern%20Sun%20Resurrected%20Cube%20Recipes.html` | 赫拉迪克方块全部配方，24 个章节（含龙之石强化 D-Stoning、改造 Tinkering、底材升级变更）。28 张表 / 911 行。**路径含空格，需 URL 编码为 `%20`** |
| **特殊制作结果** | `https://easternsunresurrected.com/zhCN/special_crafting_outcomes.htm` | 圣化（Sanctification）、英雄旗帜（Hero Banner）等特殊制作系统的产出表。12 张表 / 978 行 |

---

## 4. 地图与终局内容

| 链接名称 | 目标页面 | 简要说明 |
|---|---|---|
| **地图** | `https://easternsunresurrected.com/zhCN/Eastern%20Sun%20Resurrected%20Maps.html` | 各幕地图与任务路线图文指南。10 张表 / 46 行。**路径含空格，需编码** |
| **终局地图** | `https://easternsunresurrected.com/zhCN/endgame_maps.htm` | 终局地图（Endgame Maps）系统：18 张地图物品 / 5 个阶层、掉落来源、恐怖化机制、BOSS 说明。2 张表 / 20 行 |
| **击杀账簿** | `https://easternsunresurrected.com/zhCN/kill_ledger.htm` | Kill Ledger 系统：击杀累计与阶梯奖励。3 张表 / 27 行 |
| **灵魂容器** | `https://easternsunresurrected.com/zhCN/vessel_of_souls.htm` | Vessel of Souls：吞噬器官获得永久加成的完整列表，按 4 个阶层 + 完成奖励分节。6 张表 / 417 行 |

---

## 5. 职业、专精与技能

| 链接名称 | 目标页面 | 简要说明 |
|---|---|---|
| **进阶职业** | `https://easternsunresurrected.com/zhCN/ascendancies.htm` | 15 种升华职业（Ascendancy）的阶级加成与解锁挑战条件。7 张表 |
| **专精** | `https://easternsunresurrected.com/zhCN/specializations.htm` | 4 个专精分支 × 15 个天赋（Perk）的完整说明，含 Shift+点击遗忘 / 5 点重置机制 |
| **武器专精** | `https://easternsunresurrected.com/zhCN/weapon_mastery.html` | 武器专精（Weapon Mastery）各武器类型的加成表。3 张表 / 26 行 |
| **佣兵与外部技能信息** | `https://easternsunresurrected.com/zhCN/skill_information.htm` | 佣兵技能、Oskill（装备提供的职业技能）等外部技能信息。3 张表 / 59 行 |

---

## 6. 计算工具与查询

| 链接名称 | 目标页面 | 简要说明 |
|---|---|---|
| **攻速计算器** | `https://easternsunresurrected.com/zhCN/ias-calculator.html` | IAS 攻速帧数计算器，按武器类型与 IAS 值算实际帧数。2 张表 |
| **掉落查询** | `https://easternsunresurrected.com/zhCN/drop-finder.html` | Drop Finder：按物品反查掉落来源与场景。1 张表 / 5 行（前端交互式查询） |

---

## 7. 安装与总览

| 链接名称 | 目标页面 | 简要说明 |
|---|---|---|
| **官网首页（简中）** | `https://easternsunresurrected.com/zhCN` | 模组总览：核心特色（重制技能、剧情难度、终局系统、神话暗金、升华、合成系统、十字弓装填机制、专属启动器）。首页标示版本 **3.11** |
| **安装指南** | `https://easternsunresurrected.com/zhCN/installation_guide.html` | 完整安装步骤与运行环境要求。页面标题标示 3.11 |

---

## 8. 站点自身提供的其他资源

| 资源 | 地址 | 说明 |
|---|---|---|
| 官方更新日志（英文） | `https://easternsunresurrected.com/changelogs.html` | 版本更新记录。**无 `/zhCN/` 版本**（实测 `/zhCN/changelogs.html` 返回 404），仅英文 |
| Discord 服务器 | `https://discord.com/invite/XfFmAYZAbA` | 官方社群，问题求助与版本讨论 |
| 作者赞助 | `https://coff.ee/celestialray` | CelestialRayOne 的赞助入口 |
| 源码/发行包仓库 | `https://github.com/CelestialRayOne/Eastern_Sun_Resurrected` | GitHub Releases 提供各版本 pack 包 |

---

## 9. 第三方工具（非官方，可作补充）

| 工具 | 地址 | 说明 |
|---|---|---|
| ESR 数据浏览器 | `https://istvan-panczel.github.io/d2r-esr-runeword-browser/` | 社区开源工具：符文之语/宝石之语/镶嵌物/暗金/神话暗金/升华 的筛选与搜索；数据由浏览器直接抓取官方页面并缓存，**随官方版本自动刷新** |
| 其源码 | `https://github.com/istvan-panczel/d2r-esr-runeword-browser` | 本地副本位于工作区 `esr_scrape/d2r-esr-runeword-browser-master/` |

> 注意：该工具读取的是官方页面的当前版本数据，因此反映的是**官网版本（3.11）**，而非本机 3.3.04 的数据。

---

## 10. 待核对项与已知差异

| 编号 | 项目 | 状态 | 说明 |
|---|---|---|---|
| L1 | 官网版本 3.11 vs 本机 mod 3.3.04 | **需注意** | 官网全部页面为 3.11 数据；本机 `modinfo.json` 写 3.2.09、`d2rloader/metadata.json` 写 `modVersion 3.3.04`、启动器清单 `esrVersion 3.3.04`。回答数值问题时须说明依据版本 |
| L2 | `zhCN` 路径大小写 | 已核对 | 实测 `zhCN` 正确；写成 `zhcn` 亦可访问（服务器不敏感），但本表统一用官方原样 `zhCN` |
| L3 | 两个含空格页面 | 已核对 | `Eastern Sun Resurrected Cube Recipes.html`、`Eastern Sun Resurrected Maps.html` 必须编码为 `%20`，否则部分客户端会截断 |
| L4 | 旧站 `d2r.dpdns.org` | 已确认失效 | 仅剩 494 字节空壳，建议从所有引用处彻底移除 |
| L5 | 官方站是否有「材料 / Materials」独立页 | **缺失** | 旧站有 `/pages/materials/`，官方站导航中无对应页面；材料相关内容需从魔盒配方页与数据表自行整理 |
| L6 | 官方站是否有「腐化 / Corruptions」独立页 | **缺失** | 官方导航无腐化专页；现有 `corruptions.md` 数据源为旧站，**来源已失效，需以本地数据表重新核对**（详见 mod 内容梳理文件的待核对项） |
| L7 | 官方站是否有「受膏 / Anointments」独立页 | **缺失** | 实测 `/zhCN/anointments.htm` 返回 200，但不在导航栏中，内容需复核是否为有效页面 |
| L8 | `ascendancy-challenges` 独立页 | **缺失** | 实测 `/zhCN/ascendancy_challenges.htm` 返回 404；挑战条件已并入 `ascendancies.htm` 内 |

---

## 附：完整 URL 一览（便于复制）

```
https://easternsunresurrected.com/zhCN
https://easternsunresurrected.com/zhCN/installation_guide.html
https://easternsunresurrected.com/zhCN/weapons.htm
https://easternsunresurrected.com/zhCN/armors.htm
https://easternsunresurrected.com/zhCN/prefixes.htm
https://easternsunresurrected.com/zhCN/suffixes.htm
https://easternsunresurrected.com/zhCN/quality_affixes.htm
https://easternsunresurrected.com/zhCN/unique_weapons.htm
https://easternsunresurrected.com/zhCN/unique_armors.htm
https://easternsunresurrected.com/zhCN/unique_others.htm
https://easternsunresurrected.com/zhCN/unique_mythicals.htm
https://easternsunresurrected.com/zhCN/sets.htm
https://easternsunresurrected.com/zhCN/gems.htm
https://easternsunresurrected.com/zhCN/gemwords.htm
https://easternsunresurrected.com/zhCN/runewords.htm
https://easternsunresurrected.com/zhCN/Eastern%20Sun%20Resurrected%20Cube%20Recipes.html
https://easternsunresurrected.com/zhCN/special_crafting_outcomes.htm
https://easternsunresurrected.com/zhCN/Eastern%20Sun%20Resurrected%20Maps.html
https://easternsunresurrected.com/zhCN/endgame_maps.htm
https://easternsunresurrected.com/zhCN/kill_ledger.htm
https://easternsunresurrected.com/zhCN/vessel_of_souls.htm
https://easternsunresurrected.com/zhCN/ascendancies.htm
https://easternsunresurrected.com/zhCN/specializations.htm
https://easternsunresurrected.com/zhCN/weapon_mastery.html
https://easternsunresurrected.com/zhCN/skill_information.htm
https://easternsunresurrected.com/zhCN/ias-calculator.html
https://easternsunresurrected.com/zhCN/drop-finder.html
https://easternsunresurrected.com/changelogs.html
```
