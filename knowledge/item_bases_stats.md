# 物品底材属性表

来源: 本机 `esr-wiki-overlay` 插件 `wiki-data.txt` 的 `item-bases` 页（护甲 316 + 武器 506）
数据基线: 本机 mod **3.3.04**
更新: 2026-12-06

## 怎么用

玩家问「这个底材好不好 / 能打几个孔 / 要多少力量」时查本表。
每行给出：名称、代码、阶级、族、Qlvl（掉落等级）、需求等级/力量/敏捷、伤害或防御、孔数上限、宝石类型。

**图片**：本表不逐条列图片（底材图与 `item_image_index.md` 完全对应）。
查图请用 `item_image_index.md`，或直接拼：

```
https://raw.githubusercontent.com/kamesama-zh/esr-kb/main/knowledge/images/<图片文件名>.webp
```

## 字段说明

| 字段 | 含义 |
| --- | --- | --- |
| Qlvl | 底材的物品等级，影响能出现什么词缀 |
| Req Lvl / Str / Dex | 需求等级 / 力量 / 敏捷 |
| Damage | 基础伤害（武器） |
| Defense | 基础防御（护甲） |
| Soc | 最大孔数（Socket） |
| Gem Type | 宝石镶嵌类型（决定能镶什么） |
| Str/Dex Bonus | 力量/敏捷加成系数（决定堆哪个属性收益高） |
| WSM | 武器速度修正（Weapon Speed Modifier，越负越快） |
| Hands | 单手/双手（`1H` 表示可单手持用） |
| Two-Handed | **双手持用时的伤害**。ESR 特色：很多剑既能单手持用也能双手持用，两种握法伤害不同——

#### 字段说明（表2）

| 字段 | 含义 |
| --- | --- | --- |
|  | `Damage` 列是单手持用伤害，`双手` 列是双手持用伤害，不要混淆 |
| Automod | 自动词缀（如 Tinkering Points） |
| Block% | 格挡率（盾牌） |
| FRW | 跑步速度加成（靴子） |

## 护甲底材（316 件）

### Armor（69 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Quilted Armor | `qui` | `items_armor_armor_quilted_armor` | 普通 | 18-22 | 0 | 0 | 1 | 0 | 15 | 4 | 2 | 52 |
| Leather Armor | `lea` | `items_armor_armor_leather_armor` | 普通 | 23-29 | 0 | 0 | 3 | 0 | 15 | 4 | 2 | 53 |
| Hard Leather Armor | `hla` | `items_armor_armor_hard_leather_armor` | 普通 | 30-38 | 0 | 0 | 5 | 0 | 20 | 4 | 2 | 53 |
| Studded Leather | `stu` | `items_armor_armor_studded_leather` | 普通 | 39-49 | 0 | 0 | 8 | 0 | 27 | 4 | 2 | 55 |
| Ring Mail | `rng` | `items_armor_armor_ring_mail` | 普通 | 50-62 | 0 | 2 | 11 | 0 | 36 | 5 | 2 | 56 |
| Scale Mail | `scl` | `items_armor_armor_scale_mail` | 普通 | 63-77 | 0 | 3 | 13 | 0 | 44 | 6 | 2 | 58 |
| Chain Mail | `chn` | `items_armor_armor_chain_mail` | 普通 | 78-94 | 0 | 2 | 15 | 0 | 48 | 5 | 2 | 59 |
| Breast Plate | `brs` | `items_armor_armor_breast_plate` | 普通 | 95-113 | 0 | 1 | 18 | 0 | 30 | 4 | 2 | 57 |
| Splint Mail | `spl` | `items_armor_armor_splint_mail` | 普通 | 114-136 | 0 | 2 | 20 | 0 | 51 | 5 | 2 | 60 |
| Plate Mail | `plt` | `items_armor_armor_plate_mail` | 普通 | 152-178 | 0 | 3 | 24 | 0 | 65 | 6 | 2 | 63 |

#### Armor（69 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Field Plate | `fld` | `items_armor_armor_field_plate` | 普通 | 179-207 | 0 | 2 | 27 | 0 | 55 | 5 | 2 | 63 |
| Gothic Plate | `gth` | `items_armor_armor_gothic_plate` | 普通 | 208-238 | 0 | 2 | 29 | 0 | 70 | 5 | 2 | 66 |
| Full Plate Mail | `ful` | `items_armor_armor_full_plate_mail` | 普通 | 272-306 | 0 | 3 | 31 | 0 | 80 | 6 | 2 | 70 |
| Ancient Armor | `aar` | `items_armor_armor_ancient_armor` | 普通 | 344-382 | 0 | 2 | 33 | 0 | 100 | 5 | 2 | 74 |
| Light Plate | `ltp` | `items_armor_armor_light_plate` | 普通 | 127-151 | 0 | 5 | 30 | 0 | 41 | 4 | 2 | 60 |
| Spiked Shoulder | `shl` | `items_armor_armor_spiked_armor` | 普通 | 239-271 | 0 | 0 | 32 | 0 | 30 | 2 | 2 | — |
| Elven Chain | `elv` | `items_armor_armor_elven_chain` | 普通 | 307-343 | 0 | 1 | 33 | 0 | 50 | 2 | 2 | 67 |
| Light Plate | `2tp` | `items_armor_armor_light_plate` | 普通 | 127-151 | 0 | 1 | 30 | 0 | 41 | 4 | 2 | 60 |
| Ghost Armor | `xui` | `items_armor_armor_quilted_armor` | 扩展 | 155-171 | 0 | 0 | 29 | 22 | 38 | 4 | 2 | 54 |
| Serpentskin Armor | `xea` | `items_armor_armor_leather_armor` | 扩展 | 172-190 | 0 | 0 | 31 | 24 | 43 | 4 | 2 | 55 |

#### Armor（69 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Demonhide Armor | `xla` | `items_armor_armor_hard_leather_armor` | 扩展 | 191-211 | 0 | 0 | 32 | 25 | 50 | 4 | 2 | 56 |
| Trellised Armor | `xtu` | `items_armor_armor_studded_leather` | 扩展 | 212-234 | 0 | 0 | 35 | 25 | 61 | 4 | 2 | 57 |
| Linked Mail | `xng` | `items_armor_armor_ring_mail` | 扩展 | 235-259 | 0 | 2 | 37 | 25 | 74 | 5 | 2 | 59 |
| Tigulated Mail | `xcl` | `items_armor_armor_scale_mail` | 扩展 | 260-286 | 0 | 3 | 39 | 25 | 86 | 6 | 2 | 61 |
| Mesh Armor | `xhn` | `items_armor_armor_chain_mail` | 扩展 | 287-315 | 0 | 2 | 40 | 25 | 92 | 5 | 2 | 62 |
| Cuirass | `xrs` | `items_armor_armor_breast_plate` | 扩展 | 316-346 | 0 | 1 | 43 | 25 | 65 | 4 | 2 | 60 |
| Russet Armor | `xpl` | `items_armor_armor_splint_mail` | 扩展 | 317-351 | 0 | 2 | 45 | 25 | 97 | 5 | 2 | 63 |
| Templar Coat | `xlt` | `items_armor_armor_plate_mail` | 扩展 | 369-407 | 0 | 3 | 49 | 25 | 118 | 6 | 2 | 67 |
| Sharktooth Armor | `xld` | `items_armor_armor_field_plate` | 扩展 | 408-448 | 0 | 2 | 52 | 25 | 103 | 5 | 2 | 66 |
| Embossed Plate | `xth` | `items_armor_armor_gothic_plate` | 扩展 | 449-491 | 0 | 2 | 54 | 25 | 125 | 5 | 2 | 69 |

#### Armor（69 件）（表4）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Chaos Armor | `xul` | `items_armor_armor_full_plate_mail` | 扩展 | 507-553 | 0 | 3 | 56 | 25 | 140 | 6 | 2 | 72 |
| Ornate Plate | `xar` | `items_armor_armor_ancient_armor` | 扩展 | 563-613 | 0 | 2 | 58 | 25 | 170 | 5 | 2 | 76 |
| Mage Plate | `xtp` | `items_armor_armor_light_plate` | 扩展 | 332-368 | 0 | 1 | 55 | 25 | 55 | 4 | 2 | 60 |
| Thorned Armor | `xhh` | `items_armor_armor_spiked_armor` | 扩展 | 462-506 | 0 | 0 | 57 | 25 | 60 | 3 | 2 | — |
| Drow Adamantite Chain | `xlv` | `items_armor_armor_elven_chain` | 扩展 | 524-572 | 0 | 1 | 58 | 25 | 100 | 2 | 2 | 69 |
| Padded Armor | `yui` | `items_armor_armor_quilted_armor` | 精英 | 573-584 | 0 | 0 | 57 | 49 | 80 | 4 | 2 | 58 |
| Viper Skin | `yea` | `items_armor_armor_leather_armor` | 精英 | 585-592 | 0 | 0 | 58 | 50 | 90 | 4 | 2 | 59 |
| Demon Carapace | `yla` | `items_armor_armor_hard_leather_armor` | 精英 | 593-601 | 0 | 0 | 59 | 51 | 100 | 4 | 2 | 60 |
| Gemstoned Armor | `ytu` | `items_armor_armor_studded_leather` | 精英 | 602-611 | 0 | 0 | 61 | 53 | 80 | 4 | 2 | 58 |
| Heavy Mail | `yng` | `items_armor_armor_ring_mail` | 精英 | 612-622 | 0 | 2 | 63 | 54 | 95 | 5 | 2 | 60 |

#### Armor（69 件）（表5）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dragon Scale | `ycl` | `items_armor_armor_scale_mail` | 精英 | 623-634 | 0 | 3 | 64 | 55 | 110 | 6 | 2 | 62 |
| Chain Shirt | `yhn` | `items_armor_armor_chain_mail` | 精英 | 635-647 | 0 | 2 | 65 | 47 | 115 | 5 | 2 | 63 |
| Chest Guard | `yrs` | `items_armor_armor_breast_plate` | 精英 | 648-661 | 0 | 1 | 68 | 56 | 85 | 4 | 2 | 60 |
| Demon Fleece | `ypl` | `items_armor_armor_splint_mail` | 精英 | 662-681 | 0 | 2 | 70 | 57 | 125 | 5 | 2 | 65 |
| Plated Cuirass | `ylt` | `items_armor_armor_plate_mail` | 精英 | 693-709 | 0 | 3 | 74 | 59 | 150 | 6 | 2 | 68 |
| Combat Plate | `yld` | `items_armor_armor_field_plate` | 精英 | 710-727 | 0 | 2 | 77 | 61 | 130 | 5 | 2 | 67 |
| Royal Armor | `yth` | `items_armor_armor_gothic_plate` | 精英 | 728-746 | 0 | 2 | 79 | 62 | 160 | 5 | 2 | 70 |
| Ceremonial Armor | `yul` | `items_armor_armor_full_plate_mail` | 精英 | 767-787 | 0 | 3 | 81 | 64 | 175 | 6 | 2 | 73 |
| Archaic Armor | `yar` | `items_armor_armor_victors_silk` | 精英 | 810-832 | 0 | 2 | 83 | 66 | 215 | 5 | 2 | 78 |
| Archmage Plate | `ytp` | `items_armor_armor_light_plate` | 精英 | 682-692 | 0 | 1 | 80 | 63 | 110 | 4 | 2 | 64 |

#### Armor（69 件）（表6）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Spiked Armor | `yhh` | `items_armor_armor_spiked_armor` | 精英 | 747-766 | 0 | 0 | 82 | 58 | 100 | 4 | 2 | — |
| Sylvan Chain | `ylv` | `items_armor_armor_elven_chain` | 精英 | 788-809 | 0 | 1 | 83 | 66 | 150 | 3 | 2 | 71 |
| Dusk Shroud | `uui` | `items_armor_armor_quilted_armor` | 精英 | 573-584 | 0 | 0 | 57 | 49 | 80 | 4 | 2 | 58 |
| Wyrmhide | `uea` | `items_armor_armor_leather_armor` | 精英 | 585-592 | 0 | 0 | 58 | 50 | 90 | 4 | 2 | 59 |
| Scarab Husk | `ula` | `items_armor_armor_hard_leather_armor` | 精英 | 593-601 | 0 | 0 | 59 | 51 | 100 | 4 | 2 | 60 |
| Wire Fleece | `utu` | `items_armor_armor_studded_leather` | 精英 | 602-611 | 0 | 0 | 61 | 53 | 80 | 4 | 2 | 58 |
| Diamond Mail | `ung` | `items_armor_armor_ring_mail` | 精英 | 612-622 | 0 | 2 | 63 | 54 | 95 | 5 | 2 | 60 |
| Loricated Mail | `ucl` | `items_armor_armor_scale_mail` | 精英 | 623-634 | 0 | 3 | 64 | 55 | 110 | 6 | 2 | 62 |
| Boneweave | `uhn` | `items_armor_armor_chain_mail` | 精英 | 635-647 | 0 | 2 | 65 | 47 | 115 | 5 | 2 | 63 |
| Great Hauberk | `urs` | `items_armor_armor_breast_plate` | 精英 | 648-661 | 0 | 1 | 68 | 56 | 85 | 4 | 2 | 60 |

#### Armor（69 件）（表7）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Balrog Skin | `upl` | `items_armor_armor_splint_mail` | 精英 | 662-681 | 0 | 2 | 70 | 57 | 125 | 5 | 2 | 65 |
| Hellforge Plate | `ult` | `items_armor_armor_plate_mail` | 精英 | 693-709 | 0 | 3 | 74 | 59 | 150 | 6 | 2 | 68 |
| Kraken Shell | `uld` | `items_armor_armor_field_plate` | 精英 | 710-727 | 0 | 2 | 77 | 61 | 130 | 5 | 2 | 67 |
| Lacquered Plate | `uth` | `items_armor_armor_gothic_plate` | 精英 | 728-746 | 0 | 2 | 79 | 62 | 160 | 5 | 2 | 70 |
| Shadow Plate | `uul` | `items_armor_armor_full_plate_mail` | 精英 | 767-787 | 0 | 3 | 81 | 64 | 175 | 6 | 2 | 73 |
| Sacred Armor | `uar` | `items_armor_armor_ancient_armor` | 精英 | 810-832 | 0 | 2 | 83 | 66 | 215 | 5 | 2 | 78 |
| Archon Plate | `utp` | `items_armor_armor_light_plate` | 精英 | 682-692 | 0 | 1 | 80 | 63 | 110 | 4 | 2 | 64 |
| Mythical Gemstoned Armor | `m06` | `items_armor_armor_studded_leather` | 神话 | 662-672 | 0 | 0 | 96 | 56 | 70 | 6 | 2 | 59 |
| Mythical Light Plate | `m60` | `items_armor_armor_light_plate` | 神话 | 750-761 | 0 | 1 | 96 | 66 | 121 | 6 | 2 | 67 |

> **自动词缀（Automod）**：Attacker Takes Damage of (4 to 12) / Attacker Takes Damage of (16 to 24) / Attacker Takes Damage of (28 to 36) / Attacker Takes Damage of (40 to 80) / Tinkering Points: (25 to 35) ／ Tinkering Points: (25 to 35)

### Shield（39 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Buckler | `buc` | `items_armor_shield_buckler` | 普通 | 6-9 | 0 | 0 | 1 | 0 | 15 | 2 | 2 | 44 |
| Small Shield | `sml` | `items_armor_shield_small_shield` | 普通 | 12-18 | 1 | 0 | 5 | 0 | 22 | 2 | 2 | 46 |
| Large Shield | `lrg` | `items_armor_shield_large_shield` | 普通 | 18-27 | 2 | 5 | 11 | 0 | 25 | 3 | 2 | 48 |
| Kite Shield | `kit` | `items_armor_shield_kite_shield` | 普通 | 30-45 | 1 | 5 | 15 | 0 | 47 | 4 | 2 | 53 |
| Tower Shield | `tow` | `items_armor_shield_tower_shield` | 普通 | 42-63 | 2 | 2 | 22 | 0 | 75 | 4 | 2 | 60 |
| Gothic Shield | `gts` | `items_armor_shield_gothic_shield` | 普通 | 54-81 | 1 | 1 | 28 | 0 | 60 | 4 | 2 | 60 |
| Bone Shield | `bsh` | `items_armor_shield_bone_shield` | 普通 | 36-54 | 2 | 0 | 19 | 0 | 25 | 2 | 2 | 51 |
| Spiked Shield | `spk` | `items_armor_shield_spiked_shield` | 普通 | 22-37 | 1 | 0 | 11 | 0 | 30 | 2 | 2 | 50 |
| Fortress Shield | `fts` | `items_armor_shield_fortress_shield` | 普通 | 48-72 | 2 | 1 | 31 | 0 | 80 | 4 | 2 | 61 |
| Large Shield | `2rg` | `items_armor_shield_large_shield` | 普通 | 18-27 | 2 | 1 | 11 | 0 | 25 | 3 | 2 | 48 |

#### Shield（39 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kite Shield | `2it` | `items_armor_shield_kite_shield` | 普通 | 30-45 | 1 | 1 | 15 | 0 | 47 | 4 | 2 | 53 |
| Spiked Shield | `sp2` | `items_armor_shield_spiked_shield` | 普通 | 22-37 | 2 | 0 | 11 | 0 | 30 | 2 | 2 | 50 |
| Defender | `xuc` | `items_armor_shield_buckler` | 扩展 | 60-75 | 1 | 0 | 29 | 22 | 38 | 3 | 2 | 68 |
| Round Shield | `xml` | `items_armor_shield_small_shield` | 扩展 | 75-93 | 2 | 0 | 32 | 25 | 53 | 3 | 2 | 72 |
| Scutum | `xrg` | `items_armor_shield_large_shield` | 扩展 | 90-111 | 2 | 1 | 37 | 25 | 71 | 4 | 2 | 76 |
| Dragon Shield | `xit` | `items_armor_shield_kite_shield` | 扩展 | 120-147 | 2 | 1 | 41 | 25 | 91 | 4 | 2 | 83 |
| Pavise | `xow` | `items_armor_shield_tower_shield` | 扩展 | 150-183 | 2 | 2 | 47 | 25 | 133 | 4 | 2 | 92 |
| Ancient Shield | `xts` | `items_armor_shield_gothic_shield` | 扩展 | 165-204 | 2 | 5 | 53 | 25 | 110 | 4 | 2 | 91 |
| Grim Shield | `xsh` | `items_armor_shield_bone_shield` | 扩展 | 135-165 | 2 | 0 | 44 | 25 | 58 | 2 | 2 | 79 |
| Barbed Shield | `xpk` | `items_armor_shield_spiked_shield` | 扩展 | 105-129 | 1 | 0 | 36 | 25 | 65 | 3 | 2 | 77 |

#### Shield（39 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Reflection Shield | `xft` | `items_armor_shield_fortress_shield` | 扩展 | 37-75 | 3 | 1 | 56 | 25 | 50 | 4 | 2 | 68 |
| Ancient Shield | `4ts` | `items_armor_shield_gothic_shield` | 扩展 | 165-204 | 2 | 1 | 53 | 25 | 110 | 4 | 2 | 91 |
| Petrified Buckler | `yuc` | `items_armor_shield_buckler` | 精英 | 120-147 | 2 | 0 | 57 | 43 | 80 | 4 | 2 | 88 |
| Desert Shield | `yml` | `items_armor_shield_small_shield` | 精英 | 135-165 | 3 | 0 | 59 | 45 | 110 | 4 | 2 | 97 |
| Giant Buckler | `yrg` | `items_armor_shield_large_shield` | 精英 | 145-176 | 2 | 1 | 63 | 48 | 90 | 4 | 2 | 94 |
| Military Shield | `yit` | `items_armor_shield_kite_shield` | 精英 | 168-204 | 3 | 1 | 67 | 54 | 115 | 4 | 2 | 103 |
| Royal Guard | `yow` | `items_armor_shield_tower_shield` | 精英 | 182-221 | 3 | 2 | 72 | 59 | 170 | 4 | 2 | 118 |
| Body Shield | `yts` | `items_armor_shield_gothic_shield` | 精英 | 208-252 | 2 | 1 | 78 | 63 | 140 | 4 | 2 | 116 |
| Demon Shield | `ysh` | `items_armor_shield_bone_shield` | 精英 | 182-221 | 4 | 0 | 69 | 57 | 120 | 3 | 2 | 107 |
| Thorned Shield | `ypk` | `items_armor_shield_spiked_shield` | 精英 | 154-187 | 4 | 0 | 61 | 51 | 85 | 4 | 2 | 94 |

#### Shield（39 件）（表4）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ceremonial Shield | `yft` | `items_armor_shield_fortress_shield` | 精英 | 195-236 | 4 | 1 | 81 | 65 | 100 | 4 | 2 | 104 |
| Heater | `uuc` | `items_armor_shield_buckler` | 精英 | 120-147 | 2 | 0 | 57 | 43 | 80 | 4 | 2 | 88 |
| Luna | `uml` | `items_armor_shield_small_shield` | 精英 | 135-165 | 3 | 0 | 59 | 45 | 110 | 4 | 2 | 97 |
| Hyperion | `urg` | `items_armor_shield_large_shield` | 精英 | 145-176 | 2 | 1 | 63 | 48 | 90 | 4 | 2 | 94 |
| Monarch | `uit` | `items_armor_shield_kite_shield` | 精英 | 168-204 | 3 | 1 | 67 | 54 | 115 | 4 | 2 | 103 |
| Aegis | `uow` | `items_armor_shield_tower_shield` | 精英 | 182-221 | 3 | 2 | 72 | 59 | 170 | 4 | 2 | 118 |
| Ward | `uts` | `items_armor_shield_gothic_shield` | 精英 | 208-252 | 2 | 1 | 78 | 63 | 140 | 4 | 2 | 116 |
| Troll Nest | `ush` | `items_armor_shield_bone_shield` | 精英 | 182-221 | 3 | 0 | 69 | 57 | 120 | 3 | 2 | 107 |
| Blade Barrier | `upk` | `items_armor_shield_spiked_shield` | 精英 | 154-187 | 2 | 0 | 61 | 51 | 85 | 4 | 2 | 94 |

> **自动词缀（Automod）**：Attacker Takes Damage of (4 to 12) / Attacker Takes Damage of (16 to 24) / Attacker Takes Damage of (28 to 36) / Attacker Takes Damage of (40 to 80) / Tinkering Points: (25 to 35) ／ Tinkering Points: (25 to 35)

### Helm（37 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cap | `cap` | `items_armor_helmet_cap_hat` | 普通 | 6-12 | 0 | 0 | 1 | 0 | 15 | 2 | 1 | 40 |
| Skull Cap | `skp` | `items_armor_helmet_skull_cap` | 普通 | 12-18 | 0 | 0 | 5 | 0 | 15 | 2 | 1 | 40 |
| Helm | `hlm` | `items_armor_helmet_helm` | 普通 | 18-27 | 0 | 0 | 11 | 0 | 26 | 2 | 1 | 43 |
| Full Helm | `fhl` | `items_armor_helmet_full_helm` | 普通 | 30-42 | 0 | 0 | 15 | 0 | 41 | 2 | 1 | 47 |
| Great Helm | `ghm` | `items_armor_helmet_great_helm` | 普通 | 48-69 | 0 | 5 | 23 | 0 | 50 | 3 | 1 | 52 |
| Crown | `crn` | `items_armor_helmet_crown` | 普通 | 54-78 | 0 | 5 | 27 | 0 | 55 | 3 | 1 | 53 |
| Mask | `msk` | `items_armor_helmet_mask` | 普通 | 36-51 | 0 | 0 | 19 | 0 | 23 | 3 | 1 | 45 |
| Bone Helm | `bhm` | `items_armor_helmet_bone_helm` | 普通 | 42-60 | 0 | 0 | 22 | 0 | 25 | 2 | 1 | 47 |
| Dwarven Circlet | `dwc` | `items_armor_helmet_crown_of_thieves` | 普通 | 40-58 | 0 | 0 | 33 | 0 | 48 | 2 | 1 | 50 |
| War Hat | `xap` | `items_armor_helmet_cap_hat` | 扩展 | 52-67 | 0 | 0 | 29 | 22 | 20 | 3 | 1 | 46 |

#### Helm（37 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sallet | `xkp` | `items_armor_helmet_skull_cap` | 扩展 | 60-78 | 0 | 0 | 32 | 25 | 43 | 3 | 1 | 49 |
| Casque | `xlm` | `items_armor_helmet_helm` | 扩展 | 67-88 | 0 | 0 | 37 | 25 | 59 | 3 | 1 | 52 |
| Basinet | `xhl` | `items_armor_helmet_full_helm` | 扩展 | 82-106 | 0 | 0 | 40 | 25 | 82 | 3 | 1 | 56 |
| Winged Helm | `xhm` | `items_armor_helmet_great_helm` | 扩展 | 105-138 | 0 | 5 | 48 | 25 | 92 | 4 | 1 | 60 |
| Grand Crown | `xrn` | `items_armor_helmet_crown` | 扩展 | 112-148 | 0 | 5 | 52 | 25 | 103 | 4 | 1 | 62 |
| Death Mask | `xsk` | `items_armor_helmet_mask` | 扩展 | 90-117 | 0 | 0 | 44 | 25 | 55 | 4 | 1 | 54 |
| Grim Helm | `xh9` | `items_armor_helmet_bone_helm` | 扩展 | 97-127 | 0 | 0 | 47 | 25 | 58 | 3 | 1 | 55 |
| Dwarven Faceguard | `xdw` | `items_armor_helmet_crown_of_thieves` | 扩展 | 96-127 | 0 | 0 | 58 | 25 | 100 | 3 | 1 | 60 |
| Winged Helm | `4hm` | `items_armor_helmet_great_helm` | 扩展 | 105-138 | 0 | 1 | 48 | 25 | 92 | 4 | 1 | 60 |
| Grand Crown | `4rn` | `items_armor_helmet_crown` | 扩展 | 112-148 | 0 | 1 | 52 | 25 | 103 | 4 | 1 | 62 |

#### Helm（37 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hood | `yap` | `items_armor_helmet_cap_hat` | 精英 | 130-166 | 0 | 0 | 57 | 43 | 40 | 4 | 1 | 51 |
| Fedora | `ykp` | `items_armor_helmet_skull_cap` | 精英 | 150-190 | 0 | 0 | 59 | 47 | 90 | 4 | 1 | 57 |
| Guardian Helm | `ylm` | `items_armor_helmet_helm` | 精英 | 170-214 | 0 | 0 | 63 | 51 | 105 | 4 | 1 | 59 |
| Gladiator Helm | `yhl` | `items_armor_helmet_full_helm` | 精英 | 189-232 | 0 | 0 | 65 | 52 | 120 | 4 | 1 | 62 |
| Tusk Helm | `yhm` | `items_armor_helmet_great_helm` | 精英 | 209-255 | 0 | 1 | 73 | 59 | 135 | 4 | 1 | 64 |
| Royal Crown | `yrn` | `items_armor_helmet_crown` | 精英 | 217-265 | 0 | 1 | 77 | 66 | 130 | 4 | 1 | 65 |
| Devil Mask | `ysk` | `items_armor_helmet_mask` | 精英 | 195-239 | 0 | 0 | 69 | 55 | 110 | 4 | 1 | 61 |
| Demon Skull | `yh9` | `items_armor_helmet_bone_helm` | 精英 | 200-244 | 0 | 0 | 72 | 63 | 120 | 3 | 1 | 63 |
| Dwarven Faceplate | `ydw` | `items_armor_helmet_crown_of_thieves` | 精英 | 155-189 | 0 | 0 | 83 | 60 | 128 | 4 | 1 | 60 |
| Shako | `uap` | `items_armor_helmet_cap_hat` | 精英 | 130-166 | 0 | 0 | 57 | 43 | 40 | 4 | 1 | 51 |

#### Helm（37 件）（表4）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hydraskull | `ukp` | `items_armor_helmet_skull_cap` | 精英 | 150-190 | 0 | 0 | 59 | 47 | 90 | 4 | 1 | 57 |
| Armet | `ulm` | `items_armor_helmet_helm` | 精英 | 170-214 | 0 | 0 | 63 | 51 | 120 | 4 | 1 | 61 |
| Giant Conch | `uhl` | `items_armor_helmet_full_helm` | 精英 | 189-232 | 0 | 0 | 65 | 52 | 105 | 4 | 1 | 60 |
| Spired Helm | `uhm` | `items_armor_helmet_great_helm` | 精英 | 209-255 | 0 | 1 | 73 | 59 | 135 | 4 | 1 | 64 |
| Corona | `urn` | `items_armor_helmet_crown` | 精英 | 217-265 | 0 | 1 | 77 | 66 | 130 | 4 | 1 | 65 |
| Demonhead | `usk` | `items_armor_helmet_mask` | 精英 | 195-239 | 0 | 0 | 69 | 55 | 110 | 4 | 1 | 61 |
| Bone Visage | `uh9` | `items_armor_helmet_bone_helm` | 精英 | 200-244 | 0 | 0 | 72 | 63 | 120 | 3 | 1 | 63 |

> **自动词缀（Automod）**：+(1 to 5)% Extra Gold from Monsters / +(6 to 10)% Extra Gold from Monsters / +(11 to 20)% Extra Gold from Monsters / +(21 to 30)% Extra Gold from Monsters / +(31 to 40)% Extra Gold from Monsters / +(41 to 50)% Extra Gold from Monsters / Tinkering Points: (25 to 35) ／ Tinkering Points: (25 to 35)

### Boots（28 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Boots | `lbt` | `items_armor_boot_leather_boots` | 普通 | 4-8 | 0 | 0 | 3 | 0 | 15 | 2 | 1 | 34 |
| Heavy Boots | `vbt` | `items_armor_boot_heavy_boots` | 普通 | 8-16 | 0 | 0 | 7 | 0 | 18 | 2 | 1 | 36 |
| Chain Boots | `mbt` | `items_armor_boot_chain_boots` | 普通 | 12-24 | 0 | 0 | 12 | 0 | 30 | 2 | 1 | 40 |
| Light Plated Boots | `tbt` | `items_armor_boot_light_plate_boots` | 普通 | 16-32 | 0 | 0 | 20 | 0 | 50 | 2 | 1 | 44 |
| Greaves | `hbt` | `items_armor_boot_plate_boots` | 普通 | 20-40 | 0 | 0 | 26 | 0 | 70 | 2 | 1 | 48 |
| Crystal Boots | `dbt` | `items_armor_boot_crystal_boots` | 普通 | 24-48 | 0 | 1 | 30 | 0 | 50 | 2 | 1 | 47 |
| Boots | `2lb` | `items_armor_boot_leather_boots` | 普通 | 4-8 | 0 | 0 | 3 | 0 | 15 | 2 | 1 | 34 |
| Heavy Boots | `2vb` | `items_armor_boot_heavy_boots` | 普通 | 8-16 | 0 | 0 | 7 | 0 | 18 | 2 | 1 | 36 |
| Chain Boots | `2mb` | `items_armor_boot_chain_boots` | 普通 | 12-24 | 0 | 0 | 12 | 0 | 30 | 2 | 1 | 40 |
| Light Plated Boots | `2tb` | `items_armor_boot_light_plate_boots` | 普通 | 16-32 | 0 | 0 | 20 | 0 | 50 | 2 | 1 | 44 |

#### Boots（28 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Greaves | `2hb` | `items_armor_boot_plate_boots` | 普通 | 20-40 | 0 | 0 | 26 | 0 | 70 | 2 | 1 | 48 |
| Demonhide Boots | `xlb` | `items_armor_boot_leather_boots` | 扩展 | 65-85 | 0 | 0 | 31 | 24 | 20 | 2 | 1 | 34 |
| Sharkskin Boots | `xvb` | `items_armor_boot_heavy_boots` | 扩展 | 76-100 | 0 | 0 | 34 | 25 | 47 | 2 | 1 | 38 |
| Mesh Boots | `xmb` | `items_armor_boot_chain_boots` | 扩展 | 87-115 | 0 | 0 | 38 | 25 | 65 | 2 | 1 | 41 |
| Battle Boots | `xtb` | `items_armor_boot_light_plate_boots` | 扩展 | 98-130 | 0 | 0 | 45 | 25 | 95 | 2 | 1 | 45 |
| War Boots | `xhb` | `items_armor_boot_plate_boots` | 扩展 | 109-145 | 0 | 0 | 51 | 25 | 125 | 2 | 1 | 48 |
| Dimensional Boots | `xbt` | `items_armor_boot_crystal_boots` | 扩展 | 120-160 | 0 | 1 | 55 | 25 | 110 | 2 | 1 | 48 |
| Rogue Boots | `ylb` | `items_armor_boot_leather_boots` | 精英 | 138-174 | 0 | 0 | 59 | 45 | 40 | 2 | 1 | 35 |
| Viper Boots | `yvb` | `items_armor_boot_heavy_boots` | 精英 | 150-190 | 0 | 0 | 61 | 49 | 95 | 2 | 1 | 42 |
| Sepulcher Boots | `ymb` | `items_armor_boot_chain_boots` | 精英 | 162-206 | 0 | 0 | 64 | 54 | 85 | 2 | 1 | 42 |

#### Boots（28 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gladiator Boots | `ytb` | `items_armor_boot_light_plate_boots` | 精英 | 174-222 | 0 | 0 | 70 | 58 | 120 | 2 | 1 | 46 |
| Titan Boots | `yhb` | `items_armor_boot_plate_boots` | 精英 | 186-238 | 0 | 0 | 76 | 61 | 160 | 2 | 1 | 50 |
| Phase Boots | `ybt` | `items_armor_boot_crystal_boots` | 精英 | 198-254 | 0 | 1 | 80 | 65 | 140 | 2 | 1 | — |
| Wyrmhide Boots | `ulb` | `items_armor_boot_leather_boots` | 精英 | 138-174 | 0 | 0 | 59 | 45 | 40 | 2 | 1 | 35 |
| Scarabshell Boots | `uvb` | `items_armor_boot_heavy_boots` | 精英 | 150-190 | 0 | 0 | 61 | 49 | 95 | 2 | 1 | 42 |
| Boneweave Boots | `umb` | `items_armor_boot_chain_boots` | 精英 | 162-206 | 0 | 0 | 64 | 54 | 85 | 2 | 1 | 42 |
| Mirrored Boots | `utb` | `items_armor_boot_light_plate_boots` | 精英 | 174-222 | 0 | 0 | 70 | 58 | 120 | 2 | 1 | 46 |
| Myrmidon Greaves | `uhb` | `items_armor_boot_plate_boots` | 精英 | 186-238 | 0 | 0 | 76 | 61 | 160 | 2 | 1 | 50 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Belt（24 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sash | `lbl` | `items_armor_belt_sash_l` | 普通 | 6-10 | 0 | 0 | 3 | 0 | 15 | 2 | 2 | 26 |
| Light Belt | `vbl` | `items_armor_belt_light_belt` | 普通 | 12-20 | 0 | 0 | 7 | 0 | 15 | 2 | 2 | 28 |
| Belt | `mbl` | `items_armor_belt_belt_m` | 普通 | 18-30 | 0 | 0 | 12 | 0 | 25 | 2 | 2 | 29 |
| Heavy Belt | `tbl` | `items_armor_belt_heavy_belt` | 普通 | 24-40 | 0 | 0 | 20 | 0 | 45 | 2 | 2 | 32 |
| Plated Belt | `hbl` | `items_armor_belt_girdle_h` | 普通 | 30-50 | 0 | 0 | 26 | 0 | 60 | 2 | 2 | 35 |
| Muscle Wrap | `msb` | `items_armor_belt_muscle_wrap` | 普通 | 36-60 | 0 | 1 | 30 | 0 | 80 | 2 | 2 | 37 |
| Demonhide Sash | `zlb` | `items_armor_belt_sash_l` | 扩展 | 75-95 | 0 | 0 | 31 | 24 | 20 | 2 | 2 | 35 |
| Sharkskin Belt | `zvb` | `items_armor_belt_light_belt` | 扩展 | 84-108 | 0 | 0 | 34 | 25 | 20 | 2 | 2 | 36 |
| Mesh Belt | `zmb` | `items_armor_belt_belt_m` | 扩展 | 93-121 | 0 | 0 | 38 | 25 | 58 | 2 | 2 | 41 |
| Battle Belt | `ztb` | `items_armor_belt_heavy_belt` | 扩展 | 102-134 | 0 | 0 | 45 | 25 | 88 | 2 | 2 | 46 |

#### Belt（24 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| War Belt | `zhb` | `items_armor_belt_girdle_h` | 扩展 | 111-147 | 0 | 0 | 51 | 25 | 110 | 2 | 2 | 49 |
| Giant Wrap | `xms` | `items_armor_belt_muscle_wrap` | 扩展 | 120-160 | 0 | 1 | 55 | 25 | 100 | 2 | 2 | 49 |
| Hemp Band | `alb` | `items_armor_belt_sash_l` | 精英 | 160-196 | 0 | 0 | 59 | 46 | 40 | 2 | 2 | 35 |
| Rogue Belt | `avb` | `items_armor_belt_light_belt` | 精英 | 170-210 | 0 | 0 | 61 | 51 | 40 | 2 | 2 | 36 |
| Merchant Belt | `bmb` | `items_armor_belt_belt_m` | 精英 | 170-214 | 0 | 0 | 64 | 56 | 120 | 2 | 2 | 46 |
| Military Belt | `atb` | `items_armor_belt_heavy_belt` | 精英 | 180-228 | 0 | 0 | 70 | 59 | 110 | 2 | 2 | 46 |
| Titan Belt | `ahb` | `items_armor_belt_girdle_h` | 精英 | 190-242 | 0 | 0 | 76 | 62 | 140 | 2 | 2 | 50 |
| Herculean Wrap | `yms` | `items_armor_belt_muscle_wrap` | 精英 | 200-256 | 0 | 1 | 80 | 62 | 125 | 2 | 2 | 50 |
| Spiderweb Sash | `ulc` | `items_armor_belt_sash_l` | 精英 | 160-196 | 0 | 0 | 59 | 46 | 40 | 2 | 2 | 35 |
| Vampirefang Belt | `uvc` | `items_armor_belt_light_belt` | 精英 | 170-210 | 0 | 0 | 61 | 51 | 40 | 2 | 2 | 36 |

#### Belt（24 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mithril Coil | `umc` | `items_armor_belt_belt_m` | 精英 | 170-214 | 0 | 0 | 64 | 56 | 120 | 2 | 2 | 46 |
| Troll Belt | `utc` | `items_armor_belt_heavy_belt` | 精英 | 180-228 | 0 | 0 | 70 | 59 | 110 | 2 | 2 | 46 |
| Colossus Girdle | `uhc` | `items_armor_belt_girdle_h` | 精英 | 190-242 | 0 | 0 | 76 | 62 | 140 | 2 | 2 | 50 |
| Mythical Hemp Band | `m10` | `items_armor_belt_sash_l` | 神话 | 176-215 | 0 | 0 | 96 | 49 | 40 | 2 | 2 | 37 |

> **自动词缀（Automod）**：+(1 to 3) to Strength / +(4 to 6) to Strength / +(7 to 9) to Strength / +(10 to 15) to Strength / Tinkering Points: (25 to 35) ／ Tinkering Points: (25 to 35)

### Gloves（23 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Leather Gloves | `lgl` | `items_armor_glove_gloves_l` | 普通 | 6-10 | 0 | 0 | 3 | 0 | 15 | 2 | 0 | 33 |
| Heavy Gloves | `vgl` | `items_armor_glove_heavy_gloves` | 普通 | 12-20 | 0 | 0 | 7 | 0 | 15 | 2 | 0 | 34 |
| Chain Gloves | `mgl` | `items_armor_glove_bracers_m` | 普通 | 18-30 | 0 | 0 | 12 | 0 | 25 | 2 | 0 | 37 |
| Light Gauntlets | `tgl` | `items_armor_glove_light_gauntlets` | 普通 | 24-40 | 0 | 0 | 20 | 0 | 45 | 2 | 0 | 41 |
| Gauntlets | `hgl` | `items_armor_glove_gaunlets_h` | 普通 | 30-50 | 0 | 0 | 26 | 0 | 60 | 2 | 0 | 44 |
| Iron Guards | `irg` | `items_armor_glove_iron_guards` | 普通 | 36-60 | 0 | 1 | 30 | 0 | 70 | 2 | 0 | 46 |
| Demonhide Gloves | `xlg` | `items_armor_glove_gloves_l` | 扩展 | 67-87 | 0 | 0 | 31 | 21 | 20 | 2 | 0 | 34 |
| Sharkskin Gloves | `xvg` | `items_armor_glove_heavy_gloves` | 扩展 | 76-100 | 0 | 0 | 34 | 25 | 20 | 2 | 0 | 35 |
| Heavy Bracers | `xmg` | `items_armor_glove_bracers_m` | 扩展 | 85-113 | 0 | 0 | 38 | 25 | 58 | 2 | 0 | 39 |
| Battle Gauntlets | `xtg` | `items_armor_glove_light_gauntlets` | 扩展 | 94-126 | 0 | 0 | 45 | 25 | 88 | 2 | 0 | 43 |

#### Gloves（23 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| War Gauntlets | `xhg` | `items_armor_glove_gaunlets_h` | 扩展 | 103-139 | 0 | 0 | 51 | 25 | 110 | 2 | 0 | 46 |
| Military Guards | `xig` | `items_armor_glove_iron_guards` | 扩展 | 112-152 | 0 | 1 | 55 | 25 | 125 | 2 | 0 | 48 |
| Spellcaster Gloves | `ylg` | `items_armor_glove_gloves_l` | 精英 | 130-166 | 0 | 0 | 59 | 42 | 40 | 2 | 0 | 35 |
| Viper Hands | `yvg` | `items_armor_glove_heavy_gloves` | 精英 | 140-180 | 0 | 0 | 61 | 47 | 40 | 2 | 0 | 36 |
| Sepulcher Gloves | `ymg` | `items_armor_glove_bracers_m` | 精英 | 150-194 | 0 | 0 | 64 | 51 | 120 | 2 | 0 | 44 |
| Gladiator Gauntlets | `ytg` | `items_armor_glove_light_gauntlets` | 精英 | 160-208 | 0 | 0 | 70 | 56 | 110 | 2 | 0 | 44 |
| Titan Gauntlets | `yhg` | `items_armor_glove_gaunlets_h` | 精英 | 170-222 | 0 | 0 | 76 | 60 | 140 | 2 | 0 | 48 |
| Royal Guards | `yig` | `items_armor_glove_iron_guards` | 精英 | 180-236 | 0 | 1 | 80 | 64 | 160 | 2 | 0 | 50 |
| Bramble Mitts | `ulg` | `items_armor_glove_gloves_l` | 精英 | 130-166 | 0 | 0 | 59 | 42 | 40 | 2 | 0 | 35 |
| Vampirebone Gloves | `uvg` | `items_armor_glove_heavy_gloves` | 精英 | 140-180 | 0 | 0 | 61 | 47 | 40 | 2 | 0 | 36 |

#### Gloves（23 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Vambraces | `umg` | `items_armor_glove_bracers_m` | 精英 | 150-194 | 0 | 0 | 64 | 51 | 120 | 2 | 0 | 44 |
| Crusader Gauntlets | `utg` | `items_armor_glove_light_gauntlets` | 精英 | 160-208 | 0 | 0 | 70 | 56 | 110 | 2 | 0 | 44 |
| Ogre Gauntlets | `uhg` | `items_armor_glove_gaunlets_h` | 精英 | 170-222 | 0 | 0 | 76 | 60 | 140 | 2 | 0 | 48 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Voodoo Heads（18 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Preserved Head | `ne1` | `items_armor_voodoo_head_preserved_head` | 普通 | 4-10 | 1 | 0 | 4 | 1 | 12 | 3 | 2 | 44 |
| Unraveller Head | `ne3` | `items_armor_voodoo_head_unraveller_head` | 普通 | 13-28 | 2 | 0 | 16 | 12 | 18 | 3 | 2 | 47 |
| Gargoyle Head | `ne4` | `items_armor_voodoo_head_gargoyle_head` | 普通 | 18-36 | 2 | 0 | 20 | 15 | 20 | 3 | 2 | 48 |
| Demon Head | `ne5` | `items_armor_voodoo_head_demon_head` | 普通 | 22-43 | 2 | 0 | 24 | 18 | 25 | 3 | 2 | 49 |
| Zombie Head | `ne2` | `items_armor_voodoo_head_zombie_head` | 普通 | 9-21 | 1 | 0 | 8 | 6 | 14 | 3 | 2 | 45 |
| Mummified Trophy | `ne6` | `items_armor_voodoo_head_preserved_head` | 扩展 | 67-85 | 1 | 0 | 31 | 24 | 38 | 4 | 2 | 68 |
| Sexton Trophy | `ne8` | `items_armor_voodoo_head_unraveller_head` | 扩展 | 82-112 | 2 | 0 | 41 | 33 | 47 | 4 | 2 | 72 |
| Cantor Trophy | `ne9` | `items_armor_voodoo_head_gargoyle_head` | 扩展 | 90-126 | 2 | 0 | 45 | 36 | 50 | 4 | 2 | 74 |
| Hierophant Trophy | `nea` | `items_armor_voodoo_head_demon_head` | 扩展 | 97-139 | 2 | 0 | 49 | 40 | 58 | 4 | 2 | 76 |
| Fetish Trophy | `ne7` | `items_armor_voodoo_head_zombie_head` | 扩展 | 75-99 | 1 | 0 | 34 | 29 | 41 | 4 | 2 | 70 |

#### Voodoo Heads（18 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Minion Skull | `neb` | `items_armor_voodoo_head_preserved_head` | 精英 | 135-165 | 2 | 0 | 58 | 44 | 77 | 4 | 2 | 89 |
| Overseer Skull | `ned` | `items_armor_voodoo_head_unraveller_head` | 精英 | 165-207 | 3 | 0 | 66 | 49 | 91 | 4 | 2 | 98 |
| Succubus Skull | `nee` | `items_armor_voodoo_head_gargoyle_head` | 精英 | 180-228 | 3 | 0 | 70 | 60 | 95 | 4 | 2 | 102 |
| Bloodlord Skull | `nef` | `items_armor_voodoo_head_demon_head` | 精英 | 195-249 | 3 | 0 | 74 | 65 | 106 | 4 | 2 | 107 |
| Hellspawn Skull | `neg` | `items_armor_voodoo_head_zombie_head` | 精英 | 150-186 | 2 | 0 | 60 | 50 | 82 | 4 | 2 | 93 |
| Hierophant Trophy | `qna` | `items_armor_voodoo_head_gargoyle_head` | 扩展 | 97-139 | 2 | 0 | 49 | 40 | 58 | 3 | 2 | 76 |
| Succubus Skull | `qne` | `items_armor_voodoo_head_demon_head` | 精英 | 180-228 | 2 | 0 | 70 | 60 | 95 | 4 | 2 | 102 |
| Bloodlord Skull | `qnf` | `items_armor_voodoo_head_demon_head` | 精英 | 195-249 | 2 | 0 | 74 | 65 | 106 | 4 | 2 | 107 |

> **自动词缀（Automod）**：Adds 8 Poison Damage to Attacks over 2 Seconds +(1 to 3)% to Poison Spell Damage / Adds 15 Poison Damage to Attacks over 2 Seconds +(2 to 5)% to Poison Spell Damage / Adds 30 Poison Damage to Attacks over 2 Seconds +(4 to 8)% to Poison Spell Damage / Adds 60 Poison Damage to Attacks over 2 Seconds +(6 to 11)% to Poison Spell Damage / Adds 90 Poison Damage to Attacks over 2 Seconds +(10 to 13)% to Poison Spell Damage / Adds 120 Poison Damage to Attacks over 2 Seconds +(11 to 14)% to Poison Spell Damage / Tinkering Points: (25 to 35)

### Pelt（16 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Antlers | `dr3` | `items_armor_pelt_antlers` | 普通 | 24-39 | 0 | 0 | 16 | 12 | 24 | 3 | 1 | 44 |
| Falcon Mask | `dr4` | `items_armor_pelt_falcon_mask` | 普通 | 30-48 | 0 | 0 | 20 | 15 | 28 | 3 | 1 | 46 |
| Spirit Mask | `dr5` | `items_armor_pelt_spirit_mask` | 普通 | 36-57 | 0 | 0 | 24 | 18 | 30 | 3 | 1 | 47 |
| Wolf Head | `dr1` | `items_armor_pelt_wolf_head` | 普通 | 12-18 | 0 | 0 | 4 | 3 | 16 | 3 | 1 | 41 |
| Hawk Helm | `dr2` | `items_armor_pelt_hawk_helm` | 普通 | 18-30 | 0 | 0 | 8 | 6 | 20 | 3 | 1 | 42 |
| Hunter's Guise | `dr8` | `items_armor_pelt_antlers` | 扩展 | 90-120 | 0 | 0 | 41 | 29 | 56 | 4 | 1 | 54 |
| Sacred Feathers | `dr9` | `items_armor_pelt_falcon_mask` | 扩展 | 97-133 | 0 | 0 | 45 | 32 | 62 | 4 | 1 | 56 |
| Totemic Mask | `dra` | `items_armor_pelt_spirit_mask` | 扩展 | 105-147 | 0 | 0 | 49 | 41 | 65 | 4 | 1 | 57 |
| Alpha Helm | `dr6` | `items_armor_pelt_wolf_head` | 扩展 | 75-93 | 0 | 0 | 31 | 26 | 44 | 4 | 1 | 51 |
| Griffon Headdress | `dr7` | `items_armor_pelt_hawk_helm` | 扩展 | 82-106 | 0 | 0 | 34 | 30 | 50 | 4 | 1 | 52 |

#### Pelt（16 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Earth Spirit | `drd` | `items_armor_pelt_antlers` | 精英 | 180-222 | 0 | 0 | 66 | 57 | 104 | 4 | 1 | 60 |
| Sky Spirit | `dre` | `items_armor_pelt_falcon_mask` | 精英 | 195-243 | 0 | 0 | 70 | 62 | 113 | 4 | 1 | 62 |
| Dream Spirit | `drf` | `items_armor_pelt_spirit_mask` | 精英 | 210-264 | 0 | 0 | 74 | 66 | 118 | 4 | 1 | 63 |
| Blood Spirit | `drb` | `items_armor_pelt_wolf_head` | 精英 | 150-180 | 0 | 0 | 58 | 46 | 86 | 4 | 1 | 56 |
| Sun Spirit | `drc` | `items_armor_pelt_hawk_helm` | 精英 | 165-201 | 0 | 0 | 60 | 51 | 95 | 4 | 1 | 58 |
| Mythical Dream Spirit | `m15` | `items_armor_pelt_spirit_mask` | 神话 | 231-290 | 0 | 0 | 96 | 69 | 100 | 4 | 1 | 63 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Auric Shields（15 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Targe | `pa1` | `items_armor_shield_targe` | 普通 | 6-12 | 1 | 0 | 4 | 1 | 16 | 4 | 2 | 45 |
| Heraldic Shield | `pa3` | `items_armor_shield_heraldic_shield` | 普通 | 27-42 | 2 | 5 | 16 | 12 | 40 | 4 | 2 | 52 |
| Aerin Shield | `pa4` | `items_armor_shield_aerin_shield` | 普通 | 43-61 | 2 | 5 | 20 | 15 | 50 | 4 | 2 | 56 |
| Crown Shield | `pa5` | `items_armor_shield_crown_shield` | 普通 | 63-84 | 3 | 0 | 24 | 18 | 65 | 4 | 2 | 61 |
| Rondache | `pa2` | `items_armor_shield_rondache` | 普通 | 13-25 | 2 | 0 | 8 | 6 | 26 | 4 | 2 | 48 |
| Akaran Targe | `pa6` | `items_armor_shield_targe` | 扩展 | 100-112 | 2 | 0 | 31 | 26 | 44 | 4 | 2 | 73 |
| Protector Shield | `pa8` | `items_armor_shield_heraldic_shield` | 扩展 | 130-150 | 3 | 1 | 41 | 34 | 69 | 4 | 2 | 80 |
| Gilded Shield | `pa9` | `items_armor_shield_aerin_shield` | 扩展 | 151-175 | 3 | 1 | 45 | 38 | 89 | 4 | 2 | 85 |
| Royal Shield | `paa` | `items_armor_shield_crown_shield` | 扩展 | 176-204 | 4 | 0 | 49 | 41 | 114 | 4 | 2 | 92 |
| Akaran Rondache | `pa7` | `items_armor_shield_rondache` | 扩展 | 113-129 | 2 | 0 | 34 | 30 | 59 | 4 | 2 | 76 |

#### Auric Shields（15 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sacred Targe | `pab` | `items_armor_shield_targe` | 精英 | 125-145 | 2 | 0 | 58 | 47 | 86 | 4 | 2 | 89 |
| Kurast Shield | `pad` | `items_armor_shield_heraldic_shield` | 精英 | 171-199 | 3 | 1 | 66 | 55 | 124 | 4 | 2 | 105 |
| Zakarum Shield | `pae` | `items_armor_shield_aerin_shield` | 精英 | 200-232 | 3 | 1 | 70 | 61 | 142 | 4 | 2 | 114 |
| Vortex Shield | `paf` | `items_armor_shield_crown_shield` | 精英 | 233-269 | 4 | 0 | 74 | 66 | 148 | 4 | 2 | 120 |
| Sacred Rondache | `pac` | `items_armor_shield_rondache` | 精英 | 146-170 | 3 | 0 | 60 | 52 | 109 | 4 | 2 | 98 |

> **自动词缀（Automod）**：All Resists +(5 to 10) / All Resists +(8 to 15) / All Resists +(16 to 30) / All Resists +(25 to 35) / All Resists +(35 to 45) / Tinkering Points: (25 to 35)

### Grimoire（15 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Codex | `wa3` | `items_armor_grimoires_codex` | 普通 | 6-10 | 8 | 0 | 16 | 12 | 18 | 3 | 2 | 45 |
| Compendium | `wa4` | `items_armor_grimoires_compendium` | 普通 | 10-16 | 10 | 0 | 20 | 15 | 20 | 3 | 2 | 46 |
| Grimoire | `wa5` | `items_armor_grimoires_grimoire` | 普通 | 15-20 | 12 | 0 | 24 | 18 | 25 | 3 | 2 | 47 |
| Old Book | `wa1` | `items_armor_grimoires_oldbook` | 普通 | 2-5 | 3 | 0 | 4 | 3 | 12 | 3 | 2 | 43 |
| Tome | `wa2` | `items_armor_grimoires_tome_book` | 普通 | 4-8 | 5 | 0 | 8 | 6 | 14 | 3 | 2 | 44 |
| Dark Codex | `wa8` | `items_armor_grimoires_codex` | 扩展 | 44-55 | 8 | 0 | 45 | 33 | 47 | 4 | 2 | 67 |
| Possessed Compendium | `wa9` | `items_armor_grimoires_compendium` | 扩展 | 50-64 | 10 | 0 | 49 | 36 | 50 | 4 | 2 | 68 |
| Possessed Grimoire | `waa` | `items_armor_grimoires_grimoire` | 扩展 | 58-70 | 12 | 0 | 54 | 40 | 58 | 4 | 2 | 70 |
| Burnt Text | `wa6` | `items_armor_grimoires_oldbook` | 扩展 | 38-48 | 3 | 0 | 33 | 24 | 38 | 4 | 2 | 65 |
| Dark Tome | `wa7` | `items_armor_grimoires_tome_book` | 扩展 | 41-52 | 5 | 0 | 39 | 29 | 41 | 4 | 2 | 66 |

#### Grimoire（15 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Occult Codex | `wad` | `items_armor_grimoires_codex` | 精英 | 98-142 | 8 | 0 | 66 | 50 | 91 | 4 | 2 | 88 |
| Blasphemous Compendium | `wae` | `items_armor_grimoires_compendium` | 精英 | 100-146 | 10 | 0 | 81 | 60 | 95 | 4 | 2 | 89 |
| Blasphemous Grimoire | `waf` | `items_armor_grimoires_grimoire` | 精英 | 103-148 | 12 | 0 | 85 | 65 | 106 | 4 | 2 | 92 |
| Forgotten Volume | `wab` | `items_armor_grimoires_oldbook` | 精英 | 95-139 | 3 | 0 | 59 | 44 | 77 | 4 | 2 | 84 |
| Occult Tome | `wac` | `items_armor_grimoires_tome_book` | 精英 | 96-141 | 5 | 0 | 67 | 49 | 82 | 4 | 2 | 86 |

> **自动词缀（Automod）**：Attacker Takes Damage of (4 to 12) / Attacker Takes Damage of (16 to 24) / Attacker Takes Damage of (28 to 36) / Attacker Takes Damage of (40 to 80) / Tinkering Points: (25 to 35)

### Primal Helm（15 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Horned Helm | `ba3` | `items_armor_helmet_horned_helm` | 普通 | 40-55 | 0 | 0 | 16 | 12 | 45 | 3 | 1 | 49 |
| Assault Helmet | `ba4` | `items_armor_helmet_assault_helmet` | 普通 | 54-72 | 0 | 0 | 20 | 15 | 55 | 3 | 1 | 53 |
| Avenger Guard | `ba5` | `items_armor_helmet_avenger_guard` | 普通 | 67-88 | 0 | 0 | 24 | 18 | 65 | 3 | 1 | 56 |
| Jawbone Cap | `ba1` | `items_armor_helmet_jawbone_cap` | 普通 | 13-19 | 0 | 0 | 4 | 3 | 25 | 3 | 1 | 42 |
| Fanged Helm | `ba2` | `items_armor_helmet_fanged_helm` | 普通 | 27-39 | 0 | 0 | 8 | 6 | 35 | 3 | 1 | 46 |
| Rage Mask | `ba8` | `items_armor_helmet_horned_helm` | 扩展 | 105-133 | 0 | 0 | 41 | 29 | 88 | 4 | 1 | 59 |
| Savage Helmet | `ba9` | `items_armor_helmet_assault_helmet` | 扩展 | 121-153 | 0 | 0 | 45 | 32 | 103 | 4 | 1 | 62 |
| Slayer Guard | `baa` | `items_armor_helmet_avenger_guard` | 扩展 | 136-172 | 0 | 0 | 49 | 40 | 118 | 4 | 1 | 65 |
| Jawbone Visor | `ba6` | `items_armor_helmet_jawbone_cap` | 扩展 | 67-85 | 0 | 0 | 31 | 25 | 58 | 4 | 1 | 52 |
| Lion Helm | `ba7` | `items_armor_helmet_fanged_helm` | 扩展 | 87-110 | 0 | 0 | 34 | 29 | 73 | 4 | 1 | 55 |

#### Primal Helm（15 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Destroyer Helm | `bad` | `items_armor_helmet_horned_helm` | 精英 | 182-221 | 0 | 0 | 66 | 54 | 151 | 4 | 1 | 64 |
| Conqueror Crown | `bae` | `items_armor_helmet_assault_helmet` | 精英 | 202-245 | 0 | 0 | 70 | 60 | 174 | 4 | 1 | 67 |
| Guardian Crown | `baf` | `items_armor_helmet_avenger_guard` | 精英 | 221-267 | 0 | 0 | 74 | 65 | 196 | 4 | 1 | 70 |
| Carnage Helm | `bab` | `items_armor_helmet_jawbone_cap` | 精英 | 135-165 | 0 | 0 | 58 | 45 | 106 | 4 | 1 | 57 |
| Fury Visor | `bac` | `items_armor_helmet_fanged_helm` | 精英 | 159-194 | 0 | 0 | 60 | 49 | 129 | 4 | 1 | 60 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Circlet（8 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hachigane | `cix` | `items_armor_circlet_hachigane` | 普通 | 15-25 | 0 | 0 | 4 | 1 | 15 | 2 | 1 | 41 |
| Circlet | `ci0` | `items_armor_circlet_circlet` | 普通 | 35-45 | 0 | 0 | 24 | 16 | 25 | 3 | 1 | 45 |
| Faceguard | `ci4` | `items_armor_circlet_faceguard` | 扩展 | 50-70 | 0 | 0 | 37 | 25 | 35 | 3 | 1 | 48 |
| Coronet | `ci1` | `items_armor_circlet_coronet` | 扩展 | 70-90 | 0 | 0 | 53 | 39 | 40 | 3 | 1 | 50 |
| Tiara | `ci2` | `items_armor_circlet_tiara` | 精英 | 130-160 | 0 | 0 | 70 | 52 | 45 | 4 | 1 | 51 |
| Diadem | `ci3` | `items_armor_circlet_diadem` | 精英 | 150-180 | 0 | 0 | 83 | 64 | 55 | 4 | 1 | 53 |
| Tiara | `qi2` | `items_armor_circlet_tiara` | 扩展 | 130-160 | 0 | 0 | 70 | 52 | 45 | 3 | 1 | 51 |
| Mythical Diadem | `m20` | `items_armor_circlet_diadem` | 神话 | 165-198 | 0 | 0 | 96 | 67 | 0 | 4 | 1 | 49 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Cloak（3 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cloak | `clk` | `items_armor_armor_cloak` | 普通 | 50-62 | 0 | -10 | 5 | 0 | 15 | 3 | 2 | 54 |
| Summoner's Cloak | `xlk` | `items_armor_armor_cloak` | 扩展 | 235-259 | 0 | -10 | 41 | 25 | 30 | 4 | 2 | 55 |
| Enchanted Cloak | `ylk` | `items_armor_armor_cloak` | 精英 | 612-622 | 0 | -10 | 70 | 50 | 45 | 5 | 2 | 55 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Robe（3 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Robe | `rob` | `items_armor_armor_cape` | 普通 | 18-22 | 0 | 0 | 18 | 0 | 20 | 4 | 2 | 53 |
| Mage Robe | `xrb` | `items_armor_armor_robe` | 扩展 | 155-171 | 0 | 0 | 47 | 25 | 40 | 5 | 2 | 54 |
| Archmage Robe | `yrb` | `items_armor_armor_archmage_robe2` | 精英 | 573-584 | 0 | 0 | 76 | 60 | 60 | 6 | 2 | 56 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Spirit Crown（3 件）

| 名称 | 代码 | 图片 | 阶级 | 防御 | 格挡% | 跑速 | Qlvl | 需求等级 | 需求力量 | 孔数 | 宝石类型 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Spirit Crown | `eht` | `items_armor_circlet_spirit_crown` | 普通 | 30-42 | 0 | 0 | 16 | 12 | 25 | 2 | 1 |
| Ethereal Crown | `xht` | `items_armor_circlet_spirit_crown` | 扩展 | 75-112 | 0 | 0 | 45 | 25 | 15 | 3 | 1 |
| Enchanted Crown | `yht` | `items_armor_circlet_spirit_crown` | 精英 | 142-157 | 0 | 0 | 74 | 60 | 20 | 4 | 1 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

## 武器底材（506 件）

### Sword（65 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Short Sword | `ssd` | `items_weapon_sword_short_sword` | 普通 | 1 to 9 | 5.0 Avg | 1 | 0 | — | — | 2 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Scimitar | `scm` | `items_weapon_sword_scimitar` | 普通 | 1 to 9 | 5.0 Avg | 5 | 0 | — | 21 | 2 | 0 | 100/0 | -20 | 1H | — | 2 | 60 |
| Sabre | `sbr` | `items_weapon_sword_saber` | 普通 | 2 to 9 | 5.5 Avg | 8 | 0 | 25 | 25 | 2 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Falchion | `flc` | `items_weapon_sword_falchion` | 普通 | 9 to 17 | 13.0 Avg | 11 | 0 | 33 | — | 2 | 0 | 100/0 | 20 | 1H | — | 2 | 60 |
| Crystal Sword | `crs` | `items_weapon_sword_crystal_sword` | 普通 | 5 to 15 | 10.0 Avg | 12 | 0 | 43 | — | 6 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Broad Sword | `bsd` | `items_weapon_sword_broad_sword` | 普通 | 7 to 14 | 10.5 Avg | 17 | 0 | 48 | — | 4 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Long Sword | `lsd` | `items_weapon_sword_long_sword` | 普通 | 4 to 19 | 11.5 Avg | 23 | 0 | 55 | 39 | 4 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| War Sword | `wsd` | `items_weapon_sword_war_sword` | 普通 | 8 to 20 | 14.0 Avg | 27 | 0 | 71 | 45 | 3 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Two-Handed Sword | `2hs` | `items_weapon_sword_two_handed_sword` | 普通 | 2 to 9 | 5.5 Avg | 10 | 0 | 35 | 27 | 3 | 0 | 100/0 | — | 1H | 8 to 17 (12.5 Avg) | 4 | 60 |
| Claymore | `clm` | `items_weapon_sword_claymore` | 普通 | 5 to 12 | 8.5 Avg | 17 | 0 | 47 | — | 4 | 0 | 100/0 | 10 | 1H | 13 to 30 (21.5 Avg) | 4 | 65 |

#### Sword（65 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Giant Sword | `gis` | `items_weapon_sword_giant_sword` | 普通 | 3 to 16 | 9.5 Avg | 22 | 0 | 56 | 34 | 4 | 0 | 100/0 | — | 1H | 9 to 28 (18.5 Avg) | 4 | 65 |
| Bastard Sword | `bsw` | `items_weapon_sword_bastard_sword` | 普通 | 7 to 19 | 13.0 Avg | 25 | 0 | 62 | — | 4 | 0 | 100/0 | 10 | 1H | 20 to 28 (24.0 Avg) | 4 | 60 |
| Flamberge | `flb` | `items_weapon_sword_flamberge` | 普通 | 9 to 15 | 12.0 Avg | 29 | 0 | 70 | 49 | 5 | 0 | 100/0 | -10 | 1H | 13 to 26 (19.5 Avg) | 4 | 65 |
| Great Sword | `gsd` | `items_weapon_sword_great_sword` | 普通 | 12 to 20 | 16.0 Avg | 33 | 0 | 100 | 60 | 6 | 0 | 100/0 | 10 | 1H | 25 to 42 (33.5 Avg) | 4 | 65 |
| Gladius | `9ss` | `items_weapon_sword_short_sword` | 扩展 | 10 to 24 | 17.0 Avg | 28 | 21 | 25 | — | 2 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Cutlass | `9sm` | `items_weapon_sword_scimitar` | 扩展 | 10 to 23 | 16.5 Avg | 42 | 25 | 25 | 52 | 2 | 0 | 100/0 | -30 | 1H | — | 2 | 60 |
| Shamshir | `9sb` | `items_weapon_sword_saber` | 扩展 | 12 to 26 | 19.0 Avg | 34 | 23 | 58 | 58 | 2 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Tulwar | `9fc` | `items_weapon_sword_falchion` | 扩展 | 18 to 37 | 27.5 Avg | 37 | 25 | 70 | 42 | 2 | 0 | 100/0 | 20 | 1H | — | 2 | 60 |
| Dimensional Blade | `9cr` | `items_weapon_sword_crystal_sword` | 扩展 | 15 to 37 | 26.0 Avg | 38 | 25 | 85 | 60 | 6 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Battle Sword | `9bs` | `items_weapon_sword_broad_sword` | 扩展 | 18 to 36 | 27.0 Avg | 42 | 25 | 92 | 43 | 4 | 0 | 100/0 | — | 1H | — | 2 | 60 |

#### Sword（65 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rune Sword | `9ls` | `items_weapon_sword_long_sword` | 扩展 | 12 to 44 | 28.0 Avg | 48 | 25 | 103 | 79 | 4 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Ancient Sword | `9wd` | `items_weapon_sword_war_sword` | 扩展 | 20 to 45 | 32.5 Avg | 52 | 25 | 127 | 88 | 3 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Espandon | `92h` | `items_weapon_sword_two_handed_sword` | 扩展 | 10 to 28 | 19.0 Avg | 35 | 25 | 73 | 61 | 3 | 0 | 100/0 | — | 1H | 22 to 44 (33.0 Avg) | 4 | 60 |
| Dacian Falx | `9cm` | `items_weapon_sword_claymore` | 扩展 | 15 to 32 | 23.5 Avg | 42 | 25 | 91 | 20 | 4 | 0 | 100/0 | 10 | 1H | 30 to 65 (47.5 Avg) | 4 | 65 |
| Tusk Sword | `9gs` | `items_weapon_sword_giant_sword` | 扩展 | 12 to 39 | 25.5 Avg | 47 | 25 | 104 | 71 | 4 | 0 | 100/0 | — | 1H | 23 to 62 (42.5 Avg) | 4 | 65 |
| Gothic Sword | `9b9` | `items_weapon_sword_bastard_sword` | 扩展 | 16 to 42 | 29.0 Avg | 50 | 25 | 113 | 20 | 4 | 0 | 100/0 | 10 | 1H | 43 to 64 (53.5 Avg) | 4 | 60 |
| Zweihander | `9fb` | `items_weapon_sword_flamberge` | 扩展 | 21 to 37 | 29.0 Avg | 54 | 25 | 125 | 94 | 5 | 0 | 100/0 | -10 | 1H | 33 to 58 (45.5 Avg) | 4 | 65 |
| Executioner Sword | `9gd` | `items_weapon_sword_great_sword` | 扩展 | 26 to 42 | 34.0 Avg | 58 | 25 | 170 | 110 | 6 | 0 | 100/0 | 10 | 1H | 51 to 84 (67.5 Avg) | 4 | 65 |
| Gladiator Blade | `0ss` | `items_weapon_sword_short_sword` | 精英 | 39 to 65 | 52.0 Avg | 55 | 42 | 150 | 88 | 3 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Desert Sword | `0sm` | `items_weapon_sword_scimitar` | 精英 | 37 to 56 | 46.5 Avg | 59 | 45 | 138 | 95 | 3 | 0 | 100/0 | -20 | 1H | — | 2 | 60 |

#### Sword（65 件）（表4）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rapier | `0sb` | `items_weapon_sword_saber` | 精英 | 40 to 59 | 49.5 Avg | 60 | 47 | 109 | 122 | 3 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Okrist | `0fc` | `items_weapon_sword_falchion` | 精英 | 38 to 74 | 56.0 Avg | 63 | 51 | 142 | 105 | 3 | 0 | 100/0 | 10 | 1H | — | 2 | 60 |
| Jeweled Edge | `0cr` | `items_weapon_sword_crystal_sword` | 精英 | 36 to 54 | 45.0 Avg | 65 | 54 | 136 | 136 | 6 | 0 | 100/0 | -30 | 1H | — | 2 | 15 |
| Viking Sword | `0bs` | `items_weapon_sword_broad_sword` | 精英 | 42 to 65 | 53.5 Avg | 67 | 58 | 142 | 112 | 4 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Arcane Sword | `0ls` | `items_weapon_sword_long_sword` | 精英 | 27 to 75 | 51.0 Avg | 73 | 61 | 144 | 109 | 4 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Trojan Sword | `0wd` | `items_weapon_sword_war_sword` | 精英 | 38 to 70 | 54.0 Avg | 77 | 66 | 147 | 124 | 3 | 0 | 100/50 | -30 | 1H | — | 2 | 60 |
| Judgement Blade | `02h` | `items_weapon_sword_two_handed_sword` | 精英 | 28 to 65 | 46.5 Avg | 60 | 44 | 175 | 100 | 3 | 0 | 100/50 | -15 | 1H | 71 to 159 (115.0 Avg) | 4 | 60 |
| Titan's Dagger | `0cm` | `items_weapon_sword_claymore` | 精英 | 31 to 69 | 50.0 Avg | 67 | 49 | 171 | 104 | 4 | 0 | 100/75 | -5 | 1H | 78 to 169 (123.5 Avg) | 4 | 65 |
| Lithe Blade | `0gs` | `items_weapon_sword_giant_sword` | 精英 | 25 to 63 | 44.0 Avg | 71 | 53 | 185 | 87 | 4 | 0 | 100/75 | -30 | 1H | 61 to 154 (107.5 Avg) | 4 | 65 |
| Dark Sword | `0b0` | `items_weapon_sword_bastard_sword` | 精英 | 37 to 62 | 49.5 Avg | 74 | 57 | 163 | 103 | 4 | 0 | 100/75 | -10 | 1H | 91 to 154 (122.5 Avg) | 4 | 60 |

#### Sword（65 件）（表5）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hellfire Sword | `0fb` | `items_weapon_sword_flamberge` | 精英 | 38 to 74 | 56.0 Avg | 79 | 60 | 182 | 95 | 5 | 0 | 100/0 | 10 | 1H | 91 to 178 (134.5 Avg) | 4 | 65 |
| Death Blade | `0gd` | `items_weapon_sword_great_sword` | 精英 | 40 to 69 | 54.5 Avg | 83 | 63 | 189 | 110 | 6 | 0 | 100/0 | 5 | 1H | 95 to 163 (129.0 Avg) | 4 | 65 |
| Falcata | `7ss` | `items_weapon_sword_short_sword` | 精英 | 39 to 65 | 52.0 Avg | 55 | 42 | 150 | 88 | 2 | 0 | 100/75 | -10 | 1H | — | 2 | 60 |
| Ataghan | `7sm` | `items_weapon_sword_scimitar` | 精英 | 37 to 56 | 46.5 Avg | 59 | 45 | 138 | 95 | 2 | 0 | 100/75 | -20 | 1H | — | 2 | 60 |
| Elegant Blade | `7sb` | `items_weapon_sword_saber` | 精英 | 40 to 59 | 49.5 Avg | 60 | 47 | 109 | 122 | 2 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Hydra Edge | `7fc` | `items_weapon_sword_falchion` | 精英 | 38 to 74 | 56.0 Avg | 63 | 51 | 142 | 105 | 2 | 0 | 100/0 | 10 | 1H | — | 2 | 60 |
| Phase Blade | `7cr` | `items_weapon_sword_crystal_sword` | 精英 | 36 to 54 | 45.0 Avg | 65 | 54 | 136 | 136 | 6 | 0 | 100/75 | -30 | 1H | — | 2 | 15 |
| Conquest Sword | `7bs` | `items_weapon_sword_broad_sword` | 精英 | 42 to 65 | 53.5 Avg | 67 | 58 | 142 | 112 | 4 | 0 | 100/0 | — | 1H | — | 2 | 60 |
| Cryptic Sword | `7ls` | `items_weapon_sword_long_sword` | 精英 | 27 to 75 | 51.0 Avg | 73 | 61 | 144 | 109 | 4 | 0 | 100/0 | -10 | 1H | — | 2 | 60 |
| Mythical Sword | `7wd` | `items_weapon_sword_war_sword` | 精英 | 38 to 70 | 54.0 Avg | 77 | 66 | 147 | 124 | 3 | 0 | 100/0 | 10 | 1H | — | 2 | 60 |

#### Sword（65 件）（表6）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Legend Sword | `72h` | `items_weapon_sword_two_handed_sword` | 精英 | 28 to 65 | 46.5 Avg | 60 | 44 | 175 | 100 | 3 | 0 | 100/0 | -15 | 1H | 71 to 159 (115.0 Avg) | 4 | 60 |
| Highland Blade | `7cm` | `items_weapon_sword_claymore` | 精英 | 31 to 69 | 50.0 Avg | 67 | 49 | 171 | 104 | 4 | 0 | 100/0 | -5 | 1H | 78 to 169 (123.5 Avg) | 4 | 65 |
| Balrog Blade | `7gs` | `items_weapon_sword_giant_sword` | 精英 | 25 to 63 | 44.0 Avg | 71 | 53 | 185 | 87 | 4 | 0 | 100/0 | -30 | 1H | 61 to 154 (107.5 Avg) | 4 | 65 |
| Champion Sword | `7b7` | `items_weapon_sword_bastard_sword` | 精英 | 37 to 62 | 49.5 Avg | 74 | 57 | 163 | 103 | 4 | 0 | 100/0 | -10 | 1H | 91 to 154 (122.5 Avg) | 4 | 60 |
| Colossus Sword | `7fb` | `items_weapon_sword_flamberge` | 精英 | 38 to 74 | 56.0 Avg | 79 | 60 | 182 | 95 | 5 | 0 | 100/0 | 10 | 1H | 91 to 178 (134.5 Avg) | 4 | 65 |
| Colossus Blade | `7gd` | `items_weapon_sword_great_sword` | 精英 | 40 to 69 | 54.5 Avg | 83 | 63 | 189 | 110 | 6 | 0 | 100/0 | 5 | 1H | 95 to 163 (129.0 Avg) | 4 | 65 |
| Judgement Blade | `q3a` | `items_weapon_sword_two_handed_sword` | 精英 | 28 to 65 | 46.5 Avg | 60 | 44 | 175 | 100 | 3 | 0 | 100/0 | -15 | 1H | 71 to 159 (115.0 Avg) | 4 | 60 |
| Titan's Dagger | `q3b` | `items_weapon_sword_long_sword` | 精英 | 31 to 69 | 50.0 Avg | 67 | 49 | 171 | 104 | 4 | 0 | 100/0 | -5 | 1H | 78 to 169 (123.5 Avg) | 4 | 65 |
| Lithe Blade | `q3c` | `items_weapon_sword_long_sword` | 精英 | 25 to 63 | 44.0 Avg | 71 | 53 | 185 | 87 | 4 | 0 | 100/0 | -30 | 1H | 61 to 154 (107.5 Avg) | 4 | 65 |
| Dark Sword | `q3d` | `items_weapon_sword_long_sword` | 精英 | 37 to 62 | 49.5 Avg | 74 | 57 | 163 | 103 | 4 | 0 | 100/0 | -10 | 1H | 91 to 154 (122.5 Avg) | 4 | 60 |

#### Sword（65 件）（表7）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mythical Rapier | `m16` | `items_weapon_sword_saber` | 神话 | 44 to 65 | 54.5 Avg | 96 | 50 | 109 | 122 | 3 | 0 | 75/75 | -10 | 1H | — | 2 | 60 |
| Mythical Jeweled Edge | `m46` | `items_weapon_sword_crystal_sword` | 神话 | 40 to 59 | 49.5 Avg | 96 | 57 | 136 | 136 | 6 | 0 | 100/0 | -30 | 1H | — | 3 | 15 |
| Mythical Hellfire Sword | `m22` | `items_weapon_sword_flamberge` | 神话 | 42 to 81 | 61.5 Avg | 96 | 63 | 182 | 95 | 6 | 0 | 100/0 | 10 | 1H | 100 to 196 (148.0 Avg) | 4 | 65 |
| Mythical Death Blade | `m18` | `items_weapon_sword_great_sword` | 神话 | 44 to 76 | 60.0 Avg | 96 | 66 | 189 | 110 | 6 | 0 | 100/0 | 5 | 1H | 104 to 180 (142.0 Avg) | 5 | 65 |
| Mythical Death Blade | `dd1` | `items_weapon_sword_great_sword` | 神话 | 44 to 76 | 60.0 Avg | 96 | 66 | 189 | 110 | 6 | 0 | 100/0 | 5 | 1H | 104 to 180 (142.0 Avg) | 6 | 65 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Axe（42 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hand Axe | `hax` | `items_weapon_axe_hand_axe` | 普通 | 1 to 9 | 5.0 Avg | 3 | 0 | — | — | 2 | 0 | 100/0 | — | 1H | 2 | 60 |
| Axe | `axe` | `items_weapon_axe_axe` | 普通 | 4 to 11 | 7.5 Avg | 7 | 0 | 32 | — | 4 | 0 | 100/0 | 5 | 1H | 2 | 60 |
| Double Axe | `2ax` | `items_weapon_axe_double_axe` | 普通 | 5 to 13 | 9.0 Avg | 13 | 0 | 43 | — | 5 | 0 | 100/0 | 10 | 1H | 2 | 60 |
| Military Pick | `mpi` | `items_weapon_axe_military_pick` | 普通 | 9 to 14 | 11.5 Avg | 19 | 0 | 49 | 33 | 6 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| War Axe | `wax` | `items_weapon_axe_war_axe` | 普通 | 10 to 18 | 14.0 Avg | 27 | 0 | 67 | — | 6 | 0 | 100/0 | — | 1H | 2 | 60 |
| Large Axe | `lax` | `items_weapon_axe_large_axe` | 普通 | 6 to 13 | 9.5 Avg | 6 | 0 | 35 | — | 4 | 0 | 110/0 | -15 | 2H | 4 | 60 |
| Broad Axe | `bax` | `items_weapon_axe_broad_axe` | 普通 | 10 to 18 | 14.0 Avg | 12 | 0 | 48 | — | 5 | 0 | 110/0 | — | 2H | 4 | 60 |
| Battle Axe | `btx` | `items_weapon_axe_battle_axe` | 普通 | 12 to 32 | 22.0 Avg | 17 | 0 | 54 | — | 5 | 0 | 110/0 | 10 | 2H | 4 | 60 |
| Great Axe | `gax` | `items_weapon_axe_great_axe` | 普通 | 9 to 30 | 19.5 Avg | 25 | 0 | 63 | 39 | 6 | 0 | 110/0 | -10 | 2H | 4 | 65 |
| Giant Axe | `gix` | `items_weapon_axe_giant_axe` | 普通 | 22 to 45 | 33.5 Avg | 29 | 0 | 70 | — | 6 | 0 | 110/0 | 10 | 2H | 4 | 65 |

#### Axe（42 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hatchet | `9ha` | `items_weapon_axe_hand_axe` | 扩展 | 12 to 23 | 17.5 Avg | 30 | 21 | 25 | 25 | 2 | 0 | 100/0 | — | 1H | 2 | 60 |
| Cleaver | `9ax` | `items_weapon_axe_axe` | 扩展 | 12 to 35 | 23.5 Avg | 33 | 22 | 68 | — | 4 | 0 | 100/0 | 5 | 1H | 2 | 60 |
| Twin Axe | `92a` | `items_weapon_axe_double_axe` | 扩展 | 15 to 40 | 27.5 Avg | 38 | 25 | 85 | — | 5 | 0 | 100/0 | 10 | 1H | 2 | 60 |
| Crowbill | `9mp` | `items_weapon_axe_military_pick` | 扩展 | 18 to 38 | 28.0 Avg | 44 | 25 | 94 | 70 | 6 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Naga | `9wa` | `items_weapon_axe_war_axe` | 扩展 | 18 to 47 | 32.5 Avg | 52 | 25 | 121 | — | 6 | 0 | 100/0 | — | 1H | 2 | 60 |
| Military Axe | `9la` | `items_weapon_axe_large_axe` | 扩展 | 18 to 38 | 28.0 Avg | 33 | 22 | 73 | — | 4 | 0 | 110/0 | -15 | 2H | 4 | 60 |
| Bearded Axe | `9ba` | `items_weapon_axe_broad_axe` | 扩展 | 25 to 53 | 39.0 Avg | 38 | 25 | 92 | — | 5 | 0 | 110/0 | — | 2H | 4 | 60 |
| Tabar | `9bt` | `items_weapon_axe_battle_axe` | 扩展 | 28 to 81 | 54.5 Avg | 42 | 25 | 101 | — | 5 | 0 | 110/0 | 10 | 2H | 4 | 60 |
| Gothic Axe | `9ga` | `items_weapon_axe_great_axe` | 扩展 | 22 to 74 | 48.0 Avg | 50 | 25 | 115 | 79 | 6 | 0 | 110/0 | -10 | 2H | 4 | 65 |
| Ancient Axe | `9gi` | `items_weapon_axe_giant_axe` | 扩展 | 47 to 89 | 68.0 Avg | 54 | 25 | 125 | — | 6 | 0 | 110/0 | 10 | 2H | 4 | 65 |

#### Axe（42 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Barbarian Tomahawk | `0ha` | `items_weapon_axe_hand_axe` | 精英 | 42 to 62 | 52.0 Avg | 57 | 42 | 125 | 67 | 2 | 0 | 100/0 | 0 | 1H | 2 | 60 |
| Precision Cleaver | `0ax` | `items_weapon_axe_axe` | 精英 | 40 to 68 | 54.0 Avg | 59 | 45 | 115 | 83 | 4 | 0 | 100/0 | 5 | 1H | 2 | 60 |
| Duo Axe | `82a` | `items_weapon_axe_double_axe` | 精英 | 43 to 69 | 56.0 Avg | 63 | 52 | 145 | 45 | 5 | 0 | 100/0 | 10 | 1H | 2 | 60 |
| Razor Axe | `0mp` | `items_weapon_axe_military_pick` | 精英 | 41 to 60 | 50.5 Avg | 69 | 59 | 133 | 54 | 6 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Viking Axe | `0wa` | `items_weapon_axe_war_axe` | 精英 | 37 to 70 | 53.5 Avg | 77 | 64 | 138 | 59 | 6 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Brawn Axe | `0la` | `items_weapon_axe_large_axe` | 精英 | 65 to 165 | 115.0 Avg | 60 | 42 | 196 | 15 | 4 | 0 | 110/0 | -15 | 2H | 4 | 60 |
| Heavy Axe | `0ba` | `items_weapon_axe_broad_axe` | 精英 | 100 to 150 | 125.0 Avg | 64 | 48 | 166 | 65 | 5 | 0 | 110/0 | -10 | 2H | 4 | 60 |
| Split Axe | `0bt` | `items_weapon_axe_battle_axe` | 精英 | 91 to 174 | 132.5 Avg | 67 | 54 | 189 | 33 | 5 | 0 | 110/75 | 10 | 2H | 4 | 60 |
| Guillotine Axe | `0ga` | `items_weapon_axe_great_axe` | 精英 | 89 to 156 | 122.5 Avg | 75 | 61 | 167 | 59 | 6 | 0 | 110/75 | -10 | 2H | 4 | 65 |
| Slayer Axe | `0gi` | `items_weapon_axe_giant_axe` | 精英 | 103 to 166 | 134.5 Avg | 79 | 66 | 164 | 55 | 6 | 0 | 110/75 | 10 | 2H | 4 | 65 |

#### Axe（42 件）（表4）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tomahawk | `7ha` | `items_weapon_axe_hand_axe` | 精英 | 42 to 62 | 52.0 Avg | 57 | 42 | 125 | 67 | 2 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Small Crescent | `7ax` | `items_weapon_axe_axe` | 精英 | 40 to 68 | 54.0 Avg | 59 | 45 | 115 | 83 | 4 | 0 | 100/0 | 5 | 1H | 2 | 60 |
| Ettin Axe | `72a` | `items_weapon_axe_double_axe` | 精英 | 43 to 69 | 56.0 Avg | 63 | 52 | 145 | 45 | 6 | 0 | 100/0 | 10 | 1H | 2 | 60 |
| War Spike | `7mp` | `items_weapon_axe_military_pick` | 精英 | 41 to 60 | 50.5 Avg | 69 | 59 | 133 | 54 | 6 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Berserker Axe | `7wa` | `items_weapon_axe_war_axe` | 精英 | 37 to 70 | 53.5 Avg | 77 | 64 | 138 | 59 | 6 | 0 | 100/0 | 10 | 1H | 2 | 60 |
| Feral Axe | `7la` | `items_weapon_axe_large_axe` | 精英 | 65 to 165 | 115.0 Avg | 60 | 42 | 196 | 15 | 4 | 0 | 110/75 | -15 | 2H | 4 | 60 |
| Silver-edged Axe | `7ba` | `items_weapon_axe_broad_axe` | 精英 | 100 to 150 | 125.0 Avg | 64 | 48 | 166 | 65 | 5 | 0 | 110/75 | 10 | 2H | 4 | 60 |
| Decapitator | `7bt` | `items_weapon_axe_battle_axe` | 精英 | 91 to 174 | 132.5 Avg | 67 | 54 | 189 | 33 | 5 | 0 | 110/0 | 10 | 2H | 4 | 60 |
| Champion Axe | `7ga` | `items_weapon_axe_great_axe` | 精英 | 89 to 156 | 122.5 Avg | 75 | 61 | 167 | 59 | 6 | 0 | 110/0 | -10 | 2H | 4 | 65 |
| Glorious Axe | `7gi` | `items_weapon_axe_giant_axe` | 精英 | 103 to 166 | 134.5 Avg | 79 | 66 | 164 | 55 | 6 | 0 | 110/75 | 10 | 2H | 4 | 65 |

#### Axe（42 件）（表5）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mythical Razor Axe | `m21` | `items_weapon_axe_military_pick` | 神话 | 45 to 66 | 55.5 Avg | 96 | 62 | 133 | 54 | 6 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Mythical Slayer Axe | `m40` | `items_weapon_axe_giant_axe` | 神话 | 113 to 183 | 148.0 Avg | 96 | 69 | 164 | 55 | 6 | 0 | 110/75 | 10 | 2H | 5 | 65 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Bow（35 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Short Bow | `sbw` | `items_weapon_bow_short_bow` | 普通 | 1 to 9 | 5.0 Avg | 2 | 0 | — | 15 | 3 | 0 | 0/75 | 5 | 2H |
| Hunter's Bow | `hbw` | `items_weapon_bow_hunters_bow` | 普通 | 1 to 9 | 5.0 Avg | 5 | 0 | — | 28 | 4 | 0 | 0/75 | -10 | 2H |
| Long Bow | `lbw` | `items_weapon_bow_long_bow` | 普通 | 3 to 10 | 6.5 Avg | 8 | 0 | 22 | 19 | 5 | 0 | 0/75 | — | 2H |
| Composite Bow | `cbw` | `items_weapon_bow_composite_bow` | 普通 | 3 to 9 | 6.0 Avg | 12 | 0 | 25 | 35 | 4 | 0 | 0/75 | -10 | 2H |
| Short Battle Bow | `sbb` | `items_weapon_bow_short_battle_bow` | 普通 | 5 to 11 | 8.0 Avg | 18 | 0 | 30 | 40 | 5 | 0 | 0/75 | — | 2H |
| Long Battle Bow | `lbb` | `items_weapon_bow_long_battle_bow` | 普通 | 3 to 18 | 10.5 Avg | 23 | 0 | 40 | 50 | 6 | 0 | 0/75 | 10 | 2H |
| Short War Bow | `swb` | `items_weapon_bow_short_war_bow` | 普通 | 6 to 14 | 10.0 Avg | 27 | 0 | 35 | 55 | 5 | 0 | 0/75 | — | 2H |
| Long War Bow | `lwb` | `items_weapon_bow_long_war_bow` | 普通 | 3 to 23 | 13.0 Avg | 29 | 0 | 50 | 65 | 6 | 0 | 0/75 | 10 | 2H |
| Edge Bow | `8sb` | `items_weapon_bow_short_bow` | 扩展 | 8 to 21 | 14.5 Avg | 29 | 21 | 25 | 43 | 3 | 0 | 0/75 | 5 | 2H |
| Razor Bow | `8hb` | `items_weapon_bow_hunters_bow` | 扩展 | 10 to 24 | 17.0 Avg | 31 | 22 | 25 | 62 | 4 | 0 | 0/75 | -10 | 2H |

#### Bow（35 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cedar Bow | `8lb` | `items_weapon_bow_long_bow` | 扩展 | 12 to 31 | 21.5 Avg | 34 | 23 | 53 | 49 | 5 | 0 | 0/75 | — | 2H |
| Double Bow | `8cb` | `items_weapon_bow_composite_bow` | 扩展 | 13 to 28 | 20.5 Avg | 37 | 25 | 58 | 73 | 4 | 0 | 0/75 | -10 | 2H |
| Short Siege Bow | `8s8` | `items_weapon_bow_short_battle_bow` | 扩展 | 15 to 32 | 23.5 Avg | 43 | 25 | 65 | 80 | 5 | 0 | 0/75 | — | 2H |
| Large Siege Bow | `8l8` | `items_weapon_bow_long_battle_bow` | 扩展 | 12 to 44 | 28.0 Avg | 48 | 25 | 80 | 95 | 6 | 0 | 0/75 | 10 | 2H |
| Rune Bow | `8sw` | `items_weapon_bow_short_war_bow` | 扩展 | 16 to 37 | 26.5 Avg | 52 | 25 | 73 | 103 | 5 | 0 | 0/75 | — | 2H |
| Gothic Bow | `8lw` | `items_weapon_bow_long_war_bow` | 扩展 | 12 to 52 | 32.0 Avg | 54 | 25 | 95 | 118 | 6 | 0 | 0/75 | 10 | 2H |
| Spiderwoven Bow | `1sb` | `items_weapon_bow_short_bow` | 精英 | 37 to 65 | 51.0 Avg | 56 | 42 | 64 | 143 | 3 | 0 | 0/75 | 5 | 2H |
| Sharp Bow | `1hb` | `items_weapon_bow_hunters_bow` | 精英 | 38 to 57 | 47.5 Avg | 57 | 43 | 76 | 119 | 4 | 0 | 0/75 | -10 | 2H |
| Shade Bow | `1lb` | `items_weapon_bow_long_bow` | 精英 | 33 to 67 | 50.0 Avg | 60 | 47 | 52 | 188 | 5 | 0 | 0/75 | — | 2H |
| Dark Bow | `1cb` | `items_weapon_bow_composite_bow` | 精英 | 32 to 65 | 48.5 Avg | 62 | 51 | 121 | 107 | 4 | 0 | 0/75 | -10 | 2H |

#### Bow（35 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rogue Bow | `1s8` | `items_weapon_bow_short_battle_bow` | 精英 | 41 to 60 | 50.5 Avg | 68 | 54 | 89 | 132 | 5 | 0 | 0/75 | — | 2H |
| Marksman Bow | `1l8` | `items_weapon_bow_long_battle_bow` | 精英 | 35 to 71 | 53.0 Avg | 73 | 57 | 97 | 121 | 6 | 0 | 0/75 | 10 | 2H |
| Arcane Bow | `1sw` | `items_weapon_bow_short_war_bow` | 精英 | 34 to 69 | 51.5 Avg | 77 | 60 | 72 | 146 | 5 | 0 | 0/75 | — | 2H |
| Ancient Bow | `1lw` | `items_weapon_bow_long_war_bow` | 精英 | 29 to 79 | 54.0 Avg | 79 | 63 | 134 | 167 | 6 | 0 | 0/75 | 10 | 2H |
| Spider Bow | `6sb` | `items_weapon_bow_short_bow` | 精英 | 37 to 65 | 51.0 Avg | 56 | 42 | 64 | 143 | 3 | 0 | 0/75 | 5 | 2H |
| Blade Bow | `6hb` | `items_weapon_bow_hunters_bow` | 精英 | 38 to 57 | 47.5 Avg | 57 | 43 | 76 | 119 | 4 | 0 | 0/75 | -10 | 2H |
| Shadow Bow | `6lb` | `items_weapon_bow_long_bow` | 精英 | 33 to 67 | 50.0 Avg | 60 | 47 | 52 | 188 | 5 | 0 | 0/75 | 0 | 2H |
| Great Bow | `6cb` | `items_weapon_bow_composite_bow` | 精英 | 32 to 65 | 48.5 Avg | 62 | 51 | 121 | 107 | 4 | 0 | 0/75 | -10 | 2H |
| Diamond Bow | `6s7` | `items_weapon_bow_short_battle_bow` | 精英 | 41 to 60 | 50.5 Avg | 68 | 54 | 89 | 132 | 5 | 0 | 0/75 | -10 | 2H |
| Crusader Bow | `6l7` | `items_weapon_bow_long_battle_bow` | 精英 | 35 to 71 | 53.0 Avg | 73 | 57 | 97 | 121 | 6 | 0 | 0/75 | 10 | 2H |

#### Bow（35 件）（表4）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ward Bow | `6sw` | `items_weapon_bow_short_war_bow` | 精英 | 34 to 69 | 51.5 Avg | 77 | 60 | 72 | 146 | 5 | 0 | 0/75 | 10 | 2H |
| Hydra Bow | `6lw` | `items_weapon_bow_long_war_bow` | 精英 | 29 to 79 | 54.0 Avg | 79 | 63 | 134 | 167 | 6 | 0 | 0/75 | 10 | 2H |
| Mythical Shade Bow | `m24` | `items_weapon_bow_long_bow` | 神话 | 36 to 74 | 55.0 Avg | 96 | 50 | 52 | 188 | 6 | 0 | 0/75 | — | 2H |
| Mythical Marksman Bow | `m01` | `items_weapon_bow_long_battle_bow` | 神话 | 40 to 76 | 58.0 Avg | 96 | 60 | 97 | 121 | 6 | 0 | 0/75 | 10 | 2H |
| Mythical Ancient Bow | `m30` | `items_weapon_bow_long_war_bow` | 神话 | 32 to 87 | 59.5 Avg | 96 | 66 | 134 | 167 | 6 | 0 | 0/75 | 10 | 2H |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Staff（31 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Short Staff | `sst` | `items_weapon_staff_short_staff` | 普通 | 1 to 9 | 5.0 Avg | 1 | 0 | — | — | 2 | 1 | 100/0 | -10 | 2H | 3 | 60 | Sorceress |
| Long Staff | `lst` | `items_weapon_staff_long_staff` | 普通 | 2 to 10 | 6.0 Avg | 8 | 0 | — | — | 3 | 1 | 100/0 | — | 2H | 4 | 60 | Sorceress |
| Gnarled Staff | `cst` | `items_weapon_staff_gnarled_staff` | 普通 | 4 to 12 | 8.0 Avg | 12 | 0 | — | — | 4 | 1 | 100/0 | 10 | 2H | 4 | 60 | Sorceress |
| Battle Staff | `bst` | `items_weapon_staff_battle_staff` | 普通 | 6 to 13 | 9.5 Avg | 17 | 0 | — | — | 4 | 1 | 100/0 | -10 | 2H | 4 | 60 | Sorceress |
| War Staff | `wst` | `items_weapon_staff_war_staff` | 普通 | 12 to 28 | 20.0 Avg | 24 | 0 | — | — | 6 | 1 | 100/0 | — | 2H | 4 | 65 | Sorceress |
| Horadric Staff | `hst` | `items_weapon_staff_horadric_staff` | 普通 | 12 to 20 | 16.0 Avg | 0 | 0 | 30 | — | — | 0 | 100/0 | — | 2H | 2 | 65 | Sorceress |
| Shaft of the Horadric Staff | `msf` | `items_weapon_staff_staff_of_the_kings` | 普通 | 10 to 15 | 12.5 Avg | 0 | 0 | 25 | — | — | 0 | 100/0 | — | 2H | 2 | 60 | Sorceress |
| Short Staff | `p55` | `items_weapon_staff_short_staff` | 普通 | 1 to 9 | 5.0 Avg | 1 | 0 | — | — | 2 | 1 | 100/0 | -10 | 2H | 5 | 60 | Sorceress |
| Long Staff | `p56` | `items_weapon_staff_long_staff` | 普通 | 2 to 10 | 6.0 Avg | 8 | 0 | — | — | 3 | 1 | 100/0 | — | 2H | 5 | 60 | Sorceress |
| Gnarled Staff | `p57` | `items_weapon_staff_gnarled_staff` | 普通 | 4 to 12 | 8.0 Avg | 12 | 0 | — | — | 4 | 1 | 100/0 | 10 | 2H | 5 | 60 | Sorceress |

#### Staff（31 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Battle Staff | `p58` | `items_weapon_staff_battle_staff` | 普通 | 6 to 13 | 9.5 Avg | 17 | 0 | — | — | 4 | 1 | 100/0 | -10 | 2H | 5 | 60 | Sorceress |
| War Staff | `p59` | `items_weapon_staff_war_staff` | 普通 | 12 to 28 | 20.0 Avg | 24 | 0 | — | — | 6 | 1 | 100/0 | — | 2H | 5 | 65 | Sorceress |
| Jo Staff | `8ss` | `items_weapon_staff_short_staff` | 扩展 | 10 to 25 | 17.5 Avg | 29 | 21 | 25 | — | 2 | 1 | 100/0 | -10 | 2H | 3 | 60 | Sorceress |
| Quarterstaff | `8ls` | `items_weapon_staff_long_staff` | 扩展 | 12 to 30 | 21.0 Avg | 35 | 23 | 25 | — | 3 | 1 | 100/0 | — | 2H | 4 | 60 | Sorceress |
| Cedar Staff | `8cs` | `items_weapon_staff_gnarled_staff` | 扩展 | 15 to 36 | 25.5 Avg | 38 | 25 | 25 | — | 4 | 1 | 100/0 | 10 | 2H | 4 | 60 | Sorceress |
| Gothic Staff | `8bs` | `items_weapon_staff_battle_staff` | 扩展 | 18 to 38 | 28.0 Avg | 42 | 25 | 25 | — | 4 | 1 | 100/0 | -10 | 2H | 4 | 60 | Sorceress |
| Rune Staff | `8ws` | `items_weapon_staff_war_staff` | 扩展 | 28 to 62 | 45.0 Avg | 49 | 25 | 25 | — | 6 | 1 | 100/0 | — | 2H | 4 | 65 | Sorceress |
| Elder Cane | `1ss` | `items_weapon_staff_short_staff` | 精英 | 97 to 142 | 119.5 Avg | 57 | 43 | 25 | 15 | 2 | 1 | 100/0 | -10 | 2H | 3 | 60 | Sorceress |
| Mystic Staff | `1ls` | `items_weapon_staff_long_staff` | 精英 | 99 to 151 | 125.0 Avg | 62 | 49 | 63 | 35 | 3 | 1 | 100/0 | — | 2H | 4 | 60 | Sorceress |
| Petrified Staff | `1cs` | `items_weapon_staff_gnarled_staff` | 精英 | 102 to 165 | 133.5 Avg | 64 | 55 | 44 | 37 | 4 | 1 | 100/0 | 10 | 2H | 4 | 60 | Sorceress |

#### Staff（31 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mage Staff | `1bs` | `items_weapon_staff_battle_staff` | 精英 | 92 to 155 | 123.5 Avg | 67 | 62 | 52 | 27 | 4 | 1 | 100/0 | -10 | 2H | 4 | 60 | Sorceress |
| Arcane Staff | `1ws` | `items_weapon_staff_war_staff` | 精英 | 96 to 160 | 128.0 Avg | 74 | 66 | 34 | 15 | 6 | 1 | 100/0 | — | 2H | 4 | 60 | Sorceress |
| Walking Stick | `6ss` | `items_weapon_staff_short_staff` | 精英 | 97 to 142 | 119.5 Avg | 57 | 43 | 25 | 15 | 2 | 1 | 100/0 | -10 | 2H | 3 | 60 | Sorceress |
| Stalagmite | `6ls` | `items_weapon_staff_long_staff` | 精英 | 99 to 151 | 125.0 Avg | 62 | 49 | 63 | 35 | 3 | 1 | 100/0 | -5 | 2H | 4 | 60 | Sorceress |
| Elder Staff | `6cs` | `items_weapon_staff_gnarled_staff` | 精英 | 102 to 165 | 133.5 Avg | 64 | 55 | 44 | 37 | 4 | 1 | 100/0 | 10 | 2H | 4 | 60 | Sorceress |
| Shillelagh | `6bs` | `items_weapon_staff_battle_staff` | 精英 | 92 to 155 | 123.5 Avg | 67 | 62 | 52 | 27 | 4 | 1 | 100/0 | -10 | 2H | 4 | 60 | Sorceress |
| Archon Staff | `6ws` | `items_weapon_staff_war_staff` | 精英 | 96 to 160 | 128.0 Avg | 74 | 66 | 34 | 15 | 6 | 1 | 100/0 | 10 | 2H | 4 | 60 | Sorceress |
| Mythical Mystic Staff | `m50` | `items_weapon_staff_long_staff` | 神话 | 110 to 166 | 138.0 Avg | 96 | 52 | 63 | 35 | 4 | 1 | 100/0 | — | 2H | 5 | 60 | Sorceress |
| Mythical Petrified Staff | `m29` | `items_weapon_staff_gnarled_staff` | 神话 | 112 to 181 | 146.5 Avg | 96 | 58 | 48 | 41 | 4 | 1 | 100/0 | 10 | 2H | 4 | 60 | Sorceress |
| Mythical Mage Staff | `m36` | `items_weapon_staff_battle_staff` | 神话 | 101 to 171 | 136.0 Avg | 96 | 65 | 52 | 27 | 4 | 1 | 100/0 | -10 | 2H | 4 | 60 | Sorceress |

#### Staff（31 件）（表4）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mythical Arcane Staff | `m11` | `items_weapon_staff_war_staff` | 神话 | 105 to 176 | 140.5 Avg | 96 | 69 | 34 | 15 | 6 | 0 | 100/0 | — | 2H | 7 | 60 | Sorceress |

> **自动词缀（Automod）**：见各件明细，共 3 种不同配置。

### Polearm（29 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bardiche | `bar` | `items_weapon_polearm_bardiche` | 普通 | 1 to 27 | 14.0 Avg | 5 | 0 | 40 | — | 3 | 0 | 100/0 | — | 2H | 5 | 65 |
| Voulge | `vou` | `items_weapon_polearm_voulge` | 普通 | 6 to 24 | 15.0 Avg | 11 | 0 | 50 | — | 4 | 0 | 100/0 | 10 | 2H | 5 | 65 |
| Scythe | `scy` | `items_weapon_polearm_scythe` | 普通 | 8 to 20 | 14.0 Avg | 15 | 0 | 41 | 41 | 5 | 0 | 100/0 | -10 | 2H | 5 | 80 |
| Poleaxe | `pax` | `items_weapon_polearm_poleaxe` | 普通 | 18 to 39 | 28.5 Avg | 21 | 0 | 62 | — | 5 | 0 | 100/0 | 10 | 2H | 5 | 80 |
| Halberd | `hal` | `items_weapon_polearm_halberd` | 普通 | 12 to 45 | 28.5 Avg | 28 | 0 | 75 | 47 | 6 | 0 | 100/0 | — | 2H | 5 | 70 |
| War Scythe | `wsc` | `items_weapon_polearm_war_scythe` | 普通 | 15 to 36 | 25.5 Avg | 32 | 0 | 80 | 80 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 |
| Bardiche | `p49` | `items_weapon_polearm_bardiche` | 普通 | 1 to 27 | 14.0 Avg | 5 | 0 | 40 | — | 3 | 0 | 100/0 | 10 | 2H | 5 | 65 |
| Voulge | `p50` | `items_weapon_polearm_voulge` | 普通 | 6 to 21 | 13.5 Avg | 11 | 0 | 50 | — | 4 | 0 | 100/0 | — | 2H | 5 | 65 |
| Lochaber Axe | `9b7` | `items_weapon_polearm_bardiche` | 扩展 | 10 to 62 | 36.0 Avg | 32 | 21 | 80 | — | 4 | 0 | 100/0 | 10 | 2H | 5 | 65 |
| Bill | `9vo` | `items_weapon_polearm_voulge` | 扩展 | 18 to 57 | 37.5 Avg | 37 | 25 | 95 | — | 5 | 0 | 100/0 | 10 | 2H | 5 | 65 |

#### Polearm（29 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Battle Scythe | `9s8` | `items_weapon_polearm_scythe` | 扩展 | 22 to 49 | 35.5 Avg | 40 | 25 | 65 | 65 | 6 | 0 | 100/0 | -10 | 2H | 5 | 80 |
| Partizan | `9pa` | `items_weapon_polearm_poleaxe` | 扩展 | 38 to 79 | 58.5 Avg | 46 | 23 | 113 | 67 | 6 | 0 | 100/0 | 10 | 2H | 5 | 80 |
| Bec-de-Corbin | `9h9` | `items_weapon_polearm_halberd` | 扩展 | 17 to 89 | 53.0 Avg | 53 | 25 | 133 | 91 | 6 | 0 | 100/0 | — | 2H | 5 | 70 |
| Grim Scythe | `9wc` | `items_weapon_polearm_war_scythe` | 扩展 | 34 to 74 | 54.0 Avg | 57 | 25 | 95 | 95 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 |
| Lochaber Axe | `q48` | `items_weapon_polearm_bardiche` | 扩展 | 10 to 62 | 36.0 Avg | 32 | 21 | 80 | — | 4 | 0 | 100/0 | — | 2H | 5 | 65 |
| Bill | `q49` | `items_weapon_polearm_voulge` | 扩展 | 18 to 57 | 37.5 Avg | 37 | 25 | 95 | — | 5 | 0 | 100/0 | — | 2H | 5 | 65 |
| Urgrosh | `0b7` | `items_weapon_polearm_bardiche` | 精英 | 60 to 180 | 120.0 Avg | 59 | 45 | 158 | 75 | 5 | 0 | 100/0 | — | 2H | 5 | 65 |
| Pole Gauche | `0vo` | `items_weapon_polearm_voulge` | 精英 | 67 to 197 | 132.0 Avg | 63 | 48 | 177 | 55 | 6 | 0 | 100/0 | 10 | 2H | 5 | 65 |
| Shadow Scythe | `0s8` | `items_weapon_polearm_scythe` | 精英 | 66 to 177 | 121.5 Avg | 65 | 53 | 82 | 82 | 6 | 0 | 100/0 | -10 | 2H | 5 | 80 |
| Royal Partizan | `0pa` | `items_weapon_polearm_poleaxe` | 精英 | 78 to 190 | 134.0 Avg | 71 | 59 | 165 | 103 | 6 | 0 | 100/0 | 10 | 2H | 5 | 80 |

#### Polearm（29 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Guardian | `0h0` | `items_weapon_polearm_halberd` | 精英 | 86 to 170 | 128.0 Avg | 78 | 63 | 179 | 99 | 6 | 0 | 100/0 | — | 2H | 5 | 70 |
| Death Reaper | `0wc` | `items_weapon_polearm_war_scythe` | 精英 | 86 to 161 | 123.5 Avg | 82 | 66 | 140 | 140 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 |
| Ogre Axe | `7o7` | `items_weapon_polearm_bardiche` | 精英 | 60 to 180 | 120.0 Avg | 59 | 45 | 158 | 75 | 3 | 0 | 100/0 | 10 | 2H | 5 | 65 |
| Colossus Voulge | `7vo` | `items_weapon_polearm_voulge` | 精英 | 67 to 197 | 132.0 Avg | 63 | 48 | 177 | 55 | 4 | 0 | 100/0 | 10 | 2H | 5 | 65 |
| Thresher | `7s8` | `items_weapon_polearm_scythe` | 精英 | 66 to 177 | 121.5 Avg | 65 | 53 | 82 | 82 | 5 | 0 | 100/0 | -10 | 2H | 5 | 80 |
| Cryptic Axe | `7pa` | `items_weapon_polearm_poleaxe` | 精英 | 78 to 190 | 134.0 Avg | 71 | 59 | 165 | 103 | 5 | 0 | 100/0 | 10 | 2H | 5 | 80 |
| Great Poleaxe | `7h7` | `items_weapon_polearm_halberd` | 精英 | 86 to 170 | 128.0 Avg | 78 | 63 | 179 | 99 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 |
| Giant Thresher | `7wc` | `items_weapon_polearm_war_scythe` | 精英 | 86 to 161 | 123.5 Avg | 82 | 66 | 140 | 140 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 |
| Mythical Death Reaper | `m49` | `items_weapon_polearm_war_scythe` | 神话 | 95 to 177 | 136.0 Avg | 96 | 69 | 140 | 140 | 6 | 0 | 100/0 | -10 | 2H | 6 | 70 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Crossbow（26 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 装填 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Light Crossbow | `lxb` | `items_weapon_bow_light_crossbow` | 普通 | 8 to 11 | 9.5 Avg | 6 | 0 | 21 | 27 | 3 | 0 | 75/75 | -20 | 2H | 2.16s |
| Crossbow | `mxb` | `items_weapon_bow_crossbow` | 普通 | 11 to 20 | 15.5 Avg | 15 | 0 | 40 | 33 | 4 | 0 | 75/75 | -10 | 2H | 2.28s |
| Heavy Crossbow | `hxb` | `items_weapon_bow_heavy_crossbow` | 普通 | 18 to 33 | 25.5 Avg | 24 | 0 | 60 | 40 | 6 | 0 | 75/75 | 0 | 2H | 2.4s |
| Repeating Crossbow | `rxb` | `items_weapon_bow_repeating_crossbow` | 普通 | 9 to 18 | 13.5 Avg | 28 | 0 | 40 | 50 | 5 | 0 | 75/75 | -40 | 2H | 1.88s |
| Light Crossbow | `p68` | `items_weapon_bow_light_crossbow` | 普通 | 6 to 9 | 7.5 Avg | 6 | 0 | 21 | 27 | 3 | 0 | 75/75 | -20 | 2H | 2.16s |
| Crossbow | `p69` | `items_weapon_bow_crossbow` | 普通 | 9 to 16 | 12.5 Avg | 15 | 0 | 40 | 33 | 4 | 0 | 75/75 | -10 | 2H | 2.28s |
| Heavy Crossbow | `p70` | `items_weapon_bow_heavy_crossbow` | 普通 | 14 to 26 | 20.0 Avg | 24 | 0 | 60 | 40 | 6 | 0 | 75/75 | 0 | 2H | 2.4s |
| Repeating Crossbow | `p71` | `items_weapon_bow_repeating_crossbow` | 普通 | 7 to 14 | 10.5 Avg | 28 | 0 | 40 | 50 | 5 | 0 | 75/75 | -40 | 2H | 1.88s |
| Arbalest | `8lx` | `items_weapon_bow_light_crossbow` | 扩展 | 21 to 38 | 29.5 Avg | 33 | 22 | 52 | 61 | 3 | 0 | 75/75 | -20 | 2H | 2.16s |
| Siege Crossbow | `8mx` | `items_weapon_bow_crossbow` | 扩展 | 29 to 56 | 42.5 Avg | 41 | 25 | 80 | 70 | 4 | 0 | 75/75 | -10 | 2H | 2.28s |

#### Crossbow（26 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 装填 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ballista | `8hx` | `items_weapon_bow_heavy_crossbow` | 扩展 | 45 to 73 | 59.0 Avg | 49 | 25 | 110 | 80 | 6 | 0 | 75/75 | 0 | 2H | 2.4s |
| Chu-Ko-Nu | `8rx` | `items_weapon_bow_repeating_crossbow` | 扩展 | 24 to 48 | 36.0 Avg | 53 | 25 | 80 | 95 | 5 | 0 | 75/75 | -40 | 2H | 1.88s |
| Arbalest | `q67` | `items_weapon_bow_light_crossbow` | 扩展 | 17 to 30 | 23.5 Avg | 33 | 22 | 52 | 61 | 3 | 0 | 75/75 | -20 | 2H | 2.16s |
| Siege Crossbow | `q68` | `items_weapon_bow_crossbow` | 扩展 | 23 to 45 | 34.0 Avg | 41 | 25 | 80 | 70 | 4 | 0 | 75/75 | -10 | 2H | 2.28s |
| Ballista | `q69` | `items_weapon_bow_heavy_crossbow` | 扩展 | 36 to 58 | 47.0 Avg | 49 | 25 | 110 | 80 | 6 | 0 | 75/75 | 0 | 2H | 2.4s |
| Chu-Ko-Nu | `q70` | `items_weapon_bow_repeating_crossbow` | 扩展 | 19 to 38 | 28.5 Avg | 53 | 25 | 80 | 95 | 5 | 0 | 75/75 | -40 | 2H | 1.88s |
| Choice Crossbow | `1lx` | `items_weapon_bow_light_crossbow` | 精英 | 75 to 113 | 94.0 Avg | 60 | 42 | 83 | 155 | 3 | 0 | 75/75 | -20 | 2H | 2.16s |
| Marksman Crossbow | `1mx` | `items_weapon_bow_crossbow` | 精英 | 74 to 124 | 99.0 Avg | 67 | 50 | 117 | 105 | 4 | 0 | 75/75 | -10 | 2H | 2.28s |
| Odysseus Crossbow | `1hx` | `items_weapon_bow_heavy_crossbow` | 精英 | 76 to 131 | 103.5 Avg | 74 | 56 | 163 | 77 | 6 | 0 | 75/75 | 0 | 2H | 2.4s |
| Assassin Crossbow | `1rx` | `items_weapon_bow_repeating_crossbow` | 精英 | 63 to 110 | 86.5 Avg | 78 | 63 | 141 | 98 | 5 | 0 | 75/75 | -40 | 2H | 1.88s |

#### Crossbow（26 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 装填 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pellet Bow | `6lx` | `items_weapon_bow_light_crossbow` | 精英 | 60 to 90 | 75.0 Avg | 60 | 42 | 83 | 155 | 3 | 0 | 75/75 | -20 | 2H | 2.16s |
| Gorgon Crossbow | `6mx` | `items_weapon_bow_crossbow` | 精英 | 59 to 99 | 79.0 Avg | 67 | 50 | 117 | 105 | 4 | 0 | 75/75 | -10 | 2H | 2.28s |
| Colossus Crossbow | `6hx` | `items_weapon_bow_heavy_crossbow` | 精英 | 61 to 105 | 83.0 Avg | 74 | 56 | 163 | 77 | 6 | 0 | 75/75 | 0 | 2H | 2.4s |
| Demon Crossbow | `6rx` | `items_weapon_bow_repeating_crossbow` | 精英 | 50 to 88 | 69.0 Avg | 78 | 63 | 141 | 98 | 5 | 0 | 75/75 | -40 | 2H | 1.88s |
| Mythical Marksman Crossbow | `m25` | `items_weapon_bow_crossbow` | 神话 | 81 to 136 | 108.5 Avg | 96 | 53 | 117 | 105 | 6 | 0 | 75/75 | -10 | 2H | 2.28s |
| Mythical Odysseus Crossbow | `m02` | `items_weapon_bow_heavy_crossbow` | 神话 | 83 to 144 | 113.5 Avg | 96 | 60 | 163 | 77 | 6 | 0 | 75/75 | 0 | 2H | 2.4s |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Javelin（23 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Javelin | `jav` | `items_weapon_javelin_javelin` | 普通 | 3 to 11 | 7.0 Avg | 5 | 0 | — | — | 2 | 0 | 75/75 | -10 | 1H | 2 | 60 | 3 to 11 (7.0 Avg) |
| Pilum | `pil` | `items_weapon_javelin_pilum` | 普通 | 5 to 17 | 11.0 Avg | 10 | 0 | — | 45 | 2 | 0 | 75/75 | — | 1H | 2 | 60 | 5 to 17 (11.0 Avg) |
| Short Spear | `ssp` | `items_weapon_javelin_short_spear` | 普通 | 8 to 20 | 14.0 Avg | 15 | 0 | 40 | 40 | 2 | 0 | 75/75 | 10 | 1H | 2 | 60 | 8 to 20 (14.0 Avg) |
| Glaive | `glv` | `items_weapon_javelin_glaive` | 普通 | 16 to 22 | 19.0 Avg | 23 | 0 | 52 | 35 | 3 | 0 | 75/75 | 20 | 1H | 2 | 60 | 16 to 22 (19.0 Avg) |
| Throwing Spear | `tsp` | `items_weapon_javelin_throwing_spear` | 普通 | 8 to 24 | 16.0 Avg | 29 | 0 | — | 65 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 8 to 24 (16.0 Avg) |
| War Javelin | `9ja` | `items_weapon_javelin_javelin` | 扩展 | 12 to 26 | 19.0 Avg | 32 | 21 | 25 | 25 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 12 to 26 (19.0 Avg) |
| Great Pilum | `9pi` | `items_weapon_javelin_pilum` | 扩展 | 15 to 35 | 25.0 Avg | 36 | 25 | 25 | 88 | 3 | 0 | 75/75 | — | 1H | 2 | 60 | 15 to 35 (25.0 Avg) |
| Simbilan | `9s9` | `items_weapon_javelin_short_spear` | 扩展 | 24 to 46 | 35.0 Avg | 40 | 25 | 80 | 80 | 3 | 0 | 75/75 | 10 | 1H | 2 | 60 | 24 to 46 (35.0 Avg) |
| Spiculum | `9gl` | `items_weapon_javelin_glaive` | 扩展 | 28 to 56 | 42.0 Avg | 48 | 25 | 98 | 73 | 3 | 0 | 75/75 | 20 | 1H | 2 | 60 | 28 to 56 (42.0 Avg) |
| Harpoon | `9ts` | `items_weapon_javelin_throwing_spear` | 扩展 | 14 to 50 | 32.0 Avg | 54 | 25 | 25 | 118 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 14 to 50 (32.0 Avg) |

#### Javelin（23 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ancient Shards | `0ja` | `items_weapon_javelin_javelin` | 精英 | 29 to 57 | 43.0 Avg | 59 | 42 | 98 | 123 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 29 to 57 (43.0 Avg) |
| Dire Pilum | `0pi` | `items_weapon_javelin_pilum` | 精英 | 27 to 67 | 47.0 Avg | 62 | 46 | 118 | 112 | 3 | 0 | 75/75 | — | 1H | 2 | 60 | 27 to 67 (47.0 Avg) |
| Lissom Spear | `0s9` | `items_weapon_javelin_short_spear` | 精英 | 36 to 64 | 50.0 Avg | 65 | 53 | 127 | 95 | 3 | 0 | 75/75 | 10 | 1H | 2 | 60 | 36 to 64 (50.0 Avg) |
| Ahab Spear | `0gl` | `items_weapon_javelin_glaive` | 精英 | 36 to 72 | 54.0 Avg | 73 | 59 | 89 | 137 | 4 | 0 | 75/75 | 20 | 1H | 2 | 60 | 36 to 72 (54.0 Avg) |
| Whale Hunter | `0ts` | `items_weapon_javelin_throwing_spear` | 精英 | 23 to 67 | 45.0 Avg | 79 | 65 | 76 | 145 | 4 | 0 | 75/75 | -10 | 1H | 2 | 60 | 23 to 67 (45.0 Avg) |
| Hyperion Javelin | `7ja` | `items_weapon_javelin_javelin` | 精英 | 29 to 57 | 43.0 Avg | 59 | 42 | 98 | 123 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 29 to 57 (43.0 Avg) |
| Stygian Pilum | `7pi` | `items_weapon_javelin_pilum` | 精英 | 27 to 67 | 47.0 Avg | 62 | 46 | 118 | 112 | 3 | 0 | 75/75 | -5 | 1H | 2 | 60 | 27 to 67 (47.0 Avg) |
| Balrog Spear | `7s7` | `items_weapon_javelin_short_spear` | 精英 | 36 to 64 | 50.0 Avg | 65 | 53 | 127 | 95 | 3 | 0 | 75/75 | 10 | 1H | 2 | 60 | 36 to 64 (50.0 Avg) |
| Ghost Glaive | `7gl` | `items_weapon_javelin_glaive` | 精英 | 36 to 72 | 54.0 Avg | 73 | 59 | 89 | 137 | 4 | 0 | 75/75 | 20 | 1H | 2 | 60 | 36 to 72 (54.0 Avg) |
| Winged Harpoon | `7ts` | `items_weapon_javelin_throwing_spear` | 精英 | 23 to 67 | 45.0 Avg | 79 | 65 | 76 | 145 | 4 | 0 | 75/75 | -10 | 1H | 2 | 60 | 23 to 67 (45.0 Avg) |

#### Javelin（23 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mythical Ancient Shards | `m33` | `items_weapon_javelin_javelin` | 神话 | 32 to 63 | 47.5 Avg | 96 | 45 | 98 | 123 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 32 to 63 (47.5 Avg) |
| Mythical Whale Hunter | `m28` | `items_weapon_javelin_throwing_spear` | 神话 | 25 to 74 | 49.5 Avg | 96 | 68 | 76 | 145 | 4 | 0 | 75/75 | -10 | 1H | 2 | 60 | 25 to 74 (49.5 Avg) |
| Mythical Whale Hunter | `m32` | `items_weapon_javelin_throwing_spear` | 神话 | 25 to 74 | 49.5 Avg | 96 | 68 | 76 | 145 | 4 | 0 | 75/75 | -10 | 1H | 2 | 60 | 25 to 74 (49.5 Avg) |

> **自动词缀（Automod）**：+35% Piercing Attack Tinkering Points: (25 to 35) ／ +5% Piercing Attack / +10% Piercing Attack / +15% Piercing Attack / +20% Piercing Attack / +25% Piercing Attack / Tinkering Points: (25 to 35)

### Spear（21 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Spear | `spr` | `items_weapon_spear_spear` | 普通 | 3 to 15 | 9.0 Avg | 4 | 0 | — | 20 | 3 | 0 | 100/0 | -10 | 2H | 5 | 60 |
| Trident | `tri` | `items_weapon_spear_trident` | 普通 | 9 to 15 | 12.0 Avg | 9 | 0 | 38 | 24 | 4 | 0 | 100/0 | — | 2H | 5 | 60 |
| Brandistock | `brn` | `items_weapon_spear_brandistock` | 普通 | 7 to 17 | 12.0 Avg | 16 | 0 | 40 | 50 | 5 | 0 | 100/0 | -20 | 2H | 5 | 60 |
| Spetum | `spt` | `items_weapon_spear_spetum` | 普通 | 15 to 23 | 19.0 Avg | 21 | 0 | 54 | 35 | 6 | 0 | 100/0 | — | 2H | 5 | 60 |
| Pike | `pik` | `items_weapon_spear_pike` | 普通 | 14 to 63 | 38.5 Avg | 30 | 0 | 60 | 45 | 6 | 0 | 100/0 | 20 | 2H | 5 | 60 |
| War Spear | `9sr` | `items_weapon_spear_spear` | 扩展 | 14 to 41 | 27.5 Avg | 31 | 21 | 25 | 25 | 4 | 0 | 100/0 | -10 | 2H | 5 | 60 |
| Fuscina | `9tr` | `items_weapon_spear_trident` | 扩展 | 23 to 41 | 32.0 Avg | 35 | 24 | 77 | 25 | 5 | 0 | 100/0 | — | 2H | 5 | 60 |
| War Fork | `9br` | `items_weapon_spear_brandistock` | 扩展 | 20 to 44 | 32.0 Avg | 41 | 25 | 80 | 95 | 6 | 0 | 100/0 | -20 | 2H | 5 | 60 |
| Yari | `9st` | `items_weapon_spear_spetum` | 扩展 | 33 to 63 | 48.0 Avg | 46 | 25 | 101 | — | 6 | 0 | 100/0 | — | 2H | 5 | 60 |
| Lance | `9p9` | `items_weapon_spear_pike` | 扩展 | 31 to 118 | 74.5 Avg | 55 | 25 | 110 | 88 | 6 | 0 | 100/0 | 20 | 2H | 5 | 60 |

#### Spear（21 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Guisarme | `0sr` | `items_weapon_spear_spear` | 精英 | 69 to 170 | 119.5 Avg | 58 | 43 | 135 | 100 | 5 | 0 | 100/0 | -10 | 2H | 5 | 60 |
| Grapnel | `0tr` | `items_weapon_spear_trident` | 精英 | 64 to 186 | 125.0 Avg | 61 | 49 | 148 | 97 | 6 | 0 | 100/0 | — | 2H | 5 | 60 |
| Dragon Spear | `0br` | `items_weapon_spear_brandistock` | 精英 | 73 to 155 | 114.0 Avg | 66 | 52 | 132 | 134 | 6 | 0 | 100/0 | -20 | 2H | 5 | 60 |
| Ranseur | `0st` | `items_weapon_spear_spetum` | 精英 | 67 to 189 | 128.0 Avg | 71 | 55 | 145 | 114 | 6 | 0 | 100/0 | — | 2H | 5 | 60 |
| Impaler | `0p0` | `items_weapon_spear_pike` | 精英 | 74 to 203 | 138.5 Avg | 80 | 66 | 165 | 106 | 6 | 0 | 100/0 | 20 | 2H | 5 | 60 |
| Hyperion Spear | `7sr` | `items_weapon_spear_spear` | 精英 | 69 to 170 | 119.5 Avg | 58 | 43 | 135 | 100 | 3 | 0 | 100/0 | -10 | 2H | 5 | 60 |
| Stygian Pike | `7tr` | `items_weapon_spear_trident` | 精英 | 64 to 186 | 125.0 Avg | 61 | 49 | 148 | 97 | 4 | 0 | 100/0 | 10 | 2H | 5 | 60 |
| Mancatcher | `7br` | `items_weapon_spear_brandistock` | 精英 | 73 to 155 | 114.0 Avg | 66 | 55 | 132 | 134 | 5 | 0 | 100/0 | -20 | 2H | 5 | 60 |
| Ghost Spear | `7st` | `items_weapon_spear_spetum` | 精英 | 67 to 189 | 128.0 Avg | 71 | 60 | 145 | 114 | 6 | 0 | 100/0 | — | 2H | 5 | 60 |
| War Pike | `7p7` | `items_weapon_spear_pike` | 精英 | 74 to 203 | 138.5 Avg | 80 | 66 | 165 | 106 | 6 | 0 | 100/0 | 20 | 2H | 5 | 60 |

#### Spear（21 件）（表3）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mythical Impaler | `m48` | `items_weapon_spear_pike` | 神话 | 81 to 224 | 152.5 Avg | 96 | 69 | 165 | 106 | 6 | 0 | 100/0 | 20 | 2H | 6 | 60 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Knife（19 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dagger | `dgr` | `items_weapon_knife_dagger` | 普通 | 1 to 9 | 5.0 Avg | 3 | 0 | — | — | 2 | 0 | 100/50 | -20 | 1H | 60 | Warlock |
| Dirk | `dir` | `items_weapon_knife_dirk` | 普通 | 3 to 9 | 6.0 Avg | 9 | 0 | — | 25 | 2 | 0 | 100/50 | 0 | 1H | 60 | Warlock |
| Kris | `kri` | `items_weapon_knife_kriss` | 普通 | 2 to 11 | 6.5 Avg | 17 | 0 | — | 45 | 3 | 0 | 100/50 | -30 | 1H | 60 | Warlock |
| Blade | `bld` | `items_weapon_knife_blade` | 普通 | 4 to 15 | 9.5 Avg | 23 | 0 | 35 | 51 | 2 | 0 | 100/50 | -10 | 1H | 60 | Warlock |
| Decoy Gidbinn | `d33` | `items_weapon_knife_decoy_dagger` | 普通 | 1 to 9 | 5.0 Avg | 0 | 0 | 15 | 20 | — | 0 | 100/0 | -20 | 1H | 60 | Warlock |
| The Gidbinn | `g33` | `items_weapon_knife_gidbinn` | 普通 | 1 to 9 | 5.0 Avg | 0 | 0 | 15 | 25 | — | 0 | 100/0 | -20 | 1H | 60 | Warlock |
| Poignard | `9dg` | `items_weapon_knife_dagger` | 扩展 | 8 to 20 | 14.0 Avg | 30 | 21 | 25 | — | 2 | 0 | 100/50 | -20 | 1H | 60 | Warlock |
| Rondel | `9di` | `items_weapon_knife_dirk` | 扩展 | 12 to 28 | 20.0 Avg | 35 | 24 | 25 | 58 | 2 | 0 | 100/50 | 0 | 1H | 60 | Warlock |
| Cinquedeas | `9kr` | `items_weapon_knife_kriss` | 扩展 | 17 to 33 | 25.0 Avg | 42 | 25 | 25 | 88 | 3 | 0 | 100/50 | -30 | 1H | 60 | Warlock |
| Stiletto | `9bl` | `items_weapon_knife_blade` | 扩展 | 21 to 38 | 29.5 Avg | 48 | 25 | 47 | 97 | 2 | 0 | 100/50 | -10 | 1H | 60 | Warlock |

#### Knife（19 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Carved Bone | `0dg` | `items_weapon_knife_dagger` | 精英 | 30 to 62 | 46.0 Avg | 57 | 43 | 38 | 75 | 2 | 0 | 100/50 | -20 | 1H | 60 | Warlock |
| Mithral Knife | `0di` | `items_weapon_knife_dirk` | 精英 | 42 to 64 | 53.0 Avg | 61 | 52 | 55 | 98 | 2 | 0 | 100/50 | 0 | 1H | 70 | Warlock |
| Fang Knife | `0kr` | `items_weapon_knife_kriss` | 精英 | 27 to 64 | 45.5 Avg | 67 | 62 | 42 | 86 | 3 | 0 | 100/50 | -30 | 1H | 60 | Warlock |
| Ancient Spike | `0bl` | `items_weapon_knife_blade` | 精英 | 41 to 61 | 51.0 Avg | 73 | 66 | 65 | 67 | 3 | 0 | 100/50 | -10 | 1H | 62 | Warlock |
| Bone Knife | `7dg` | `items_weapon_knife_dagger` | 精英 | 30 to 62 | 46.0 Avg | 57 | 43 | 38 | 75 | 2 | 0 | 100/50 | -20 | 1H | 60 | Warlock |
| Mithril Point | `7di` | `items_weapon_knife_dirk` | 精英 | 42 to 64 | 53.0 Avg | 61 | 52 | 55 | 98 | 2 | 0 | 100/50 | 0 | 1H | 70 | Warlock |
| Fanged Knife | `7kr` | `items_weapon_knife_kriss` | 精英 | 27 to 64 | 45.5 Avg | 67 | 62 | 42 | 86 | 3 | 0 | 100/50 | -30 | 1H | 60 | Warlock |
| Legend Spike | `7bl` | `items_weapon_knife_blade` | 精英 | 41 to 61 | 51.0 Avg | 73 | 66 | 65 | 67 | 2 | 0 | 100/50 | -10 | 1H | 62 | Warlock |
| Mythical Ancient Spike | `m47` | `items_weapon_knife_blade` | 神话 | 45 to 68 | 56.5 Avg | 96 | 69 | 65 | 67 | 3 | 0 | 100/50 | -10 | 1H | 62 | Warlock |

> **自动词缀（Automod）**：Adds 120 Poison Damage to Attacks over 2 Seconds +(12 to 18)% to Poison Spell Damage Tinkering Points: (25 to 35) ／ Tinkering Points: (25 to 35)

### Orb（19 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Eagle Orb | `ob1` | `items_weapon_orb_eagle_orb` | 普通 | 1 to 9 | 5.0 Avg | 1 | 0 | 2 | 1 | 100/75 | -10 | 1H | — | 60 | Sorceress |
| Sacred Globe | `ob2` | `items_weapon_orb_sacred_globe` | 普通 | 3 to 8 | 5.5 Avg | 8 | 0 | 2 | 1 | 100/75 | -10 | 1H | — | 60 | Sorceress |
| Clasped Orb | `ob4` | `items_weapon_orb_clasped_orb` | 普通 | 5 to 12 | 8.5 Avg | 17 | 13 | 2 | 1 | 100/0 | — | 1H | — | 60 | Sorceress |
| Jared's Stone | `ob5` | `items_weapon_orb_dragon_stone` | 普通 | 8 to 18 | 13.0 Avg | 24 | 18 | 3 | 1 | 100/0 | 10 | 1H | 2 | 65 | Sorceress |
| Smoked Sphere | `ob3` | `items_weapon_orb_smoked_sphere` | 普通 | 4 to 10 | 7.0 Avg | 12 | 8 | 2 | 1 | 100/0 | -10 | 1H | — | 60 | Sorceress |
| Glowing Orb | `ob6` | `items_weapon_orb_eagle_orb` | 扩展 | 10 to 23 | 16.5 Avg | 29 | 24 | 2 | 1 | 100/0 | -10 | 1H | — | 60 | Sorceress |
| Crystalline Globe | `ob7` | `items_weapon_orb_sacred_globe` | 扩展 | 12 to 28 | 20.0 Avg | 35 | 27 | 2 | 1 | 100/0 | -10 | 1H | — | 60 | Sorceress |
| Sparkling Ball | `ob9` | `items_weapon_orb_clasped_orb` | 扩展 | 15 to 34 | 24.5 Avg | 42 | 34 | 2 | 1 | 100/0 | -10 | 1H | — | 60 | Sorceress |
| Swirling Crystal | `oba` | `items_weapon_orb_dragon_stone` | 扩展 | 20 to 44 | 32.0 Avg | 49 | 37 | 3 | 1 | 100/0 | 10 | 1H | 2 | 65 | Sorceress |
| Cloudy Sphere | `ob8` | `items_weapon_orb_smoked_sphere` | 扩展 | 13 to 31 | 22.0 Avg | 38 | 30 | 2 | 1 | 100/0 | -10 | 1H | — | 60 | Sorceress |

#### Orb（19 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Heavenly Stone | `obb` | `items_weapon_orb_eagle_orb` | 精英 | 39 to 59 | 49.0 Avg | 57 | 44 | 2 | 1 | 100/75 | -10 | 1H | — | 60 | Sorceress |
| Eldritch Orb | `obc` | `items_weapon_orb_sacred_globe` | 精英 | 36 to 63 | 49.5 Avg | 62 | 50 | 2 | 1 | 100/75 | -10 | 1H | — | 60 | Sorceress |
| Vortex Orb | `obe` | `items_weapon_orb_clasped_orb` | 精英 | 28 to 80 | 54.0 Avg | 67 | 63 | 2 | 1 | 100/75 | 10 | 1H | — | 60 | Sorceress |
| Dimensional Shard | `obf` | `items_weapon_orb_dragon_stone` | 精英 | 46 to 68 | 57.0 Avg | 74 | 66 | 3 | 1 | 100/75 | 10 | 1H | 2 | 65 | Sorceress |
| Demon Heart | `obd` | `items_weapon_orb_smoked_sphere` | 精英 | 39 to 67 | 53.0 Avg | 64 | 56 | 2 | 1 | 100/75 | — | 1H | — | 60 | Sorceress |
| Swirling Crystal | `q83` | `items_weapon_orb_dragon_stone` | 扩展 | 18 to 42 | 30.0 Avg | 49 | 37 | 3 | 1 | 100/0 | 10 | 1H | 2 | 65 | Sorceress |
| Eldritch Orb | `q84` | `items_weapon_orb_sacred_globe` | 精英 | 36 to 63 | 49.5 Avg | 62 | 50 | 2 | 1 | 100/0 | -10 | 1H | — | 60 | Sorceress |
| Dimensional Shard | `q85` | `items_weapon_orb_dragon_stone` | 精英 | 46 to 68 | 57.0 Avg | 74 | 66 | 3 | 1 | 100/0 | 10 | 1H | 2 | 65 | Sorceress |
| Mythical Dimensional Shard | `m07` | `items_weapon_orb_dragon_stone` | 神话 | 46 to 68 | 57.0 Avg | 96 | 66 | 3 | 1 | 100/75 | 10 | 1H | 2 | 68 | Sorceress |

> **自动词缀（Automod）**：+(1 to 5) to Life / +(6 to 10) to Life / +(11 to 20) to Life / +(21 to 30) to Life / +(31 to 40) to Life / +(41 to 60) to Life / +(1 to 5) to Mana / +(5 to 10) to Mana / +(11 to 20) to Mana / +(21 to 30) to Mana / +(31 to 40) to Mana / +(41 to 60) to Mana / +(61 to 80) to Mana / Tinkering Points: (25 to 35) ／ +(80 to 100) to Mana Tinkering Points: (25 to 35)

### Scepter（19 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Scepter | `scp` | `items_weapon_scepter_scepter` | 普通 | 6 to 11 | 8.5 Avg | 4 | 0 | 25 | — | 2 | 0 | 100/0 | — | 1H | 2 | 65 | Paladin |
| Grand Scepter | `gsc` | `items_weapon_scepter_grand_scepter` | 普通 | 8 to 18 | 13.0 Avg | 15 | 0 | 37 | — | 3 | 0 | 100/0 | 10 | 1H | 2 | 75 | Paladin |
| War Scepter | `wsp` | `items_weapon_scepter_war_scepter` | 普通 | 10 to 17 | 13.5 Avg | 21 | 0 | 55 | — | 6 | 0 | 100/0 | -10 | 1H | 2 | 85 | Paladin |
| Great Scepter | `gsp` | `items_weapon_scepter_great_scepter` | 普通 | 11 to 18 | 14.5 Avg | 27 | 0 | 50 | 20 | 5 | 0 | 100/0 | -10 | 1H | 2 | 85 | Paladin |
| Rune Scepter | `9sc` | `items_weapon_scepter_scepter` | 扩展 | 15 to 26 | 20.5 Avg | 31 | 21 | 58 | — | 3 | 0 | 100/0 | — | 1H | 2 | 65 | Paladin |
| Holy Water Sprinkler | `9qs` | `items_weapon_scepter_grand_scepter` | 扩展 | 16 to 38 | 27.0 Avg | 40 | 25 | 76 | — | 3 | 0 | 100/0 | 10 | 1H | 2 | 75 | Paladin |
| Divine Scepter | `9ws` | `items_weapon_scepter_war_scepter` | 扩展 | 18 to 40 | 29.0 Avg | 46 | 25 | 103 | — | 6 | 0 | 100/0 | -10 | 1H | 2 | 85 | Paladin |
| Consecrated Scepter | `9gp` | `items_weapon_scepter_great_scepter` | 扩展 | 20 to 42 | 31.0 Avg | 52 | 25 | 94 | 38 | 5 | 0 | 100/0 | -10 | 1H | 2 | 85 | Paladin |
| Rune Scepter | `q15` | `items_weapon_scepter_scepter` | 扩展 | 15 to 26 | 20.5 Avg | 31 | 21 | 58 | — | 2 | 0 | 100/0 | — | 1H | 2 | 65 | Paladin |
| Celestial Scepter | `5sc` | `items_weapon_scepter_scepter` | 精英 | 41 to 64 | 52.5 Avg | 56 | 46 | 108 | 65 | 3 | 0 | 100/0 | — | 1H | 2 | 65 | Paladin |

#### Scepter（19 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Holy Scepter | `0qs` | `items_weapon_scepter_grand_scepter` | 精英 | 46 to 67 | 56.5 Avg | 65 | 57 | 125 | 69 | 3 | 0 | 100/0 | 10 | 1H | 2 | 75 | Paladin |
| Blessed Scepter | `0ws` | `items_weapon_scepter_war_scepter` | 精英 | 41 to 61 | 51.0 Avg | 71 | 66 | 155 | 70 | 6 | 0 | 100/75 | -10 | 1H | 2 | 85 | Paladin |
| Seraphic Scepter | `0gp` | `items_weapon_scepter_great_scepter` | 精英 | 38 to 58 | 48.0 Avg | 77 | 52 | 140 | 56 | 5 | 0 | 100/0 | -10 | 1H | 2 | 85 | Paladin |
| Mighty Scepter | `7sc` | `items_weapon_scepter_scepter` | 精英 | 41 to 64 | 52.5 Avg | 56 | 46 | 108 | 65 | 2 | 0 | 100/75 | -10 | 1H | 2 | 65 | Paladin |
| Seraph Rod | `7qs` | `items_weapon_scepter_grand_scepter` | 精英 | 46 to 67 | 56.5 Avg | 65 | 57 | 125 | 69 | 3 | 0 | 100/75 | 10 | 1H | 2 | 75 | Paladin |
| Caduceus | `7ws` | `items_weapon_scepter_war_scepter` | 精英 | 41 to 61 | 51.0 Avg | 71 | 66 | 155 | 70 | 5 | 0 | 100/0 | -10 | 1H | 2 | 85 | Paladin |
| Mythical Celestial Scepter | `m17` | `items_weapon_scepter_scepter` | 神话 | 45 to 70 | 57.5 Avg | 96 | 49 | 108 | 65 | 3 | 0 | 100/0 | — | 1H | 2 | 65 | Paladin |
| Mythical Seraphic Scepter | `m12` | `items_weapon_scepter_great_scepter` | 神话 | 42 to 64 | 53.0 Avg | 96 | 55 | 140 | 56 | 6 | 0 | 100/0 | -10 | 1H | 2 | 85 | Paladin |
| Mythical Blessed Scepter | `m42` | `items_weapon_scepter_war_scepter` | 神话 | 45 to 68 | 56.5 Avg | 96 | 69 | 155 | 70 | 6 | 0 | 100/75 | -10 | 1H | 3 | 85 | Paladin |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Wand（18 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Wand | `wnd` | `items_weapon_wand_wand` | 普通 | 1 to 9 | 5.0 Avg | 3 | 0 | — | — | 2 | 1 | 100/0 | — | 1H | 60 | Necromancer |
| Yew Wand | `ywn` | `items_weapon_wand_yew_wand` | 普通 | 1 to 9 | 5.0 Avg | 12 | 0 | — | — | 2 | 1 | 100/0 | 10 | 1H | 60 | Necromancer |
| Bone Wand | `bwn` | `items_weapon_wand_bone_wand` | 普通 | 1 to 9 | 5.0 Avg | 18 | 0 | — | — | 2 | 1 | 100/0 | -20 | 1H | 60 | Necromancer |
| Grim Wand | `gwn` | `items_weapon_wand_grim_wand` | 普通 | 5 to 11 | 8.0 Avg | 26 | 0 | — | — | 2 | 1 | 100/0 | -10 | 1H | 60 | Necromancer |
| Burnt Wand | `9wn` | `items_weapon_wand_wand` | 扩展 | 10 to 20 | 15.0 Avg | 30 | 21 | 25 | — | 3 | 1 | 100/0 | — | 1H | 60 | Necromancer |
| Petrified Wand | `9yw` | `items_weapon_wand_yew_wand` | 扩展 | 10 to 26 | 18.0 Avg | 38 | 25 | 25 | — | 3 | 1 | 100/0 | 10 | 1H | 60 | Necromancer |
| Tomb Wand | `9bw` | `items_weapon_wand_bone_wand` | 扩展 | 12 to 24 | 18.0 Avg | 43 | 25 | 25 | — | 3 | 1 | 100/0 | -20 | 1H | 60 | Necromancer |
| Grave Wand | `9gw` | `items_weapon_wand_grim_wand` | 扩展 | 15 to 31 | 23.0 Avg | 51 | 25 | 25 | — | 3 | 1 | 100/0 | -10 | 1H | 60 | Necromancer |
| Sacred Wand | `0wn` | `items_weapon_wand_wand` | 精英 | 39 to 65 | 52.0 Avg | 57 | 42 | 25 | 15 | 3 | 1 | 100/50 | -30 | 1H | 60 | Necromancer |
| Sepulcher Wand | `0yw` | `items_weapon_wand_yew_wand` | 精英 | 43 to 68 | 55.5 Avg | 64 | 48 | 25 | 15 | 3 | 1 | 100/75 | 10 | 1H | 60 | Necromancer |

#### Wand（18 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Callous Wand | `0bw` | `items_weapon_wand_bone_wand` | 精英 | 38 to 57 | 47.5 Avg | 68 | 56 | 25 | 15 | 3 | 1 | 100/75 | -20 | 1H | 60 | Necromancer |
| Demonic Wand | `0gw` | `items_weapon_wand_grim_wand` | 精英 | 40 to 62 | 51.0 Avg | 76 | 64 | 25 | 15 | 3 | 1 | 100/75 | -10 | 1H | 60 | Necromancer |
| Polished Wand | `7wn` | `items_weapon_wand_wand` | 精英 | 39 to 65 | 52.0 Avg | 57 | 42 | 25 | 15 | 3 | 1 | 100/0 | -10 | 1H | 60 | Necromancer |
| Ghost Wand | `7yw` | `items_weapon_wand_yew_wand` | 精英 | 43 to 68 | 55.5 Avg | 64 | 48 | 25 | 15 | 3 | 1 | 100/0 | 10 | 1H | 60 | Necromancer |
| Lich Wand | `7bw` | `items_weapon_wand_bone_wand` | 精英 | 38 to 57 | 47.5 Avg | 68 | 56 | 25 | 15 | 3 | 1 | 100/0 | -20 | 1H | 60 | Necromancer |
| Unearthed Wand | `7gw` | `items_weapon_wand_grim_wand` | 精英 | 40 to 62 | 51.0 Avg | 76 | 64 | 25 | 15 | 3 | 1 | 100/0 | -10 | 1H | 60 | Necromancer |
| Mythical Sepulcher Wand | `m23` | `items_weapon_wand_yew_wand` | 神话 | 47 to 75 | 61.0 Avg | 96 | 51 | 25 | 15 | 3 | 1 | 100/75 | 10 | 1H | 60 | Necromancer |
| Mythical Demonic Wand | `m04` | `items_weapon_wand_grim_wand` | 神话 | 40 to 62 | 51.0 Avg | 96 | 67 | 25 | 15 | 3 | 1 | 100/75 | -10 | 1H | 60 | Necromancer |

> **自动词缀（Automod）**：+(5 to 10)% to Summon Damage Tinkering Points: (25 to 35) ／ Tinkering Points: (25 to 35)

### Hammer（17 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| War Hammer | `whm` | `items_weapon_hammer_war_hammer` | 普通 | 19 to 29 | 24.0 Avg | 28 | 0 | 53 | — | 5 | 0 | 110/0 | 20 | 1H | 2 | 70 |
| Maul | `mau` | `items_weapon_hammer_maul` | 普通 | 30 to 43 | 36.5 Avg | 23 | 0 | 69 | — | 6 | 0 | 120/0 | 10 | 2H | 4 | 75 |
| Great Maul | `gma` | `items_weapon_hammer_great_maul` | 普通 | 38 to 58 | 48.0 Avg | 32 | 0 | 99 | — | 6 | 0 | 120/0 | 20 | 2H | 4 | 75 |
| Horadric Malus | `hdm` | `items_weapon_hammer_horadric_malus` | 普通 | 6 to 15 | 10.5 Avg | 0 | 0 | 15 | 15 | — | 0 | 100/0 | 20 | 1H | — | 70 |
| Hell Forge Hammer | `hfh` | `items_weapon_hammer_hellforge_hammer` | 普通 | 6 to 15 | 10.5 Avg | 0 | 0 | — | — | 5 | 0 | 100/0 | — | 1H | 1 | 70 |
| Battle Hammer | `9wh` | `items_weapon_hammer_war_hammer` | 扩展 | 37 to 60 | 48.5 Avg | 53 | 25 | 100 | — | 5 | 0 | 110/0 | 20 | 1H | 2 | 70 |
| War Club | `9m9` | `items_weapon_hammer_maul` | 扩展 | 57 to 82 | 69.5 Avg | 48 | 25 | 124 | — | 6 | 0 | 120/0 | 10 | 2H | 4 | 75 |
| Martel de Fer | `9gm` | `items_weapon_hammer_great_maul` | 扩展 | 65 to 103 | 84.0 Avg | 57 | 25 | 169 | — | 6 | 0 | 120/0 | 20 | 2H | 4 | 75 |
| Military Hammer | `0wh` | `items_weapon_hammer_war_hammer` | 精英 | 49 to 71 | 60.0 Avg | 78 | 61 | 189 | 15 | 5 | 0 | 110/0 | 20 | 1H | 2 | 80 |
| Ancient Maul | `0m0` | `items_weapon_hammer_maul` | 精英 | 105 to 160 | 132.5 Avg | 73 | 51 | 225 | 15 | 6 | 0 | 120/0 | 10 | 2H | 4 | 75 |

#### Hammer（17 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Titan's Maul | `0gm` | `items_weapon_hammer_great_maul` | 精英 | 108 to 169 | 138.5 Avg | 82 | 65 | 253 | 15 | 6 | 0 | 120/0 | 20 | 2H | 4 | 75 |
| Legendary Mallet | `7wh` | `items_weapon_hammer_war_hammer` | 精英 | 49 to 71 | 60.0 Avg | 78 | 61 | 189 | 15 | 5 | 0 | 110/0 | 20 | 1H | 2 | 80 |
| Ogre Maul | `7m7` | `items_weapon_hammer_maul` | 精英 | 105 to 160 | 132.5 Avg | 73 | 51 | 225 | 15 | 6 | 0 | 120/0 | 10 | 2H | 4 | 75 |
| Thunder Maul | `7gm` | `items_weapon_hammer_great_maul` | 精英 | 108 to 169 | 138.5 Avg | 82 | 65 | 253 | 15 | 6 | 0 | 120/0 | 20 | 2H | 4 | 75 |
| Mythical Ancient Maul | `m45` | `items_weapon_hammer_maul` | 神话 | 115 to 176 | 145.5 Avg | 96 | 54 | 225 | 15 | 6 | 0 | 120/0 | 10 | 2H | 5 | 75 |
| Mythical Military Hammer | `m44` | `items_weapon_hammer_war_hammer` | 神话 | 54 to 78 | 66.0 Avg | 96 | 64 | 189 | 15 | 6 | 0 | 110/0 | 20 | 1H | 3 | 80 |
| Mythical Titan's Maul | `m03` | `items_weapon_hammer_great_maul` | 神话 | 118 to 186 | 152.0 Avg | 96 | 68 | 253 | 15 | 6 | 0 | 120/0 | 20 | 2H | 5 | 75 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Hand to Hand 2（14 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hand Scythe | `9cs` | `items_weapon_h2h_hatchet_hands` | 扩展 | 18 to 39 | 28.5 Avg | 40 | 30 | 73 | 73 | 3 | 0 | 75/75 | -10 | 1H | 2 | 87 | Assassin |
| Greater Claws | `9lw` | `items_weapon_h2h_claws` | 扩展 | 20 to 39 | 29.5 Avg | 43 | 33 | 76 | 76 | 3 | 0 | 75/75 | -20 | 1H | 2 | 67 | Assassin |
| Greater Talons | `9tw` | `items_weapon_h2h_claws` | 扩展 | 23 to 37 | 30.0 Avg | 46 | 37 | 79 | 79 | 3 | 0 | 75/75 | -30 | 1H | 2 | 84 | Assassin |
| Scissors Quhab | `9qr` | `items_weapon_h2h_scissors_katar` | 扩展 | 21 to 42 | 31.5 Avg | 49 | 40 | 82 | 82 | 3 | 0 | 75/75 | -10 | 1H | 2 | 83 | Assassin |
| Suwayyah | `7ar` | `items_weapon_h2h_katar` | 精英 | 41 to 63 | 52.0 Avg | 55 | 44 | 99 | 99 | 3 | 0 | 75/75 | — | 1H | 2 | 63 | Assassin |
| Wrist Sword | `7wb` | `items_weapon_h2h_katar` | 精英 | 39 to 60 | 49.5 Avg | 61 | 46 | 105 | 105 | 3 | 0 | 75/75 | -10 | 1H | 2 | 71 | Assassin |
| War Fist | `7xf` | `items_weapon_h2h_hatchet_hands` | 精英 | 43 to 63 | 53.0 Avg | 62 | 51 | 108 | 108 | 3 | 0 | 75/75 | 0 | 1H | 2 | 79 | Assassin |
| Battle Cestus | `7cs` | `items_weapon_h2h_hatchet_hands` | 精英 | 40 to 60 | 50.0 Avg | 65 | 54 | 110 | 110 | 3 | 0 | 75/75 | -10 | 1H | 2 | 87 | Assassin |
| Feral Claws | `7lw` | `items_weapon_h2h_claws` | 精英 | 31 to 64 | 47.5 Avg | 68 | 58 | 113 | 113 | 3 | 0 | 75/75 | -20 | 1H | 2 | 67 | Assassin |
| Runic Talons | `7tw` | `items_weapon_h2h_claws` | 精英 | 34 to 58 | 46.0 Avg | 71 | 60 | 115 | 115 | 3 | 0 | 75/75 | -30 | 1H | 2 | 84 | Assassin |

#### Hand to Hand 2（14 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Scissors Suwayyah | `7qr` | `items_weapon_h2h_scissors_katar` | 精英 | 40 to 62 | 51.0 Avg | 74 | 64 | 118 | 118 | 3 | 0 | 75/75 | -10 | 1H | 2 | 83 | Assassin |
| Battle Cestus | `q75` | `items_weapon_h2h_hatchet_hands` | 精英 | 40 to 60 | 50.0 Avg | 65 | 54 | 110 | 110 | 2 | 0 | 75/75 | -10 | 1H | 2 | 87 | Assassin |
| Mythical Runic Talons | `m58` | `items_weapon_h2h_claws` | 神话 | 37 to 64 | 50.5 Avg | 96 | 63 | 115 | 115 | 3 | 0 | 75/75 | -30 | 1H | 2 | 84 | Assassin |
| Mythical Scissors Suwayyah | `m13` | `items_weapon_h2h_scissors_katar` | 神话 | 44 to 68 | 56.0 Avg | 96 | 67 | 118 | 118 | 3 | 0 | 75/75 | -10 | 1H | 2 | 83 | Assassin |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Mace（13 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mace | `mac` | `items_weapon_mace_mace` | 普通 | 3 to 10 | 6.5 Avg | 8 | 0 | 27 | — | 2 | 0 | 100/0 | — | 1H | 2 | 75 |
| Morning Star | `mst` | `items_weapon_mace_morning_star` | 普通 | 7 to 16 | 11.5 Avg | 13 | 0 | 36 | — | 3 | 0 | 100/0 | 10 | 1H | 2 | 87 |
| Flail | `fla` | `items_weapon_mace_flail` | 普通 | 1 to 21 | 11.0 Avg | 19 | 0 | 41 | 35 | 5 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Flanged Mace | `9ma` | `items_weapon_mace_mace` | 扩展 | 17 to 25 | 21.0 Avg | 34 | 23 | 61 | — | 2 | 0 | 100/0 | — | 1H | 2 | 75 |
| Jagged Star | `9mt` | `items_weapon_mace_morning_star` | 扩展 | 22 to 33 | 27.5 Avg | 38 | 25 | 74 | — | 3 | 0 | 100/0 | 10 | 1H | 2 | 87 |
| Knout | `9fl` | `items_weapon_mace_flail` | 扩展 | 2 to 50 | 26.0 Avg | 44 | 25 | 82 | 73 | 5 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Arcane Mace | `0ma` | `items_weapon_mace_mace` | 精英 | 43 to 63 | 53.0 Avg | 60 | 47 | 145 | 46 | 3 | 0 | 100/75 | -30 | 1H | 2 | 75 |
| Serrated Star | `0mt` | `items_weapon_mace_morning_star` | 精英 | 44 to 68 | 56.0 Avg | 63 | 52 | 153 | 44 | 3 | 0 | 100/0 | 10 | 1H | 2 | 87 |
| Dire Flail | `0fl` | `items_weapon_mace_flail` | 精英 | 25 to 74 | 49.5 Avg | 69 | 57 | 125 | 77 | 5 | 0 | 100/0 | -10 | 1H | 2 | 80 |
| Reinforced Mace | `7ma` | `items_weapon_mace_mace` | 精英 | 43 to 63 | 53.0 Avg | 60 | 47 | 145 | 46 | 2 | 0 | 100/75 | -10 | 1H | 2 | 75 |

#### Mace（13 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Devil Star | `7mt` | `items_weapon_mace_morning_star` | 精英 | 44 to 68 | 56.0 Avg | 63 | 52 | 153 | 44 | 3 | 0 | 100/0 | 10 | 1H | 2 | 87 |
| Scourge | `7fl` | `items_weapon_mace_flail` | 精英 | 25 to 74 | 49.5 Avg | 69 | 57 | 125 | 77 | 5 | 0 | 100/0 | -10 | 1H | 2 | 80 |
| Mythical Dire Flail | `m43` | `items_weapon_mace_flail` | 神话 | 27 to 82 | 54.5 Avg | 96 | 60 | 125 | 77 | 6 | 0 | 100/0 | -10 | 1H | 3 | 80 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Amazon Bow（12 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Precision Bow | `apb` | `items_weapon_bow_pullspite` | 普通 | 5 to 27 | 16.0 Avg | 33 | 0 | 35 | 65 | 4 | 0 | 0/75 | — | 2H |
| Stag Bow | `am1` | `items_weapon_bow_stag_bow` | 普通 | 7 to 12 | 9.5 Avg | 18 | 14 | 30 | 45 | 5 | 0 | 0/75 | -10 | 2H |
| Reflex Bow | `am2` | `items_weapon_bow_reflex_bow` | 普通 | 9 to 19 | 14.0 Avg | 27 | 20 | 35 | 60 | 6 | 0 | 0/75 | 10 | 2H |
| Tuigan Bow | `9pb` | `items_weapon_bow_pullspite` | 扩展 | 12 to 60 | 36.0 Avg | 58 | 25 | 60 | 130 | 6 | 0 | 0/75 | — | 2H |
| Ashwood Bow | `am6` | `items_weapon_bow_stag_bow` | 扩展 | 18 to 31 | 24.5 Avg | 43 | 29 | 56 | 77 | 5 | 0 | 0/75 | -10 | 2H |
| Ceremonial Bow | `am7` | `items_weapon_bow_reflex_bow` | 扩展 | 21 to 43 | 32.0 Avg | 52 | 35 | 73 | 110 | 6 | 0 | 0/75 | 10 | 2H |
| Elven Bow | `0pb` | `items_weapon_bow_pullspite` | 精英 | 26 to 78 | 52.0 Avg | 83 | 66 | 60 | 180 | 6 | 0 | 0/75 | — | 2H |
| Matriarchal Bow | `amb` | `items_weapon_bow_stag_bow` | 精英 | 34 to 62 | 48.0 Avg | 68 | 46 | 87 | 187 | 5 | 0 | 0/75 | -10 | 2H |
| Grand Matron Bow | `amc` | `items_weapon_bow_reflex_bow` | 精英 | 27 to 80 | 53.5 Avg | 77 | 58 | 108 | 152 | 6 | 0 | 0/75 | 10 | 2H |
| Mythical Matriarchal Bow | `m53` | `items_weapon_bow_stag_bow` | 神话 | 38 to 68 | 53.0 Avg | 96 | 49 | 87 | 187 | 6 | 0 | 0/75 | -10 | 2H |

#### Amazon Bow（12 件）（表2）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mythical Grand Matron Bow | `m54` | `items_weapon_bow_reflex_bow` | 神话 | 30 to 88 | 59.0 Avg | 96 | 61 | 108 | 152 | 6 | 0 | 0/75 | 10 | 2H |
| Mythical Elven Bow | `m55` | `items_weapon_bow_pullspite` | 神话 | 29 to 86 | 57.5 Avg | 96 | 69 | 60 | 180 | 6 | 0 | 0/75 | — | 2H |

> **自动词缀（Automod）**：+(3 to 4) to Bow and Crossbow Skills (Amazon Only) Tinkering Points: (25 to 35) ／ +1 to Bow and Crossbow Skills (Amazon Only) / +2 to Bow and Crossbow Skills (Amazon Only) / +3 to Bow and Crossbow Skills (Amazon Only) / Tinkering Points: (25 to 35)

### Amazon Spear（10 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Maiden Spear | `am3` | `items_weapon_spear_maiden_spear` | 普通 | 18 to 24 | 21.0 Avg | 18 | 14 | 54 | 40 | 6 | 0 | 100/0 | 10 | 2H | 5 | 60 |
| Maiden Pike | `am4` | `items_weapon_spear_maiden_pike` | 普通 | 23 to 55 | 39.0 Avg | 27 | 20 | 63 | 52 | 6 | 0 | 100/0 | 10 | 2H | 5 | 60 |
| Ceremonial Spear | `am8` | `items_weapon_spear_maiden_spear` | 扩展 | 38 to 55 | 46.5 Avg | 43 | 32 | 101 | 80 | 6 | 0 | 100/0 | — | 2H | 5 | 60 |
| Ceremonial Pike | `am9` | `items_weapon_spear_maiden_pike` | 扩展 | 46 to 105 | 75.5 Avg | 52 | 38 | 115 | 98 | 6 | 0 | 100/75 | 20 | 2H | 5 | 60 |
| Matriarchal Spear | `amd` | `items_weapon_spear_maiden_spear` | 精英 | 88 to 154 | 121.0 Avg | 68 | 45 | 114 | 142 | 6 | 0 | 100/75 | -10 | 2H | 5 | 60 |
| Matriarchal Pike | `ame` | `items_weapon_spear_maiden_pike` | 精英 | 70 to 207 | 138.5 Avg | 77 | 60 | 132 | 149 | 6 | 0 | 100/75 | 20 | 2H | 5 | 60 |
| Ceremonial Pike | `q78` | `items_weapon_spear_maiden_spear` | 扩展 | 46 to 105 | 75.5 Avg | 52 | 38 | 115 | 98 | 6 | 0 | 100/0 | 20 | 2H | 5 | 60 |
| Matriarchal Spear | `q81` | `items_weapon_spear_maiden_spear` | 精英 | 88 to 154 | 121.0 Avg | 68 | 45 | 114 | 142 | 6 | 0 | 100/0 | — | 2H | 5 | 60 |
| Mythical Matriarchal Spear | `m56` | `items_weapon_spear_maiden_spear` | 神话 | 97 to 169 | 133.0 Avg | 96 | 48 | 114 | 142 | 6 | 0 | 100/75 | -10 | 2H | 6 | 60 |
| Mythical Matriarchal Pike | `m57` | `items_weapon_spear_maiden_pike` | 神话 | 77 to 228 | 152.5 Avg | 96 | 63 | 132 | 149 | 6 | 0 | 100/75 | 20 | 2H | 6 | 60 |

> **自动词缀（Automod）**：+(3 to 4) to Javelin and Spear Skills (Amazon Only) Tinkering Points: (25 to 35) ／ +1 to Javelin and Spear Skills (Amazon Only) / +2 to Javelin and Spear Skills (Amazon Only) / +3 to Javelin and Spear Skills (Amazon Only) / Tinkering Points: (25 to 35)

### Club（10 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Club | `clb` | `items_weapon_club_club` | 普通 | 1 to 9 | 5.0 Avg | 1 | 0 | — | — | 2 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Spiked Club | `spc` | `items_weapon_club_spiked_club` | 普通 | 4 to 9 | 6.5 Avg | 4 | 0 | — | — | 2 | 0 | 100/0 | -5 | 1H | 2 | 60 |
| Wirt's Leg | `leg` | `items_weapon_club_wirts_leg` | 普通 | 1 to 9 | 5.0 Avg | 0 | 0 | — | — | 3 | 0 | 100/0 | -10 | 1H | 1 | 81 |
| Cudgel | `9cl` | `items_weapon_club_club` | 扩展 | 8 to 23 | 15.5 Avg | 28 | 21 | 25 | — | 2 | 0 | 100/0 | -10 | 1H | 2 | 60 |
| Barbed Club | `9sp` | `items_weapon_club_spiked_club` | 扩展 | 15 to 27 | 21.0 Avg | 31 | 22 | 30 | — | 3 | 0 | 100/0 | -5 | 1H | 2 | 60 |
| Cranium Basher | `0cl` | `items_weapon_club_club` | 精英 | 39 to 58 | 48.5 Avg | 55 | 42 | 88 | 43 | 3 | 0 | 100/0 | -10 | 1H | 2 | 70 |
| Thorned Club | `0sp` | `items_weapon_club_spiked_club` | 精英 | 38 to 63 | 50.5 Avg | 58 | 43 | 133 | 15 | 3 | 0 | 100/75 | -5 | 1H | 2 | 80 |
| Truncheon | `7cl` | `items_weapon_club_club` | 精英 | 39 to 58 | 48.5 Avg | 55 | 42 | 88 | 43 | 2 | 0 | 100/0 | -10 | 1H | 2 | 70 |
| Tyrant Club | `7sp` | `items_weapon_club_spiked_club` | 精英 | 38 to 63 | 50.5 Avg | 58 | 43 | 133 | 15 | 3 | 0 | 100/0 | -5 | 1H | 2 | 80 |
| Mythical Thorned Club | `m41` | `items_weapon_club_spiked_club` | 神话 | 42 to 69 | 55.5 Avg | 96 | 46 | 133 | 15 | 3 | 0 | 100/75 | -5 | 1H | 3 | 80 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Hand to Hand 1（10 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Katar | `ktr` | `items_weapon_h2h_katar` | 普通 | 2 to 9 | 5.5 Avg | 1 | 0 | 20 | 20 | 2 | 0 | 75/75 | 0 | 1H | 2 | 63 | Assassin |
| Wrist Blade | `wrb` | `items_weapon_h2h_katar` | 普通 | 5 to 9 | 7.0 Avg | 9 | 0 | 33 | 33 | 2 | 0 | 75/75 | -10 | 1H | 2 | 67 | Assassin |
| Hatchet Hands | `axf` | `items_weapon_h2h_hatchet_hands` | 普通 | 2 to 15 | 8.5 Avg | 12 | 0 | 37 | 37 | 2 | 0 | 75/75 | 0 | 1H | 2 | 71 | Assassin |
| Cestus | `ces` | `items_weapon_h2h_hatchet_hands` | 普通 | 7 to 15 | 11.0 Avg | 15 | 0 | 42 | 42 | 2 | 0 | 75/75 | -10 | 1H | 2 | 87 | Assassin |
| Claws | `clw` | `items_weapon_h2h_claws` | 普通 | 8 to 15 | 11.5 Avg | 18 | 0 | 46 | 46 | 3 | 0 | 75/75 | -20 | 1H | 2 | 79 | Assassin |
| Blade Talons | `btl` | `items_weapon_h2h_claws` | 普通 | 10 to 14 | 12.0 Avg | 21 | 0 | 50 | 50 | 3 | 0 | 75/75 | -30 | 1H | 2 | 84 | Assassin |
| Scissors Katar | `skr` | `items_weapon_h2h_scissors_katar` | 普通 | 9 to 17 | 13.0 Avg | 24 | 0 | 55 | 55 | 3 | 0 | 75/75 | -10 | 1H | 2 | 83 | Assassin |
| Quhab | `9ar` | `items_weapon_h2h_katar` | 扩展 | 13 to 26 | 19.5 Avg | 28 | 21 | 57 | 57 | 3 | 0 | 75/75 | — | 1H | 2 | 63 | Assassin |
| Wrist Spike | `9wb` | `items_weapon_h2h_katar` | 扩展 | 15 to 29 | 22.0 Avg | 35 | 24 | 66 | 66 | 3 | 0 | 75/75 | -10 | 1H | 2 | 71 | Assassin |
| Fascia | `9xf` | `items_weapon_h2h_hatchet_hands` | 扩展 | 10 to 39 | 24.5 Avg | 37 | 27 | 69 | 69 | 3 | 0 | 75/75 | 0 | 1H | 2 | 79 | Assassin |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Throwing Knife（10 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 耐久 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Throwing Knife | `tkf` | `items_weapon_knife_throwing_knife` | 普通 | 4 to 12 | 8.0 Avg | 4 | 0 | — | 21 | 2 | 0 | 75/75 | — | 1H | 60 | 4 to 12 (8.0 Avg) |
| Balanced Knife | `bkf` | `items_weapon_knife_balanced_knife` | 普通 | 5 to 15 | 10.0 Avg | 17 | 0 | — | 51 | 2 | 0 | 75/75 | -20 | 1H | 60 | 5 to 15 (10.0 Avg) |
| Battle Dart | `9tk` | `items_weapon_knife_throwing_knife` | 扩展 | 11 to 35 | 23.0 Avg | 31 | 21 | 25 | 52 | 2 | 0 | 75/75 | — | 1H | 60 | 11 to 35 (23.0 Avg) |
| War Dart | `9bk` | `items_weapon_knife_balanced_knife` | 扩展 | 15 to 35 | 25.0 Avg | 42 | 25 | 25 | 97 | 2 | 0 | 75/75 | -20 | 1H | 60 | 15 to 35 (25.0 Avg) |
| Throwing Dagger | `0tk` | `items_weapon_knife_throwing_knife` | 精英 | 33 to 61 | 47.0 Avg | 58 | 48 | 48 | 141 | 2 | 0 | 75/75 | — | 1H | 60 | 33 to 61 (47.0 Avg) |
| Balanced Dagger | `0bk` | `items_weapon_knife_balanced_knife` | 精英 | 25 to 60 | 42.5 Avg | 67 | 57 | 45 | 142 | 2 | 0 | 75/75 | -20 | 1H | 60 | 25 to 60 (42.5 Avg) |
| Flying Knife | `7tk` | `items_weapon_knife_throwing_knife` | 精英 | 33 to 61 | 47.0 Avg | 58 | 48 | 48 | 141 | 2 | 0 | 75/75 | -10 | 1H | 60 | 33 to 61 (47.0 Avg) |
| Winged Knife | `7bk` | `items_weapon_knife_balanced_knife` | 精英 | 25 to 60 | 42.5 Avg | 67 | 57 | 45 | 142 | 2 | 0 | 75/75 | -20 | 1H | 60 | 25 to 60 (42.5 Avg) |
| Mythical Balanced Dagger | `m08` | `items_weapon_knife_balanced_knife` | 神话 | 27 to 66 | 46.5 Avg | 96 | 60 | 45 | 142 | 2 | 0 | 75/75 | -20 | 1H | 60 | 27 to 66 (46.5 Avg) |
| Mythical Balanced Dagger | `m27` | `items_weapon_knife_balanced_knife` | 神话 | 28 to 66 | 47.0 Avg | 96 | 60 | 45 | 142 | 2 | 0 | 75/75 | -20 | 1H | 60 | 28 to 66 (47.0 Avg) |

> **自动词缀（Automod）**：+5% Piercing Attack / +10% Piercing Attack / +15% Piercing Attack / +20% Piercing Attack / +25% Piercing Attack / Tinkering Points: (25 to 35)

### Throwing Axe（9 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Throwing Axe | `tax` | `items_weapon_axe_throwing_axe` | 普通 | 6 to 16 | 11.0 Avg | 10 | 0 | — | 25 | 2 | 0 | 75/75 | — | 1H | — | 60 | 6 to 16 (11.0 Avg) |
| Balanced Axe | `bal` | `items_weapon_axe_balanced_axe` | 普通 | 9 to 21 | 15.0 Avg | 21 | 0 | — | 57 | 2 | 0 | 75/75 | -15 | 1H | 2 | 60 | 9 to 21 (15.0 Avg) |
| Francisca | `9ta` | `items_weapon_axe_throwing_axe` | 扩展 | 15 to 39 | 27.0 Avg | 36 | 22 | 25 | 80 | 2 | 0 | 75/75 | 10 | 1H | — | 60 | 15 to 39 (27.0 Avg) |
| Hurlbat | `9b8` | `items_weapon_axe_balanced_axe` | 扩展 | 22 to 38 | 30.0 Avg | 46 | 25 | 25 | 106 | 3 | 0 | 75/75 | -15 | 1H | 2 | 60 | 22 to 38 (30.0 Avg) |
| Throwing Hatchet | `0ta` | `items_weapon_axe_throwing_axe` | 精英 | 40 to 59 | 49.5 Avg | 62 | 42 | 88 | 108 | 2 | 0 | 75/75 | 10 | 1H | — | 60 | 40 to 59 (49.5 Avg) |
| Balanced Hatchet | `0b6` | `items_weapon_axe_balanced_axe` | 精英 | 24 to 62 | 43.0 Avg | 71 | 60 | 96 | 122 | 4 | 0 | 75/75 | -15 | 1H | 2 | 60 | 24 to 62 (43.0 Avg) |
| Flying Axe | `7ta` | `items_weapon_axe_throwing_axe` | 精英 | 40 to 59 | 49.5 Avg | 62 | 42 | 88 | 108 | 2 | 0 | 75/75 | 10 | 1H | — | 60 | 40 to 59 (49.5 Avg) |
| Winged Axe | `7b8` | `items_weapon_axe_balanced_axe` | 精英 | 24 to 62 | 43.0 Avg | 71 | 60 | 96 | 122 | 4 | 0 | 75/75 | -10 | 1H | 2 | 60 | 24 to 62 (43.0 Avg) |
| Mythical Balanced Hatchet | `m26` | `items_weapon_axe_balanced_axe` | 神话 | 26 to 68 | 47.0 Avg | 96 | 63 | 96 | 122 | 4 | 0 | 75/75 | -15 | 1H | 2 | 60 | 26 to 68 (47.0 Avg) |

> **自动词缀（Automod）**：+5% Piercing Attack / +10% Piercing Attack / +15% Piercing Attack / +20% Piercing Attack / +25% Piercing Attack / Tinkering Points: (25 to 35)

### Knuckle（8 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Brass Knuckle | `kkl` | `items_weapon_h2h_brass_knuckle` | 普通 | 10 to 11 | 10.5 Avg | 12 | 0 | 30 | 30 | 3 | 0 | 75/75 | -10 | 1H | — | 60 |
| Battering Arm | `arm` | `items_weapon_h2h_arm` | 普通 | 29 to 30 | 29.5 Avg | 24 | 0 | 45 | 45 | 4 | 0 | 75/75 | — | 2H | 3 | 70 |
| Tekko | `9kl` | `items_weapon_h2h_brass_knuckle` | 扩展 | 25 to 26 | 25.5 Avg | 40 | 25 | 60 | 60 | 3 | 0 | 75/75 | -10 | 1H | — | 60 |
| Rock Buster | `9rm` | `items_weapon_h2h_arm` | 扩展 | 53 to 54 | 53.5 Avg | 50 | 25 | 90 | 90 | 5 | 0 | 75/75 | — | 2H | 3 | 70 |
| Raging Knuckle | `0kl` | `items_weapon_h2h_brass_knuckle` | 精英 | 40 to 59 | 49.5 Avg | 68 | 52 | 90 | 90 | 3 | 0 | 75/75 | -10 | 1H | — | 60 |
| Wrecking Arm | `0rm` | `items_weapon_h2h_arm` | 精英 | 96 to 143 | 119.5 Avg | 76 | 58 | 135 | 135 | 6 | 0 | 75/75 | — | 2H | 3 | 70 |
| Mythical Raging Knuckle | `m51` | `items_weapon_h2h_brass_knuckle` | 神话 | 44 to 65 | 54.5 Avg | 96 | 55 | 90 | 90 | 3 | 0 | 75/75 | -10 | 1H | — | 60 |
| Mythical Wrecking Arm | `m52` | `items_weapon_h2h_arm` | 神话 | 106 to 157 | 131.5 Avg | 96 | 61 | 135 | 135 | 6 | 0 | 75/75 | — | 2H | 4 | 70 |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Necromancer Polearm（8 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Wretched Scythe | `nsy` | `items_weapon_polearm_necroscythe2` | 普通 | 8 to 16 | 12.0 Avg | 10 | 0 | 20 | 25 | 5 | 0 | 100/0 | -20 | 2H | 5 | 80 | Necromancer |
| Soul Hunter | `syn` | `items_weapon_polearm_necroscythe2` | 普通 | 20 to 40 | 30.0 Avg | 33 | 0 | 35 | 35 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 | Necromancer |
| Dire Scythe | `9ns` | `items_weapon_polearm_necroscythe2` | 扩展 | 22 to 45 | 33.5 Avg | 36 | 25 | 45 | 45 | 6 | 0 | 100/0 | -20 | 2H | 5 | 80 | Necromancer |
| Soul Burner | `9sy` | `items_weapon_polearm_necroscythe2` | 扩展 | 44 to 76 | 60.0 Avg | 58 | 25 | 65 | 65 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 | Necromancer |
| Demonic Scythe | `0ns` | `items_weapon_polearm_necroscythe2` | 精英 | 93 to 138 | 115.5 Avg | 62 | 50 | 65 | 65 | 6 | 0 | 100/0 | -20 | 2H | 5 | 80 | Necromancer |
| Soul Destroyer | `0sy` | `items_weapon_polearm_necroscythe2` | 精英 | 86 to 159 | 122.5 Avg | 83 | 66 | 95 | 90 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 | Necromancer |
| Mythical Demonic Scythe | `m59` | `items_weapon_polearm_necroscythe2` | 神话 | 102 to 152 | 127.0 Avg | 96 | 53 | 65 | 65 | 6 | 0 | 100/0 | -20 | 2H | 6 | 80 | Necromancer |
| Mythical Soul Destroyer | `m05` | `items_weapon_polearm_necroscythe2` | 神话 | 95 to 175 | 135.0 Avg | 96 | 69 | 95 | 90 | 6 | 0 | 100/0 | -10 | 2H | 5 | 70 | Necromancer |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Amazon Javelin（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Maiden Javelin | `am5` | `items_weapon_javelin_maiden_javelin` | 普通 | 6 to 22 | 14.0 Avg | 24 | 17 | 33 | 47 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 6 to 22 (14.0 Avg) |
| Ceremonial Javelin | `ama` | `items_weapon_javelin_maiden_javelin` | 扩展 | 14 to 50 | 32.0 Avg | 49 | 26 | 25 | 109 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 14 to 50 (32.0 Avg) |
| Matriarchal Javelin | `amf` | `items_weapon_javelin_maiden_javelin` | 精英 | 25 to 64 | 44.5 Avg | 74 | 48 | 107 | 151 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 25 to 64 (44.5 Avg) |
| Mythical Matriarchal Javelin | `m31` | `items_weapon_javelin_maiden_javelin` | 神话 | 27 to 71 | 49.0 Avg | 96 | 51 | 107 | 151 | 3 | 0 | 75/75 | -10 | 1H | 2 | 60 | 27 to 71 (49.0 Avg) |

> **自动词缀（Automod）**：+(3 to 4) to Javelin and Spear Skills (Amazon Only) Tinkering Points: (25 to 35) ／ +1 to Javelin and Spear Skills (Amazon Only) / +2 to Javelin and Spear Skills (Amazon Only) / +3 to Javelin and Spear Skills (Amazon Only) / Tinkering Points: (25 to 35)

### Assassin 2H Katana（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ninja To | `njt` | `items_weapon_sword_katana` | 普通 | 22 to 42 | 32.0 Avg | 35 | 0 | 15 | 60 | 4 | 0 | 100/50 | -30 | 2H | 4 | 60 | Assassin |
| Wakizashi | `9nj` | `items_weapon_sword_katana` | 扩展 | 47 to 83 | 65.0 Avg | 60 | 40 | 30 | 90 | 5 | 0 | 100/50 | -30 | 2H | 4 | 70 | Assassin |
| Katana | `0nn` | `items_weapon_sword_katana` | 精英 | 88 to 150 | 119.0 Avg | 83 | 64 | 50 | 120 | 6 | 0 | 100/50 | -30 | 2H | 2 | 80 | Assassin |
| Mythical Katana | `m37` | `items_weapon_sword_katana` | 神话 | 97 to 165 | 131.0 Avg | 96 | 67 | 50 | 120 | 6 | 0 | 100/50 | -30 | 2H | 4 | 80 | Assassin |

> **自动词缀（Automod）**：Damage Reduced by (15 to 20) Magic Damage Reduced by (15 to 20) Tinkering Points: (25 to 35) ／ Damage Reduced by (2 to 4) Magic Damage Reduced by (2 to 4) / Damage Reduced by (3 to 6) Magic Damage Reduced by (3 to 6) / Damage Reduced by (4 to 8) Magic Damage Reduced by (4 to 8) / Damage Reduced by (5 to 10) Magic Damage Reduced by (5 to 10) / Damage Reduced by (6 to 12) Magic Damage Reduced by (6 to 12) / Damage Reduced by (7 to 14) Magic Damage Reduced by (7 to 14) / Tinkering Points: (25 to 35)

### Barbarian Javs（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tribal Hatchet | `bts` | `items_weapon_axe_barbarian_taxe` | 普通 | 7 to 29 | 18.0 Avg | 33 | 0 | 60 | 60 | 2 | 0 | 75/75 | -20 | 1H | 2 | 60 | Barbarian | 7 to 29 (18.0 Avg) |
| Highland Hatchet | `9xb` | `items_weapon_axe_barbarian_taxe` | 扩展 | 17 to 47 | 32.0 Avg | 58 | 25 | 90 | 85 | 3 | 0 | 75/75 | -20 | 1H | 2 | 60 | Barbarian | 17 to 47 (32.0 Avg) |
| Arreat's Hatchet | `0xb` | `items_weapon_axe_barbarian_taxe` | 精英 | 29 to 63 | 46.0 Avg | 83 | 63 | 90 | 100 | 4 | 0 | 75/75 | -20 | 1H | 2 | 60 | Barbarian | 29 to 63 (46.0 Avg) |
| Mythical Arreat's Hatchet | `m38` | `items_weapon_axe_barbarian_taxe` | 神话 | 32 to 70 | 51.0 Avg | 96 | 63 | 90 | 100 | 4 | 0 | 75/75 | -20 | 1H | 2 | 60 | Barbarian | 32 to 70 (51.0 Avg) |

> **自动词缀（Automod）**：+5% Piercing Attack / +10% Piercing Attack / +15% Piercing Attack / +20% Piercing Attack / +25% Piercing Attack / Tinkering Points: (25 to 35)

### Druid Club（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Oak Branch | `shc` | `items_weapon_club_druid_club` | 普通 | 5 to 9 | 7.0 Avg | 5 | 0 | 15 | 15 | 3 | 0 | 100/0 | 1H | 2 | 60 | Druid |
| Shaman Wand | `9sh` | `items_weapon_club_druid_club` | 扩展 | 18 to 33 | 25.5 Avg | 30 | 21 | 45 | 30 | 3 | 0 | 100/0 | 1H | 2 | 63 | Druid |
| Shillelagh | `0sh` | `items_weapon_club_druid_club` | 精英 | 44 to 60 | 52.0 Avg | 59 | 42 | 75 | 45 | 3 | 0 | 100/0 | 1H | 2 | 80 | Druid |
| Mythical Shillelagh | `m34` | `items_weapon_club_druid_club` | 神话 | 49 to 66 | 57.5 Avg | 96 | 45 | 75 | 45 | 3 | 0 | 100/0 | 1H | 2 | 80 | Druid |

> **自动词缀（Automod）**：+(80 to 100) to Mana Tinkering Points: (25 to 35) ／ Tinkering Points: (25 to 35)

### Necromancer Dagger（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ritualistic Dagger | `nrd` | `items_weapon_knife_ceremonial_dagger` | 普通 | 10 to 20 | 15.0 Avg | 33 | 0 | 15 | 15 | 2 | 0 | 100/75 | -30 | 1H | 60 | Necromancer |
| Sacrificial Dagger | `9rd` | `items_weapon_knife_ceremonial_dagger` | 扩展 | 22 to 38 | 30.0 Avg | 58 | 25 | 30 | 30 | 3 | 0 | 100/75 | -30 | 1H | 60 | Necromancer |
| Ceremonial Dagger | `0rd` | `items_weapon_knife_ceremonial_dagger` | 精英 | 22 to 72 | 47.0 Avg | 83 | 64 | 50 | 50 | 3 | 0 | 100/75 | -30 | 1H | 60 | Necromancer |
| Mythical Ceremonial Dagger | `m14` | `items_weapon_knife_ceremonial_dagger` | 神话 | 22 to 72 | 47.0 Avg | 96 | 67 | 45 | 45 | 3 | 0 | 100/75 | -30 | 1H | 60 | Necromancer |

> **自动词缀（Automod）**：Adds 150 Poison Damage to Attacks over 2 Seconds +(15 to 20)% to Poison Spell Damage Tinkering Points: (25 to 35) ／ Adds 8 Poison Damage to Attacks over 2 Seconds +(1 to 3)% to Poison Spell Damage / Adds 15 Poison Damage to Attacks over 2 Seconds +(2 to 5)% to Poison Spell Damage / Adds 30 Poison Damage to Attacks over 2 Seconds +(4 to 8)% to Poison Spell Damage / Adds 60 Poison Damage to Attacks over 2 Seconds +(6 to 11)% to Poison Spell Damage / Adds 90 Poison Damage to Attacks over 2 Seconds +(10 to 13)% to Poison Spell Damage / Adds 120 Poison Damage to Attacks over 2 Seconds +(11 to 14)% to Poison Spell Damage / Tinkering Points: (25 to 35)

### Paladin Sword（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 双手 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Blessed Edge | `pbe` | `items_weapon_sword_paladin_sword` | 普通 | 18 to 30 | 24.0 Avg | 33 | 0 | 55 | 39 | 3 | 0 | 100/0 | -10 | 1H | 36 to 60 (48.0 Avg) | 4 | 60 | Paladin |
| Divine Blade | `9be` | `items_weapon_sword_paladin_sword` | 扩展 | 22 to 53 | 37.5 Avg | 58 | 25 | 100 | 75 | 4 | 0 | 100/0 | -10 | 1H | 44 to 106 (75.0 Avg) | 4 | 60 | Paladin |
| Celestial Blade | `0be` | `items_weapon_sword_paladin_sword` | 精英 | 34 to 68 | 51.0 Avg | 83 | 64 | 125 | 75 | 4 | 0 | 100/0 | -10 | 1H | 82 to 164 (123.0 Avg) | 4 | 60 | Paladin |
| Mythical Celestial Sword | `m35` | `items_weapon_sword_paladin_sword` | 神话 | 37 to 75 | 56.0 Avg | 96 | 67 | 125 | 75 | 4 | 0 | 100/0 | -10 | 1H | 89 to 180 (134.5 Avg) | 2 | 60 | Paladin |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Shuriken（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 耐久 | 弹药 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Shuriken | `srk` | `items_weapon_knife_shuriken` | 普通 | 7 to 8 | 7.5 Avg | 19 | 0 | — | 18 | 4 | 0 | 75/75 | -30 | 1H | 60 | 7 to 8 (7.5 Avg) |
| Fūma Shuriken | `fsk` | `items_weapon_knife_shuriken` | 扩展 | 22 to 23 | 22.5 Avg | 45 | 28 | 30 | 55 | 4 | 0 | 75/75 | -30 | 1H | 60 | 22 to 23 (22.5 Avg) |
| Kagekiri | `kgk` | `items_weapon_knife_shuriken` | 精英 | 45 to 46 | 45.5 Avg | 70 | 60 | 55 | 160 | 4 | 0 | 75/75 | -30 | 1H | 60 | 45 to 46 (45.5 Avg) |
| Mythical Kagekiri | `m39` | `items_weapon_knife_shuriken` | 神话 | 50 to 51 | 50.5 Avg | 96 | 63 | 55 | 160 | 4 | 0 | 75/75 | -30 | 1H | 60 | 50 to 51 (50.5 Avg) |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Sorceress Mana Blade（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mana Blade | `mnb` | `items_weapon_sword_mana_blade` | 普通 | 8 to 20 | 14.0 Avg | 33 | 0 | 15 | 15 | 2 | 0 | 75/75 | -10 | 1H | 3 | 60 | Sorceress |
| Energy Blade | `9mn` | `items_weapon_sword_mana_blade` | 扩展 | 20 to 42 | 31.0 Avg | 58 | 25 | 20 | 15 | 3 | 0 | 75/75 | -10 | 1H | 3 | 60 | Sorceress |
| Magic Blade | `0mn` | `items_weapon_sword_mana_blade` | 精英 | 36 to 66 | 51.0 Avg | 83 | 62 | 30 | 15 | 4 | 0 | 75/75 | -10 | 1H | 3 | 60 | Sorceress |
| Mythical Magic Blade | `m09` | `items_weapon_sword_mana_blade` | 神话 | 40 to 72 | 56.0 Avg | 96 | 65 | 30 | 15 | 6 | 0 | 75/75 | -10 | 1H | 3 | 60 | Sorceress |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Voidblade（4 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Void Blade | `vob` | `items_weapon_sword_warlock_blade` | 普通 | 19 to 20 | 19.5 Avg | 23 | 0 | 59 | 59 | 6 | 0 | 75/75 | -10 | 2H | 4 | 60 | Warlock |
| Nether Sword | `nsw` | `items_weapon_sword_warlock_blade` | 扩展 | 45 to 46 | 45.5 Avg | 38 | 25 | 109 | 109 | 6 | 0 | 75/75 | -10 | 2H | 4 | 60 | Warlock |
| Abyssal Blade | `abb` | `items_weapon_sword_warlock_blade` | 精英 | 122 to 123 | 122.5 Avg | 65 | 54 | 136 | 135 | 6 | 0 | 75/75 | -10 | 2H | 4 | 60 | Warlock |
| Mythical Abyssal Blade | `m61` | `items_weapon_sword_warlock_blade` | 神话 | 134 to 135 | 134.5 Avg | 96 | 57 | 136 | 135 | 6 | 0 | 75/75 | -10 | 2H | 6 | 60 | Warlock |

> **自动词缀（Automod）**：Tinkering Points: (25 to 35)

### Assassin 1H Katana（2 件）

| 名称 | 代码 | 图片 | 阶级 | 伤害 | 均伤 | Qlvl | 需求等级 | 需求力量 | 需求敏捷 | 孔数 | 宝石类型 | 力/敏系数 | WSM | 手数 | 范围 | 耐久 | 杖模组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ninja To | `nin` | `items_weapon_sword_short_sword` | 普通 | 13 to 26 | 19.5 Avg | 33 | 0 | 15 | 60 | 4 | 0 | 50/100 | -30 | 1H | 2 | 60 | Assassin |
| Wakizashi | `9nn` | `items_weapon_sword_short_sword` | 扩展 | 22 to 46 | 34.0 Avg | 58 | 25 | 30 | 90 | 5 | 0 | 75/100 | -30 | 1H | 2 | 70 | Assassin |

> **自动词缀（Automod）**：+1 to Shadow Disciplines (Assassin Only) / +2 to Shadow Disciplines (Assassin Only) / +3 to Shadow Disciplines (Assassin Only) / +1 to Martial Arts (Assassin Only) / +2 to Martial Arts (Assassin Only) / +3 to Martial Arts (Assassin Only) / Tinkering Points: (25 to 35)
