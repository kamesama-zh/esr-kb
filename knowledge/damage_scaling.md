# 伤害加成归属机制

来源: 本机 `data/global/excel/skills.txt`（1638 技能）+ `missiles.txt`（4135 missile）
数据基线: 本机 mod **3.3.04**
更新: 2026-12-07（**v3 修正：魔法类型不吃加成，月爆结论推翻**）

## 这份文件解决什么问题

其他文件告诉你「某装备给 +X% 魔法伤害」，但**不告诉你哪些技能能吃到**。
本文件补上这一层：从数据表读出每个技能的伤害类型，从而判断「某技能 + 某词条」能否联动。

## 判断原理（四层，缺一层就会判错）

> **v3 新增第 3 层**。v1 只看技能层 `EType`；v2 加了 missile 层；
> v3 发现还必须看 **`ApplyMastery` 作用的池子里到底有没有东西**——这是最隐蔽的一层。

### 第 1 层：`skills.txt` 的 `EType` —— 技能自身声明的元素类型

引擎按 `EType` 自动套用对应 mastery 的百分比。这一层覆盖大多数直接伤害技能。

| EType 值 | 含义 | 吃哪个加成 | 技能数（全表） |
|---|---|---|---|
| `fire` | 火焰 | Fire Mastery（`passive_fire_mastery`） | 164 |
| `cold` | 冰寒 | Cold Mastery（`passive_cold_mastery`） | 116 |
| `ltng` | 闪电 | Lightning Mastery（`passive_ltng_mastery`） | 112 |
| `pois` | 毒素 | Poison Mastery（`passive_pois_mastery`） | 56 |
| `mag` | 魔法 | **见下方「魔法类型的特例」——基本吃不到** | 98 |
| `stun` | 眩晕 | （眩晕非伤害类型，无对应 mastery） | 11 |
| （空） | 未声明 | **需查第 2 层** | 1081 |

### 第 2 层：`missiles.txt` 的 `EType` + `ApplyMastery` —— 真正结算伤害的地方

很多技能本身不声明 `EType`，而是**发射一个 missile**，由 missile 决定伤害类型。
判据是三个字段同时成立：

| 字段 | 要求 | 含义 |
|---|---|---|
| `EType` | 非空 | 该 missile 的伤害类型 |
| `ApplyMastery` | `= 1` | 是否套用该类型的 mastery 加成（开关） |
| `Skill` | 等于本技能名，或为空 | 该 missile 的伤害归属哪个技能 |

`ApplyMastery=1` 是必要条件：4135 个 missile 里只有 **367 个**开启它。

### 第 3 层：`EMin`/`EMax` 伤害池 —— 开关开了，池子里有没有东西

> **这一层是 v3 新增的，也是最容易漏的。**

官方文档对 `ApplyMastery` 的定义（`missiles.js`，全文仅此一处）：

```
"apply the caster's elemental mastery bonus modifiers to
 the missile's elemental damage"
```

注意措辞是 **the missile's elemental damage** —— mastery 加成作用在
**导弹自身携带的元素伤害池**（`EMin` / `EMax` / `EMinLev#` / `EMaxLev#`）上。

如果这些字段是空的，伤害就不是从「导弹元素池」来的，
而是由 `pSrvDmgFunc` 从**源单位的物理伤害**转换来的。
此时 `ApplyMastery=1` 虽然开着，**却没有可加成的对象，等于空转**。

实测数据（全表 4135 个 missile）：

| 条件组合 | 数量 |
|---|---|
| `ApplyMastery=1` 总数 | 367 |
| 其中**有**自身 `EMin`/`EMax` 池 | **10** |
| 其中**无**池（靠 `pSrvDmgFunc` 转换） | 357 |

而这 10 个「真有池」的导弹，类型分布是：

| EType | 个数 |
|---|---|
| `fire` | 5 |
| `ltng` | 4 |
| `cold` | 1 |
| **`mag`** | **0** |

**没有任何一个 mag 型导弹同时具备「有伤害池」和「`ApplyMastery=1`」。**

### 第 4 层：`SrcDam` —— 武器伤害百分比

`skills.txt` 的 `SrcDam` 非空表示按武器伤害百分比结算（如 `SrcDam=64` = 64% 武器伤害）。
这一层走**物理系加成**：增强伤害 ED%、力量/敏捷、武器精通。

> 四层可以叠加。典型例子 `Magic Arrow`：`EType=mag` + `SrcDam=32`，
> 意思是「按 32% 武器伤害结算」——**物理那部分吃 ED%/力敏，魔法加成那部分吃不到**。

## 魔法类型的特例（v3 核心修正）

### 为什么魔法和另外四系不一样

查 `itemstatcost.txt`，六个 mastery stat 的**实现方式完全不同**：

| stat | ID | 有无 `op` | 加成方式 |
|---|---|---|---|
| `passive_fire_mastery` | 329 | **无** | 引擎在 `ApplyMastery` 时直接乘算到导弹元素伤害 |
| `passive_ltng_mastery` | 330 | **无** | 同上 |
| `passive_cold_mastery` | 331 | **无** | 同上 |
| `passive_pois_mastery` | 332 | **无** | 同上 |
| **`passive_mag2_mastery`** | **482** | **`op=11`** | **`op stat1=magicmindam` / `op stat2=magicmaxdam`** |

`op=11` 的官方定义（`itemstatcost.js`）：

```
"11" → "Player Percent Operator. This will only apply for stats on units.
        Gets the value of [op stat] and multiplies it by a percentage increase..."
```

它改的是**单位身上的 `magicmindam` / `magicmaxdam` 这两个 stat**，
而不是「给导弹伤害加个系数」。

### 这两个 stat 到底被谁用

`magicmindam`（ID 52）和 `magicmaxdam`（ID 53）是**单位属性**，
描述串是 `strModMagicDamageMin` / `strModMagicDamageMax`（「+X 魔法伤害」）。

全表 `skills.txt` 里引用 `magicmindam` 的只有 **7 处**，全是光环/被动：

| 技能 | 引用位置 |
|---|---|
| `The Redeemer Nova` | `aurastat2` |
| `Sanctuary` | `passivestat3` |
| `Lich King Power Magic` | `aurastat2` |
| `Empowered Enchant Magic` | `aurastat1` |
| `Ties That Bind Magic` | `aurastat3` |
| `Blade of Righteousness Aura` | `aurastat1` |
| `Ghostflame Aura` | `aurastat1` |

**没有任何技能把它当作伤害列。** 也就是说 `passive_mag2_mastery` 的 `op=11`
加的是「单位固定魔法伤害」，而 `pSrvDmgFunc=1` 转换出来的伤害
走的是另一条通道，**不经过这两个 stat**。

### 结论

> **`EType=mag` + `ApplyMastery=1` 这个组合在本 mod 数据里是空转的。**
> 所有 mag 型导弹都没有自身伤害池，转换型伤害也不经过 `magicmindam`。
> 所以「魔法技能伤害 +X%」这类词条，对**物理转魔法**的技能无效。

## 火焰伤害加成（共 77 个玩家技能）

对应 stat: `passive_fire_mastery`（无 `op`，引擎直接乘算到导弹元素伤害）。

### 技能层 `EType` 为空、靠 missile 层吃到（1 个，标 ★）

- ★ `Annihilation`  （via `annihilationfirebolt`）

### 技能层 `EType=fire` 且自身有伤害池（76 个）

- `Dragon Breath`、`Holy Fire Old`、`Boneflame Fires`
- `DiabWall`、`Spell Damage`、`Weapon Mastery Bonuses`
- `Elemental Surge`、`Unholy Nova Fire`、`Imp Inferno`
- `Imp Fireball`、`Catapult Spike Ball`、`Imp Fire Missile`
- `CatapultMeteor`、`Baal Nova`、`CountessFirewall`
- `Diablogeddon`、`Rathma Rain of Fire Enrage`、`Pyre Javelin`
- `Immolation Arrow`、`Fire Bolt`、`Scorch`
- `Fire Ball`、`Blaze`、`Enchant`
- `Conflagrate`、`Rain of Fire`、`Elemental Nova`
- `Holy Fire`、`Summon Spirit Wolf`、`Flameburst`
- `Firestorm`、`Volcano`、`Fists of Fire`
- `Wake of Destruction Sentry`、`Meteor Sentry`、`Hellfire Lance`
- `Blood Boil`、`Flame Wave`、`Seeking Flames`
- `Apocalypse`、`Empowered Enchant Fire`、`Calamity`
- `Holy Fire Defunct`、`Fire Surge`、`Incinerate`
- `Incinerate Proc`、`Fists of Fire Discharge`、`Triumvirate Orb`
- `Lucion Pounce`、`Lucion Pounce Bolt Damage`、`Lucion Fire Stampede`
- `Lucion Cleansing Flames`、`Lucion Firestorm`、`Lucion Meteor Wall`
- `Lucion High Priest Fire Ball`、`Corrupt Zakarum Volcano`、`Righteous Fire`
- `Overseer Volley`、`VampireFireball`、`VampireFirewall`
- `VampireMeteor`、`FetishInferno`、`PrimeFirewall`
- `DiabFire`、`FingerMageSpider`、`Flame Rift`
- `Molten Boulder`、`Twin Fangs Fire`、`NecromageMissileFire`
- `DesertTurret`、`Fire Ball Tainted`、`Fire Enhanced Affix`
- `Spectral Hit Fire`、`Meteor Goblin`、`CatapultMeteorDot`
- `Vampire Meteor Fire Ref`

### 技能层声明 `fire` 但无伤害池（35 个，**吃不到**）

- `Fire Flash`、`Conflagrate Weapon Damage`、`Phoenix Strike Discharge`、`Wrath of Asmodeus Conflagrate`
- `Fire Surge Weapon Damage`、`Flamebellow Fires`、`Heat Death`、`Scorch Weapon Damage`
- `mon death sentry`、`NihlathakCorpseExplosion`、`Crucify Proc`、`Fire Claws Proc`
- `Inferno Fury`、`Exploding Arrow`、`Fire Armor`、`Fanatic Swing`
- `Meteor Shower`、`Molten Focus`、`Fire Golem`、`Resist Fire`
- `Crucify`、`Twin Fangs`、`Fire Claws`、`Dragon Tail`
- `Dragon Talon`、`Phoenix Strike`、`Summon Tainted`、`Sigil Death`
- `Summon Abyss Knight`、`Spike Nova Fire`、`Fire Brand`、`Fire Cascade`
- `Fire Mastery`、`Wild Airs of the Elements`、`Sigil Death Explosion`


## 冰寒伤害加成（共 55 个玩家技能）

对应 stat: `passive_cold_mastery`（无 `op`，引擎直接乘算到导弹元素伤害）。

### 技能层 `EType` 为空、靠 missile 层吃到（1 个，标 ★）

- ★ `Annihilation`  （via `annihilationcoldbolt`）

### 技能层 `EType=cold` 且自身有伤害池（54 个）

- `Corrupt Zakarum Teleport`、`Hell Pendulum`、`Holy Freeze Old`
- `Frostwind Spell Damage`、`Ice Explosion`、`Unholy Nova Cold`
- `CatapultBlizzard`、`Baal Cold Missiles`、`Horror Arctic Blast`
- `MephistoMissile`、`Cold Enchant`、`Freezing Arrow`
- `Frost Javelin`、`Raging Gale`、`Ice Bolt`
- `Blizzard`、`Glacial Spike`、`Orb of Winter`
- `Permafrost`、`Holy Freeze`、`Frozen Blast`
- `Hurricane`、`Whirlpool`、`Cold Blast`
- `Ice Fangs`、`Blades of Ice`、`Cold Wave`
- `Lich King Pounce`、`Lich King Cold Nova`、`Eternal Winter`
- `Empowered Enchant Cold`、`Frozen Cascade`、`Mana Shards`
- `Whirlpool Proc`、`Ice Blink`、`Cold Surge`
- `Blades of Ice Discharge`、`Winged Embrace`、`Degen Curse Cold`
- `Religious Fanatic Glacial Spike`、`The Lich King Cold Wave`、`Lich King Valkyrie Bolt`
- `Frost Nova`、`Vengeful Spirit`、`Corrupt Zakarum Permafrost`
- `DiabCold`、`Hypothermia`、`Twin Fangs Cold`
- `NecromageMissileCold`、`MephFrostNova`、`ShamanIce`
- `Cold Enhanced Affix`、`Spectral Hit Cold`、`Frozen Orb Goblin`

### 技能层声明 `cold` 但无伤害池（21 个，**吃不到**）

- `Corrupt Zakarum Fanaticism`、`Cold Flash`、`Absolute Zero`、`Glacial Inferno`
- `Phoenix Strike Cold Discharge`、`Frozen Soul`、`Frostwind Weapon Damage`、`Vengeance Proc`
- `Freezing Claws Proc`、`Cold Arrow`、`Hailstorm`、`Shiver Armor`
- `Soul Shiver`、`Glacial Focus`、`Resist Cold`、`Vengeance`
- `Freezing Claws`、`Spike Nova Cold`、`Cold Brand`、`Orb of the Mist`
- `Cold Mastery`


## 闪电伤害加成（共 53 个玩家技能）

对应 stat: `passive_ltng_mastery`（无 `op`，引擎直接乘算到导弹元素伤害）。

### 技能层 `EType=ltng` 且自身有伤害池（53 个）

- `Conduit Proc`、`Time Stop Conditional Proc`、`Thundergod Vigor Nova`
- `Holy Shock Old`、`Schaefer Hammer Lightning Bolt`、`Steel Carapace Nova`
- `Unholy Nova Lightning`、`Catapult Charged Ball`、`ImpBolt`
- `Trap Nova`、`Lightning Arrow`、`Lightning Fury`
- `Zap`、`Telekinesis`、`Static Field`
- `Energy Shield`、`Conduit`、`Storm Nexus`
- `Lightning Hydra`、`Time Stop`、`Holy Shock`
- `Nova`、`Call of the Ancients`、`Plasma Rain`
- `Raven`、`Thunderclaws`、`Shock Web`
- `Claws of Thunder`、`Lightning Sentry`、`Death Sentry`
- `Empowered Enchant Lightning`、`Death Sentry Physical`、`Plasma Swarm`
- `Lightning Surge`、`Lightning Warp`、`Claws of Thunder Discharge`
- `Frozen Blast Lightning Enhancement`、`Hydra Baal's Vile Whisper`、`Religious Fanatic Lightning`
- `Chain Lightning`、`Thunder Storm`、`Corrupt Zakarum Charged Bolt`
- `Wyrm Wrap Chain Lightning`、`Shocking Leap Attack`、`PrimeLightning`
- `DiabLight`、`ArcaneTower`、`SThunder Storm`
- `NecromageMissileLightning`、`Lightning Cascade Tainted`、`Lightning Enhanced Affix`
- `Spectral Hit Lightning`、`Lightning Nova Goblin`

### 技能层声明 `ltng` 但无伤害池（25 个，**吃不到**）

- `Maelstrom Cascade Proc`、`Lightning Flash`、`Lightning Cascade`、`Overload`
- `Lightning Strike`、`Judgement Proc`、`Axe Mastery Proc`、`SCharged Strike Proc`
- `Maelstrom Cascade`、`Shock Armor`、`Teleport`、`Static Focus`
- `Resist Lightning`、`Judgement`、`Thunder Strike`、`Storm of the Old Gods`
- `Charged Claws`、`Spike Nova Lightning`、`Lightning Strafe`、`Lightning Brand`
- `Lightning Mastery`、`Zeus Bolts Aura`、`Lightning Enhanced Leap Attack`、`Stormseeker Lightning`
- `Stormseeker`


## 毒素伤害加成（共 24 个玩家技能）

对应 stat: `passive_pois_mastery`（无 `op`，引擎直接乘算到导弹元素伤害）。

### 技能层 `EType=pois` 且自身有伤害池（24 个）

- `Unholy Nova Poison`、`CatapultPlague`、`Poison Arrow`
- `Plague Javelin`、`Poison Nova`、`Poison Explosion`
- `Contagion`、`Venom`、`Empowered Enchant Poison`
- `Poison Surge`、`Corrupted Poison Nova`、`Poison Ball Rathma`
- `Corrupt Zakarum Poison Bolt`、`Corrupt Zakarum Poison Rain`、`AndrialSpray`
- `Poison Sentry`、`AndyPoisonBolt`、`Mosquito`
- `Venom Veil`、`NecromageMissilePoison`、`Poison Nova Abyss Knight`
- `Arcane Poison Nova`、`Spectral Hit Poison`、`Poison Flurry Goblin`

### 技能层声明 `pois` 但无伤害池（9 个，**吃不到**）

- `Cottonmouth Strike`、`Poison Enhanced Axe`、`Poison Dagger Proc`、`Poison Weapon`
- `Rabies`、`Poison Dagger Summon`、`Spike Nova Poison`、`Poison Brand`
- `Poison Enhanced Arrow`


## 魔法伤害加成（真正吃到的玩家技能）

对应 stat: `passive_mag2_mastery`（**`op=11`，只作用于 `magicmindam`/`magicmaxdam`**）。

### 技能层 `EType=mag` 且自身有伤害池（41 个，能吃）

- `Hellrust`、`Soul Tide`、`Azurewrath Magic Bolts Swarm`
- `Wraith Flight Spirits`、`Charged Strike`、`Word of God`
- `Baal Inferno`、`Bone Wave`、`Bone Spear`
- `Bone Spirit`、`Hells Gate`、`Bone Mastery`
- `Holy Bolt`、`Blessed Hammer`、`Fist of the Heavens`
- `War Cry`、`Wrath of the Ancients`、`Miasma Bolt`
- `Miasma Chains`、`Gluttony`、`Abyss`
- `Eldritch Blast`、`Starfall`、`Empowered Enchant Magic`
- `Marrow Walking DEFUNCT`、`Magic Surge`、`Lothar Wrath`
- `Umbral Flight`、`Bone Spirit Rathma`、`Bone Spear Rathma`
- `DeathSpell`、`Corrupt Zakarum Bone Spirit Lob`、`Drain Soul`
- `Heaven Gate`、`UnHolyBolt`、`Marrow Walking`
- `SuccubusBolt`、`Bone Spirit Abyss Knight`、`Wraithstep Damage`
- `Bone Spirit Cow`、`Bone Spirit Goblin`

> 这些技能有 `EMin`/`EMax` 伤害池，是真正通过魔法伤害通道结算的。

### 技能层 `EType=mag` 但无伤害池（30 个，**吃不到**）

这些技能声明了 `mag`，但伤害来自武器伤害或 `pSrvDmgFunc` 转换，
不经过 `magicmindam`/`magicmaxdam`：

- `Singularity`、`Spiritstorm`、`Fist of the Heavens Weapon Damage`
- `Holy Bolt Weapon Damage`、`Blessed Hammer Weapon Damage`、`The Living Dead Splash`
- `Concentrate Proc`、`Berserk Proc`、`Reap Souls Proc`
- `Magic Arrow`、`Reap Souls`、`Corpse Explosion`
- `Soul Reaper Mastery`、`Smite`、`Sanctuary`
- `Charge`、`Concentrate`、`Leap Attack`
- `Stampede`、`Howl`、`Berserk`
- `Berserk Fury`、`Psychic Hammer`、`Mind Blast`
- `Cleave`、`Mirrored Blades`、`Berserk Fury Proc`
- `Spike Nova Magic`、`Magic Brand`、`Berserk Goat`

典型：`Berserk`（狂战士）、`Concentrate`、`Magic Arrow`、`Smite`、
`Charge`、`Leap Attack`、`Mind Blast`、`Psychic Hammer` 等近战/武器系技能。

#### 特别说明：`Berserk` 为什么看着像「吃」其实不吃

`Berserk` 是本 mod 里最容易误判的技能。它的导弹树有 **4 条分支**，
其中 2 条是魔法分支，字段看起来完全符合「吃加成」的特征：

```
berserk
├── berserkmeleefury
│   ├── berserkmagicfury  → berserkmagicfurybolt
│   │                        EType=mag  ApplyMastery=1  DmgCalc1=100  pool=空
│   └── berserkphysicalfury → berserkphysicalfurybolt
└── berserkmagicnova      → berserkmagicbolt
│                            EType=mag  ApplyMastery=1  DmgCalc1=100  pool=空
└── berserkphysicalnova   → berserkphysicalbolt
                             EType=空   ApplyMastery=1  DmgCalc1=空
```

两条魔法分支都是 `EType=mag` + `ApplyMastery=1` + `DmgCalc1=100`，
但 `EMin`/`EMax`/`EMinLev1~5`/`EMaxLev1~5` **十二个字段全空**。

这正是第 3 层判据要拦的情况：开关开着，池子里没东西，
伤害是 `pSrvDmgFunc=1` 从物理伤害转换来的，不走 `magicmindam`。


### 技能层 `EType` 为空、靠 missile 层吃魔法加成

**一个都没有（0 个）。**

这是 v3 的重要发现：v2 曾标了 13 个 ★，认为它们靠 missile 层 `EType=mag` +
`ApplyMastery=1` 吃到魔法加成。但按第 3 层判据复查，那些导弹**全部没有伤害池**，
`ApplyMastery=1` 是空转的。

## 不吃任何元素/魔法加成的技能

以下类型的技能无法从元素/魔法 mastery 获利：

1. **纯物理技能**：`EType` 为空且 missile 也无元素类型
2. **声明了 `EType` 但无伤害池**：如上文列出的 mag 系武器技能
3. **纯 `SrcDam` 武器伤害技能**：只吃 ED%/力敏/武器精通
4. **`stun` 类型**：眩晕不是伤害类型，无对应 mastery

## 案例：月光符文之语（Moonlight）的月爆吃魔法伤害吗

**结论：不吃。**

> **这是 v3 的修正结论。** v2 判定为「吃」，依据是 missile 层 `EType=mag` +
> `ApplyMastery=1`。但第 3 层判据显示：该导弹 `EMin`/`EMax` 为空，
> `ApplyMastery` 无加成对象，且 `passive_mag2_mastery` 的 `op=11`
> 只改 `magicmindam`/`magicmaxdam`，转换伤害不经过它们。
> 实测（游戏内验证）也确认魔法法术伤害增加不加成这种伤害。

### 伤害链路（五层，只有最后一层结算伤害）

| 层 | 名称 | `EType` | `ApplyMastery` | `EMin`/`EMax` | 作用 |
|---|---|---|---|---|---|
| 技能 | `Moonstorm` | 空 | — | — | 旋风式 buff 载体（`aurastate=whirlwind`） |
| 技能 | `Moonstorm Arrows` | 空 | — | — | 发射器（`srvdofunc=124`） |
| missile | `moonstormarrows` | 空 | — | — | 视觉弹体（`CelFile=GlacialSpike`） |
| missile | `moonstormarrowsfury` | 空 | — | — | 爆炸特效 |
| missile | **`moonstormarrowsbolt`** | **`mag`** | **`1`** | **空** | **真正结算伤害** |

### 四条硬证据

**① 结算导弹没有自身伤害池**

```
moonstormarrowsbolt:
  EType        = mag        # 伤害类型声明为魔法
  ApplyMastery = 1          # 开关是开的
  EMin         = (空)       # 但没有伤害池！
  EMax         = (空)       #
  pSrvDmgFunc  = 1          # 伤害来自「源单位物理伤害」转换
  DmgCalc1     = 100        # 转 100%
```

`ApplyMastery=1` 要加成的是「导弹自身元素伤害」，`EMin`/`EMax` 空 → 无对象可加。

**② 魔法 mastery 的实现路径不同**

```
passive_mag2_mastery (ID 482):
  op        = 11                 # Player Percent Operator
  op stat1  = magicmindam        # 加的是「单位魔法伤害最小值」
  op stat2  = magicmaxdam        # 加的是「单位魔法伤害最大值」
```

而 `passive_fire_mastery` 等四系**没有 `op` 字段**，由引擎在 `ApplyMastery`
时直接乘算到导弹元素伤害。两者是两套完全不同的机制。

**③ 转换伤害不经过 `magicmindam`**

`magicmindam`/`magicmaxdam` 在 `skills.txt` 里只被 7 处引用，全是光环/被动，
**没有任何技能把它当伤害列**。`pSrvDmgFunc=1` 转换出的伤害走另一条通道。

**④ 数据统计：mag 型的「有池 + mastery」交集为零**

| 统计项 | 数量 |
|---|---|
| `EType=mag` 的 missile 总数 | 148 |
| 其中有自身 `EMin`/`EMax` 池 | 12 |
| 其中 `ApplyMastery=1` | 50 |
| **两者同时满足** | **0** |

有池的 12 个 mag 导弹，`ApplyMastery` **全部为空**；
开了 mastery 的 50 个 mag 导弹，**全部没有池**。两组条件恰好互补，零交集。

### 结论表

| 加成 | 月爆是否吃到 | 说明 |
|---|---|---|
| **魔法伤害加成**（Magic Spell Damage / `passive_mag2_mastery`） | **否** | 无伤害池，`ApplyMastery` 空转；`op=11` 只改 `magicmindam` |
| 火焰 / 冰寒 / 闪电 / 毒素伤害加成 | **否** | 转换目标是魔法，不是元素 |
| 增强伤害 ED% / 力量 / 敏捷 | **是** | 基数来自武器伤害（物理系） |
| 武器精通（Weapon Mastery） | **是** | 同上，走武器伤害基数 |
| 攻速 IAS | **是** | `UseAttackRate=1` |
| 技能等级（`+X to Moonstorm`） | **是** | 每级 `damagepercent = lvl*10` 提升基数 |

### 伤害公式拆解

```
基础伤害 = 武器伤害
         × (1 + 10% × 技能等级)        (Moonstorm 的 aurastat2: damagepercent=lvl*10)
         × (1 + ED% + 力量/敏捷加成)    (物理系，作用于武器伤害基数)
         # 转换后不再吃魔法加成
```

注意：**转换发生在物理伤害计算之后**，转换后的魔法伤害不再经过
`magicmindam`/`magicmaxdam`，所以堆魔法伤害词条对月爆无效。

> **实践含义**：月光符文之语自带的 `+15% to Magic Spell Damage` 对月爆**无效**。
> 想提升月爆伤害，应堆**物理系**：ED%、力量/敏捷、武器精通、技能等级。

## 常见误区

1. **「只看 `skills.txt` 的 `EType` 就够了」** —— 错，这是 v1 的错误。
   实测 65 个技能的 `EType` 为空但伤害类型在 missile 层。
2. **「`EType` 非空就一定吃 mastery」** —— 错，还要看 missile 的 `ApplyMastery`。
3. **「`ApplyMastery=1` 就一定吃加成」** —— **错，这是 v2 的错误（本文档已修正）。**
   还要看第 3 层：导弹有没有自身 `EMin`/`EMax` 伤害池。
   4135 个 missile 里开了 `ApplyMastery` 的 367 个，只有 10 个真有池。
4. **「魔法和火焰/冰寒/闪电是同一套 mastery 机制」** —— 错。
   四系走 `ApplyMastery` 直接乘算，魔法走 `op=11` 改 `magicmindam`/`magicmaxdam`。
5. **「技能名/描述里有魔法二字，就吃魔法加成」** —— 不可靠，要看数据表。
6. **「+X% 全部技能伤害」是万能加成** —— 部分错。`spell-damage` 属性会把 6 个
   mastery stat 都加一遍，但技能不引用对应 stat 照样无效。
7. **「元素穿透 = 元素伤害加成」** —— 不同。穿透降怪物抗性，
   加成加自身伤害数值，两者是乘算关系。
8. **「召唤物伤害看召唤者」** —— 部分成立。召唤物有自己的 `summon_*` stat，
   与玩家自身 mastery 是两套体系。

## 数据溯源

| 结论 | 数据来源 |
|---|---|
| 技能伤害类型（第 1 层） | `skills.txt` 的 `EType` 列 |
| missile 伤害类型与 mastery 开关（第 2 层） | `missiles.txt` 的 `EType` / `ApplyMastery` / `Skill` 列 |
| **伤害池判据（第 3 层）** | **`missiles.txt` 的 `EMin` / `EMax` / `EMinLev#` / `EMaxLev#` 列** |
| 武器伤害百分比（第 4 层） | `skills.txt` 的 `SrcDam` 列 |
| **`ApplyMastery` 官方定义** | **官方 dataguide `missiles.js`：「apply the caster's elemental mastery bonus modifiers to the missile's elemental damage」** |
| **`op=11` 官方定义** | **官方 dataguide `itemstatcost.js`：「Player Percent Operator... multiplies it by a percentage increase」** |
| mastery stat 实现差异 | `itemstatcost.txt`：四系无 `op`，`passive_mag2_mastery` 为 `op=11` |
| 月爆转换百分比 | `skilldesc.txt` 的 `dsc2texta2` / `dsc2calca2` |
| 游戏内显示文本 | `data/local/lng/strings/skills.json` 的 `phystomagicdesc` |
