# 游戏内容分段梳理

> **数据基线**：`H:\gamess\D2r3.29777\Mods\Eastern_Sun_Resurrected`（**mod 版本 3.3.04**）
> **提取方式**：直接解析 `Eastern_Sun_Resurrected.mpq/data/global/excel/` 下的原始 txt 数据表，不依赖网页二手描述
> **核对时间**：2026-12-06
> **重要提示**：官网当前版本为 **3.11**，本机为 **3.3.04**，两者数值存在差异。本文件所有数值均来自本机表，**不代表官网最新版**。

---

## 目录

- [模块一：装备体系](#模块一装备体系)
- [模块二：品质与词缀系统](#模块二品质与词缀系统)
- [模块三：合成与制作系统](#模块三合成与制作系统)
- [模块四：伤害类型与加成机制](#模块四伤害类型与加成机制)
- [模块五：防御、抗性与减伤](#模块五防御抗性与减伤)
- [模块六：战斗触发机制](#模块六战斗触发机制)
- [模块七：宝石、符文与镶嵌](#模块七宝石符文与镶嵌)
- [模块八：技能与职业体系](#模块八技能与职业体系)
- [待核对项与资料缺失](#待核对项与资料缺失)

---

## 模块一：装备体系

### 1.1 装备总量与三阶结构

ESR 的装备基底沿用暗黑二的「普通 → 扩展 → 精英」三阶体系，但重新命名了全部精英阶名称。

| 类别 | 总量 | 普通 Normal | 扩展 Exceptional | 精英 Elite |
|---|---|---|---|---|
| **武器**（weapons.txt） | **674** 件 | 262 | 196 | 211（另 5 条特殊/弃用） |
| **护甲**（armor.txt） | **416** 件 | 137 | 135 | 143（另 1 条空） |

> 三阶判定方式：表内 `normcode` / `ubercode` / `ultracode` 三列互相指向。当 `code == normcode` 即普通阶，`code == ubercode` 即扩展阶，`code == ultracode` 即精英阶。

**三阶命名示例（手斧系）**

| 阶 | 英文名 | 中文意译 | 物品等级 | 等级需求 | 伤害 |
|---|---|---|---|---|---|
| 普通 | Hand Axe | 手斧 | 3 | 0 | 1-9 |
| 扩展 | Hatchet | 小斧 | 30 | 21 | 12-23 |
| 精英 | Barbarian Tomahawk | 野蛮人战斧 | 57 | 42 | 42-62 |

> 可以看到精英阶伤害是普通阶的 **4~7 倍**，这是 ESR 数值膨胀的基础节奏。

### 1.2 武器分类（37 个类型编码）

| 编码 | 英文类型 | 中文 | 数量 |
|---|---|---|---|
| `swor` | Sword | 剑 | 114 |
| `axe` | Axe | 斧 | 62 |
| `bow` | Bow | 弓 | 51 |
| `pole` | Polearm | 长柄武器 | 37 |
| `staf` | Staff | 法杖 | 36 |
| `spea` | Spear | 长矛 | 31 |
| `knif` | Knife | 匕首 | 27 |
| `wand` | Wand | 魔杖 | 26 |
| `xbow` | Crossbow | 十字弓 | 26 |
| `scep` | Scepter | 权杖 | 24 |

#### 1.2 武器分类（37 个类型编码）（表2）

| 编码 | 英文类型 | 中文 | 数量 |
|---|---|---|---|
| `hamm` | Hammer | 锤 | 23 |
| `jave` | Javelin | 标枪 | 23 |
| `mace` | Mace | 钉头锤 | 21 |
| `orb` | Orb | 法球 | 19 |
| `h2h2` | Hand to Hand (2) | 爪类 | 18 |
| `club` | Club | 棍棒 | 14 |
| `abow` | Amazon Bow | 亚马逊弓 | 14 |
| `tkni` | Throwing Knife | 投掷匕首 | 11 |
| `taxe` | Throwing Axe | 投掷斧 | 10 |
| `h2h1` | Hand to Hand (1) | 拳套 | 10 |

> 完整 37 类见数据表 `weapons.txt` 的 `type` 列。

### 1.3 武器类型层级树（itemtypes.txt）

ESR 用 `Equiv1` 字段建立父子关系，父类型决定词缀可用性与加成继承。

```
近战武器 Melee Weapon [mele]
├── 斧 Axe [axe]
├── 剑与匕首 Swords and Knives [blde]
│   ├── 匕首 Knife [knif] → 死灵匕首 [ndgr]
│   └── 剑 Sword [swor] → 刺客单手/双手武士刀 [asns/asnx]、圣骑士剑 [bedg]、法师魔力刃 [mana]、虚空之刃 [wswd]
├── 钝器 Blunt [blun]
│   ├── 棍棒 Club [club] → 德鲁伊棍棒 [dclb]
│   ├── 锤 Hammer [hamm]
│   ├── 钉头锤 Mace [mace]
│   └── 法杖与权杖 Staves And Rods [rod] → 权杖 [scep]、法杖 [staf]、魔杖 [wand]
├── 组合武器 Combo Weapon [comb]
│   ├── 标枪 Javelin [jave]
│   ├── 手里剑 Shuriken [srkn]
│   ├── 投掷斧 Throwing Axe [taxe]
│   └── 投掷匕首 Throwing Knife [tkni]
├── 格斗 Hand to Hand [h2h]
│   ├── 爪 Claw [claw]
│   └── 拳套 Knuckle [knuc]
└── 长矛与长柄 Spears and Polearms [sppl]
    ├── 长柄武器 Polearm [pole] → 死灵长柄 [npol]
    └── 长矛 Spear [spea] → 亚马逊长矛 [aspe]

远程武器 Missile Weapon [miss]
├── 弓 Bow [bow] → 亚马逊弓 [abow]
└── 十字弓 Crossbow [xbow]

护甲 Any Armor [armo]
├── 腰带 Belt [belt]
├── 靴子 Boots [boot]
├── 手套 Gloves [glov]
├── 头盔 Helm [helm] → 头环 [circ]、兽皮盔 [pelt]、原始头盔 [phlm]、灵冠 [scrn]
├── 盾牌 Any Shield [shld] → 圣光盾 [ashd]、魔典 [grim]、巫毒头 [head]、普通盾 [shie]
└── 胸甲 Armor [tors] → 斗篷 [clok]、长袍 [robe]
```

**ESR 特有分类（原版没有或已改动）**

| 类型 | 编码 | 说明 |
|---|---|---|
| 圣光盾 Auric Shields | `ashd` | 圣骑士专属盾（18 件） |
| 魔典 Grimoire | `grim` | 死灵专属副手（19 件） |
| 巫毒头 Voodoo Heads | `head` | 死灵专属头（18 件） |
| 兽皮盔 Pelt | `pelt` | 德鲁伊专属头（21 件） |
| 原始头盔 Primal Helm | `phlm` | 野蛮人专属头（19 件） |
| 灵冠 Spirit Crown | `scrn` | 专属头（3 件） |
| 法球 Orb | `orb` | 法师专属武器（19 件） |
| 拳套/爪 Knuckle/Claw | `knuc`/`claw` | 刺客专属武器 |

### 1.4 装备数值构成

**武器关键字段**

| 字段 | 含义 | 说明 |
|---|---|---|
| `mindam` / `maxdam` | 单手最小/最大伤害 | 基础物理伤害 |
| `2handmindam` / `2handmaxdam` | 双手最小/最大伤害 | 双手武器用 |
| `minmisdam` / `maxmisdam` | 远程伤害 | 弓/十字弓用 |
| `speed` | 武器基础速度 | 影响攻速帧数，数值越小越快 |
| `StrBonus` / `DexBonus` | 力量/敏捷伤害加成系数 | 决定该武器吃哪个属性加成（见 4.3） |
| `reqstr` / `reqdex` | 力量/敏捷需求 | |
| `level` / `levelreq` | 物品等级 / 等级需求 | |
| `gemsockets` | 最大孔数 | |
| `1or2handed` / `2handed` | 单手可双手 / 强制双手 | |

**护甲关键字段**


#### 1.4 装备数值构成（表2）

| 字段 | 含义 |
|---|---|
| `minac` / `maxac` | 最小/最大防御 |
| `block` | 格挡率（盾牌） |
| `reqstr` | 力量需求 |
| `speed` | 重量对移动速度的影响 |
| `gemsockets` | 最大孔数 |

**孔数分布（武器，实测）**

| 孔数 | 1 | 2 | 3 | 4 | 5 | 6 | 空值 |
|---|---|---|---|---|---|---|---|
| 件数 | 2 | 114 | 160 | 120 | 91 | 173 | 14 |

> 6 孔是最常见上限（173 件），符合 ESR 鼓励大量镶嵌的设计。

### 1.5 暗金与套装规模

| 类别 | 数据表 | 条目数 |
|---|---|---|
| 暗金装备（全部） | `uniqueitems.txt` | **1390** |
| 套装单件 | `setitems.txt` | **270** |
| 套装套系 | `sets.txt` | **78** |

---

## 模块二：品质与词缀系统

### 2.1 词缀总量

| 表 | 条目数 | 词缀组（group）数 |
|---|---|---|
| 前缀 `magicprefix.txt` | **920** | 60 |
| 后缀 `magicsuffix.txt` | **1598** | 63 |
| 品质词缀 `qualityitems.txt` | **150** | — |

> 前缀 + 后缀合计 **2518** 条词缀，是原版的数倍规模。

### 2.2 词缀关键字段

| 字段 | 含义 |
|---|---|
| `Name` | 词缀名（对应翻译键） |
| `level` | 词缀出现的最低物品等级 |
| `maxlevel` | 最高物品等级限制 |
| `levelreq` | 需求等级 |
| `frequency` | 出现权重 |
| `group` | 词缀组（同组互斥，同一件装备只能出一个） |
| `classspecific` / `class` | 是否职业专属 / 哪个职业 |
| `rare` | 是否可出现于稀有装备 |
| `spawnable` | 是否可生成 |

**`group` 是理解词缀的关键**：同一 group 内互斥，例如所有「+X 最大伤害」类词缀归为一组，一件装备只能滚出其中一条。这解释了为什么高等级装备不会同时出现多条同类词缀。

### 2.3 品质词缀（qualityitems）

这是 ESR 用于「按品质分层生成固定属性组合」的机制，共 150 组。特点：

- 每条含最多 2 组属性（`mod1*` / `mod2*`）
- 通过 `armor` / `weapon` / `shield` / `boots` / `gloves` / `belt` 等布尔列指定适用部位
- 通过 `itype1~7` / `etype1~5` 指定包含/排除的物品类型
- `frequency` 控制出现权重

**样例（实测前 5 条）**

| mod1code | 范围 | 适用部位 | 权重 |
|---|---|---|---|
| `strpercent` | 5-10% | 腰带 | 125 |
| `dexpercent` | 5-10% | 靴子 | 125 |
| `enepercent` | 5-10% | 手套 | 125 |
| `red-dmg%` | 5-10% | 腰带 | 125 |
| `swing2` + `cast2` | 各 10-20% | 手套 | 125 |

---

## 模块三：合成与制作系统

### 3.1 总规模（这是 ESR 最核心的特色）

`cubemain.txt` 共 **20296 行**，其中 **20291 条为启用状态**（`enabled = 1`）。

按描述前缀可归为 **253 个首词家族**（含不规则命名），主要家族如下（**均为实测计数**）：

| 家族 | 条目数 | 统计口径 | 说明 |
|---|---|---|---|
| Anointment（受膏） | **4887** | 前缀 `Anointment` | 给装备附加额外属性 |
| Forging（锻造） | **2525** | 含 `forging` 关键字 | 锻造锤 + 珠宝 + 完美宝石 |
| Gem（宝石） | **2085** | 前缀 `Gem` | 宝石合成与转换 |
| Coupon（兑换券） | **1407** | 前缀 `Coupon` | 兑换券体系 |
| Crucible（坩埚） | **1131** | 前缀 `Crucible` | 武器技能锻造等特殊转化 |
| Rune（符文） | **1119** | 前缀 `Rune` | 符文合成与升级 |
| Unique（暗金相关） | **1119** | 前缀 `Unique` | 含 `Unique:` 237 条 |
| Vessel（灵魂容器） | **880** | 前缀 `Vessel` | 灵魂容器系统 |
| Socket（镶嵌） | **753** | 含 `socket` 关键字 | 打孔与取孔 |
| Multi（多重） | **718** | 前缀 `Multi` | 多产物配方 |

#### 3.1 总规模（这是 ESR 最核心的特色）（表2）

| 家族 | 条目数 | 统计口径 | 说明 |
|---|---|---|---|
| Remove（移除） | **704** | 前缀 `Remove` | 移除装备上的效果 |
| Sanctification（圣化） | **656** | 含 `sanctification` | 命名格式 `<部位> Sanctification <编号>` |
| Decal（贴花） | **427** | 前缀 `Decal` | 贴花升级链 |
| Rerolling（重铸） | **417** | 前缀 `Rerolling` | 重新随机装备属性 |
| Upgrade（升级） | **375** | 含 `upgrade` 关键字 | 底材/物品升级 |
| Corruption（腐化） | **270** | 前缀 `Corruption` | 高风险改造 |
| Xtal（水晶） | **264** | 前缀 `Xtal` | 水晶转换 |
| Tier（地图阶层） | **236** | 前缀 `Tier` | 含 `Tier N Map ...` 地图物品 |
| Map Randomization | **200** | 含 `map randomization` | 终局地图随机化 |
| Scroll（卷轴） | **158** | 前缀 `Scroll` | 卷轴重铸/升级 |

#### 3.1 总规模（这是 ESR 最核心的特色）（表3）

| 家族 | 条目数 | 统计口径 | 说明 |
|---|---|---|---|
| Trap（陷阱配方） | **140** | 前缀 `Trap` | 带技能门槛的陷阱类 |
| Kill Ledger | **88** | 前缀 `Kill Ledger` | 击杀账簿 |
| Branded（烙印） | **48** | 前缀 `Branded` | 烙印物品 |
| Tinkering（改造） | **36** | 含 `tinkering` | 器官材料改造装备 |
| D-Stoning（龙之石） | **26** | 含 `dstone` / `d-stone` | 龙之石强化 |

> **口径说明**：上表「前缀」= 描述首词严格匹配；「含关键字」= 描述任意位置包含该词。因此各行之和**大于** 20291（同一配方可能被多个口径命中）。

### 3.2 配方输入复杂度

| 输入物品数 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8+ |
|---|---|---|---|---|---|---|---|---|
| 配方数 | 6309 | 2143 | 4817 | 3772 | 1048 | 1593 | 497 | 约 100 |

> **单物品配方 6309 条**占近三分之一——这类多是「放入装备即改属性」的直接强化（受膏、腐化、圣化等）。最多有 33 个输入的极端配方。

### 3.3 核心子系统详解

#### 3.3.1 受膏 Anointment（4887 条）

- **形态**：`"char,uni"`（暗金护身符）单输入 → `useitem`（原地修改该物品）
- **含义**：把指定物品放入方块，直接给该物品附加受膏属性
- **命名规律**：`Anointment - Unique Charm 1/2/3...`，编号对应不同的受膏效果
- **配套表**：`anointments.md` 有完整受膏效果清单（**来源为已失效旧站，见 A3**）

#### 3.3.2 圣化 Sanctification（656 条）

- **命名规律**：`<部位> Sanctification <编号>`，如 `Amulet Sanctification 1`
- **配套辅助配方**（体现系统设计）：
  - `Check if already Sanctified - Amulet`：检查是否已圣化（防止重复叠加）
  - `Add Sanctification Dummy Stat - Amulet`：写入标记属性
  - `Trap Amulet Sanctification - Requires Jewelcrafting 11`：带技能等级门槛的陷阱配方
- **关键点**：有 **技能门槛**（如「需要珠宝工艺 11」），不是无条件可用

#### 3.3.3 腐化 Corruption（270 条）

- **形态**：`"shld,nru"` / `"tors,nru"` / `"boot,nru"` 等单输入 → `useitem`
- **命名**：`Corruption Legacy Roll - Shield/Body Armor/Boots/Gloves/Belts`
- **含义**：高风险改造，随机滚出腐化结果（可能变强也可能变废）
- **注意**：`Legacy Roll` 说明存在「传统腐化」分支，可能与新版腐化并存

#### 3.3.4 灵魂容器 Vessel of Souls（880 条）

- **输入**：`Vessel of Souls` + 材料（如 `hrt,qty=2` 心脏 ×2、`um7` 等）
- **分阶**：`Vessel of Souls Tier 1 ~ Tier 4`
- **效果类型**：`hit-skill`（击中触发技能）、`anointment`（受膏）等
- **配套表**：官网 `vessel_of_souls.htm`（417 行）有完整列表

#### 3.3.5 打孔与镶嵌（753 条含 socket 关键字）

**取孔（Unsocket）**：输入 `weap`/`armo`/`ring`/`amul`/`char`/`misl` + `key`（钥匙）→ `"useitem,rem"`（原地修改并移除镶嵌物）

- 分两套：普通版 `Unsocket Weap` 与特殊版 `Unsocket Weap - Jeweler 15 Special`
- 覆盖 6 类物品：武器、护甲、戒指、项链、护身符、箭袋
- **钥匙是通用取孔媒介**，成本极低

**打孔**：`Socket` 相关 753 条，按物品类型与目标孔数分列。

#### 3.3.6 底材升级（375 条含 upgrade）

- **形态**：`"weap,exc,set"`（扩展阶套装武器）+ 符文 + 完美宝石 → `"useitem,mod,eli"`（原地改为精英阶）
- **样例**：`Elite Upgrade: Set Weapon + r21 + r23 + 3 P-Ge`
- **含义**：把低阶底材提升到高阶，保留原有属性与词缀——这是 ESR 让老装备「续命」的核心手段

#### 3.3.7 其他重要系统

| 系统 | 条目数 | 关键机制 |
|---|---|---|
| **锻造 Forging** | **2525** 条含 forging | `magic helm + jewel + forging hammer + perfect amethyst`——锻造锤 + 珠宝 + 完美宝石。这是条目数第二大的子系统 |
| **贴花升级 Decal** | **427** 条 | `01l ×2 → 02l → 03l ...` 逐级升级链 |
| **水晶 Xtal** | **264** 条 | `xu0 → xu1,mod → xu2,mod ...` 颜色/属性转换 |
| **地图物品 Tier** | **236** 条 | `Tier N Map <地图名>`，终局地图物品本身 |
| **地图随机化** | **200** 条 | `Map Randomization`，终局地图重 roll |
| **卷轴 Scroll** | **158** 条 | `Scroll Reroll Low` / `Scroll Upgrade N` |
| **陷阱配方 Trap** | **140** 条 | 带技能等级门槛的配方（如需要珠宝工艺 11） |
| **击杀账簿 Kill Ledger** | **88** 条 | 累计击杀换奖励，分 6 阶 |
| **烙印 Branded** | **48** 条 | 烙印物品系统 |
| **改造 Tinkering** | **36** 条 | `Tinkering Adds Life +1: Equipment + 3 Hearts`——用器官材料给装备加固定属性 |

#### 3.3.7 其他重要系统（表2）

| 系统 | 条目数 | 关键机制 |
|---|---|---|
| **龙之石 D-Stoning** | **26** 条 | `Dstone Transformation`；另有 `Anya's Gift D-Stone` |

### 3.4 配方字段解读（cubemain.txt）

| 字段 | 含义 |
|---|---|
| `description` | 配方描述（决定家族分类） |
| `enabled` | 是否启用（1=启用） |
| `op` | 操作类型（决定配方行为模式，见下） |
| `numinputs` | 输入物品数量 |
| `input 1~7` | 输入物品代码（支持 `,qty=N` 数量、`"a,b"` 或关系、`nru` 非符文等限定） |
| `output` | 输出物品代码（`useitem` = 原地修改输入物，`void` = 消耗无产出） |
| `lvl` / `plvl` / `ilvl` | 输出物品等级控制 |
| `mod 1~5` | 输出附加属性 |
| `b mod` / `c mod` | 备选输出分支 |

**`op` 值分布（实测）**


#### 3.4 配方字段解读（cubemain.txt）（表2）

| op | 数量 | 典型用途 |
|---|---|---|
| 18 | 10580 | 主要配方模式（受膏/坩埚/暗金/移除等） |
| （空） | 4838 | 未指定 op，走默认行为（多为简单转换） |
| 16 | 3114 | 地图随机化 |
| 15 | 1372 | 陷阱类配方 |
| 6 | 255 | 取孔（Unsocket） |
| 3 | 97 | 击杀账簿 |
| 17 | 28 | 属性互换（如「力量转敏捷」） |
| 28 | 5 | 特殊模式 |
| 4 | 2 | 特殊模式 |

**输入代码语法速查**


#### 3.4 配方字段解读（cubemain.txt）（表3）

| 写法 | 含义 |
|---|---|
| `weap` | 任意武器 |
| `armo` | 任意护甲 |
| `"weap,nru"` | 武器，但非符文 |
| `"char,uni"` | 暗金护身符 |
| `key,qty=2` | 钥匙 ×2 |
| `rnd` | 随机物品 |
| `"hp1,qty=3"` | 治疗药水（1 级）×3 |

---

## 模块四：伤害类型与加成机制

### 4.1 伤害类型全谱（properties.txt，805 条属性）

| 伤害类型 | 属性代码 | 对应 stat |
|---|---|---|
| **物理** | `dmg-min` / `dmg-max` / `dmg%` | 直接改伤害上下限 |
| **物理（固定值）** | `dmg-norm` | `mindamage` |
| **火焰** | `dmg-fire` | `firemindam` |
| **冰冷** | `dmg-cold` | `coldmindam` |
| **闪电** | `dmg-ltng` | `lightmindam` |
| **毒素** | `dmg-pois` | `poisonmindam` |
| **魔法** | `dmg-mag` | `magicmindam` |
| **流血** | `dmg-bleed` | `bleedmindam` |
| **投掷** | `dmg-throw` | `item_throw_mindamage` |
| **元素（三合一）** | `dmg-elem` | 同时加火/冰/电 |

> **ESR 新增了「流血 BLEED」作为独立伤害类型**，这是原版没有的。`itemstatcost.txt` 中实测有三个专属 stat：`bleedmindam`（ID 435）、`bleedmaxdam`（ID 436）、`bleedlength`（ID 437）。有独立的 `length` 说明它是**持续伤害（DoT）**，与原版的「撕裂伤口 Open Wounds」是不同机制。
>
> 每个伤害类型都有对应的 `_cap` 上限属性（如 `firemindam_cap`、`bleedmindam_cap`），说明各类型伤害的数值上限也可被装备突破（见 5.3）。

### 4.2 伤害加成的作用对象分类

ESR 的伤害加成分为**三个层次**，这是理解配装的关键：

| 层次 | 属性代码示例 | 作用范围 |
|---|---|---|
| **① 武器伤害加成** | `dmg%`、`dmg-min`、`dmg-max` | 只加武器基础伤害，被技能倍率放大 |
| **② 总伤害加成** | `total-physical-damage%`、`dmg-min-total%`、`dmg-max-total%` | 加最终总伤害，**不受武器基础限制** |
| **③ 特定类型加成** | `dmg-demon`、`dmg-undead`、`dmg-mon` | 只对特定怪物类型生效 |

**按怪物类型的额外伤害**

| 属性 | stat | 说明 |
|---|---|---|
| `dmg-demon` | `item_demondamage_percent` | 对恶魔额外伤害 % |
| `dmg-undead` | `item_undeaddamage_percent` | 对不死额外伤害 % |
| `dmg-mon` / `dmg-mon%` | `damage_vs_montype` | 对指定怪物类型 |

> 这三类都有对应的 `-cap` 上限属性（`dmg-demon-cap` 等），说明 ESR 允许通过装备**突破默认上限**。

### 4.3 力量与敏捷的伤害贡献

**这是很多人配错装的地方。** 武器表里的 `StrBonus` / `DexBonus` 决定该武器吃哪个属性：数值是**百分比权重**（100 = 标准，75 = 只吃 75%，110/120 = 超额加成）。

**全表系数分布（实测 674 件武器）**

| StrBonus | 件数 | DexBonus | 件数 |
|---|---|---|---|
| 100（标准） | 415 | （无） | 403 |
| 75 | 130 | 75 | 237 |
| （无） | 76 | 50 | 32 |
| 110 | 38 | 100 | 2 |
| 120 | 14 | | |
| 50 | 1 | | |

**按武器类型的实际系数**

| 武器类型 | 代表基底 | Str | Dex | 结论 |
|---|---|---|---|---|
| 斧 Axe | Hand Axe | 100 | — | **纯力量** |
| 剑 Sword | Short Sword | 100 | — | **纯力量** |

#### 4.3 力量与敏捷的伤害贡献（表2）

| 武器类型 | 代表基底 | Str | Dex | 结论 |
|---|---|---|---|---|
| 钉头锤 Mace | Mace | 100 | — | **纯力量** |
| 棍棒 Club | Club | 100 | — | **纯力量** |
| 长矛 Spear | Spear | 100 | — | **纯力量** |
| 长柄 Polearm | Bardiche | 100 | — | **纯力量** |
| 法杖 Staff | Short Staff | 100 | — | **纯力量** |
| 权杖 Scepter | Scepter | 100 | — | **纯力量** |
| 魔杖 Wand | Wand | 100 | — | **纯力量** |
| **锤 Hammer** | War Hammer | **110** | — | **力量超额加成** |
| 弓 Bow | Short Bow | — | 75 | **纯敏捷** |
| 亚马逊弓 | Stag Bow | — | 75 | **纯敏捷** |

#### 4.3 力量与敏捷的伤害贡献（表3）

| 武器类型 | 代表基底 | Str | Dex | 结论 |
|---|---|---|---|---|
| 匕首 Knife | Dagger | 100 | 50 | **力量为主** |
| 死灵匕首 | Ritualistic Dagger | 100 | 75 | **力量为主** |
| 双手武士刀 | Katana | 100 | 50 | **力量为主** |
| 单手武士刀（旧） | Ninja To | 50 | **100** | **敏捷为主** |
| 标枪 Javelin | Javelin | 75 | 75 | **均衡** |
| 投掷斧/匕首 | Throwing Axe/Knife | 75 | 75 | **均衡** |
| 拳套/爪 | Katar / Hand Scythe | 75 | 75 | **均衡** |
| 十字弓 Crossbow | Light Crossbow | 75 | 75 | **均衡** |
| 法球 Orb | Eagle Orb | 100 | 75 | **力量为主** |
| 圣光盾/虚空刃 | Blessed Edge / Voidblade | 75~100 | 50~75 | 视基底 |

> **配装要点**：
> - 用斧/剑/锤/矛/法杖 → 堆**力量**
> - 用弓 → 堆**敏捷**（Str 完全不加伤害）
> - 用标枪/投掷/爪/十字弓 → **力敏都要**（各 75%）
> - 用锤（Hammer）→ 力量收益 **110%**，是纯力量武器里最高的
>
> `StrBonus` / `DexBonus` 为空表示该武器**完全不吃**这个属性。

### 4.4 按等级/按时间的动态加成

ESR 有一整套「随等级成长」的加成属性，这是它区别于原版的重要设计：

| 属性代码 | stat | 含义 |
|---|---|---|
| `dmg/lvl` | `item_maxdamage_perlevel` | 每级加最大伤害 |
| `dmg%/lvl` | `item_maxdamage_percent_perlevel` | 每级加伤害 % |
| `dmg-fire/lvl` | `item_fire_damagemax_perlevel` | 每级加火焰伤害 |
| `dmg-cold/lvl` | `item_cold_damagemax_perlevel` | 每级加冰冷伤害 |
| `dmg-ltng/lvl` | `item_ltng_damagemax_perlevel` | 每级加闪电伤害 |
| `dmg-pois/lvl` | `item_pois_damagemax_perlevel` | 每级加毒素伤害 |
| `dmg-mag/lvl` | `item_magic_damagemax_perlevel` | 每级加魔法伤害 |
| `dmg-dem/lvl` | `item_damage_demon_perlevel` | 每级加对恶魔伤害 |
| `dmg-und/lvl` | `item_damage_undead_perlevel` | 每级加对不死伤害 |
| `crit-dmg/lvl` | `item_criticaldamage_perlevel` | 每级加暴击伤害 |

#### 4.4 按等级/按时间的动态加成（表2）

| 属性代码 | stat | 含义 |
|---|---|---|
| `pierce-dmg/lvl` | `item_piercedmg_perlevel` | 每级加物理穿透 |

**按时间（`/time`）变体**：`dmg/time`、`dmg-cold/time`、`dmg-dem/time` 等，机制类似但按游戏时间计算，多见于特殊装备。

### 4.5 元素穿透（Pierce）机制

ESR 的穿透分两类，这是破免疫的关键：

**① 主动穿透（降低敌人抗性）**

| 属性 | stat |
|---|---|
| `pierce-fire` | `passive_fire_pierce` |
| `pierce-cold` | `passive_cold_pierce` |
| `pierce-ltng` | `passive_ltng_pierce` |
| `pierce-pois` | `passive_pois_pierce` |
| `pierce-mag` | `passive_mag_pierce` |
| `pierce-dmg` | `passive_dmg_pierce`（物理穿透） |
| `pierce-all` / `pierce-ele-res` | 全元素穿透 |

**② 破免疫（Pierce Immunity）**

| 属性 | stat | 作用 |
|---|---|---|
| `pierce-immunity-fire` | `item_pierce_fire_immunity` | 破火焰免疫 |

#### 4.5 元素穿透（Pierce）机制（表2）

| 属性 | stat | 作用 |
|---|---|---|
| `pierce-immunity-cold` | `item_pierce_cold_immunity` | 破冰冷免疫 |
| `pierce-immunity-light` | `item_pierce_light_immunity` | 破闪电免疫 |
| `pierce-immunity-poison` | `item_pierce_poison_immunity` | 破毒素免疫 |
| `pierce-immunity-magic` | `item_pierce_magic_immunity` | 破魔法免疫 |
| `pierce-immunity-damage` | `item_pierce_damage_immunity` | 破物理免疫 |

> **这是 ESR 终局配装的核心**：原版无法破的免疫，在 ESR 里可以靠装备的 `pierce-immunity-*` 打破。每个穿透属性都有对应 `-cap`，可被其他装备提高上限。

**③ 无视抗性（更彻底）**

| 属性 | stat | 说明 |
|---|---|---|
| `ignore-undead-resist` | `skill_bypass_undead` | 完全无视不死抗性 |
| `ignore-demon-resist` | `skill_bypass_demons` | 完全无视恶魔抗性 |

#### 4.5 元素穿透（Pierce）机制（表3）

| 属性 | stat | 说明 |
|---|---|---|
| `ignore-beast-resist` | `skill_bypass_beasts` | 完全无视野兽抗性 |

### 4.6 法术伤害加成

ESR 把法术伤害单独拆出来，与原版的「+X% 元素技能伤害」不同：

| 属性 | stat | 说明 |
|---|---|---|
| `spell-damage` | `passive_fire_mastery` | 法术伤害加成 |
| `spell-elemental-damage` | `passive_fire_mastery` | 元素法术伤害 |
| `extra-skill-dmg%-rand` | `passive_fire_mastery` | 随机技能伤害加成 |
| `total-elemental-min/max-damage` | `total_elemental_*` | 元素总伤害上下限 |
| `total-fire-damage` / `total-cold-damage` | `total_fire_damage` / `total_cold_damage` | 单元素总伤害 |
| `total-poison-magic-damage` | `total_poison_magic_min_damage` | 毒+魔法总伤害 |

> **注意**：`spell-damage` 与 `spell-elemental-damage` 都指向 `passive_fire_mastery`，说明游戏内部复用同一个 stat 位。实际表现需在游戏中验证是否真的等价（见待核对项）。

### 4.7 十字弓特殊机制（ESR 重做）

官网明确说明十字弓被根本性重做，数据表中有对应属性：

| 属性 | stat | 说明 |
|---|---|---|
| `total-crossbow-damage` | `totalcrossbowdamage` | 十字弓总伤害加成 |

- **装填机制**：最多可连发 3 支矢，用掉后逐支装填
- **补偿**：大幅总伤害加成，攻击动画固定 0.2 秒
- 该机制由 `itemtypes.txt` 的 `Reload` / `ReEquip` / `Quiver` 字段驱动

---

## 模块五：防御、抗性与减伤

### 5.1 抗性类型（6 种，比原版多魔法）

| 抗性 | 属性代码 | stat |
|---|---|---|
| 火焰 | `res-fire` | `fireresist` |
| 冰冷 | `res-cold` | `coldresist` |
| 闪电 | `res-ltng` | `lightresist` |
| 毒素 | `res-pois` | `poisonresist` |
| **魔法** | `res-mag` | `magicresist`（**ESR 新增**） |
| 全部 | `res-all` / `res-elem` | 四元素全加 |

**抗性上限提升**

| 属性 | stat |
|---|---|
| `res-fire-max` / `res-cold-max` / `res-ltng-max` / `res-pois-max` / `res-mag-max` | `max*resist` |
| `res-all-max` / `res-elem-max` | 全抗上限 |

### 5.2 减伤体系

| 属性 | stat | 说明 |
|---|---|---|
| `red-dmg` | `normal_damage_reduction` | 物理固定减伤 |
| `red-dmg%` | `damageresist` | 物理百分比减伤（DR%） |
| `red-mag` | `magic_damage_reduction` | 魔法固定减伤 |

> 注意 `red-dmg%` 指向的是 `damageresist`（物理减伤），不是抗性。

### 5.3 上限突破机制（ESR 最核心的底层设计）

ESR 为几乎所有可成长属性都配了一个 `_cap`（上限覆盖）属性。`itemstatcost.txt` 中实测共有 **122 个 `_cap` 属性**，这意味着「原版上限」在 ESR 里**几乎都可以被装备突破**。

**上限覆盖覆盖的范围（按类别）**

| 类别 | 覆盖属性示例 |
|---|---|
| **基础属性** | `strength_cap`、`dexterity_cap`、`energy_cap`、`vitality_cap` |
| **生命/法力** | `maxhp_cap`、`maxmana_cap`、`maxstamina_cap`、`item_maxhp_percent_cap`、`item_maxmana_percent_cap` |
| **物理伤害** | `mindamage_cap`、`maxdamage_cap`、`damagepercent_cap` |
| **元素伤害** | `firemindam_cap`、`firemaxdam_cap`、`coldmindam_cap`、`coldmaxdam_cap`、`lightmindam_cap`、`lightmaxdam_cap`、`poisonmindam_cap`、`poisonmaxdam_cap`、`magicmindam_cap`、`magicmaxdam_cap` |
| **抗性** | `fireresist_cap`、`coldresist_cap`、`lightresist_cap`、`poisonresist_cap`、`magicresist_cap` + 各自的 `max*resist_cap` |
| **减伤** | `normal_damage_reduction_cap`、`magic_damage_reduction_cap`、`damageresist_cap` |
| **攻速/施法/格挡** | `attackrate_cap`、`item_fasterattackrate_cap`、`item_fastercastrate_cap`、`item_fasterblockrate_cap`、`item_fastergethitrate_cap` |
| **防御** | `armorclass_cap`、`item_armor_percent_cap`、`toblock_cap` |
| **命中** | `tohit_cap` |
| **穿透** | `passive_*_pierce_cap`（火/冰/电/毒/魔/物理 6 类） |

#### 5.3 上限突破机制（ESR 最核心的底层设计）（表2）

| 类别 | 覆盖属性示例 |
|---|---|
| **吸血吸蓝** | `lifedrain_cap`、`manadrain_cap` |
| **掉落收益** | `item_goldbonus_cap`、`item_magicbonus_cap`、`item_addexperience_cap` |
| **其他** | `hpregen_cap`、`manarecoverybonus_cap`、`velocitypercent_cap`、`item_healafterkill_cap`、`item_reducedprices_cap`、`item_lightradius_cap`、`item_nonclassskill_cap`、`item_attackertakesdamage_cap` |

> **这是理解 ESR 配装思路的钥匙**：原版里「攻速有上限、抗性封顶 75%、吸血有上限」这些硬约束，在 ESR 里全部变成了**可以被装备词缀抬高的软上限**。代价是这些 `_cap` 属性本身要占词缀位，形成「堆上限 vs 堆数值」的取舍。这也是 ESR 装备池能膨胀到 1390 件暗金的原因——每件装备都可能提供不同的上限突破组合。

### 5.4 其他防御属性

| 属性 | stat | 说明 |
|---|---|---|
| `ac` / `ac%` | `armorclass` / `item_armor_percent` | 防御值与防御 % |
| `block` / `block2` | `toblock` / `item_fasterblockrate` | 格挡率 / 格挡速度 |
| `dmg-to-mana` | `item_damagetomana` | 伤害转法力 |
| `abs-crush` / `abs-crush%` | — | 吸收压碎性打击 |
| `curse-res` | `curse_resistance` | 诅咒抗性 |
| `passive-summ-elemental-resist` | — | 召唤物元素抗性 |
| `passive-summ-phys-resist` | — | 召唤物物理抗性 |

---

## 模块六：战斗触发机制

### 6.1 触发类属性

| 属性 | stat | 说明 |
|---|---|---|
| `crush` / `crush/lvl` | `item_crushingblow` | 压碎性打击（按比例削血） |
| `deadly` / `deadly/lvl` | `item_deadlystrike` | 致命打击（双倍伤害） |
| `deadlycrush` | `item_crushingblow` | 同时具备两种 |
| `openwounds` | `item_openwounds` | 撕裂伤口（持续流血） |
| `crit-dmg` | `criticaldamage` | 暴击伤害加成 |
| `crush-dmg` | `crushingblow_damage` | 压碎打击的伤害数值 |
| `att-skill` | `item_skillonattack` | 攻击时触发技能 |
| `takedmg-skill` | `item_skillontakedmg` | 受击时触发技能 |
| `hit-skill` | （见灵魂容器） | 击中时触发技能 |

**各机制也有 `-cap` 上限**：`crush-cap`、`deadly-cap`、`freeze-cap`、`slow-cap`。

### 6.2 控制类

| 属性 | stat |
|---|---|
| `freeze` / `half-freeze` / `nofreeze` | `item_freeze` / `item_halffreezeduration` / `item_cannotbefrozen` |
| `slow` | `item_slow` |
| `knock` | `item_knockback` |
| `pierce` | `item_pierce` |

### 6.3 技能触发系统

ESR 大量使用「装备触发技能」作为构建核心：

- `att-skill`（func=11）：攻击时按几率触发
- `takedmg-skill`：受击时触发
- `hit-skill`：灵魂容器系统专门提供
- 触发参数由 `itemstatcost` 的 `Send Param Bits` 等字段控制技能 ID 与等级

---

## 模块七：宝石、符文与镶嵌

### 7.1 宝石体系

`gems.txt` 共 **179** 行，但其中前 48 行为真正的宝石（8 种 × 6 档），**其余为符文条目**（`r01` 起，与 `misc.txt` 共用同一张表）。

**品质阶梯（6 档）**：碎裂 Chipped → 有瑕 Flawed → 标准（无前缀）→ 无瑕 Flawless → 有疵 Blemished → 完美 Perfect

**宝石种类（8 种，实测编码）**

| 宝石 | 中文 | 编码序列（碎裂→完美） |
|---|---|---|
| Amethyst | 紫水晶 | `gcv` `gfv` `gsv` `gzv` `gpv` `gvb` |
| Saphire | 蓝宝石 | `gcb` `gfb` `gsb` `glb` `gpb` `gbb` |
| Emerald | 绿宝石 | `gcg` `gfg` `gsg` `glg` `gpg` `ggb` |
| Ruby | 红宝石 | `gcr` `gfr` `gsr` `glr` `gpr` `grb` |
| Diamond | 钻石 | `gcw` `gfw` `gsw` `glw` `gpw` `gwb` |
| Topaz | 黄玉 | `gcy` `gfy` `gsy` `gly` `gpy` `gyb` |
| Skull | 骷髅 | `skc` `skf` `sku` `skl` `skz` `skb` |
| Obsidian | 黑曜石 | `gck` `gfk` `gsk` `gzk` `gpk` `gbk` |

> 注意表内英文拼写为 `Saphire`（官方原样拼写错误，非笔误），`Flwless Saphire` 同理。检索时需按原样匹配。
>
> **Obsidian（黑曜石）是 ESR 替换原版的存在**，原版 7 种宝石中无黑曜石。

### 7.2 宝石加成的三层结构（关键机制）

宝石的属性**不是直接写在 gems.txt 里**，而是分三层：

```
gems.txt 中：
  weaponMod1Code = perfect-amethyst-weap   ← 第 1 层：指向 propertygroups
  weaponMod2Code = swing2                  ← 第 2 层：直接属性
  weaponMod2Min/Max = 30/30
  weaponMod3Code = thorns                  ← 第 3 层：直接属性
  weaponMod3Min/Max = 200/200
```

第 1 层指向 `propertygroups.txt`，那里再组合多条属性：

```
propertygroups.txt 中 perfect-amethyst-weap：
  Prop1 = gem-master, ModMin1/Max1 = 1/1   ← 宝石专精 +1
  Prop2 = att,        ModMin2/Max2 = 180/180 ← 命中 +180
```

**完美紫水晶完整效果（实测）**

| 镶嵌位置 | 效果 |
|---|---|
| **武器** | 宝石专精 +1、攻击速度 +30%、荆棘 +200 |
| **头盔** | 宝石专精 +1、物理减伤 12、魔法减伤 12 |
| **盾牌** | 宝石专精 +1、格挡率 +2%、格挡速度 +30% |

> **`gem-master`（宝石专精）是 ESR 特有属性**：它提升所有已镶嵌宝石的效果，形成「多孔 + 宝石专精」的乘算收益。这是 ESR 鼓励多孔装备的深层原因。

### 7.3 符文体系（131 种，远超原版 33 种）

`misc.txt` 中 `type=rune` 共 **131** 条，分为三类：

| 类别 | 编码范围 | 数量 | 说明 |
|---|---|---|---|
| **汉字符文** | `r01`~`r50` | 48 | ESR 原创，单/双字音节名 |
| **LoD 传统符文** | `r51`~`r83` | 33 | El ~ Zod，与原版一一对应 |
| **概念符文** | `r84`~`r97` | 14 | 元素/概念命名 |
| **水晶 Crystal** | `xr0~xry`、`xt0~xty`、`xl0~xly` | 36 | 碎裂/普通/有瑕三档 × 12 色 |

**① 汉字符文（`r01`~`r50`，48 种）**

| 编码 | 名称 | 等级 | 编码 | 名称 | 等级 |
|---|---|---|---|---|---|
| `r01` | I Rune | 2 | `r26` | To Rune | 36 |
| `r02` | U Rune | 3 | `r27` | Wa Rune | 38 |
| `r03` | Shi Rune | 4 | `r28` | Ha Rune | 39 |
| `r04` | Ka Rune | 5 | `r29` | Na Rune | 40 |

#### 7.3 符文体系（131 种，远超原版 33 种）（表2）

| 编码 | 名称 | 等级 | 编码 | 名称 | 等级 |
|---|---|---|---|---|---|
| `r05` | N Rune | 6 | `r30` | Ni Rune | 42 |
| `r06` | Ku Rune | 7 | `r31` | Se Rune | 43 |
| `r07` | Yo Rune | 9 | `r32` | Fu Rune | 44 |
| `r08` | Ki Rune | 10 | `r33` | Ma Rune | 45 |
| `r09` | Ri Rune | 12 | `r34` | Hi Rune | 46 |
| `r10` | Mi Rune | 13 | `r35` | Mo Rune | 47 |
| `r11` | Ya Rune | 15 | `r36` | No Rune | 48 |
| `r12` | A Rune | 17 | `r37` | Te Rune | 50 |
| `r13` | Tsu Rune | 19 | `r38` | Ro Rune | 51 |
| `r14` | Chi Rune | 20 | `r39` | So Rune | 52 |

#### 7.3 符文体系（131 种，远超原版 33 种）（表3）

| 编码 | 名称 | 等级 | 编码 | 名称 | 等级 |
|---|---|---|---|---|---|
| `r15` | Sa Rune | 22 | `r40` | Mu Rune | 54 |
| `r16` | Yu Rune | 23 | `r41` | Ne Rune | 55 |
| `r17` | Ke Rune | 24 | `r42` | Re Rune | 56 |
| `r18` | E Rune | 26 | `r43` | Su Rune | 57 |
| `r19` | Ko Rune | 27 | `r44` | He Rune | 59 |
| `r20` | Ra Rune | 28 | `r45` | Nu Rune | 60 |
| `r21` | O Rune | 30 | `r46` | Wo Rune | 60 |
| `r22` | Ho Rune | 31 | `r48` | Hu Rune | 44 |
| `r23` | Me Rune | 32 | `r50` | Null Rune | 60 |
| `r24` | Ru Rune | 34 | | | |

#### 7.3 符文体系（131 种，远超原版 33 种）（表4）

| 编码 | 名称 | 等级 | 编码 | 名称 | 等级 |
|---|---|---|---|---|---|
| `r25` | Ta Rune | 35 | | | |

> 编号 `r47` / `r49` 在表中**不存在**，所以 `r01~r50` 实际只有 48 条。

**② LoD 传统符文（`r51`~`r83`，33 种，完整对应原版）**

| 编码 | 名称 | 等级 | 编码 | 名称 | 等级 |
|---|---|---|---|---|---|
| `r51` | El | 11 | `r68` | Ko | 39 |
| `r52` | Eld | 11 | `r69` | Fal | 41 |
| `r53` | Tir | 13 | `r70` | Lem | 43 |

#### 7.3 符文体系（131 种，远超原版 33 种）（表5）

| 编码 | 名称 | 等级 | 编码 | 名称 | 等级 |
|---|---|---|---|---|---|
| `r54` | Nef | 13 | `r71` | Pul | 45 |
| `r55` | Eth | 15 | `r72` | Um | 47 |
| `r56` | Ith | 15 | `r73` | Mal | 49 |
| `r57` | Tal | 17 | `r74` | Ist | 51 |
| `r58` | Ral | 19 | `r75` | Gul | 53 |
| `r59` | Ort | 21 | `r76` | Vex | 55 |
| `r60` | Thul | 23 | `r77` | Ohm | 57 |
| `r61` | Amn | 25 | `r78` | Lo | 59 |
| `r62` | Sol | 27 | `r79` | Sur | 61 |
| `r63` | Shael | 29 | `r80` | Ber | 63 |

#### 7.3 符文体系（131 种，远超原版 33 种）（表6）

| 编码 | 名称 | 等级 | 编码 | 名称 | 等级 |
|---|---|---|---|---|---|
| `r64` | Dol | 31 | `r81` | Jah | 65 |
| `r65` | Hel | 33（**等级需求 0**） | `r82` | Cham | 67 |
| `r66` | Io | 35 | `r83` | Zod | 69 |
| `r67` | Lum | 37 | | | |

> **注意 `r65` Hel Rune**：物品等级 33 但**等级需求为 0**，这是原版就有的特性（减需求符文）。

**③ 概念符文（`r84`~`r97`，14 种，全部等级 60）**

Moon（月）、Fire（火）、Water（水）、Wood（木）、Metal（金）、Earth（土）、Sun（日）、Thunder（雷）、Wind（风）、Dragon（龙）、Life（生）、Death（死）、Heaven（天）、God（神）

> 这 14 个是 ESR 原创的高阶符文，命名取自东方五行/自然概念，与汉字符文体系呼应。

**④ 水晶 Crystal（36 种，`xXX` 编码）**

三档品质 × 12 色：`xr0~xry`（碎裂 12）、`xt0~xty`（普通 12）、`xl0~xly`（有瑕 12）

> **查符文之语配方时的关键提醒**：`r01~r50`（汉字/概念）与 `r51~r83`（LoD）是**两套独立体系**，配方表中不会混用。看到 `r21` 指的是「O Rune」而不是「Pul Rune」（Pul 是 `r71`）。

### 7.4 符文之语（runes.txt）

- 共 **1243** 行，**400** 个唯一符文之语名称
- 关键字段：`itype1~6`（可用底材类型）、`etype1~5`（排除类型）、`Rune1~Rune6`（符文顺序）
- 官网 `runewords.htm` 现为 5 列结构（旧版 6 列），已有 `runewords.md`（409 条）覆盖

### 7.5 宝石之语与孔数策略

- **宝石之语 Gemwords**：737 条（官网 `gemwords.htm`），用同种宝石组合成词
- **孔数上限**：武器最高 6 孔（173 件支持），护甲 3 孔为主
- **取孔成本极低**：任意装备 + 1 把钥匙即可取孔（见 3.3.5），所以**镶嵌不是不可逆决策**

---

## 模块八：技能与职业体系

### 8.1 技能总量

`skills.txt` 共 **1638** 行，其中 8 个职业各 **35** 个技能（其余 1358 行为怪物技能、被动、内部技能等）。

| 职业代码 | 职业 | 初始力/敏/智/体 | 技能数 |
|---|---|---|---|
| `ama` | 亚马逊 Amazon | 25 / 40 / 15 / 20 | 35 |
| `sor` | 法师 Sorceress | 15 / 25 / 45 / 15 | 35 |
| `nec` | 死灵法师 Necromancer | 20 / 25 / 35 / 20 | 35 |
| `pal` | 圣骑士 Paladin | 30 / 25 / 20 / 25 | 35 |
| `bar` | 野蛮人 Barbarian | 35 / 30 / 10 / 25 | 35 |
| `dru` | 德鲁伊 Druid | 35 / 20 / 20 / 25 | 35 |
| `ass` | 刺客 Assassin | 25 / 25 / 25 / 25 | 35 |
| **`war`** | **术士 Warlock（ESR 新增第 8 职业）** | **20 / 20 / 30 / 30** | 35 |

> **重要发现**：`charstats.txt` 的 `class` 列实测为 8 个职业，其中 **`Warlock`（术士）是 ESR 新增职业**，原版只有 7 个。
>
> 术士技能以**恶魔召唤与血魔法**为主，前 10 个技能实测为：Summon Goatman（召唤羊头人）、Demonic Mastery（恶魔精通）、Levitate（漂浮）、Hex Bane（咒术克星）、Miasma Bolt（瘴气弹）、Hellfire Lance（地狱火长矛）、Cleave（劈砍）、Sigil Lethargy（昏睡符文）、Blood Boil（血液沸腾）、Blood Oath（血之誓约）。
>
> 术士初始属性偏智力（30）与体力（30），走「召唤 + 法术」路线，不是物理近战职业。

### 8.2 技能相关配套表

| 表 | 条目数 | 用途 |
|---|---|---|
| `skilldesc.txt` | — | 技能描述文本与参数 |
| `states.txt` | — | 状态效果（buff/debuff） |
| `charstats.txt` | — | 各职业基础属性成长 |

### 8.3 升华与专精

升华职业（Ascendancy）与专精（Specialization）**不在 excel 数据表中**，属于插件/脚本层实现，已有专门 KB：

- `ascendancies.md`：15 种升华职业 + 升华挑战条件（Tier 1-5，原 `ascendancy_challenges.md` 已于 2026-12-07 合并至此）
- `specializations.md`：4 专精 × 15 天赋 = 60 条

---

## 待核对项与资料缺失

### A. 版本差异（最重要）

| 编号 | 项目 | 状态 | 说明 |
|---|---|---|---|
| **A1** | 本机 3.3.04 vs 官网 3.11 | **需注意** | 本文件全部数值来自本机表。官网页面（如 `weapons.htm` 852 行）为 3.11 数据，与本机表可能不一致。回答数值问题须说明依据 |
| A2 | 本机 `modinfo.json` 写 3.2.09 | **内部矛盾** | 同一 mod 的 `modinfo.json` 写 `3.2.09`，而 `d2rloader/metadata.json` 与启动器清单写 `3.3.04`。以 3.3.04 为准（后两者更新） |
| A3 | 旧攻略站 `d2r.dpdns.org` | **已失效** | 现仅剩 494 字节空壳。此前基于该站生成的 KB 文件（anointments/corruptions/materials 等 11 个）**数据来源已不可验证**，建议以本机数据表重新核对 |

### B. 数据可读性问题

| 编号 | 项目 | 状态 | 说明 |
|---|---|---|---|
| B1 | 宝石属性的中文名 | **缺失** | `perfect-amethyst-weap` 这类 propertygroup 代码在 `item-modifiers.json`（1464 条）中**查不到中文翻译**。宝石效果的中文表述需人工对照官网 `gems.htm` |
| B2 | `spell-damage` 与 `spell-elemental-damage` | **待验证** | 两者都指向 `passive_fire_mastery`，是否真正等价需游戏内实测 |
| B3 | `StrBonus` / `DexBonus` 完整系数表 | **已补充** | 已在 4.3 节给出全表分布（100/75/110/120/50 五档）与按武器类型的实际系数。逐武器完整清单仍可按需定向提取 |
| B4 | 圣化在 cubemain 中的命名 | **已澄清** | 不以 `Sanctif` 开头，实际为 `<部位> Sanctification <编号>`，共 659 条 |
| B5 | `[SECRET31]~[SECRET36]` 配方 | **未解析** | 6 组 × 69 条 = 414 条配方描述为密文，用途不明，需游戏内验证 |
| B6 | `dmg-slash` / `dmg-crush` / `dmg-thrust` | **无 stat 定义** | 这三个属性有 code 但 `stat1` 为空，可能是废弃字段或由代码直接处理 |
| B7 | 术士 Warlock 职业的中文译名 | **需确认** | 数据表 `class` 列为 `Warlock`，本文件译作「术士」；官网中文页可能用「巫术师/术士」等不同译名，需对照 `zhCN` 页面确认 |
| B8 | 122 个 `_cap` 属性的实际生效范围 | **部分未验证** | 数量与命名已实测，但每个 `_cap` 是否有实际装备提供、以及上限能抬到多少，需逐条查 `properties.txt` 与装备数据 |

### C. 未覆盖的游戏内容

| 编号 | 项目 | 状态 | 说明 |
|---|---|---|---|
| C1 | 怪物与掉落 | **未梳理** | `monstats.txt`（983KB）、`treasureclassex.txt`（530KB）本次未深入；掉落查询建议用官网 `drop-finder.html` |
| C2 | 终局地图细节 | **已有 KB** | 见 `endgame_maps.md`；数据表侧在 `levels.txt` / `lvlmaze.txt` |
| C3 | 佣兵系统 | **部分覆盖** | `hireling.txt`（35KB）+ 官网 `skill_information.htm` |
| C4 | 腐化具体数值 | **待重新核对** | 现有 `corruptions.md` 来源为已失效旧站；本机 `cubemain.txt` 中 Corrupt 家族 387 条可重新提取 |
| C5 | 受膏具体效果 | **待重新核对** | 同上，现有 `anointments.md` 来源失效；本机 5130 条 Anoint 配方可重新提取 |
| C6 | 材料（Materials） | **待重新核对** | 现有 `materials.md` 来源失效；本机可从 `misc.txt`（1247 行）与 `cubemain` 提取 |
| C7 | 灵魂容器完整效果 | **未入库** | 本机 850 条 Vessel 配方 + 官网 `vessel_of_souls.htm`（417 行）均未整理成 KB |

### D. 本次梳理的方法说明

- 所有数字均为**当次实测**（`wc -l` / 字段统计），未沿用历史会话数字
- 装备三阶判定基于 `normcode`/`ubercode`/`ultracode` 三列的互相指向关系
- 配方家族分类基于 `description` 前缀正则匹配，225 个家族中有部分可能因命名不规则而归类偏差
- 伤害/抗性属性清单基于 `properties.txt` 的 `code` 与 `stat1` 列，`func` 编码语义由典型属性反推

---

## 附：数据表索引（供进一步查询）

| 数据表 | 行数 | 大小 | 主要内容 |
|---|---|---|---|
| `weapons.txt` | 674 | 268 KB | 武器基底 |
| `armor.txt` | 416 | 157 KB | 护甲基底 |
| `itemtypes.txt` | 197 | 18 KB | 物品类型层级 |
| `uniqueitems.txt` | 1390 | 352 KB | 暗金装备 |
| `setitems.txt` | 270 | 75 KB | 套装单件 |
| `sets.txt` | 78 | 18 KB | 套装套系 |
| `gems.txt` | 179 | 25 KB | 宝石（前 48 行）+ 符文条目 |
| `runes.txt` | 1243 | 205 KB | 符文之语 |
| `properties.txt` | 805 | 80 KB | 属性定义 |
| `propertygroups.txt` | 1412 | 203 KB | 属性组合 |

#### 附：数据表索引（供进一步查询）（表2）

| 数据表 | 行数 | 大小 | 主要内容 |
|---|---|---|---|
| `itemstatcost.txt` | 1069 | 104 KB | 属性数值规则 |
| `cubemain.txt` | 20296 | 4.6 MB | 全部合成配方 |
| `magicprefix.txt` | 920 | 82 KB | 魔法前缀 |
| `magicsuffix.txt` | 1598 | 159 KB | 魔法后缀 |
| `qualityitems.txt` | 150 | 9 KB | 品质词缀 |
| `misc.txt` | 1247 | 484 KB | 杂项物品（含符文） |
| `skills.txt` | 1638 | 1.1 MB | 技能 |
| `monstats.txt` | — | 983 KB | 怪物（本次未梳理） |
| `treasureclassex.txt` | — | 530 KB | 掉落（本次未梳理） |
