# 物品词缀全表

来源: 本机 `esr-wiki-overlay` 插件 `wiki-data.txt` 的 `item-affixes` 页
数据基线: 本机 mod **3.3.04**
更新: 2026-12-06

## 怎么用

玩家问「某个词缀是什么效果 / 最高能到多少 / 需要多少物品等级」时查本文件。

**本文件的组织方式与游戏内 Wiki 不同，先读这一段。**

游戏内 Wiki 是按「部位 × 前缀/后缀」列的，共 172 张表、22872 行。
但同一组词缀会在几十个部位里重复出现 —— 比如 `Axe Suffixes`、`Sword Suffixes`、
`Mace Suffixes` 这 5 张表的内容**完全一致**，`Superior` 表更是 25 个部位共用同一份。

所以本文件改按 **`Group`（词缀互斥组 ID）** 聚合：

| 口径 | 行数 | 说明 |
|---|---|---|
| 游戏内 Wiki 原始 | 22872 行 | 按部位重复展开 |
| **本文件聚合后** | **2416 行** | 按 Group 去重，**零信息丢失** |

> `Group` 是游戏里判断「这两条词缀能否同时存在」的互斥组编号。
> 同一件装备上，同一个 Group 的词缀只会出现一条。
> 所以按 Group 分组看，正好就是「这一类属性一共有几档、每档多强」。

### 需要查某个部位能出哪些词缀怎么办

翻到本文末尾的 [按部位反查](#附录按部位反查) —— 那里列出了 120 个部位各自包含哪些 Group。

## 字段说明

| 字段 | 含义 |
|---|---|
| Name | 词缀名。前缀如 `Sturdy`，后缀如 `of Alacrity` |
| Rare | 该词缀是否可出现于稀有物品（1=是） |
| Min iLvl | 最低物品等级。物品等级 = 掉落怪等级，低于此值不会出这条词缀 |
| Max iLvl | 最高物品等级。空白表示无上限 |
| Req Lvl | 需求等级。角色等级不够则装备上不会带这条词缀 |
| Rarity | 出现权重。数值越大越常见（同 Group 内比较才有意义） |
| Group | 词缀互斥组 ID |
| Stats | 属性效果 |

## 规模总览

| 分类 | 部位数 | 该分类涉及的 Group 数 |
|---|---|---|
| Armor | 32 | 79 |
| Weapons | 72 | 60 |
| Other | 16 | 101 |
| **合计** | **120** | **116（去重后）** |

> 三个分类的 Group 数加起来大于 116，因为**同一个 Group 常常横跨多个分类**。
> 例如「+X 减少伤害」这一族在护甲、武器、杂项部位都能出。这是设计使然，不是数据错误。
## 词缀家族（Group 明细）

按 Group 编号升序。每个 Group 下按物品等级排序，便于看「哪一档更强」。

### Group 1

> 标题补充：6 档 · 21 个部位 · Armor + Other + Weapons

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Orb Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Health | 1 | 7 | 18 | 5 | 18 | Damage Reduced by (1 to 2) |
| of Protection | 1 | 18 | 26 | 18 | 18 | Damage Reduced by (3 to 5) |
| of Absorption | 1 | 26 | 35 | 24 | 18 | Damage Reduced by (6 to 10) |
| of Life | 1 | 35 | 45 | 33 | 18 | Damage Reduced by (11 to 15) |
| of Anima | 1 | 45 | — | 43 | 9 | Damage Reduced by (16 to 20) |
| of Life Everlasting | 1 | 75 | — | 70 | 5 | Damage Reduced by (21 to 30) |

### Group 2

> 标题补充：6 档 · 18 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Warding | 1 | 7 | 18 | 5 | 18 | Magic Damage Reduced by (1 to 2) |
| of the Sentinel | 1 | 18 | 26 | 18 | 18 | Magic Damage Reduced by (3 to 5) |
| of Guarding | 1 | 26 | 35 | 24 | 18 | Magic Damage Reduced by (6 to 10) |
| of Negation | 1 | 35 | 45 | 33 | 18 | Magic Damage Reduced by (11 to 15) |
| of Nullifying | 1 | 45 | — | 43 | 9 | Magic Damage Reduced by (16 to 20) |
| of the Anti Mage | 1 | 75 | — | 70 | 5 | Magic Damage Reduced by (21 to 30) |

### Group 3

> 标题补充：13 档 · 20 个部位 · Armor + Other + Weapons

适用部位：`Any Shield Suffixes` / `Auric Shields Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Crossbow Quiver Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Orb Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Ducking | 1 | 9 | 15 | 6 | 18 | +(50 to 100) Defense vs. Melee |
| of Avoidance | 1 | 9 | 15 | 6 | 18 | +(50 to 100) Defense vs. Missile |
| of Molasses | 1 | 12 | 36 | 10 | 2 | Slows Target by +(3 to 6)% |
| of Evasion | 1 | 15 | 35 | 16 | 18 | +(100 to 200) Defense vs. Missile |
| of Elusion | 1 | 15 | 35 | 16 | 18 | +(100 to 200) Defense vs. Melee |
| of Stoicism | 1 | 22 | — | 16 | 6 | +(6 to 25) Lightning Absorb |
| of Desire | 1 | 23 | — | 16 | 6 | +(6 to 25) Cold Absorb |
| of Faith | 1 | 23 | — | 16 | 6 | +(6 to 25) Fire Absorb |
| of Molasses | 1 | 24 | 48 | 20 | 2 | Slows Target by +(7 to 10)% |
| of Molasses | 1 | 36 | 60 | 30 | 2 | Slows Target by +(11 to 14)% |

#### Group 3（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Molasses | 1 | 48 | 80 | 40 | 2 | Slows Target by +(15 to 18)% |
| of Molasses | 1 | 60 | — | 50 | 2 | Slows Target by +(19 to 22)% |
| of Molasses | 1 | 80 | — | 65 | 1 | Slows Target by +(23 to 25)% |

### Group 4

> 标题补充：8 档 · 34 个部位 · Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Quiver Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Piercing | 1 | 12 | 36 | 10 | 2 | +(10 to 15)% Piercing Attack |
| of Piercing | 1 | 24 | 48 | 20 | 2 | +(16 to 20)% Piercing Attack |
| of Piercing | 1 | 36 | 60 | 30 | 2 | +(21 to 25)% Piercing Attack |
| of Piercing | 1 | 48 | 80 | 40 | 2 | +(26 to 30)% Piercing Attack |
| of Piercing | 1 | 60 | — | 50 | 2 | +(31 to 40)% Piercing Attack |
| of Piercing | 1 | 80 | — | 65 | 1 | +(41 to 50)% Piercing Attack |
| of Piercing | 1 | 80 | — | 75 | 2 | Ignore Target's Defense |
| of Impaling | 1 | 85 | — | 78 | 1 | -100% Target Defense |

### Group 5

> 标题补充：7 档 · 35 个部位 · Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Large Charm Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Small Charm Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Puncturing | 1 | 15 | 30 | 8 | 20 | (-50 to -25) to Monster Defense Per Hit |
| of Bashing | 1 | 30 | 45 | 16 | 20 | (-75 to -50) to Monster Defense Per Hit |
| of Puncturing | 1 | 40 | 65 | 25 | 4 | -(3 to 4)% Target Defense |
| of Puncturing | 1 | 40 | 65 | 25 | 4 | -(1 to 2)% Target Defense |
| of Bashing | 1 | 45 | — | 24 | 20 | (-150 to -100) to Monster Defense Per Hit |
| of Puncturing | 1 | 65 | — | 40 | 2 | -(3 to 4)% Target Defense |
| of Puncturing | 1 | 65 | — | 40 | 2 | -(5 to 6)% Target Defense |

### Group 6

> 标题补充：22 档 · 18 个部位 · Armor + Other

适用部位：`Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Small Charm Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Thorns | 1 | 14 | 21 | 10 | 4 | Attacker Takes Damage of (10 to 20) |
| of Thorns | 1 | 14 | 21 | 10 | 10 | Attacker Takes Damage of (50 to 100) |
| of Thorns | 1 | 14 | 21 | 10 | 4 | Attacker Takes Damage of (16 to 33) |
| of Thorns | 1 | 14 | 21 | 10 | 4 | Attacker Takes Damage of (25 to 50) |
| of Thorns | 1 | 21 | 34 | 15 | 4 | Attacker Takes Damage of (34 to 100) |
| of Thorns | 1 | 21 | 34 | 15 | 4 | Attacker Takes Damage of (21 to 60) |
| of Spikes | 1 | 21 | 34 | 20 | 10 | Attacker Takes Damage of (150 to 300) |
| of Thorns | 1 | 21 | 34 | 15 | 4 | Attacker Takes Damage of (51 to 150) |
| of Malice | 1 | 25 | 52 | 20 | 10 | Attacker Takes Damage of (100 to 200) |
| of Thorns | 1 | 34 | 57 | 26 | 4 | Attacker Takes Damage of (61 to 70) |

#### Group 6（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Razors | 1 | 34 | 47 | 30 | 10 | Attacker Takes Damage of (400 to 600) |
| of Thorns | 1 | 34 | 57 | 26 | 4 | Attacker Takes Damage of (100 to 133) |
| of Thorns | 1 | 34 | 47 | 26 | 4 | Attacker Takes Damage of (151 to 200) |
| of Thorns | 1 | 47 | — | 39 | 4 | Attacker Takes Damage of (71 to 120) |
| of Swords | 1 | 47 | — | 45 | 5 | Attacker Takes Damage of (800 to 1500) |
| of Thorns | 1 | 47 | — | 39 | 4 | Attacker Takes Damage of (201 to 300) |
| of Thorns | 1 | 47 | — | 39 | 4 | Attacker Takes Damage of (134 to 200) |
| of Malice | 1 | 52 | — | 45 | 10 | Attacker Takes Damage of (201 to 350) |
| of Thorns | 1 | 57 | — | 49 | 2 | Attacker Takes Damage of (301 to 500) |
| of Thorns | 1 | 57 | — | 49 | 2 | Attacker Takes Damage of (201 to 340) |

#### Group 6（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Thorns | 1 | 57 | — | 49 | 2 | Attacker Takes Damage of (121 to 180) |
| of Malice | 1 | 70 | — | 60 | 5 | Attacker Takes Damage of (351 to 750) |

### Group 7

> 标题补充：108 档 · 37 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Quiver Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Quiver Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Jewel Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Readiness | 1 | 5 | 25 | 3 | 20 | +10% Increased Attack Speed |
| of Decrepify | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 10 Decrepify on Striking |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 5% Chance to Cast Level 5 Fire Enhanced Arrow on Striking |
| of Freezing Arrows | 1 | 12 | 36 | 10 | 2 | 18% Chance to Cast Level 5 Freezing Arrow when you Kill an Enemy |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 5% Chance to Cast Level 5 Magic Enhanced Arrow on Striking |
| of Lightning Arrows | 1 | 12 | 36 | 10 | 2 | 18% Chance to Cast Level 5 Lightning Arrow when you Kill an Enemy |
| of Cold Arrows | 1 | 12 | 36 | 10 | 2 | 18% Chance to Cast Level 5 Cold Arrow when you Kill an Enemy |
| of Exploding Arrows | 1 | 12 | 36 | 10 | 2 | 18% Chance to Cast Level 5 Exploding Arrow when you Kill an Enemy |
| of Pierce Flesh and Bone | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 10 Pierce Flesh & Bone on Striking |
| of Lower Resist | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 10 Lower Resist on Striking |

#### Group 7（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Arrows | 1 | 12 | 36 | 10 | 2 | 5% Chance to Cast Level 5 Cold Enhanced Arrow on Striking |
| of Magic Arrows | 1 | 12 | 36 | 10 | 2 | 18% Chance to Cast Level 5 Magic Arrow when you Kill an Enemy |
| of Immolation Arrows | 1 | 12 | 36 | 10 | 2 | 18% Chance to Cast Level 5 Immolation Arrow when you Kill an Enemy |
| of Damage Amplification | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 10 Amplify Damage on Striking |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 5% Chance to Cast Level 5 Arrow on Striking |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 5% Chance to Cast Level 5 Lightning Enhanced Arrow on Striking |
| of Tornado Shot | 1 | 12 | 36 | 10 | 2 | 18% Chance to Cast Level 5 Tornado Shot when you Kill an Enemy |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 5% Chance to Cast Level 5 Poison Enhanced Arrow on Striking |
| of Damage Amplification | 1 | 24 | 48 | 20 | 2 | 3% Chance to Cast Level 15 Amplify Damage on Striking |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 7% Chance to Cast Level 7 Poison Enhanced Arrow on Striking |

#### Group 7（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Lightning Arrows | 1 | 24 | 48 | 20 | 2 | 21% Chance to Cast Level 15 Lightning Arrow when you Kill an Enemy |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 7% Chance to Cast Level 7 Lightning Enhanced Arrow on Striking |
| of Tornado Shot | 1 | 24 | 48 | 20 | 2 | 21% Chance to Cast Level 15 Tornado Shot when you Kill an Enemy |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 7% Chance to Cast Level 7 Cold Enhanced Arrow on Striking |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 7% Chance to Cast Level 7 Magic Enhanced Arrow on Striking |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 7% Chance to Cast Level 7 Arrow on Striking |
| of Freezing Arrows | 1 | 24 | 48 | 20 | 2 | 21% Chance to Cast Level 15 Freezing Arrow when you Kill an Enemy |
| of Decrepify | 1 | 24 | 48 | 20 | 2 | 3% Chance to Cast Level 15 Decrepify on Striking |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 7% Chance to Cast Level 7 Fire Enhanced Arrow on Striking |
| of Exploding Arrows | 1 | 24 | 48 | 20 | 2 | 21% Chance to Cast Level 15 Exploding Arrow when you Kill an Enemy |

#### Group 7（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Lower Resist | 1 | 24 | 48 | 20 | 2 | 3% Chance to Cast Level 15 Lower Resist on Striking |
| of Magic Arrows | 1 | 24 | 48 | 20 | 2 | 21% Chance to Cast Level 15 Magic Arrow when you Kill an Enemy |
| of Immolation Arrows | 1 | 24 | 48 | 20 | 2 | 21% Chance to Cast Level 15 Immolation Arrow when you Kill an Enemy |
| of Pierce Flesh and Bone | 1 | 24 | 48 | 20 | 2 | 3% Chance to Cast Level 15 Pierce Flesh & Bone on Striking |
| of Cold Arrows | 1 | 24 | 48 | 20 | 2 | 21% Chance to Cast Level 15 Cold Arrow when you Kill an Enemy |
| of Alacrity | 1 | 25 | — | 17 | 20 | +20% Increased Attack Speed |
| of Swiftness | 1 | 34 | — | 26 | 10 | +30% Increased Attack Speed |
| of Lightning Arrows | 1 | 36 | 60 | 30 | 2 | 24% Chance to Cast Level 25 Lightning Arrow when you Kill an Enemy |
| of Lower Resist | 1 | 36 | 60 | 30 | 2 | 3% Chance to Cast Level 20 Lower Resist on Striking |
| of Exploding Arrows | 1 | 36 | 60 | 30 | 2 | 24% Chance to Cast Level 25 Exploding Arrow when you Kill an Enemy |

#### Group 7（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Magic Arrows | 1 | 36 | 60 | 30 | 2 | 24% Chance to Cast Level 25 Magic Arrow when you Kill an Enemy |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 9% Chance to Cast Level 9 Poison Enhanced Arrow on Striking |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 9% Chance to Cast Level 9 Fire Enhanced Arrow on Striking |
| of Cold Arrows | 1 | 36 | 60 | 30 | 2 | 24% Chance to Cast Level 25 Cold Arrow when you Kill an Enemy |
| of Freezing Arrows | 1 | 36 | 60 | 30 | 2 | 24% Chance to Cast Level 25 Freezing Arrow when you Kill an Enemy |
| of Decrepify | 1 | 36 | 60 | 30 | 2 | 3% Chance to Cast Level 20 Decrepify on Striking |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 9% Chance to Cast Level 9 Arrow on Striking |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 9% Chance to Cast Level 9 Magic Enhanced Arrow on Striking |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 9% Chance to Cast Level 9 Lightning Enhanced Arrow on Striking |
| of Pierce Flesh and Bone | 1 | 36 | 60 | 30 | 2 | 3% Chance to Cast Level 20 Pierce Flesh & Bone on Striking |

#### Group 7（表6）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Arrows | 1 | 36 | 60 | 30 | 2 | 9% Chance to Cast Level 9 Cold Enhanced Arrow on Striking |
| of Tornado Shot | 1 | 36 | 60 | 30 | 2 | 24% Chance to Cast Level 25 Tornado Shot when you Kill an Enemy |
| of Immolation Arrows | 1 | 36 | 60 | 30 | 2 | 24% Chance to Cast Level 25 Immolation Arrow when you Kill an Enemy |
| of Damage Amplification | 1 | 36 | 60 | 30 | 2 | 3% Chance to Cast Level 20 Amplify Damage on Striking |
| of Fervor | 1 | 39 | — | 31 | 10 | +(10 to 20)% Increased Attack Speed |
| of Burst of Speed | 1 | 46 | — | 38 | 10 | +40% Increased Attack Speed |
| of Immolation Arrows | 1 | 48 | — | 40 | 2 | 27% Chance to Cast Level 30 Immolation Arrow when you Kill an Enemy |
| of Arrows | 1 | 48 | — | 40 | 2 | 11% Chance to Cast Level 11 Magic Enhanced Arrow on Striking |
| of Arrows | 1 | 48 | — | 40 | 2 | 11% Chance to Cast Level 11 Fire Enhanced Arrow on Striking |
| of Arrows | 1 | 48 | — | 40 | 2 | 11% Chance to Cast Level 11 Lightning Enhanced Arrow on Striking |

#### Group 7（表7）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Damage Amplification | 1 | 48 | — | 40 | 2 | 3% Chance to Cast Level 25 Amplify Damage on Striking |
| of Tornado Shot | 1 | 48 | — | 40 | 2 | 27% Chance to Cast Level 30 Tornado Shot when you Kill an Enemy |
| of Cold Arrows | 1 | 48 | — | 40 | 2 | 27% Chance to Cast Level 30 Cold Arrow when you Kill an Enemy |
| of Decrepify | 1 | 48 | — | 40 | 2 | 3% Chance to Cast Level 25 Decrepify on Striking |
| of Arrows | 1 | 48 | — | 40 | 2 | 11% Chance to Cast Level 11 Cold Enhanced Arrow on Striking |
| of Magic Arrows | 1 | 48 | — | 40 | 2 | 27% Chance to Cast Level 30 Magic Arrow when you Kill an Enemy |
| of Arrows | 1 | 48 | — | 40 | 2 | 11% Chance to Cast Level 11 Poison Enhanced Arrow on Striking |
| of Pierce Flesh and Bone | 1 | 48 | — | 40 | 2 | 3% Chance to Cast Level 25 Pierce Flesh & Bone on Striking |
| of Lightning Arrows | 1 | 48 | — | 40 | 2 | 27% Chance to Cast Level 30 Lightning Arrow when you Kill an Enemy |
| of Lower Resist | 1 | 48 | — | 40 | 2 | 3% Chance to Cast Level 25 Lower Resist on Striking |

#### Group 7（表8）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Freezing Arrows | 1 | 48 | — | 40 | 2 | 27% Chance to Cast Level 30 Freezing Arrow when you Kill an Enemy |
| of Arrows | 1 | 48 | — | 40 | 2 | 11% Chance to Cast Level 11 Arrow on Striking |
| of Exploding Arrows | 1 | 48 | — | 40 | 2 | 27% Chance to Cast Level 30 Exploding Arrow when you Kill an Enemy |
| of Cold Arrows | 1 | 60 | — | 50 | 2 | 30% Chance to Cast Level 35 Cold Arrow when you Kill an Enemy |
| of Tornado Shot | 1 | 60 | — | 50 | 2 | 30% Chance to Cast Level 35 Tornado Shot when you Kill an Enemy |
| of Decrepify | 1 | 60 | — | 50 | 2 | 3% Chance to Cast Level 30 Decrepify on Striking |
| of Arrows | 1 | 60 | — | 50 | 2 | 13% Chance to Cast Level 13 Lightning Enhanced Arrow on Striking |
| of Pierce Flesh and Bone | 1 | 60 | — | 50 | 2 | 3% Chance to Cast Level 30 Pierce Flesh & Bone on Striking |
| of Exploding Arrows | 1 | 60 | — | 50 | 2 | 30% Chance to Cast Level 35 Exploding Arrow when you Kill an Enemy |
| of Immolation Arrows | 1 | 60 | — | 50 | 2 | 30% Chance to Cast Level 35 Immolation Arrow when you Kill an Enemy |

#### Group 7（表9）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Magic Arrows | 1 | 60 | — | 50 | 2 | 30% Chance to Cast Level 35 Magic Arrow when you Kill an Enemy |
| of Arrows | 1 | 60 | — | 50 | 2 | 13% Chance to Cast Level 13 Poison Enhanced Arrow on Striking |
| of Damage Amplification | 1 | 60 | — | 50 | 2 | 3% Chance to Cast Level 30 Amplify Damage on Striking |
| of Arrows | 1 | 60 | — | 50 | 2 | 13% Chance to Cast Level 13 Cold Enhanced Arrow on Striking |
| of Lightning Arrows | 1 | 60 | — | 50 | 2 | 30% Chance to Cast Level 35 Lightning Arrow when you Kill an Enemy |
| of Arrows | 1 | 60 | — | 50 | 2 | 13% Chance to Cast Level 13 Magic Enhanced Arrow on Striking |
| of Lower Resist | 1 | 60 | — | 50 | 2 | 3% Chance to Cast Level 30 Lower Resist on Striking |
| of Arrows | 1 | 60 | — | 50 | 2 | 13% Chance to Cast Level 13 Fire Enhanced Arrow on Striking |
| of Freezing Arrows | 1 | 60 | — | 50 | 2 | 30% Chance to Cast Level 35 Freezing Arrow when you Kill an Enemy |
| of Arrows | 1 | 60 | — | 50 | 2 | 13% Chance to Cast Level 13 Arrow on Striking |

#### Group 7（表10）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Lightning Arrows | 1 | 80 | — | 65 | 1 | 33% Chance to Cast Level 40 Lightning Arrow when you Kill an Enemy |
| of Immolation Arrows | 1 | 80 | — | 65 | 1 | 33% Chance to Cast Level 40 Immolation Arrow when you Kill an Enemy |
| of Cold Arrows | 1 | 80 | — | 65 | 1 | 33% Chance to Cast Level 40 Cold Arrow when you Kill an Enemy |
| of Exploding Arrows | 1 | 80 | — | 65 | 1 | 33% Chance to Cast Level 40 Exploding Arrow when you Kill an Enemy |
| of Freezing Arrows | 1 | 80 | — | 65 | 1 | 33% Chance to Cast Level 40 Freezing Arrow when you Kill an Enemy |
| of Magic Arrows | 1 | 80 | — | 65 | 1 | 33% Chance to Cast Level 40 Magic Arrow when you Kill an Enemy |
| of Damage Amplification | 1 | 80 | — | 65 | 1 | 3% Chance to Cast Level 40 Amplify Damage on Striking |
| of Arrows | 1 | 80 | — | 65 | 1 | 15% Chance to Cast Level 15 Cold Enhanced Arrow on Striking |
| of Arrows | 1 | 80 | — | 65 | 1 | 15% Chance to Cast Level 15 Lightning Enhanced Arrow on Striking |
| of Arrows | 1 | 80 | — | 65 | 1 | 15% Chance to Cast Level 15 Arrow on Striking |

#### Group 7（表11）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Pierce Flesh and Bone | 1 | 80 | — | 65 | 1 | 3% Chance to Cast Level 40 Pierce Flesh & Bone on Striking |
| of Tornado Shot | 1 | 80 | — | 65 | 1 | 33% Chance to Cast Level 40 Tornado Shot when you Kill an Enemy |
| of Arrows | 1 | 80 | — | 65 | 1 | 15% Chance to Cast Level 15 Poison Enhanced Arrow on Striking |
| of Lower Resist | 1 | 80 | — | 65 | 1 | 3% Chance to Cast Level 40 Lower Resist on Striking |
| of Arrows | 1 | 80 | — | 65 | 1 | 15% Chance to Cast Level 15 Fire Enhanced Arrow on Striking |
| of Decrepify | 1 | 80 | — | 65 | 1 | 3% Chance to Cast Level 40 Decrepify on Striking |
| of Arrows | 1 | 80 | — | 65 | 1 | 15% Chance to Cast Level 15 Magic Enhanced Arrow on Striking |
| of Fervor | 1 | 85 | — | 31 | 5 | +(15 to 30)% Increased Attack Speed |

### Group 8

> 标题补充：10 档 · 7 个部位 · Armor + Other

适用部位：`Any Shield Suffixes` / `Auric Shields Suffixes` / `Bow Quiver Suffixes` / `Crossbow Quiver Suffixes` / `Grimoire Suffixes` / `Shield Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Strength | 1 | 12 | 36 | 10 | 4 | +(2 to 5) to Strength |
| of Strength | 1 | 24 | 48 | 20 | 4 | +(6 to 10) to Strength |
| of Blocking | 1 | 25 | 50 | 10 | 76 | +15% Faster Block Rate<br>+1% Increased Chance of Blocking |
| of Deflecting | 1 | 35 | 65 | 20 | 76 | +25% Faster Block Rate<br>+(1 to 2)% Increased Chance of Blocking |
| of Strength | 1 | 36 | 60 | 30 | 4 | +(11 to 15) to Strength |
| of Strength | 1 | 48 | 80 | 40 | 4 | +(16 to 25) to Strength |
| of Parrying | 1 | 50 | — | 35 | 76 | +35% Faster Block Rate<br>+(2 to 3)% Increased Chance of Blocking |
| of Strength | 1 | 60 | — | 50 | 4 | +(26 to 35) to Strength |
| of Repelling | 1 | 65 | — | 50 | 38 | +40% Faster Block Rate<br>+(3 to 5)% Increased Chance of Blocking |
| of Strength | 1 | 80 | — | 65 | 2 | +(36 to 50) to Strength |

### Group 9

> 标题补充：11 档 · 11 个部位 · Armor + Other + Weapons

适用部位：`Amulet Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Crossbow Quiver Suffixes` / `Druid Club Suffixes` / `Necromancer Dagger Suffixes` / `Orb Suffixes` / `Ring Suffixes` / `Scepter Suffixes` / `Staff Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Apprentice | 1 | 7 | 40 | 5 | 40 | +10% Faster Cast Rate |
| of Dexterity | 1 | 12 | 36 | 10 | 4 | +(2 to 5) to Dexterity |
| of the Magus | 1 | 17 | — | 15 | 20 | +15% Faster Cast Rate |
| of Dexterity | 1 | 24 | 48 | 20 | 4 | +(6 to 10) to Dexterity |
| of the Magus | 1 | 27 | — | 25 | 20 | +20% Faster Cast Rate |
| of Dexterity | 1 | 36 | 60 | 30 | 4 | +(11 to 15) to Dexterity |
| of Dexterity | 1 | 48 | 80 | 40 | 4 | +(16 to 25) to Dexterity |
| of the Wizard | 1 | 48 | — | 36 | 20 | +30% Faster Cast Rate |
| of Dexterity | 1 | 60 | — | 50 | 4 | +(26 to 35) to Dexterity |
| of the Wizard | 1 | 65 | — | 54 | 10 | +40% Faster Cast Rate |

#### Group 9（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Dexterity | 1 | 80 | — | 65 | 2 | +(36 to 50) to Dexterity |

### Group 10

> 标题补充：59 档 · 49 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Belt Suffixes` / `Blunt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Cloak Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Grand Charm Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Jewel Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Large Charm Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Small Charm Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Blight | 1 | 4 | 25 | 3 | 10 | Adds 50 Poison Damage to Attacks over 2 Seconds |
| of Flame | 1 | 4 | 25 | 3 | 10 | +(10 to 20) to Minimum Fire Damage to Attacks<br>+(21 to 40) to Maximum Fire Damage to Attacks |
| of Frost | 1 | 4 | 25 | 3 | 10 | +(5 to 15) to Minimum Cold Damage to Attacks<br>+(16 to 30) to Maximum Cold Damage to Attacks |
| of Shock | 1 | 4 | 25 | 3 | 10 | +1 to Minimum Lightning Damage to Attacks<br>+(31 to 80) to Maximum Lightning Damage to Attacks |
| of the Aether | 1 | 4 | 25 | 3 | 10 | +(10 to 20) Minimum Magic Damage to Attacks<br>+(21 to 40) Maximum Magic Damage to Attacks |
| of the Aether | 1 | 15 | 34 | 15 | 10 | +(41 to 60) Minimum Magic Damage to Attacks<br>+(61 to 85) Maximum Magic Damage to Attacks |
| of Venom | 1 | 15 | 34 | 15 | 10 | Adds 125 Poison Damage to Attacks over 3 Seconds |
| of Fire | 1 | 15 | 34 | 15 | 10 | +(41 to 60) to Minimum Fire Damage to Attacks<br>+(61 to 85) to Maximum Fire Damage to Attacks |
| of Frost | 1 | 15 | 25 | 6 | 2 | +(10 to 20) to Minimum Cold Damage to Attacks<br>+(21 to 40) to Maximum Cold Damage to Attacks |
| of Lightning | 1 | 15 | 34 | 15 | 10 | +1 to Minimum Lightning Damage to Attacks<br>+(81 to 180) to Maximum Lightning Damage to Attacks |

#### Group 10（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Icicle | 1 | 15 | 34 | 15 | 10 | +(31 to 50) to Minimum Cold Damage to Attacks<br>+(51 to 75) to Maximum Cold Damage to Attacks |
| of Frigidity | 1 | 16 | 58 | 12 | 8 | +(10 to 20) to Minimum Cold Damage to Attacks<br>+(21 to 40) to Maximum Cold Damage to Attacks |
| of Frost | 1 | 18 | 39 | 13 | 2 | +(6 to 13) to Minimum Cold Damage to Attacks<br>+(14 to 26) to Maximum Cold Damage to Attacks |
| of the Glacier | 1 | 25 | 50 | 27 | 10 | +(76 to 100) to Minimum Cold Damage to Attacks<br>+(101 to 200) to Maximum Cold Damage to Attacks |
| of Burning | 1 | 25 | 50 | 27 | 10 | +(86 to 125) to Minimum Fire Damage to Attacks<br>+(126 to 190) to Maximum Fire Damage to Attacks |
| of the Icicle | 1 | 25 | 50 | 21 | 2 | +(20 to 30) to Minimum Cold Damage to Attacks<br>+(41 to 60) to Maximum Cold Damage to Attacks |
| of Pestilence | 1 | 25 | 50 | 27 | 10 | Adds 350 Poison Damage to Attacks over 4 Seconds |
| of Thunder | 1 | 25 | 50 | 27 | 10 | +1 to Minimum Lightning Damage to Attacks<br>+(181 to 360) to Maximum Lightning Damage to Attacks |
| of the Aether | 1 | 25 | 50 | 27 | 10 | +(86 to 125) Minimum Magic Damage to Attacks<br>+(126 to 190) Maximum Magic Damage to Attacks |
| of Frost | 1 | 27 | 42 | 20 | 2 | +(4 to 8) to Minimum Cold Damage to Attacks<br>+(9 to 15) to Maximum Cold Damage to Attacks |

#### Group 10（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Storms | 1 | 34 | 70 | 39 | 10 | Adds 1-550 Lightning Damage to Attacks<br>-(5 to 10)% to Enemy Lightning Resist |
| of the Aether | 1 | 34 | 70 | 39 | 8 | +200 Minimum Magic Damage to Attacks<br>+300 Maximum Magic Damage to Attacks |
| of Anthrax | 1 | 34 | 70 | 39 | 10 | Adds 640 Poison Damage to Attacks over 4 Seconds<br>-(5 to 10)% to Enemy Poison Resist |
| of Incineration | 1 | 34 | 70 | 39 | 10 | Adds 200-300 Fire Damage to Attacks<br>-(5 to 10)% to Enemy Fire Resist |
| of Winter | 1 | 34 | 70 | 39 | 10 | Adds 201-250 Cold Damage to Attacks over 6 Seconds<br>-(5 to 10)% to Enemy Cold Resist |
| of the Icicle | 1 | 35 | 85 | 31 | 8 | +(21 to 40) to Minimum Cold Damage to Attacks<br>+(41 to 80) to Maximum Cold Damage to Attacks |
| of the Icicle | 1 | 39 | 64 | 31 | 2 | +(13 to 20) to Minimum Cold Damage to Attacks<br>+(27 to 40) to Maximum Cold Damage to Attacks |
| of the Icicle | 1 | 42 | 66 | 34 | 2 | +(9 to 12) to Minimum Cold Damage to Attacks<br>+(16 to 22) to Maximum Cold Damage to Attacks |
| of the Iceberg | 1 | 50 | — | 51 | 10 | Adds 251-400 Cold Damage to Attacks over 8 Seconds<br>-(11 to 20)% to Enemy Cold Resist |
| of Thunder | 1 | 50 | — | 40 | 5 | +1 to Minimum Lightning Damage to Attacks<br>+(520 to 550) to Maximum Lightning Damage to Attacks |

#### Group 10（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Glacier | 1 | 50 | 85 | 42 | 1 | +(31 to 50) to Minimum Cold Damage to Attacks<br>+(61 to 100) to Maximum Cold Damage to Attacks |
| of Arcing | 1 | 50 | — | 51 | 10 | Adds 1-750 Lightning Damage to Attacks<br>-(11 to 20)% to Enemy Lightning Resist |
| of Wildfire | 1 | 50 | — | 51 | 10 | Adds 300-400 Fire Damage to Attacks<br>-(11 to 20)% to Enemy Fire Resist |
| of Burning | 1 | 50 | — | 40 | 5 | +(110 to 160) to Minimum Fire Damage to Attacks<br>+(210 to 310) to Maximum Fire Damage to Attacks |
| of the Aether | 1 | 50 | — | 40 | 5 | +200 Minimum Magic Damage to Attacks<br>+400 Maximum Magic Damage to Attacks |
| of the Glacier | 1 | 50 | — | 40 | 5 | +(100 to 150) to Minimum Cold Damage to Attacks<br>+(200 to 300) to Maximum Cold Damage to Attacks |
| of the Aether | 1 | 50 | — | 51 | 8 | +500 Minimum Magic Damage to Attacks<br>+600 Maximum Magic Damage to Attacks<br>+(15 to 25)% to Magic Spell Damage |
| of Pestilence | 1 | 50 | — | 40 | 5 | Adds 1000 Poison Damage to Attacks over 2 Seconds |
| of Toxin | 1 | 50 | — | 51 | 10 | Adds 1125 Poison Damage to Attacks over 3 Seconds<br>-(11 to 20)% to Enemy Poison Resist |
| of the Glacier | 1 | 58 | — | 45 | 8 | +(81 to 160) to Minimum Cold Damage to Attacks<br>+(161 to 300) to Maximum Cold Damage to Attacks |

#### Group 10（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Glacier | 1 | 64 | 89 | 56 | 1 | +(21 to 34) to Minimum Cold Damage to Attacks<br>+(41 to 70) to Maximum Cold Damage to Attacks |
| of the Glacier | 1 | 66 | 91 | 58 | 1 | +(13 to 20) to Minimum Cold Damage to Attacks<br>+(23 to 36) to Maximum Cold Damage to Attacks |
| of the Aether | 1 | 70 | — | 62 | 4 | +800 Minimum Magic Damage to Attacks<br>+1500 Maximum Magic Damage to Attacks<br>+(26 to 50)% to Magic Spell Damage |
| of the Scorpion | 1 | 70 | — | 62 | 5 | Adds 5000 Poison Damage to Attacks over 2 Seconds<br>-(21 to 40)% to Enemy Poison Resist |
| of the Ice Age | 1 | 70 | — | 62 | 5 | Adds 500-1000 Cold Damage to Attacks over 10 Seconds<br>-(21 to 40)% to Enemy Cold Resist |
| of Apocalypse | 1 | 70 | — | 62 | 5 | Adds 550-1050 Fire Damage to Attacks<br>-(21 to 40)% to Enemy Fire Resist |
| of Electricity | 1 | 70 | — | 62 | 5 | Adds 1-1800 Lightning Damage to Attacks<br>-(21 to 40)% to Enemy Lightning Resist |
| of Winter | 1 | 80 | — | 60 | 1 | Adds 300-500 Cold Damage to Attacks over 6 Seconds<br>-(15 to 25)% to Enemy Cold Resist |
| of the Aether | 1 | 80 | — | 60 | 2 | +500 Minimum Magic Damage to Attacks<br>+750 Maximum Magic Damage to Attacks<br>+(25 to 35)% to Magic Spell Damage |
| of Storms | 1 | 80 | — | 60 | 1 | Adds 1-900 Lightning Damage to Attacks<br>-(15 to 25)% to Enemy Lightning Resist |

#### Group 10（表6）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Anthrax | 1 | 80 | — | 60 | 1 | Adds 1500-750 Poison Damage to Attacks over 1 Seconds<br>-(15 to 25)% to Enemy Poison Resist |
| of Incineration | 1 | 80 | — | 60 | 1 | Adds 300-550 Fire Damage to Attacks<br>-(15 to 25)% to Enemy Fire Resist |
| of Winter |  | 85 | — | 78 | 1 | +(101 to 200) to Minimum Cold Damage to Attacks<br>+(201 to 400) to Maximum Cold Damage to Attacks |
| of Winter | 1 | 85 | — | 78 | 1 | +(51 to 100) to Minimum Cold Damage to Attacks<br>+(101 to 200) to Maximum Cold Damage to Attacks |
| of the Glacier | 1 | 85 | — | 54 | 4 | +(161 to 225) to Minimum Cold Damage to Attacks<br>+(301 to 400) to Maximum Cold Damage to Attacks |
| of Winter |  | 89 | — | 81 | 1 | +(71 to 140) to Minimum Cold Damage to Attacks<br>+(141 to 270) to Maximum Cold Damage to Attacks |
| of Winter | 1 | 89 | — | 81 | 1 | +(35 to 70) to Minimum Cold Damage to Attacks<br>+(71 to 140) to Maximum Cold Damage to Attacks |
| of Winter | 1 | 91 | — | 83 | 1 | +(21 to 36) to Minimum Cold Damage to Attacks<br>+(37 to 70) to Maximum Cold Damage to Attacks |
| of Winter |  | 91 | — | 83 | 1 | +(37 to 70) to Minimum Cold Damage to Attacks<br>+(71 to 140) to Maximum Cold Damage to Attacks |

### Group 11

> 标题补充：21 档 · 5 个部位 · Other

适用部位：`Bow Quiver Suffixes` / `Crossbow Quiver Suffixes` / `Grand Charm Suffixes` / `Large Charm Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Energy | 1 | 12 | 36 | 10 | 4 | +(2 to 5) to Energy |
| of Flame | 1 | 15 | 25 | 6 | 2 | +(15 to 25) to Minimum Fire Damage to Attacks<br>+(26 to 45) to Maximum Fire Damage to Attacks |
| of Flame | 1 | 18 | 39 | 13 | 2 | +(11 to 18) to Minimum Fire Damage to Attacks<br>+(19 to 31) to Maximum Fire Damage to Attacks |
| of Energy | 1 | 24 | 48 | 20 | 4 | +(6 to 15) to Energy |
| of Fire | 1 | 25 | 50 | 21 | 2 | +(25 to 35) to Minimum Fire Damage to Attacks<br>+(46 to 65) to Maximum Fire Damage to Attacks |
| of Flame | 1 | 27 | 42 | 20 | 2 | +(9 to 13) to Minimum Fire Damage to Attacks<br>+(14 to 20) to Maximum Fire Damage to Attacks |
| of Energy | 1 | 36 | 60 | 30 | 4 | +(16 to 20) to Energy |
| of Fire | 1 | 39 | 64 | 31 | 2 | +(18 to 25) to Minimum Fire Damage to Attacks<br>+(32 to 45) to Maximum Fire Damage to Attacks |
| of Fire | 1 | 42 | 66 | 34 | 2 | +(14 to 17) to Minimum Fire Damage to Attacks<br>+(21 to 27) to Maximum Fire Damage to Attacks |
| of Energy | 1 | 48 | 80 | 40 | 4 | +(21 to 35) to Energy |

#### Group 11（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Burning | 1 | 50 | 85 | 42 | 1 | +(36 to 55) to Minimum Fire Damage to Attacks<br>+(66 to 105) to Maximum Fire Damage to Attacks |
| of Energy | 1 | 60 | — | 50 | 4 | +(36 to 55) to Energy |
| of Burning | 1 | 64 | 89 | 56 | 1 | +(26 to 39) to Minimum Fire Damage to Attacks<br>+(51 to 80) to Maximum Fire Damage to Attacks |
| of Burning | 1 | 66 | 91 | 58 | 1 | +(18 to 25) to Minimum Fire Damage to Attacks<br>+(28 to 41) to Maximum Fire Damage to Attacks |
| of Energy | 1 | 80 | — | 65 | 2 | +(56 to 80) to Energy |
| of Incineration | 1 | 85 | — | 78 | 1 | +(61 to 110) to Minimum Fire Damage to Attacks<br>+(111 to 210) to Maximum Fire Damage to Attacks |
| of Incineration |  | 85 | — | 78 | 1 | +(116 to 215) to Minimum Fire Damage to Attacks<br>+(216 to 415) to Maximum Fire Damage to Attacks |
| of Incineration |  | 89 | — | 81 | 1 | +(86 to 155) to Minimum Fire Damage to Attacks<br>+(146 to 275) to Maximum Fire Damage to Attacks |
| of Incineration | 1 | 89 | — | 81 | 1 | +(45 to 80) to Minimum Fire Damage to Attacks<br>+(86 to 155) to Maximum Fire Damage to Attacks |
| of Incineration |  | 91 | — | 83 | 1 | +(52 to 85) to Minimum Fire Damage to Attacks<br>+(86 to 155) to Maximum Fire Damage to Attacks |

#### Group 11（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Incineration | 1 | 91 | — | 83 | 1 | +(31 to 46) to Minimum Fire Damage to Attacks<br>+(47 to 80) to Maximum Fire Damage to Attacks |

### Group 12

> 标题补充：25 档 · 6 个部位 · Other

适用部位：`Bow Quiver Suffixes` / `Crossbow Quiver Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Life | 1 | 12 | 36 | 10 | 2 | +(10 to 20) to Life |
| of Shock | 1 | 15 | 25 | 6 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(41 to 70) to Maximum Lightning Damage to Attacks |
| of Passion | 1 | 16 | 58 | 12 | 8 | +(15 to 25) to Minimum Fire Damage to Attacks<br>+(26 to 45) to Maximum Fire Damage to Attacks |
| of Shock | 1 | 18 | 49 | 13 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(30 to 50) to Maximum Lightning Damage to Attacks |
| of Life | 1 | 24 | 48 | 20 | 2 | +(21 to 30) to Life |
| of Lightning | 1 | 25 | 50 | 21 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(71 to 100) to Maximum Lightning Damage to Attacks |
| of Shock | 1 | 27 | 42 | 20 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(20 to 35) to Maximum Lightning Damage to Attacks |
| of Fire | 1 | 35 | 85 | 31 | 8 | +(26 to 45) to Minimum Fire Damage to Attacks<br>+(46 to 85) to Maximum Fire Damage to Attacks |
| of Substinence | 1 | 36 | 60 | 30 | 2 | +(31 to 45) to Life |
| of Lightning | 1 | 39 | 64 | 31 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(51 to 70) to Maximum Lightning Damage to Attacks |

#### Group 12（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Lightning | 1 | 42 | 66 | 34 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(36 to 45) to Maximum Lightning Damage to Attacks |
| of Substinence | 1 | 48 | — | 40 | 2 | +(46 to 60) to Life |
| of Thunder | 1 | 50 | 85 | 42 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(101 to 160) to Maximum Lightning Damage to Attacks |
| of Burning | 1 | 58 | — | 45 | 8 | +(91 to 170) to Minimum Fire Damage to Attacks<br>+(171 to 310) to Maximum Fire Damage to Attacks |
| of Vita | 1 | 60 | — | 50 | 2 | +(61 to 80) to Life |
| of Thunder | 1 | 64 | 89 | 56 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(71 to 130) to Maximum Lightning Damage to Attacks |
| of Thunder | 1 | 66 | 91 | 58 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(46 to 70) to Maximum Lightning Damage to Attacks |
| of Vita | 1 | 80 | — | 65 | 2 | +(81 to 100) to Life |
| of Storms | 1 | 85 | — | 78 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(161 to 330) to Maximum Lightning Damage to Attacks |
| of Storms |  | 85 | — | 78 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(331 to 630) to Maximum Lightning Damage to Attacks |

#### Group 12（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Burning | 1 | 85 | — | 54 | 4 | +(180 to 240) to Minimum Fire Damage to Attacks<br>+(315 to 415) to Maximum Fire Damage to Attacks |
| of Storms | 1 | 89 | — | 81 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(131 to 235) to Maximum Lightning Damage to Attacks |
| of Storms |  | 89 | — | 81 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(236 to 420) to Maximum Lightning Damage to Attacks |
| of Storms |  | 91 | — | 83 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(131 to 250) to Maximum Lightning Damage to Attacks |
| of Storms | 1 | 91 | — | 83 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(71 to 130) to Maximum Lightning Damage to Attacks |

### Group 13

> 标题补充：27 档 · 6 个部位 · Other

适用部位：`Bow Quiver Suffixes` / `Crossbow Quiver Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Blight | 1 | 15 | 25 | 6 | 2 | Adds 160-500 Poison Damage to Attacks over 4 Seconds |
| of Ennui | 1 | 16 | 58 | 12 | 8 | +1 to Minimum Lightning Damage to Attacks<br>+(41 to 70) to Maximum Lightning Damage to Attacks |
| of Blight | 1 | 18 | 39 | 13 | 2 | Adds 118-345 Poison Damage to Attacks over 4 Seconds |
| of Venom | 1 | 25 | 50 | 21 | 2 | Adds 480-1000 Poison Damage to Attacks over 4 Seconds |
| of Blight | 1 | 27 | 42 | 20 | 2 | Adds 65-178 Poison Damage to Attacks over 4 Seconds |
| of Targeting | 1 | 35 | 45 | 28 | 2 | +(10 to 15)% Deadly Strike |
| of Lightning | 1 | 35 | 85 | 31 | 8 | +1 to Minimum Lightning Damage to Attacks<br>+(71 to 140) to Maximum Lightning Damage to Attacks |
| of Mauling | 1 | 35 | 45 | 28 | 2 | +(10 to 15)% Chance of Crushing Blow |
| of Venom | 1 | 39 | 64 | 31 | 2 | Adds 332-679 Poison Damage to Attacks over 4 Seconds |
| of Venom | 1 | 42 | 66 | 34 | 2 | Adds 171-345 Poison Damage to Attacks over 4 Seconds |

#### Group 13（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Targeting | 1 | 45 | — | 37 | 2 | +(16 to 20)% Deadly Strike |
| of Mauling | 1 | 45 | — | 37 | 2 | +(16 to 20)% Chance of Crushing Blow |
| of Pestilence | 1 | 50 | 85 | 42 | 1 | Adds 720-1250 Poison Damage to Attacks over 3 Seconds |
| of Thunder | 1 | 58 | — | 45 | 8 | +1 to Minimum Lightning Damage to Attacks<br>+(260 to 500) to Maximum Lightning Damage to Attacks |
| of Mauling | 1 | 60 | — | 48 | 2 | +(21 to 25)% Chance of Crushing Blow |
| of Targeting | 1 | 60 | — | 48 | 2 | +(21 to 25)% Deadly Strike |
| of Pestilence | 1 | 64 | 89 | 56 | 1 | Adds 489-842 Poison Damage to Attacks over 3 Seconds |
| of Pestilence | 1 | 66 | 91 | 58 | 1 | Adds 249-425 Poison Damage to Attacks over 3 Seconds |
| of Mauling | 1 | 75 | — | 61 | 1 | +(26 to 30)% Chance of Crushing Blow |
| of Targeting | 1 | 75 | — | 61 | 1 | +(26 to 30)% Deadly Strike |

#### Group 13（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Anthrax | 1 | 85 | — | 78 | 1 | Adds 800-1042 Poison Damage to Attacks over 2 Seconds |
| of Thunder | 1 | 85 | — | 54 | 4 | +1 to Minimum Lightning Damage to Attacks<br>+(500 to 700) to Maximum Lightning Damage to Attacks |
| of Anthrax |  | 85 | — | 78 | 1 | Adds 1000-1250 Poison Damage to Attacks over 2 Seconds |
| of Anthrax | 1 | 89 | — | 81 | 1 | Adds 539-700 Poison Damage to Attacks over 2 Seconds |
| of Anthrax |  | 89 | — | 81 | 1 | Adds 672-839 Poison Damage to Attacks over 2 Seconds |
| of Anthrax |  | 91 | — | 83 | 1 | Adds 339-422 Poison Damage to Attacks over 2 Seconds |
| of Anthrax | 1 | 91 | — | 83 | 1 | Adds 272-353 Poison Damage to Attacks over 2 Seconds |

### Group 14

> 标题补充：54 档 · 48 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Any Shield Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Auric Shields Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Body Armor Suffixes` / `Bow Quiver Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Cloak Suffixes` / `Club Suffixes` / `Crossbow Quiver Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Grimoire Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Jewel Prefixes` / `Jewel Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shield Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Worth | 1 | 1 | 24 | 3 | 14 | +(1 to 2) to Minimum Damage to Attacks |
| Cinnabar | 1 | 1 | 45 | 1 | 12 | +(10 to 20)% Enhanced Damage |
| of Ire | 1 | 4 | 70 | 3 | 10 | +(1 to 6) to Maximum Damage to Attacks |
| of Joyfulness | 1 | 4 | 70 | 3 | 10 | +(1 to 5) to Minimum Damage to Attacks |
| Vile | 1 | 6 | 40 | 5 | 2 | +0.125% Enhanced Maximum Damage (Based on Character Level) |
| Scarlet | 1 | 8 | 40 | 6 | 10 | +(1 to 10) to Minimum Damage to Attacks |
| of Sentence | 1 | 12 | 36 | 10 | 2 | -(1 to 3)% to Enemy Cold Resist |
| of Sentence | 1 | 12 | 36 | 10 | 2 | -(1 to 3)% to Enemy Lightning Resist |
| of Sentence | 1 | 12 | 36 | 10 | 2 | -(1 to 3)% to Enemy Fire Resist |
| of Measure | 1 | 12 | 48 | 15 | 14 | +(3 to 5) to Minimum Damage to Attacks |

#### Group 14（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Sentence | 1 | 12 | 36 | 10 | 2 | -(1 to 3)% to Enemy Poison Resist |
| Carbuncle | 1 | 12 | 80 | 9 | 10 | +(1 to 10) to Maximum Damage to Attacks |
| Rusty | 1 | 13 | 66 | 9 | 12 | +(21 to 35)% Enhanced Damage |
| of Sentence | 1 | 24 | 48 | 20 | 2 | -(4 to 6)% to Enemy Lightning Resist |
| of Sentence | 1 | 24 | 48 | 20 | 2 | -(4 to 6)% to Enemy Cold Resist |
| of Sentence | 1 | 24 | 48 | 20 | 2 | -(4 to 6)% to Enemy Fire Resist |
| of Sentence | 1 | 24 | 48 | 20 | 2 | -(4 to 6)% to Enemy Poison Resist |
| of Excellence | 1 | 24 | 60 | 27 | 14 | +(6 to 10) to Minimum Damage to Attacks |
| Vile | 1 | 25 | 65 | 10 | 2 | +0.25% Enhanced Maximum Damage (Based on Character Level) |
| of Wrath | 1 | 35 | — | 21 | 10 | +(7 to 20) to Maximum Damage to Attacks |

#### Group 14（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Carmine | 1 | 35 | — | 27 | 10 | +(11 to 20) to Maximum Damage to Attacks |
| of Bliss | 1 | 35 | — | 8 | 10 | +(6 to 15) to Minimum Damage to Attacks |
| of Sentence | 1 | 36 | 60 | 30 | 2 | -(7 to 10)% to Enemy Fire Resist |
| of Sentence | 1 | 36 | 60 | 30 | 2 | -(7 to 10)% to Enemy Poison Resist |
| of Sentence | 1 | 36 | 60 | 30 | 2 | -(7 to 10)% to Enemy Lightning Resist |
| of Sentence | 1 | 36 | 60 | 30 | 2 | -(7 to 10)% to Enemy Cold Resist |
| Crimson | 1 | 38 | — | 30 | 10 | +(11 to 20) to Minimum Damage to Attacks |
| Vile | 1 | 40 | — | 25 | 2 | +0.5% Enhanced Maximum Damage (Based on Character Level) |
| Realgar | 1 | 45 | — | 37 | 10 | +(36 to 50)% Enhanced Damage |
| of Sentence | 1 | 48 | — | 40 | 2 | -(11 to 15)% to Enemy Fire Resist |

#### Group 14（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Sentence | 1 | 48 | — | 40 | 2 | -(11 to 15)% to Enemy Poison Resist |
| of Sentence | 1 | 48 | — | 40 | 2 | -(11 to 15)% to Enemy Cold Resist |
| of Performance | 1 | 48 | 76 | 39 | 14 | +(11 to 15) to Minimum Damage to Attacks |
| of Sentence | 1 | 48 | — | 40 | 2 | -(11 to 15)% to Enemy Lightning Resist |
| Vermillion | 1 | 58 | — | 45 | 10 | +(21 to 35) to Maximum Damage to Attacks |
| of Sentence | 1 | 60 | — | 50 | 2 | -(16 to 20)% to Enemy Poison Resist |
| of Sentence | 1 | 60 | — | 50 | 2 | -(16 to 20)% to Enemy Cold Resist |
| of Sentence | 1 | 60 | — | 50 | 2 | -(16 to 20)% to Enemy Lightning Resist |
| of Transcendence | 1 | 60 | — | 51 | 14 | +(16 to 25) to Minimum Damage to Attacks |
| of Sentence | 1 | 60 | — | 50 | 2 | -(16 to 20)% to Enemy Fire Resist |

#### Group 14（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Vile | 1 | 65 | — | 41 | 1 | +0.75% Enhanced Maximum Damage (Based on Character Level) |
| Ruby | 1 | 66 | — | 58 | 5 | +(51 to 80)% Enhanced Damage |
| of Carnage |  | 70 | — | 50 | 10 | +(36 to 50) to Maximum Damage to Attacks |
| of Carnage | 1 | 70 | — | 55 | 5 | +(21 to 35) to Maximum Damage to Attacks |
| of Bliss |  | 70 | — | 50 | 10 | +(26 to 35) to Minimum Damage to Attacks |
| of Bliss | 1 | 70 | — | 55 | 5 | +(16 to 25) to Minimum Damage to Attacks |
| Vile |  | 72 | — | 59 | 1 | +1% Enhanced Maximum Damage (Based on Character Level) |
| of Steel | 1 | 76 | — | 61 | 14 | +(26 to 35) to Minimum Damage to Attacks |
| of Sentence | 1 | 80 | — | 65 | 1 | -(21 to 30)% to Enemy Poison Resist |
| of Sentence | 1 | 80 | — | 65 | 1 | -(21 to 30)% to Enemy Cold Resist |

#### Group 14（表6）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Sentence | 1 | 80 | — | 65 | 1 | -(21 to 30)% to Enemy Fire Resist |
| of Sentence | 1 | 80 | — | 65 | 1 | -(21 to 30)% to Enemy Lightning Resist |
| of the Warrior | 1 | 85 | — | 65 | 7 | +(36 to 50) to Minimum Damage to Attacks |
| Vermillion |  | 92 | — | 65 | 10 | +(36 to 50) to Maximum Damage to Attacks |

### Group 15

> 标题补充：39 档 · 50 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Any Shield Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Auric Shields Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Quiver Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Quiver Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Helm Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Large Charm Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Pelt Suffixes` / `Polearm Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Scepter Suffixes` / `Shield Suffixes` / `Shuriken Suffixes` / `Small Charm Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Spirit Crown Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Craftsmanship | 1 | 1 | 24 | 1 | 18 | +(1 to 2) to Maximum Damage to Attacks |
| of Craftsmanship | 1 | 3 | 25 | 2 | 2 | +(1 to 3) to Maximum Damage to Attacks |
| of Quality | 1 | 5 | 32 | 5 | 18 | +(3 to 4) to Maximum Damage to Attacks |
| of Maiming | 1 | 8 | 40 | 8 | 18 | +(5 to 7) to Maximum Damage to Attacks |
| of Craftsmanship | 1 | 10 | 30 | 7 | 2 | +(1 to 2) to Maximum Damage to Attacks |
| of Energy | 1 | 12 | 36 | 10 | 4 | +(1 to 3)% Bonus to Energy |
| of Dexterity | 1 | 12 | 36 | 10 | 4 | +(1 to 2)% Bonus to Dexterity |
| of Strength | 1 | 12 | 36 | 10 | 4 | +(1 to 2)% Bonus to Strength |
| of Slaying | 1 | 14 | 48 | 14 | 18 | +(8 to 12) to Maximum Damage to Attacks |
| of Gore | 1 | 22 | 56 | 22 | 18 | +(13 to 20) to Maximum Damage to Attacks |

#### Group 15（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Craftsmanship | 1 | 23 | 38 | 17 | 2 | +1 to Maximum Damage to Attacks |
| of Dexterity | 1 | 24 | 48 | 20 | 4 | +(3 to 4)% Bonus to Dexterity |
| of Energy | 1 | 24 | 48 | 20 | 4 | +(4 to 6)% Bonus to Energy |
| of Strength | 1 | 24 | 48 | 20 | 4 | +(3 to 4)% Bonus to Strength |
| of Quality | 1 | 25 | 47 | 18 | 2 | +(4 to 6) to Maximum Damage to Attacks |
| of Carnage | 1 | 30 | — | 30 | 18 | +(21 to 30) to Maximum Damage to Attacks |
| of Quality | 1 | 30 | 50 | 22 | 2 | +(3 to 4) to Maximum Damage to Attacks |
| of Strength | 1 | 36 | 60 | 30 | 4 | +(5 to 6)% Bonus to Strength |
| of Energy | 1 | 36 | 60 | 30 | 4 | +(7 to 10)% Bonus to Energy |
| of Dexterity | 1 | 36 | 60 | 30 | 4 | +(5 to 6)% Bonus to Dexterity |

#### Group 15（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Quality | 1 | 38 | 53 | 30 | 2 | +(2 to 3) to Maximum Damage to Attacks |
| of Slaughter | 1 | 38 | — | 38 | 18 | +(31 to 40) to Maximum Damage to Attacks |
| of Butchery | 1 | 46 | — | 46 | 18 | +(41 to 55) to Maximum Damage to Attacks |
| of Maiming | 1 | 47 | — | 39 | 1 | +(7 to 10) to Maximum Damage to Attacks |
| of Maiming |  | 47 | — | 39 | 1 | +(11 to 20) to Maximum Damage to Attacks |
| of Strength | 1 | 48 | — | 40 | 4 | +(7 to 10)% Bonus to Strength |
| of Energy | 1 | 48 | — | 40 | 4 | +(10 to 13)% Bonus to Energy |
| of Dexterity | 1 | 48 | — | 40 | 4 | +(7 to 10)% Bonus to Dexterity |
| of Maiming |  | 50 | — | 42 | 1 | +(8 to 14) to Maximum Damage to Attacks |
| of Maiming | 1 | 50 | — | 42 | 1 | +(5 to 6) to Maximum Damage to Attacks |

#### Group 15（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Maiming |  | 53 | — | 45 | 1 | +(4 to 7) to Maximum Damage to Attacks |
| of Maiming | 1 | 53 | — | 45 | 1 | +(3 to 4) to Maximum Damage to Attacks |
| of Evisceration | 1 | 54 | — | 54 | 18 | +(56 to 80) to Maximum Damage to Attacks |
| of Energy | 1 | 60 | — | 50 | 4 | +(14 to 20)% Bonus to Energy |
| of Strength | 1 | 60 | — | 50 | 4 | +(10 to 13)% Bonus to Strength |
| of Dexterity | 1 | 60 | — | 50 | 4 | +(10 to 13)% Bonus to Dexterity |
| of Dexterity | 1 | 80 | — | 65 | 2 | +(14 to 16)% Bonus to Dexterity |
| of Strength | 1 | 80 | — | 65 | 2 | +(14 to 16)% Bonus to Strength |
| of Energy | 1 | 80 | — | 65 | 2 | +(20 to 33)% Bonus to Energy |

### Group 16

> 标题补充：7 档 · 19 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Remedy | 1 | 7 | 25 | 5 | 18 | Poison Length Reduced by +25% |
| of Envy | 1 | 16 | 58 | 12 | 8 | +307 to Minimum Poison Damage to Attacks<br>+614 to Maximum Poison Damage to Attacks |
| of Amelioration | 1 | 18 | — | 13 | 18 | Poison Length Reduced by +50% |
| of Defiance | 1 | 25 | — | 18 | 18 | Poison Length Reduced by +75% |
| of Blight | 1 | 35 | 85 | 31 | 8 | +563 to Minimum Poison Damage to Attacks<br>+1280 to Maximum Poison Damage to Attacks |
| of Venom | 1 | 58 | — | 45 | 8 | +2048 to Minimum Poison Damage to Attacks<br>+4096 to Maximum Poison Damage to Attacks |
| of Pestilence | 1 | 85 | — | 54 | 4 | +3840 to Minimum Poison Damage to Attacks<br>+6144 to Maximum Poison Damage to Attacks |

### Group 17

> 标题补充：6 档 · 19 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Daring | 1 | 9 | — | 6 | 10 | +(1 to 8) to Dexterity |
| of Soul Shiver | 1 | 10 | 85 | 7 | 20 | Half Freeze Duration |
| of Daring | 1 | 24 | — | 18 | 10 | +(9 to 16) to Dexterity |
| of Daring | 1 | 50 | — | 33 | 10 | +(17 to 24) to Dexterity |
| of Daring | 1 | 80 | — | 55 | 5 | +(25 to 40) to Dexterity |
| of the Snowman | 1 | 85 | — | 65 | 5 | Cannot Be Frozen |

### Group 18

> 标题补充：17 档 · 22 个部位 · Armor + Other

适用部位：`Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Crossbow Quiver Suffixes` / `Gloves Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Small Charm Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Balance | 1 | 1 | — | 1 | 2 | +(10 to 15)% Faster Hit Recovery |
| of Balance | 1 | 5 | 20 | 3 | 20 | +10% Faster Hit Recovery |
| of Balance | 1 | 7 | — | 4 | 2 | +(7 to 10)% Faster Hit Recovery |
| of Equilibrium | 1 | 9 | 35 | 6 | 20 | +20% Faster Hit Recovery |
| of Balance | 1 | 10 | — | 7 | 2 | +(3 to 5)% Faster Hit Recovery |
| of Stability | 1 | 18 | — | 13 | 20 | +30% Faster Hit Recovery |
| of Balance | 1 | 30 | — | 23 | 1 | +(15 to 20)% Faster Hit Recovery |
| of Balance | 1 | 34 | — | 27 | 1 | +(10 to 15)% Faster Hit Recovery |
| of Steadiness | 1 | 35 | — | 34 | 20 | +40% Faster Hit Recovery |
| of All Attributes | 1 | 36 | 60 | 30 | 2 | +(1 to 2)% Bonus to All Attributes |

#### Group 18（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Balance | 1 | 37 | — | 30 | 1 | +(5 to 10)% Faster Hit Recovery |
| of Truth | 1 | 44 | — | 36 | 10 | +15% Faster Hit Recovery |
| of All Attributes | 1 | 48 | 80 | 40 | 2 | +(3 to 4)% Bonus to All Attributes |
| of All Attributes | 1 | 60 | — | 50 | 2 | +(5 to 6)% Bonus to All Attributes |
| of Tranquility | 1 | 60 | — | 55 | 10 | +50% Faster Hit Recovery |
| of Truth | 1 | 65 | — | 49 | 10 | +30% Faster Hit Recovery |
| of All Attributes | 1 | 80 | — | 65 | 1 | +(7 to 10)% Bonus to All Attributes |

### Group 19

> 标题补充：16 档 · 8 个部位 · Armor + Other

适用部位：`Boots Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Crossbow Quiver Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Pacing | 1 | 2 | 25 | 1 | 20 | +10% Faster Run/Walk |
| of Regeneration | 1 | 12 | 36 | 10 | 4 | Replenish Life +(20 to 50) |
| of Haste | 1 | 22 | 40 | 16 | 20 | +20% Faster Run/Walk |
| of Regeneration | 1 | 24 | 48 | 20 | 4 | Replenish Life +(51 to 100) |
| of Inertia | 1 | 25 | — | 21 | 3 | +(12 to 16)% Faster Run/Walk |
| of Inertia | 1 | 30 | — | 24 | 3 | +(8 to 12)% Faster Run/Walk |
| of Inertia | 1 | 35 | — | 27 | 3 | +(4 to 8)% Faster Run/Walk |
| of Regeneration | 1 | 36 | 60 | 30 | 4 | Replenish Life +(101 to 250) |
| of Speed | 1 | 37 | — | 29 | 20 | +30% Faster Run/Walk |
| of Honor | 1 | 47 | — | 35 | 10 | Replenish Life +(100 to 250) |

#### Group 19（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Regeneration | 1 | 48 | 80 | 40 | 4 | Replenish Life +(251 to 400) |
| of Acceleration |  | 51 | — | 43 | 20 | +40% Faster Run/Walk |
| of Regeneration | 1 | 60 | — | 50 | 4 | Replenish Life +(401 to 700) |
| of Traveling |  | 65 | — | 57 | 20 | +40% Faster Run/Walk<br>+(100 to 200) Maximum Stamina |
| of Regeneration | 1 | 80 | — | 65 | 2 | Replenish Life +(701 to 1000) |
| of Honor | 1 | 80 | — | 50 | 5 | Replenish Life +(251 to 500) |

### Group 20

> 标题补充：11 档 · 23 个部位 · Armor + Other + Weapons

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Crossbow Quiver Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Health | 1 | 12 | 36 | 10 | 4 | Damage Reduced by (1 to 2) |
| of Regeneration | 1 | 15 | 40 | 7 | 20 | Replenish Life +(25 to 75) |
| of Protection | 1 | 24 | 48 | 20 | 4 | Damage Reduced by (3 to 4) |
| of Regrowth | 1 | 25 | 59 | 12 | 20 | Replenish Life +(76 to 150) |
| of Absorption | 1 | 36 | 60 | 30 | 4 | Damage Reduced by (5 to 7) |
| of Revivification | 1 | 40 | 80 | 30 | 20 | Replenish Life +(151 to 250) |
| of Life | 1 | 48 | 80 | 40 | 4 | Damage Reduced by (8 to 12) |
| of Vitality | 1 | 59 | — | 45 | 20 | Replenish Life +(251 to 500) |
| of Anima | 1 | 60 | — | 50 | 4 | Damage Reduced by (13 to 20) |
| of Life Everlasting | 1 | 80 | — | 65 | 2 | Damage Reduced by (21 to 25) |

#### Group 20（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Immortality | 1 | 80 | — | 61 | 10 | Replenish Life +(501 to 1000) |

### Group 21

> 标题补充：20 档 · 6 个部位 · Other

适用部位：`Bow Quiver Suffixes` / `Crossbow Quiver Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Greed | 1 | 1 | 32 | 1 | 2 | +(7 to 10)% Extra Gold from Monsters |
| of Avarice | 1 | 1 | — | 1 | 10 | +(10 to 30)% Extra Gold from Monsters |
| of Greed | 1 | 1 | 34 | 1 | 2 | +(3 to 5)% Extra Gold from Monsters |
| of Greed | 1 | 1 | 31 | 1 | 2 | +(10 to 15)% Extra Gold from Monsters |
| of Warding | 1 | 12 | 36 | 10 | 4 | Magic Damage Reduced by (1 to 2) |
| of the Sentinel | 1 | 24 | 48 | 20 | 4 | Magic Damage Reduced by (3 to 4) |
| of Greed | 1 | 31 | 70 | 24 | 2 | +(16 to 30)% Extra Gold from Monsters |
| of Greed | 1 | 32 | 73 | 27 | 2 | +(11 to 20)% Extra Gold from Monsters |
| of Greed | 1 | 34 | 76 | 30 | 2 | +(5 to 10)% Extra Gold from Monsters |
| of Guarding | 1 | 36 | 60 | 30 | 4 | Magic Damage Reduced by (5 to 7) |

#### Group 21（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Avarice | 1 | 45 | — | 35 | 10 | +(31 to 65)% Extra Gold from Monsters |
| of Negation | 1 | 48 | 80 | 40 | 4 | Magic Damage Reduced by (8 to 12) |
| of Nullifying | 1 | 60 | — | 50 | 4 | Magic Damage Reduced by (13 to 20) |
| of Greed |  | 70 | — | 47 | 1 | +(46 to 100)% Extra Gold from Monsters |
| of Greed | 1 | 70 | — | 47 | 1 | +(31 to 45)% Extra Gold from Monsters |
| of Greed |  | 73 | — | 50 | 1 | +(31 to 70)% Extra Gold from Monsters |
| of Greed | 1 | 73 | — | 50 | 1 | +(21 to 30)% Extra Gold from Monsters |
| of Greed |  | 76 | — | 53 | 2 | +(16 to 35)% Extra Gold from Monsters |
| of Greed | 1 | 76 | — | 53 | 2 | +(11 to 15)% Extra Gold from Monsters |
| of the Anti Mage | 1 | 80 | — | 65 | 2 | Magic Damage Reduced by (21 to 25) |

### Group 22

> 标题补充：21 档 · 11 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Boots Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Crossbow Quiver Suffixes` / `Gloves Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Ring Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Fortune | 1 | 1 | 34 | 1 | 2 | +(3 to 5)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 1 | 31 | 1 | 2 | +(10 to 15)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 1 | 32 | 1 | 2 | +(7 to 10)% Better Chance of Getting Magic Items |
| of Greed | 1 | 15 | 25 | 12 | 20 | +(10 to 20)% Extra Gold from Monsters |
| of Prosperity | 1 | 26 | — | 19 | 10 | +(8 to 24)% Better Chance of Getting Magic Items |
| of Greed | 1 | 27 | — | 24 | 20 | +(21 to 40)% Extra Gold from Monsters |
| of Fortune | 1 | 31 | 70 | 24 | 2 | +(16 to 25)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 32 | 73 | 27 | 2 | +(11 to 17)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 34 | 76 | 30 | 2 | +(6 to 8)% Better Chance of Getting Magic Items |
| of Greed | 1 | 35 | — | 32 | 10 | +(61 to 150)% Extra Gold from Monsters |

#### Group 22（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Greed | 1 | 35 | — | 32 | 20 | +(41 to 60)% Extra Gold from Monsters |
| of the Leech | 1 | 48 | 80 | 40 | 2 | +(2 to 4)% Physical Damage Leeched as Life |
| of Prosperity | 1 | 50 | — | 37 | 10 | +(25 to 50)% Better Chance of Getting Magic Items |
| of the Locust | 1 | 60 | — | 50 | 2 | +(5 to 7)% Physical Damage Leeched as Life |
| of Fortune | 1 | 70 | — | 47 | 2 | +(26 to 40)% Better Chance of Getting Magic Items |
| of Fortune |  | 70 | — | 47 | 2 | +(41 to 70)% Better Chance of Getting Magic Items |
| of Fortune |  | 73 | — | 50 | 2 | +(30 to 50)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 73 | — | 50 | 2 | +(18 to 29)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 76 | — | 53 | 2 | +(9 to 14)% Better Chance of Getting Magic Items |
| of Fortune |  | 76 | — | 53 | 2 | +(15 to 25)% Better Chance of Getting Magic Items |

#### Group 22（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Lamprey | 1 | 80 | — | 65 | 1 | +(8 to 10)% Physical Damage Leeched as Life |

### Group 23

> 标题补充：14 档 · 8 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Boots Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Crossbow Quiver Suffixes` / `Gloves Suffixes` / `Jewel Suffixes` / `Ring Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Knowledge | 1 | 9 | — | 6 | 10 | +(1 to 8) to Energy |
| of Fortune | 1 | 15 | 25 | 12 | 20 | +(7 to 15)% Better Chance of Getting Magic Items |
| of Knowledge | 1 | 24 | — | 18 | 10 | +(9 to 16) to Energy |
| of Fortune | 1 | 27 | — | 24 | 20 | +(16 to 30)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 35 | — | 32 | 10 | +(46 to 100)% Better Chance of Getting Magic Items |
| of Fortune | 1 | 35 | — | 32 | 20 | +(31 to 45)% Better Chance of Getting Magic Items |
| of the Bat | 1 | 48 | 80 | 40 | 2 | +(2 to 4)% Physical Damage Leeched as Mana |
| of Knowledge | 1 | 50 | — | 33 | 10 | +(17 to 24) to Energy |
| of Riches | 1 | 50 | 80 | 48 | 20 | +(21 to 40)% Extra Gold from Monsters<br>+(16 to 30)% Better Chance of Getting Magic Items |
| of the Wraith | 1 | 60 | — | 50 | 2 | +(5 to 7)% Physical Damage Leeched as Mana |

#### Group 23（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Riches | 1 | 65 | — | 58 | 20 | +(41 to 80)% Extra Gold from Monsters<br>+(31 to 50)% Better Chance of Getting Magic Items |
| of the Vampire | 1 | 80 | — | 65 | 1 | +(8 to 10)% Physical Damage Leeched as Mana |
| of Riches | 1 | 80 | — | 63 | 10 | +(81 to 150)% Extra Gold from Monsters<br>+(51 to 100)% Better Chance of Getting Magic Items |
| of Knowledge | 1 | 80 | — | 55 | 5 | +(25 to 40) to Energy |

### Group 24

> 标题补充：33 档 · 54 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Any Shield Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Auric Shields Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Body Armor Suffixes` / `Bow Quiver Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Cloak Suffixes` / `Club Suffixes` / `Crossbow Quiver Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Helm Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Large Charm Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Paladin Sword Suffixes` / `Pelt Suffixes` / `Polearm Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shield Suffixes` / `Shuriken Suffixes` / `Small Charm Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Life | 1 | 1 | 25 | 1 | 5 | +(2 to 7) to Life |
| of Life | 1 | 1 | 30 | 1 | 4 | +(3 to 10) to Life |
| of Life | 1 | 1 | 32 | 1 | 6 | +(1 to 4) to Life |
| of Life | 1 | 10 | 40 | 5 | 4 | +(9 to 15) to Life |
| of Life | 1 | 12 | — | 9 | 6 | +(5 to 10) to Life |
| of Life | 1 | 15 | 40 | 6 | 5 | +(8 to 10) to Life |
| of Ease | 1 | 15 | 50 | 11 | 18 | Requirements -25% |
| of Life | 1 | 20 | 50 | 9 | 4 | +(14 to 20) to Life |
| of Life | 1 | 25 | 55 | 12 | 5 | +(11 to 14) to Life |
| of Substinence | 1 | 30 | 60 | 14 | 4 | +(21 to 25) to Life |

#### Group 24（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Substinence | 1 | 32 | — | 24 | 3 | +(11 to 16) to Life |
| of the Sky | 1 | 36 | 60 | 30 | 2 | +(5 to 10) to All Attributes |
| of Substinence | 1 | 40 | — | 21 | 5 | +(15 to 18) to Life |
| of Substinence | 1 | 40 | 70 | 21 | 4 | +(26 to 30) to Life |
| of the Stars | 1 | 48 | 80 | 40 | 2 | +(11 to 15) to All Attributes |
| of Vita |  | 48 | — | 40 | 6 | +(17 to 20) to Life |
| of the Genius | 1 | 50 | — | 41 | 4 | +(3 to 10)% Bonus to Energy<br>+(20 to 40) to Energy<br>Requirements +25% |
| of the Cheetah | 1 | 50 | — | 41 | 4 | +(10 to 25) to Maximum Damage to Attacks<br>+(3 to 10)% Bonus to Dexterity<br>Requirements +50% |
| of Weight | 1 | 50 | — | 41 | 4 | +(10 to 25) to Maximum Damage to Attacks<br>+(3 to 10)% Bonus to Strength<br>Requirements +50% |
| of Simplicity | 1 | 50 | 80 | 18 | 18 | Requirements -50% |

#### Group 24（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Substinence | 1 | 50 | — | 32 | 4 | +(31 to 35) to Life |
| of Substinence | 1 | 55 | — | 37 | 5 | +(19 to 26) to Life |
| of Vita | 1 | 60 | — | 43 | 4 | +(36 to 40) to Life |
| of the Heavens | 1 | 60 | — | 50 | 2 | +(16 to 25) to All Attributes |
| of Vita | 1 | 70 | — | 55 | 3 | +(27 to 33) to Life |
| of Vita |  | 70 | — | 41 | 5 | +(34 to 40) to Life |
| of Vita | 1 | 70 | — | 55 | 2 | +(41 to 50) to Life |
| of Vita |  | 70 | — | 55 | 4 | +(51 to 60) to Life |
| of Alleviation | 1 | 80 | — | 25 | 18 | Requirements -75% |
| of Infinity | 1 | 80 | — | 65 | 1 | +(6 to 20)% Bonus to Energy<br>+(41 to 80) to Energy<br>Requirements +50% |

#### Group 24（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Ancients | 1 | 80 | — | 65 | 1 | +(26 to 40) to Maximum Damage to Attacks<br>+(6 to 20)% Bonus to Strength<br>Requirements +100% |
| of the Elves | 1 | 80 | — | 65 | 1 | +(26 to 40) to Maximum Damage to Attacks<br>+(6 to 20)% Bonus to Dexterity<br>Requirements +100% |
| of the Zodiac | 1 | 80 | — | 65 | 1 | +(26 to 35) to All Attributes |

### Group 25

> 标题补充：6 档 · 37 个部位 · Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Quiver Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Quiver Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Bear | 1 | 8 | — | 6 | 18 | Knockback |
| of Readiness | 1 | 36 | 60 | 30 | 2 | +10% Increased Attack Speed |
| of Alacrity | 1 | 48 | 80 | 40 | 2 | +15% Increased Attack Speed |
| of Swiftness | 1 | 60 | — | 50 | 2 | +20% Increased Attack Speed |
| of Burst of Speed | 1 | 80 | — | 65 | 1 | +30% Increased Attack Speed |
| of the Bear | 1 | 85 | — | 63 | 2 | Knockback |

### Group 26

> 标题补充：13 档 · 21 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Quiver Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Crossbow Quiver Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Spirit | 1 | 1 | 70 | 1 | 16 | +(10 to 20) to Life |
| of Light | 1 | 6 | 15 | 4 | 14 | +0.25 to Attack Rating (Based on Character Level)<br>+1 to Light Radius |
| of Radiance | 1 | 15 | 17 | 11 | 14 | +0.75 to Attack Rating (Based on Character Level)<br>+3 to Light Radius |
| of the Sun | 1 | 17 | 25 | 12 | 14 | +1.25 to Attack Rating (Based on Character Level)<br>+5 to Light Radius |
| of Spirit | 1 | 35 | — | 21 | 16 | +(21 to 35) to Life |
| of Readiness | 1 | 36 | 60 | 30 | 2 | +5% Faster Run/Walk |
| of Spirit |  | 45 | — | 37 | 10 | +(51 to 70) to Life |
| of the Sun | 1 | 45 | — | 38 | 10 | +(10 to 15) to Light Radius |
| of Alacrity | 1 | 48 | 80 | 40 | 2 | +10% Faster Run/Walk |
| of Swiftness | 1 | 60 | — | 50 | 2 | +15% Faster Run/Walk |

#### Group 26（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Spirit | 1 | 70 | — | 51 | 8 | +(36 to 50) to Life |
| of the Sun | 1 | 75 | — | 60 | 5 | +(16 to 25) to Light Radius |
| of Burst of Speed | 1 | 80 | — | 65 | 1 | +20% Faster Run/Walk |

### Group 27

> 标题补充：10 档 · 20 个部位 · Armor + Other + Weapons

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Jackal | 1 | 1 | 25 | 1 | 24 | +(1 to 5) to Life |
| of the Fox | 1 | 7 | 30 | 5 | 24 | +(6 to 10) to Life |
| of the Wolf | 1 | 15 | 40 | 11 | 24 | +(11 to 20) to Life |
| of the Tiger | 1 | 20 | 50 | 15 | 24 | +(21 to 30) to Life |
| of the Mammoth | 1 | 25 | 65 | 18 | 24 | +(31 to 40) to Life |
| of the Colossus | 1 | 30 | 85 | 22 | 24 | +(41 to 60) to Life |
| of the Squid | 1 | 40 | — | 30 | 24 | +(61 to 80) to Life |
| of the Whale | 1 | 50 | — | 37 | 24 | +(81 to 100) to Life |
| of the Whale | 1 | 65 | — | 55 | 12 | +(101 to 150) to Life |
| of the Whale | 1 | 85 | — | 63 | 6 | +(151 to 250) to Life |

### Group 28

> 标题补充：6 档 · 40 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Ring Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Leech | 1 | 10 | 80 | 5 | 22 | +(4 to 6)% Physical Damage Leeched as Mana<br>+(4 to 6)% Physical Damage Leeched as Life |
| of the Locust | 1 | 50 | — | 15 | 22 | +(7 to 9)% Physical Damage Leeched as Mana<br>+(7 to 9)% Physical Damage Leeched as Life |
| of the Bat | 1 | 72 | — | 50 | 8 | +1 Mana on Striking<br>+2 Life on Striking |
| of the Lamprey | 1 | 80 | — | 43 | 11 | +(10 to 20)% Physical Damage Leeched as Mana<br>+(10 to 20)% Physical Damage Leeched as Life |
| of the Wraith | 1 | 84 | — | 55 | 4 | +(2 to 3) Mana on Striking<br>+(3 to 5) Life on Striking |
| of the Vampire | 1 | 96 | — | 60 | 2 | +(4 to 5) Mana on Striking<br>+(6 to 8) Life on Striking |

### Group 30

> 标题补充：20 档 · 53 个部位 · Armor + Other + Weapons

适用部位：`Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Any Shield Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Auric Shields Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Belt Suffixes` / `Blunt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Cloak Suffixes` / `Club Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Helm Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Large Charm Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Pelt Suffixes` / `Polearm Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shield Suffixes` / `Shuriken Suffixes` / `Small Charm Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Strength | 1 | 1 | 14 | 1 | 4 | +(2 to 6) to Strength |
| of Strength | 1 | 1 | 14 | 1 | 5 | +(1 to 3) to Strength |
| of Strength | 1 | 1 | 10 | 1 | 18 | +(1 to 3) to Strength |
| of Strength | 1 | 1 | 14 | 1 | 3 | +(3 to 10) to Strength |
| of Might | 1 | 10 | 26 | 8 | 18 | +(4 to 6) to Strength |
| of Strength | 1 | 14 | 50 | 10 | 3 | +(11 to 15) to Strength |
| of Strength | 1 | 14 | 50 | 10 | 4 | +(7 to 10) to Strength |
| of Strength | 1 | 14 | 50 | 10 | 5 | +(4 to 5) to Strength |
| of the Ox | 1 | 26 | 42 | 19 | 18 | +(7 to 10) to Strength |
| of Strength | 1 | 35 | — | 20 | 3 | +(16 to 20) to Strength |

#### Group 30（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Strength | 1 | 35 | — | 20 | 5 | +(6 to 7) to Strength |
| of Strength | 1 | 35 | — | 20 | 4 | +(11 to 13) to Strength |
| of the Giant | 1 | 42 | 58 | 34 | 18 | +(11 to 15) to Strength |
| of Strength | 1 | 50 | — | 35 | 3 | +(8 to 10) to Strength |
| of Strength | 1 | 50 | — | 35 | 2 | +(14 to 20) to Strength |
| of Strength | 1 | 50 | — | 35 | 2 | +(21 to 30) to Strength |
| of the Titan | 1 | 58 | 71 | 50 | 18 | +(16 to 20) to Strength |
| of Atlus | 1 | 71 | — | 63 | 18 | +(21 to 30) to Strength |
| of Atlus | 1 | 80 | — | 63 | 18 | +(21 to 30) to Strength<br>+(6 to 13)% Bonus to Strength |
| of Atlus | 1 | 85 | — | 63 | 9 | +(21 to 30) to Strength<br>+(14 to 20)% Bonus to Strength |

### Group 31

> 标题补充：26 档 · 27 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Crossbow Suffixes` / `Gloves Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Small Charm Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Dexterity | 1 | 1 | 10 | 1 | 18 | +(1 to 3) to Dexterity |
| of Dexterity | 1 | 1 | 14 | 1 | 3 | +(3 to 10) to Dexterity |
| of Dexterity | 1 | 1 | 14 | 1 | 4 | +(2 to 6) to Dexterity |
| of Dexterity | 1 | 1 | 14 | 1 | 5 | +(1 to 3) to Dexterity |
| of Virility | 1 | 9 | — | 6 | 10 | +(1 to 8) to Strength |
| of Skill | 1 | 10 | 26 | 8 | 18 | +(4 to 6) to Dexterity |
| of Dexterity | 1 | 14 | 50 | 10 | 4 | +(7 to 10) to Dexterity |
| of Dexterity | 1 | 14 | 50 | 10 | 5 | +(4 to 5) to Dexterity |
| of Dexterity | 1 | 14 | 50 | 10 | 3 | +(11 to 15) to Dexterity |
| of Virility | 1 | 24 | — | 18 | 10 | +(9 to 16) to Strength |

#### Group 31（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Accuracy | 1 | 26 | 42 | 19 | 18 | +(7 to 10) to Dexterity |
| of Dexterity | 1 | 35 | — | 20 | 3 | +(16 to 20) to Dexterity |
| of Dexterity | 1 | 35 | — | 20 | 4 | +(11 to 13) to Dexterity |
| of Dexterity | 1 | 35 | — | 20 | 5 | +(6 to 7) to Dexterity |
| of Precision | 1 | 42 | 58 | 34 | 18 | +(11 to 15) to Dexterity |
| of Dexterity | 1 | 50 | — | 35 | 3 | +(8 to 10) to Dexterity |
| of Dexterity | 1 | 50 | — | 35 | 2 | +(14 to 20) to Dexterity |
| of Dexterity | 1 | 50 | — | 35 | 2 | +(21 to 30) to Dexterity |
| of Virility | 1 | 50 | — | 33 | 10 | +(17 to 24) to Strength |
| of Perfection | 1 | 58 | 71 | 50 | 18 | +(16 to 20) to Dexterity |

#### Group 31（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Nirvana | 1 | 71 | — | 63 | 18 | +(21 to 30) to Dexterity |
| of Enlightenment | 1 | 80 | — | 63 | 18 | +(21 to 30) to Energy<br>+(6 to 13)% Bonus to Energy |
| of Nirvana | 1 | 80 | — | 63 | 18 | +(21 to 30) to Dexterity<br>+(6 to 13)% Bonus to Dexterity |
| of Virility | 1 | 80 | — | 55 | 5 | +(25 to 40) to Strength |
| of Nirvana | 1 | 85 | — | 63 | 9 | +(21 to 30) to Dexterity<br>+(14 to 20)% Bonus to Dexterity |
| of Enlightenment | 1 | 85 | — | 63 | 9 | +(21 to 30) to Energy<br>+(14 to 20)% Bonus to Energy |

### Group 32

> 标题补充：14 档 · 13 个部位 · Armor + Other + Weapons

适用部位：`Amulet Suffixes` / `Circlet Suffixes` / `Grand Charm Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Small Charm Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Energy | 1 | 1 | 10 | 1 | 18 | +(1 to 3) to Energy |
| of the Werewolf | 1 | 6 | 36 | 5 | 2 | +0.125 to Strength (Based on Character Level) |
| of the Mind | 1 | 10 | 26 | 8 | 18 | +(4 to 6) to Energy |
| of the Werewolf | 1 | 18 | 54 | 15 | 2 | +0.25 to Strength (Based on Character Level) |
| of Brilliance | 1 | 26 | 42 | 19 | 18 | +(7 to 10) to Energy |
| of the Werewolf | 1 | 36 | — | 30 | 2 | +0.375 to Strength (Based on Character Level) |
| of Sorcery | 1 | 42 | 58 | 34 | 18 | +(11 to 15) to Energy |
| of the Werewolf | 1 | 54 | — | 45 | 1 | +0.5 to Strength (Based on Character Level) |
| of Wizardry | 1 | 58 | 71 | 50 | 18 | +(16 to 20) to Energy |
| of Enlightenment | 1 | 71 | — | 63 | 18 | +(21 to 30) to Energy |

#### Group 32（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Werewolf |  | 72 | — | 60 | 2 | +0.625 to Strength (Based on Character Level) |
| of the Hero | 1 | 92 | — | 55 | 1 | +(11 to 15) Cold Absorb<br>+(11 to 15) Lightning Absorb<br>+(11 to 15) Fire Absorb |
| of the Hero | 1 | 92 | — | 55 | 1 | +(7 to 11) Cold Absorb<br>+(7 to 11) Lightning Absorb<br>+(7 to 11) Fire Absorb |
| of the Hero | 1 | 92 | — | 55 | 1 | +(15 to 20) Cold Absorb<br>+(15 to 20) Lightning Absorb<br>+(15 to 20) Fire Absorb |

### Group 33

> 标题补充：25 档 · 20 个部位 · Armor + Other + Weapons

适用部位：`Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Small Charm Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Wererat | 1 | 6 | 36 | 5 | 2 | +0.125 to Dexterity (Based on Character Level) |
| of the Wererat | 1 | 18 | 54 | 15 | 2 | +0.25 to Dexterity (Based on Character Level) |
| of the Rogue | 1 | 25 | 85 | 14 | 2 | +0.375% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Collector | 1 | 25 | 85 | 14 | 2 | +0.375% Extra Gold from Monsters (Based on Character Level) |
| of the Collector | 1 | 35 | 85 | 23 | 2 | +0.25% Extra Gold from Monsters (Based on Character Level) |
| of the Rogue | 1 | 35 | 85 | 23 | 2 | +0.25% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Wererat | 1 | 36 | — | 30 | 2 | +0.375 to Dexterity (Based on Character Level) |
| of Shielding | 1 | 50 | 70 | 35 | 12 | +(1 to 2)% to Maximum Magic Resist<br>+(1 to 2)% to All Maximum Resists<br>All Resists +15 |
| of the Wererat | 1 | 54 | — | 45 | 1 | +0.5 to Dexterity (Based on Character Level) |
| of the Collector | 1 | 55 | — | 29 | 2 | +0.5% Extra Gold from Monsters (Based on Character Level) |

#### Group 33（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Rogue | 1 | 55 | — | 29 | 2 | +0.5% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Collector | 1 | 65 | — | 48 | 2 | +0.25% Extra Gold from Monsters (Based on Character Level) |
| of the Rogue | 1 | 65 | — | 48 | 2 | +0.25% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Rogue | 1 | 65 | — | 46 | 2 | +0.375% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Collector | 1 | 65 | — | 46 | 2 | +0.375% Extra Gold from Monsters (Based on Character Level) |
| of Shielding | 1 | 70 | 90 | 50 | 12 | +(2 to 3)% to Maximum Magic Resist<br>+(2 to 3)% to All Maximum Resists<br>All Resists +20 |
| of the Wererat |  | 72 | — | 60 | 2 | +0.625 to Dexterity (Based on Character Level) |
| of Shielding | 1 | 80 | — | 60 | 6 | +(2 to 4)% to Maximum Magic Resist<br>+(2 to 4)% to All Maximum Resists<br>All Resists +25 |
| of the Rogue | 1 | 85 | — | 48 | 1 | +0.375% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Collector | 1 | 85 | — | 44 | 1 | +0.625% Extra Gold from Monsters (Based on Character Level) |

#### Group 33（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Rogue | 1 | 85 | — | 46 | 1 | +0.5% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Rogue | 1 | 85 | — | 44 | 1 | +0.625% Better Chance of Getting Magic Items (Based on Character Level) |
| of the Collector | 1 | 85 | — | 46 | 1 | +0.5% Extra Gold from Monsters (Based on Character Level) |
| of the Collector | 1 | 85 | — | 48 | 1 | +0.375% Extra Gold from Monsters (Based on Character Level) |
| of Shielding | 1 | 90 | — | 65 | 3 | +(3 to 5)% to Maximum Magic Resist<br>+(3 to 5)% to All Maximum Resists<br>All Resists +35 |

### Group 34

> 标题补充：13 档 · 51 个部位 · Armor + Other + Weapons

适用部位：`Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Any Shield Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Auric Shields Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Belt Suffixes` / `Blunt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Cloak Suffixes` / `Club Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Grand Charm Suffixes` / `Grimoire Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Helm Suffixes` / `Javelin Suffixes` / `Jewel Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Large Charm Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Pelt Suffixes` / `Polearm Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shield Suffixes` / `Small Charm Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Self-Repair | 1 | 3 | 20 | 1 | 18 | Repairs 1 durability in 33 seconds |
| of the Werebear | 1 | 6 | 36 | 5 | 2 | +0.125 to Vitality (Based on Character Level) |
| of the Werebear | 1 | 18 | 54 | 15 | 2 | +0.25 to Vitality (Based on Character Level) |
| of the Valiant | 1 | 19 | — | 14 | 2 | +(4 to 6)% Chance of Crushing Blow |
| of Fast Repair | 1 | 20 | — | 12 | 18 | Repairs 1 durability in 20 seconds |
| of the Valiant | 1 | 24 | — | 18 | 2 | +(3 to 4)% Chance of Crushing Blow |
| of the Valiant | 1 | 35 | — | 27 | 2 | +(2 to 3)% Chance of Crushing Blow |
| of the Werebear | 1 | 36 | — | 30 | 2 | +0.375 to Vitality (Based on Character Level) |
| of the Werebear | 1 | 54 | — | 45 | 1 | +0.5 to Vitality (Based on Character Level) |
| of the Valiant | 1 | 70 | — | 60 | 1 | +(7 to 15)% Chance of Crushing Blow |

#### Group 34（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Werebear |  | 72 | — | 60 | 2 | +0.625 to Vitality (Based on Character Level) |
| of the Valiant | 1 | 75 | — | 60 | 1 | +(5 to 10)% Chance of Crushing Blow |
| of the Valiant | 1 | 86 | — | 60 | 1 | +(4 to 6)% Chance of Crushing Blow |

### Group 35

> 标题补充：13 档 · 11 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Weretiger | 1 | 6 | 36 | 5 | 2 | +0.125 to Energy (Based on Character Level) |
| of the Weretiger | 1 | 18 | 54 | 15 | 2 | +0.25 to Energy (Based on Character Level) |
| of the Wicked | 1 | 19 | — | 14 | 2 | +(4 to 6)% Deadly Strike |
| of the Wicked | 1 | 24 | — | 18 | 2 | +(3 to 4)% Deadly Strike |
| of the Wicked | 1 | 35 | — | 27 | 2 | +(2 to 3)% Deadly Strike |
| of the Weretiger | 1 | 36 | — | 30 | 2 | +0.375 to Energy (Based on Character Level) |
| of the Kraken | 1 | 37 | 90 | 1 | 12 | +0.75 to Life (Based on Character Level) |
| of the Weretiger | 1 | 54 | — | 45 | 1 | +0.5 to Energy (Based on Character Level) |
| of the Wicked | 1 | 70 | — | 60 | 1 | +(7 to 15)% Deadly Strike |
| of the Weretiger |  | 72 | — | 60 | 2 | +0.625 to Energy (Based on Character Level) |

#### Group 35（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Wicked | 1 | 75 | — | 60 | 1 | +(5 to 10)% Deadly Strike |
| of the Wicked | 1 | 86 | — | 60 | 1 | +(4 to 6)% Deadly Strike |
| of the Kraken | 1 | 90 | — | 55 | 2 | +1.5 to Life (Based on Character Level) |

### Group 36

> 标题补充：15 档 · 6 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Circlet Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Angel | 1 | 10 | 30 | 6 | 2 | +0.125 to Life (Based on Character Level) |
| of the Angel | 1 | 15 | 30 | 10 | 2 | +0.125 to Life (Based on Character Level) |
| of the Angel | 1 | 20 | 40 | 13 | 2 | +0.25 to Life (Based on Character Level) |
| of the Angel | 1 | 30 | — | 21 | 2 | +0.25 to Life (Based on Character Level) |
| of the Angel | 1 | 30 | — | 20 | 2 | +0.375 to Life (Based on Character Level) |
| of the Angel | 1 | 32 | — | 22 | 2 | +0.125 to Life (Based on Character Level) |
| of Memory | 1 | 37 | 90 | 1 | 12 | +0.75 to Mana (Based on Character Level) |
| of the Angel | 1 | 40 | — | 27 | 2 | +0.5 to Life (Based on Character Level) |
| of the Angel | 1 | 45 | — | 32 | 2 | +0.375 to Life (Based on Character Level) |
| of the Angel | 1 | 50 | — | 33 | 1 | +0.625 to Life (Based on Character Level) |

#### Group 36（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Angel |  | 60 | — | 43 | 1 | +0.5 to Life (Based on Character Level) |
| of the Angel |  | 60 | — | 40 | 1 | +0.75 to Life (Based on Character Level) |
| of the Angel |  | 64 | — | 46 | 1 | +0.25 to Life (Based on Character Level) |
| of Shielding |  | 70 | — | 50 | 1 | +(1 to 2)% to Maximum Magic Resist<br>+(1 to 2)% to All Maximum Resists<br>All Resists +(15 to 30) |
| of Memory | 1 | 90 | — | 55 | 2 | +1.5 to Mana (Based on Character Level) |

### Group 37

> 标题补充：37 档 · 6 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Circlet Suffixes` / `Grand Charm Suffixes` / `Jewel Suffixes` / `Large Charm Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Lurker | 1 | 1 | 50 | 1 | 2 | Replenish Life +(10 to 50) |
| of the Lurker | 1 | 1 | 50 | 1 | 2 | Replenish Life +(8 to 30) |
| of the Lurker | 1 | 1 | 50 | 1 | 2 | Replenish Life +(5 to 20) |
| of the Elephant | 1 | 37 | 90 | 1 | 12 | +0.375 to Life (Based on Character Level)<br>+0.375 to Mana (Based on Character Level) |
| of the Lurker | 1 | 50 | — | 36 | 2 | Replenish Life +(50 to 100) |
| of the Lurker | 1 | 50 | — | 39 | 2 | Replenish Life +(100 to 150) |
| of the Lurker | 1 | 50 | — | 39 | 2 | Replenish Life +(70 to 120) |
| of Emphasis | 1 | 64 | — | 42 | 4 | +(3 to 5)% to Fire Spell Damage |
| of Emphasis | 1 | 64 | — | 42 | 4 | +(3 to 5)% to Poison Spell Damage |
| of Emphasis | 1 | 64 | — | 42 | 4 | +(3 to 5)% to Lightning Spell Damage |

#### Group 37（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Command | 1 | 64 | — | 42 | 4 | +(2 to 4)% to Summon Damage |
| of Emphasis | 1 | 64 | — | 42 | 4 | +(3 to 5)% to Magic Spell Damage |
| of Emphasis | 1 | 64 | — | 42 | 4 | +(3 to 5)% to Cold Spell Damage |
| of Emphasis | 1 | 64 | — | 42 | 4 | +(3 to 5)% to Physical Spell Damage |
| of Sentence | 1 | 72 | — | 48 | 4 | -(2 to 3)% to Enemy Cold Resist |
| of Sentence | 1 | 72 | — | 48 | 4 | -(1 to 2)% to Enemy Physical Damage Resist |
| of Sentence | 1 | 72 | — | 48 | 4 | -(2 to 3)% to Enemy Poison Resist |
| of Sentence | 1 | 72 | — | 48 | 4 | -(2 to 3)% to Enemy Lightning Resist |
| of Sentence | 1 | 72 | — | 48 | 4 | -(1 to 2)% to Enemy Magic Resist |
| of Sentence | 1 | 72 | — | 48 | 4 | -(2 to 3)% to Enemy Fire Resist |

#### Group 37（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Lurker | 1 | 80 | — | 50 | 1 | Replenish Life +(151 to 250) |
| of Command | 1 | 80 | — | 55 | 2 | +(5 to 8)% to Summon Damage |
| of Emphasis | 1 | 80 | — | 55 | 2 | +(6 to 10)% to Lightning Spell Damage |
| of Emphasis | 1 | 80 | — | 55 | 2 | +(6 to 10)% to Poison Spell Damage |
| of the Lurker | 1 | 80 | — | 42 | 1 | Replenish Life +(101 to 150) |
| of the Lurker | 1 | 80 | — | 50 | 1 | Replenish Life +(121 to 200) |
| of Emphasis | 1 | 80 | — | 55 | 2 | +(6 to 10)% to Physical Spell Damage |
| of Emphasis | 1 | 80 | — | 55 | 2 | +(6 to 10)% to Cold Spell Damage |
| of Emphasis | 1 | 80 | — | 55 | 2 | +(6 to 10)% to Fire Spell Damage |
| of Emphasis | 1 | 80 | — | 55 | 2 | +(6 to 10)% to Magic Spell Damage |

#### Group 37（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Sentence | 1 | 85 | — | 60 | 2 | -(4 to 6)% to Enemy Fire Resist |
| of Sentence | 1 | 85 | — | 60 | 2 | -(4 to 6)% to Enemy Poison Resist |
| of Sentence | 1 | 85 | — | 60 | 2 | -(4 to 6)% to Enemy Lightning Resist |
| of Sentence | 1 | 85 | — | 60 | 2 | -(2 to 3)% to Enemy Physical Damage Resist |
| of Sentence | 1 | 85 | — | 60 | 2 | -(4 to 6)% to Enemy Cold Resist |
| of Sentence | 1 | 85 | — | 60 | 2 | -(2 to 3)% to Enemy Magic Resist |
| of the Elephant | 1 | 90 | — | 55 | 2 | +0.75 to Life (Based on Character Level)<br>+0.75 to Mana (Based on Character Level) |

### Group 38

> 标题补充：10 档 · 8 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Small Charm Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Power | 1 | 37 | 90 | 1 | 12 | +0.5 to Strength (Based on Character Level) |
| of the Void | 1 | 85 | — | 60 | 1 | -(1 to 2)% to Enemy Magic Resist |
| of the Mystic | 1 | 85 | — | 60 | 1 | +(2 to 4)% to Magic Spell Damage |
| of the Stormcaller | 1 | 85 | — | 60 | 1 | -(1 to 3)% to Enemy Lightning Resist |
| of Permafrost | 1 | 85 | — | 60 | 1 | -(1 to 3)% to Enemy Cold Resist |
| of the Wind | 1 | 85 | — | 60 | 1 | -(1 to 2)% to Enemy Physical Damage Resist |
| of Hellfire | 1 | 85 | — | 60 | 1 | -(1 to 3)% to Enemy Fire Resist |
| of the Tarantula | 1 | 85 | — | 60 | 1 | -(1 to 3)% to Enemy Poison Resist |
| of Legion | 1 | 85 | — | 60 | 1 | +(1 to 2)% to Summon Damage |
| of Power | 1 | 90 | — | 55 | 2 | +1 to Strength (Based on Character Level) |

### Group 39

> 标题补充：2 档 · 2 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Circlet Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Grace | 1 | 37 | 90 | 1 | 12 | +0.5 to Dexterity (Based on Character Level) |
| of Grace | 1 | 90 | — | 55 | 2 | +1 to Dexterity (Based on Character Level) |

### Group 40

> 标题补充：2 档 · 2 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Circlet Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Grace and Power | 1 | 37 | 90 | 1 | 12 | +0.25 to Strength (Based on Character Level)<br>+0.25 to Dexterity (Based on Character Level) |
| of Grace and Power | 1 | 90 | — | 55 | 2 | +0.5 to Strength (Based on Character Level)<br>+0.5 to Dexterity (Based on Character Level) |

### Group 41

> 标题补充：2 档 · 15 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Yeti | 1 | 25 | 90 | 1 | 12 | Cold Resist +0.5% (Based on Character Level) |
| of the Yeti | 1 | 90 | — | 55 | 2 | Cold Resist +1% (Based on Character Level) |

### Group 42

> 标题补充：6 档 · 18 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Sky | 1 | 20 | 69 | 18 | 4 | +(10 to 15) to All Attributes |
| of the Phoenix | 1 | 25 | 90 | 1 | 12 | Fire Resist +0.5% (Based on Character Level) |
| of the Stars | 1 | 44 | 86 | 40 | 4 | +(16 to 25) to All Attributes |
| of the Heavens | 1 | 69 | — | 51 | 4 | +(26 to 30) to All Attributes |
| of the Zodiac | 1 | 86 | — | 64 | 2 | +(31 to 40) to All Attributes |
| of the Phoenix | 1 | 90 | — | 55 | 2 | Fire Resist +1% (Based on Character Level) |

### Group 43

> 标题补充：2 档 · 15 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Efreeti | 1 | 25 | 90 | 1 | 12 | Lightning Resist +0.5% (Based on Character Level) |
| of the Efreeti | 1 | 90 | — | 55 | 2 | Lightning Resist +1% (Based on Character Level) |

### Group 44

> 标题补充：2 档 · 15 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Cobra | 1 | 25 | 90 | 1 | 12 | Poison Resist +0.5% (Based on Character Level) |
| of the Cobra | 1 | 90 | — | 55 | 2 | Poison Resist +1% (Based on Character Level) |

### Group 45

> 标题补充：2 档 · 15 个部位 · Armor + Other

适用部位：`Amulet Suffixes` / `Any Shield Suffixes` / `Auric Shields Suffixes` / `Body Armor Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Elements | 1 | 50 | 90 | 1 | 12 | Cold Resist +0.25% (Based on Character Level)<br>Lightning Resist +0.25% (Based on Character Level)<br>Fire Resist +0.25% (Based on Character Level) |
| of the Elements | 1 | 90 | — | 55 | 2 | Cold Resist +0.5% (Based on Character Level)<br>Lightning Resist +0.5% (Based on Character Level)<br>Fire Resist +0.5% (Based on Character Level) |

### Group 46

> 标题补充：6 档 · 33 个部位 · Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Saint | 1 | 15 | 18 | 12 | 16 | +(125 to 150)% Damage to Demons<br>+(125 to 150)% Damage to Undead |
| of the Heavens | 1 | 25 | 30 | 20 | 16 | +(150 to 151)% Damage to Demons<br>+(150 to 151)% Damage to Undead |
| of Righteousness | 1 | 50 | — | 45 | 16 | +(301 to 350)% Damage to Demons<br>+(301 to 350)% Damage to Undead |
| of Exorcism | 1 | 50 | 80 | 45 | 16 | +(151 to 300)% Damage to Demons<br>+(151 to 300)% Damage to Undead |
| of Exorcism | 1 | 80 | — | 65 | 1 | Attacks Ignore All Resists of Demons<br>+(301 to 350)% Damage to Demons<br>+(400 to 500) to Attack Rating against Demons |
| of Righteousness | 1 | 80 | — | 65 | 1 | Attacks Ignore All Resists of the Undead<br>+(301 to 350)% Damage to Undead<br>+(400 to 500) to Attack Rating against Undead |

### Group 47

> 标题补充：1 档 · 33 个部位 · Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Arctic | 1 | 90 | — | 75 | 14 | Freezes target +1<br>Cannot Be Frozen |

### Group 48

> 标题补充：387 档 · 39 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Ring Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Judgement | 1 | 12 | 36 | 10 | 2 | 15% Chance to Cast Level 15 Judgement when you Kill an Enemy |
| of Hellfire Lance | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 15 Hellfire Lance on Melee Attack |
| of Miasma Chains | 1 | 12 | 36 | 10 | 1 | 5% Chance to Cast Level 15 Miasma Chain on Casting a Skill |
| of Concentrate | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Concentrate on Melee Attack |
| of Reap Souls | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Reap Souls on Melee Attack |
| of Flame Wave | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 15 Flame Wave on Melee Attack |
| of Overwhelm | 1 | 12 | 36 | 10 | 2 | 17% Chance to Cast Level 15 Overwhelm when you Kill an Enemy |
| of Axes | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Lightning Enhanced Axe on Striking |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Fire Enhanced Arrow on Striking |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Poison Enhanced Arrow on Striking |

#### Group 48（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Zeal | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Zeal on Melee Attack |
| of Volcano | 1 | 12 | 36 | 10 | 1 | 20% Chance to Cast Level 15 Volcano on Melee Attack |
| of Miasma Bolt | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 15 Miasma Bolt on Melee Attack |
| of Spearstorm | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Spearstorm on Melee Attack |
| of Hellfire Lance | 1 | 12 | 36 | 10 | 1 | 5% Chance to Cast Level 15 Hellfire Lance on Casting a Skill |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Lightning Enhanced Arrow on Striking |
| of Axes | 1 | 12 | 36 | 10 | 2 | 4% Chance to Cast Level 5 Thrown Axe on Striking |
| of Frozen Orb | 1 | 12 | 36 | 10 | 1 | 20% Chance to Cast Level 15 Orb of Winter on Melee Attack |
| of Axes | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Fire Enhanced Axe on Striking |
| of Fend | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Fend on Melee Attack |

#### Group 48（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Miasma Chains | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 15 Miasma Chain on Melee Attack |
| of Miasma Bolt | 1 | 12 | 36 | 10 | 1 | 5% Chance to Cast Level 15 Miasma Bolt on Casting a Skill |
| of Thunder Strike | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Thunder Strike on Melee Attack |
| of Rain of Fire | 1 | 12 | 36 | 10 | 1 | 20% Chance to Cast Level 15 Rain of Fire on Melee Attack |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Arrow on Striking |
| of Lower Resistance | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 10 Lower Resist on Striking |
| of Dragon Blade | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Dragon Blade on Melee Attack |
| of Damage Amplification | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 10 Amplify Damage on Striking |
| of Crucify | 1 | 12 | 36 | 10 | 2 | 33% Chance to Cast Level 15 Crucify when you Kill an Enemy |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Magic Enhanced Arrow on Striking |

#### Group 48（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Crucify | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Crucify on Melee Attack |
| of Axes | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Cold Enhanced Axe on Striking |
| of Axes | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Magic Enhanced Axe on Striking |
| of Stun | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 5 Stun on Melee Attack |
| of Bone Wave | 1 | 12 | 36 | 10 | 1 | 25% Chance to Cast Level 15 Bone Wave on Melee Attack |
| of Axes | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Poison Enhanced Axe on Striking |
| of Poison Weapon | 1 | 12 | 36 | 10 | 1 | 15% Chance to Cast Level 5 Poison Weapon on Melee Attack |
| of Spike Nova | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 5 Spike Nova when you Kill an Enemy |
| of Monsoon | 1 | 12 | 36 | 10 | 1 | 20% Chance to Cast Level 15 Monsoon on Melee Attack |
| of Arrows | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 10 Cold Enhanced Arrow on Striking |

#### Group 48（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Cold Blast | 1 | 12 | 36 | 10 | 2 | 4% Chance to Cast Level 15 Cold Blast on Striking |
| of Bone Wave | 1 | 12 | 36 | 10 | 1 | 5% Chance to Cast Level 15 Bone Wave on Casting a Skill |
| of Flame Wave | 1 | 12 | 36 | 10 | 1 | 5% Chance to Cast Level 15 Flame Wave on Casting a Skill |
| of Cataclysm | 1 | 12 | 36 | 10 | 1 | 20% Chance to Cast Level 15 Cataclysm on Melee Attack |
| of Pierce Flesh and Bone | 1 | 12 | 36 | 10 | 2 | 3% Chance to Cast Level 10 Pierce Flesh & Bone on Striking |
| of Branding | 1 | 20 | 80 | 12 | 2 | 4% Chance to Cast Level 1 Wind Brand on Striking |
| of Branding | 1 | 20 | 80 | 12 | 2 | 4% Chance to Cast Level 1 Fire Brand on Striking |
| of Pierce Flesh and Bone | 1 | 20 | 80 | 15 | 2 | 3% Chance to Cast Level 10 Pierce Flesh & Bone on Striking |
| of Branding | 1 | 20 | 80 | 12 | 2 | 4% Chance to Cast Level 1 Cold Brand on Striking |
| of Branding | 1 | 20 | 80 | 12 | 2 | 4% Chance to Cast Level 1 Lightning Brand on Striking |

#### Group 48（表6）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Damage Amplification | 1 | 20 | 80 | 15 | 2 | 3% Chance to Cast Level 10 Amplify Damage on Striking |
| of Lower Resist | 1 | 20 | 80 | 15 | 2 | 3% Chance to Cast Level 10 Lower Resist on Striking |
| of Branding | 1 | 20 | 80 | 12 | 2 | 4% Chance to Cast Level 1 Magic Brand on Striking |
| of Flame Wave | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Flame Wave on Casting a Skill |
| of Dragon Blade | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Dragon Blade on Melee Attack |
| of Judgement | 1 | 24 | 48 | 20 | 2 | 15% Chance to Cast Level 25 Judgement when you Kill an Enemy |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Poison Enhanced Arrow on Striking |
| of Bone Spear | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Bone Spear on Melee Attack |
| of Cold Blast | 1 | 24 | 48 | 20 | 2 | 4% Chance to Cast Level 25 Cold Blast on Striking |
| of Conflagrate | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Conflagrate on Melee Attack |

#### Group 48（表7）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Storm Nexus | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Storm Nexus on Casting a Skill |
| of Fire Claws | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Fire Claws on Melee Attack |
| of Orb of Winter | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Orb of Winter on Casting a Skill |
| of Fend | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Fend on Melee Attack |
| of Flame Wave | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Flame Wave on Melee Attack |
| of Seeking Flames | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Seeking Flames on Casting a Skill |
| of Freezing Claws | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Freezing Claws on Melee Attack |
| of Volcano | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Volcano on Melee Attack |
| of Zeal | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Zeal on Melee Attack |
| of Fanatic Swing | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Fanatic Swing on Melee Attack |

#### Group 48（表8）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Frozen Orb | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Orb of Winter on Melee Attack |
| of Axes | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Poison Enhanced Axe on Striking |
| of Lower Resistance | 1 | 24 | 48 | 20 | 2 | 3% Chance to Cast Level 20 Lower Resist on Striking |
| of Axes | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Lightning Enhanced Axe on Striking |
| of Damage Amplification | 1 | 24 | 48 | 20 | 2 | 3% Chance to Cast Level 20 Amplify Damage on Striking |
| of Spearstorm | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Spearstorm on Melee Attack |
| of Storm Nexus | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Storm Nexus on Melee Attack |
| of Conflagrate | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Conflagrate on Casting a Skill |
| of Miasma Chains | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Miasma Chain on Melee Attack |
| of Miasma Bolt | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Miasma Bolt on Melee Attack |

#### Group 48（表9）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Axes | 1 | 24 | 48 | 20 | 2 | 8% Chance to Cast Level 10 Thrown Axe on Striking |
| of Permafrost | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Permafrost on Melee Attack |
| of Monsoon | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Monsoon on Melee Attack |
| of Overwhelm | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Overwhelm on Melee Attack |
| of Bone Spear | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Bone Spear on Casting a Skill |
| of Thunder Strike | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Thunder Strike on Melee Attack |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Fire Enhanced Arrow on Striking |
| of Miasma Chains | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Miasma Chain on Casting a Skill |
| of Permafrost | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Permafrost on Casting a Skill |
| of Miasma Bolt | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Miasma Bolt on Casting a Skill |

#### Group 48（表10）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Reap Souls | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Reap Souls on Melee Attack |
| of Ice Fangs | 1 | 24 | 48 | 20 | 2 | 4% Chance to Cast Level 25 Ice Fangs on Striking |
| of Cataclysm | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Cataclysm on Melee Attack |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Cold Enhanced Arrow on Striking |
| of Cold Wave | 1 | 24 | 48 | 20 | 2 | 4% Chance to Cast Level 25 Cold Wave on Striking |
| of Abyss | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Abyss on Casting a Skill |
| of Hellfire Lance | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Hellfire Lance on Melee Attack |
| of Overwhelm | 1 | 24 | 48 | 20 | 2 | 17% Chance to Cast Level 25 Overwhelm when you Kill an Enemy |
| of Bone Wave | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Bone Wave on Melee Attack |
| of Axes | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Fire Enhanced Axe on Striking |

#### Group 48（表11）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Stun | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Stun on Melee Attack |
| of Shockwave | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Shock Wave on Melee Attack |
| of Rain of Fire | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Rain of Fire on Casting a Skill |
| of Abyss | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Abyss on Melee Attack |
| of Axes | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Cold Enhanced Axe on Striking |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Magic Enhanced Arrow on Striking |
| of Pierce Flesh and Bone | 1 | 24 | 48 | 20 | 2 | 3% Chance to Cast Level 20 Pierce Flesh & Bone on Striking |
| of Rain of Fire | 1 | 24 | 48 | 20 | 1 | 20% Chance to Cast Level 25 Rain of Fire on Melee Attack |
| of Axes | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Magic Enhanced Axe on Striking |
| of Crucify | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Crucify on Melee Attack |

#### Group 48（表12）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Concentrate | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Concentrate on Melee Attack |
| of Hellfire Lance | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Hellfire Lance on Casting a Skill |
| of Bone Wave | 1 | 24 | 48 | 20 | 1 | 5% Chance to Cast Level 25 Bone Wave on Casting a Skill |
| of Poison Weapon | 1 | 24 | 48 | 20 | 1 | 15% Chance to Cast Level 10 Poison Weapon on Melee Attack |
| of Crucify | 1 | 24 | 48 | 20 | 2 | 33% Chance to Cast Level 25 Crucify when you Kill an Enemy |
| of Seeking Flames | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 25 Seeking Flames on Melee Attack |
| of Vengeance | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Vengeance on Melee Attack |
| of Spike Nova | 1 | 24 | 48 | 20 | 2 | 6% Chance to Cast Level 10 Spike Nova when you Kill an Enemy |
| of Arrows | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Lightning Enhanced Arrow on Striking |
| of Dance of Death | 1 | 24 | 48 | 20 | 1 | 25% Chance to Cast Level 15 Dance of Death on Melee Attack |

#### Group 48（表13）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Arrows | 1 | 24 | 48 | 20 | 2 | 12% Chance to Cast Level 15 Arrow on Striking |
| of Lower Resistance | 1 | 36 | — | 30 | 2 | 3% Chance to Cast Level 30 Lower Resist on Striking |
| of Concentrate | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Concentrate on Melee Attack |
| of Freezing Claws | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Freezing Claws on Melee Attack |
| of Frozen Orb | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Orb of Winter on Melee Attack |
| of Hellfire Lance | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Hellfire Lance on Casting a Skill |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Fire Enhanced Arrow on Striking |
| of Bone Spirit | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Bone Spirit on Melee Attack |
| of Poison Weapon | 1 | 36 | 60 | 30 | 1 | 15% Chance to Cast Level 15 Poison Weapon on Melee Attack |
| of Overwhelm | 1 | 36 | 60 | 30 | 2 | 17% Chance to Cast Level 30 Overwhelm when you Kill an Enemy |

#### Group 48（表14）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Permafrost | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Permafrost on Casting a Skill |
| of Fanatic Swing | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Fanatic Swing on Melee Attack |
| of Shockwave | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Shock Wave on Melee Attack |
| of Storm Nexus | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Storm Nexus on Melee Attack |
| of Fend | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Fend on Melee Attack |
| of Seeking Flames | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Seeking Flames on Melee Attack |
| of Charged Claws | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Charged Claws on Melee Attack |
| of Dragon Blade | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Dragon Blade on Melee Attack |
| of Monsoon | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Monsoon on Casting a Skill |
| of Spearstorm | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Spearstorm on Melee Attack |

#### Group 48（表15）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Flame Wave | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Flame Wave on Melee Attack |
| of Miasma Bolt | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Miasma Bolt on Casting a Skill |
| of Zeal | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Zeal on Melee Attack |
| of Miasma Chains | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Miasma Chain on Casting a Skill |
| of Volcano | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Volcano on Casting a Skill |
| of Axes | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Poison Enhanced Axe on Striking |
| of Cataclysm | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Cataclysm on Casting a Skill |
| of Crucify | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Crucify on Melee Attack |
| of Apocalypse | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Apocalypse on Casting a Skill |
| of Bone Spear | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Bone Spear on Melee Attack |

#### Group 48（表16）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Pierce Flesh and Bone | 1 | 36 | — | 30 | 2 | 3% Chance to Cast Level 30 Pierce Flesh & Bone on Striking |
| of Hells Gate | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Hell's Gate on Casting a Skill |
| of Overwhelm | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Overwhelm on Melee Attack |
| of Thunder Strike | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Thunder Strike on Melee Attack |
| of Judgement | 1 | 36 | 60 | 30 | 1 | 12% Chance to Cast Level 25 Judgement on Melee Attack |
| of Bone Spirit | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Bone Spirit on Casting a Skill |
| of Damage Amplification | 1 | 36 | — | 30 | 2 | 3% Chance to Cast Level 30 Amplify Damage on Striking |
| of Fury | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Fury on Melee Attack |
| of Spike Nova | 1 | 36 | 60 | 30 | 2 | 9% Chance to Cast Level 15 Spike Nova when you Kill an Enemy |
| of Orb of Winter | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Orb of Winter on Casting a Skill |

#### Group 48（表17）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Axes | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Fire Enhanced Axe on Striking |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Lightning Enhanced Arrow on Striking |
| of Cataclysm | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Cataclysm on Melee Attack |
| of Volcano | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Volcano on Melee Attack |
| of Cold Blast | 1 | 36 | 60 | 30 | 2 | 4% Chance to Cast Level 35 Cold Blast on Striking |
| of Flame Wave | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Flame Wave on Casting a Skill |
| of Stun | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Stun on Melee Attack |
| of Seeking Flames | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Seeking Flames on Casting a Skill |
| of Apocalypse | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Apocalypse on Melee Attack |
| of Ice Fangs | 1 | 36 | 60 | 30 | 2 | 4% Chance to Cast Level 35 Ice Fangs on Striking |

#### Group 48（表18）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Rain of Fire | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Rain of Fire on Casting a Skill |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Poison Enhanced Arrow on Striking |
| of Abyss | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Abyss on Casting a Skill |
| of Miasma Bolt | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Miasma Bolt on Melee Attack |
| of Monsoon | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Monsoon on Melee Attack |
| of Bone Wave | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Bone Wave on Melee Attack |
| of Dance of Death | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Dance of Death on Melee Attack |
| of Axes | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Magic Enhanced Axe on Striking |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Magic Enhanced Arrow on Striking |
| of Axes | 1 | 36 | 60 | 30 | 2 | 12% Chance to Cast Level 15 Thrown Axe on Striking |

#### Group 48（表19）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Axes | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Lightning Enhanced Axe on Striking |
| of Storm Nexus | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Storm Nexus on Casting a Skill |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Cold Enhanced Arrow on Striking |
| of Hells Gate | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Hell's Gate on Melee Attack |
| of Vengeance | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Vengeance on Melee Attack |
| of Arrows | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Arrow on Striking |
| of Conflagrate | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Conflagrate on Melee Attack |
| of Crucify | 1 | 36 | 60 | 30 | 2 | 33% Chance to Cast Level 30 Crucify when you Kill an Enemy |
| of Judgement | 1 | 36 | 60 | 30 | 2 | 15% Chance to Cast Level 30 Judgement when you Kill an Enemy |
| of Reap Souls | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Reap Souls on Melee Attack |

#### Group 48（表20）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Axes | 1 | 36 | 60 | 30 | 2 | 14% Chance to Cast Level 20 Cold Enhanced Axe on Striking |
| of Hellfire Lance | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Hellfire Lance on Melee Attack |
| of Miasma Chains | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 35 Miasma Chain on Melee Attack |
| of Abyss | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Abyss on Melee Attack |
| of Bone Wave | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Bone Wave on Casting a Skill |
| of Permafrost | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Permafrost on Melee Attack |
| of Cold Wave | 1 | 36 | 60 | 30 | 2 | 4% Chance to Cast Level 35 Cold Wave on Striking |
| of Bone Spear | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Bone Spear on Casting a Skill |
| of Conflagrate | 1 | 36 | 60 | 30 | 1 | 5% Chance to Cast Level 35 Conflagrate on Casting a Skill |
| of Rain of Fire | 1 | 36 | 60 | 30 | 1 | 20% Chance to Cast Level 35 Rain of Fire on Melee Attack |

#### Group 48（表21）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Fire Claws | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Fire Claws on Melee Attack |
| of Berserk | 1 | 36 | 60 | 30 | 1 | 25% Chance to Cast Level 25 Berserk on Melee Attack |
| of Branding | 1 | 40 | — | 25 | 2 | 6% Chance to Cast Level 10 Magic Brand on Striking |
| of Branding | 1 | 40 | — | 25 | 2 | 6% Chance to Cast Level 10 Wind Brand on Striking |
| of Branding | 1 | 40 | — | 25 | 2 | 6% Chance to Cast Level 10 Lightning Brand on Striking |
| of Branding | 1 | 40 | — | 25 | 2 | 6% Chance to Cast Level 10 Cold Brand on Striking |
| of Branding | 1 | 40 | — | 25 | 2 | 6% Chance to Cast Level 10 Fire Brand on Striking |
| of Flame Wave | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Flame Wave on Melee Attack |
| of Arrows | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Arrow on Striking |
| of Charged Claws | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Charged Claws on Melee Attack |

#### Group 48（表22）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Shockwave | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Shock Wave on Melee Attack |
| of Axes | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Poison Enhanced Axe on Striking |
| of Abyss | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Abyss on Casting a Skill |
| of Cold Blast | 1 | 48 | 80 | 40 | 2 | 4% Chance to Cast Level 45 Cold Blast on Striking |
| of Bone Spirit | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Bone Spirit on Melee Attack |
| of Poison Weapon | 1 | 48 | 80 | 40 | 1 | 15% Chance to Cast Level 20 Poison Weapon on Melee Attack |
| of Bone Wave | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Bone Wave on Melee Attack |
| of Bone Spear | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Bone Spear on Melee Attack |
| of Bone Spirit | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Bone Spirit on Casting a Skill |
| of Monsoon | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Monsoon on Casting a Skill |

#### Group 48（表23）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Arrows | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Poison Enhanced Arrow on Striking |
| of Concentrate | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Concentrate on Melee Attack |
| of Axes | 1 | 48 | — | 40 | 2 | 17% Chance to Cast Level 25 Fire Enhanced Axe on Striking |
| of Apocalypse | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Apocalypse on Melee Attack |
| of Frozen Orb | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Orb of Winter on Melee Attack |
| of Berserk | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Berserk on Melee Attack |
| of Seeking Flames | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Seeking Flames on Melee Attack |
| of Overwhelm | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Overwhelm on Melee Attack |
| of Axes | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Magic Enhanced Axe on Striking |
| of Cataclysm | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Cataclysm on Casting a Skill |

#### Group 48（表24）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Flame Wave | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Flame Wave on Casting a Skill |
| of Reap Souls | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Reap Souls on Melee Attack |
| of Thunder Strike | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Thunder Strike on Melee Attack |
| of Volcano | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Volcano on Casting a Skill |
| of Damage Amplification | 1 | 48 | — | 40 | 2 | 3% Chance to Cast Level 40 Amplify Damage on Striking |
| of Lower Resistance | 1 | 48 | — | 40 | 2 | 3% Chance to Cast Level 40 Lower Resist on Striking |
| of Miasma Chains | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Miasma Chain on Casting a Skill |
| of Rain of Fire | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Rain of Fire on Casting a Skill |
| of Overwhelm | 1 | 48 | — | 40 | 2 | 17% Chance to Cast Level 40 Overwhelm when you Kill an Enemy |
| of Abyss | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Abyss on Melee Attack |

#### Group 48（表25）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Dragon Blade | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Dragon Blade on Melee Attack |
| of Permafrost | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Permafrost on Melee Attack |
| of Fanatic Swing | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Fanatic Swing on Melee Attack |
| of Fend | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Fend on Melee Attack |
| of Fury | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Fury on Melee Attack |
| of Monsoon | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Monsoon on Melee Attack |
| of Rain of Fire | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Rain of Fire on Melee Attack |
| of Bone Spear | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Bone Spear on Casting a Skill |
| of Cold Wave | 1 | 48 | 80 | 40 | 2 | 4% Chance to Cast Level 45 Cold Wave on Striking |
| of Dance of Death | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Dance of Death on Melee Attack |

#### Group 48（表26）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Fire Claws | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Fire Claws on Melee Attack |
| of Seeking Flames | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Seeking Flames on Casting a Skill |
| of Arrows | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Cold Enhanced Arrow on Striking |
| of Zeal | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Zeal on Melee Attack |
| of Bone Wave | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Bone Wave on Casting a Skill |
| of Crucify | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Crucify on Melee Attack |
| of Ice Fangs | 1 | 48 | 80 | 40 | 2 | 4% Chance to Cast Level 45 Ice Fangs on Striking |
| of Axes | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Cold Enhanced Axe on Striking |
| of Pierce Flesh and Bone | 1 | 48 | — | 40 | 2 | 3% Chance to Cast Level 40 Pierce Flesh & Bone on Striking |
| of Arrows | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Lightning Enhanced Arrow on Striking |

#### Group 48（表27）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Vengeance | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Vengeance on Melee Attack |
| of Crucify | 1 | 48 | — | 40 | 2 | 33% Chance to Cast Level 40 Crucify when you Kill an Enemy |
| of Miasma Bolt | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Miasma Bolt on Casting a Skill |
| of Permafrost | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Permafrost on Casting a Skill |
| of Miasma Chains | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Miasma Chain on Melee Attack |
| of Hells Gate | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Hell's Gate on Casting a Skill |
| of Axes | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 20 Thrown Axe on Striking |
| of Freezing Claws | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Freezing Claws on Melee Attack |
| of Hellfire Lance | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Hellfire Lance on Casting a Skill |
| of Arrows | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Magic Enhanced Arrow on Striking |

#### Group 48（表28）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Cataclysm | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Cataclysm on Melee Attack |
| of Stun | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Stun on Melee Attack |
| of Storm Nexus | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Storm Nexus on Casting a Skill |
| of Spearstorm | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 40 Spearstorm on Melee Attack |
| of Judgement | 1 | 48 | — | 40 | 2 | 15% Chance to Cast Level 40 Judgement when you Kill an Enemy |
| of Volcano | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Volcano on Melee Attack |
| of Spike Nova | 1 | 48 | — | 40 | 2 | 12% Chance to Cast Level 20 Spike Nova when you Kill an Enemy |
| of Conflagrate | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Conflagrate on Casting a Skill |
| of Conflagrate | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Conflagrate on Melee Attack |
| of Hellfire Lance | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Hellfire Lance on Melee Attack |

#### Group 48（表29）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Miasma Bolt | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Miasma Bolt on Melee Attack |
| of Storm Nexus | 1 | 48 | 80 | 40 | 1 | 20% Chance to Cast Level 45 Storm Nexus on Melee Attack |
| of Judgement | 1 | 48 | 80 | 40 | 1 | 12% Chance to Cast Level 40 Judgement on Melee Attack |
| of Hells Gate | 1 | 48 | 80 | 40 | 1 | 25% Chance to Cast Level 45 Hell's Gate on Melee Attack |
| of Orb of Winter | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Orb of Winter on Casting a Skill |
| of Apocalypse | 1 | 48 | 80 | 40 | 1 | 5% Chance to Cast Level 45 Apocalypse on Casting a Skill |
| of Axes | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Lightning Enhanced Axe on Striking |
| of Arrows | 1 | 48 | — | 40 | 2 | 16% Chance to Cast Level 25 Fire Enhanced Arrow on Striking |
| of Damage Amplification | 1 | 60 | — | 40 | 2 | 3% Chance to Cast Level 30 Amplify Damage on Striking |
| of Overwhelm | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Overwhelm on Melee Attack |

#### Group 48（表30）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Hells Gate | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Hell's Gate on Casting a Skill |
| of Seeking Flames | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Seeking Flames on Melee Attack |
| of Arrows | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Fire Enhanced Arrow on Striking |
| of Fend | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Fend on Melee Attack |
| of Axes | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Magic Enhanced Axe on Striking |
| of Axes | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Fire Enhanced Axe on Striking |
| of Axes | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Poison Enhanced Axe on Striking |
| of Axes | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Lightning Enhanced Axe on Striking |
| of Poison Weapon | 1 | 60 | — | 50 | 1 | 15% Chance to Cast Level 25 Poison Weapon on Melee Attack |
| of Monsoon | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Monsoon on Casting a Skill |

#### Group 48（表31）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Ice Fangs | 1 | 60 | — | 50 | 2 | 4% Chance to Cast Level 60 Ice Fangs on Striking |
| of Zeal | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Zeal on Melee Attack |
| of Flame Wave | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Flame Wave on Casting a Skill |
| of Bone Spirit | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Bone Spirit on Melee Attack |
| of Conflagrate | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Conflagrate on Melee Attack |
| of Berserk | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Berserk on Melee Attack |
| of Judgement | 1 | 60 | — | 50 | 1 | 15% Chance to Cast Level 55 Judgement when you Kill an Enemy |
| of Arrows | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Magic Enhanced Arrow on Striking |
| of Flame Wave | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Flame Wave on Melee Attack |
| of Storm Nexus | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Storm Nexus on Melee Attack |

#### Group 48（表32）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Dragon Blade | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Dragon Blade on Melee Attack |
| of Arrows | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Arrow on Striking |
| of Rain of Fire | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Rain of Fire on Melee Attack |
| of Judgement | 1 | 60 | — | 50 | 1 | 12% Chance to Cast Level 60 Judgement on Melee Attack |
| of Permafrost | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Permafrost on Casting a Skill |
| of Arrows | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Poison Enhanced Arrow on Striking |
| of Orb of Winter | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Orb of Winter on Casting a Skill |
| of Abyss | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Abyss on Casting a Skill |
| of Pierce Flesh and Bone | 1 | 60 | — | 40 | 2 | 3% Chance to Cast Level 30 Pierce Flesh & Bone on Striking |
| of Miasma Bolt | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Miasma Bolt on Melee Attack |

#### Group 48（表33）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Crucify | 1 | 60 | — | 50 | 1 | 33% Chance to Cast Level 55 Crucify when you Kill an Enemy |
| of Bone Spear | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Bone Spear on Casting a Skill |
| of Bone Spirit | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Bone Spirit on Casting a Skill |
| of Cold Wave | 1 | 60 | — | 50 | 2 | 4% Chance to Cast Level 60 Cold Wave on Striking |
| of Arrows | 1 | 60 | — | 50 | 2 | 20% Chance to Cast Level 30 Cold Enhanced Arrow on Striking |
| of Lower Resist | 1 | 60 | — | 40 | 2 | 3% Chance to Cast Level 30 Lower Resist on Striking |
| of Miasma Chains | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Miasma Chain on Casting a Skill |
| of Miasma Chains | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Miasma Chain on Melee Attack |
| of Miasma Bolt | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Miasma Bolt on Casting a Skill |
| of Damage Amplification | 1 | 60 | — | 50 | 1 | 3% Chance to Cast Level 50 Amplify Damage on Striking |

#### Group 48（表34）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Rain of Fire | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Rain of Fire on Casting a Skill |
| of Concentrate | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Concentrate on Melee Attack |
| of Apocalypse | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Apocalypse on Melee Attack |
| of Multiple Shot Ballista | 1 | 60 | — | 50 | 1 | 1% Chance to Cast Level 50 Multiple Shot Ballista on Striking |
| of Fury | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Fury on Melee Attack |
| of Overwhelm | 1 | 60 | — | 50 | 1 | 17% Chance to Cast Level 55 Overwhelm when you Kill an Enemy |
| of Seeking Flames | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Seeking Flames on Casting a Skill |
| of Conflagrate | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Conflagrate on Casting a Skill |
| of Permafrost | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Permafrost on Melee Attack |
| of Storm Nexus | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Storm Nexus on Casting a Skill |

#### Group 48（表35）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Spike Nova | 1 | 60 | — | 50 | 2 | 15% Chance to Cast Level 25 Spike Nova when you Kill an Enemy |
| of Lower Resistance | 1 | 60 | — | 50 | 1 | 3% Chance to Cast Level 50 Lower Resist on Striking |
| of Apocalypse | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Apocalypse on Casting a Skill |
| of Axes | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Cold Enhanced Axe on Striking |
| of Dance of Death | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Dance of Death on Melee Attack |
| of Spearstorm | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Spearstorm on Melee Attack |
| of Bone Wave | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Bone Wave on Melee Attack |
| of Bone Wave | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Bone Wave on Casting a Skill |
| of Harpoon Ballista | 1 | 60 | — | 50 | 1 | 1% Chance to Cast Level 50 Harpoon Ballista on Striking |
| of Frozen Orb | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Orb of Winter on Melee Attack |

#### Group 48（表36）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Stun | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Stun on Melee Attack |
| of Volcano | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Volcano on Casting a Skill |
| of Pierce Flesh and Bone | 1 | 60 | — | 50 | 1 | 3% Chance to Cast Level 50 Pierce Flesh & Bone on Striking |
| of Cataclysm | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Cataclysm on Melee Attack |
| of Reap Souls | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Reap Souls on Melee Attack |
| of Abyss | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Abyss on Melee Attack |
| of Hells Gate | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Hell's Gate on Melee Attack |
| of Freezing Claws | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Freezing Claws on Melee Attack |
| of Bone Spear | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Bone Spear on Melee Attack |
| of Vengeance | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Vengeance on Melee Attack |

#### Group 48（表37）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Hellfire Lance | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Hellfire Lance on Casting a Skill |
| of Cataclysm | 1 | 60 | — | 50 | 1 | 5% Chance to Cast Level 60 Cataclysm on Casting a Skill |
| of Volcano | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Volcano on Melee Attack |
| of Fanatic Swing | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Fanatic Swing on Melee Attack |
| of Shockwave | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Shock Wave on Melee Attack |
| of Arrows | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 30 Lightning Enhanced Arrow on Striking |
| of Crucify | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Crucify on Melee Attack |
| of Hellfire Lance | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Hellfire Lance on Melee Attack |
| of Fire Claws | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Fire Claws on Melee Attack |
| of Axes | 1 | 60 | — | 50 | 2 | 20% Chance to Cast Level 25 Thrown Axe on Striking |

#### Group 48（表38）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Charged Claws | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Charged Claws on Melee Attack |
| of Thunder Strike | 1 | 60 | — | 50 | 1 | 25% Chance to Cast Level 60 Thunder Strike on Melee Attack |
| of Monsoon | 1 | 60 | — | 50 | 1 | 20% Chance to Cast Level 60 Monsoon on Melee Attack |
| of Cold Blast | 1 | 60 | — | 50 | 2 | 4% Chance to Cast Level 60 Cold Blast on Striking |
| of Branding | 1 | 70 | — | 47 | 2 | 8% Chance to Cast Level 25 Magic Brand on Striking |
| of Branding | 1 | 70 | — | 47 | 2 | 8% Chance to Cast Level 25 Cold Brand on Striking |
| of Branding | 1 | 70 | — | 47 | 2 | 8% Chance to Cast Level 25 Wind Brand on Striking |
| of Branding | 1 | 70 | — | 47 | 2 | 8% Chance to Cast Level 25 Lightning Brand on Striking |
| of Branding | 1 | 70 | — | 47 | 2 | 8% Chance to Cast Level 25 Fire Brand on Striking |
| of Branding | 1 | 92 | — | 59 | 1 | 10% Chance to Cast Level 40 Cold Brand on Striking |

#### Group 48（表39）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Branding | 1 | 92 | — | 59 | 1 | 10% Chance to Cast Level 40 Magic Brand on Striking |
| of Branding | 1 | 92 | — | 59 | 1 | 10% Chance to Cast Level 40 Fire Brand on Striking |
| of Branding | 1 | 92 | — | 59 | 1 | 10% Chance to Cast Level 40 Wind Brand on Striking |
| of Pierce Flesh and Bone | 1 | 92 | — | 59 | 1 | 3% Chance to Cast Level 50 Pierce Flesh & Bone on Striking |
| of Branding | 1 | 92 | — | 59 | 1 | 10% Chance to Cast Level 40 Lightning Brand on Striking |
| of Lower Resist | 1 | 92 | — | 59 | 1 | 3% Chance to Cast Level 50 Lower Resist on Striking |
| of Damage Amplification | 1 | 92 | — | 59 | 1 | 3% Chance to Cast Level 50 Amplify Damage on Striking |

### Group 50

> 标题补充：25 档 · 19 个部位 · Armor + Weapons

适用部位：`Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Cloak Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Helm Suffixes` / `Orb Suffixes` / `Pelt Suffixes` / `Primal Helm Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Shiver Armor | 1 | 12 | 36 | 10 | 2 | 15% Chance to Cast Level 15 Shiver Armor when Struck |
| of Static Field | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 15 Static Field when Struck |
| of Fire Armor | 1 | 12 | 36 | 10 | 2 | 15% Chance to Cast Level 15 Fire Armor when Struck |
| of Hydra Shield | 1 | 12 | 36 | 10 | 2 | 10% Chance to Cast Level 15 Lightning Hydra when Struck |
| of Shock Armor | 1 | 12 | 36 | 10 | 2 | 15% Chance to Cast Level 15 Shock Armor when Struck |
| of Hydra Shield | 1 | 24 | 48 | 20 | 2 | 20% Chance to Cast Level 25 Lightning Hydra when Struck |
| of Fire Armor | 1 | 24 | 48 | 20 | 2 | 15% Chance to Cast Level 25 Fire Armor when Struck |
| of Shock Armor | 1 | 24 | 48 | 20 | 2 | 15% Chance to Cast Level 25 Shock Armor when Struck |
| of Shiver Armor | 1 | 24 | 48 | 20 | 2 | 15% Chance to Cast Level 25 Shiver Armor when Struck |
| of Static Field | 1 | 24 | 48 | 20 | 2 | 15% Chance to Cast Level 25 Static Field when Struck |

#### Group 50（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Hydra Shield | 1 | 36 | 60 | 30 | 2 | 30% Chance to Cast Level 35 Lightning Hydra when Struck |
| of Shock Armor | 1 | 36 | 60 | 30 | 2 | 15% Chance to Cast Level 35 Shock Armor when Struck |
| of Static Field | 1 | 36 | 60 | 30 | 2 | 20% Chance to Cast Level 35 Static Field when Struck |
| of Shiver Armor | 1 | 36 | 60 | 30 | 2 | 15% Chance to Cast Level 35 Shiver Armor when Struck |
| of Fire Armor | 1 | 36 | 60 | 30 | 2 | 15% Chance to Cast Level 35 Fire Armor when Struck |
| of Shock Armor | 1 | 48 | 80 | 40 | 2 | 15% Chance to Cast Level 45 Shock Armor when Struck |
| of Fire Armor | 1 | 48 | 80 | 40 | 2 | 15% Chance to Cast Level 45 Fire Armor when Struck |
| of Hydra Shield | 1 | 48 | 80 | 40 | 2 | 40% Chance to Cast Level 45 Lightning Hydra when Struck |
| of Static Field | 1 | 48 | 80 | 40 | 2 | 25% Chance to Cast Level 45 Static Field when Struck |
| of Shiver Armor | 1 | 48 | 80 | 40 | 2 | 15% Chance to Cast Level 45 Shiver Armor when Struck |

#### Group 50（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Static Field | 1 | 60 | — | 50 | 1 | 33% Chance to Cast Level 60 Static Field when Struck |
| of Hydra Shield | 1 | 60 | — | 50 | 2 | 50% Chance to Cast Level 60 Lightning Hydra when Struck |
| of Shiver Armor | 1 | 60 | — | 50 | 1 | 15% Chance to Cast Level 60 Shiver Armor when Struck |
| of Shock Armor | 1 | 60 | — | 50 | 1 | 15% Chance to Cast Level 60 Shock Armor when Struck |
| of Fire Armor | 1 | 60 | — | 50 | 1 | 15% Chance to Cast Level 60 Fire Armor when Struck |

### Group 51

> 标题补充：20 档 · 8 个部位 · Armor + Other + Weapons

适用部位：`Amulet Suffixes` / `Belt Suffixes` / `Boots Suffixes` / `Circlet Suffixes` / `Gloves Suffixes` / `Ring Suffixes` / `Staff Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Dim Vision | 1 | 24 | 48 | 24 | 4 | Level 6 Dim Vision (40/40 Charges) |
| of Amplify Damage | 1 | 24 | 48 | 24 | 2 | Level 20 Amplify Damage (40/40 Charges) |
| of Enchantment | 1 | 24 | 48 | 24 | 2 | Level 25 Enchant (30/30 Charges) |
| of Clay Golem Summoning | 1 | 24 | 48 | 24 | 2 | Level 16 Clay Golem (30/30 Charges) |
| of Teleportation | 1 | 24 | 48 | 24 | 8 | Level 6 Teleport (40/40 Charges) |
| of Fade | 1 | 24 | 48 | 24 | 2 | Level 5 Fade (30/30 Charges) |
| of Battle Orders | 1 | 24 | 48 | 24 | 2 | Level 5 Battle Orders (30/30 Charges) |
| of Fire Armor | 1 | 24 | 48 | 24 | 2 | Level 25 Shiver Armor (30/30 Charges) |
| of Lower Resistance | 1 | 36 | 60 | 36 | 4 | Level 6 Lower Resist (40/40 Charges) |
| of Venom | 1 | 36 | 60 | 36 | 2 | Level 25 Venom (30/30 Charges) |

#### Group 51（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Clay Golem Summoning | 1 | 48 | 80 | 48 | 2 | Level 35 Clay Golem (45/45 Charges) |
| of Battle Orders | 1 | 48 | — | 48 | 2 | Level 10 Battle Orders (45/45 Charges) |
| of Enchantment | 1 | 48 | — | 48 | 2 | Level 50 Enchant (45/45 Charges) |
| of Dim Vision | 1 | 48 | 80 | 48 | 4 | Level 9 Dim Vision (60/60 Charges) |
| of Teleportation | 1 | 48 | — | 48 | 8 | Level 25 Teleport (60/60 Charges) |
| of Fire Armor | 1 | 48 | — | 48 | 2 | Level 50 Shiver Armor (45/45 Charges) |
| of Fade | 1 | 48 | — | 48 | 2 | Level 10 Fade (45/45 Charges) |
| of Amplify Damage | 1 | 48 | — | 48 | 2 | Level 40 Amplify Damage (60/60 Charges) |
| of Venom | 1 | 60 | — | 60 | 2 | Level 50 Venom (45/45 Charges) |
| of Lower Resistance | 1 | 60 | — | 60 | 4 | Level 25 Lower Resist (60/60 Charges) |

### Group 52

> 标题补充：3 档 · 9 个部位 · Armor

适用部位：`Any Shield Suffixes` / `Auric Shields Suffixes` / `Belt Suffixes` / `Body Armor Suffixes` / `Cloak Suffixes` / `Grimoire Suffixes` / `Robe Suffixes` / `Shield Suffixes` / `Voodoo Heads Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Tank | 1 | 60 | 85 | 48 | 16 | +200% Enhanced Defense<br>Physical Resist: +(8 to 10)%<br>Attacker Takes Damage of 2 (Based on Character Level) |
| of the Tank | 1 | 70 | — | 55 | 16 | +250% Enhanced Defense<br>Physical Resist: +(11 to 17)%<br>Attacker Takes Damage of 6 (Based on Character Level) |
| of the Tank | 1 | 85 | — | 63 | 8 | +325% Enhanced Defense<br>Physical Resist: +(18 to 25)%<br>Attacker Takes Damage of 24 (Based on Character Level) |

### Group 53

> 标题补充：4 档 · 33 个部位 · Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Mastery | 1 | 50 | 80 | 30 | 16 | +(75 to 100)% Enhanced Damage<br>+10% Increased Attack Speed<br>-10 to Monster Defense Per Hit |
| of Grand Mastery | 1 | 60 | 90 | 45 | 16 | +(101 to 125)% Enhanced Damage<br>+20% Increased Attack Speed<br>-15 to Monster Defense Per Hit |
| of Grand Mastery | 1 | 80 | — | 60 | 16 | +(126 to 150)% Enhanced Damage<br>+20% Increased Attack Speed<br>-50% Target Defense |
| of Grand Mastery | 1 | 90 | — | 65 | 8 | +(151 to 200)% Enhanced Damage<br>+30% Increased Attack Speed<br>-75% Target Defense |

### Group 54

> 标题补充：8 档 · 36 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Ring Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Rainbow | 1 | 30 | 45 | 25 | 10 | +(75 to 125) to Maximum Fire Damage to Attacks<br>+(75 to 125) to Maximum Lightning Damage to Attacks<br>+(75 to 125) to Maximum Cold Damage to Attacks |
| of the Rainbow | 1 | 40 | 60 | 30 | 10 | +(100 to 200) to Maximum Fire Damage to Attacks<br>+(100 to 200) to Maximum Lightning Damage to Attacks<br>+(100 to 200) to Maximum Cold Damage to Attacks |
| of the Rainbow | 1 | 45 | 70 | 40 | 10 | +(126 to 200) to Maximum Fire Damage to Attacks<br>+(126 to 200) to Maximum Lightning Damage to Attacks<br>+(126 to 200) to Maximum Cold Damage to Attacks |
| of the Rainbow | 1 | 50 | 70 | 40 | 10 | +(201 to 300) to Maximum Fire Damage to Attacks<br>+(201 to 300) to Maximum Lightning Damage to Attacks<br>+(201 to 300) to Maximum Cold Damage to Attacks |
| of the Rainbow | 1 | 60 | 85 | 50 | 10 | +(301 to 400) to Maximum Fire Damage to Attacks<br>+(301 to 400) to Maximum Lightning Damage to Attacks<br>+(301 to 400) to Maximum Cold Damage to Attacks |
| of the Rainbow | 1 | 70 | — | 60 | 5 | +(201 to 275) to Maximum Fire Damage to Attacks<br>+(201 to 275) to Maximum Lightning Damage to Attacks<br>+(201 to 275) to Maximum Cold Damage to Attacks |
| of the Rainbow | 1 | 70 | — | 55 | 10 | +(401 to 500) to Maximum Fire Damage to Attacks<br>+(401 to 500) to Maximum Lightning Damage to Attacks<br>+(401 to 500) to Maximum Cold Damage to Attacks |
| of the Rainbow | 1 | 85 | — | 63 | 5 | +(501 to 1000) to Maximum Fire Damage to Attacks<br>+(501 to 1000) to Maximum Lightning Damage to Attacks<br>+(501 to 1000) to Maximum Cold Damage to Attacks |

### Group 55

> 标题补充：2 档 · 5 个部位 · Armor + Other + Weapons

适用部位：`Amulet Suffixes` / `Belt Suffixes` / `Ring Suffixes` / `Staff Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Replenishment | 1 | 75 | — | 40 | 2 | Replenish Life +(150 to 400)<br>Heal Stamina Plus +25% |
| of Replenishment | 1 | 85 | — | 40 | 1 | Replenish Life +(401 to 800)<br>Heal Stamina Plus +25% |

### Group 56

> 标题补充：10 档 · 35 个部位 · Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Blunt Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Paladin Sword Suffixes` / `Polearm Suffixes` / `Ring Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Mauling | 1 | 35 | — | 28 | 8 | +(15 to 20)% Chance of Crushing Blow |
| of Targeting | 1 | 35 | 45 | 28 | 8 | +(15 to 20)% Deadly Strike |
| of Targeting | 1 | 35 | — | 28 | 8 | +(15 to 20)% Deadly Strike |
| of Mauling | 1 | 35 | 45 | 28 | 8 | +(15 to 20)% Chance of Crushing Blow |
| of Targeting | 1 | 45 | — | 37 | 8 | +(21 to 25)% Deadly Strike |
| of Mauling | 1 | 45 | — | 37 | 8 | +(21 to 25)% Chance of Crushing Blow |
| of Targeting | 1 | 60 | — | 48 | 8 | +(26 to 30)% Deadly Strike |
| of Mauling | 1 | 60 | — | 48 | 8 | +(26 to 30)% Chance of Crushing Blow |
| of Targeting | 1 | 75 | — | 61 | 4 | +(31 to 40)% Deadly Strike |
| of Mauling | 1 | 75 | — | 61 | 4 | +(31 to 40)% Chance of Crushing Blow |

### Group 57

> 标题补充：4 档 · 5 个部位 · Other + Weapons

适用部位：`Amulet Suffixes` / `Ring Suffixes` / `Scepter Suffixes` / `Staff Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Psyche | 1 | 40 | 60 | 25 | 16 | Regenerate Mana +(10 to 20)% |
| of Sorcery | 1 | 60 | 70 | 35 | 16 | Regenerate Mana +(20 to 50)% |
| of Sorcery | 1 | 70 | — | 50 | 16 | Regenerate Mana +(51 to 100)% |
| of Sorcery | 1 | 85 | — | 63 | 8 | Regenerate Mana +(101 to 150)% |

### Group 58

> 标题补充：114 档 · 54 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Amulet Suffixes` / `Any Shield Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Auric Shields Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Belt Suffixes` / `Blunt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Cloak Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Grimoire Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Helm Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Paladin Sword Suffixes` / `Pelt Suffixes` / `Polearm Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shield Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Voodoo Heads Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 15) To Shock Armor |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 4) To Levitation Mastery |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 10) To Sanctuary |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 15) To Shiver Armor |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(8 to 12) To Raven<br>+(1 to 4) To Feral Mastery<br>+(1 to 4) To Thunderclaws |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 15) To Fire Armor |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 10) To Psychic Ward |
| of Skill Master | 1 | 32 | 94 | 24 | 2 | +(1 to 10) To Blessed Aim |
| of Skill Master | 1 | 32 | 69 | 24 | 2 | +(1 to 10) To Blessed Aim |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 4) To Combat Mastery |

#### Group 58（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 4) To Precision Mastery |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 10) To Bone Armor |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 10) To Thunder Strike |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(8 to 12) To Summon Spirit Wolf<br>+(1 to 4) To Feral Mastery<br>+(1 to 4) To Contagion |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 10) To Cyclone Armor |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(8 to 12) To Summon Dire Wolf<br>+(1 to 4) To Feral Mastery<br>+(1 to 4) To Ferocious Bite |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(1 to 10) To Blessed Aim |
| of Skill Master | 1 | 32 | — | 24 | 1 | +(8 to 12) To Summon Spirit Wolf<br>+(1 to 4) To Feral Mastery<br>+(1 to 4) To Twin Fangs |
| of Skill Master | 1 | 40 | 69 | 30 | 2 | +(1 to 15) To Defiance |
| of Skill Master | 1 | 40 | — | 30 | 1 | +(1 to 15) To Cold Enchant |

#### Group 58（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 40 | — | 30 | 1 | +(1 to 5) To Shout |
| of Skill Master | 1 | 40 | — | 30 | 1 | +(8 to 12) To Clay Golem<br>+(6 to 8) To Golem Mastery |
| of Skill Master | 1 | 40 | — | 30 | 1 | +(1 to 10) To Dodge |
| of Skill Master | 1 | 40 | — | 30 | 1 | +(1 to 15) To Enchant |
| of Skill Master | 1 | 40 | — | 30 | 1 | +(1 to 4) To Tiger Strike<br>+(1 to 4) To Dragon Tail |
| of Skill Master | 1 | 40 | 94 | 30 | 2 | +(1 to 15) To Defiance |
| of Skill Master | 1 | 40 | — | 30 | 1 | +(1 to 4) To Multiple Shot |
| of Skill Master | 1 | 40 | — | 30 | 1 | +(1 to 15) To Defiance |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(1 to 10) To Cleansing |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(1 to 8) To Amplify Damage |

#### Group 58（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 48 | 69 | 36 | 2 | +(1 to 10) To Cleansing |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(1 to 20) To Holy Fire |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(8 to 12) To Raise Skeleton<br>+(6 to 8) To Skeleton Mastery |
| of Skill Master | 1 | 48 | 69 | 36 | 2 | +(1 to 20) To Holy Fire |
| of Skill Master | 1 | 48 | 94 | 36 | 2 | +(1 to 10) To Cleansing |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(8 to 12) To Blood Golem<br>+(6 to 8) To Golem Mastery |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(1 to 4) To Teleport |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(1 to 10) To Zeal |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(1 to 4) To Weapon Mastery |
| of Skill Master | 1 | 48 | — | 36 | 1 | +(1 to 10) To Sharpened Focus<br>+(1 to 10) To Inner Sight |

#### Group 58（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 50 | — | 42 | 1 | +(1 to 15) To Thorns |
| of Skill Master | 1 | 56 | 69 | 42 | 2 | +(1 to 15) To Might |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 12) To Magic Arrow |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 12) To Exploding Arrow |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 10) To Vigor |
| of Skill Master | 1 | 56 | 94 | 42 | 2 | +(1 to 10) To Vigor |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 12) To Cold Arrow |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 5) To Battle Orders |
| of Skill Master | 1 | 56 | 69 | 42 | 2 | +(1 to 10) To Vigor |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 8) To Spirit of Nature |

#### Group 58（表6）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 20) To Holy Freeze |
| of Skill Master | 1 | 56 | 69 | 42 | 2 | +(1 to 20) To Holy Freeze |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 10) To Vengeance |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 4) To Burst of Speed |
| of Skill Master | 1 | 56 | — | 42 | 1 | +(1 to 15) To Might |
| of Skill Master | 1 | 60 | — | 50 | 1 | +(1 to 15) To Concentration |
| of Skill Master | 1 | 60 | — | 42 | 1 | +(1 to 15) To Redemption |
| of Skill Master | 1 | 64 | — | 48 | 1 | +(1 to 20) To Holy Shock |
| of Skill Master | 1 | 64 | — | 48 | 1 | +(1 to 10) To Meditation |
| of Skill Master | 1 | 64 | 69 | 54 | 1 | +(1 to 15) To Fanaticism |

#### Group 58（表7）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 64 | 69 | 54 | 2 | +(1 to 10) To Salvation |
| of Skill Master | 1 | 64 | 69 | 48 | 2 | +(1 to 20) To Holy Shock |
| of Skill Master | 1 | 64 | 69 | 48 | 2 | +(1 to 10) To Meditation |
| of Skill Master | 1 | 64 | — | 54 | 1 | +(1 to 15) To Fanaticism |
| of Skill Master | 1 | 64 | — | 48 | 1 | +(8 to 12) To Fire Golem<br>+(6 to 8) To Golem Mastery |
| of Skill Master | 1 | 64 | — | 48 | 1 | +(1 to 15) To Static Field |
| of Skill Master | 1 | 64 | — | 54 | 1 | +(1 to 10) To Salvation |
| of Skill Master | 1 | 70 | — | 55 | 1 | +(1 to 5) To Resist Cold |
| of Skill Master | 1 | 70 | — | 55 | 1 | +(1 to 5) To Resist Fire |
| of Skill Master | 1 | 70 | — | 55 | 1 | +(1 to 5) To Resist Lightning |

#### Group 58（表8）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 4) To Decrepify |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Physical Mastery |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Poison Mastery |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 8) To Lower Resist |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 12) To Strafe |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Cold Mastery |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 8) To Summon Holy Defender |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Lightning Mastery |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 8) To Sigil: Death |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 12) To Tornado Shot |

#### Group 58（表9）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 8) To Sigil: Rancor |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 4) To Fade |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 15) To Natural Resistance |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Magic Mastery |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Fire Mastery |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 8) To Pierce Flesh & Bone |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Pierce |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(8 to 12) To Raise Skeletal Mage<br>+(6 to 8) To Skeleton Mastery |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 12) To Reap Souls |
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 10) To Berserk |

#### Group 58（表10）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 72 | — | 54 | 1 | +(1 to 8) To Sigil: Lethargy |
| of Skill Master | 1 | 80 | — | 60 | 1 | +(1 to 5) To Conviction |
| of Skill Master | 1 | 80 | — | 60 | 1 | +(1 to 5) To Divinity |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Ice Blink |
| of Skill Master | 1 | 96 | — | 60 | 5 | +(10 to 20) To Emberquake |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Reap Thunder |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Wind Walk |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Lightning Warp |
| of Skill Master | 1 | 96 | — | 60 | 5 | +(10 to 20) To Incinerate |
| of Skill Master | 1 | 96 | — | 60 | 5 | +(10 to 20) To Plasma Swarm |

#### Group 58（表11）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Iron Salvo |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Venom Veil |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Righteous Fire |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Flame Rift |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Soul Tide |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Multiple Shot Ballista |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Drain Soul |
| of Skill Master | 1 | 96 | — | 60 | 5 | +(10 to 20) To Apocalypse |
| of Skill Master | 1 | 96 | — | 60 | 5 | +(10 to 20) To Prismatic Shot |
| of Skill Master | 1 | 96 | — | 60 | 5 | +(10 to 20) To Mana Shards |

#### Group 58（表12）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Umbral Flight |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Rebounding Javelin |
| of Skill Master | 1 | 96 | — | 60 | 1 | +(10 to 20) To Harpoon Ballista |
| of Skill Master | 1 | 96 | — | 60 | 5 | +(10 to 20) To Buckshot |

### Group 59

> 标题补充：45 档 · 48 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Amazon Spear Suffixes` / `Assassin 1H Katana Suffixes` / `Assassin 2H Katana Suffixes` / `Axe Suffixes` / `Barbarian Javs Suffixes` / `Belt Suffixes` / `Blunt Suffixes` / `Body Armor Suffixes` / `Boots Suffixes` / `Bow Suffixes` / `Circlet Suffixes` / `Claw Suffixes` / `Cloak Suffixes` / `Club Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Gloves Suffixes` / `Hammer Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Helm Suffixes` / `Javelin Suffixes` / `Knife Suffixes` / `Knuckle Suffixes` / `Mace Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Paladin Sword Suffixes` / `Pelt Suffixes` / `Polearm Suffixes` / `Primal Helm Suffixes` / `Ring Suffixes` / `Robe Suffixes` / `Scepter Suffixes` / `Shuriken Suffixes` / `Sorceress Mana Blade Suffixes` / `Spear Suffixes` / `Spirit Crown Suffixes` / `Staff Suffixes` / `Sword Suffixes` / `Throwing Axe Suffixes` / `Throwing Knife Suffixes` / `Voidblade Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Meditation Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Sanctuary Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Holy Shock Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (1 to 2) Salvation Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (3 to 10) Resist Cold Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (6 to 12) Prayer Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Defiance Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Holy Fire Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Redemption Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (6 to 12) Cleansing Aura When Equipped |

#### Group 59（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Vigor Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (3 to 10) Resist Fire Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Concentration Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (3 to 5) Blessed Aim Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Might Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Fanaticism Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (5 to 10) Holy Freeze Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (3 to 10) Resist Lightning Aura When Equipped |
| of Aurora | 1 | 70 | — | 60 | 3 | Level (1 to 5) Divinity Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 20) Cleansing Aura When Equipped |

#### Group 59（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 20) Might Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (6 to 11) Resist Lightning Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (8 to 15) Holy Fire Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (6 to 11) Resist Cold Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 20) Prayer Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (8 to 15) Sanctuary Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 20) Defiance Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 15) Vigor Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 15) Meditation Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 20) Fanaticism Aura When Equipped |

#### Group 59（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 20) Redemption Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (5 to 10) Divinity Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (5 to 10) Blessed Aim Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (8 to 15) Holy Freeze Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (3 to 5) Salvation Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (6 to 11) Resist Fire Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (10 to 20) Concentration Aura When Equipped |
| of Aurora | 1 | 85 | — | 75 | 1 | Level (8 to 15) Holy Shock Aura When Equipped |
| of Aurora | 1 | 95 | — | 83 | 1 | Level (10 to 15) Defiance Aura When Equipped |
| of Aurora | 1 | 95 | — | 83 | 1 | Level (15 to 20) Divinity Aura When Equipped |

#### Group 59（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Aurora | 1 | 95 | — | 83 | 1 | Level (10 to 15) Cleansing Aura When Equipped |
| of Aurora | 1 | 95 | — | 83 | 1 | Level (10 to 15) Vigor Aura When Equipped |
| of Aurora | 1 | 95 | — | 83 | 1 | Level (25 to 30) Fanaticism Aura When Equipped |
| of Aurora | 1 | 95 | — | 83 | 1 | Level (5 to 10) Blessed Aim Aura When Equipped |
| of Aurora | 1 | 95 | — | 83 | 1 | Level (10 to 15) Concentration Aura When Equipped |

### Group 62

> 标题补充：45 档 · 17 个部位 · Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knuckle Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Sorceress Mana Blade Suffixes` / `Staff Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Conflux | 1 | 42 | 60 | 42 | 4 | -(4 to 5)% to Enemy Elemental And Poison Resists |
| of the Pyromancer | 1 | 42 | 60 | 42 | 4 | -(3 to 5)% to Enemy Fire Resist |
| of the Frost Wyrm | 1 | 42 | 60 | 42 | 4 | -(3 to 5)% to Enemy Cold Resist |
| of the Manticore | 1 | 42 | 60 | 42 | 4 | -(3 to 5)% to Enemy Poison Resist |
| of Zeus | 1 | 42 | 60 | 42 | 4 | -(3 to 5)% to Enemy Lightning Resist |
| of the Frost Wyrm | 1 | 42 | 60 | 42 | 4 | -(4 to 8)% to Enemy Cold Resist |
| of the Manticore | 1 | 42 | 60 | 42 | 4 | -(4 to 8)% to Enemy Poison Resist |
| of Zeus | 1 | 42 | 60 | 42 | 4 | -(4 to 8)% to Enemy Lightning Resist |
| of the Pyromancer | 1 | 42 | 60 | 42 | 4 | -(4 to 8)% to Enemy Fire Resist |
| of the Pyromancer | 1 | 48 | 85 | 48 | 4 | -(9 to 15)% to Enemy Fire Resist |

#### Group 62（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Zeus | 1 | 48 | 85 | 48 | 4 | -(6 to 8)% to Enemy Lightning Resist |
| of the Manticore | 1 | 48 | 85 | 48 | 4 | -(6 to 8)% to Enemy Poison Resist |
| of Zeus | 1 | 48 | 85 | 48 | 4 | -(9 to 15)% to Enemy Lightning Resist |
| of the Pyromancer | 1 | 48 | 85 | 48 | 4 | -(6 to 8)% to Enemy Fire Resist |
| of the Manticore | 1 | 48 | 85 | 48 | 4 | -(9 to 15)% to Enemy Poison Resist |
| of the Conflux | 1 | 48 | 85 | 48 | 4 | -(6 to 10)% to Enemy Elemental And Poison Resists |
| of the Frost Wyrm | 1 | 48 | 85 | 48 | 4 | -(6 to 8)% to Enemy Cold Resist |
| of the Frost Wyrm | 1 | 48 | 85 | 48 | 4 | -(9 to 15)% to Enemy Cold Resist |
| of the Manticore | 1 | 60 | — | 72 | 4 | -(9 to 12)% to Enemy Poison Resist |
| of the Frost Wyrm | 1 | 60 | — | 72 | 4 | -(16 to 25)% to Enemy Cold Resist |

#### Group 62（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Pyromancer | 1 | 60 | — | 72 | 4 | -(16 to 25)% to Enemy Fire Resist |
| of the Conflux | 1 | 60 | — | 72 | 4 | -(11 to 15)% to Enemy Elemental And Poison Resists |
| of the Pyromancer | 1 | 60 | — | 72 | 4 | -(9 to 12)% to Enemy Fire Resist |
| of the Manticore | 1 | 60 | — | 72 | 4 | -(16 to 25)% to Enemy Poison Resist |
| of the Frost Wyrm | 1 | 60 | — | 72 | 4 | -(9 to 12)% to Enemy Cold Resist |
| of Zeus | 1 | 60 | — | 72 | 4 | -(16 to 25)% to Enemy Lightning Resist |
| of Zeus | 1 | 60 | — | 72 | 4 | -(9 to 12)% to Enemy Lightning Resist |
| of the Manticore | 1 | 72 | — | 72 | 4 | -(26 to 35)% to Enemy Poison Resist |
| of the Frost Wyrm | 1 | 72 | — | 72 | 4 | -(26 to 35)% to Enemy Cold Resist |
| of Zeus | 1 | 72 | — | 72 | 4 | -(13 to 16)% to Enemy Lightning Resist |

#### Group 62（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Conflux | 1 | 72 | — | 72 | 4 | -(16 to 25)% to Enemy Elemental And Poison Resists |
| of the Frost Wyrm | 1 | 72 | — | 72 | 4 | -(13 to 16)% to Enemy Cold Resist |
| of Zeus | 1 | 72 | — | 72 | 4 | -(26 to 35)% to Enemy Lightning Resist |
| of the Pyromancer | 1 | 72 | — | 72 | 4 | -(26 to 35)% to Enemy Fire Resist |
| of the Manticore | 1 | 72 | — | 72 | 4 | -(13 to 16)% to Enemy Poison Resist |
| of the Pyromancer | 1 | 72 | — | 72 | 4 | -(13 to 16)% to Enemy Fire Resist |
| of Zeus | 1 | 85 | — | 72 | 2 | -(36 to 50)% to Enemy Lightning Resist |
| of the Pyromancer | 1 | 85 | — | 72 | 2 | -(36 to 50)% to Enemy Fire Resist |
| of the Manticore | 1 | 85 | — | 72 | 2 | -(17 to 20)% to Enemy Poison Resist |
| of the Conflux | 1 | 85 | — | 72 | 2 | -(26 to 40)% to Enemy Elemental And Poison Resists |

#### Group 62（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Frost Wyrm | 1 | 85 | — | 72 | 2 | -(36 to 50)% to Enemy Cold Resist |
| of Zeus | 1 | 85 | — | 72 | 2 | -(17 to 20)% to Enemy Lightning Resist |
| of the Frost Wyrm | 1 | 85 | — | 72 | 2 | -(17 to 20)% to Enemy Cold Resist |
| of the Manticore | 1 | 85 | — | 72 | 2 | -(36 to 50)% to Enemy Poison Resist |
| of the Pyromancer | 1 | 85 | — | 72 | 2 | -(17 to 20)% to Enemy Fire Resist |

### Group 63

> 标题补充：75 档 · 18 个部位 · Weapons

适用部位：`Amazon Bow Suffixes` / `Amazon Javelin Suffixes` / `Bow Suffixes` / `Claw Suffixes` / `Crossbow Suffixes` / `Druid Club Suffixes` / `Hand to Hand 1 Suffixes` / `Hand to Hand 2 Suffixes` / `Hand to Hand Suffixes` / `Javelin Suffixes` / `Knuckle Suffixes` / `Necromancer Dagger Suffixes` / `Necromancer Polearm Suffixes` / `Orb Suffixes` / `Scepter Suffixes` / `Sorceress Mana Blade Suffixes` / `Staff Suffixes` / `Wand Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Frost Wyrm | 1 | 42 | 60 | 42 | 4 | +(5 to 10)% to Cold Spell Damage |
| of the Stone Golem | 1 | 42 | 60 | 42 | 4 | +(10 to 15)% to Physical Spell Damage |
| of the Frost Wyrm | 1 | 42 | 60 | 42 | 4 | +(10 to 15)% to Cold Spell Damage |
| of the Pyromancer | 1 | 42 | 60 | 42 | 4 | +(10 to 15)% to Fire Spell Damage |
| of the Beastmaster | 1 | 42 | 60 | 42 | 4 | +(5 to 10)% to Summon Damage |
| of Zeus | 1 | 42 | 60 | 42 | 4 | +(5 to 10)% to Lightning Spell Damage |
| of the Stone Golem | 1 | 42 | 60 | 42 | 4 | +(5 to 10)% to Physical Spell Damage |
| of the Warlock | 1 | 42 | 60 | 42 | 4 | +(5 to 10)% to Magic Spell Damage |
| of the Beastmaster | 1 | 42 | 60 | 42 | 4 | +(10 to 15)% to Summon Damage |
| of the Manticore | 1 | 42 | 60 | 42 | 4 | +(5 to 10)% to Poison Spell Damage |

#### Group 63（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Pyromancer | 1 | 42 | 60 | 42 | 4 | +(5 to 10)% to Fire Spell Damage |
| of the Manticore | 1 | 42 | 60 | 42 | 4 | +(10 to 15)% to Poison Spell Damage |
| of the Warlock | 1 | 42 | 60 | 42 | 4 | +(10 to 15)% to Magic Spell Damage |
| of Zeus | 1 | 42 | 60 | 42 | 4 | +(10 to 15)% to Lightning Spell Damage |
| of the Catalyst | 1 | 42 | 60 | 42 | 4 | +(6 to 10)% to Fire Spell Damage<br>+(6 to 10)% to Lightning Spell Damage<br>+(6 to 10)% to Cold Spell Damage<br>+(6 to 10)% to Poison Spell Damage |
| of the Manticore | 1 | 48 | 72 | 48 | 4 | +(16 to 25)% to Poison Spell Damage |
| of the Stone Golem | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Physical Spell Damage |
| of the Pyromancer | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Fire Spell Damage |
| of the Stone Golem | 1 | 48 | 72 | 48 | 4 | +(16 to 25)% to Physical Spell Damage |
| of the Beastmaster | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Summon Damage |

#### Group 63（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Manticore | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Poison Spell Damage |
| of the Frost Wyrm | 1 | 48 | 72 | 48 | 4 | +(16 to 25)% to Cold Spell Damage |
| of the Pyromancer | 1 | 48 | 72 | 48 | 4 | +(16 to 25)% to Fire Spell Damage |
| of Zeus | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Lightning Spell Damage |
| of the Warlock | 1 | 48 | 72 | 48 | 4 | +(16 to 25)% to Magic Spell Damage |
| of the Catalyst | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Fire Spell Damage<br>+(11 to 15)% to Lightning Spell Damage<br>+(11 to 15)% to Cold Spell Damage<br>+(11 to 15)% to Poison Spell Damage |
| of Zeus | 1 | 48 | 72 | 48 | 4 | +(16 to 25)% to Lightning Spell Damage |
| of the Warlock | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Magic Spell Damage |
| of the Frost Wyrm | 1 | 48 | 72 | 48 | 4 | +(11 to 15)% to Cold Spell Damage |
| of the Beastmaster | 1 | 48 | — | 48 | 4 | +(16 to 25)% to Summon Damage |

#### Group 63（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Manticore | 1 | 60 | — | 72 | 4 | +(26 to 40)% to Poison Spell Damage |
| of the Catalyst | 1 | 60 | — | 72 | 4 | +(16 to 25)% to Fire Spell Damage<br>+(16 to 25)% to Lightning Spell Damage<br>+(16 to 25)% to Cold Spell Damage<br>+(16 to 25)% to Poison Spell Damage |
| of the Manticore | 1 | 60 | 85 | 72 | 4 | +(16 to 20)% to Poison Spell Damage |
| of the Beastmaster | 1 | 60 | — | 72 | 4 | +(26 to 40)% to Summon Damage |
| of the Beastmaster | 1 | 60 | 85 | 72 | 4 | +(16 to 20)% to Summon Damage |
| of the Warlock | 1 | 60 | — | 72 | 4 | +(26 to 40)% to Magic Spell Damage |
| of the Pyromancer | 1 | 60 | — | 72 | 4 | +(26 to 40)% to Fire Spell Damage |
| of the Warlock | 1 | 60 | 85 | 72 | 4 | +(16 to 20)% to Magic Spell Damage |
| of the Frost Wyrm | 1 | 60 | 85 | 72 | 4 | +(16 to 20)% to Cold Spell Damage |
| of the Frost Wyrm | 1 | 60 | — | 72 | 4 | +(26 to 40)% to Cold Spell Damage |

#### Group 63（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Zeus | 1 | 60 | 85 | 72 | 4 | +(16 to 20)% to Lightning Spell Damage |
| of the Stone Golem | 1 | 60 | 85 | 72 | 4 | +(16 to 20)% to Physical Spell Damage |
| of the Pyromancer | 1 | 60 | 85 | 72 | 4 | +(16 to 20)% to Fire Spell Damage |
| of the Stone Golem | 1 | 60 | — | 72 | 4 | +(26 to 40)% to Physical Spell Damage |
| of Zeus | 1 | 60 | — | 72 | 4 | +(26 to 40)% to Lightning Spell Damage |
| of the Warlock | 1 | 72 | — | 72 | 4 | +(21 to 25)% to Magic Spell Damage |
| of Zeus | 1 | 72 | — | 72 | 4 | +(21 to 25)% to Lightning Spell Damage |
| of the Beastmaster | 1 | 72 | — | 72 | 4 | +(21 to 25)% to Summon Damage |
| of Zeus | 1 | 72 | — | 72 | 4 | +(41 to 60)% to Lightning Spell Damage |
| of the Warlock | 1 | 72 | — | 72 | 4 | +(41 to 60)% to Magic Spell Damage |

#### Group 63（表6）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Manticore | 1 | 72 | — | 72 | 4 | +(21 to 25)% to Poison Spell Damage |
| of the Pyromancer | 1 | 72 | — | 72 | 4 | +(21 to 25)% to Fire Spell Damage |
| of the Frost Wyrm | 1 | 72 | — | 72 | 4 | +(41 to 60)% to Cold Spell Damage |
| of the Pyromancer | 1 | 72 | — | 72 | 4 | +(41 to 60)% to Fire Spell Damage |
| of the Frost Wyrm | 1 | 72 | — | 72 | 4 | +(21 to 25)% to Cold Spell Damage |
| of the Beastmaster | 1 | 72 | — | 72 | 4 | +(41 to 60)% to Summon Damage |
| of the Manticore | 1 | 72 | — | 72 | 4 | +(41 to 60)% to Poison Spell Damage |
| of the Stone Golem | 1 | 72 | — | 72 | 4 | +(21 to 25)% to Physical Spell Damage |
| of the Stone Golem | 1 | 72 | — | 72 | 4 | +(41 to 60)% to Physical Spell Damage |
| of the Catalyst | 1 | 72 | — | 72 | 4 | +(26 to 40)% to Fire Spell Damage<br>+(26 to 40)% to Lightning Spell Damage<br>+(26 to 40)% to Cold Spell Damage<br>+(26 to 40)% to Poison Spell Damage |

#### Group 63（表7）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Pyromancer | 1 | 85 | — | 72 | 2 | +(26 to 30)% to Fire Spell Damage |
| of the Manticore | 1 | 85 | — | 72 | 2 | +(61 to 80)% to Poison Spell Damage |
| of the Beastmaster | 1 | 85 | — | 72 | 2 | +(26 to 30)% to Summon Damage |
| of the Catalyst | 1 | 85 | — | 72 | 2 | +(41 to 60)% to Fire Spell Damage<br>+(41 to 60)% to Lightning Spell Damage<br>+(41 to 60)% to Cold Spell Damage<br>+(41 to 60)% to Poison Spell Damage |
| of the Stone Golem | 1 | 85 | — | 72 | 2 | +(26 to 30)% to Physical Spell Damage |
| of Zeus | 1 | 85 | — | 72 | 2 | +(26 to 30)% to Lightning Spell Damage |
| of the Manticore | 1 | 85 | — | 72 | 2 | +(26 to 30)% to Poison Spell Damage |
| of the Frost Wyrm | 1 | 85 | — | 72 | 2 | +(61 to 80)% to Cold Spell Damage |
| of the Warlock | 1 | 85 | — | 72 | 2 | +(26 to 30)% to Magic Spell Damage |
| of the Beastmaster | 1 | 85 | — | 72 | 2 | +(61 to 80)% to Summon Damage |

#### Group 63（表8）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of the Frost Wyrm | 1 | 85 | — | 72 | 2 | +(26 to 30)% to Cold Spell Damage |
| of the Pyromancer | 1 | 85 | — | 72 | 2 | +(61 to 80)% to Fire Spell Damage |
| of the Stone Golem | 1 | 85 | — | 72 | 2 | +(61 to 80)% to Physical Spell Damage |
| of the Warlock | 1 | 85 | — | 72 | 2 | +(61 to 80)% to Magic Spell Damage |
| of Zeus | 1 | 85 | — | 72 | 2 | +(61 to 80)% to Lightning Spell Damage |

### Group 65

> 标题补充：2 档 · 1 个部位 · Armor

适用部位：`Boots Suffixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| of Stamina | 1 | 65 | 80 | 57 | 20 | +(20 to 30) to Vitality<br>+(75 to 150) Maximum Stamina |
| of Endurance | 1 | 80 | — | 65 | 10 | +(31 to 60) to Vitality<br>+(151 to 200) Maximum Stamina |

### Group 101

> 标题补充：40 档 · 20 个部位 · Armor + Other

适用部位：`Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Cloak Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Helm Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Small Charm Prefixes` / `Spirit Crown Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Sturdy | 1 | 1 | 19 | 1 | 28 | +20% Enhanced Defense |
| Blanched | 1 | 1 | 32 | 1 | 8 | +(10 to 40) Defense |
| Stout | 1 | 1 | 20 | 1 | 2 | +(6 to 10) Defense |
| Stout | 1 | 1 | 20 | 1 | 3 | +(4 to 7) Defense |
| Stout | 1 | 1 | 20 | 1 | 5 | +(3 to 5) Defense |
| Sturdy | 1 | 4 | 25 | 3 | 28 | +30% Enhanced Defense |
| Stout | 1 | 7 | 35 | 5 | 5 | +(6 to 10) Defense |
| Stout | 1 | 7 | 35 | 5 | 2 | +(11 to 20) Defense |
| Stout | 1 | 7 | 35 | 5 | 3 | +(8 to 15) Defense |
| Strong | 1 | 9 | 31 | 6 | 28 | +40% Enhanced Defense |

#### Group 101（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Stout | 1 | 12 | 50 | 9 | 2 | +(21 to 30) Defense |
| Stout | 1 | 12 | 50 | 9 | 3 | +(16 to 22) Defense |
| Burly | 1 | 12 | 50 | 9 | 5 | +(11 to 15) Defense |
| Eburin | 1 | 16 | 64 | 12 | 8 | +(41 to 80) Defense |
| Burly | 1 | 17 | 65 | 12 | 2 | +(31 to 40) Defense |
| Stalwart | 1 | 17 | 65 | 12 | 5 | +(16 to 20) Defense |
| Burly | 1 | 17 | 65 | 12 | 3 | +(23 to 30) Defense |
| Glorious | 1 | 19 | 36 | 14 | 28 | +50% Enhanced Defense |
| Stalwart | 1 | 22 | 75 | 16 | 5 | +(21 to 25) Defense |
| Burly | 1 | 22 | 75 | 16 | 2 | +(41 to 50) Defense |

#### Group 101（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Burly | 1 | 22 | 75 | 16 | 3 | +(31 to 37) Defense |
| Blessed | 1 | 25 | 48 | 18 | 28 | +65% Enhanced Defense |
| Stalwart | 1 | 27 | 90 | 20 | 5 | +(26 to 30) Defense |
| Burly | 1 | 27 | 90 | 20 | 2 | +(51 to 60) Defense |
| Stalwart | 1 | 27 | 90 | 20 | 3 | +(38 to 45) Defense |
| Saintly | 1 | 31 | 60 | 23 | 28 | +80% Enhanced Defense |
| Bone | 1 | 32 | — | 24 | 8 | +(81 to 150) Defense |
| Holy | 1 | 36 | 80 | 27 | 28 | +125% Enhanced Defense |
| Awesome | 1 | 48 | — | 32 | 28 | +200% Enhanced Defense |
| Stalwart | 1 | 50 | — | 35 | 3 | +(46 to 60) Defense |

#### Group 101（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Stalwart | 1 | 50 | — | 35 | 2 | +(61 to 80) Defense |
| Stalwart | 1 | 50 | — | 35 | 5 | +(31 to 40) Defense |
| Godly | 1 | 60 | — | 38 | 14 | +300% Enhanced Defense |
| Ivory | 1 | 64 | — | 56 | 4 | +(151 to 250) Defense |
| Stalwart | 1 | 65 | — | 50 | 5 | +(41 to 55) Defense |
| Stalwart | 1 | 65 | — | 50 | 3 | +(61 to 82) Defense |
| Stalwart | 1 | 65 | — | 50 | 2 | +(81 to 110) Defense |
| Stalwart | 1 | 80 | — | 65 | 3 | +(56 to 75) Defense |
| Stalwart | 1 | 80 | — | 65 | 2 | +(83 to 112) Defense |
| Stalwart | 1 | 80 | — | 65 | 1 | +(111 to 150) Defense |

### Group 102

> 标题补充：4 档 · 5 个部位 · Armor + Weapons

适用部位：`Circlet Prefixes` / `Orb Prefixes` / `Sorceress Mana Blade Prefixes` / `Staff Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Devious | 1 | 7 | 40 | 5 | 20 | Magic Damage Reduced by (1 to 5) |
| Blank | 1 | 25 | 65 | 15 | 20 | Magic Damage Reduced by (6 to 10) |
| Null | 1 | 40 | — | 29 | 20 | Magic Damage Reduced by (11 to 15) |
| Antimagic | 1 | 65 | — | 51 | 10 | Magic Damage Reduced by (16 to 30) |

### Group 103

> 标题补充：12 档 · 3 个部位 · Other

适用部位：`Grand Charm Prefixes` / `Large Charm Prefixes` / `Small Charm Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Red | 1 | 4 | 52 | 3 | 2 | +(1 to 3) to Minimum Damage to Attacks |
| Red | 1 | 11 | 55 | 8 | 2 | +(1 to 2) to Minimum Damage to Attacks |
| Red | 1 | 24 | 58 | 16 | 2 | +(1 to 2) to Minimum Damage to Attacks |
| Sanguinary | 1 | 33 | 80 | 25 | 2 | +(3 to 4) to Minimum Damage to Attacks |
| Sanguinary | 1 | 40 | 80 | 32 | 2 | +(4 to 6) to Minimum Damage to Attacks |
| Sanguinary | 1 | 41 | 80 | 33 | 2 | +(2 to 3) to Minimum Damage to Attacks |
| Bloody | 1 | 52 | — | 46 | 2 | +(7 to 9) to Minimum Damage to Attacks |
| Bloody | 1 | 55 | — | 47 | 2 | +(5 to 6) to Minimum Damage to Attacks |
| Bloody | 1 | 58 | — | 50 | 2 | +(3 to 4) to Minimum Damage to Attacks |
| Bloody | 1 | 80 | — | 65 | 1 | +(5 to 7) to Minimum Damage to Attacks |

#### Group 103（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Bloody | 1 | 80 | — | 65 | 1 | +(10 to 15) to Minimum Damage to Attacks |
| Bloody | 1 | 80 | — | 65 | 1 | +(7 to 10) to Minimum Damage to Attacks |

### Group 104

> 标题补充：21 档 · 3 个部位 · Other

适用部位：`Grand Charm Prefixes` / `Large Charm Prefixes` / `Small Charm Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Jagged | 1 | 3 | 50 | 2 | 2 | +(1 to 3) to Maximum Damage to Attacks |
| Jagged | 1 | 10 | 50 | 7 | 3 | +(1 to 2) to Maximum Damage to Attacks |
| Jagged | 1 | 12 | 65 | 10 | 4 | +1 to Maximum Damage to Attacks |
| Jagged | 1 | 20 | 80 | 15 | 3 | +(3 to 4) to Maximum Damage to Attacks |
| Forked | 1 | 25 | 80 | 18 | 2 | +(4 to 6) to Maximum Damage to Attacks |
| Assailant's | 1 | 25 | — | 14 | 2 | +0.125 to Maximum Damage to Attacks (Based on Character Level) |
| Forked | 1 | 30 | 80 | 30 | 4 | +(2 to 3) to Maximum Damage to Attacks |
| Forked | 1 | 35 | — | 22 | 3 | +(5 to 6) to Maximum Damage to Attacks |
| Forked | 1 | 35 | — | 24 | 2 | +(7 to 9) to Maximum Damage to Attacks |
| Assailant's | 1 | 45 | — | 23 | 2 | +0.125 to Maximum Damage to Attacks (Based on Character Level) |

#### Group 104（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Forked | 1 | 50 | — | 35 | 3 | +(7 to 10) to Maximum Damage to Attacks |
| Serrated | 1 | 50 | — | 35 | 2 | +(10 to 13) to Maximum Damage to Attacks |
| Serrated | 1 | 53 | — | 45 | 4 | +(3 to 4) to Maximum Damage to Attacks |
| Assailant's | 1 | 55 | — | 29 | 2 | +0.25 to Maximum Damage to Attacks (Based on Character Level) |
| Serrated | 1 | 65 | — | 51 | 4 | +(5 to 6) to Maximum Damage to Attacks |
| Serrated | 1 | 80 | — | 65 | 2 | +(11 to 14) to Maximum Damage to Attacks |
| Serrated | 1 | 80 | — | 65 | 2 | +(7 to 9) to Maximum Damage to Attacks |
| Serrated | 1 | 80 | — | 65 | 1 | +(14 to 18) to Maximum Damage to Attacks |
| Assailant's |  | 85 | — | 48 | 1 | +0.125 to Maximum Damage to Attacks (Based on Character Level) |
| Assailant's |  | 85 | — | 44 | 1 | +0.375 to Maximum Damage to Attacks (Based on Character Level) |

#### Group 104（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Assailant's |  | 85 | — | 46 | 1 | +0.25 to Maximum Damage to Attacks (Based on Character Level) |

### Group 105

> 标题补充：21 档 · 34 个部位 · Armor + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Jagged | 1 | 1 | 14 | 1 | 42 | +(10 to 20)% Enhanced Damage |
| Puncturing | 1 | 5 | 20 | 1 | 10 | Adds 25%-50% Bleed Damage over %.2f seconds |
| Deadly | 1 | 5 | 20 | 3 | 42 | +(21 to 30)% Enhanced Damage |
| Vicious | 1 | 8 | 26 | 6 | 42 | +(31 to 40)% Enhanced Damage |
| Puncturing | 1 | 10 | 30 | 7 | 10 | Adds 51%-75% Bleed Damage over %.2f seconds |
| Brutal | 1 | 14 | 32 | 10 | 42 | +(41 to 50)% Enhanced Damage |
| Puncturing | 1 | 15 | 40 | 10 | 10 | Adds 76%-100% Bleed Damage over %.2f seconds |
| Massive | 1 | 20 | 39 | 15 | 42 | +(51 to 65)% Enhanced Damage |
| Puncturing | 1 | 21 | 50 | 15 | 10 | Adds 101%-125% Bleed Damage over %.2f seconds |
| Savage | 1 | 26 | 45 | 19 | 42 | +(66 to 80)% Enhanced Damage |

#### Group 105（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Puncturing | 1 | 30 | 60 | 21 | 10 | Adds 126%-200% Bleed Damage over %.2f seconds |
| Merciless | 1 | 32 | 51 | 24 | 42 | +(81 to 100)% Enhanced Damage |
| Ruthless | 1 | 39 | 75 | 33 | 42 | +(101 to 150)% Enhanced Damage |
| Puncturing | 1 | 40 | — | 30 | 10 | Adds 201%-300% Bleed Damage over %.2f seconds |
| Ferocious | 1 | 45 | 90 | 40 | 42 | +(151 to 200)% Enhanced Damage |
| Cruel | 1 | 51 | — | 46 | 21 | +(201 to 300)% Enhanced Damage |
| Puncturing | 1 | 64 | — | 45 | 5 | Adds 301%-400% Bleed Damage over %.2f seconds |
| Bloodlust |  | 75 | — | 50 | 14 | +500% Enhanced Damage<br>+25% Chance of Crushing Blow<br>+25% Deadly Strike |
| Bloodlust | 1 | 90 | — | 60 | 21 | +(301 to 400)% Enhanced Damage |
| Puncturing | 1 | 96 | — | 69 | 2 | Adds 150%-200% Bleed Damage over %.2f seconds |

#### Group 105（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Puncturing | 1 | 96 | — | 69 | 2 | Adds 401%-500% Bleed Damage over %.2f seconds |

### Group 107

> 标题补充：6 档 · 10 个部位 · Armor + Other + Weapons

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Grimoire Prefixes` / `Jewel Prefixes` / `Shield Prefixes` / `Sorceress Mana Blade Prefixes` / `Staff Prefixes` / `Voodoo Heads Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Dun | 1 | 7 | 60 | 5 | 10 | +(10 to 20)% Damage Taken Goes To Mana |
| Vulpine | 1 | 9 | 27 | 6 | 18 | +(10 to 20)% Damage Taken Goes To Mana |
| White | 1 | 18 | 41 | 12 | 18 | +(21 to 40)% Damage Taken Goes To Mana |
| White | 1 | 30 | 90 | 21 | 18 | +(41 to 80)% Damage Taken Goes To Mana |
| White | 1 | 50 | — | 39 | 18 | +(81 to 150)% Damage Taken Goes To Mana |
| White | 1 | 90 | — | 60 | 9 | +(151 to 300)% Damage Taken Goes To Mana |

### Group 108

> 标题补充：3 档 · 2 个部位 · Armor + Other

适用部位：`Boots Prefixes` / `Jewel Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Tireless | 1 | 6 | 27 | 4 | 16 | Heal Stamina Plus +25% |
| Tireless | 1 | 14 | 50 | 10 | 16 | Heal Stamina Plus +50% |
| Brown | 1 | 39 | 60 | 31 | 8 | Heal Stamina Plus +(15 to 30)% |

### Group 109

> 标题补充：21 档 · 10 个部位 · Armor + Other

适用部位：`Amulet Prefixes` / `Belt Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Ring Prefixes` / `Small Charm Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Rugged | 1 | 1 | 50 | 1 | 3 | +(15 to 35) Maximum Stamina |
| Chestnut | 1 | 1 | 25 | 1 | 8 | +(10 to 15) Maximum Stamina |
| Rugged | 1 | 1 | 16 | 1 | 16 | +(20 to 30) Maximum Stamina |
| Rugged | 1 | 1 | 50 | 1 | 3 | +(20 to 50) Maximum Stamina |
| Rugged | 1 | 1 | 50 | 1 | 3 | +(10 to 25) Maximum Stamina |
| Rugged | 1 | 8 | 32 | 6 | 16 | +(31 to 50) Maximum Stamina |
| Vigorous | 1 | 16 | 50 | 12 | 16 | +(51 to 100) Maximum Stamina |
| Maroon | 1 | 17 | 35 | 12 | 8 | +(16 to 30) Maximum Stamina |
| Maroon | 1 | 25 | 50 | 12 | 8 | +(31 to 50) Maximum Stamina |
| Rugged | 1 | 30 | 80 | 15 | 3 | +(36 to 75) Maximum Stamina |

#### Group 109（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Rugged | 1 | 30 | 80 | 15 | 3 | +(51 to 100) Maximum Stamina |
| Vigorous | 1 | 30 | 50 | 21 | 16 | +(25 to 75) Maximum Stamina |
| Rugged | 1 | 30 | 80 | 15 | 3 | +(26 to 50) Maximum Stamina |
| Maroon | 1 | 35 | 70 | 25 | 8 | +(51 to 80) Maximum Stamina |
| Maroon | 1 | 50 | — | 42 | 8 | +(81 to 120) Maximum Stamina |
| Rugged | 1 | 50 | — | 35 | 2 | +(76 to 150) Maximum Stamina |
| Rugged | 1 | 50 | — | 35 | 2 | +(101 to 200) Maximum Stamina |
| Rugged | 1 | 50 | — | 35 | 2 | +(51 to 100) Maximum Stamina |
| Vigorous | 1 | 50 | 90 | 39 | 16 | +(76 to 150) Maximum Stamina |
| Maroon | 1 | 70 | — | 65 | 4 | +(121 to 200) Maximum Stamina |

#### Group 109（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Vigorous | 1 | 90 | — | 60 | 8 | +(151 to 200) Maximum Stamina |

### Group 110

> 标题补充：31 档 · 41 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Amulet Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Jewel Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Large Charm Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Ring Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Small Charm Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Bronze | 1 | 1 | 15 | 1 | 3 | +(4 to 7) to Attack Rating |
| Bronze | 1 | 1 | 15 | 1 | 2 | +(6 to 10) to Attack Rating |
| Bronze | 1 | 1 | 15 | 1 | 5 | +(3 to 5) to Attack Rating |
| Bronze | 1 | 1 | 8 | 1 | 22 | +(10 to 20) to Attack Rating |
| Nickel | 1 | 1 | 25 | 1 | 8 | +0.125 to Maximum Damage to Attacks (Based on Character Level)<br>+(10 to 20) to Attack Rating |
| Iron | 1 | 4 | 12 | 3 | 22 | +(21 to 40) to Attack Rating |
| Bronze | 1 | 7 | 35 | 5 | 3 | +(8 to 15) to Attack Rating |
| Bronze | 1 | 7 | 35 | 5 | 2 | +(11 to 20) to Attack Rating |
| Bronze | 1 | 7 | 35 | 5 | 5 | +(6 to 10) to Attack Rating |
| Steel | 1 | 8 | 17 | 6 | 22 | +(41 to 60) to Attack Rating |

#### Group 110（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Tin | 1 | 8 | 50 | 6 | 8 | +0.25 to Maximum Damage to Attacks (Based on Character Level)<br>+(21 to 40) to Attack Rating |
| Silver | 1 | 12 | 22 | 9 | 22 | +(61 to 80) to Attack Rating |
| Iron | 1 | 15 | 55 | 10 | 2 | +(21 to 50) to Attack Rating |
| Iron | 1 | 15 | 55 | 10 | 5 | +(11 to 25) to Attack Rating |
| Iron | 1 | 15 | 55 | 10 | 3 | +(16 to 37) to Attack Rating |
| Gold | 1 | 17 | 27 | 12 | 22 | +(81 to 100) to Attack Rating |
| Platinum | 1 | 22 | 32 | 16 | 22 | +(101 to 120) to Attack Rating |
| Silver | 1 | 25 | — | 18 | 8 | +0.375 to Maximum Damage to Attacks (Based on Character Level)<br>+(41 to 60) to Attack Rating |
| Meteoric | 1 | 30 | 60 | 25 | 22 | +(121 to 150) to Attack Rating |
| Iron | 1 | 35 | 80 | 20 | 2 | +(51 to 75) to Attack Rating |

#### Group 110（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Iron | 1 | 35 | 80 | 20 | 3 | +(38 to 56) to Attack Rating |
| Steel | 1 | 35 | 80 | 20 | 5 | +(26 to 37) to Attack Rating |
| Argent |  | 44 | — | 36 | 4 | +0.5 to Maximum Damage to Attacks (Based on Character Level)<br>+(61 to 120) to Attack Rating |
| Strange | 1 | 45 | — | 35 | 22 | +(151 to 300) to Attack Rating |
| Steel | 1 | 55 | — | 35 | 5 | +(38 to 75) to Attack Rating |
| Steel | 1 | 55 | — | 35 | 2 | +(76 to 150) to Attack Rating |
| Steel | 1 | 55 | — | 35 | 3 | +(57 to 112) to Attack Rating |
| Weird | 1 | 60 | — | 49 | 11 | +(301 to 450) to Attack Rating |
| Steel | 1 | 80 | — | 65 | 3 | +(76 to 150) to Attack Rating |
| Steel | 1 | 80 | — | 65 | 1 | +(151 to 300) to Attack Rating |

#### Group 110（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Steel | 1 | 80 | — | 65 | 2 | +(113 to 225) to Attack Rating |

### Group 111

> 标题补充：19 档 · 36 个部位 · Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Grand Charm Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Large Charm Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Small Charm Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Sharp | 1 | 5 | 27 | 3 | 35 | +(10 to 20)% Enhanced Damage<br>+(10 to 20) to Attack Rating |
| Fine | 1 | 12 | 38 | 9 | 35 | +(21 to 30)% Enhanced Damage<br>+(21 to 40) to Attack Rating |
| Fine | 1 | 15 | 53 | 7 | 2 | +(1 to 3) to Maximum Damage to Attacks<br>+(10 to 25) to Attack Rating |
| Warrior's | 1 | 19 | 47 | 13 | 35 | +(31 to 40)% Enhanced Damage<br>+(41 to 60) to Attack Rating |
| Soldier's | 1 | 27 | 56 | 19 | 35 | +(41 to 50)% Enhanced Damage<br>+(61 to 80) to Attack Rating |
| Fine | 1 | 28 | 51 | 18 | 3 | +(1 to 2) to Maximum Damage to Attacks<br>+(7 to 15) to Attack Rating |
| Fine | 1 | 34 | — | 22 | 2 | +(4 to 7) to Maximum Damage to Attacks<br>+(26 to 50) to Attack Rating |
| Knight's | 1 | 38 | 63 | 30 | 35 | +(51 to 65)% Enhanced Damage<br>+(81 to 100) to Attack Rating |
| Lord's | 1 | 47 | 69 | 39 | 35 | +(66 to 80)% Enhanced Damage<br>+(101 to 120) to Attack Rating |
| Fine | 1 | 51 | 65 | 37 | 4 | +(1 to 2) to Maximum Damage to Attacks<br>+(5 to 10) to Attack Rating |

#### Group 111（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Sharp | 1 | 51 | — | 37 | 3 | +(3 to 5) to Maximum Damage to Attacks<br>+(16 to 35) to Attack Rating |
| Sharp | 1 | 53 | — | 37 | 1 | +(8 to 10) to Maximum Damage to Attacks<br>+(51 to 75) to Attack Rating |
| King's | 1 | 56 | 80 | 48 | 35 | +(81 to 100)% Enhanced Damage<br>+(121 to 150) to Attack Rating |
| Master's | 1 | 63 | — | 48 | 35 | +(101 to 150)% Enhanced Damage<br>+(151 to 250) to Attack Rating |
| Sharp | 1 | 65 | — | 50 | 2 | +(6 to 7) to Maximum Damage to Attacks<br>+(36 to 50) to Attack Rating |
| Fine | 1 | 65 | — | 51 | 4 | +(3 to 4) to Maximum Damage to Attacks<br>+(11 to 25) to Attack Rating |
| Grandmaster's | 1 | 69 | — | 61 | 35 | +(151 to 200)% Enhanced Damage<br>+(251 to 300) to Attack Rating |
| Fine | 1 | 80 | — | 63 | 2 | +(4 to 5) to Maximum Damage to Attacks<br>+(26 to 35) to Attack Rating |
| Grandmaster's | 1 | 90 | — | 61 | 17 | +(201 to 300)% Enhanced Damage<br>+(301 to 400) to Attack Rating |

### Group 112

> 标题补充：7 档 · 23 个部位 · Armor + Other + Weapons

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Cloak Prefixes` / `Gloves Prefixes` / `Grimoire Prefixes` / `Helm Prefixes` / `Jewel Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Scepter Prefixes` / `Shield Prefixes` / `Sorceress Mana Blade Prefixes` / `Spirit Crown Prefixes` / `Staff Prefixes` / `Voodoo Heads Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Bright | 1 | 1 | 50 | 1 | 8 | +0.5 to Attack Rating (Based on Character Level)<br>+1 to Light Radius |
| Glimmering | 1 | 1 | 10 | 1 | 14 | +0.25 to Attack Rating (Based on Character Level)<br>+1 to Light Radius |
| Glowing | 1 | 6 | 15 | 4 | 14 | +0.5 to Attack Rating (Based on Character Level)<br>+2 to Light Radius |
| Glowing | 1 | 15 | 50 | 8 | 14 | +0.5 to Attack Rating (Based on Character Level)<br>+(3 to 6) to Light Radius |
| Glowing | 1 | 30 | 90 | 21 | 14 | +1 to Attack Rating (Based on Character Level)<br>+(7 to 12) to Light Radius |
| Glowing | 1 | 50 | — | 39 | 14 | +1 to Attack Rating (Based on Character Level)<br>+(13 to 20) to Light Radius |
| Glowing | 1 | 90 | — | 60 | 7 | +1 to Attack Rating (Based on Character Level)<br>+(21 to 30) to Light Radius |

### Group 114

> 标题补充：6 档 · 7 个部位 · Armor + Other + Weapons

适用部位：`Amulet Prefixes` / `Circlet Prefixes` / `Jewel Prefixes` / `Ring Prefixes` / `Sorceress Mana Blade Prefixes` / `Staff Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Felicitous | 1 | 5 | 15 | 3 | 18 | +(5 to 12)% Better Chance of Getting Magic Items |
| Fortuitous | 1 | 12 | 30 | 8 | 18 | +(13 to 20)% Better Chance of Getting Magic Items |
| Emerald | 1 | 16 | 80 | 12 | 10 | +(10 to 30)% Better Chance of Getting Magic Items |
| Fortuitous | 1 | 30 | 90 | 21 | 18 | +(21 to 40)% Better Chance of Getting Magic Items |
| Fortuitous | 1 | 50 | — | 39 | 18 | +(41 to 80)% Better Chance of Getting Magic Items |
| Fortuitous | 1 | 90 | — | 60 | 9 | +(81 to 150)% Better Chance of Getting Magic Items |

### Group 115

> 标题补充：29 档 · 25 个部位 · Armor + Other + Weapons

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Cloak Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Helm Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Small Charm Prefixes` / `Sorceress Mana Blade Prefixes` / `Spirit Crown Prefixes` / `Staff Prefixes` / `Voodoo Heads Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Lizard's | 1 | 1 | 25 | 1 | 6 | +(1 to 4) to Mana |
| Lizard's | 1 | 1 | 25 | 1 | 4 | +(2 to 7) to Mana |
| Lizard's | 1 | 1 | 25 | 1 | 3 | +(3 to 10) to Mana |
| Zircon | 1 | 1 | 45 | 1 | 10 | +(3 to 16) to Mana |
| Lizard's | 1 | 3 | 14 | 2 | 20 | +(3 to 5) to Mana |
| Snake's | 1 | 6 | 20 | 4 | 20 | +(5 to 10) to Mana |
| Lizard's | 1 | 7 | 40 | 5 | 6 | +(5 to 10) to Mana |
| Lizard's | 1 | 7 | 40 | 5 | 4 | +(8 to 10) to Mana |
| Lizard's | 1 | 7 | 40 | 5 | 3 | +(11 to 20) to Mana |
| Serpent's | 1 | 14 | 24 | 10 | 20 | +(11 to 25) to Mana |

#### Group 115（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Snake's | 1 | 20 | 50 | 14 | 3 | +(21 to 25) to Mana |
| Snake's | 1 | 20 | 50 | 14 | 6 | +(11 to 12) to Mana |
| Lizard's | 1 | 20 | 50 | 14 | 4 | +(11 to 14) to Mana |
| Drake's | 1 | 20 | 30 | 15 | 20 | +(26 to 40) to Mana |
| Dragon's | 1 | 24 | 45 | 18 | 20 | +(41 to 60) to Mana |
| Jacinth | 1 | 28 | 70 | 21 | 10 | +(17 to 32) to Mana |
| Wyrm's | 1 | 30 | 70 | 22 | 20 | +(61 to 80) to Mana |
| Serpent's | 1 | 35 | 65 | 22 | 6 | +(13 to 15) to Mana |
| Snake's | 1 | 35 | 65 | 22 | 4 | +(19 to 26) to Mana |
| Snake's | 1 | 35 | 65 | 22 | 3 | +(26 to 30) to Mana |

#### Group 115（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Great Wyrm's | 1 | 37 | — | 29 | 20 | +(81 to 120) to Mana |
| Turquoise | 1 | 45 | — | 37 | 5 | +(33 to 64) to Mana |
| Bahamut's | 1 | 45 | — | 37 | 10 | +(121 to 250) to Mana |
| Serpent's | 1 | 50 | — | 35 | 3 | +(36 to 40) to Mana |
| Serpent's | 1 | 50 | — | 35 | 4 | +(27 to 33) to Mana |
| Serpent's | 1 | 50 | — | 35 | 6 | +(16 to 20) to Mana |
| Serpent's | 1 | 65 | — | 50 | 3 | +(21 to 25) to Mana |
| Serpent's | 1 | 65 | — | 50 | 2 | +(34 to 40) to Mana |
| Serpent's | 1 | 65 | — | 50 | 2 | +(41 to 50) to Mana |

### Group 116

> 标题补充：21 档 · 12 个部位 · Armor + Other

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Circlet Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Ring Prefixes` / `Shield Prefixes` / `Small Charm Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shimmering | 1 | 6 | 28 | 4 | 28 | All Resists +(3 to 14) |
| Shimmering | 1 | 6 | 28 | 4 | 22 | All Resists +(3 to 7) |
| Shimmering | 1 | 8 | 80 | 6 | 2 | All Resists +(7 to 9) |
| Shimmering | 1 | 15 | 80 | 25 | 2 | All Resists +(2 to 4) |
| Shimmering | 1 | 16 | 60 | 12 | 8 | All Resists +(5 to 10) |
| Shimmering | 1 | 17 | 80 | 12 | 2 | All Resists +(4 to 5) |
| Rainbow | 1 | 18 | 39 | 13 | 22 | All Resists +(8 to 15) |
| Rainbow | 1 | 18 | 39 | 13 | 28 | All Resists +(15 to 30) |
| Scintillating | 1 | 28 | 60 | 21 | 28 | All Resists +(31 to 40) |
| Scintillating | 1 | 28 | 60 | 21 | 22 | All Resists +(16 to 20) |

#### Group 116（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shimmering |  | 33 | — | 25 | 2 | All Resists +(7 to 8) |
| Scintillating | 1 | 34 | — | 26 | 4 | All Resists +(11 to 15) |
| Shimmering |  | 34 | — | 26 | 2 | All Resists +(9 to 10) |
| Shimmering |  | 35 | — | 27 | 2 | All Resists +(13 to 15) |
| Prismatic | 1 | 39 | — | 31 | 22 | All Resists +(21 to 30) |
| Prismatic | 1 | 39 | — | 31 | 28 | All Resists +(41 to 50) |
| Chromatic | 1 | 50 | — | 42 | 11 | All Resists +(31 to 40) |
| Chromatic | 1 | 50 | — | 42 | 14 | All Resists +(51 to 80) |
| Shimmering | 1 | 60 | — | 45 | 1 | All Resists +(10 to 12) |
| Shimmering | 1 | 60 | — | 45 | 1 | All Resists +(4 to 6) |

#### Group 116（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shimmering | 1 | 60 | — | 45 | 1 | All Resists +(6 to 8) |

### Group 117

> 标题补充：24 档 · 22 个部位 · Armor + Other

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Cloak Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Helm Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Small Charm Prefixes` / `Spirit Crown Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Azure | 1 | 1 | 35 | 1 | 2 | Cold Resist +(5 to 10)% |
| Azure | 1 | 1 | 35 | 1 | 2 | Cold Resist +(4 to 7)% |
| Azure | 1 | 1 | 35 | 1 | 2 | Cold Resist +(7 to 15)% |
| Beryl | 1 | 2 | 50 | 1 | 10 | Poison Resist +(10 to 20)% |
| Garnet | 1 | 2 | 50 | 1 | 10 | Fire Resist +(10 to 20)% |
| Camphor | 1 | 2 | 50 | 1 | 10 | Lightning Resist +(10 to 20)% |
| Lapis Lazuli | 1 | 2 | 50 | 1 | 10 | Cold Resist +(10 to 20)% |
| Azure | 1 | 5 | 30 | 3 | 18 | Cold Resist +(5 to 10)% |
| Lapis | 1 | 15 | 60 | 7 | 2 | Cold Resist +(16 to 20)% |
| Lapis | 1 | 15 | 45 | 9 | 18 | Cold Resist +(11 to 25)% |

#### Group 117（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Lapis | 1 | 15 | 60 | 7 | 2 | Cold Resist +(11 to 15)% |
| Lapis | 1 | 15 | 60 | 7 | 2 | Cold Resist +(8 to 10)% |
| Ruby | 1 | 18 | — | 13 | 5 | Fire Resist +(21 to 40)% |
| Sapphire | 1 | 19 | — | 14 | 5 | Cold Resist +(21 to 40)% |
| Jade | 1 | 19 | — | 14 | 5 | Poison Resist +(21 to 40)% |
| Ambergris | 1 | 19 | — | 14 | 5 | Lightning Resist +(21 to 40)% |
| Cobalt | 1 | 35 | — | 22 | 2 | Cold Resist +(16 to 18)% |
| Cobalt | 1 | 35 | — | 24 | 18 | Cold Resist +(26 to 40)% |
| Cobalt | 1 | 35 | — | 22 | 2 | Cold Resist +(21 to 25)% |
| Cobalt | 1 | 35 | — | 22 | 2 | Cold Resist +(11 to 12)% |

#### Group 117（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Sapphire | 1 | 60 | — | 45 | 1 | Cold Resist +(26 to 30)% |
| Sapphire | 1 | 60 | — | 45 | 1 | Cold Resist +(13 to 14)% |
| Sapphire | 1 | 60 | — | 43 | 9 | Cold Resist +(41 to 60)% |
| Sapphire | 1 | 60 | — | 45 | 1 | Cold Resist +(19 to 22)% |

### Group 118

> 标题补充：18 档 · 21 个部位 · Armor + Other

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Cloak Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Helm Prefixes` / `Large Charm Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Small Charm Prefixes` / `Spirit Crown Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Crimson | 1 | 1 | 35 | 1 | 2 | Fire Resist +(4 to 7)% |
| Crimson | 1 | 1 | 35 | 1 | 2 | Fire Resist +(7 to 15)% |
| Crimson | 1 | 1 | 35 | 1 | 2 | Fire Resist +(5 to 10)% |
| Crimson | 1 | 5 | 30 | 3 | 18 | Fire Resist +(5 to 10)% |
| Russet | 1 | 15 | 60 | 7 | 2 | Fire Resist +(16 to 20)% |
| Russet | 1 | 15 | 60 | 7 | 2 | Fire Resist +(8 to 10)% |
| Russet | 1 | 15 | 60 | 7 | 2 | Fire Resist +(11 to 15)% |
| Russet | 1 | 15 | 45 | 9 | 18 | Fire Resist +(11 to 25)% |
| Garnet | 1 | 35 | — | 22 | 2 | Fire Resist +(16 to 18)% |
| Garnet | 1 | 35 | — | 24 | 18 | Fire Resist +(26 to 40)% |

#### Group 118（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Garnet | 1 | 35 | — | 22 | 2 | Fire Resist +(21 to 25)% |
| Garnet | 1 | 35 | — | 22 | 2 | Fire Resist +(11 to 12)% |
| Ruby | 1 | 60 | — | 43 | 9 | Fire Resist +(41 to 60)% |
| Ruby | 1 | 60 | — | 45 | 1 | Fire Resist +(19 to 22)% |
| Ruby | 1 | 60 | — | 45 | 1 | Fire Resist +(13 to 14)% |
| Magical | 1 | 60 | — | 49 | 8 | Magic Resist +(4 to 7)% |
| Ruby | 1 | 60 | — | 45 | 1 | Fire Resist +(26 to 30)% |
| Illustrious | 1 | 90 | — | 65 | 4 | Magic Resist +(8 to 15)% |

### Group 119

> 标题补充：16 档 · 21 个部位 · Armor + Other

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Cloak Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Helm Prefixes` / `Large Charm Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Small Charm Prefixes` / `Spirit Crown Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Tangerine | 1 | 1 | 35 | 1 | 2 | Lightning Resist +(5 to 10)% |
| Tangerine | 1 | 1 | 35 | 1 | 2 | Lightning Resist +(4 to 7)% |
| Tangerine | 1 | 1 | 35 | 1 | 2 | Lightning Resist +(7 to 15)% |
| Tangerine | 1 | 5 | 30 | 3 | 18 | Lightning Resist +(5 to 10)% |
| Ocher | 1 | 15 | 60 | 7 | 2 | Lightning Resist +(11 to 15)% |
| Ocher | 1 | 15 | 45 | 9 | 18 | Lightning Resist +(11 to 25)% |
| Ocher | 1 | 15 | 60 | 7 | 2 | Lightning Resist +(16 to 20)% |
| Ocher | 1 | 15 | 60 | 7 | 2 | Lightning Resist +(8 to 10)% |
| Coral | 1 | 35 | — | 22 | 2 | Lightning Resist +(16 to 18)% |
| Coral | 1 | 35 | — | 24 | 18 | Lightning Resist +(26 to 40)% |

#### Group 119（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Coral | 1 | 35 | — | 22 | 2 | Lightning Resist +(11 to 12)% |
| Coral | 1 | 35 | — | 22 | 2 | Lightning Resist +(21 to 25)% |
| Amber | 1 | 60 | — | 45 | 1 | Lightning Resist +(26 to 30)% |
| Amber | 1 | 60 | — | 45 | 1 | Lightning Resist +(19 to 22)% |
| Amber | 1 | 60 | — | 45 | 1 | Lightning Resist +(13 to 14)% |
| Amber | 1 | 60 | — | 43 | 9 | Lightning Resist +(41 to 60)% |

### Group 120

> 标题补充：16 档 · 21 个部位 · Armor + Other

适用部位：`Amulet Prefixes` / `Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Circlet Prefixes` / `Cloak Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Helm Prefixes` / `Large Charm Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Small Charm Prefixes` / `Spirit Crown Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Beryl | 1 | 1 | 35 | 1 | 2 | Poison Resist +(5 to 10)% |
| Beryl | 1 | 1 | 35 | 1 | 2 | Poison Resist +(7 to 15)% |
| Beryl | 1 | 1 | 35 | 1 | 2 | Poison Resist +(4 to 7)% |
| Beryl | 1 | 5 | 30 | 3 | 18 | Poison Resist +(5 to 10)% |
| Viridian | 1 | 15 | 45 | 9 | 18 | Poison Resist +(11 to 25)% |
| Viridian | 1 | 15 | 60 | 7 | 2 | Poison Resist +(11 to 15)% |
| Viridian | 1 | 15 | 60 | 7 | 2 | Poison Resist +(16 to 20)% |
| Viridian | 1 | 15 | 60 | 7 | 2 | Poison Resist +(8 to 10)% |
| Jade | 1 | 35 | — | 22 | 2 | Poison Resist +(16 to 18)% |
| Jade | 1 | 35 | — | 24 | 18 | Poison Resist +(26 to 40)% |

#### Group 120（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Jade | 1 | 35 | — | 22 | 2 | Poison Resist +(11 to 12)% |
| Jade | 1 | 35 | — | 22 | 2 | Poison Resist +(21 to 25)% |
| Emerald | 1 | 60 | — | 43 | 9 | Poison Resist +(41 to 60)% |
| Emerald | 1 | 60 | — | 45 | 1 | Poison Resist +(19 to 22)% |
| Emerald | 1 | 60 | — | 45 | 1 | Poison Resist +(13 to 14)% |
| Emerald | 1 | 60 | — | 45 | 1 | Poison Resist +(26 to 30)% |

### Group 121

> 标题补充：6 档 · 39 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Jewel Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Ring Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Staff Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Triumphant | 1 | 3 | 20 | 2 | 18 | +1 to Mana after each Kill |
| Victorious | 1 | 17 | 40 | 12 | 18 | +(2 to 4) to Mana after each Kill |
| Aureolin | 1 | 22 | 70 | 16 | 10 | +(4 to 12) to Mana after each Kill |
| Champion's | 1 | 30 | 60 | 20 | 9 | +(5 to 10) to Mana after each Kill |
| Champion's | 1 | 50 | 90 | 39 | 6 | +(11 to 20) to Mana after each Kill |
| Champion's | 1 | 90 | — | 60 | 3 | +(21 to 40) to Mana after each Kill |

### Group 122

> 标题补充：6 档 · 52 个部位 · Armor + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Any Shield Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Auric Shields Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Belt Prefixes` / `Blunt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Cloak Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Gloves Prefixes` / `Grimoire Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Helm Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Paladin Sword Prefixes` / `Pelt Prefixes` / `Polearm Prefixes` / `Primal Helm Prefixes` / `Robe Prefixes` / `Scepter Prefixes` / `Shield Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Spirit Crown Prefixes` / `Staff Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes` / `Voodoo Heads Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Jeweler's |  | 39 | — | 27 | 20 | Socketed (3) |
| Jeweler's |  | 50 | — | 37 | 10 | Socketed (4) |
| Mechanist's | 1 | 52 | — | 47 | 16 | Socketed (2) |
| Mechanist's | 1 | 52 | — | 47 | 16 | Socketed (3) |
| Jeweler's |  | 61 | — | 47 | 16 | Socketed (5) |
| Jeweler's |  | 72 | — | 57 | 12 | Socketed (6) |

### Group 123

> 标题补充：7 档 · 35 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Jewel Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Assamic | 1 | 1 | 20 | 1 | 14 | +(25 to 50)% Damage to Demons<br>+(25 to 50) to Attack Rating against Demons |
| Arcadian | 1 | 15 | 30 | 11 | 14 | +(51 to 100)% Damage to Demons<br>+(51 to 100) to Attack Rating against Demons |
| Diamond | 1 | 16 | 80 | 19 | 8 | +(50 to 75)% Damage to Demons<br>+(50 to 75) to Attack Rating against Demons |
| Unearthly | 1 | 25 | 40 | 18 | 14 | +(101 to 150)% Damage to Demons<br>+(101 to 150) to Attack Rating against Demons |
| Astral | 1 | 35 | — | 27 | 14 | +(151 to 250)% Damage to Demons<br>+(151 to 250) to Attack Rating against Demons |
| Elysian | 1 | 45 | — | 37 | 7 | +(256 to 500)% Damage to Demons<br>+(256 to 500) to Attack Rating against Demons |
| Diamond | 1 | 65 | — | 51 | 4 | +(76 to 150)% Damage to Demons<br>+(76 to 150) to Attack Rating against Demons |

### Group 124

> 标题补充：5 档 · 34 个部位 · Armor + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Consecrated | 1 | 1 | 20 | 1 | 14 | +(25 to 50)% Damage to Undead<br>+(25 to 50) to Attack Rating against Undead |
| Pure | 1 | 15 | 30 | 11 | 14 | +(51 to 100)% Damage to Undead<br>+(51 to 100) to Attack Rating against Undead |
| Sacred | 1 | 25 | 40 | 18 | 14 | +(101 to 150)% Damage to Undead<br>+(101 to 150) to Attack Rating against Undead |
| Hallowed | 1 | 35 | — | 27 | 14 | +(151 to 250)% Damage to Undead<br>+(151 to 250) to Attack Rating against Undead |
| Divine | 1 | 45 | — | 37 | 7 | +(256 to 500)% Damage to Undead<br>+(256 to 500) to Attack Rating against Undead |

### Group 125

> 标题补充：232 档 · 52 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Amulet Prefixes` / `Any Shield Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Auric Shields Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Body Armor Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Cloak Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Gloves Prefixes` / `Grand Charm Prefixes` / `Grimoire Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Jewel Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Large Charm Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Pelt Prefixes` / `Polearm Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Scepter Prefixes` / `Shield Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Spirit Crown Prefixes` / `Staff Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes` / `Voodoo Heads Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Lion Branded | 1 | 20 | 60 | 15 | 17 | +1 to Combat Skills (Paladin Only) |
| Acrobat's | 1 | 20 | 60 | 15 | 17 | +1 to Passive and Magic Skills (Amazon Only) |
| Shogukusha's | 1 | 20 | 60 | 15 | 17 | +1 to Martial Arts (Assassin Only) |
| Apprentice's | 1 | 20 | 60 | 15 | 17 | +1 to Eldritch Skills (Warlock Only) |
| Fungal | 1 | 20 | 60 | 15 | 17 | +1 to Poison and Bone Skills (Necromancer Only) |
| Mentalist's | 1 | 20 | 60 | 15 | 17 | +1 to Shadow Disciplines (Assassin Only) |
| Sounding | 1 | 20 | 60 | 15 | 17 | +1 to Warcries (Barbarian Only) |
| Expert's | 1 | 20 | 60 | 15 | 17 | +1 to Combat Skills (Barbarian Only) |
| Spiritual | 1 | 20 | 60 | 15 | 17 | +1 to Shape Shifting Skills (Druid Only) |
| Trainer's | 1 | 20 | 60 | 15 | 17 | +1 to Summoning Skills (Druid Only) |

#### Group 125（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Fletcher's | 1 | 20 | 60 | 15 | 17 | +1 to Bow and Crossbow Skills (Amazon Only) |
| Captain's | 1 | 20 | 60 | 15 | 17 | +1 to Offensive Auras (Paladin Only) |
| Chilling | 1 | 20 | 60 | 15 | 17 | +1 to Cold Skills (Sorceress Only) |
| Graverobber's | 1 | 20 | 60 | 15 | 17 | +1 to Summoning Skills (Necromancer Only) |
| Burning | 1 | 20 | 60 | 15 | 17 | +1 to Fire Skills (Sorceress Only) |
| Nature's | 1 | 20 | 60 | 15 | 17 | +1 to Elemental Skills (Druid Only) |
| Hexing | 1 | 20 | 60 | 15 | 17 | +1 to Curses (Necromancer Only) |
| Entrapping | 1 | 20 | 60 | 15 | 17 | +1 to Traps (Assassin Only) |
| Fanatic | 1 | 20 | 60 | 15 | 17 | +1 to Masteries (Barbarian Only) |
| Preserver's | 1 | 20 | 60 | 15 | 17 | +1 to Defensive Auras (Paladin Only) |

#### Group 125（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Harpoonist's | 1 | 20 | 60 | 15 | 17 | +1 to Javelin and Spear Skills (Amazon Only) |
| Sparking | 1 | 20 | 60 | 15 | 17 | +1 to Lightning Skills (Sorceress Only) |
| Apprentice's | 1 | 20 | 60 | 15 | 17 | +1 to Demon Skills (Warlock Only) |
| Apprentice's | 1 | 20 | 60 | 15 | 17 | +1 to Chaos Skills (Warlock Only) |
| Maiden's | 1 | 30 | 90 | 22 | 22 | +1 to Amazon Skill Levels |
| Summoner's | 1 | 30 | 90 | 22 | 22 | +1 to Necromancer Skill Levels |
| Shaman's | 1 | 30 | 90 | 22 | 22 | +1 to Druid Skill Levels |
| Slayer's | 1 | 30 | 90 | 22 | 22 | +1 to Barbarian Skill Levels |
| Apprentice's | 1 | 30 | 90 | 22 | 22 | +1 to Warlock Skills |
| Monk's | 1 | 30 | 90 | 22 | 22 | +1 to Paladin Skill Levels |

#### Group 125（表4）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Magekiller's | 1 | 30 | 90 | 22 | 22 | +1 to Assassin Skill Levels |
| Angel's | 1 | 30 | 90 | 22 | 22 | +1 to Sorceress Skill Levels |
| Angel's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Cold Skills (Sorceress Only)<br>+1 to Sorceress Skill Levels |
| Summoner's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Curses (Necromancer Only)<br>+1 to Necromancer Skill Levels |
| Angel's | 1 | 36 | 90 | 30 | 16 | +1 to Sorceress Skill Levels |
| Monk's | 1 | 36 | 90 | 30 | 8 | +1 to Paladin Skill Levels |
| Slayer's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Warcries (Barbarian Only)<br>+1 to Barbarian Skill Levels |
| Shaman's | 1 | 36 | 90 | 30 | 16 | +1 to Druid Skill Levels |
| Monk's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Offensive Auras (Paladin Only)<br>+1 to Paladin Skill Levels |
| Magekiller's | 1 | 36 | 90 | 30 | 8 | +1 to Assassin Skill Levels |

#### Group 125（表5）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shaman's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Summoning Skills (Druid Only)<br>+1 to Druid Skill Levels |
| Magekiller's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Traps (Assassin Only)<br>+1 to Assassin Skill Levels |
| Shaman's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Shape Shifting Skills (Druid Only)<br>+1 to Druid Skill Levels |
| Apprentice's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Demon Skills (Warlock Only)<br>+1 to Warlock Skills |
| Maiden's | 1 | 36 | 90 | 30 | 16 | +1 to Amazon Skill Levels |
| Angel's | 1 | 36 | 90 | 30 | 8 | +1 to Sorceress Skill Levels |
| Slayer's | 1 | 36 | 90 | 30 | 8 | +1 to Barbarian Skill Levels |
| Summoner's | 1 | 36 | 90 | 30 | 8 | +1 to Necromancer Skill Levels |
| Summoner's | 1 | 36 | 90 | 30 | 16 | +1 to Necromancer Skill Levels |
| Monk's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Defensive Auras (Paladin Only)<br>+1 to Paladin Skill Levels |

#### Group 125（表6）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Angel's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Fire Skills (Sorceress Only)<br>+1 to Sorceress Skill Levels |
| Angel's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Lightning Skills (Sorceress Only)<br>+1 to Sorceress Skill Levels |
| Magekiller's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Martial Arts (Assassin Only)<br>+1 to Assassin Skill Levels |
| Maiden's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Javelin and Spear Skills (Amazon Only)<br>+1 to Amazon Skill Levels |
| Magekiller's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Shadow Disciplines (Assassin Only)<br>+1 to Assassin Skill Levels |
| Maiden's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Bow and Crossbow Skills (Amazon Only)<br>+1 to Amazon Skill Levels |
| Monk's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Combat Skills (Paladin Only)<br>+1 to Paladin Skill Levels |
| Maiden's | 1 | 36 | 90 | 30 | 8 | +1 to Amazon Skill Levels |
| Apprentice's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Eldritch Skills (Warlock Only)<br>+1 to Warlock Skills |
| Slayer's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Masteries (Barbarian Only)<br>+1 to Barbarian Skill Levels |

#### Group 125（表7）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Summoner's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Summoning Skills (Necromancer Only)<br>+1 to Necromancer Skill Levels |
| Shaman's | 1 | 36 | 90 | 30 | 8 | +1 to Druid Skill Levels |
| Slayer's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Combat Skills (Barbarian Only)<br>+1 to Barbarian Skill Levels |
| Magekiller's | 1 | 36 | 90 | 30 | 16 | +1 to Assassin Skill Levels |
| Slayer's | 1 | 36 | 90 | 30 | 16 | +1 to Barbarian Skill Levels |
| Apprentice's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Chaos Skills (Warlock Only)<br>+1 to Warlock Skills |
| Maiden's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Passive and Magic Skills (Amazon Only)<br>+1 to Amazon Skill Levels |
| Summoner's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Poison and Bone Skills (Necromancer Only)<br>+1 to Necromancer Skill Levels |
| Apprentice's | 1 | 36 | 90 | 30 | 8 | +1 to Warlock Skills |
| Monk's | 1 | 36 | 90 | 30 | 16 | +1 to Paladin Skill Levels |

#### Group 125（表8）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shaman's | 1 | 36 | — | 30 | 2 | +(1 to 2) to Elemental Skills (Druid Only)<br>+1 to Druid Skill Levels |
| Apprentice's | 1 | 36 | 90 | 30 | 16 | +1 to Warlock Skills |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Druid Skill (Druid Only) |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Paladin Skill (Paladin Only) |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Necromancer Skill (Necromancer Only) |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Amazon Skill (Amazon Only) |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Barbarian Skill (Barbarian Only) |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Sorceress Skill (Sorceress Only) |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Assassin Skill (Assassin Only) |
| Skillful | 1 | 38 | — | 1 | 2 | +3 To Random Warlock Skill (Warlock Only) |

#### Group 125（表9）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Death Master's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Chaos Skills (Warlock Only) |
| Gymnast's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Passive and Magic Skills (Amazon Only) |
| Hawk Branded | 1 | 40 | — | 30 | 17 | +(2 to 3) to Combat Skills (Paladin Only) |
| Death Master's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Demon Skills (Warlock Only) |
| Commander's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Offensive Auras (Paladin Only) |
| Death Master's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Eldritch Skills (Warlock Only) |
| Veteran's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Combat Skills (Barbarian Only) |
| Blazing | 1 | 40 | — | 30 | 17 | +(2 to 3) to Fire Skills (Sorceress Only) |
| Psychic | 1 | 40 | — | 30 | 17 | +(2 to 3) to Shadow Disciplines (Assassin Only) |
| Spearmaiden's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Javelin and Spear Skills (Amazon Only) |

#### Group 125（表10）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Trickster's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Traps (Assassin Only) |
| Bowyer's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Bow and Crossbow Skills (Amazon Only) |
| Caretaker's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Summoning Skills (Druid Only) |
| Sensei's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Martial Arts (Assassin Only) |
| Terra's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Elemental Skills (Druid Only) |
| Freezing | 1 | 40 | — | 30 | 17 | +(2 to 3) to Cold Skills (Sorceress Only) |
| Feral | 1 | 40 | — | 30 | 17 | +(2 to 3) to Shape Shifting Skills (Druid Only) |
| Warder's | 1 | 40 | — | 30 | 17 | +(2 to 3) to Defensive Auras (Paladin Only) |
| Resonant | 1 | 40 | — | 30 | 17 | +(2 to 3) to Warcries (Barbarian Only) |
| Noxious | 1 | 40 | — | 30 | 17 | +(2 to 3) to Poison and Bone Skills (Necromancer Only) |

#### Group 125（表11）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Vodoun | 1 | 40 | — | 30 | 17 | +(2 to 3) to Summoning Skills (Necromancer Only) |
| Raging | 1 | 40 | — | 30 | 17 | +(2 to 3) to Masteries (Barbarian Only) |
| Blighting | 1 | 40 | — | 30 | 17 | +(2 to 3) to Curses (Necromancer Only) |
| Charged | 1 | 40 | — | 30 | 17 | +(2 to 3) to Lightning Skills (Sorceress Only) |
| Apprentice's | 1 | 50 | — | 42 | 2 | +1 to Demon Skills (Warlock Only) |
| Apprentice's | 1 | 50 | — | 42 | 2 | +1 to Chaos Skills (Warlock Only) |
| Acrobat's | 1 | 50 | — | 42 | 2 | +1 to Passive and Magic Skills (Amazon Only) |
| Necromancer's | 1 | 50 | — | 42 | 15 | +2 to Necromancer Skill Levels |
| Lion Branded | 1 | 50 | — | 42 | 2 | +1 to Combat Skills (Paladin Only) |
| Nature's | 1 | 50 | — | 42 | 2 | +1 to Elemental Skills (Druid Only) |

#### Group 125（表12）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Chilling | 1 | 50 | — | 42 | 2 | +1 to Cold Skills (Sorceress Only) |
| Berserker's | 1 | 50 | — | 42 | 15 | +2 to Barbarian Skill Levels |
| Valkyrie's | 1 | 50 | — | 42 | 11 | +2 to Amazon Skill Levels |
| Fletcher's | 1 | 50 | — | 42 | 2 | +1 to Bow and Crossbow Skills (Amazon Only) |
| Preserver's | 1 | 50 | — | 42 | 2 | +1 to Defensive Auras (Paladin Only) |
| Captain's | 1 | 50 | — | 42 | 2 | +1 to Offensive Auras (Paladin Only) |
| Sounding | 1 | 50 | — | 42 | 2 | +1 to Warcries (Barbarian Only) |
| Harpoonist's | 1 | 50 | — | 42 | 2 | +1 to Javelin and Spear Skills (Amazon Only) |
| Hierophant's | 1 | 50 | — | 42 | 15 | +2 to Druid Skill Levels |
| Spiritual | 1 | 50 | — | 42 | 2 | +1 to Shape Shifting Skills (Druid Only) |

#### Group 125（表13）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Trainer's | 1 | 50 | — | 42 | 2 | +1 to Summoning Skills (Druid Only) |
| Priest's | 1 | 50 | — | 42 | 15 | +2 to Paladin Skill Levels |
| Shogukusha's | 1 | 50 | — | 42 | 2 | +1 to Martial Arts (Assassin Only) |
| Entrapping | 1 | 50 | — | 42 | 2 | +1 to Traps (Assassin Only) |
| Graverobber's | 1 | 50 | — | 42 | 2 | +1 to Summoning Skills (Necromancer Only) |
| Arch-Angel's | 1 | 50 | — | 42 | 15 | +2 to Sorceress Skill Levels |
| Mentalist's | 1 | 50 | — | 42 | 2 | +1 to Shadow Disciplines (Assassin Only) |
| Witch-hunter's | 1 | 50 | — | 42 | 15 | +2 to Assassin Skill Levels |
| Expert's | 1 | 50 | — | 42 | 2 | +1 to Combat Skills (Barbarian Only) |
| Death Master's | 1 | 50 | — | 42 | 15 | +2 to Warlock Skills |

#### Group 125（表14）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Hexing | 1 | 50 | — | 42 | 2 | +1 to Curses (Necromancer Only) |
| Fanatic | 1 | 50 | — | 42 | 2 | +1 to Masteries (Barbarian Only) |
| Sparking | 1 | 50 | — | 42 | 2 | +1 to Lightning Skills (Sorceress Only) |
| Burning | 1 | 50 | — | 42 | 2 | +1 to Fire Skills (Sorceress Only) |
| Apprentice's | 1 | 50 | — | 42 | 2 | +1 to Eldritch Skills (Warlock Only) |
| Fungal | 1 | 50 | — | 42 | 2 | +1 to Poison and Bone Skills (Necromancer Only) |
| Keeper's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Summoning Skills (Druid Only) |
| Lancer's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Javelin and Spear Skills (Amazon Only) |
| Furious | 1 | 60 | — | 45 | 17 | +(3 to 4) to Masteries (Barbarian Only) |
| Archer's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Bow and Crossbow Skills (Amazon Only) |

#### Group 125（表15）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Cunning | 1 | 60 | — | 45 | 17 | +(3 to 4) to Traps (Assassin Only) |
| Death Master's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Chaos Skills (Warlock Only) |
| Master's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Combat Skills (Barbarian Only) |
| Accursed | 1 | 60 | — | 45 | 17 | +(3 to 4) to Curses (Necromancer Only) |
| Powered | 1 | 60 | — | 45 | 17 | +(3 to 4) to Lightning Skills (Sorceress Only) |
| Golemlord's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Summoning Skills (Necromancer Only) |
| Death Master's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Demon Skills (Warlock Only) |
| Marshal's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Offensive Auras (Paladin Only) |
| Rose Branded | 1 | 60 | — | 45 | 17 | +(3 to 4) to Combat Skills (Paladin Only) |
| Shadow | 1 | 60 | — | 45 | 17 | +(3 to 4) to Shadow Disciplines (Assassin Only) |

#### Group 125（表16）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Guardian's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Defensive Auras (Paladin Only) |
| Volcanic | 1 | 60 | — | 45 | 17 | +(3 to 4) to Fire Skills (Sorceress Only) |
| Communal | 1 | 60 | — | 45 | 17 | +(3 to 4) to Shape Shifting Skills (Druid Only) |
| Death Master's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Eldritch Skills (Warlock Only) |
| Venomous | 1 | 60 | — | 45 | 17 | +(3 to 4) to Poison and Bone Skills (Necromancer Only) |
| Glacial | 1 | 60 | — | 45 | 17 | +(3 to 4) to Cold Skills (Sorceress Only) |
| Gaea's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Elemental Skills (Druid Only) |
| Athlete's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Passive and Magic Skills (Amazon Only) |
| Echoing | 1 | 60 | — | 45 | 17 | +(3 to 4) to Warcries (Barbarian Only) |
| Kenshi's | 1 | 60 | — | 45 | 17 | +(3 to 4) to Martial Arts (Assassin Only) |

#### Group 125（表17）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Priest's | 1 | 70 | — | 67 | 5 | +2 to Paladin Skill Levels |
| Necromancer's | 1 | 70 | — | 67 | 5 | +2 to Necromancer Skill Levels |
| Berserker's | 1 | 70 | — | 67 | 5 | +2 to Barbarian Skill Levels |
| Arch-Angel's | 1 | 70 | — | 67 | 5 | +2 to Sorceress Skill Levels |
| Witch-hunter's | 1 | 70 | — | 67 | 5 | +2 to Assassin Skill Levels |
| Death Master's | 1 | 70 | — | 67 | 5 | +2 to Warlock Skills |
| Hierophant's | 1 | 70 | — | 67 | 5 | +2 to Druid Skill Levels |
| Valkyrie's | 1 | 70 | — | 67 | 5 | +2 to Amazon Skill Levels |
| Slayer's | 1 | 72 | — | 48 | 3 | +1 to Barbarian Skill Levels |
| Magekiller's | 1 | 72 | — | 48 | 3 | +1 to Assassin Skill Levels |

#### Group 125（表18）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shaman's | 1 | 72 | — | 48 | 3 | +1 to Druid Skill Levels |
| Monk's | 1 | 72 | — | 48 | 3 | +1 to Paladin Skill Levels |
| Summoner's | 1 | 72 | — | 48 | 3 | +1 to Necromancer Skill Levels |
| Angel's | 1 | 72 | — | 48 | 3 | +1 to Sorceress Skill Levels |
| Magekiller's | 1 | 72 | — | 48 | 3 | +1 to Warlock Skills |
| Maiden's | 1 | 72 | — | 48 | 3 | +1 to Amazon Skill Levels |
| Valkyrie's | 1 | 90 | — | 67 | 4 | +3 to Amazon Skill Levels |
| Priest's | 1 | 90 | — | 42 | 3 | +3 to Paladin Skill Levels |
| Hierophant's | 1 | 90 | — | 42 | 3 | +3 to Druid Skill Levels |
| Berserker's | 1 | 90 | — | 75 | 2 | +3 to Barbarian Skill Levels |

#### Group 125（表19）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Priest's | 1 | 90 | — | 67 | 4 | +3 to Paladin Skill Levels |
| Arch-Angel's | 1 | 90 | — | 67 | 8 | +2 to Sorceress Skill Levels |
| Witch-hunter's | 1 | 90 | — | 42 | 3 | +3 to Assassin Skill Levels |
| Priest's | 1 | 90 | — | 75 | 2 | +3 to Paladin Skill Levels |
| Necromancer's | 1 | 90 | — | 67 | 8 | +2 to Necromancer Skill Levels |
| Death Master's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Demon Skills (Warlock Only)<br>+2 to Warlock Skills |
| Hierophant's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Summoning Skills (Druid Only)<br>+2 to Druid Skill Levels |
| Valkyrie's | 1 | 90 | — | 42 | 3 | +3 to Amazon Skill Levels |
| Death Master's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Chaos Skills (Warlock Only)<br>+2 to Warlock Skills |
| Necromancer's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Poison and Bone Skills (Necromancer Only)<br>+2 to Necromancer Skill Levels |

#### Group 125（表20）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Witch-hunter's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Martial Arts (Assassin Only)<br>+2 to Assassin Skill Levels |
| Berserker's | 1 | 90 | — | 67 | 8 | +2 to Barbarian Skill Levels |
| Hierophant's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Shape Shifting Skills (Druid Only)<br>+2 to Druid Skill Levels |
| Priest's | 1 | 90 | — | 67 | 8 | +2 to Paladin Skill Levels |
| Priest's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Offensive Auras (Paladin Only)<br>+2 to Paladin Skill Levels |
| Death Master's | 1 | 90 | — | 42 | 3 | +3 to Warlock Skills |
| Necromancer's | 1 | 90 | — | 67 | 4 | +3 to Necromancer Skill Levels |
| Necromancer's | 1 | 90 | — | 42 | 3 | +3 to Necromancer Skill Levels |
| Hierophant's | 1 | 90 | — | 67 | 8 | +2 to Druid Skill Levels |
| Arch-Angel's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Cold Skills (Sorceress Only)<br>+2 to Sorceress Skill Levels |

#### Group 125（表21）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Arch-Angel's | 1 | 90 | — | 42 | 3 | +3 to Sorceress Skill Levels |
| Valkyrie's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Javelin and Spear Skills (Amazon Only)<br>+2 to Amazon Skill Levels |
| Necromancer's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Curses (Necromancer Only)<br>+2 to Necromancer Skill Levels |
| Witch-hunter's | 1 | 90 | — | 67 | 4 | +3 to Assassin Skill Levels |
| Valkyrie's | 1 | 90 | — | 75 | 2 | +3 to Amazon Skill Levels |
| Berserker's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Masteries (Barbarian Only)<br>+2 to Barbarian Skill Levels |
| Valkyrie's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Passive and Magic Skills (Amazon Only)<br>+2 to Amazon Skill Levels |
| Death Master's | 1 | 90 | — | 67 | 4 | +3 to Warlock Skills |
| Death Master's | 1 | 90 | — | 75 | 2 | +3 to Warlock Skills |
| Valkyrie's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Bow and Crossbow Skills (Amazon Only)<br>+2 to Amazon Skill Levels |

#### Group 125（表22）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Priest's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Defensive Auras (Paladin Only)<br>+2 to Paladin Skill Levels |
| Berserker's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Combat Skills (Barbarian Only)<br>+2 to Barbarian Skill Levels |
| Arch-Angel's | 1 | 90 | — | 67 | 4 | +3 to Sorceress Skill Levels |
| Hierophant's | 1 | 90 | — | 67 | 4 | +3 to Druid Skill Levels |
| Valkyrie's | 1 | 90 | — | 67 | 8 | +2 to Amazon Skill Levels |
| Witch-hunter's | 1 | 90 | — | 75 | 2 | +3 to Assassin Skill Levels |
| Witch-hunter's | 1 | 90 | — | 67 | 8 | +2 to Assassin Skill Levels |
| Arch-Angel's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Fire Skills (Sorceress Only)<br>+2 to Sorceress Skill Levels |
| Arch-Angel's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Lightning Skills (Sorceress Only)<br>+2 to Sorceress Skill Levels |
| Berserker's | 1 | 90 | — | 67 | 4 | +3 to Barbarian Skill Levels |

#### Group 125（表23）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Priest's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Combat Skills (Paladin Only)<br>+2 to Paladin Skill Levels |
| Witch-hunter's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Shadow Disciplines (Assassin Only)<br>+2 to Assassin Skill Levels |
| Berserker's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Warcries (Barbarian Only)<br>+2 to Barbarian Skill Levels |
| Arch-Angel's | 1 | 90 | — | 75 | 2 | +3 to Sorceress Skill Levels |
| Berserker's | 1 | 90 | — | 42 | 3 | +3 to Barbarian Skill Levels |
| Hierophant's | 1 | 90 | — | 75 | 2 | +3 to Druid Skill Levels |
| Death Master's | 1 | 90 | — | 67 | 8 | +2 to Warlock Skills |
| Necromancer's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Summoning Skills (Necromancer Only)<br>+2 to Necromancer Skill Levels |
| Witch-hunter's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Traps (Assassin Only)<br>+2 to Assassin Skill Levels |
| Death Master's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Eldritch Skills (Warlock Only)<br>+2 to Warlock Skills |

#### Group 125（表24）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Hierophant's | 1 | 90 | — | 67 | 1 | +(1 to 2) to Elemental Skills (Druid Only)<br>+2 to Druid Skill Levels |
| Necromancer's | 1 | 90 | — | 75 | 2 | +3 to Necromancer Skill Levels |

### Group 137

> 标题补充：24 档 · 37 个部位 · Armor + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Staff Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Static | 1 | 15 | 30 | 18 | 20 | +1 to Minimum Lightning Damage to Attacks<br>+(46 to 120) to Maximum Lightning Damage to Attacks |
| Snowflake | 1 | 15 | 30 | 18 | 20 | +(15 to 30) to Minimum Cold Damage to Attacks<br>+(31 to 60) to Maximum Cold Damage to Attacks |
| Septic | 1 | 15 | 30 | 18 | 20 | Adds 75 Poison Damage to Attacks over 2 Seconds |
| Ember | 1 | 15 | 30 | 18 | 20 | +(20 to 35) to Minimum Fire Damage to Attacks<br>+(36 to 65) to Maximum Fire Damage to Attacks |
| Static | 1 | 25 | 40 | 28 | 20 | +1 to Minimum Lightning Damage to Attacks<br>+(121 to 270) to Maximum Lightning Damage to Attacks |
| Snowflake | 1 | 25 | 40 | 28 | 20 | +(61 to 90) to Minimum Cold Damage to Attacks<br>+(91 to 127) to Maximum Cold Damage to Attacks |
| Septic | 1 | 25 | 40 | 28 | 20 | Adds 187 Poison Damage to Attacks over 3 Seconds |
| Smoldering | 1 | 25 | 40 | 28 | 20 | +(66 to 95) to Minimum Fire Damage to Attacks<br>+(96 to 132) to Maximum Fire Damage to Attacks |
| Shivering | 1 | 30 | 60 | 33 | 20 | +(128 to 187) to Minimum Cold Damage to Attacks<br>+(188 to 285) to Maximum Cold Damage to Attacks |
| Envenomed | 1 | 30 | 60 | 33 | 20 | Adds 525 Poison Damage to Attacks over 4 Seconds |

#### Group 137（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Glowing | 1 | 30 | 60 | 33 | 20 | +1 to Minimum Lightning Damage to Attacks<br>+(271 to 540) to Maximum Lightning Damage to Attacks |
| Smoldering | 1 | 30 | 60 | 33 | 20 | +(138 to 197) to Minimum Fire Damage to Attacks<br>+(198 to 295) to Maximum Fire Damage to Attacks |
| Smoking | 1 | 35 | 90 | 38 | 20 | +(296 to 340) to Minimum Fire Damage to Attacks<br>+(341 to 460) to Maximum Fire Damage to Attacks |
| Buzzing | 1 | 35 | 90 | 38 | 20 | +1 to Minimum Lightning Damage to Attacks<br>+(541 to 900) to Maximum Lightning Damage to Attacks |
| Shivering | 1 | 35 | 90 | 38 | 20 | +(286 to 330) to Minimum Cold Damage to Attacks<br>+(331 to 450) to Maximum Cold Damage to Attacks |
| Corosive | 1 | 35 | 90 | 38 | 20 | Adds 1200 Poison Damage to Attacks over 5 Seconds |
| Boreal | 1 | 45 | — | 48 | 20 | +(451 to 525) to Minimum Cold Damage to Attacks<br>+(526 to 600) to Maximum Cold Damage to Attacks |
| Arcing | 1 | 45 | — | 48 | 20 | +1 to Minimum Lightning Damage to Attacks<br>+(901 to 1200) to Maximum Lightning Damage to Attacks |
| Flaming | 1 | 45 | — | 48 | 20 | +(466 to 540) to Minimum Fire Damage to Attacks<br>+(541 to 615) to Maximum Fire Damage to Attacks |
| Toxic | 1 | 45 | — | 48 | 20 | Adds 2250 Poison Damage to Attacks over 4 Seconds |

#### Group 137（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Hibernal | 1 | 60 | — | 63 | 10 | +(601 to 675) to Minimum Cold Damage to Attacks<br>+(676 to 825) to Maximum Cold Damage to Attacks |
| Pestilent | 1 | 60 | — | 63 | 10 | Adds 3750 Poison Damage to Attacks over 3 Seconds |
| Scorching | 1 | 60 | — | 63 | 10 | +(616 to 690) to Minimum Fire Damage to Attacks<br>+(691 to 840) to Maximum Fire Damage to Attacks |
| Shocking | 1 | 60 | — | 63 | 10 | +1 to Minimum Lightning Damage to Attacks<br>+(1201 to 1650) to Maximum Lightning Damage to Attacks |

### Group 142

> 标题补充：2 档 · 1 个部位 · Other

适用部位：`Jewel Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Pearl | 1 | 8 | 80 | 13 | 8 | +(50 to 75)% Damage to Undead<br>+(50 to 75) to Attack Rating against Undead |
| Pearl | 1 | 60 | — | 46 | 4 | +(76 to 150)% Damage to Undead<br>+(76 to 150) to Attack Rating against Undead |

### Group 143

> 标题补充：5 档 · 12 个部位 · Armor + Other + Weapons

适用部位：`Any Shield Prefixes` / `Auric Shields Prefixes` / `Body Armor Prefixes` / `Cloak Prefixes` / `Grimoire Prefixes` / `Jewel Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Sorceress Mana Blade Prefixes` / `Staff Prefixes` / `Voodoo Heads Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Evasive | 1 | 9 | 15 | 6 | 18 | +(20 to 40) Defense vs. Melee |
| Elusive | 1 | 9 | 15 | 6 | 18 | +(20 to 40) Defense vs. Missile |
| Quality | 1 | 13 | 66 | 9 | 8 | +(8 to 15)% Enhanced Damage<br>+10% Bonus to Attack Rating |
| Superior | 1 | 45 | — | 27 | 8 | +(16 to 30)% Enhanced Damage<br>+15% Bonus to Attack Rating |
| Excellent | 1 | 66 | — | 45 | 4 | +(31 to 45)% Enhanced Damage<br>+20% Bonus to Attack Rating |

### Group 144

> 标题补充：6 档 · 9 个部位 · Armor + Other

适用部位：`Any Shield Prefixes` / `Auric Shields Prefixes` / `Body Armor Prefixes` / `Cloak Prefixes` / `Grimoire Prefixes` / `Jewel Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Dazzling | 1 | 29 | 50 | 25 | 8 | Regenerate Mana +(15 to 30)% |
| Fascinating | 1 | 50 | — | 50 | 8 | Regenerate Mana +(31 to 60)% |
| Fascinating | 1 | 50 | — | 50 | 4 | Regenerate Mana +(61 to 120)% |
| Chilling | 1 | 90 | — | 60 | 4 | Fire Absorb +(3 to 5)% |
| Static | 1 | 90 | — | 60 | 4 | Lightning Absorb +(3 to 5)% |
| Infernal | 1 | 90 | — | 60 | 4 | Cold Absorb +(3 to 5)% |

### Group 145

> 标题补充：7 档 · 6 个部位 · Other + Weapons

适用部位：`Amulet Prefixes` / `Jewel Prefixes` / `Ring Prefixes` / `Sorceress Mana Blade Prefixes` / `Staff Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Omniscient | 1 | 16 | 45 | 12 | 18 | Increase Maximum Mana +(5 to 10)% |
| Colorful | 1 | 20 | 50 | 15 | 8 | Adds 20-45 Fire Damage to Attacks<br>Adds 15-40 Cold Damage to Attacks over 6 Seconds<br>Adds 1-60 Lightning Damage to Attacks |
| Sage | 1 | 27 | 60 | 23 | 18 | Increase Maximum Mana +(11 to 20)% |
| Colorful | 1 | 35 | — | 30 | 8 | Adds 46-85 Fire Damage to Attacks<br>Adds 41-80 Cold Damage to Attacks over 6 Seconds<br>Adds 1-130 Lightning Damage to Attacks |
| Shrewd | 1 | 38 | — | 34 | 18 | Increase Maximum Mana +(21 to 30)% |
| Colorful | 1 | 50 | — | 45 | 4 | Adds 86-155 Fire Damage to Attacks<br>Adds 81-150 Cold Damage to Attacks over 6 Seconds<br>Adds 1-250 Lightning Damage to Attacks |
| Shrewd | 1 | 90 | — | 55 | 9 | Increase Maximum Mana +(17 to 30)% |

### Group 146

> 标题补充：6 档 · 8 个部位 · Armor + Other + Weapons

适用部位：`Belt Prefixes` / `Body Armor Prefixes` / `Cloak Prefixes` / `Jewel Prefixes` / `Robe Prefixes` / `Sorceress Mana Blade Prefixes` / `Staff Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Bright | 1 | 16 | 45 | 12 | 18 | Increase Maximum Life +(5 to 10)% |
| Brisk | 1 | 18 | 50 | 18 | 8 | +10% Faster Run/Walk |
| Solar | 1 | 27 | 60 | 23 | 18 | Increase Maximum Life +(11 to 20)% |
| Vivid | 1 | 38 | — | 34 | 18 | Increase Maximum Life +(21 to 30)% |
| Swift | 1 | 38 | — | 25 | 4 | +(15 to 20)% Faster Run/Walk |
| Vivid | 1 | 90 | — | 55 | 9 | Increase Maximum Life +(17 to 30)% |

### Group 147

> 标题补充：16 档 · 14 个部位 · Armor + Other + Weapons

适用部位：`Amulet Prefixes` / `Circlet Prefixes` / `Druid Club Prefixes` / `Helm Prefixes` / `Jewel Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Sorceress Mana Blade Prefixes` / `Spirit Crown Prefixes` / `Staff Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Scholar's | 1 | 23 | 65 | 20 | 8 | +(10 to 20) to Energy |
| Strengthening | 1 | 23 | 65 | 20 | 8 | +(10 to 20) to Strength |
| Fletcher's | 1 | 23 | 65 | 20 | 8 | +(10 to 20) to Dexterity |
| Dazzling | 1 | 29 | 60 | 25 | 18 | Regenerate Mana +25% |
| Empowering | 1 | 40 | — | 25 | 8 | +(21 to 30) to Strength |
| Sage's | 1 | 40 | — | 25 | 8 | +(21 to 30) to Energy |
| Archer's | 1 | 40 | — | 25 | 8 | +(21 to 30) to Dexterity |
| Fascinating | 1 | 50 | 85 | 50 | 18 | Regenerate Mana +50% |
| Mystic's |  | 65 | — | 50 | 4 | +(41 to 50) to Energy |
| Thief's | 1 | 65 | — | 50 | 4 | +(31 to 40) to Dexterity |

#### Group 147（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Titan's | 1 | 65 | — | 50 | 4 | +(31 to 40) to Strength |
| Wizard's | 1 | 65 | — | 50 | 4 | +(31 to 40) to Energy |
| Exarch's |  | 65 | — | 50 | 4 | +(41 to 50) to Strength |
| Assassin's |  | 65 | — | 50 | 4 | +(41 to 50) to Dexterity |
| Exhilarating | 1 | 75 | — | 60 | 8 | Regenerate Mana +(51 to 100)% |
| Overwhelming | 1 | 85 | — | 65 | 4 | Regenerate Mana +(101 to 200)% |

### Group 148

> 标题补充：4 档 · 1 个部位 · Other

适用部位：`Jewel Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Bright | 1 | 16 | 60 | 12 | 8 | Increase Maximum Life +(5 to 8)% |
| Solar | 1 | 40 | 80 | 23 | 8 | Increase Maximum Life +(9 to 12)% |
| Vivid | 1 | 60 | — | 45 | 8 | Increase Maximum Life +(13 to 16)% |
| Vivid | 1 | 80 | — | 65 | 4 | Increase Maximum Life +(17 to 20)% |

### Group 149

> 标题补充：16 档 · 4 个部位 · Other

适用部位：`Grand Charm Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Small Charm Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Omniscient | 1 | 16 | 60 | 12 | 8 | Increase Maximum Mana +(5 to 8)% |
| Dazzling | 1 | 29 | 70 | 25 | 2 | Regenerate Mana +(7 to 11)% |
| Dazzling | 1 | 29 | 70 | 25 | 2 | Regenerate Mana +(10 to 15)% |
| Dazzling | 1 | 29 | 70 | 25 | 2 | Regenerate Mana +(5 to 7)% |
| Sage | 1 | 40 | 80 | 23 | 8 | Increase Maximum Mana +(9 to 12)% |
| Fascinating | 1 | 50 | 80 | 35 | 2 | Regenerate Mana +(16 to 20)% |
| Fascinating | 1 | 50 | 80 | 35 | 2 | Regenerate Mana +(8 to 10)% |
| Fascinating | 1 | 50 | 80 | 35 | 2 | Regenerate Mana +(12 to 15)% |
| Shrewd | 1 | 60 | — | 45 | 8 | Increase Maximum Mana +(13 to 16)% |
| Seer's | 1 | 70 | — | 50 | 2 | Regenerate Mana +(11 to 20)% |

#### Group 149（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Seer's | 1 | 70 | — | 50 | 2 | Regenerate Mana +(21 to 40)% |
| Seer's | 1 | 70 | — | 50 | 2 | Regenerate Mana +(16 to 30)% |
| Shrewd | 1 | 80 | — | 65 | 4 | Increase Maximum Mana +(17 to 20)% |
| Seer's | 1 | 80 | — | 65 | 1 | Regenerate Mana +(30 to 45)% |
| Seer's | 1 | 80 | — | 65 | 1 | Regenerate Mana +(41 to 60)% |
| Seer's | 1 | 80 | — | 65 | 1 | Regenerate Mana +(21 to 30)% |

### Group 150

> 标题补充：15 档 · 4 个部位 · Other

适用部位：`Grand Charm Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Small Charm Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Guardian's | 1 | 10 | 30 | 4 | 2 | +0.25 Defense (Based on Character Level) |
| Guardian's | 1 | 15 | 45 | 8 | 2 | +0.25 Defense (Based on Character Level) |
| Guardian's | 1 | 20 | 40 | 11 | 2 | +0.5 Defense (Based on Character Level) |
| Crystal | 1 | 21 | 80 | 20 | 8 | Damage Reduced by (4 to 10) |
| Guardian's | 1 | 30 | 60 | 19 | 2 | +0.5 Defense (Based on Character Level) |
| Guardian's | 1 | 30 | 50 | 18 | 2 | +0.75 Defense (Based on Character Level) |
| Guardian's | 1 | 32 | 64 | 20 | 2 | +0.25 Defense (Based on Character Level) |
| Guardian's | 1 | 40 | 60 | 25 | 2 | +1 Defense (Based on Character Level) |
| Guardian's | 1 | 45 | — | 30 | 2 | +0.75 Defense (Based on Character Level) |
| Crystal | 1 | 50 | — | 35 | 4 | Damage Reduced by (11 to 15) |

#### Group 150（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Guardian's | 1 | 50 | — | 31 | 2 | +1.25 Defense (Based on Character Level) |
| Guardian's | 1 | 60 | — | 38 | 1 | +1.5 Defense (Based on Character Level) |
| Guardian's | 1 | 60 | — | 41 | 1 | +1 Defense (Based on Character Level) |
| Guardian's | 1 | 64 | — | 44 | 1 | +0.5 Defense (Based on Character Level) |
| Crystal | 1 | 80 | — | 60 | 1 | Damage Reduced by (16 to 25) |

### Group 151

> 标题补充：3 档 · 1 个部位 · Other

适用部位：`Jewel Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Brilliant | 1 | 21 | 80 | 20 | 8 | Magic Damage Reduced by (4 to 10) |
| Brilliant | 1 | 50 | — | 35 | 4 | Magic Damage Reduced by (11 to 15) |
| Brilliant | 1 | 80 | — | 60 | 1 | Magic Damage Reduced by (16 to 25) |

### Group 152

> 标题补充：18 档 · 5 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes` / `Grand Charm Prefixes` / `Large Charm Prefixes` / `Small Charm Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Striker's | 1 | 10 | 30 | 8 | 2 | +0.125 to Attack Rating (Based on Character Level) |
| Burning | 1 | 12 | 36 | 10 | 2 | +(20 to 35) to Minimum Fire Damage to Attacks<br>+(36 to 70) to Maximum Fire Damage to Attacks |
| Striker's | 1 | 15 | 45 | 12 | 2 | +0.125 to Attack Rating (Based on Character Level) |
| Striker's | 1 | 20 | 40 | 15 | 2 | +0.5 to Attack Rating (Based on Character Level) |
| Burning | 1 | 24 | 48 | 20 | 2 | +(36 to 50) to Minimum Fire Damage to Attacks<br>+(71 to 100) to Maximum Fire Damage to Attacks |
| Striker's | 1 | 30 | 50 | 22 | 2 | +0.875 to Attack Rating (Based on Character Level) |
| Striker's | 1 | 30 | 60 | 23 | 2 | +0.5 to Attack Rating (Based on Character Level) |
| Striker's | 1 | 32 | 64 | 24 | 2 | +0.25 to Attack Rating (Based on Character Level) |
| Burning | 1 | 36 | 60 | 30 | 2 | +(51 to 80) to Minimum Fire Damage to Attacks<br>+(101 to 160) to Maximum Fire Damage to Attacks |
| Striker's | 1 | 40 | 60 | 29 | 2 | +1.25 to Attack Rating (Based on Character Level) |

#### Group 152（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Striker's | 1 | 45 | — | 34 | 2 | +0.875 to Attack Rating (Based on Character Level) |
| Burning | 1 | 48 | 80 | 40 | 2 | +(95 to 170) to Minimum Fire Damage to Attacks<br>+(171 to 320) to Maximum Fire Damage to Attacks |
| Striker's | 1 | 50 | — | 35 | 2 | +1.625 to Attack Rating (Based on Character Level) |
| Burning | 1 | 60 | — | 50 | 2 | +(171 to 320) to Minimum Fire Damage to Attacks<br>+(321 to 630) to Maximum Fire Damage to Attacks |
| Striker's | 1 | 60 | — | 42 | 1 | +2 to Attack Rating (Based on Character Level) |
| Striker's | 1 | 60 | — | 45 | 1 | +1.375 to Attack Rating (Based on Character Level) |
| Striker's | 1 | 64 | — | 48 | 1 | +0.625 to Attack Rating (Based on Character Level) |
| Burning | 1 | 80 | — | 65 | 1 | +(321 to 575) to Minimum Fire Damage to Attacks<br>+(631 to 950) to Maximum Fire Damage to Attacks |

### Group 153

> 标题补充：23 档 · 6 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes` / `Grand Charm Prefixes` / `Jewel Prefixes` / `Large Charm Prefixes` / `Small Charm Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Looter's | 1 | 6 | 36 | 5 | 2 | +0.125% Better Chance of Getting Magic Items (Based on Character Level) |
| Clever | 1 | 10 | 30 | 6 | 2 | +0.125 to Mana (Based on Character Level) |
| Freezing | 1 | 12 | 36 | 10 | 2 | +(15 to 30) to Minimum Cold Damage to Attacks<br>+(31 to 60) to Maximum Cold Damage to Attacks |
| Clever | 1 | 15 | 35 | 10 | 2 | +0.125 to Mana (Based on Character Level) |
| Looter's | 1 | 18 | 54 | 15 | 2 | +0.25% Better Chance of Getting Magic Items (Based on Character Level) |
| Clever | 1 | 20 | 40 | 13 | 2 | +0.25 to Mana (Based on Character Level) |
| Freezing | 1 | 24 | 48 | 20 | 2 | +(30 to 45) to Minimum Cold Damage to Attacks<br>+(61 to 90) to Maximum Cold Damage to Attacks |
| Clever | 1 | 30 | 60 | 21 | 2 | +0.25 to Mana (Based on Character Level) |
| Clever | 1 | 30 | 50 | 20 | 2 | +0.375 to Mana (Based on Character Level) |
| Clever | 1 | 32 | 64 | 22 | 2 | +0.125 to Mana (Based on Character Level) |

#### Group 153（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Looter's | 1 | 36 | — | 30 | 2 | +0.375% Better Chance of Getting Magic Items (Based on Character Level) |
| Freezing | 1 | 36 | 60 | 30 | 2 | +(46 to 75) to Minimum Cold Damage to Attacks<br>+(91 to 150) to Maximum Cold Damage to Attacks |
| Clever | 1 | 40 | 60 | 27 | 2 | +0.5 to Mana (Based on Character Level) |
| Clever | 1 | 45 | — | 32 | 2 | +0.375 to Mana (Based on Character Level) |
| Freezing | 1 | 48 | 80 | 40 | 2 | +(76 to 150) to Minimum Cold Damage to Attacks<br>+(151 to 300) to Maximum Cold Damage to Attacks |
| Clever | 1 | 50 | — | 33 | 2 | +0.625 to Mana (Based on Character Level) |
| Looter's | 1 | 54 | — | 45 | 2 | +0.5% Better Chance of Getting Magic Items (Based on Character Level) |
| Clever | 1 | 60 | — | 43 | 1 | +0.5 to Mana (Based on Character Level) |
| Clever | 1 | 60 | — | 40 | 1 | +0.75 to Mana (Based on Character Level) |
| Freezing | 1 | 60 | — | 50 | 2 | +(151 to 300) to Minimum Cold Damage to Attacks<br>+(301 to 600) to Maximum Cold Damage to Attacks |

#### Group 153（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Clever | 1 | 64 | — | 46 | 1 | +0.25 to Mana (Based on Character Level) |
| Looter's |  | 72 | — | 60 | 2 | +0.625% Better Chance of Getting Magic Items (Based on Character Level) |
| Freezing | 1 | 80 | — | 65 | 1 | +(301 to 525) to Minimum Cold Damage to Attacks<br>+(601 to 900) to Maximum Cold Damage to Attacks |

### Group 154

> 标题补充：6 档 · 2 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shocking | 1 | 12 | 36 | 10 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(60 to 100) to Maximum Lightning Damage to Attacks |
| Shocking | 1 | 24 | 48 | 20 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(101 to 150) to Maximum Lightning Damage to Attacks |
| Shocking | 1 | 36 | 60 | 30 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(151 to 250) to Maximum Lightning Damage to Attacks |
| Shocking | 1 | 48 | 80 | 40 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(251 to 500) to Maximum Lightning Damage to Attacks |
| Shocking | 1 | 60 | — | 50 | 2 | +1 to Minimum Lightning Damage to Attacks<br>+(501 to 950) to Maximum Lightning Damage to Attacks |
| Shocking | 1 | 80 | — | 65 | 1 | +1 to Minimum Lightning Damage to Attacks<br>+(951 to 1500) to Maximum Lightning Damage to Attacks |

### Group 155

> 标题补充：24 档 · 46 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Amulet Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Belt Prefixes` / `Blunt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Bow Prefixes` / `Bow Quiver Prefixes` / `Claw Prefixes` / `Cloak Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Crossbow Quiver Prefixes` / `Druid Club Prefixes` / `Gloves Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Staff Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Fletcher's | 1 | 11 | 30 | 10 | 8 | +(5 to 10) to Dexterity |
| Mighty | 1 | 11 | 30 | 10 | 8 | +(5 to 10) to Strength |
| Scholar's | 1 | 11 | 30 | 10 | 8 | +(5 to 10) to Energy |
| Toxic | 1 | 12 | 36 | 10 | 2 | Adds 120-375 Poison Damage to Attacks over 2 Seconds |
| Sage's | 1 | 18 | 45 | 16 | 8 | +(11 to 15) to Energy |
| Archer's | 1 | 18 | 45 | 16 | 8 | +(11 to 15) to Dexterity |
| Energizing | 1 | 18 | 45 | 16 | 8 | +(11 to 15) to Strength |
| Strengthening | 1 | 23 | 60 | 20 | 8 | +(16 to 20) to Strength |
| Thief's | 1 | 23 | 60 | 20 | 8 | +(16 to 20) to Dexterity |
| Wizard's | 1 | 23 | 60 | 20 | 8 | +(16 to 20) to Energy |

#### Group 155（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Toxic | 1 | 24 | 48 | 20 | 2 | Adds 360-750 Poison Damage to Attacks over 2 Seconds |
| Assassin's | 1 | 26 | 80 | 24 | 8 | +(21 to 30) to Dexterity |
| Mystic's | 1 | 26 | 80 | 24 | 8 | +(21 to 30) to Energy |
| Empowering | 1 | 26 | 80 | 24 | 8 | +(21 to 30) to Strength |
| Toxic | 1 | 36 | 60 | 30 | 2 | Adds 720-1250 Poison Damage to Attacks over 2 Seconds |
| Seer's | 1 | 45 | — | 38 | 4 | +(31 to 40) to Energy |
| Titan's | 1 | 45 | — | 38 | 4 | +(31 to 40) to Strength |
| Sharpshooter's | 1 | 45 | — | 38 | 4 | +(31 to 40) to Dexterity |
| Toxic | 1 | 48 | 80 | 40 | 2 | Adds 1200-1562 Poison Damage to Attacks over 2 Seconds |
| Genius' | 1 | 60 | — | 50 | 2 | +(41 to 60) to Energy |

#### Group 155（表3）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Hawkeye's | 1 | 60 | — | 50 | 2 | +(41 to 60) to Dexterity |
| Toxic | 1 | 60 | — | 50 | 2 | Adds 1500-1875 Poison Damage to Attacks over 2 Seconds |
| Exarch's | 1 | 60 | — | 50 | 2 | +(41 to 60) to Strength |
| Toxic | 1 | 80 | — | 65 | 1 | Adds 2250-2812 Poison Damage to Attacks over 2 Seconds |

### Group 156

> 标题补充：10 档 · 3 个部位 · Armor + Other

适用部位：`Boots Prefixes` / `Bow Quiver Prefixes` / `Crossbow Quiver Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Colorful | 1 | 12 | 36 | 10 | 1 | Adds 17-35 Fire Damage to Attacks<br>Adds 15-30 Cold Damage to Attacks over 1.4 Seconds<br>Adds 1-50 Lightning Damage to Attacks |
| Brisk | 1 | 18 | 54 | 18 | 20 | +(10 to 15)% Faster Run/Walk |
| Colorful | 1 | 24 | 48 | 20 | 1 | Adds 25-50 Fire Damage to Attacks<br>Adds 22-45 Cold Damage to Attacks over 2 Seconds<br>Adds 1-75 Lightning Damage to Attacks |
| Colorful | 1 | 36 | 60 | 30 | 1 | Adds 40-80 Fire Damage to Attacks<br>Adds 37-75 Cold Damage to Attacks over 2.8 Seconds<br>Adds 1-125 Lightning Damage to Attacks |
| Swift | 1 | 38 | 80 | 25 | 20 | +(20 to 25)% Faster Run/Walk |
| Colorful | 1 | 48 | 80 | 40 | 1 | Adds 85-160 Fire Damage to Attacks<br>Adds 75-150 Cold Damage to Attacks over 4 Seconds<br>Adds 1-250 Lightning Damage to Attacks |
| Quick | 1 | 54 | — | 45 | 20 | +(30 to 35)% Faster Run/Walk |
| Colorful | 1 | 60 | — | 50 | 1 | Adds 160-315 Fire Damage to Attacks<br>Adds 150-300 Cold Damage to Attacks over 6 Seconds<br>Adds 1-475 Lightning Damage to Attacks |
| Fleet | 1 | 80 | — | 60 | 10 | +(40 to 50)% Faster Run/Walk |
| Colorful | 1 | 80 | — | 65 | 1 | Adds 285-475 Fire Damage to Attacks<br>Adds 262-450 Cold Damage to Attacks over 8 Seconds<br>Adds 1-750 Lightning Damage to Attacks |

### Group 157

> 标题补充：10 档 · 9 个部位 · Other + Weapons

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes` / `Druid Club Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Sorceress Mana Blade Prefixes` / `Staff Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Consecrated | 1 | 12 | 36 | 10 | 2 | +(25 to 50)% Damage to Demons |
| Consecrated | 1 | 24 | 48 | 20 | 2 | +(51 to 100)% Damage to Demons |
| Consecrated | 1 | 36 | 60 | 30 | 2 | +(101 to 150)% Damage to Demons |
| ArchMage's | 1 | 40 | 70 | 30 | 20 | +20% Faster Cast Rate<br>+(10 to 15) to Mana<br>Increase Maximum Mana +(10 to 15)% |
| Consecrated | 1 | 48 | 80 | 40 | 2 | +(151 to 200)% Damage to Demons |
| ArchMage's | 1 | 50 | — | 40 | 20 | +25% Faster Cast Rate<br>+(16 to 20) to Mana<br>Increase Maximum Mana +(16 to 20)% |
| Consecrated | 1 | 60 | — | 50 | 2 | +(201 to 250)% Damage to Demons |
| ArchMage's | 1 | 80 | — | 60 | 10 | +50% Faster Cast Rate<br>+50 to Mana<br>Increase Maximum Mana +50% |
| ArchMage's | 1 | 80 | — | 60 | 10 | +30% Faster Cast Rate<br>+(21 to 30) to Mana<br>Increase Maximum Mana +(21 to 30)% |
| Consecrated | 1 | 80 | — | 65 | 1 | +(251 to 300)% Damage to Demons |

### Group 158

> 标题补充：10 档 · 54 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Amulet Prefixes` / `Any Shield Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Auric Shields Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Body Armor Prefixes` / `Bow Prefixes` / `Bow Quiver Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Cloak Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Crossbow Quiver Prefixes` / `Druid Club Prefixes` / `Grimoire Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Helm Prefixes` / `Javelin Prefixes` / `Jewel Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Paladin Sword Prefixes` / `Pelt Prefixes` / `Polearm Prefixes` / `Primal Helm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Scepter Prefixes` / `Shield Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Spirit Crown Prefixes` / `Staff Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes` / `Voodoo Heads Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Smiting | 1 | 12 | 36 | 10 | 2 | +(25 to 50)% Damage to Undead |
| Smiting | 1 | 24 | 48 | 20 | 2 | +(51 to 100)% Damage to Undead |
| Knowledgeable | 1 | 35 | — | 30 | 20 | +1 to All Skills |
| Smiting | 1 | 36 | 60 | 30 | 2 | +(101 to 150)% Damage to Undead |
| Smiting | 1 | 48 | 80 | 40 | 2 | +(151 to 200)% Damage to Undead |
| Smiting | 1 | 60 | — | 50 | 2 | +(201 to 250)% Damage to Undead |
| Smiting | 1 | 80 | — | 65 | 1 | +(251 to 300)% Damage to Undead |
| Knowledgeable |  | 85 | — | 67 | 12 | +1 to All Skills |
| Knowledgeable | 1 | 90 | — | 60 | 1 | +3 to All Skills |
| Knowledgeable | 1 | 90 | — | 50 | 1 | +2 to All Skills |

### Group 159

> 标题补充：6 档 · 2 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Jagged | 1 | 12 | 36 | 10 | 2 | +(10 to 20)% Enhanced Damage |
| Deadly | 1 | 24 | 48 | 20 | 2 | +(21 to 35)% Enhanced Damage |
| Vicious | 1 | 36 | 60 | 30 | 2 | +(36 to 50)% Enhanced Damage |
| Brutal | 1 | 48 | 80 | 40 | 2 | +(51 to 80)% Enhanced Damage |
| Massive | 1 | 60 | — | 50 | 2 | +(81 to 110)% Enhanced Damage |
| Savage | 1 | 80 | — | 65 | 1 | +(111 to 150)% Enhanced Damage |

### Group 160

> 标题补充：4 档 · 2 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Carbuncle | 1 | 36 | 48 | 30 | 2 | +(1 to 2) to Minimum Damage to Attacks |
| Carmine | 1 | 48 | 60 | 40 | 2 | +(3 to 5) to Minimum Damage to Attacks |
| Vermillion | 1 | 60 | — | 50 | 2 | +(6 to 15) to Minimum Damage to Attacks |
| Ruthless | 1 | 80 | — | 65 | 1 | +(16 to 25) to Minimum Damage to Attacks |

### Group 161

> 标题补充：5 档 · 32 个部位 · Other + Weapons

适用部位：`Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Quiver Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Quiver Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Fine | 1 | 36 | 48 | 30 | 2 | +(4 to 7) to Maximum Damage to Attacks |
| Sharp | 1 | 48 | 60 | 40 | 2 | +(8 to 12) to Maximum Damage to Attacks |
| Merciless | 1 | 60 | — | 50 | 2 | +(13 to 24) to Maximum Damage to Attacks |
| Ruthless | 1 | 80 | — | 65 | 1 | +(25 to 40) to Maximum Damage to Attacks |
| Blinding |  | 80 | — | 60 | 18 | +100% Increased Attack Speed |

### Group 162

> 标题补充：4 档 · 2 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Azure | 1 | 12 | 36 | 10 | 4 | Cold Resist +(5 to 10)% |
| Lapis | 1 | 24 | 48 | 20 | 4 | Cold Resist +(11 to 20)% |
| Cobalt | 1 | 36 | — | 30 | 4 | Cold Resist +(21 to 35)% |
| Sapphire | 1 | 48 | — | 40 | 2 | Cold Resist +(36 to 50)% |

### Group 163

> 标题补充：4 档 · 2 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Crimson | 1 | 12 | 36 | 10 | 4 | Fire Resist +(5 to 10)% |
| Russet | 1 | 24 | 48 | 20 | 4 | Fire Resist +(11 to 20)% |
| Garnet | 1 | 36 | — | 30 | 4 | Fire Resist +(21 to 35)% |
| Ruby | 1 | 48 | — | 40 | 2 | Fire Resist +(36 to 50)% |

### Group 164

> 标题补充：17 档 · 11 个部位 · Armor + Other

适用部位：`Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Bow Quiver Prefixes` / `Cloak Prefixes` / `Crossbow Quiver Prefixes` / `Grimoire Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Tangerine | 1 | 12 | 36 | 10 | 4 | Lightning Resist +(5 to 10)% |
| Heartless | 1 | 18 | 26 | 18 | 16 | Magic Damage Reduced by (3 to 5) |
| Soulless | 1 | 18 | 26 | 18 | 16 | Damage Reduced by (3 to 5) |
| Ocher | 1 | 24 | 48 | 20 | 4 | Lightning Resist +(11 to 20)% |
| Horrific | 1 | 25 | — | 1 | 16 | Physical Resist: +(6 to 10)% |
| Heartless | 1 | 26 | 35 | 24 | 16 | Magic Damage Reduced by (5 to 10) |
| Soulless | 1 | 26 | 35 | 24 | 16 | Damage Reduced by (5 to 10) |
| Heartless | 1 | 35 | 45 | 33 | 16 | Magic Damage Reduced by (11 to 15) |
| Soulless | 1 | 35 | 45 | 33 | 16 | Damage Reduced by (11 to 15) |
| Coral | 1 | 36 | — | 30 | 4 | Lightning Resist +(21 to 35)% |

#### Group 164（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Soulless | 1 | 45 | — | 43 | 8 | Damage Reduced by (16 to 20) |
| Heartless | 1 | 45 | — | 43 | 8 | Magic Damage Reduced by (16 to 20) |
| Amber | 1 | 48 | — | 40 | 2 | Lightning Resist +(36 to 50)% |
| Horrific | 1 | 50 | — | 1 | 16 | Physical Resist: +(11 to 15)% |
| Soulless | 1 | 75 | — | 70 | 4 | Damage Reduced by (21 to 40) |
| Heartless | 1 | 75 | — | 70 | 4 | Magic Damage Reduced by (21 to 40) |
| Horrific |  | 75 | — | 1 | 16 | Physical Resist: +(16 to 20)% |

### Group 165

> 标题补充：11 档 · 13 个部位 · Armor + Other

适用部位：`Any Shield Prefixes` / `Auric Shields Prefixes` / `Belt Prefixes` / `Body Armor Prefixes` / `Boots Prefixes` / `Bow Quiver Prefixes` / `Cloak Prefixes` / `Crossbow Quiver Prefixes` / `Gloves Prefixes` / `Grimoire Prefixes` / `Robe Prefixes` / `Shield Prefixes` / `Voodoo Heads Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Miocene | 1 | 1 | 20 | 1 | 18 | +0.5 Defense (Based on Character Level) |
| Oligocene | 1 | 8 | 35 | 7 | 18 | +1 Defense (Based on Character Level) |
| Beryl | 1 | 12 | 36 | 10 | 4 | Poison Resist +(5 to 10)% |
| Oligocene | 1 | 15 | 50 | 7 | 18 | +1.5 Defense (Based on Character Level) |
| Eocene | 1 | 22 | 60 | 15 | 18 | +2 Defense (Based on Character Level) |
| Viridian | 1 | 24 | 48 | 20 | 4 | Poison Resist +(11 to 20)% |
| Eocene | 1 | 29 | — | 15 | 18 | +2.5 Defense (Based on Character Level) |
| Jade | 1 | 36 | — | 30 | 4 | Poison Resist +(21 to 35)% |
| Paleocene | 1 | 36 | — | 22 | 18 | +3 Defense (Based on Character Level) |
| Paleocene | 1 | 43 | — | 22 | 9 | +3.5 Defense (Based on Character Level) |

#### Group 165（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Emerald | 1 | 48 | — | 40 | 2 | Poison Resist +(36 to 50)% |

### Group 166

> 标题补充：7 档 · 35 个部位 · Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Bow Quiver Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Crossbow Quiver Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Loud | 1 | 1 | 45 | 1 | 18 | +0.5% Enhanced Maximum Damage (Based on Character Level) |
| Loud | 1 | 15 | 60 | 8 | 18 | +1% Enhanced Maximum Damage (Based on Character Level) |
| Calling | 1 | 30 | 80 | 16 | 18 | +1.5% Enhanced Maximum Damage (Based on Character Level) |
| Yelling | 1 | 45 | — | 30 | 18 | +2% Enhanced Maximum Damage (Based on Character Level) |
| Shouting | 1 | 60 | — | 45 | 18 | +2.5% Enhanced Maximum Damage (Based on Character Level) |
| Screaming | 1 | 80 | — | 65 | 9 | +3% Enhanced Maximum Damage (Based on Character Level) |
| Prismatic | 1 | 85 | — | 60 | 1 | +(1 to 2)% to Maximum Magic Resist<br>+(1 to 2)% to All Maximum Resists |

### Group 167

> 标题补充：12 档 · 40 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Bow Quiver Prefixes` / `Circlet Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Crossbow Quiver Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Helm Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Pelt Prefixes` / `Polearm Prefixes` / `Primal Helm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Spirit Crown Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Robineye | 1 | 1 | 30 | 1 | 16 | +0.5 to Attack Rating (Based on Character Level) |
| Sparroweye | 1 | 10 | 50 | 7 | 16 | +1 to Attack Rating (Based on Character Level) |
| Bronze | 1 | 12 | 36 | 10 | 4 | +(30 to 50) to Attack Rating |
| Falconeye | 1 | 20 | 80 | 15 | 16 | +2 to Attack Rating (Based on Character Level) |
| Iron | 1 | 24 | 48 | 20 | 4 | +(51 to 75) to Attack Rating |
| Visionary | 1 | 25 | — | 18 | 16 | +0.25% Bonus to Attack Rating (Based on Character Level) |
| Hawkeye | 1 | 35 | — | 26 | 16 | +3 to Attack Rating (Based on Character Level) |
| Steel | 1 | 36 | 60 | 30 | 4 | +(76 to 100) to Attack Rating |
| Silver | 1 | 48 | 80 | 40 | 4 | +(101 to 150) to Attack Rating |
| Eagleeye | 1 | 50 | — | 37 | 8 | +4 to Attack Rating (Based on Character Level) |

#### Group 167（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Gold | 1 | 60 | — | 50 | 2 | +(151 to 200) to Attack Rating |
| Platinum | 1 | 80 | — | 65 | 1 | +(201 to 300) to Attack Rating |

### Group 168

> 标题补充：9 档 · 35 个部位 · Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Bow Prefixes` / `Bow Quiver Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Crossbow Quiver Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Knave's | 1 | 1 | 50 | 1 | 18 | +0.5 to Maximum Damage to Attacks (Based on Character Level)<br>+0.25 to Attack Rating (Based on Character Level) |
| Quality | 1 | 13 | 45 | 9 | 4 | +(10 to 30)% Bonus to Attack Rating |
| Jack's | 1 | 15 | 80 | 7 | 18 | +1 to Maximum Damage to Attacks (Based on Character Level)<br>+0.5 to Attack Rating (Based on Character Level) |
| Jester's | 1 | 30 | — | 15 | 18 | +1.5 to Maximum Damage to Attacks (Based on Character Level)<br>+1 to Attack Rating (Based on Character Level) |
| Superior | 1 | 45 | 66 | 27 | 4 | +(31 to 60)% Bonus to Attack Rating |
| Joker's | 1 | 50 | — | 35 | 18 | +2 to Maximum Damage to Attacks (Based on Character Level)<br>+1.5 to Attack Rating (Based on Character Level) |
| Excellent | 1 | 66 | — | 45 | 4 | +(61 to 100)% Bonus to Attack Rating |
| Trump | 1 | 80 | — | 65 | 9 | +2.5 to Maximum Damage to Attacks (Based on Character Level)<br>+2 to Attack Rating (Based on Character Level) |
| Meteoric | 1 | 80 | — | 60 | 2 | +(101 to 150)% Bonus to Attack Rating |

### Group 169

> 标题补充：2 档 · 5 个部位 · Armor

适用部位：`Circlet Prefixes` / `Helm Prefixes` / `Pelt Prefixes` / `Primal Helm Prefixes` / `Spirit Crown Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Mnemonic | 1 | 25 | 60 | 18 | 16 | +0.5 to Mana (Based on Character Level) |
| Mnemonic | 1 | 50 | — | 36 | 4 | +2 to Mana (Based on Character Level) |

### Group 172

> 标题补充：12 档 · 41 个部位 · Armor + Other + Weapons

适用部位：`Amazon Bow Prefixes` / `Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Amulet Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Body Armor Prefixes` / `Bow Prefixes` / `Claw Prefixes` / `Cloak Prefixes` / `Club Prefixes` / `Crossbow Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Orb Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Ring Prefixes` / `Robe Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Staff Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes` / `Wand Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Wizard's | 1 | 23 | 50 | 20 | 8 | +(1 to 3)% Bonus to Energy |
| Strengthening | 1 | 23 | 50 | 20 | 8 | +(1 to 3)% Bonus to Strength |
| Thief's | 1 | 23 | 50 | 20 | 8 | +(1 to 3)% Bonus to Dexterity |
| Mystic's | 1 | 26 | 60 | 24 | 8 | +(4 to 6)% Bonus to Energy |
| Empowering | 1 | 26 | 60 | 24 | 8 | +(4 to 6)% Bonus to Strength |
| Assassin's | 1 | 26 | 60 | 24 | 8 | +(4 to 6)% Bonus to Dexterity |
| Seer's | 1 | 45 | — | 38 | 8 | +(7 to 13)% Bonus to Energy |
| Sharpshooter's | 1 | 45 | — | 38 | 8 | +(7 to 13)% Bonus to Dexterity |
| Titan's | 1 | 45 | — | 38 | 8 | +(7 to 13)% Bonus to Strength |
| Exarch's | 1 | 60 | — | 50 | 4 | +(14 to 20)% Bonus to Strength |

#### Group 172（表2）

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Genius' | 1 | 60 | — | 50 | 4 | +(14 to 20)% Bonus to Energy |
| Hawkeye's | 1 | 60 | — | 50 | 4 | +(14 to 20)% Bonus to Dexterity |

### Group 174

> 标题补充：4 档 · 2 个部位 · Other

适用部位：`Amulet Prefixes` / `Ring Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Strengthening | 1 | 23 | 50 | 20 | 4 | +(1 to 2)% Bonus to All Attributes |
| Empowering | 1 | 26 | 60 | 24 | 4 | +(3 to 5)% Bonus to All Attributes |
| Titan's | 1 | 45 | — | 38 | 4 | +(6 to 9)% Bonus to All Attributes |
| Exarch's | 1 | 60 | — | 50 | 2 | +(10 to 13)% Bonus to All Attributes |

### Group 175

> 标题补充：1 档 · 30 个部位 · Weapons

适用部位：`Amazon Javelin Prefixes` / `Amazon Spear Prefixes` / `Assassin 1H Katana Prefixes` / `Assassin 2H Katana Prefixes` / `Axe Prefixes` / `Barbarian Javs Prefixes` / `Blunt Prefixes` / `Claw Prefixes` / `Club Prefixes` / `Druid Club Prefixes` / `Hammer Prefixes` / `Hand to Hand 1 Prefixes` / `Hand to Hand 2 Prefixes` / `Hand to Hand Prefixes` / `Javelin Prefixes` / `Knife Prefixes` / `Knuckle Prefixes` / `Mace Prefixes` / `Necromancer Dagger Prefixes` / `Necromancer Polearm Prefixes` / `Paladin Sword Prefixes` / `Polearm Prefixes` / `Scepter Prefixes` / `Shuriken Prefixes` / `Sorceress Mana Blade Prefixes` / `Spear Prefixes` / `Sword Prefixes` / `Throwing Axe Prefixes` / `Throwing Knife Prefixes` / `Voidblade Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Diablo's | 1 | 90 | — | 75 | 1 | Ethereal (Cannot be Repaired)<br>Indestructible |

### Group 176

> 标题补充：4 档 · 2 个部位 · Other

适用部位：`Bow Quiver Prefixes` / `Crossbow Quiver Prefixes`

| Name | Rare | Min iLvl | Max iLvl | Req Lvl | Rarity | Stats |
|---|---|---|---|---|---|---|
| Shimmering | 1 | 24 | 36 | 20 | 4 | All Resists +(3 to 7) |
| Rainbow | 1 | 36 | 48 | 30 | 4 | All Resists +(8 to 15) |
| Scintillating | 1 | 48 | — | 40 | 2 | All Resists +(16 to 25) |
| Prismatic | 1 | 60 | — | 50 | 2 | All Resists +(26 to 30) |

## 优质（Superior）词缀

`Superior` 是白色底材自带的固定加成，不是随机词缀。
共 52 个部位有独立的 Superior 表，但内容高度重合（如 25 个武器部位共用同一份 37 行）。

### 优质组 1（25 个部位共用，37 行）

适用部位：`Amazon Javelin Superior` / `Amazon Spear Superior` / `Assassin 1H Katana Superior` / `Assassin 2H Katana Superior` / `Axe Superior` / `Barbarian Javs Superior` / `Blunt Superior` / `Club Superior` / `Hammer Superior` / `Hand to Hand Superior` / `Javelin Superior` / `Knife Superior` / `Knuckle Superior` / `Mace Superior` / `Necromancer Polearm Superior` / `Paladin Sword Superior` / `Polearm Superior` / `Scepter Superior` / `Shuriken Superior` / `Sorceress Mana Blade Superior` / `Spear Superior` / `Sword Superior` / `Throwing Axe Superior` / `Throwing Knife Superior` / `Voidblade Superior`

| Rarity | Stats |
|---|---|
| 10 | +(50 to 100) to Attack Rating |
| 50 | +(101 to 200) to Attack Rating |
| 1 | +(201 to 300) to Attack Rating |
| 1 | +(301 to 500) to Attack Rating |
| 1 | +(25 to 50)% Enhanced Damage |
| 25 | +(51 to 100)% Enhanced Damage |
| 10 | +(101 to 150)% Enhanced Damage |
| 100 | +1 to All Skills |
| 25 | -(5 to 10)% Target Defense |
| 5 | -(11 to 20)% Target Defense |

#### 优质组 1（25 个部位共用，37 行）（表2）

| Rarity | Stats |
|---|---|
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | +(5 to 10)% Deadly Strike |
| 25 | +(11 to 20)% Deadly Strike |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 100 | -(5 to 10)% to Enemy Physical Damage Resist |
| 50 | -(11 to 20)% to Enemy Physical Damage Resist |
| 1 | +(5 to 10)% Chance of Crushing Blow |
| 25 | +(11 to 20)% Chance of Crushing Blow |

#### 优质组 1（25 个部位共用，37 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | Slows Target by +(5 to 10)% |
| 1 | Slows Target by +(11 to 20)% |
| 100 | +0.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +1 to Maximum Damage to Attacks (Based on Character Level) |
| 100 | +1.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +0.5% Enhanced Maximum Damage (Based on Character Level) |
| 5 | +1% Enhanced Maximum Damage (Based on Character Level) |
| 3 | +1.5% Enhanced Maximum Damage (Based on Character Level) |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |

#### 优质组 1（25 个部位共用，37 行）（表4）

| Rarity | Stats |
|---|---|
| 1 | +(5 to 10)% Deadly Strike Damage |
| 1 | +(11 to 20)% Deadly Strike Damage |
| 1 | +(21 to 30)% Deadly Strike Damage |
| 100 | +(1 to 3)% Physical Damage Leeched as Mana<br>+(1 to 3)% Physical Damage Leeched as Life |
| 100 | +(2 to 4)% Physical Damage Leeched as Mana<br>+(2 to 4)% Physical Damage Leeched as Life |
| 100 | +(5 to 8)% Physical Damage Leeched as Mana<br>+(5 to 8)% Physical Damage Leeched as Life |
| 100 | +(9 to 15)% Physical Damage Leeched as Mana<br>+(9 to 15)% Physical Damage Leeched as Life |

### 优质组 2（5 个部位共用，53 行）

适用部位：`Any Shield Superior` / `Auric Shields Superior` / `Grimoire Superior` / `Shield Superior` / `Voodoo Heads Superior`

| Rarity | Stats |
|---|---|
| 100 | +40% Enhanced Defense |
| 50 | +80% Enhanced Defense |
| 25 | +160% Enhanced Defense |
| 10 | +300% Enhanced Defense |
| 50 | +(5 to 10) to All Attributes |
| 25 | +(11 to 20) to All Attributes |
| 25 | +(4 to 8)% Bonus to All Attributes |
| 10 | +(9 to 15)% Bonus to All Attributes |
| 25 | Increase Maximum Mana +(5 to 10)% |
| 25 | Increase Maximum Mana +(11 to 15)% |

#### 优质组 2（5 个部位共用，53 行）（表2）

| Rarity | Stats |
|---|---|
| 100 | Increase Maximum Mana +(16 to 25)% |
| 50 | Increase Maximum Life +(5 to 10)% |
| 100 | Increase Maximum Life +(11 to 15)% |
| 25 | Increase Maximum Life +(16 to 25)% |
| 25 | All Resists +(10 to 20) |
| 10 | +(1 to 2)% to Maximum Magic Resist<br>+(1 to 2)% to All Maximum Resists |
| 100 | +1 to All Skills |
| 50 | Elemental Absorb (1 to 2)% |
| 25 | +(5 to 25)% to Experience Gained |
| 25 | +(5 to 10)% to Summon Life |

#### 优质组 2（5 个部位共用，53 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | +(11 to 20)% to Summon Life |
| 25 | +(4 to 8)% to Summon All Resists |
| 5 | +(9 to 15)% to Summon All Resists |
| 5 | +(3 to 7)% to Summon Physical and Magic Resists |
| 5 | +(8 to 12)% to Summon Physical and Magic Resists |
| 100 | +(1 to 2)% Increased Chance of Blocking |
| 100 | +(2 to 3)% Increased Chance of Blocking |
| 100 | +(3 to 4)% Increased Chance of Blocking |
| 100 | +(5 to 8)% Increased Chance of Blocking |
| 100 | +(5 to 10) to Strength |

#### 优质组 2（5 个部位共用，53 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |

#### 优质组 2（5 个部位共用，53 行）（表5）

| Rarity | Stats |
|---|---|
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |

#### 优质组 2（5 个部位共用，53 行）（表6）

| Rarity | Stats |
|---|---|
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 3（5 个部位共用，52 行）

适用部位：`Circlet Superior` / `Helm Superior` / `Pelt Superior` / `Primal Helm Superior` / `Spirit Crown Superior`

| Rarity | Stats |
|---|---|
| 100 | +40% Enhanced Defense |
| 50 | +80% Enhanced Defense |
| 25 | +160% Enhanced Defense |
| 50 | +(5 to 10) to All Attributes |
| 25 | +(11 to 20) to All Attributes |
| 25 | +(4 to 8)% Bonus to All Attributes |
| 10 | +(9 to 15)% Bonus to All Attributes |
| 25 | Increase Maximum Mana +(5 to 10)% |
| 25 | Increase Maximum Mana +(11 to 15)% |
| 100 | Increase Maximum Mana +(16 to 25)% |

#### 优质组 3（5 个部位共用，52 行）（表2）

| Rarity | Stats |
|---|---|
| 50 | Increase Maximum Life +(5 to 10)% |
| 100 | Increase Maximum Life +(11 to 15)% |
| 25 | Increase Maximum Life +(16 to 25)% |
| 25 | All Resists +(10 to 20) |
| 100 | +1 to All Skills |
| 25 | +(5 to 10) to Light Radius |
| 5 | +(11 to 20) to Light Radius |
| 25 | +(5 to 25)% to Experience Gained |
| 25 | +(5 to 10)% to Summon Life |
| 1 | +(4 to 8)% Skill Cooldown Reduction |

#### 优质组 3（5 个部位共用，52 行）（表3）

| Rarity | Stats |
|---|---|
| 1 | +(9 to 15)% Skill Cooldown Reduction |
| 25 | +(4 to 8)% to Summon All Resists |
| 5 | +(3 to 7)% to Summon Physical and Magic Resists |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |

#### 优质组 3（5 个部位共用，52 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(1 to 3)% Increased Effect of Socketed Runes |

#### 优质组 3（5 个部位共用，52 行）（表5）

| Rarity | Stats |
|---|---|
| 100 | +(4 to 6)% Increased Effect of Socketed Runes |
| 100 | +(7 to 9)% Increased Effect of Socketed Runes |
| 100 | +(10 to 20)% Increased Effect of Socketed Runes |
| 100 | +1 to Maximum Curses |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |

#### 优质组 3（5 个部位共用，52 行）（表6）

| Rarity | Stats |
|---|---|
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 4（3 个部位共用，53 行）

适用部位：`Body Armor Superior` / `Cloak Superior` / `Robe Superior`

| Rarity | Stats |
|---|---|
| 100 | +40% Enhanced Defense |
| 50 | +80% Enhanced Defense |
| 25 | +160% Enhanced Defense |
| 10 | +300% Enhanced Defense |
| 50 | +(5 to 10) to All Attributes |
| 25 | +(11 to 20) to All Attributes |
| 25 | +(4 to 8)% Bonus to All Attributes |
| 10 | +(9 to 15)% Bonus to All Attributes |
| 25 | Increase Maximum Mana +(5 to 10)% |
| 25 | Increase Maximum Mana +(11 to 15)% |

#### 优质组 4（3 个部位共用，53 行）（表2）

| Rarity | Stats |
|---|---|
| 100 | Increase Maximum Mana +(16 to 25)% |
| 50 | Increase Maximum Life +(5 to 10)% |
| 100 | Increase Maximum Life +(11 to 15)% |
| 25 | Increase Maximum Life +(16 to 25)% |
| 25 | All Resists +(10 to 20) |
| 10 | +(1 to 2)% to Maximum Magic Resist<br>+(1 to 2)% to All Maximum Resists |
| 100 | +1 to All Skills |
| 50 | Elemental Absorb (1 to 2)% |
| 25 | +(5 to 25)% to Experience Gained |
| 25 | +(5 to 10)% to Summon Life |

#### 优质组 4（3 个部位共用，53 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | +(11 to 20)% to Summon Life |
| 25 | +(4 to 8)% to Summon All Resists |
| 5 | +(9 to 15)% to Summon All Resists |
| 5 | +(3 to 7)% to Summon Physical and Magic Resists |
| 5 | +(8 to 12)% to Summon Physical and Magic Resists |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |

#### 优质组 4（3 个部位共用，53 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |

#### 优质组 4（3 个部位共用，53 行）（表5）

| Rarity | Stats |
|---|---|
| 100 | +(26 to 50) to Energy |
| 100 | Curse Duration Reduced by (5 to 10)% |
| 100 | Curse Duration Reduced by (11 to 15)% |
| 100 | Curse Duration Reduced by (16 to 25)% |
| 100 | Curse Duration Reduced by (26 to 50)% |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |

#### 优质组 4（3 个部位共用，53 行）（表6）

| Rarity | Stats |
|---|---|
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 5（3 个部位共用，38 行）

适用部位：`Claw Superior` / `Hand to Hand 1 Superior` / `Hand to Hand 2 Superior`

| Rarity | Stats |
|---|---|
| 10 | +(50 to 100) to Attack Rating |
| 50 | +(101 to 200) to Attack Rating |
| 1 | +(201 to 300) to Attack Rating |
| 1 | +(301 to 500) to Attack Rating |
| 1 | +(25 to 50)% Enhanced Damage |
| 25 | +(51 to 100)% Enhanced Damage |
| 10 | +(101 to 150)% Enhanced Damage |
| 100 | +1 to All Skills |
| 25 | -(5 to 10)% Target Defense |
| 5 | -(11 to 20)% Target Defense |

#### 优质组 5（3 个部位共用，38 行）（表2）

| Rarity | Stats |
|---|---|
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | +(5 to 10)% Deadly Strike |
| 25 | +(11 to 20)% Deadly Strike |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 100 | -(5 to 10)% to Enemy Physical Damage Resist |
| 50 | -(11 to 20)% to Enemy Physical Damage Resist |
| 1 | +(5 to 10)% Chance of Crushing Blow |
| 25 | +(11 to 20)% Chance of Crushing Blow |

#### 优质组 5（3 个部位共用，38 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | Slows Target by +(5 to 10)% |
| 1 | Slows Target by +(11 to 20)% |
| 100 | +0.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +1 to Maximum Damage to Attacks (Based on Character Level) |
| 100 | +1.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +0.5% Enhanced Maximum Damage (Based on Character Level) |
| 5 | +1% Enhanced Maximum Damage (Based on Character Level) |
| 3 | +1.5% Enhanced Maximum Damage (Based on Character Level) |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |

#### 优质组 5（3 个部位共用，38 行）（表4）

| Rarity | Stats |
|---|---|
| 25 | +1 to Trap Limit |
| 1 | +(5 to 10)% Deadly Strike Damage |
| 1 | +(11 to 20)% Deadly Strike Damage |
| 1 | +(21 to 30)% Deadly Strike Damage |
| 100 | +(1 to 3)% Physical Damage Leeched as Mana<br>+(1 to 3)% Physical Damage Leeched as Life |
| 100 | +(2 to 4)% Physical Damage Leeched as Mana<br>+(2 to 4)% Physical Damage Leeched as Life |
| 100 | +(5 to 8)% Physical Damage Leeched as Mana<br>+(5 to 8)% Physical Damage Leeched as Life |
| 100 | +(9 to 15)% Physical Damage Leeched as Mana<br>+(9 to 15)% Physical Damage Leeched as Life |

### 优质组 6（2 个部位共用，40 行）

适用部位：`Amazon Bow Superior` / `Bow Superior`

| Rarity | Stats |
|---|---|
| 10 | +(50 to 100) to Attack Rating |
| 50 | +(101 to 200) to Attack Rating |
| 1 | +(201 to 300) to Attack Rating |
| 1 | +(301 to 500) to Attack Rating |
| 1 | +(25 to 50)% Enhanced Damage |
| 25 | +(51 to 100)% Enhanced Damage |
| 10 | +(101 to 150)% Enhanced Damage |
| 100 | +1 to All Skills |
| 25 | -(5 to 10)% Target Defense |
| 5 | -(11 to 20)% Target Defense |

#### 优质组 6（2 个部位共用，40 行）（表2）

| Rarity | Stats |
|---|---|
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | +(5 to 10)% Deadly Strike |
| 25 | +(11 to 20)% Deadly Strike |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 100 | -(5 to 10)% to Enemy Physical Damage Resist |
| 50 | -(11 to 20)% to Enemy Physical Damage Resist |
| 1 | +(5 to 10)% Chance of Crushing Blow |
| 25 | +(11 to 20)% Chance of Crushing Blow |

#### 优质组 6（2 个部位共用，40 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | Slows Target by +(5 to 10)% |
| 1 | Slows Target by +(11 to 20)% |
| 100 | +0.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +1 to Maximum Damage to Attacks (Based on Character Level) |
| 100 | +1.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +0.5% Enhanced Maximum Damage (Based on Character Level) |
| 5 | +1% Enhanced Maximum Damage (Based on Character Level) |
| 3 | +1.5% Enhanced Maximum Damage (Based on Character Level) |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |

#### 优质组 6（2 个部位共用，40 行）（表4）

| Rarity | Stats |
|---|---|
| 1 | +(5 to 10)% Deadly Strike Damage |
| 1 | +(11 to 20)% Deadly Strike Damage |
| 1 | +(21 to 30)% Deadly Strike Damage |
| 100 | +(5 to 10)% Projectile Speed |
| 100 | +(11 to 15)% Projectile Speed |
| 100 | +(16 to 25)% Projectile Speed |
| 100 | +(1 to 3)% Physical Damage Leeched as Mana<br>+(1 to 3)% Physical Damage Leeched as Life |
| 100 | +(2 to 4)% Physical Damage Leeched as Mana<br>+(2 to 4)% Physical Damage Leeched as Life |
| 100 | +(5 to 8)% Physical Damage Leeched as Mana<br>+(5 to 8)% Physical Damage Leeched as Life |
| 100 | +(9 to 15)% Physical Damage Leeched as Mana<br>+(9 to 15)% Physical Damage Leeched as Life |

### 优质组 7（1 个部位共用，49 行）

适用部位：`Belt Superior`

| Rarity | Stats |
|---|---|
| 25 | +(5 to 10)% Bonus to Strength |
| 25 | Physical Resist: +(5 to 10)% |
| 100 | +40% Enhanced Defense |
| 50 | +80% Enhanced Defense |
| 25 | +160% Enhanced Defense |
| 50 | +(5 to 10) to All Attributes |
| 25 | +(11 to 20) to All Attributes |
| 25 | +(4 to 8)% Bonus to All Attributes |
| 10 | +(9 to 15)% Bonus to All Attributes |
| 25 | Increase Maximum Mana +(5 to 10)% |

#### 优质组 7（1 个部位共用，49 行）（表2）

| Rarity | Stats |
|---|---|
| 25 | Increase Maximum Mana +(11 to 15)% |
| 100 | Increase Maximum Mana +(16 to 25)% |
| 50 | Increase Maximum Life +(5 to 10)% |
| 100 | Increase Maximum Life +(11 to 15)% |
| 25 | Increase Maximum Life +(16 to 25)% |
| 25 | All Resists +(10 to 20) |
| 100 | +1 to All Skills |
| 25 | +(5 to 25)% to Experience Gained |
| 25 | +(5 to 10)% to Summon Life |
| 25 | +(4 to 8)% to Summon All Resists |

#### 优质组 7（1 个部位共用，49 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | +(3 to 7)% to Summon Physical and Magic Resists |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |

#### 优质组 7（1 个部位共用，49 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(2 to 5)% Utility Potion Effectiveness |
| 100 | +(6 to 10)% Utility Potion Effectiveness |
| 100 | +(11 to 15)% Utility Potion Effectiveness |

#### 优质组 7（1 个部位共用，49 行）（表5）

| Rarity | Stats |
|---|---|
| 100 | +(16 to 25)% Utility Potion Effectiveness |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 8（1 个部位共用，50 行）

适用部位：`Boots Superior`

| Rarity | Stats |
|---|---|
| 25 | +(5 to 10)% Bonus to Dexterity |
| 25 | +(10 to 20)% Faster Run/Walk |
| 100 | +40% Enhanced Defense |
| 50 | +80% Enhanced Defense |
| 25 | +160% Enhanced Defense |
| 50 | +(5 to 10) to All Attributes |
| 25 | +(11 to 20) to All Attributes |
| 25 | +(4 to 8)% Bonus to All Attributes |
| 10 | +(9 to 15)% Bonus to All Attributes |
| 25 | Increase Maximum Mana +(5 to 10)% |

#### 优质组 8（1 个部位共用，50 行）（表2）

| Rarity | Stats |
|---|---|
| 25 | Increase Maximum Mana +(11 to 15)% |
| 100 | Increase Maximum Mana +(16 to 25)% |
| 50 | Increase Maximum Life +(5 to 10)% |
| 100 | Increase Maximum Life +(11 to 15)% |
| 25 | Increase Maximum Life +(16 to 25)% |
| 25 | All Resists +(10 to 20) |
| 100 | +1 to All Skills |
| 25 | +(5 to 25)% to Experience Gained |
| 25 | +(5 to 10)% to Summon Life |
| 25 | +(4 to 8)% to Summon All Resists |

#### 优质组 8（1 个部位共用，50 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | +(3 to 7)% to Summon Physical and Magic Resists |
| 1 | You can phase through enemies |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |

#### 优质组 8（1 个部位共用，50 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(1 to 3)% Total Gold from Monsters |
| 100 | +(4 to 6)% Total Gold from Monsters |

#### 优质组 8（1 个部位共用，50 行）（表5）

| Rarity | Stats |
|---|---|
| 100 | +(7 to 9)% Total Gold from Monsters |
| 100 | +(10 to 20)% Total Gold from Monsters |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 9（1 个部位共用，55 行）

适用部位：`Gloves Superior`

| Rarity | Stats |
|---|---|
| 25 | +(5 to 10)% Bonus to Energy |
| 25 | +(10 to 20)% Increased Attack Speed<br>+(10 to 20)% Faster Cast Rate |
| 100 | +40% Enhanced Defense |
| 50 | +80% Enhanced Defense |
| 25 | +160% Enhanced Defense |
| 50 | +(5 to 10) to All Attributes |
| 25 | +(11 to 20) to All Attributes |
| 25 | +(4 to 8)% Bonus to All Attributes |
| 10 | +(9 to 15)% Bonus to All Attributes |
| 25 | Increase Maximum Mana +(5 to 10)% |

#### 优质组 9（1 个部位共用，55 行）（表2）

| Rarity | Stats |
|---|---|
| 25 | Increase Maximum Mana +(11 to 15)% |
| 100 | Increase Maximum Mana +(16 to 25)% |
| 50 | Increase Maximum Life +(5 to 10)% |
| 100 | Increase Maximum Life +(11 to 15)% |
| 25 | Increase Maximum Life +(16 to 25)% |
| 25 | All Resists +(10 to 20) |
| 100 | +1 to All Skills |
| 25 | +(5 to 25)% to Experience Gained |
| 25 | +(5 to 10)% to Summon Life |
| 25 | +(4 to 8)% to Summon All Resists |

#### 优质组 9（1 个部位共用，55 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | +(3 to 7)% to Summon Physical and Magic Resists |
| 25 | +1 Mana on Striking |
| 5 | +1 Life on Striking |
| 100 | +(1 to 3)% Dodge Chance |
| 100 | +(4 to 6)% Dodge Chance |
| 100 | +(7 to 9)% Dodge Chance |
| 100 | +(10 to 15)% Dodge Chance |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |

#### 优质组 9（1 个部位共用，55 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |

#### 优质组 9（1 个部位共用，55 行）（表5）

| Rarity | Stats |
|---|---|
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(1 to 3)% Increased Effect of Socketed Gems |
| 100 | +(4 to 6)% Increased Effect of Socketed Gems |
| 100 | +(7 to 9)% Increased Effect of Socketed Gems |
| 100 | +(10 to 20)% Increased Effect of Socketed Gems |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |

#### 优质组 9（1 个部位共用，55 行）（表6）

| Rarity | Stats |
|---|---|
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 10（1 个部位共用，43 行）

适用部位：`Crossbow Superior`

| Rarity | Stats |
|---|---|
| 10 | +(50 to 100) to Attack Rating |
| 50 | +(101 to 200) to Attack Rating |
| 1 | +(201 to 300) to Attack Rating |
| 1 | +(301 to 500) to Attack Rating |
| 1 | +(25 to 50)% Enhanced Damage |
| 25 | +(51 to 100)% Enhanced Damage |
| 10 | +(101 to 150)% Enhanced Damage |
| 100 | +1 to All Skills |
| 25 | -(5 to 10)% Target Defense |
| 5 | -(11 to 20)% Target Defense |

#### 优质组 10（1 个部位共用，43 行）（表2）

| Rarity | Stats |
|---|---|
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | +(5 to 10)% Deadly Strike |
| 25 | +(11 to 20)% Deadly Strike |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 100 | -(5 to 10)% to Enemy Physical Damage Resist |
| 50 | -(11 to 20)% to Enemy Physical Damage Resist |
| 1 | +(5 to 10)% Chance of Crushing Blow |
| 25 | +(11 to 20)% Chance of Crushing Blow |

#### 优质组 10（1 个部位共用，43 行）（表3）

| Rarity | Stats |
|---|---|
| 5 | Slows Target by +(5 to 10)% |
| 1 | Slows Target by +(11 to 20)% |
| 100 | +0.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +1 to Maximum Damage to Attacks (Based on Character Level) |
| 100 | +1.5 to Maximum Damage to Attacks (Based on Character Level) |
| 25 | +0.5% Enhanced Maximum Damage (Based on Character Level) |
| 5 | +1% Enhanced Maximum Damage (Based on Character Level) |
| 3 | +1.5% Enhanced Maximum Damage (Based on Character Level) |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |

#### 优质组 10（1 个部位共用，43 行）（表4）

| Rarity | Stats |
|---|---|
| 1 | +(5 to 10)% Deadly Strike Damage |
| 1 | +(11 to 20)% Deadly Strike Damage |
| 1 | +(21 to 30)% Deadly Strike Damage |
| 100 | +(5 to 10)% Projectile Speed |
| 100 | +(11 to 15)% Projectile Speed |
| 100 | +(16 to 25)% Projectile Speed |
| 100 | -10% Total Crossbow Damage<br>+1 to Maximum Crossbow Bolts |
| 100 | +(20 to 25)% Total Crossbow Damage |
| 100 | Crossbow Reload Speed Limit Reduced by (4 to 5)% |
| 100 | +(1 to 3)% Physical Damage Leeched as Mana<br>+(1 to 3)% Physical Damage Leeched as Life |

#### 优质组 10（1 个部位共用，43 行）（表5）

| Rarity | Stats |
|---|---|
| 100 | +(2 to 4)% Physical Damage Leeched as Mana<br>+(2 to 4)% Physical Damage Leeched as Life |
| 100 | +(5 to 8)% Physical Damage Leeched as Mana<br>+(5 to 8)% Physical Damage Leeched as Life |
| 100 | +(9 to 15)% Physical Damage Leeched as Mana<br>+(9 to 15)% Physical Damage Leeched as Life |

### 优质组 11（1 个部位共用，34 行）

适用部位：`Druid Club Superior`

| Rarity | Stats |
|---|---|
| 100 | +1 to All Skills |
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 3 | +(5 to 10)% to Spell Damage |
| 3 | +(11 to 20)% to Spell Damage |
| 3 | +(15 to 35)% to Physical Spell Damage |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |

#### 优质组 11（1 个部位共用，34 行）（表2）

| Rarity | Stats |
|---|---|
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |

#### 优质组 11（1 个部位共用，34 行）（表3）

| Rarity | Stats |
|---|---|
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |

#### 优质组 11（1 个部位共用，34 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 12（1 个部位共用，35 行）

适用部位：`Necromancer Dagger Superior`

| Rarity | Stats |
|---|---|
| 100 | +1 to All Skills |
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 3 | +(5 to 10)% to Spell Damage |
| 3 | +(11 to 20)% to Spell Damage |
| 3 | +(15 to 35)% to Poison Spell Damage |
| 3 | +(15 to 35)% to Magic Spell Damage |
| 25 | +(5 to 25)% to Experience Gained |

#### 优质组 12（1 个部位共用，35 行）（表2）

| Rarity | Stats |
|---|---|
| 5 | Slain Monsters Rest in Peace |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |

#### 优质组 12（1 个部位共用，35 行）（表3）

| Rarity | Stats |
|---|---|
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |

#### 优质组 12（1 个部位共用，35 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 13（1 个部位共用，34 行）

适用部位：`Orb Superior`

| Rarity | Stats |
|---|---|
| 100 | +1 to All Skills |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 3 | +(5 to 10)% to Spell Damage |
| 3 | +(11 to 20)% to Spell Damage |
| 3 | +(15 to 35)% to Fire Spell Damage |
| 3 | +(15 to 35)% to Cold Spell Damage |
| 3 | +(15 to 35)% to Lightning Spell Damage |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |

#### 优质组 13（1 个部位共用，34 行）（表2）

| Rarity | Stats |
|---|---|
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |

#### 优质组 13（1 个部位共用，34 行）（表3）

| Rarity | Stats |
|---|---|
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |

#### 优质组 13（1 个部位共用，34 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 14（1 个部位共用，40 行）

适用部位：`Staff Superior`

| Rarity | Stats |
|---|---|
| 100 | +1 to All Skills |
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 3 | +(10 to 20)% to Spell Damage |
| 3 | +(21 to 40)% to Spell Damage |
| 3 | +(25 to 75)% to Fire Spell Damage |
| 3 | +(25 to 75)% to Cold Spell Damage |
| 3 | +(25 to 75)% to Lightning Spell Damage |

#### 优质组 14（1 个部位共用，40 行）（表2）

| Rarity | Stats |
|---|---|
| 3 | +(25 to 75)% to Poison Spell Damage |
| 3 | +(25 to 75)% to Magic Spell Damage |
| 3 | +(25 to 75)% to Physical Spell Damage |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |
| 5 | +1 to Non-Unique Summons Limit |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |

#### 优质组 14（1 个部位共用，40 行）（表3）

| Rarity | Stats |
|---|---|
| 100 | +(5 to 10) to Dexterity |
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |

#### 优质组 14（1 个部位共用，40 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(16 to 25) to Energy |
| 100 | +(26 to 50) to Energy |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

### 优质组 15（1 个部位共用，39 行）

适用部位：`Wand Superior`

| Rarity | Stats |
|---|---|
| 100 | +1 to All Skills |
| 25 | Adds 50%-100% Bleed Damage over %.2f seconds |
| 5 | Adds 101%-150% Bleed Damage over %.2f seconds |
| 100 | -(4 to 8)% to Enemy Magic Resist<br>-(4 to 8)% to Enemy Physical Damage Resist<br>-(6 to 12)% to Enemy Elemental And Poison Resists |
| 50 | -(6 to 12)% to Enemy Magic Resist<br>-(6 to 12)% to Enemy Physical Damage Resist<br>-(9 to 18)% to Enemy Elemental And Poison Resists |
| 3 | +(5 to 10)% to Spell Damage |
| 3 | +(11 to 20)% to Spell Damage |
| 3 | +(15 to 35)% to Fire Spell Damage |
| 3 | +(15 to 35)% to Cold Spell Damage |
| 3 | +(15 to 35)% to Lightning Spell Damage |

#### 优质组 15（1 个部位共用，39 行）（表2）

| Rarity | Stats |
|---|---|
| 3 | +(15 to 35)% to Poison Spell Damage |
| 3 | +(15 to 35)% to Magic Spell Damage |
| 3 | +(15 to 35)% to Physical Spell Damage |
| 25 | +(5 to 25)% to Experience Gained |
| 5 | Slain Monsters Rest in Peace |
| 100 | +(5 to 10) to Strength |
| 100 | +(11 to 15) to Strength |
| 100 | +(16 to 25) to Strength |
| 100 | +(26 to 50) to Strength |
| 100 | +(5 to 10) to Dexterity |

#### 优质组 15（1 个部位共用，39 行）（表3）

| Rarity | Stats |
|---|---|
| 100 | +(11 to 15) to Dexterity |
| 100 | +(16 to 25) to Dexterity |
| 100 | +(26 to 50) to Dexterity |
| 100 | +(5 to 10) to Vitality |
| 100 | +(11 to 15) to Vitality |
| 100 | +(16 to 25) to Vitality |
| 100 | +(26 to 50) to Vitality |
| 100 | +(5 to 10) to Energy |
| 100 | +(11 to 15) to Energy |
| 100 | +(16 to 25) to Energy |

#### 优质组 15（1 个部位共用，39 行）（表4）

| Rarity | Stats |
|---|---|
| 100 | +(26 to 50) to Energy |
| 100 | +(10 to 15) to Life |
| 100 | +(16 to 30) to Life |
| 100 | +(31 to 50) to Life |
| 100 | +(51 to 100) to Life |
| 100 | +(10 to 15) to Mana |
| 100 | +(16 to 30) to Mana |
| 100 | +(31 to 50) to Mana |
| 100 | +(51 to 100) to Mana |

## 附录：按部位反查

想知道「某个部位能出哪些词缀」，查这里。每个部位列出它包含的 Group 编号，
再回到上面的 Group 明细看具体档位。

- **Amazon Bow Prefixes**（15 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G166, G167, G168, G172
- **Amazon Bow Suffixes**（20 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G31, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Amazon Javelin Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Amazon Javelin Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Amazon Spear Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Amazon Spear Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Amulet Prefixes**（18 个 Group）：G107, G109, G110, G112, G114, G115, G116, G117, G118, G119, G120, G125, G145, G147, G155, G158, G172, G174
- **Amulet Suffixes**（35 个 Group）：G1, G2, G9, G10, G14, G15, G16, G17, G20, G22, G23, G26, G27, G28, G30, G31, G32, G35, G36, G37, G38, G39, G40, G41, G42, G43, G44, G45, G48, G51, G54, G55, G56, G57, G58
- **Any Shield Prefixes**（16 个 Group）：G101, G107, G112, G115, G116, G117, G118, G119, G120, G122, G125, G143, G144, G158, G164, G165
- **Any Shield Suffixes**（26 个 Group）：G1, G2, G3, G6, G8, G14, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G41, G42, G43, G44, G45, G50, G52, G58
- **Assassin 1H Katana Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Assassin 1H Katana Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Assassin 2H Katana Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Assassin 2H Katana Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Auric Shields Prefixes**（16 个 Group）：G101, G107, G112, G115, G116, G117, G118, G119, G120, G122, G125, G143, G144, G158, G164, G165
- **Auric Shields Suffixes**（26 个 Group）：G1, G2, G3, G6, G8, G14, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G41, G42, G43, G44, G45, G50, G52, G58
- **Axe Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Axe Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Barbarian Javs Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Barbarian Javs Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Belt Prefixes**（13 个 Group）：G101, G109, G112, G115, G117, G118, G119, G120, G122, G146, G155, G164, G165
- **Belt Suffixes**（21 个 Group）：G1, G2, G6, G10, G16, G17, G18, G20, G26, G27, G30, G31, G33, G34, G42, G50, G51, G52, G55, G58, G59
- **Blunt Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Blunt Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Body Armor Prefixes**（17 个 Group）：G101, G112, G115, G117, G118, G119, G120, G122, G125, G143, G144, G146, G155, G158, G164, G165, G172
- **Body Armor Suffixes**（28 个 Group）：G1, G2, G3, G6, G10, G14, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G35, G38, G41, G42, G43, G44, G45, G50, G52, G58, G59
- **Boots Prefixes**（13 个 Group）：G101, G108, G109, G112, G115, G117, G118, G119, G120, G122, G155, G156, G165
- **Boots Suffixes**（22 个 Group）：G1, G2, G3, G10, G16, G17, G18, G19, G20, G22, G23, G26, G27, G30, G31, G34, G42, G50, G51, G58, G59, G65
- **Bow Prefixes**（15 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G166, G167, G168, G172
- **Bow Quiver Prefixes**（18 个 Group）：G152, G153, G154, G155, G156, G157, G158, G159, G160, G161, G162, G163, G164, G165, G166, G167, G168, G176
- **Bow Quiver Suffixes**（19 个 Group）：G3, G4, G7, G8, G9, G11, G12, G13, G14, G15, G18, G19, G20, G21, G22, G23, G24, G25, G26
- **Bow Suffixes**（20 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G31, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Circlet Prefixes**（23 个 Group）：G101, G102, G105, G109, G110, G112, G114, G115, G116, G117, G118, G119, G120, G121, G122, G123, G124, G125, G137, G147, G158, G167, G169
- **Circlet Suffixes**（39 个 Group）：G1, G2, G3, G6, G9, G10, G14, G15, G16, G17, G18, G19, G20, G22, G23, G24, G26, G27, G28, G30, G31, G32, G33, G34, G35, G36, G37, G38, G39, G40, G41, G42, G43, G44, G45, G50, G51, G58, G59
- **Claw Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Claw Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Cloak Prefixes**（17 个 Group）：G101, G112, G115, G117, G118, G119, G120, G122, G125, G143, G144, G146, G155, G158, G164, G165, G172
- **Cloak Suffixes**（28 个 Group）：G1, G2, G3, G6, G10, G14, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G35, G38, G41, G42, G43, G44, G45, G50, G52, G58, G59
- **Club Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Club Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Crossbow Prefixes**（15 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G166, G167, G168, G172
- **Crossbow Quiver Prefixes**（18 个 Group）：G152, G153, G154, G155, G156, G157, G158, G159, G160, G161, G162, G163, G164, G165, G166, G167, G168, G176
- **Crossbow Quiver Suffixes**（18 个 Group）：G3, G7, G8, G9, G11, G12, G13, G14, G15, G18, G19, G20, G21, G22, G23, G24, G25, G26
- **Crossbow Suffixes**（20 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G31, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Druid Club Prefixes**（19 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G147, G155, G157, G158, G161, G166, G167, G168, G172, G175
- **Druid Club Suffixes**（22 个 Group）：G4, G5, G7, G9, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Gloves Prefixes**（13 个 Group）：G101, G109, G110, G112, G115, G117, G118, G119, G120, G122, G125, G155, G165
- **Gloves Suffixes**（23 个 Group）：G1, G2, G7, G10, G16, G17, G18, G20, G22, G23, G26, G27, G28, G30, G31, G34, G42, G48, G50, G51, G54, G58, G59
- **Grand Charm Prefixes**（17 个 Group）：G101, G103, G104, G109, G110, G111, G115, G116, G117, G118, G119, G120, G125, G149, G150, G152, G153
- **Grand Charm Suffixes**（19 个 Group）：G6, G10, G11, G12, G13, G15, G18, G19, G21, G22, G24, G30, G31, G32, G33, G34, G35, G36, G37
- **Grimoire Prefixes**（16 个 Group）：G101, G107, G112, G115, G116, G117, G118, G119, G120, G122, G125, G143, G144, G158, G164, G165
- **Grimoire Suffixes**（26 个 Group）：G1, G2, G3, G6, G8, G14, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G41, G42, G43, G44, G45, G50, G52, G58
- **Hammer Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Hammer Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Hand to Hand 1 Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Hand to Hand 1 Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Hand to Hand 2 Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Hand to Hand 2 Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Hand to Hand Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Hand to Hand Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Helm Prefixes**（12 个 Group）：G101, G112, G115, G117, G118, G119, G120, G122, G147, G158, G167, G169
- **Helm Suffixes**（25 个 Group）：G1, G2, G3, G6, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G32, G33, G34, G41, G42, G43, G44, G45, G50, G58, G59
- **Javelin Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Javelin Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Jewel Prefixes**（26 个 Group）：G14, G101, G107, G108, G109, G110, G112, G114, G115, G116, G117, G121, G123, G125, G142, G143, G144, G145, G146, G147, G148, G149, G150, G151, G153, G158
- **Jewel Suffixes**（22 个 Group）：G3, G6, G7, G10, G12, G13, G14, G16, G17, G18, G19, G21, G22, G23, G26, G31, G32, G33, G34, G35, G36, G37
- **Knife Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Knife Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Knuckle Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Knuckle Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Large Charm Prefixes**（17 个 Group）：G101, G103, G104, G109, G110, G111, G115, G116, G117, G118, G119, G120, G125, G149, G150, G152, G153
- **Large Charm Suffixes**（20 个 Group）：G5, G6, G10, G11, G12, G13, G15, G18, G19, G21, G22, G24, G30, G31, G32, G33, G34, G35, G36, G37
- **Mace Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Mace Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Necromancer Dagger Prefixes**（18 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G157, G158, G161, G166, G167, G168, G172, G175
- **Necromancer Dagger Suffixes**（22 个 Group）：G4, G5, G7, G9, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Necromancer Polearm Prefixes**（19 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G147, G155, G157, G158, G161, G166, G167, G168, G172, G175
- **Necromancer Polearm Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Orb Prefixes**（9 个 Group）：G102, G121, G122, G137, G147, G155, G157, G158, G172
- **Orb Suffixes**（12 个 Group）：G1, G3, G9, G10, G24, G28, G48, G50, G58, G59, G62, G63
- **Paladin Sword Prefixes**（16 个 Group）：G105, G110, G111, G121, G122, G123, G124, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Paladin Sword Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Pelt Prefixes**（13 个 Group）：G101, G112, G115, G117, G118, G119, G120, G122, G125, G147, G158, G167, G169
- **Pelt Suffixes**（27 个 Group）：G1, G2, G3, G6, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G32, G33, G34, G35, G38, G41, G42, G43, G44, G45, G50, G58, G59
- **Polearm Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Polearm Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Primal Helm Prefixes**（13 个 Group）：G101, G112, G115, G117, G118, G119, G120, G122, G125, G147, G158, G167, G169
- **Primal Helm Suffixes**（27 个 Group）：G1, G2, G3, G6, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G32, G33, G34, G35, G38, G41, G42, G43, G44, G45, G50, G58, G59
- **Ring Prefixes**（18 个 Group）：G109, G110, G112, G114, G115, G116, G117, G118, G119, G120, G121, G125, G145, G147, G155, G158, G172, G174
- **Ring Suffixes**（30 个 Group）：G1, G2, G9, G10, G14, G15, G16, G17, G20, G22, G23, G26, G27, G28, G30, G31, G32, G41, G42, G43, G44, G45, G48, G51, G54, G55, G56, G57, G58, G59
- **Robe Prefixes**（17 个 Group）：G101, G112, G115, G117, G118, G119, G120, G122, G125, G143, G144, G146, G155, G158, G164, G165, G172
- **Robe Suffixes**（28 个 Group）：G1, G2, G3, G6, G10, G14, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G35, G38, G41, G42, G43, G44, G45, G50, G52, G58, G59
- **Scepter Prefixes**（18 个 Group）：G105, G110, G111, G112, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Scepter Suffixes**（23 个 Group）：G4, G5, G7, G9, G10, G14, G15, G20, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G57, G58, G59, G63
- **Shield Prefixes**（16 个 Group）：G101, G107, G112, G115, G116, G117, G118, G119, G120, G122, G125, G143, G144, G158, G164, G165
- **Shield Suffixes**（26 个 Group）：G1, G2, G3, G6, G8, G14, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G41, G42, G43, G44, G45, G50, G52, G58
- **Shuriken Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Shuriken Suffixes**（18 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G46, G47, G48, G53, G54, G56, G58, G59
- **Small Charm Prefixes**（16 个 Group）：G101, G103, G104, G109, G110, G111, G115, G116, G117, G118, G119, G120, G149, G150, G152, G153
- **Small Charm Suffixes**（21 个 Group）：G5, G6, G10, G11, G12, G13, G15, G18, G19, G21, G22, G24, G30, G31, G32, G33, G34, G35, G36, G37, G38
- **Sorceress Mana Blade Prefixes**（27 个 Group）：G102, G105, G107, G110, G111, G112, G114, G115, G121, G122, G123, G124, G125, G137, G143, G145, G146, G147, G155, G157, G158, G161, G166, G167, G168, G172, G175
- **Sorceress Mana Blade Suffixes**（21 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59, G62, G63
- **Spear Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Spear Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Spirit Crown Prefixes**（13 个 Group）：G101, G112, G115, G117, G118, G119, G120, G122, G125, G147, G158, G167, G169
- **Spirit Crown Suffixes**（25 个 Group）：G1, G2, G3, G6, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G32, G33, G34, G41, G42, G43, G44, G45, G50, G58, G59
- **Staff Prefixes**（17 个 Group）：G102, G107, G112, G114, G115, G121, G122, G125, G137, G143, G145, G146, G147, G155, G157, G158, G172
- **Staff Suffixes**（23 个 Group）：G1, G3, G9, G10, G20, G24, G25, G27, G28, G30, G31, G32, G33, G34, G48, G50, G51, G55, G57, G58, G59, G62, G63
- **Sword Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Sword Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Throwing Axe Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Throwing Axe Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Throwing Knife Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Throwing Knife Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Voidblade Prefixes**（17 个 Group）：G105, G110, G111, G121, G122, G123, G124, G125, G137, G155, G158, G161, G166, G167, G168, G172, G175
- **Voidblade Suffixes**（19 个 Group）：G4, G5, G7, G10, G14, G15, G24, G25, G28, G30, G34, G46, G47, G48, G53, G54, G56, G58, G59
- **Voodoo Heads Prefixes**（16 个 Group）：G101, G107, G112, G115, G116, G117, G118, G119, G120, G122, G125, G143, G144, G158, G164, G165
- **Voodoo Heads Suffixes**（26 个 Group）：G1, G2, G3, G6, G8, G14, G15, G16, G17, G18, G20, G24, G26, G27, G30, G31, G33, G34, G41, G42, G43, G44, G45, G50, G52, G58
- **Wand Prefixes**（17 个 Group）：G102, G107, G112, G114, G115, G121, G122, G125, G137, G143, G145, G146, G147, G155, G157, G158, G172
- **Wand Suffixes**（23 个 Group）：G1, G3, G9, G10, G20, G24, G25, G27, G28, G30, G31, G32, G33, G34, G48, G50, G51, G55, G57, G58, G59, G62, G63

