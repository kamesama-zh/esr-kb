# ESR 伤害加成归属机制（哪些技能吃哪种加成）

来源: 本机 `data/global/excel/skills.txt`（1638 技能）的 `EType` 与 `SrcDam` 字段
数据基线: 本机 mod **3.3.04**
更新: 2026-12-06

## 这份文件解决什么问题

其他文件告诉你「某装备给 +X% 魔法伤害」，但**不告诉你哪些技能能吃到**。
本文件补上这一层：从技能表读出每个技能的伤害类型，从而判断「某技能 + 某词条」能否联动。

## 判断原理

ESR 的伤害加成**不是按技能描述文字判定**，而是看 `skills.txt` 的两个字段：

### 1. `EType` —— 元素类型（决定吃哪个 mastery）

引擎按 `EType` 自动把对应 mastery 的百分比加到该技能伤害上。`EType` 为空 = **不吃任何元素/魔法加成**。

| EType 值 | 含义 | 吃哪个加成 | 技能数 |
|---|---|---|---|
| `fire` | 火焰 | Fire Mastery（`passive_fire_mastery`） | 164 |
| `cold` | 冰寒 | Cold Mastery（`passive_cold_mastery`） | 116 |
| `ltng` | 闪电 | Lightning Mastery（`passive_ltng_mastery`） | 112 |
| `pois` | 毒素 | Poison Mastery（`passive_pois_mastery`） | 56 |
| `mag` | 魔法 | Magic Mastery（`passive_mag2_mastery`） | 98 |
| （空） | 无元素类型 | **不吃任何 mastery** | 1081 |
| `stun` | 眩晕（非伤害类型） | 无 | 11 |

### 2. `SrcDam` —— 武器伤害百分比

非空表示该技能**按武器伤害的百分比结算**（如 `SrcDam=64` 即 64% 武器伤害）。
这类技能走**物理系加成**：增强伤害 ED%、力量/敏捷加成、武器精通。

> 两个字段可以同时存在。例如 `Magic Arrow`（魔法箭）`EType=mag` 且 `SrcDam=32` ——
> 意思是「按 32% 武器伤害结算，并且这份伤害按魔法类型计算，吃魔法加成」。

## 各类型技能清单（玩家可用）

已过滤掉怪物专用技能（名字含 Mon / Uber / Boss）。

### 火焰伤害加成（`EType=fire`，共 113 个玩家技能）

吃 `Fire Mastery`（passive_fire_mastery）。

- `Apocalypse` · `Baal Nova` · `Blaze` · `Blood Boil`
- `Boneflame Fires` · `Calamity` · `Catapult Spike Ball` · `CatapultMeteor`
- `CatapultMeteorDot` · `Conflagrate` · `Conflagrate Weapon Damage` · `Corrupt Zakarum Volcano`
- `CountessFirewall` · `Crucify` · `Crucify Proc` · `DesertTurret`
- `DiabFire` · `DiabFireUber` · `DiabWall` · `DiabWallUber`
- `Diablogeddon` · `Dragon Breath` · `Dragon Tail` · `Dragon Talon`
- `Elemental Nova` · `Elemental Surge` · `Empowered Enchant Fire` · `Enchant`
- `Exploding Arrow` · `Fanatic Swing` · `FetishInferno` · `FingerMageSpider`
- `Fire Armor` · `Fire Ball` · `Fire Ball Tainted` · `Fire Bolt`
- `Fire Brand` · `Fire Cascade` · `Fire Claws` · `Fire Claws Proc`
- `Fire Enhanced Affix` · `Fire Flash` · `Fire Golem` · `Fire Mastery`
- `Fire Surge` · `Fire Surge Weapon Damage` · `Firestorm` · `Fists of Fire`
- `Fists of Fire Discharge` · `Flame Rift` · `Flame Wave` · `FlamePrisonUberBaal`
- `Flamebellow Fires` · `Flameburst` · `Heat Death` · `Hellfire Lance`
- `Holy Fire` · `Holy Fire Old` · `Immolation Arrow` · `Imp Fire Missile`
- `Imp Fireball` · `Imp Inferno` · `Incinerate` · `Incinerate Proc`
- `Inferno Fury` · `Lucion Cleansing Flames` · `Lucion Fire Stampede` · `Lucion Firestorm`
- `Lucion High Priest Fire Ball` · `Lucion Meteor Wall` · `Lucion Pounce` · `Lucion Pounce Bolt Damage`
- `Meteor Goblin` · `Meteor Sentry` · `Meteor Shower` · `Molten Boulder`
- `Molten Focus` · `NecromageMissileFire` · `NihlathakCorpseExplosion` · `Overseer Volley`
- `Phoenix Strike` · `Phoenix Strike Discharge` · `PrimeFirewall` · `Pyre Javelin`
- `Rain of Fire` · `Rathma Rain of Fire Enrage` · `Resist Fire` · `Righteous Fire`
- `Scorch` · `Scorch Weapon Damage` · `Seeking Flames` · `Sigil Death`
- `Sigil Death Explosion` · `Spectral Hit Fire` · `Spell Damage` · `Spike Nova Fire`
- `Summon Abyss Knight` · `Summon Spirit Wolf` · `Summon Tainted` · `Triumvirate Orb`
- `Twin Fangs` · `Twin Fangs Fire` · `Unholy Nova Fire` · `Vampire Meteor Fire Ref`
- `VampireFireball` · `VampireFirewall` · `VampireMeteor` · `Volcano`
- `Wake of Destruction Sentry` · `Weapon Mastery Bonuses` · `Wild Airs of the Elements` · `Wrath of Asmodeus Conflagrate`
- `mon death sentry`

### 冰寒伤害加成（`EType=cold`，共 84 个玩家技能）

吃 `Cold Mastery`（passive_cold_mastery）。

- `Absolute Zero` · `Baal Cold Missiles` · `Blades of Ice` · `Blades of Ice Discharge`
- `Blizzard` · `CatapultBlizzard` · `Cold Arrow` · `Cold Blast`
- `Cold Brand` · `Cold Enchant` · `Cold Enhanced Affix` · `Cold Flash`
- `Cold Mastery` · `Cold Surge` · `Cold Wave` · `ColdMissileUberMephisto`
- `Corrupt Zakarum Fanaticism` · `Corrupt Zakarum Permafrost` · `Corrupt Zakarum Teleport` · `Degen Curse Cold`
- `DiabCold` · `DiabColdUber` · `Empowered Enchant Cold` · `Eternal Winter`
- `FlamePrisonColdUberBaal` · `Freezing Arrow` · `Freezing Claws` · `Freezing Claws Proc`
- `Frost Javelin` · `Frost Nova` · `FrostNovaUberMephisto` · `Frostwind Spell Damage`
- `Frostwind Weapon Damage` · `Frozen Blast` · `Frozen Cascade` · `Frozen Orb Goblin`
- `Frozen Soul` · `Glacial Focus` · `Glacial Inferno` · `Glacial Spike`
- `Hailstorm` · `Hell Pendulum` · `Holy Freeze` · `Holy Freeze Old`
- `Holy Freeze Old Boss` · `Horror Arctic Blast` · `Hurricane` · `Hypothermia`
- `Ice Blink` · `Ice Bolt` · `Ice Explosion` · `Ice Fangs`
- `Lich King Cold Nova` · `Lich King Pounce` · `Lich King Valkyrie Bolt` · `Mana Shards`
- `MephFrostNova` · `MephistoMissile` · `MonBlizzard` · `MonFreezingArrow`
- `Monsoon` · `NecromageMissileCold` · `Orb of Winter` · `Orb of the Mist`
- `Permafrost` · `Phoenix Strike Cold Discharge` · `Raging Gale` · `Religious Fanatic Glacial Spike`
- `Resist Cold` · `ShamanIce` · `Shiver Armor` · `Soul Shiver`
- `Spectral Hit Cold` · `Spike Nova Cold` · `The Lich King Cold Wave` · `Twin Fangs Cold`
- `Unholy Nova Cold` · `Vengeance` · `Vengeance Proc` · `Vengeful Spirit`
- `Whirlpool` · `Whirlpool Hireling` · `Whirlpool Proc` · `Winged Embrace`

### 闪电伤害加成（`EType=ltng`，共 84 个玩家技能）

吃 `Lightning Mastery`（passive_ltng_mastery）。

- `ArcaneTower` · `Axe Mastery Proc` · `Call of the Ancients` · `Catapult Charged Ball`
- `Chain Lightning` · `Charged Claws` · `Claws of Thunder` · `Claws of Thunder Discharge`
- `Conduit` · `Conduit Hireling` · `Conduit Proc` · `Corrupt Zakarum Charged Bolt`
- `Death Sentry` · `Death Sentry Physical` · `DiabLight` · `DiabLightUber`
- `Empowered Enchant Lightning` · `Energy Shield` · `Frozen Blast Lightning Enhancement` · `Holy Shock`
- `Holy Shock Old` · `Hydra Baal's Vile Whisper` · `ImpBolt` · `Judgement`
- `Judgement Proc` · `Lightning Arrow` · `Lightning Brand` · `Lightning Cascade`
- `Lightning Cascade Tainted` · `Lightning Enhanced Affix` · `Lightning Enhanced Leap Attack` · `Lightning Flash`
- `Lightning Fury` · `Lightning Hydra` · `Lightning Mastery` · `Lightning Nova Goblin`
- `Lightning Sentry` · `Lightning Strafe` · `Lightning Strike` · `Lightning Surge`
- `Lightning Warp` · `LightningSpiralUberMephisto` · `Maelstrom Cascade` · `Maelstrom Cascade Proc`
- `MonPowerStrike` · `Monmage Lightning Ref` · `NecromageMissileLightning` · `Nova`
- `Overload` · `Plasma Rain` · `Plasma Swarm` · `PlasmaRainUberMephisto`
- `PrimeLightning` · `Raven` · `Religious Fanatic Lightning` · `Resist Lightning`
- `SCharged Strike Proc` · `SThunder Storm` · `Schaefer Hammer Lightning Bolt` · `Shock Armor`
- `Shock Web` · `Shocking Leap Attack` · `Spectral Hit Lightning` · `Spike Nova Lightning`
- `Static Field` · `Static Focus` · `Steel Carapace Nova` · `Storm Nexus`
- `Storm of the Old Gods` · `Stormseeker` · `Stormseeker Lightning` · `Telekinesis`
- `Teleport` · `Thunder Storm` · `Thunder Strike` · `Thunderclaws`
- `Thundergod Vigor Nova` · `Time Stop` · `Time Stop Conditional Proc` · `Trap Nova`
- `Unholy Nova Lightning` · `Wyrm Wrap Chain Lightning` · `Zap` · `Zeus Bolts Aura`

### 毒素伤害加成（`EType=pois`，共 32 个玩家技能）

吃 `Poison Mastery`（passive_pois_mastery）。

- `AndrialSpray` · `AndyPoisonBolt` · `Arcane Poison Nova` · `CatapultPlague`
- `Contagion` · `Corrupt Zakarum Poison Bolt` · `Corrupt Zakarum Poison Rain` · `Corrupted Poison Nova`
- `Cottonmouth Strike` · `Empowered Enchant Poison` · `Mosquito` · `NecromageMissilePoison`
- `Plague Javelin` · `Poison Arrow` · `Poison Ball Rathma` · `Poison Brand`
- `Poison Dagger Proc` · `Poison Enhanced Arrow` · `Poison Enhanced Axe` · `Poison Explosion`
- `Poison Flurry Goblin` · `Poison Nova` · `Poison Nova Abyss Knight` · `Poison Sentry`
- `Poison Surge` · `Poison Weapon` · `Rabies` · `Spectral Hit Poison`
- `Spike Nova Poison` · `Unholy Nova Poison` · `Venom` · `Venom Veil`

### 魔法伤害加成（`EType=mag`，共 70 个玩家技能）

吃 `Magic Mastery`（passive_mag2_mastery）。

- `Abyss` · `Azurewrath Magic Bolts Swarm` · `Baal Inferno` · `Berserk`
- `Berserk Fury` · `Berserk Fury Proc` · `Berserk Goat` · `Berserk Proc`
- `Blessed Hammer` · `Blessed Hammer Weapon Damage` · `Bone Mastery` · `Bone Spear`
- `Bone Spear Rathma` · `Bone Spirit` · `Bone Spirit Abyss Knight` · `Bone Spirit Cow`
- `Bone Spirit Goblin` · `Bone Spirit Rathma` · `Bone Wave` · `Charge`
- `Charged Strike` · `Cleave` · `Concentrate` · `Concentrate Proc`
- `Corpse Explosion` · `Corrupt Zakarum Bone Spirit Lob` · `DeathSpell` · `Drain Soul`
- `Eldritch Blast` · `Empowered Enchant Magic` · `Fist of the Heavens` · `Fist of the Heavens Weapon Damage`
- `Gluttony` · `Heaven Gate` · `Hellrust` · `Hells Gate`
- `Holy Bolt` · `Holy Bolt Weapon Damage` · `Howl` · `Leap Attack`
- `Lothar Wrath` · `Magic Arrow` · `Magic Brand` · `Magic Surge`
- `Marrow Walking` · `Miasma Bolt` · `Miasma Chains` · `Mind Blast`
- `Mirrored Blades` · `Psychic Hammer` · `Reap Souls` · `Reap Souls Proc`
- `Sanctuary` · `Singularity` · `Smite` · `Soul Reaper Mastery`
- `Soul Tide` · `Spike Nova Magic` · `Spiritstorm` · `Stampede`
- `Starfall` · `SuccubusBolt` · `The Living Dead Splash` · `Umbral Flight`
- `UnHolyBolt` · `War Cry` · `Word of God` · `Wraith Flight Spirits`
- `Wraithstep Damage` · `Wrath of the Ancients`

## 不吃元素/魔法加成的技能

`EType` 为空的技能（共 1081 个，其中玩家技能如下）——
**这些技能无论堆多少魔法/元素伤害词条都不会变强**，只能靠 ED%、属性、武器精通、攻速提升。

其中**按武器伤害结算（有 `SrcDam`）**的 173 个是物理攻击技能：

- `Arioc Needles` · `Astreon Iron Maiden` · `Atlastrust Slam` · `Attack`
- `Axe Proc` · `Bash Proc` · `Blade Nova` · `Blade Warp`
- `Blink Strike` · `Blizzard Cannon` · `BloodLordFrenzy` · `Bloody Spear`
- `Bolt Cascade` · `Broadhead` · `Buckshot` · `Chain Lightning Djinn`
- `Circle of Blades` · `Cleave Goat` · `Cold Enhanced Arrow` · `Cold Enhanced Axe`
- `Cold Enhanced Fury` · `Corrupt Zakarum Axe Flurry` · `Corrupt Zakarum Barrage` · `Corrupt Zakarum Barrage Nova`
- `Cyclone Armor Enhancement` · `Dance of Death` · `Dance of Death Proc` · `Death Game Shurikens`
- `DeathMaul` · `Demon Arch Portals` · `Devastating Overwhelm` · `Devastating Shock Wave`
- `Doom Dual Nova` · `Dragon Blade` · `Dragonscale Fires` · `Eaglehorn Lod Arrow`
- `Earth Shifter Shakes` · `Echoing Strike` · `Elemental Form` · `Emberquake`
- `Execute` · `Executioner Justice Lod Nova` · `Fend` · `Feral Rage`
- `Fire Enhanced Arrow` · `Fire Enhanced Axe` · `Fire Enhanced Fury` · `Fire Nova Golem`
- `Fire Swarm` · `Fire Whirlwind Fire Trails` · `Fire Whirlwind Splash` · `Flurry of Shurikens`
- `Frenzy` · `Frenzy Goat` · `Frenzy Proc` · `Fury`
- `Fury Proc` · `Fury of Creation` · `Genghis Khan Shock Wave` · `Ghostflame Skull Nova`
- `Goatman Cleave` · `Halaberd Reign Novas` · `Hand of Justice Debuff` · `Harpoon Ballista Attack`
- `Hatchet Flurry` · `Heart of the Succubi Aura` · `Hellrack Extra Hit` · `Holy Bolt Nova`
- `Holy Rain` · `Horizon Tornado` · `Iaigiri` · `Infinity Chain Lightning`
- `Iron Salvo` · `Izeal Vise Contraptions` · `Jab` · `Kornac Slam`
- `Kornac Slam Ally` · `Lacerator Axe Proc` · `Last Wish Debuff` · `Legendary Arrow`
- `Leviathan Shockwaves` · `Lightfoot Aura` · `Lightning Enhanced Arrow` · `Lightning Enhanced Axe`
- `Lightsabre Fury` · `Longshot` · `Magic Enhanced Arrow` · `Magic Enhanced Axe`
- `Maija Menace Aura` · `Maul` · `Mjolnir Chaos Lightning` · `MonBow`
- `MonColdArrow` · `MonExplodingArrow` · `MonFireArrow` · `MonFrenzy`
- `MonLeapAttack` · `Monkey King Leap` · `Monkey King Slam` · `Moonstorm`
- `Moonstorm Arrows` · `Multiple Shot` · `Multiple Shot Ballista Attack` · `Nightfall`
- `Nord Tenderizer Bolts` · `Nosferatu Coil` · `Overwhelm` · `Penta Damage Aura`
- `Permafrost Storm` · `Phantom Hatchets` · `Pounce` · `Prismatic Shot`
- `Pulverize` · `Purification Nova` · `Rain of Stars` · `Ravage`
- `Reap Thunder` · `Ricochet Javelin` · `Rift Shot` · `Rupture of Stars`
- `Saracen Chance Aura` · `SerpentCharge` · `Shadow Dance` · `Shadow Descent`
- `Shock Wave` · `Shock Wave Bear` · `Shock Wave Proc` · `Shower of Rocks`
- `Shower of Rocks Cow` · `Shuriken` · `Shuriken Trap` · `Shuriken Trap No Pierce`
- `Skeleton Bite` · `Spartacus Defense Explosion` · `Spearstorm` · `Spearstorm Proc`
- `Spike Nova Proc` · `Spike Thorn Nova` · `Splintering Javelin` · `Steel Pillar`
- `Stone Crusher` · `Stormlash` · `Stormshield Chain Lightning` · `Stormspire Lightning Storm`
- `Strafe` · `Super Nova` · `The Belt of Zeus Novas` · `The Gladiator Bane Nova`
- `The Reaper Toll` · `The Redeemer Nova` · `Thor Hammer Chain Lightning` · `Throw`
- `Thunder Star` · `Tiger Strike` · `Tornado Shot` · `Trinity`
- `Twinkle` · `Typhoon` · `Unholy Spikes` · `Unholy Strike`
- `Vile Mother Egg` · `Viperfork Charge` · `Warshrike` · `Werebear`
- `Werewolf` · `Whirlwind Splash` · `Widowmaker` · `Wind Brand`
- `Windforce Lod Splash` · `Windforce Lod Tornadoes` · `Windhammer Tornadoes` · `Zeal`
- `Zeal Proc`

## 案例：月光符文之语（Moonlight）的月爆 Moonstorm 吃魔法伤害吗

**结论：吃不到。**

### 依据（三条硬证据）

1. **`EType` 为空**

   | 技能 | `EType` | `SrcDam` | `EDmgSymPerCalc` |
   |---|---|---|---|
   | Moonstorm | **空** | `64` | **空** |
   | Moonstorm Arrows | **空** | `64` | **空** |

   `EType` 为空意味着引擎不会给它套任何 mastery。

2. **伤害来源是 `SrcDam = 64`**，即按 64% 武器伤害结算 —— 这是**物理系**。

3. **`Moonstorm` 本体是旋风类 buff**（`aurastate = whirlwind`），它提供的是：
   - `damagepercent = lvl*10`：每级 +10% **物理**伤害百分比
   - `item_tohit_percent = lvl*10`：每级 +10% 命中

### 对照：真正吃魔法加成的技能长什么样

| 技能 | `EType` | `SrcDam` | 是否吃魔法加成 |
|---|---|---|---|
| Bone Spear | `mag` | `—` | **是** |
| Blessed Hammer | `mag` | `—` | **是** |
| Magic Arrow | `mag` | `32` | **是** |
| Moonstorm | `空` | `64` | **否** |

注意 `Magic Arrow`：它既有 `EType=mag` 又有 `SrcDam=32` ——
所以它「按武器伤害结算，但按魔法类型计算」，**两头都能吃**。
而 Moonstorm 只有 `SrcDam`，`EType` 是空的，所以只吃物理那一头。

### 结论表

| 加成 | 月爆是否吃到 |
|---|---|
| 魔法伤害加成（Magic Spell Damage） | **否** |
| 火焰 / 冰寒 / 闪电 / 毒素伤害加成 | **否** |
| 增强伤害 ED% / 力量 / 敏捷 | **是**（走武器伤害） |
| 武器精通（Weapon Mastery） | **是** |
| 攻速 IAS | **是**（`UseAttackRate`） |

> **一个容易误解的地方**：Moonlight 符文之语本身带 `+15% to Magic Spell Damage`
> （来自 U 符文的符文加成）。这条属性对月爆**无效**，但对同角色的其他魔法技能有效。
> 也就是说：这把弓上的魔法伤害词条，是给「别的魔法技能」用的，不是给月爆用的。

## 常见误区

1. **「技能名/描述里有魔法二字，就吃魔法加成」** —— 错。要看 `EType`。
   例：`Bone Spear` 名字里没有魔法，但 `EType=mag`，吃魔法加成；
   `Moonstorm` 听着像法术，但 `EType` 为空，不吃。
2. **「+X% 全部技能伤害」是万能加成** —— 部分错。`spell-damage` 属性会把 6 个 mastery stat
   都加一遍，但**技能不引用对应 stat 照样无效**。`EType` 为空的技能一分都拿不到。
3. **「元素穿透 = 元素伤害加成」** —— 不同。穿透（pierce）降怪物抗性，
   加成（mastery）加自身伤害数值，两者是乘算关系。
4. **「召唤物伤害看召唤者」** —— 部分成立。召唤物有自己的加成 stat（`summon_*`），
   与玩家自身 mastery 是两套体系。

