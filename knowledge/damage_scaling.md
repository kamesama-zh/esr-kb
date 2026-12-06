# ESR 伤害加成归属机制（哪些技能吃哪种加成）

来源: 本机 `data/global/excel/skills.txt`（1638 技能）+ `missiles.txt`（4135 missile）
数据基线: 本机 mod **3.3.04**
更新: 2026-12-06（v2 修正：加入 missile 层判据）

## 这份文件解决什么问题

其他文件告诉你「某装备给 +X% 魔法伤害」，但**不告诉你哪些技能能吃到**。
本文件补上这一层：从数据表读出每个技能的伤害类型，从而判断「某技能 + 某词条」能否联动。

## 判断原理（三层，缺一层就会判错）

> **重要**：只看 `skills.txt` 的 `EType` 会判错。
> 实测 1638 个技能里有 **65 个**技能的伤害类型只能从 missile 层读出，
> 技能层 `EType` 是空的。月爆就是其中之一。

### 第 1 层：`skills.txt` 的 `EType` —— 技能自身声明的元素类型

引擎按 `EType` 自动套用对应 mastery 的百分比。这一层覆盖大多数直接伤害技能。

| EType 值 | 含义 | 吃哪个加成 | 技能数（全表） |
|---|---|---|---|
| `fire` | 火焰 | Fire Mastery（`passive_fire_mastery`） | 164 |
| `cold` | 冰寒 | Cold Mastery（`passive_cold_mastery`） | 116 |
| `ltng` | 闪电 | Lightning Mastery（`passive_ltng_mastery`） | 112 |
| `pois` | 毒素 | Poison Mastery（`passive_pois_mastery`） | 56 |
| `mag` | 魔法 | Magic Mastery（`passive_mag2_mastery`） | 98 |
| `stun` | 眩晕 | （眩晕非伤害类型，无对应 mastery） | 11 |
| （空） | 未声明 | **需查第 2 层** | 1081 |

### 第 2 层：`missiles.txt` 的 `EType` + `ApplyMastery` —— 真正结算伤害的地方

很多技能本身不声明 `EType`，而是**发射一个 missile**，由 missile 决定伤害类型。
判据是三个字段同时成立：

| 字段 | 要求 | 含义 |
|---|---|---|
| `EType` | 非空 | 该 missile 的伤害类型 |
| `ApplyMastery` | `= 1` | **是否套用该类型的 mastery 加成**（关键开关） |
| `Skill` | 等于本技能名，或为空 | 该 missile 的伤害归属哪个技能 |

`ApplyMastery=1` 是决定性字段：4135 个 missile 里只有 **367 个**开启它。
没有这个开关的 missile，即使 `EType` 非空也不吃 mastery 加成。

`Skill` 字段用于区分「本技能的伤害继承链」与「爆炸特效 / 废弃 old missile」——
实测有 164 条 missile 的 `EType` 与所属技能不一致，靠这个字段才能正确归属。

### 第 3 层：`SrcDam` —— 武器伤害百分比

`skills.txt` 的 `SrcDam` 非空表示按武器伤害百分比结算（如 `SrcDam=64` = 64% 武器伤害）。
这一层走**物理系加成**：增强伤害 ED%、力量/敏捷、武器精通。

> 三层可以叠加。典型例子 `Magic Arrow`：`EType=mag` + `SrcDam=32`，
> 意思是「按 32% 武器伤害结算，且这份伤害按魔法类型计算」——**两头都吃**。

## 各类型技能清单（玩家可用）

已过滤怪物/雇佣兵专用技能（名字含 Mon / Uber / Boss / Hireling）。
标 ★ 的是「技能层 `EType` 为空、靠 missile 层才吃到加成」的技能。

### 火焰伤害加成（共 121 个玩家技能）

吃 Fire Mastery（`passive_fire_mastery`）。

其中 14 个靠 missile 层判定（★）：`Dance of Death`、`Dance of Death Proc`、`Dragonscale Fires`、`Emberquake`、`Fire Enhanced Arrow`、`Fire Enhanced Axe`、`Fire Enhanced Fury`、`Fire Swarm`、`Fire Whirlwind Fire Trails`、`Fire Whirlwind Splash`、`Fury of Creation`、`Legendary Arrow`、`Overwhelm`、`Prismatic Shot`

- `Apocalypse` · `Baal Nova` · `Blaze` · `Blood Boil`
- `Boneflame Fires` · `Calamity` · `Catapult Spike Ball` · `CatapultMeteor`
- `CatapultMeteorDot` · `Conflagrate` · `Conflagrate Weapon Damage` · `Corrupt Zakarum Volcano`
- `CountessFirewall` · `Crucify` · `Crucify Proc` · ★`Dance of Death`
- ★`Dance of Death Proc` · `DesertTurret` · `DiabFire` · `DiabWall`
- `Diablogeddon` · `Dragon Breath` · `Dragon Tail` · `Dragon Talon`
- ★`Dragonscale Fires` · `Elemental Nova` · `Elemental Surge` · ★`Emberquake`
- `Empowered Enchant Fire` · `Enchant` · `Exploding Arrow` · `Fanatic Swing`
- `FetishInferno` · `FingerMageSpider` · `Fire Armor` · `Fire Ball`
- `Fire Ball Tainted` · `Fire Bolt` · `Fire Brand` · `Fire Cascade`
- `Fire Claws` · `Fire Claws Proc` · `Fire Enhanced Affix` · ★`Fire Enhanced Arrow`
- ★`Fire Enhanced Axe` · ★`Fire Enhanced Fury` · `Fire Flash` · `Fire Golem`
- `Fire Mastery` · `Fire Surge` · `Fire Surge Weapon Damage` · ★`Fire Swarm`
- ★`Fire Whirlwind Fire Trails` · ★`Fire Whirlwind Splash` · `Firestorm` · `Fists of Fire`
- `Fists of Fire Discharge` · `Flame Rift` · `Flame Wave` · `Flamebellow Fires`
- `Flameburst` · ★`Fury of Creation` · `Heat Death` · `Hellfire Lance`
- `Holy Fire` · `Holy Fire Defunct` · `Holy Fire Old` · `Immolation Arrow`
- `Imp Fire Missile` · `Imp Fireball` · `Imp Inferno` · `Incinerate`
- `Incinerate Proc` · `Inferno Fury` · ★`Legendary Arrow` · `Lucion Cleansing Flames`
- `Lucion Fire Stampede` · `Lucion Firestorm` · `Lucion High Priest Fire Ball` · `Lucion Meteor Wall`
- `Lucion Pounce` · `Lucion Pounce Bolt Damage` · `Meteor Goblin` · `Meteor Sentry`
- `Meteor Shower` · `Molten Boulder` · `Molten Focus` · `NecromageMissileFire`
- `NihlathakCorpseExplosion` · `Overseer Volley` · ★`Overwhelm` · `Phoenix Strike`
- `Phoenix Strike Discharge` · `PrimeFirewall` · ★`Prismatic Shot` · `Pyre Javelin`
- `Rain of Fire` · `Rathma Rain of Fire Enrage` · `Resist Fire` · `Righteous Fire`
- `Scorch` · `Scorch Weapon Damage` · `Seeking Flames` · `Sigil Death`
- `Sigil Death Explosion` · `Spectral Hit Fire` · `Spell Damage` · `Spike Nova Fire`
- `Triumvirate Orb` · `Twin Fangs` · `Twin Fangs Fire` · `Unholy Nova Fire`
- `Vampire Meteor Fire Ref` · `VampireFireball` · `VampireFirewall` · `VampireMeteor`
- `Volcano` · `Wake of Destruction Sentry` · `Weapon Mastery Bonuses` · `Wild Airs of the Elements`
- `Wrath of Asmodeus Conflagrate`

### 冰寒伤害加成（共 88 个玩家技能）

吃 Cold Mastery（`passive_cold_mastery`）。

其中 13 个靠 missile 层判定（★）：`Annihilation`、`Cold Enhanced Arrow`、`Cold Enhanced Axe`、`Cold Enhanced Fury`、`Doom Dual Nova`、`Execute`、`Execute Discharge`、`Fend`、`Hatchet Flurry`、`Horizon Tornado`、`Nord Tenderizer Bolts`、`Tornado Shot`、`Zeal`

- `Absolute Zero` · ★`Annihilation` · `Baal Cold Missiles` · `Blades of Ice`
- `Blades of Ice Discharge` · `Blizzard` · `CatapultBlizzard` · `Cold Arrow`
- `Cold Blast` · `Cold Brand` · `Cold Enchant` · `Cold Enhanced Affix`
- ★`Cold Enhanced Arrow` · ★`Cold Enhanced Axe` · ★`Cold Enhanced Fury` · `Cold Flash`
- `Cold Mastery` · `Cold Surge` · `Cold Wave` · `Corrupt Zakarum Fanaticism`
- `Corrupt Zakarum Permafrost` · `Corrupt Zakarum Teleport` · `Degen Curse Cold` · `DiabCold`
- ★`Doom Dual Nova` · `Empowered Enchant Cold` · `Eternal Winter` · ★`Execute`
- ★`Execute Discharge` · ★`Fend` · `Freezing Arrow` · `Freezing Claws`
- `Freezing Claws Proc` · `Frost Javelin` · `Frost Nova` · `Frostwind Spell Damage`
- `Frostwind Weapon Damage` · `Frozen Blast` · `Frozen Cascade` · `Frozen Orb Goblin`
- `Frozen Soul` · `Glacial Focus` · `Glacial Inferno` · `Glacial Spike`
- `Hailstorm` · ★`Hatchet Flurry` · `Hell Pendulum` · `Holy Freeze`
- `Holy Freeze Old` · ★`Horizon Tornado` · `Horror Arctic Blast` · `Hurricane`
- `Hypothermia` · `Ice Blink` · `Ice Bolt` · `Ice Explosion`
- `Ice Fangs` · `Lich King Cold Nova` · `Lich King Pounce` · `Lich King Valkyrie Bolt`
- `Mana Shards` · `MephFrostNova` · `MephistoMissile` · `NecromageMissileCold`
- ★`Nord Tenderizer Bolts` · `Orb of Winter` · `Orb of the Mist` · `Permafrost`
- `Phoenix Strike Cold Discharge` · `Raging Gale` · `Religious Fanatic Glacial Spike` · `Resist Cold`
- `ShamanIce` · `Shiver Armor` · `Soul Shiver` · `Spectral Hit Cold`
- `Spike Nova Cold` · `The Lich King Cold Wave` · ★`Tornado Shot` · `Twin Fangs Cold`
- `Unholy Nova Cold` · `Vengeance` · `Vengeance Proc` · `Vengeful Spirit`
- `Whirlpool` · `Whirlpool Proc` · `Winged Embrace` · ★`Zeal`

### 闪电伤害加成（共 97 个玩家技能）

吃 Lightning Mastery（`passive_ltng_mastery`）。

其中 19 个靠 missile 层判定（★）：`Chain Lightning Djinn`、`Dragon Fury Discharge`、`Infinity Chain Lightning`、`Izeal Vise Contraptions`、`Lightning Enhanced Arrow`、`Lightning Enhanced Axe`、`Rain of Stars`、`Reap Thunder`、`Rupture of Stars`、`Shock Wave`、`Spearstorm`、`Stormlash`、`Stormshield Chain Lightning`、`Stormspire Lightning Storm`、`Super Nova`、`The Belt of Zeus Novas`、`Thor Hammer Chain Lightning`、`Thunder Star`、`Twinkle`

- `ArcaneTower` · `Axe Mastery Proc` · `Call of the Ancients` · `Catapult Charged Ball`
- `Chain Lightning` · ★`Chain Lightning Djinn` · `Charged Claws` · `Claws of Thunder`
- `Claws of Thunder Discharge` · `Conduit` · `Conduit Proc` · `Corrupt Zakarum Charged Bolt`
- `Death Sentry` · `Death Sentry Physical` · `DiabLight` · ★`Dragon Fury Discharge`
- `Empowered Enchant Lightning` · `Energy Shield` · `Frozen Blast Lightning Enhancement` · `Holy Shock`
- `Holy Shock Old` · `Hydra Baal's Vile Whisper` · `ImpBolt` · ★`Infinity Chain Lightning`
- ★`Izeal Vise Contraptions` · `Judgement` · `Judgement Proc` · `Lightning Arrow`
- `Lightning Brand` · `Lightning Cascade` · `Lightning Cascade Tainted` · `Lightning Enhanced Affix`
- ★`Lightning Enhanced Arrow` · ★`Lightning Enhanced Axe` · `Lightning Enhanced Leap Attack` · `Lightning Flash`
- `Lightning Fury` · `Lightning Hydra` · `Lightning Mastery` · `Lightning Nova Goblin`
- `Lightning Sentry` · `Lightning Strafe` · `Lightning Strike` · `Lightning Surge`
- `Lightning Warp` · `Maelstrom Cascade` · `Maelstrom Cascade Proc` · `NecromageMissileLightning`
- `Nova` · `Overload` · `Plasma Rain` · `Plasma Swarm`
- `PrimeLightning` · ★`Rain of Stars` · `Raven` · ★`Reap Thunder`
- `Religious Fanatic Lightning` · `Resist Lightning` · ★`Rupture of Stars` · `SCharged Strike Proc`
- `SThunder Storm` · `Schaefer Hammer Lightning Bolt` · `Shock Armor` · ★`Shock Wave`
- `Shock Web` · `Shocking Leap Attack` · ★`Spearstorm` · `Spectral Hit Lightning`
- `Spike Nova Lightning` · `Static Field` · `Static Focus` · `Steel Carapace Nova`
- `Storm Nexus` · `Storm of the Old Gods` · ★`Stormlash` · `Stormseeker`
- `Stormseeker Lightning` · ★`Stormshield Chain Lightning` · ★`Stormspire Lightning Storm` · ★`Super Nova`
- `Telekinesis` · `Teleport` · ★`The Belt of Zeus Novas` · ★`Thor Hammer Chain Lightning`
- ★`Thunder Star` · `Thunder Storm` · `Thunder Strike` · `Thunderclaws`
- `Thundergod Vigor Nova` · `Time Stop` · `Time Stop Conditional Proc` · `Trap Nova`
- ★`Twinkle` · `Unholy Nova Lightning` · `Wyrm Wrap Chain Lightning` · `Zap`
- `Zeus Bolts Aura`

### 毒素伤害加成（共 35 个玩家技能）

吃 Poison Mastery（`passive_pois_mastery`）。

其中 3 个靠 missile 层判定（★）：`Flurry of Shurikens`、`Shuriken`、`Shuriken Trap`

- `AndrialSpray` · `AndyPoisonBolt` · `Arcane Poison Nova` · `CatapultPlague`
- `Contagion` · `Corrupt Zakarum Poison Bolt` · `Corrupt Zakarum Poison Rain` · `Corrupted Poison Nova`
- `Cottonmouth Strike` · `Empowered Enchant Poison` · ★`Flurry of Shurikens` · `Mosquito`
- `NecromageMissilePoison` · `Plague Javelin` · `Poison Arrow` · `Poison Ball Rathma`
- `Poison Brand` · `Poison Dagger Proc` · `Poison Enhanced Arrow` · `Poison Enhanced Axe`
- `Poison Explosion` · `Poison Flurry Goblin` · `Poison Nova` · `Poison Nova Abyss Knight`
- `Poison Sentry` · `Poison Surge` · `Poison Weapon` · `Rabies`
- ★`Shuriken` · ★`Shuriken Trap` · `Spectral Hit Poison` · `Spike Nova Poison`
- `Unholy Nova Poison` · `Venom` · `Venom Veil`

### 魔法伤害加成（共 84 个玩家技能）

吃 Magic Mastery（`passive_mag2_mastery`）。

其中 13 个靠 missile 层判定（★）：`Blade Warp`、`Echoing Strike`、`Halaberd Reign Novas`、`Holy Bolt Nova`、`Holy Rain`、`Magic Enhanced Arrow`、`Magic Enhanced Axe`、`Moonstorm Arrows`、`Multiple Shot`、`Strafe`、`The Reaper Toll`、`The Redeemer Nova`、`Trinity`

- `Abyss` · `Azurewrath Magic Bolts Swarm` · `Baal Inferno` · `Berserk`
- `Berserk Fury` · `Berserk Fury Proc` · `Berserk Goat` · `Berserk Proc`
- ★`Blade Warp` · `Blessed Hammer` · `Blessed Hammer Weapon Damage` · `Bone Mastery`
- `Bone Spear` · `Bone Spear Rathma` · `Bone Spirit` · `Bone Spirit Abyss Knight`
- `Bone Spirit Cow` · `Bone Spirit Goblin` · `Bone Spirit Rathma` · `Bone Wave`
- `Charge` · `Charged Strike` · `Cleave` · `Concentrate`
- `Concentrate Proc` · `Corpse Explosion` · `Corrupt Zakarum Bone Spirit Lob` · `DeathSpell`
- `Drain Soul` · ★`Echoing Strike` · `Eldritch Blast` · `Empowered Enchant Magic`
- `Fist of the Heavens` · `Fist of the Heavens Weapon Damage` · `Gluttony` · ★`Halaberd Reign Novas`
- `Heaven Gate` · `Hellrust` · `Hells Gate` · `Holy Bolt`
- ★`Holy Bolt Nova` · `Holy Bolt Weapon Damage` · ★`Holy Rain` · `Howl`
- `Leap Attack` · `Lothar Wrath` · `Magic Arrow` · `Magic Brand`
- ★`Magic Enhanced Arrow` · ★`Magic Enhanced Axe` · `Magic Surge` · `Marrow Walking`
- `Marrow Walking DEFUNCT` · `Miasma Bolt` · `Miasma Chains` · `Mind Blast`
- `Mirrored Blades` · ★`Moonstorm Arrows` · ★`Multiple Shot` · `Psychic Hammer`
- `Reap Souls` · `Reap Souls Proc` · `Sanctuary` · `Singularity`
- `Smite` · `Soul Reaper Mastery` · `Soul Tide` · `Spike Nova Magic`
- `Spiritstorm` · `Stampede` · `Starfall` · ★`Strafe`
- `SuccubusBolt` · `The Living Dead Splash` · ★`The Reaper Toll` · ★`The Redeemer Nova`
- ★`Trinity` · `Umbral Flight` · `UnHolyBolt` · `War Cry`
- `Word of God` · `Wraith Flight Spirits` · `Wraithstep Damage` · `Wrath of the Ancients`

### 不吃任何元素/魔法加成的技能（共 823 个玩家技能）

这些技能无论堆多少魔法/元素伤害词条**都不会变强**，
只能靠 ED%、属性、武器精通、攻速提升。

其中**按武器伤害结算（有 `SrcDam`）**的 111 个是纯物理攻击技能：

- `Annihilation Cold DEFUNCT` · `Annihilation Fire DEFUNCT` · `Annihilation Lightning DEFUNCT` · `Annihilation Magic DEFUNCT`
- `Annihilation Physical DEFUNCT` · `Annihilation Poison DEFUNCT` · `Arioc Needles` · `Astreon Iron Maiden`
- `Atlastrust Slam` · `Attack` · `Axe Proc` · `Bash Proc`
- `Blade Nova` · `Blink Strike` · `Blizzard Cannon` · `BloodLordFrenzy`
- `Bloody Spear` · `Bolt Cascade` · `Broadhead` · `Buckshot`
- `Circle of Blades` · `Cleave Goat` · `Corrupt Zakarum Axe Flurry` · `Corrupt Zakarum Barrage`
- `Corrupt Zakarum Barrage Nova` · `Cyclone Armor Enhancement` · `Death Game Shurikens` · `DeathMaul`
- `Devastating Overwhelm` · `Devastating Shock Wave` · `Dragon Blade` · `Eaglehorn Lod Arrow`
- `Earth Shifter Shakes` · `Elemental Form` · `Emberquake Proc DEFUNCT` · `Executioner Justice Lod Nova`
- `Feral Rage` · `Fire Nova Golem` · `Frenzy` · `Frenzy Goat`
- `Frenzy Proc` · `Fury` · `Fury Proc` · `Genghis Khan Shock Wave`
- `Ghostflame Skull Nova` · `Goatman Cleave` · `Hand of Justice Debuff` · `Harpoon Ballista Attack`
- `Heart of the Succubi Aura` · `Hellrack Extra Hit` · `Iaigiri` · `Iron Salvo`
- `Jab` · `Kornac Slam` · `Lacerator Axe Proc` · `Last Wish Debuff`
- `Leviathan Shockwaves` · `Lightfoot Aura` · `Lightsabre Fury` · `Longshot`
- `Maija Menace Aura` · `Maul` · `Mjolnir Chaos Lightning` · `Moonstorm`
- `Multiple Shot Ballista Attack` · `Nightfall` · `Nosferatu Coil` · `Penta Damage Aura`
- `Permafrost Storm` · `Phantom Hatchets` · `Pounce` · `Pulverize`
- `Purification Nova` · `Ravage` · `Ricochet Javelin` · `Rift Shot`
- `Saracen Chance Aura` · `SerpentCharge` · `Shadow Dance` · `Shadow Descent`
- `Shock Wave Bear` · `Shock Wave Proc` · `Shower of Rocks` · `Shower of Rocks Cow`
- `Shuriken Trap No Pierce` · `Skeleton Bite` · `Spartacus Defense Explosion` · `Spearstorm Proc`
- `Spike Nova Proc` · `Spike Thorn Nova` · `Splintering Javelin` · `Steel Pillar`
- `Stone Crusher` · `The Gladiator Bane Nova` · `Throw` · `Tiger Strike`
- `Typhoon` · `Unholy Spikes` · `Unholy Strike` · `Vile Mother Egg`
- `Viperfork Charge` · `Warshrike` · `Werebear` · `Werewolf`
- `Whirlwind Splash` · `Widowmaker` · `Wind Brand` · `Windforce Lod Splash`
- `Windforce Lod Tornadoes` · `Windhammer Tornadoes` · `Zeal Proc`

## 案例：月光符文之语（Moonlight）的月爆吃魔法伤害吗

**结论：吃。** 月爆把 100% 物理伤害转换为魔法伤害，
`ApplyMastery=1` 让它套用 `passive_mag2_mastery`（Magic Mastery）。

### 为什么容易判错

`skills.txt` 里 `Moonstorm` 和 `Moonstorm Arrows` 的 `EType` **都是空的**，
只查技能表会得出「不吃」的错误结论。真正的伤害类型藏在第三层 missile 里。

### 伤害链路（四层，只有最后一层结算伤害）

| 层 | 名称 | `EType` | `ApplyMastery` | `DmgCalc1` | 作用 |
|---|---|---|---|---|---|
| 技能 | `Moonstorm` | 空 | — | — | 旋风式 buff 载体（`aurastate=whirlwind`） |
| 技能 | `Moonstorm Arrows` | 空 | — | — | 发射器（`srvdofunc=124`） |
| missile | `moonstormarrows` | 空 | — | — | 视觉弹体（`CelFile=GlacialSpike`） |
| missile | `moonstormarrowsfury` | 空 | — | — | 爆炸特效 |
| missile | **`moonstormarrowsbolt`** | **`mag`** | **`1`** | **`100`** | **★ 真正结算伤害** |

### 三条硬证据

**① missile 层声明了魔法类型并开启 mastery**

```
moonstormarrowsbolt:
  EType        = mag          # 伤害类型 = 魔法
  ApplyMastery = 1            # 套用魔法 mastery
  pSrvDmgFunc  = 1            # 复制来源伤害
  DmgCalc1     = 100          # 100% 复制
  Skill        = Moonstorm Arrows   # 归属本技能
```

**② 游戏内描述明确写着 100% 转魔法**

`skilldesc.txt` 中 `moonstorm` 行：

```
dsc2texta2 = phystomagicdesc
dsc2calca2 = 100
```

`phystomagicdesc` 的简体中文文本（`skills.json`）：

```
%d%% 物理伤害转化为魔法伤害
```

代入 `100` 后即：**「100% 物理伤害转化为魔法伤害」**。

**③ 与公认的「物理转魔法」技能结构完全同构**

`Berserk`（野蛮人狂战士）是原版公认的 100% 物理转魔法技能。两者对照：

| 字段 | `berserkmagicfurybolt`（Berserk） | `moonstormarrowsbolt`（月爆） |
|---|---|---|
| `EType` | `mag` | `mag` |
| `ApplyMastery` | `1` | `1` |
| `pSrvDmgFunc` | `1` | `1` |
| `DmgCalc1` | `100` | `100` |

四项**逐字段一致**。这不是巧合，是同一套伤害复制模板。

### 结论表

| 加成 | 月爆是否吃到 | 说明 |
|---|---|---|
| **魔法伤害加成**（Magic Spell Damage / `passive_mag2_mastery`） | **是** | missile 层 `EType=mag` + `ApplyMastery=1` |
| 火焰 / 冰寒 / 闪电 / 毒素伤害加成 | **否** | 转换目标是魔法，不是元素 |
| 增强伤害 ED% / 力量 / 敏捷 | **是** | 基数来自 `SrcDam=64`（64% 武器伤害） |
| 武器精通（Weapon Mastery） | **是** | 同上，走武器伤害基数 |
| 攻速 IAS | **是** | `UseAttackRate=1` |
| 技能等级（`+X to Moonstorm`） | **是** | 每级 `damagepercent = lvl*10` 提升基数 |

### 伤害公式拆解

```
基础伤害 = 武器伤害 × 64%              (SrcDam=64)
         × (1 + 10% × 技能等级)        (Moonstorm 的 aurastat2: damagepercent=lvl*10)
         × (1 + 魔法伤害加成%)          (passive_mag2_mastery，来自 Magic Mastery)
         × (1 + ED% + 力量/敏捷加成)    (物理系，作用于武器伤害基数)
```

注意 **ED% 和魔法加成是乘算的两段**：ED% 放大武器伤害基数，
魔法加成放大转换后的魔法伤害。所以两者对月爆**都有效**，且互不冲突。

> **实践含义**：月光符文之语自带的 `+15% to Magic Spell Damage` 对月爆**有效**。
> 堆魔法伤害词条（`Magic Mastery` 等级、`passive_mag2_mastery`）同样有效。

## 常见误区

1. **「只看 `skills.txt` 的 `EType` 就够了」** —— 错，这是本文档 v1 的错误。
   实测 65 个技能的 `EType` 为空但实际吃加成，因为伤害类型在 missile 层。
   涉及技能：`Moonstorm Arrows`、`Multiple Shot`、`Strafe`、`Trinity`、
   `Holy Rain`、`Blade Warp`、`Shuriken`、`Tornado Shot` 等。
2. **「`EType` 非空就一定吃 mastery」** —— 错。还要看 missile 的 `ApplyMastery`。
   4135 个 missile 里只有 367 个开了这个开关。
3. **「技能名/描述里有魔法二字，就吃魔法加成」** —— 不可靠，要看数据表。
4. **「+X% 全部技能伤害」是万能加成** —— 部分错。`spell-damage` 属性会把 6 个
   mastery stat 都加一遍，但技能不引用对应 stat 照样无效。
5. **「元素穿透 = 元素伤害加成」** —— 不同。穿透（pierce）降怪物抗性，
   加成（mastery）加自身伤害数值，两者是乘算关系。
6. **「召唤物伤害看召唤者」** —— 部分成立。召唤物有自己的加成 stat（`summon_*`），
   与玩家自身 mastery 是两套体系。

## 数据溯源

| 结论 | 数据来源 |
|---|---|
| 技能伤害类型（第 1 层） | `skills.txt` 的 `EType` 列 |
| missile 伤害类型与 mastery 开关（第 2 层） | `missiles.txt` 的 `EType` / `ApplyMastery` / `Skill` 列 |
| 武器伤害百分比（第 3 层） | `skills.txt` 的 `SrcDam` 列 |
| 月爆转换百分比 | `skilldesc.txt` 的 `dsc2texta2` / `dsc2calca2` |
| 游戏内显示文本 | `data/local/lng/strings/skills.json` 的 `phystomagicdesc` |
| mastery stat 定义 | `itemstatcost.txt` 的 `passive_*_mastery`（`op=11` 作用于对应伤害列） |
