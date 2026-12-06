# 物品图片索引

来源: 本机 `esr-wiki-overlay` 插件 `web-base-art.txt`（1074 条底材映射）+ `web-unique-art.txt`（1087 条独特装备映射）
数据基线: 本机 mod **3.3.04**
图片: 已压缩为 WebP q90 存于本仓库 `knowledge/images/`，共 661 张
更新: 2026-12-07（改为「文本写图片名 + 插件发图」架构）

## 架构说明（重要）

**AstrBot 的知识库是向量化的，读不了图片。** 因此：

- 知识库文件里**不放图片**（`![]()` 会产生大量向量噪音，且完全无效）
- 只写**图片名**（纯文本，如 `items_weapon_sword_long_sword`）
- 图片文件本身仍存在仓库 `knowledge/images/` 里，由 **AstrBot 插件**按名字取用并发送

插件侧约定（2026-12-07 与用户确认）：

```
知识库文本:  - **图片**: items_weapon_sword_long_sword
插件拼地址:  <IMG_BASE>/items_weapon_sword_long_sword.webp
```

> `<IMG_BASE>` = `https://raw.githubusercontent.com/kamesama-zh/esr-kb/main/knowledge/images/`
> 换图床只需改插件里的 base，知识库无需改动。

## 各文件里的图片字段形式

| 形式 | 出现文件 | 样例 |
|---|---|---|
| `- **图片**: <名>` | 独特装备、符文之语、符文、职业、BOSS | `- **图片**: items_weapon_axe_the_gnasher` |
| 表格「图片」列 | `item_bases_stats.md` | `` | `qui` | `items_armor_armor_quilted_armor` | `` |
| 表格「图片」列 | `item_image_index.md`（本文件） | `` `02h` | ... | `items_weapon_sword_two_handed_sword` `` |

**插件解析建议**：优先匹配 `- **图片**: (\S+)`；表格形式取「图片」列。

## 怎么查图（AI 回答时）

1. 在对应物品文件里找该物品的条目
2. 取其 `- **图片**:` 字段的值
3. 把图片名交给插件发图；**不要在回答正文里拼 URL**

> **重要**：图片名**不带扩展名**。仓库里存 `.webp`，本机原图是 `.png`。
> 本机原图路径：`H:\gamess\D2r3.29777\Mods\Eastern_Sun_Resurrected\d2rloader\plugins\esr-wiki-overlay\images\<名>.png`

## 哪些物品没有图

以下类型游戏内**本来就没有独立图标**，知识库里不写图片字段，插件收到无图片字段时不要发图：

- 珠宝（Jewel）—— 通用小图标，17 件独特珠宝均无图
- ESR 专属宝石：Bitter Peridot / Dark Azurite / Burning Sulphur / Enigmatic Cinnabar /
  Pulsing Opal / Shadow Quartz / Solid Mercury / Tainted Tourmaline / Tomb Jade /
  Bleeding Stone / Frozen Soul / Storm Amber（经典 7 种宝石有图）

## 关于两张映射表的差异（必读）

插件自带两张映射表，用途不同，**对同一物品代码给出的图片常常不一样**：

| 表 | 用途 | 映射粒度 |
|---|---|---|
| `web-base-art.txt` | 游戏内「Item Bases」页（底材浏览） | **精确**：每件底材对应自己真实的模型图 |
| `web-unique-art.txt` | 游戏内「Uniques」页（独特装备浏览） | **粗粒度**：同族装备共用一个代表图 |

实测差异：两表共有 962 个代码，其中 **574 个代码的图片不同**。
举例：`02h`（Judgement Blade，双手剑）——

- `web-base-art.txt` → `items_weapon_sword_two_handed_sword`（**正确**，已用 `weapons.txt` 的 `2handed=1` 验证）
- `web-unique-art.txt` → `items_weapon_sword_long_sword`（同族代表图，不精确）

**因此本索引正文一律采用 `web-base-art.txt` 的图片**（精确模型），
冲突项在文末附录集中列出两表差异，供核对。

> 例外：独特装备（Unique）没有独立图片文件，游戏里就是复用底材图。
> 查某件独特装备长什么样，请查它对应的**底材代码**。

## 总览

| 类别 | 物品代码数 |
|---|---|
| 武器 | 660 |
| 护甲 | 414 |
| 杂项 | 28 |
| 其他 | 2 |
| 宝石 | 48 |
| 符文 | 94 |
| 特殊宝石（无图） | 36 |
| **合计** | **1282** |

## 武器（660 个代码）

### Swords（132）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `02h` | Judgement Blade | 精英 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `0b0` | Dark Sword | 精英 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `0be` | Celestial Blade | 精英 | `items_weapon_sword_paladin_sword` | — |
| `0bs` | Viking Sword | 精英 | `items_weapon_sword_broad_sword` | Headstriker |
| `0cm` | Titan's Dagger | 精英 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `0cr` | Jeweled Edge | 精英 | `items_weapon_sword_crystal_sword` | Azurewrath |
| `0fb` | Hellfire Sword | 精英 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `0fc` | Okrist | 精英 | `items_weapon_sword_falchion` | Blade of Ali Baba |
| `0gd` | Death Blade | 精英 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `0gs` | Lithe Blade | 精英 | `items_weapon_sword_giant_sword` | Falcon's Pride |

#### Swords（132）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0ls` | Arcane Sword | 精英 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `0mn` | Magic Blade | 精英 | `items_weapon_sword_mana_blade` | Infinite Thought |
| `0nn` | Katana | 精英 | `items_weapon_sword_katana` | Muramasa Sword |
| `0sb` | Rapier | 精英 | `items_weapon_sword_saber` | — |
| `0sm` | Desert Sword | 精英 | `items_weapon_sword_scimitar` | Excalibur、Holy Avenger、Sunblade |
| `0ss` | Gladiator Blade | 精英 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |
| `0wd` | Trojan Sword | 精英 | `items_weapon_sword_war_sword` | Culwen's Point、The Atlantean、Tribesman's Focus |
| `2hs` | Two-Handed Sword | 普通 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `72h` | Legend Sword | 精英 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `7b7` | Champion Sword | 精英 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |

#### Swords（132）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7bs` | Conquest Sword | 精英 | `items_weapon_sword_broad_sword` | Headstriker |
| `7cm` | Highland Blade | 精英 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `7cr` | Phase Blade | 精英 | `items_weapon_sword_crystal_sword` | Azurewrath |
| `7fb` | Colossal Sword | 精英 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `7fc` | Hydra Edge | 精英 | `items_weapon_sword_falchion` | Blade of Ali Baba |
| `7gd` | Colossus Blade | 精英 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `7gs` | Balrog Blade | 精英 | `items_weapon_sword_giant_sword` | Falcon's Pride |
| `7ls` | Cryptic Sword | 精英 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `7sb` | Elegant Blade | 精英 | `items_weapon_sword_saber` | — |
| `7sm` | Ataghan | 精英 | `items_weapon_sword_scimitar` | Excalibur、Holy Avenger、Sunblade |

#### Swords（132）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7ss` | Falcata | 精英 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |
| `7wd` | Mythical Sword | 精英 | `items_weapon_sword_war_sword` | Culwen's Point、The Atlantean、Tribesman's Focus |
| `92h` | Espadon | 扩展 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `9b9` | Gothic Sword | 扩展 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `9be` | Divine Blade | 扩展 | `items_weapon_sword_paladin_sword` | — |
| `9bs` | Battle Sword | 扩展 | `items_weapon_sword_broad_sword` | Headstriker |
| `9cm` | Dacian Falx | 扩展 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `9cr` | Dimensional Blade | 扩展 | `items_weapon_sword_crystal_sword` | Azurewrath |
| `9fb` | Zweihander | 扩展 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `9fc` | Tulwar | 扩展 | `items_weapon_sword_falchion` | Blade of Ali Baba |

#### Swords（132）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `9gd` | Executioner Sword | 扩展 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `9gs` | Tusk Sword | 扩展 | `items_weapon_sword_giant_sword` | Falcon's Pride |
| `9ls` | Rune Sword | 扩展 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `9mn` | Energy Blade | 扩展 | `items_weapon_sword_mana_blade` | Infinite Thought |
| `9nj` | Wakizashi | 扩展 | `items_weapon_sword_katana` | Muramasa Sword |
| `9nn` | Wakizashi (Old) | 扩展 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |
| `9sb` | Shamshir | 扩展 | `items_weapon_sword_saber` | — |
| `9sm` | Cutlass | 扩展 | `items_weapon_sword_scimitar` | Excalibur、Holy Avenger、Sunblade |
| `9ss` | Gladius | 扩展 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |
| `9wd` | Ancient Sword | 扩展 | `items_weapon_sword_war_sword` | Culwen's Point、The Atlantean、Tribesman's Focus |

#### Swords（132）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `abb` | Abyssal Blade | 精英 | `items_weapon_sword_warlock_blade` | Ace in the Hole、Delirium、The Penitent |
| `bsd` | Broad Sword | 普通 | `items_weapon_sword_broad_sword` | Headstriker |
| `bsw` | Bastard Sword | 普通 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `clm` | Claymore | 普通 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `cr2` | Crystal Sword_old | 普通 | `items_weapon_sword_crystal_sword` | Azurewrath |
| `crs` | Crystal Sword | 普通 | `items_weapon_sword_crystal_sword` | Azurewrath |
| `dd1` | Mythical Death Blade Frostmourne | 普通 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `flb` | Flamberge | 普通 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `flc` | Falchion | 普通 | `items_weapon_sword_falchion` | Blade of Ali Baba |
| `gis` | Giant Sword | 普通 | `items_weapon_sword_giant_sword` | Falcon's Pride |

#### Swords（132）（表7）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `gsd` | Great Sword | 普通 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `lsd` | Long Sword | 普通 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `m09` | Mythical Magic Blade | 普通 | `items_weapon_sword_mana_blade` | Infinite Thought |
| `m16` | Mythical Rapier | 普通 | `items_weapon_sword_saber` | — |
| `m18` | Mythical Death Blade | 普通 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `m22` | Mythical Hellfire Sword | 普通 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `m35` | Mythical Celestial Blade | 普通 | `items_weapon_sword_paladin_sword` | — |
| `m37` | Mythical Katana | 普通 | `items_weapon_sword_katana` | Muramasa Sword |
| `m46` | Mythical Jeweled Edge | 普通 | `items_weapon_sword_crystal_sword` | Azurewrath |
| `m61` | Mythical Abyssal Blade | 普通 | `items_weapon_sword_warlock_blade` | Ace in the Hole、Delirium、The Penitent |

#### Swords（132）（表8）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `mnb` | Mana Blade | 普通 | `items_weapon_sword_mana_blade` | Infinite Thought |
| `nin` | Ninja To (Old) | 普通 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |
| `njt` | Ninja To | 普通 | `items_weapon_sword_katana` | Muramasa Sword |
| `nsw` | Nether Sword | 扩展 | `items_weapon_sword_warlock_blade` | Ace in the Hole、Delirium、The Penitent |
| `p26` | Short Sword | 普通 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |
| `p27` | Scimitar | 普通 | `items_weapon_sword_scimitar` | Excalibur、Holy Avenger、Sunblade |
| `p28` | Saber | 普通 | `items_weapon_sword_saber` | — |
| `p29` | Falchion | 普通 | `items_weapon_sword_falchion` | Blade of Ali Baba |
| `p30` | Crystal Sword | 普通 | `items_weapon_sword_crystal_sword` | Azurewrath |
| `p31` | Broad Sword | 普通 | `items_weapon_sword_broad_sword` | Headstriker |

#### Swords（132）（表9）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `p32` | Long Sword | 普通 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `p33` | War Sword | 普通 | `items_weapon_sword_war_sword` | Culwen's Point、The Atlantean、Tribesman's Focus |
| `p34` | Two-Handed Sword | 普通 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `p35` | Claymore | 普通 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `p36` | Giant Sword | 普通 | `items_weapon_sword_giant_sword` | Falcon's Pride |
| `p37` | Bastard Sword | 普通 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `p38` | Flamberge | 普通 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `p39` | Great Sword | 普通 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `pbe` | Blessed Edge | 普通 | `items_weapon_sword_paladin_sword` | — |
| `q1a` | Two-Handed Sword | 普通 | `items_weapon_sword_two_handed_sword` | Darkteflan |

#### Swords（132）（表10）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q1b` | Claymore | 普通 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `q1c` | Giant Sword | 普通 | `items_weapon_sword_giant_sword` | Falcon's Pride |
| `q1d` | Bastard Sword | 普通 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `q1e` | Flamberge | 普通 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `q1f` | Great Sword | 普通 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `q25` | Gladius | 扩展 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |
| `q26` | Cutlass | 扩展 | `items_weapon_sword_scimitar` | Excalibur、Holy Avenger、Sunblade |
| `q27` | Shamshir | 扩展 | `items_weapon_sword_saber` | — |
| `q28` | Tulwar | 扩展 | `items_weapon_sword_falchion` | Blade of Ali Baba |
| `q29` | Dimensional Blade | 扩展 | `items_weapon_sword_crystal_sword` | Azurewrath |

#### Swords（132）（表11）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q2a` | Espadon | 扩展 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `q2b` | Dacian Falx | 扩展 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `q2c` | Tusk Sword | 扩展 | `items_weapon_sword_giant_sword` | Falcon's Pride |
| `q2d` | Gothic Sword | 扩展 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `q2e` | Zweihander | 扩展 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `q2f` | Executioner Sword | 扩展 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `q30` | Battle Sword | 扩展 | `items_weapon_sword_broad_sword` | Headstriker |
| `q31` | Rune Sword | 扩展 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `q32` | Ancient Sword | 扩展 | `items_weapon_sword_war_sword` | Culwen's Point、The Atlantean、Tribesman's Focus |
| `q33` | Espadon | 扩展 | `items_weapon_sword_two_handed_sword` | Darkteflan |

#### Swords（132）（表12）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q34` | Dacian Falx | 扩展 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `q35` | Tusk Sword | 扩展 | `items_weapon_sword_giant_sword` | Falcon's Pride |
| `q36` | Gothic Sword | 扩展 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `q37` | Zweihander | 扩展 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `q38` | Executioner Sword | 扩展 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `q3a` | Judgement Blade | 精英 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `q3b` | Titan's Dagger | 精英 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `q3c` | Lithe Blade | 精英 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `q3d` | Dark Sword | 精英 | `items_weapon_sword_long_sword` | Black Death、Blade of Righteousness、Inarius' Fall、Jeldaria's Focus 等 13 件 |
| `q3e` | Hellfire Sword | 精英 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |

#### Swords（132）（表13）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q3f` | Death Blade | 精英 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `q4a` | Legend Sword | 精英 | `items_weapon_sword_two_handed_sword` | Darkteflan |
| `q4b` | Highland Blade | 精英 | `items_weapon_sword_claymore` | Bing Sz Wang、Devilish Fear、Soulflay |
| `q4c` | Balrog Blade | 精英 | `items_weapon_sword_giant_sword` | Falcon's Pride |
| `q4d` | Champion Sword | 精英 | `items_weapon_sword_bastard_sword` | Gonnermouth's Blade |
| `q4e` | Colossal Sword | 精英 | `items_weapon_sword_flamberge` | Blizzard's Sword、Ripsaw |
| `q4f` | Colossus Blade | 精英 | `items_weapon_sword_great_sword` | The Barbaric Totem |
| `sbr` | Saber | 普通 | `items_weapon_sword_saber` | — |
| `scm` | Scimitar | 普通 | `items_weapon_sword_scimitar` | Excalibur、Holy Avenger、Sunblade |
| `ssd` | Short Sword | 普通 | `items_weapon_sword_short_sword` | Bloodletter、Phalzyr's Frenzy、Rixot's Keen、Solistus' Masamune Edge 等 5 件 |

#### Swords（132）（表14）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `vob` | Voidblade | 普通 | `items_weapon_sword_warlock_blade` | Ace in the Hole、Delirium、The Penitent |
| `wsd` | War Sword | 普通 | `items_weapon_sword_war_sword` | Culwen's Point、The Atlantean、Tribesman's Focus |

### Spears（74）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0br` | Dragon Spear | 精英 | `items_weapon_spear_brandistock` | Bloodthief、Forzan's Rage、Viperfork |
| `0gl` | Ahab Spear | 精英 | `items_weapon_javelin_glaive` | Free Lance、Wraith Flight |
| `0ja` | Ancient Shards | 精英 | `items_weapon_javelin_javelin` | Futurebreeze、Gilded Spikes、Hail of Bolts、Johan's Picket 等 12 件 |
| `0p0` | Impaler | 精英 | `items_weapon_spear_pike` | Spire of Honor、Steel Pillar、The Tannr Gorerod、Uthuala's Crest |
| `0pi` | Dire Pilum | 精英 | `items_weapon_javelin_pilum` | LED |
| `0s9` | Lissom Spear | 精英 | `items_weapon_javelin_short_spear` | Demon's Arch、Ric's Faith |
| `0sr` | Guisarme | 精英 | `items_weapon_spear_spear` | Arioc's Needle、Backbiter、Defense of Atlantis、Dragon's Breath 等 19 件 |
| `0st` | Ranseur | 精英 | `items_weapon_spear_spetum` | Hone Sundan、Lance of Yaggai、Rogerio's Lance |
| `0tr` | Grapnel | 精英 | `items_weapon_spear_trident` | Poseidon's Trident |
| `0ts` | Whale Hunter | 精英 | `items_weapon_javelin_throwing_spear` | Flying Impaler、Gargoyle's Bite |

#### Spears（74）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0xb` | Mountain Clan Spear | 精英 | `items_weapon_axe_barbarian_taxe` | — |
| `7br` | Mancatcher | 精英 | `items_weapon_spear_brandistock` | Bloodthief、Forzan's Rage、Viperfork |
| `7gl` | Ghost Glaive | 精英 | `items_weapon_javelin_glaive` | Free Lance、Wraith Flight |
| `7ja` | Hyperion Javelin | 精英 | `items_weapon_javelin_javelin` | Futurebreeze、Gilded Spikes、Hail of Bolts、Johan's Picket 等 12 件 |
| `7p7` | War Pike | 精英 | `items_weapon_spear_pike` | Spire of Honor、Steel Pillar、The Tannr Gorerod、Uthuala's Crest |
| `7pi` | Stygian Pilum | 精英 | `items_weapon_javelin_pilum` | LED |
| `7s7` | Balrog Spear | 精英 | `items_weapon_javelin_short_spear` | Demon's Arch、Ric's Faith |
| `7sr` | Hyperion Spear | 精英 | `items_weapon_spear_spear` | Arioc's Needle、Backbiter、Defense of Atlantis、Dragon's Breath 等 19 件 |
| `7st` | Ghost Spear | 精英 | `items_weapon_spear_spetum` | Hone Sundan、Lance of Yaggai、Rogerio's Lance |
| `7tr` | Stygian Pike | 精英 | `items_weapon_spear_trident` | Poseidon's Trident |

#### Spears（74）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7ts` | Winged Harpoon | 精英 | `items_weapon_javelin_throwing_spear` | Flying Impaler、Gargoyle's Bite |
| `9br` | War Fork | 扩展 | `items_weapon_spear_brandistock` | Bloodthief、Forzan's Rage、Viperfork |
| `9gl` | Spiculum | 扩展 | `items_weapon_javelin_glaive` | Free Lance、Wraith Flight |
| `9ja` | War Javelin | 扩展 | `items_weapon_javelin_javelin` | Futurebreeze、Gilded Spikes、Hail of Bolts、Johan's Picket 等 12 件 |
| `9p9` | Lance | 扩展 | `items_weapon_spear_pike` | Spire of Honor、Steel Pillar、The Tannr Gorerod、Uthuala's Crest |
| `9pi` | Great Pilum | 扩展 | `items_weapon_javelin_pilum` | LED |
| `9s9` | Simbilan | 扩展 | `items_weapon_javelin_short_spear` | Demon's Arch、Ric's Faith |
| `9sr` | War Spear | 扩展 | `items_weapon_spear_spear` | Arioc's Needle、Backbiter、Defense of Atlantis、Dragon's Breath 等 19 件 |
| `9st` | Yari | 扩展 | `items_weapon_spear_spetum` | Hone Sundan、Lance of Yaggai、Rogerio's Lance |
| `9tr` | Fuscina | 扩展 | `items_weapon_spear_trident` | Poseidon's Trident |

#### Spears（74）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `9ts` | Harpoon | 扩展 | `items_weapon_javelin_throwing_spear` | Flying Impaler、Gargoyle's Bite |
| `9xb` | Highland Javelin | 扩展 | `items_weapon_axe_barbarian_taxe` | — |
| `am3` | Maiden Spear | 普通 | `items_weapon_spear_maiden_spear` | Rod of Zerae、Stoneraven |
| `am4` | Maiden Pike | 普通 | `items_weapon_spear_maiden_pike` | Lance of Celestia、Lycander's Flank |
| `am5` | Maiden Javelin | 普通 | `items_weapon_javelin_maiden_javelin` | Fluffy Rabbit's Hare-y Javelin、Thunderstroke、Titan's Revenge |
| `am8` | Ceremonial Spear | 扩展 | `items_weapon_spear_maiden_spear` | Rod of Zerae、Stoneraven |
| `am9` | Ceremonial Pike | 扩展 | `items_weapon_spear_maiden_pike` | Lance of Celestia、Lycander's Flank |
| `ama` | Ceremonial Javelin | 扩展 | `items_weapon_javelin_maiden_javelin` | Fluffy Rabbit's Hare-y Javelin、Thunderstroke、Titan's Revenge |
| `amd` | Matriarchal Spear | 精英 | `items_weapon_spear_maiden_spear` | Rod of Zerae、Stoneraven |
| `ame` | Matriarchal Pike | 精英 | `items_weapon_spear_maiden_pike` | Lance of Celestia、Lycander's Flank |

#### Spears（74）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `amf` | MatriarchalJavelin | 精英 | `items_weapon_javelin_maiden_javelin` | Fluffy Rabbit's Hare-y Javelin、Thunderstroke、Titan's Revenge |
| `brn` | Brandistock | 普通 | `items_weapon_spear_brandistock` | Bloodthief、Forzan's Rage、Viperfork |
| `bts` | Tribal Spear | 普通 | `items_weapon_axe_barbarian_taxe` | — |
| `glv` | Glaive | 普通 | `items_weapon_javelin_glaive` | Free Lance、Wraith Flight |
| `jav` | Javelin | 普通 | `items_weapon_javelin_javelin` | Futurebreeze、Gilded Spikes、Hail of Bolts、Johan's Picket 等 12 件 |
| `m28` | Mythical Whale Hunter | 普通 | `items_weapon_javelin_throwing_spear` | Flying Impaler、Gargoyle's Bite |
| `m31` | Mythical Matriarchal Javelin | 普通 | `items_weapon_javelin_maiden_javelin` | Fluffy Rabbit's Hare-y Javelin、Thunderstroke、Titan's Revenge |
| `m32` | Mythical Whale Hunter | 普通 | `items_weapon_javelin_throwing_spear` | Flying Impaler、Gargoyle's Bite |
| `m33` | Mythical Ancient Shards | 普通 | `items_weapon_javelin_javelin` | Futurebreeze、Gilded Spikes、Hail of Bolts、Johan's Picket 等 12 件 |
| `m38` | Mythical Arreat's Hatchet | 普通 | `items_weapon_axe_barbarian_taxe` | — |

#### Spears（74）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `m48` | Mythical Impaler | 普通 | `items_weapon_spear_pike` | Spire of Honor、Steel Pillar、The Tannr Gorerod、Uthuala's Crest |
| `m56` | Mythical Matriarchal Spear | 普通 | `items_weapon_spear_maiden_spear` | Rod of Zerae、Stoneraven |
| `m57` | Mythical Matriarchal Pike | 普通 | `items_weapon_spear_maiden_pike` | Lance of Celestia、Lycander's Flank |
| `p44` | Spear | 普通 | `items_weapon_spear_spear` | Arioc's Needle、Backbiter、Defense of Atlantis、Dragon's Breath 等 19 件 |
| `p45` | Trident | 普通 | `items_weapon_spear_trident` | Poseidon's Trident |
| `p46` | Brandistock | 普通 | `items_weapon_spear_brandistock` | Bloodthief、Forzan's Rage、Viperfork |
| `p47` | Spetum | 普通 | `items_weapon_spear_spetum` | Hone Sundan、Lance of Yaggai、Rogerio's Lance |
| `p48` | Pike | 普通 | `items_weapon_spear_pike` | Spire of Honor、Steel Pillar、The Tannr Gorerod、Uthuala's Crest |
| `pik` | Pike | 普通 | `items_weapon_spear_pike` | Spire of Honor、Steel Pillar、The Tannr Gorerod、Uthuala's Crest |
| `pil` | Pilum | 普通 | `items_weapon_javelin_pilum` | LED |

#### Spears（74）（表7）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q43` | War Spear | 扩展 | `items_weapon_spear_spear` | Arioc's Needle、Backbiter、Defense of Atlantis、Dragon's Breath 等 19 件 |
| `q44` | Fuscina | 扩展 | `items_weapon_spear_trident` | Poseidon's Trident |
| `q45` | War Fork | 扩展 | `items_weapon_spear_brandistock` | Bloodthief、Forzan's Rage、Viperfork |
| `q46` | Yari | 扩展 | `items_weapon_spear_spetum` | Hone Sundan、Lance of Yaggai、Rogerio's Lance |
| `q47` | Lance | 扩展 | `items_weapon_spear_pike` | Spire of Honor、Steel Pillar、The Tannr Gorerod、Uthuala's Crest |
| `q78` | Ceremonial Pike | 扩展 | `items_weapon_spear_maiden_spear` | Rod of Zerae、Stoneraven |
| `q79` | Ceremonial Javelin | 扩展 | `items_weapon_javelin_maiden_javelin` | Fluffy Rabbit's Hare-y Javelin、Thunderstroke、Titan's Revenge |
| `q81` | Matriarchal Spear | 精英 | `items_weapon_spear_maiden_spear` | Rod of Zerae、Stoneraven |
| `q82` | MatriarchalJavelin | 精英 | `items_weapon_javelin_maiden_javelin` | Fluffy Rabbit's Hare-y Javelin、Thunderstroke、Titan's Revenge |
| `spr` | Spear | 普通 | `items_weapon_spear_spear` | Arioc's Needle、Backbiter、Defense of Atlantis、Dragon's Breath 等 19 件 |

#### Spears（74）（表8）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `spt` | Spetum | 普通 | `items_weapon_spear_spetum` | Hone Sundan、Lance of Yaggai、Rogerio's Lance |
| `ssp` | Short Spear | 普通 | `items_weapon_javelin_short_spear` | Demon's Arch、Ric's Faith |
| `tri` | Trident | 普通 | `items_weapon_spear_trident` | Poseidon's Trident |
| `tsp` | Throwing Spear | 普通 | `items_weapon_javelin_throwing_spear` | Flying Impaler、Gargoyle's Bite |

### Axes（72）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0ax` | Precision Cleaver | 精英 | `items_weapon_axe_axe` | Double Bite、Focus of Unlife、Hacker、Lifebane 等 7 件 |
| `0b6` | Balanced Hatchet | 精英 | `items_weapon_axe_balanced_axe` | Lacerator、The Miner |
| `0ba` | Heavy Axe | 精英 | `items_weapon_axe_broad_axe` | Ethereal Edge、Goreshovel、Murderous Axe、Spellsteel |
| `0bt` | Split Axe | 精英 | `items_weapon_axe_battle_axe` | — |
| `0ga` | Guillotine Axe | 精英 | `items_weapon_axe_great_axe` | — |
| `0gi` | Slayer Axe | 精英 | `items_weapon_axe_giant_axe` | Executioner's Justice、Humongous、The Annihilator |
| `0ha` | Barbarian Tomahawk | 精英 | `items_weapon_axe_hand_axe` | Battle Hymn、Dark Knight's Dread、Hephasto's Last Project、Minotaur's Sidearm |
| `0la` | Brawn Axe | 精英 | `items_weapon_axe_large_axe` | Axe of Fechmar、Glowblast、Warlord's Trust |
| `0mp` | Razor Axe | 精英 | `items_weapon_axe_military_pick` | — |
| `0ta` | Throwing Hatchet | 精英 | `items_weapon_axe_throwing_axe` | Gimmershred、The Lumberjack's Toy、The Scalper |

#### Axes（72）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0wa` | Viking Axe | 精英 | `items_weapon_axe_war_axe` | Death Cleaver、Guardian Naga、Iceshard、Rakescar |
| `2ax` | Double Axe | 普通 | `items_weapon_axe_double_axe` | Bladebone、Islestrike、Rune Master、The Skeleton Hunter |
| `72a` | Ettin Axe | 精英 | `items_weapon_axe_double_axe` | Bladebone、Islestrike、Rune Master、The Skeleton Hunter |
| `7ax` | Small Crescent | 精英 | `items_weapon_axe_axe` | Double Bite、Focus of Unlife、Hacker、Lifebane 等 7 件 |
| `7b8` | Winged Axe | 精英 | `items_weapon_axe_balanced_axe` | Lacerator、The Miner |
| `7ba` | Silver Edged Axe | 精英 | `items_weapon_axe_broad_axe` | Ethereal Edge、Goreshovel、Murderous Axe、Spellsteel |
| `7bt` | Decapitator | 精英 | `items_weapon_axe_battle_axe` | — |
| `7ga` | Champion Axe | 精英 | `items_weapon_axe_great_axe` | — |
| `7gi` | Glorious Axe | 精英 | `items_weapon_axe_giant_axe` | Executioner's Justice、Humongous、The Annihilator |
| `7ha` | Tomahawk | 精英 | `items_weapon_axe_hand_axe` | Battle Hymn、Dark Knight's Dread、Hephasto's Last Project、Minotaur's Sidearm |

#### Axes（72）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7la` | Feral Axe | 精英 | `items_weapon_axe_large_axe` | Axe of Fechmar、Glowblast、Warlord's Trust |
| `7mp` | War Spike | 精英 | `items_weapon_axe_military_pick` | — |
| `7ta` | Flying Axe | 精英 | `items_weapon_axe_throwing_axe` | Gimmershred、The Lumberjack's Toy、The Scalper |
| `7wa` | Berserker Axe | 精英 | `items_weapon_axe_war_axe` | Death Cleaver、Guardian Naga、Iceshard、Rakescar |
| `82a` | Duo-Axe | 精英 | `items_weapon_axe_double_axe` | Bladebone、Islestrike、Rune Master、The Skeleton Hunter |
| `92a` | Twin Axe | 扩展 | `items_weapon_axe_double_axe` | Bladebone、Islestrike、Rune Master、The Skeleton Hunter |
| `9ax` | Cleaver | 扩展 | `items_weapon_axe_axe` | Double Bite、Focus of Unlife、Hacker、Lifebane 等 7 件 |
| `9b8` | Hurlbat | 扩展 | `items_weapon_axe_balanced_axe` | Lacerator、The Miner |
| `9ba` | Bearded Axe | 扩展 | `items_weapon_axe_broad_axe` | Ethereal Edge、Goreshovel、Murderous Axe、Spellsteel |
| `9bt` | Tabar | 扩展 | `items_weapon_axe_battle_axe` | — |

#### Axes（72）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `9ga` | Gothic Axe | 扩展 | `items_weapon_axe_great_axe` | — |
| `9gi` | Ancient Axe | 扩展 | `items_weapon_axe_giant_axe` | Executioner's Justice、Humongous、The Annihilator |
| `9ha` | Hatchet | 扩展 | `items_weapon_axe_hand_axe` | Battle Hymn、Dark Knight's Dread、Hephasto's Last Project、Minotaur's Sidearm |
| `9la` | Military Axe | 扩展 | `items_weapon_axe_large_axe` | Axe of Fechmar、Glowblast、Warlord's Trust |
| `9mp` | Crowbill | 扩展 | `items_weapon_axe_military_pick` | — |
| `9ta` | Francisca | 扩展 | `items_weapon_axe_throwing_axe` | Gimmershred、The Lumberjack's Toy、The Scalper |
| `9wa` | Naga | 扩展 | `items_weapon_axe_war_axe` | Death Cleaver、Guardian Naga、Iceshard、Rakescar |
| `axe` | Axe | 普通 | `items_weapon_axe_axe` | Double Bite、Focus of Unlife、Hacker、Lifebane 等 7 件 |
| `bal` | Balanced Axe | 普通 | `items_weapon_axe_balanced_axe` | Lacerator、The Miner |
| `bax` | Broad Axe | 普通 | `items_weapon_axe_broad_axe` | Ethereal Edge、Goreshovel、Murderous Axe、Spellsteel |

#### Axes（72）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `btx` | Battle Axe | 普通 | `items_weapon_axe_battle_axe` | — |
| `gax` | Great Axe | 普通 | `items_weapon_axe_great_axe` | — |
| `gix` | Giant Axe | 普通 | `items_weapon_axe_giant_axe` | Executioner's Justice、Humongous、The Annihilator |
| `hax` | Hand Axe | 普通 | `items_weapon_axe_hand_axe` | Battle Hymn、Dark Knight's Dread、Hephasto's Last Project、Minotaur's Sidearm |
| `lax` | Large Axe | 普通 | `items_weapon_axe_large_axe` | Axe of Fechmar、Glowblast、Warlord's Trust |
| `m21` | Mythical Razor Axe | 普通 | `items_weapon_axe_military_pick` | — |
| `m26` | Mythical Balanced Hatchet | 普通 | `items_weapon_axe_balanced_axe` | Lacerator、The Miner |
| `m40` | Mythical Slayer Axe | 普通 | `items_weapon_axe_giant_axe` | Executioner's Justice、Humongous、The Annihilator |
| `mpi` | Military Pick | 普通 | `items_weapon_axe_military_pick` | — |
| `p01` | Hand Axe | 普通 | `items_weapon_axe_hand_axe` | Battle Hymn、Dark Knight's Dread、Hephasto's Last Project、Minotaur's Sidearm |

#### Axes（72）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `p02` | Axe | 普通 | `items_weapon_axe_axe` | Double Bite、Focus of Unlife、Hacker、Lifebane 等 7 件 |
| `p03` | Double Axe | 普通 | `items_weapon_axe_double_axe` | Bladebone、Islestrike、Rune Master、The Skeleton Hunter |
| `p04` | Military Pick | 普通 | `items_weapon_axe_military_pick` | — |
| `p05` | War Axe | 普通 | `items_weapon_axe_war_axe` | Death Cleaver、Guardian Naga、Iceshard、Rakescar |
| `p06` | Large Axe | 普通 | `items_weapon_axe_large_axe` | Axe of Fechmar、Glowblast、Warlord's Trust |
| `p07` | Broad Axe | 普通 | `items_weapon_axe_broad_axe` | Ethereal Edge、Goreshovel、Murderous Axe、Spellsteel |
| `p08` | Battle Axe | 普通 | `items_weapon_axe_battle_axe` | — |
| `p09` | Great Axe | 普通 | `items_weapon_axe_great_axe` | — |
| `p10` | Giant Axe | 普通 | `items_weapon_axe_giant_axe` | Executioner's Justice、Humongous、The Annihilator |
| `q00` | Hatchet | 扩展 | `items_weapon_axe_hand_axe` | Battle Hymn、Dark Knight's Dread、Hephasto's Last Project、Minotaur's Sidearm |

#### Axes（72）（表7）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q01` | Cleaver | 扩展 | `items_weapon_axe_axe` | Double Bite、Focus of Unlife、Hacker、Lifebane 等 7 件 |
| `q02` | Twin Axe | 扩展 | `items_weapon_axe_double_axe` | Bladebone、Islestrike、Rune Master、The Skeleton Hunter |
| `q03` | Crowbill | 扩展 | `items_weapon_axe_military_pick` | — |
| `q04` | Naga | 扩展 | `items_weapon_axe_war_axe` | Death Cleaver、Guardian Naga、Iceshard、Rakescar |
| `q05` | Military Axe | 扩展 | `items_weapon_axe_large_axe` | Axe of Fechmar、Glowblast、Warlord's Trust |
| `q06` | Bearded Axe | 扩展 | `items_weapon_axe_broad_axe` | Ethereal Edge、Goreshovel、Murderous Axe、Spellsteel |
| `q07` | Tabar | 扩展 | `items_weapon_axe_battle_axe` | — |
| `q08` | Gothic Axe | 扩展 | `items_weapon_axe_great_axe` | — |
| `q09` | Ancient Axe | 扩展 | `items_weapon_axe_giant_axe` | Executioner's Justice、Humongous、The Annihilator |
| `q72` | Francisca | 扩展 | `items_weapon_axe_throwing_axe` | Gimmershred、The Lumberjack's Toy、The Scalper |

#### Axes（72）（表8）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `tax` | Throwing Axe | 普通 | `items_weapon_axe_throwing_axe` | Gimmershred、The Lumberjack's Toy、The Scalper |
| `wax` | War Axe | 普通 | `items_weapon_axe_war_axe` | Death Cleaver、Guardian Naga、Iceshard、Rakescar |

### Bows（65）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0pb` | Elven Bow | 精英 | `items_weapon_bow_pullspite` | Stormstrike |
| `1cb` | Dark Bow | 精英 | `items_weapon_bow_composite_bow` | — |
| `1hb` | Sharp Bow | 精英 | `items_weapon_bow_hunters_bow` | Firebrander、Riphook、Witherstring |
| `1l8` | Marksman Bow | 精英 | `items_weapon_bow_long_battle_bow` | Cliffkiller、Eaglehorn、Quiveraiden、Wizendraw |
| `1lb` | Shade Bow | 精英 | `items_weapon_bow_long_bow` | Artemis' Wrath、Bakou's Sharpshooter、Goldfinger、Kashya's Issue 等 8 件 |
| `1lw` | Ancient Bow | 精英 | `items_weapon_bow_long_war_bow` | Blastbark、Bow of the Stars、Goldstrike Arch、Windforce |
| `1s8` | Rogue Bow | 精英 | `items_weapon_bow_short_battle_bow` | Ancient Piercer |
| `1sb` | Spiderwoven Bow | 精英 | `items_weapon_bow_short_bow` | Bloodraven's Arch、Enigma、Frostarc、Gnat Sting 等 18 件 |
| `1sw` | Arcane Bow | 精英 | `items_weapon_bow_short_war_bow` | Sparkraven |
| `6cb` | Great Bow | 精英 | `items_weapon_bow_composite_bow` | — |

#### Bows（65）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `6hb` | Blade Bow | 精英 | `items_weapon_bow_hunters_bow` | Firebrander、Riphook、Witherstring |
| `6l7` | Crusader Bow | 精英 | `items_weapon_bow_long_battle_bow` | Cliffkiller、Eaglehorn、Quiveraiden、Wizendraw |
| `6lb` | Shadow Bow | 精英 | `items_weapon_bow_long_bow` | Artemis' Wrath、Bakou's Sharpshooter、Goldfinger、Kashya's Issue 等 8 件 |
| `6lw` | Hydra Bow | 精英 | `items_weapon_bow_long_war_bow` | Blastbark、Bow of the Stars、Goldstrike Arch、Windforce |
| `6s7` | Diamond Bow | 精英 | `items_weapon_bow_short_battle_bow` | Ancient Piercer |
| `6sb` | Spider Bow | 精英 | `items_weapon_bow_short_bow` | Bloodraven's Arch、Enigma、Frostarc、Gnat Sting 等 18 件 |
| `6sw` | Ward Bow | 精英 | `items_weapon_bow_short_war_bow` | Sparkraven |
| `8cb` | Double Bow | 扩展 | `items_weapon_bow_composite_bow` | — |
| `8hb` | Razor Bow | 扩展 | `items_weapon_bow_hunters_bow` | Firebrander、Riphook、Witherstring |
| `8l8` | Long Siege Bow | 扩展 | `items_weapon_bow_long_battle_bow` | Cliffkiller、Eaglehorn、Quiveraiden、Wizendraw |

#### Bows（65）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `8lb` | Cedar Bow | 扩展 | `items_weapon_bow_long_bow` | Artemis' Wrath、Bakou's Sharpshooter、Goldfinger、Kashya's Issue 等 8 件 |
| `8lw` | Gothic Bow | 扩展 | `items_weapon_bow_long_war_bow` | Blastbark、Bow of the Stars、Goldstrike Arch、Windforce |
| `8s8` | Short Siege Bow | 扩展 | `items_weapon_bow_short_battle_bow` | Ancient Piercer |
| `8sb` | Edge Bow | 扩展 | `items_weapon_bow_short_bow` | Bloodraven's Arch、Enigma、Frostarc、Gnat Sting 等 18 件 |
| `8sw` | Rune Bow | 扩展 | `items_weapon_bow_short_war_bow` | Sparkraven |
| `9pb` | Tuigan Bow | 扩展 | `items_weapon_bow_pullspite` | Stormstrike |
| `am1` | Stag Bow | 普通 | `items_weapon_bow_stag_bow` | Fuego |
| `am2` | Reflex Bow | 普通 | `items_weapon_bow_reflex_bow` | Lycander's Aim、Scilla's Nimbleness |
| `am6` | Ashwood Bow | 扩展 | `items_weapon_bow_stag_bow` | Fuego |
| `am7` | Ceremonial Bow | 扩展 | `items_weapon_bow_reflex_bow` | Lycander's Aim、Scilla's Nimbleness |

#### Bows（65）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `amb` | Matriarchal Bow | 精英 | `items_weapon_bow_stag_bow` | Fuego |
| `amc` | Grand Matron Bow | 精英 | `items_weapon_bow_reflex_bow` | Lycander's Aim、Scilla's Nimbleness |
| `apb` | Precision Bow | 普通 | `items_weapon_bow_pullspite` | Stormstrike |
| `cbw` | Composite Bow | 普通 | `items_weapon_bow_composite_bow` | — |
| `hbw` | Hunter's Bow | 普通 | `items_weapon_bow_hunters_bow` | Firebrander、Riphook、Witherstring |
| `lbb` | Long Battle Bow | 普通 | `items_weapon_bow_long_battle_bow` | Cliffkiller、Eaglehorn、Quiveraiden、Wizendraw |
| `lbw` | Long Bow | 普通 | `items_weapon_bow_long_bow` | Artemis' Wrath、Bakou's Sharpshooter、Goldfinger、Kashya's Issue 等 8 件 |
| `lwb` | Long War Bow | 普通 | `items_weapon_bow_long_war_bow` | Blastbark、Bow of the Stars、Goldstrike Arch、Windforce |
| `m01` | Mythical Marksman Bow | 普通 | `items_weapon_bow_long_battle_bow` | Cliffkiller、Eaglehorn、Quiveraiden、Wizendraw |
| `m24` | Mythical Shade Bow | 普通 | `items_weapon_bow_long_bow` | Artemis' Wrath、Bakou's Sharpshooter、Goldfinger、Kashya's Issue 等 8 件 |

#### Bows（65）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `m30` | Mythical Ancient Bow | 普通 | `items_weapon_bow_long_war_bow` | Blastbark、Bow of the Stars、Goldstrike Arch、Windforce |
| `m53` | Mythical Matriarchal Bow | 普通 | `items_weapon_bow_stag_bow` | Fuego |
| `m54` | Mythical Grand Matron Bow | 普通 | `items_weapon_bow_reflex_bow` | Lycander's Aim、Scilla's Nimbleness |
| `m55` | Mythical Elven Bow | 普通 | `items_weapon_bow_pullspite` | Stormstrike |
| `p60` | Short Bow | 普通 | `items_weapon_bow_short_bow` | Bloodraven's Arch、Enigma、Frostarc、Gnat Sting 等 18 件 |
| `p61` | Hunter's Bow | 普通 | `items_weapon_bow_hunters_bow` | Firebrander、Riphook、Witherstring |
| `p62` | Long Bow | 普通 | `items_weapon_bow_long_bow` | Artemis' Wrath、Bakou's Sharpshooter、Goldfinger、Kashya's Issue 等 8 件 |
| `p63` | Composite Bow | 普通 | `items_weapon_bow_composite_bow` | — |
| `p64` | Short Battle Bow | 普通 | `items_weapon_bow_short_battle_bow` | Ancient Piercer |
| `p65` | Long Battle Bow | 普通 | `items_weapon_bow_long_battle_bow` | Cliffkiller、Eaglehorn、Quiveraiden、Wizendraw |

#### Bows（65）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `p66` | Short War Bow | 普通 | `items_weapon_bow_short_war_bow` | Sparkraven |
| `p67` | Long War Bow | 普通 | `items_weapon_bow_long_war_bow` | Blastbark、Bow of the Stars、Goldstrike Arch、Windforce |
| `q59` | Edge Bow | 扩展 | `items_weapon_bow_short_bow` | Bloodraven's Arch、Enigma、Frostarc、Gnat Sting 等 18 件 |
| `q60` | Razor Bow | 扩展 | `items_weapon_bow_hunters_bow` | Firebrander、Riphook、Witherstring |
| `q61` | Cedar Bow | 扩展 | `items_weapon_bow_long_bow` | Artemis' Wrath、Bakou's Sharpshooter、Goldfinger、Kashya's Issue 等 8 件 |
| `q62` | Double Bow | 扩展 | `items_weapon_bow_composite_bow` | — |
| `q63` | Short Siege Bow | 扩展 | `items_weapon_bow_short_battle_bow` | Ancient Piercer |
| `q64` | Long Siege Bow | 扩展 | `items_weapon_bow_long_battle_bow` | Cliffkiller、Eaglehorn、Quiveraiden、Wizendraw |
| `q65` | Rune Bow | 扩展 | `items_weapon_bow_short_war_bow` | Sparkraven |
| `q66` | Gothic Bow | 扩展 | `items_weapon_bow_long_war_bow` | Blastbark、Bow of the Stars、Goldstrike Arch、Windforce |

#### Bows（65）（表7）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q77` | Ceremonial Bow | 扩展 | `items_weapon_bow_reflex_bow` | Lycander's Aim、Scilla's Nimbleness |
| `q80` | Matriarchal Bow | 精英 | `items_weapon_bow_stag_bow` | Fuego |
| `sbb` | Short Battle Bow | 普通 | `items_weapon_bow_short_battle_bow` | Ancient Piercer |
| `sbw` | Short Bow | 普通 | `items_weapon_bow_short_bow` | Bloodraven's Arch、Enigma、Frostarc、Gnat Sting 等 18 件 |
| `swb` | Short War Bow | 普通 | `items_weapon_bow_short_war_bow` | Sparkraven |

### Maces and hammers（60）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0cl` | Cranium Basher | 精英 | `items_weapon_club_club` | Rakanishu's Staff、Woodfist's Arm |
| `0fl` | Dire Flail | 精英 | `items_weapon_mace_flail` | Baezil's Vortex、Grimbold's Flail、Horizon's Tornado、Stormlash 等 5 件 |
| `0gm` | Titan's Maul | 精英 | `items_weapon_hammer_great_maul` | Arreat's Peak、Earth Shifter、Steeldriver、The Cranium Basher |
| `0m0` | Ancient Maul | 精英 | `items_weapon_hammer_maul` | Bloodtree Stump、Windhammer |
| `0ma` | Arcane Mace | 精英 | `items_weapon_mace_mace` | Crushflange、Demonfever、Dreamflange、Sureshrill Frost 等 5 件 |
| `0mt` | Serrated Star | 精英 | `items_weapon_mace_morning_star` | — |
| `0sh` | Shillelagh | 精英 | `items_weapon_club_druid_club` | — |
| `0sp` | Thorned Club | 精英 | `items_weapon_club_spiked_club` | — |
| `0wh` | Military Hammer | 精英 | `items_weapon_hammer_war_hammer` | Earthshaker、Hammer of Bogardan、Ironstone、Schaefer's Hammer 等 5 件 |
| `7cl` | Truncheon | 精英 | `items_weapon_club_club` | Rakanishu's Staff、Woodfist's Arm |

#### Maces and hammers（60）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7fl` | Scourge | 精英 | `items_weapon_mace_flail` | Baezil's Vortex、Grimbold's Flail、Horizon's Tornado、Stormlash 等 5 件 |
| `7gm` | Thunder Maul | 精英 | `items_weapon_hammer_great_maul` | Arreat's Peak、Earth Shifter、Steeldriver、The Cranium Basher |
| `7m7` | Ogre Maul | 精英 | `items_weapon_hammer_maul` | Bloodtree Stump、Windhammer |
| `7ma` | Reinforced Mace | 精英 | `items_weapon_mace_mace` | Crushflange、Demonfever、Dreamflange、Sureshrill Frost 等 5 件 |
| `7mt` | Devil Star | 精英 | `items_weapon_mace_morning_star` | — |
| `7sp` | Tyrant Club | 精英 | `items_weapon_club_spiked_club` | — |
| `7wh` | Legendary Mallet | 精英 | `items_weapon_hammer_war_hammer` | Earthshaker、Hammer of Bogardan、Ironstone、Schaefer's Hammer 等 5 件 |
| `9cl` | Cudgel | 扩展 | `items_weapon_club_club` | Rakanishu's Staff、Woodfist's Arm |
| `9fl` | Knout | 扩展 | `items_weapon_mace_flail` | Baezil's Vortex、Grimbold's Flail、Horizon's Tornado、Stormlash 等 5 件 |
| `9gm` | Martel de Fer | 扩展 | `items_weapon_hammer_great_maul` | Arreat's Peak、Earth Shifter、Steeldriver、The Cranium Basher |

#### Maces and hammers（60）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `9m9` | War Club | 扩展 | `items_weapon_hammer_maul` | Bloodtree Stump、Windhammer |
| `9ma` | Flanged Mace | 扩展 | `items_weapon_mace_mace` | Crushflange、Demonfever、Dreamflange、Sureshrill Frost 等 5 件 |
| `9mt` | Jagged Star | 扩展 | `items_weapon_mace_morning_star` | — |
| `9sh` | Shaman Wand | 扩展 | `items_weapon_club_druid_club` | — |
| `9sp` | Barbed Club | 扩展 | `items_weapon_club_spiked_club` | — |
| `9wh` | Battle Hammer | 扩展 | `items_weapon_hammer_war_hammer` | Earthshaker、Hammer of Bogardan、Ironstone、Schaefer's Hammer 等 5 件 |
| `clb` | Club | 普通 | `items_weapon_club_club` | Rakanishu's Staff、Woodfist's Arm |
| `fla` | Flail | 普通 | `items_weapon_mace_flail` | Baezil's Vortex、Grimbold's Flail、Horizon's Tornado、Stormlash 等 5 件 |
| `gma` | Great Maul | 普通 | `items_weapon_hammer_great_maul` | Arreat's Peak、Earth Shifter、Steeldriver、The Cranium Basher |
| `hdm` | Horadric Malus | 普通 | `items_weapon_hammer_horadric_malus` | — |

#### Maces and hammers（60）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `hfh` | Hellforge Hammer | 普通 | `items_weapon_hammer_hellforge_hammer` | — |
| `leg` | Wirt's Leg | 普通 | `items_weapon_club_wirts_leg` | — |
| `m03` | Mythical Titan's Maul | 普通 | `items_weapon_hammer_great_maul` | Arreat's Peak、Earth Shifter、Steeldriver、The Cranium Basher |
| `m34` | Mythical Shillelagh | 普通 | `items_weapon_club_druid_club` | — |
| `m41` | Mythical Thorned Club | 普通 | `items_weapon_club_spiked_club` | — |
| `m43` | Mythical Dire Flail | 普通 | `items_weapon_mace_flail` | Baezil's Vortex、Grimbold's Flail、Horizon's Tornado、Stormlash 等 5 件 |
| `m44` | Mythical Military Hammer | 普通 | `items_weapon_hammer_war_hammer` | Earthshaker、Hammer of Bogardan、Ironstone、Schaefer's Hammer 等 5 件 |
| `m45` | Mythical Ancient Maul | 普通 | `items_weapon_hammer_maul` | Bloodtree Stump、Windhammer |
| `mac` | Mace | 普通 | `items_weapon_mace_mace` | Crushflange、Demonfever、Dreamflange、Sureshrill Frost 等 5 件 |
| `mau` | Maul | 普通 | `items_weapon_hammer_maul` | Bloodtree Stump、Windhammer |

#### Maces and hammers（60）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `mst` | Morning Star | 普通 | `items_weapon_mace_morning_star` | — |
| `p15` | Club | 普通 | `items_weapon_club_club` | Rakanishu's Staff、Woodfist's Arm |
| `p19` | Spiked Club | 普通 | `items_weapon_club_spiked_club` | — |
| `p20` | Mace | 普通 | `items_weapon_mace_mace` | Crushflange、Demonfever、Dreamflange、Sureshrill Frost 等 5 件 |
| `p21` | Morning Star | 普通 | `items_weapon_mace_morning_star` | — |
| `p22` | Flail | 普通 | `items_weapon_mace_flail` | Baezil's Vortex、Grimbold's Flail、Horizon's Tornado、Stormlash 等 5 件 |
| `p23` | War Hammer | 普通 | `items_weapon_hammer_war_hammer` | Earthshaker、Hammer of Bogardan、Ironstone、Schaefer's Hammer 等 5 件 |
| `p24` | Maul | 普通 | `items_weapon_hammer_maul` | Bloodtree Stump、Windhammer |
| `p25` | Great Maul | 普通 | `items_weapon_hammer_great_maul` | Arreat's Peak、Earth Shifter、Steeldriver、The Cranium Basher |
| `q14` | Cudgel | 扩展 | `items_weapon_club_club` | Rakanishu's Staff、Woodfist's Arm |

#### Maces and hammers（60）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q18` | Barbed Club | 扩展 | `items_weapon_club_spiked_club` | — |
| `q19` | Flanged Mace | 扩展 | `items_weapon_mace_mace` | Crushflange、Demonfever、Dreamflange、Sureshrill Frost 等 5 件 |
| `q20` | Jagged Star | 扩展 | `items_weapon_mace_morning_star` | — |
| `q21` | Knout | 扩展 | `items_weapon_mace_flail` | Baezil's Vortex、Grimbold's Flail、Horizon's Tornado、Stormlash 等 5 件 |
| `q22` | Battle Hammer | 扩展 | `items_weapon_hammer_war_hammer` | Earthshaker、Hammer of Bogardan、Ironstone、Schaefer's Hammer 等 5 件 |
| `q23` | War Club | 扩展 | `items_weapon_hammer_maul` | Bloodtree Stump、Windhammer |
| `q24` | Martel de Fer | 扩展 | `items_weapon_hammer_great_maul` | Arreat's Peak、Earth Shifter、Steeldriver、The Cranium Basher |
| `shc` | Oak Branch | 普通 | `items_weapon_club_druid_club` | — |
| `spc` | Spiked Club | 普通 | `items_weapon_club_spiked_club` | — |
| `whm` | War Hammer | 普通 | `items_weapon_hammer_war_hammer` | Earthshaker、Hammer of Bogardan、Ironstone、Schaefer's Hammer 等 5 件 |

### Wands and scepters（50）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0bw` | Callous Wand | 精英 | `items_weapon_wand_bone_wand` | — |
| `0gp` | Seraphic Scepter | 精英 | `items_weapon_scepter_great_scepter` | Redeemer of the Light |
| `0gw` | Demonic Wand | 精英 | `items_weapon_wand_grim_wand` | Death's Web、Ume's Lament |
| `0qs` | Holy Scepter | 精英 | `items_weapon_scepter_grand_scepter` | Blessed Avenger、Rusthandle、The Fetid Sprinkler |
| `0wn` | Sacred Wand | 精英 | `items_weapon_wand_wand` | Rusalka's Femur、Secret of the Ooze、Suicide Branch |
| `0ws` | Blessed Scepter | 精英 | `items_weapon_scepter_war_scepter` | Astreon's Iron Ward、Demon Bane、Hand of Blessed Light、Stormeye |
| `0yw` | Sepulcher Wand | 精英 | `items_weapon_wand_yew_wand` | Carin Shard、Maelstrom、Necromonic Tool |
| `5sc` | Celestial Scepter | 精英 | `items_weapon_scepter_scepter` | Agent of the Light、Demon Slayer、Heaven's Light、Holy Icon 等 13 件 |
| `7bw` | Lich Wand | 精英 | `items_weapon_wand_bone_wand` | — |
| `7gw` | Unearthed Wand | 精英 | `items_weapon_wand_grim_wand` | Death's Web、Ume's Lament |

#### Wands and scepters（50）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7qs` | Seraph Rod | 精英 | `items_weapon_scepter_grand_scepter` | Blessed Avenger、Rusthandle、The Fetid Sprinkler |
| `7sc` | Mighty Scepter | 精英 | `items_weapon_scepter_scepter` | Agent of the Light、Demon Slayer、Heaven's Light、Holy Icon 等 13 件 |
| `7wn` | Polished Wand | 精英 | `items_weapon_wand_wand` | Rusalka's Femur、Secret of the Ooze、Suicide Branch |
| `7ws` | Caduceus | 精英 | `items_weapon_scepter_war_scepter` | Astreon's Iron Ward、Demon Bane、Hand of Blessed Light、Stormeye |
| `7yw` | Ghost Wand | 精英 | `items_weapon_wand_yew_wand` | Carin Shard、Maelstrom、Necromonic Tool |
| `9bw` | Tomb Wand | 扩展 | `items_weapon_wand_bone_wand` | — |
| `9gp` | Consecrated Scepter | 扩展 | `items_weapon_scepter_great_scepter` | Redeemer of the Light |
| `9gw` | Grave Wand | 扩展 | `items_weapon_wand_grim_wand` | Death's Web、Ume's Lament |
| `9qs` | Holy Water Sprinkler | 扩展 | `items_weapon_scepter_grand_scepter` | Blessed Avenger、Rusthandle、The Fetid Sprinkler |
| `9sc` | Rune Scepter | 扩展 | `items_weapon_scepter_scepter` | Agent of the Light、Demon Slayer、Heaven's Light、Holy Icon 等 13 件 |

#### Wands and scepters（50）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `9wn` | Burnt Wand | 扩展 | `items_weapon_wand_wand` | Rusalka's Femur、Secret of the Ooze、Suicide Branch |
| `9ws` | Divine Scepter | 扩展 | `items_weapon_scepter_war_scepter` | Astreon's Iron Ward、Demon Bane、Hand of Blessed Light、Stormeye |
| `9yw` | Petrified Wand | 扩展 | `items_weapon_wand_yew_wand` | Carin Shard、Maelstrom、Necromonic Tool |
| `bwn` | Bone Wand | 普通 | `items_weapon_wand_bone_wand` | — |
| `gsc` | Grand Scepter | 普通 | `items_weapon_scepter_grand_scepter` | Blessed Avenger、Rusthandle、The Fetid Sprinkler |
| `gsp` | Great Scepter | 普通 | `items_weapon_scepter_great_scepter` | Redeemer of the Light |
| `gwn` | Grim Wand | 普通 | `items_weapon_wand_grim_wand` | Death's Web、Ume's Lament |
| `m04` | Mythical Demonic Wand | 普通 | `items_weapon_wand_grim_wand` | Death's Web、Ume's Lament |
| `m12` | Mythical Seraphic Scepter | 普通 | `items_weapon_scepter_great_scepter` | Redeemer of the Light |
| `m17` | Mythical Celestial Scepter | 普通 | `items_weapon_scepter_scepter` | Agent of the Light、Demon Slayer、Heaven's Light、Holy Icon 等 13 件 |

#### Wands and scepters（50）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `m23` | Mythical Sepulcher Wand | 普通 | `items_weapon_wand_yew_wand` | Carin Shard、Maelstrom、Necromonic Tool |
| `m42` | Mythical Blessed Scepter | 普通 | `items_weapon_scepter_war_scepter` | Astreon's Iron Ward、Demon Bane、Hand of Blessed Light、Stormeye |
| `p11` | Wand | 普通 | `items_weapon_wand_wand` | Rusalka's Femur、Secret of the Ooze、Suicide Branch |
| `p12` | Yew Wand | 普通 | `items_weapon_wand_yew_wand` | Carin Shard、Maelstrom、Necromonic Tool |
| `p13` | Bone Wand | 普通 | `items_weapon_wand_bone_wand` | — |
| `p14` | Grim Wand | 普通 | `items_weapon_wand_grim_wand` | Death's Web、Ume's Lament |
| `p16` | Scepter | 普通 | `items_weapon_scepter_scepter` | Agent of the Light、Demon Slayer、Heaven's Light、Holy Icon 等 13 件 |
| `p17` | Grand Scepter | 普通 | `items_weapon_scepter_grand_scepter` | Blessed Avenger、Rusthandle、The Fetid Sprinkler |
| `p18` | War Scepter | 普通 | `items_weapon_scepter_war_scepter` | Astreon's Iron Ward、Demon Bane、Hand of Blessed Light、Stormeye |
| `q10` | Burnt Wand | 扩展 | `items_weapon_wand_wand` | Rusalka's Femur、Secret of the Ooze、Suicide Branch |

#### Wands and scepters（50）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q11` | Petrified Wand | 扩展 | `items_weapon_wand_yew_wand` | Carin Shard、Maelstrom、Necromonic Tool |
| `q12` | Tomb Wand | 扩展 | `items_weapon_wand_bone_wand` | — |
| `q13` | Grave Wand | 扩展 | `items_weapon_wand_grim_wand` | Death's Web、Ume's Lament |
| `q15` | Rune Scepter | 扩展 | `items_weapon_scepter_scepter` | Agent of the Light、Demon Slayer、Heaven's Light、Holy Icon 等 13 件 |
| `q16` | Holy Water Sprinkler | 扩展 | `items_weapon_scepter_grand_scepter` | Blessed Avenger、Rusthandle、The Fetid Sprinkler |
| `q17` | Divine Scepter | 扩展 | `items_weapon_scepter_war_scepter` | Astreon's Iron Ward、Demon Bane、Hand of Blessed Light、Stormeye |
| `scp` | Scepter | 普通 | `items_weapon_scepter_scepter` | Agent of the Light、Demon Slayer、Heaven's Light、Holy Icon 等 13 件 |
| `wnd` | Wand | 普通 | `items_weapon_wand_wand` | Rusalka's Femur、Secret of the Ooze、Suicide Branch |
| `wsp` | War Scepter | 普通 | `items_weapon_scepter_war_scepter` | Astreon's Iron Ward、Demon Bane、Hand of Blessed Light、Stormeye |
| `ywn` | Yew Wand | 普通 | `items_weapon_wand_yew_wand` | Carin Shard、Maelstrom、Necromonic Tool |

### Daggers（46）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0bk` | Balanced Dagger | 精英 | `items_weapon_knife_balanced_knife` | The Surgeon |
| `0bl` | Ancient Spike | 精英 | `items_weapon_knife_blade` | Anguirel、Blade of the Fallen Angel、Ghostflame、Spectral Shard 等 5 件 |
| `0dg` | Carved Bone | 精英 | `items_weapon_knife_dagger` | Bloodpact Shard、Famine、Gull、Jr Eyes 等 17 件 |
| `0di` | Mithral Knife | 精英 | `items_weapon_knife_dirk` | Heart Carver、Requier's Skill、The Diggler |
| `0kr` | Fang Knife | 精英 | `items_weapon_knife_kriss` | The Golden Spike |
| `0rd` | Ceremonial Dagger | 精英 | `items_weapon_knife_ceremonial_dagger` | The Last Rites |
| `0tk` | Throwing Dagger | 精英 | `items_weapon_knife_throwing_knife` | Death's Game、Deathbit、Sunset of the Eastern Sun、The Trainee's Shuriken |
| `7bk` | Winged Knife | 精英 | `items_weapon_knife_balanced_knife` | The Surgeon |
| `7bl` | Legend Spike | 精英 | `items_weapon_knife_blade` | Anguirel、Blade of the Fallen Angel、Ghostflame、Spectral Shard 等 5 件 |
| `7dg` | Bone Knife | 精英 | `items_weapon_knife_dagger` | Bloodpact Shard、Famine、Gull、Jr Eyes 等 17 件 |

#### Daggers（46）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7di` | Mithral Point | 精英 | `items_weapon_knife_dirk` | Heart Carver、Requier's Skill、The Diggler |
| `7kr` | Fanged Knife | 精英 | `items_weapon_knife_kriss` | The Golden Spike |
| `7tk` | Flying Knife | 精英 | `items_weapon_knife_throwing_knife` | Death's Game、Deathbit、Sunset of the Eastern Sun、The Trainee's Shuriken |
| `9bk` | War Dart | 扩展 | `items_weapon_knife_balanced_knife` | The Surgeon |
| `9bl` | Stilleto | 扩展 | `items_weapon_knife_blade` | Anguirel、Blade of the Fallen Angel、Ghostflame、Spectral Shard 等 5 件 |
| `9dg` | Poignard | 扩展 | `items_weapon_knife_dagger` | Bloodpact Shard、Famine、Gull、Jr Eyes 等 17 件 |
| `9di` | Rondel | 扩展 | `items_weapon_knife_dirk` | Heart Carver、Requier's Skill、The Diggler |
| `9kr` | Cinquedeas | 扩展 | `items_weapon_knife_kriss` | The Golden Spike |
| `9rd` | Sacrificial Dagger | 扩展 | `items_weapon_knife_ceremonial_dagger` | The Last Rites |
| `9tk` | Battle Dart | 扩展 | `items_weapon_knife_throwing_knife` | Death's Game、Deathbit、Sunset of the Eastern Sun、The Trainee's Shuriken |

#### Daggers（46）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `bkf` | Balanced Knife | 普通 | `items_weapon_knife_balanced_knife` | The Surgeon |
| `bld` | Blade | 普通 | `items_weapon_knife_blade` | Anguirel、Blade of the Fallen Angel、Ghostflame、Spectral Shard 等 5 件 |
| `d33` | Decoy Gidbinn | 普通 | `items_weapon_knife_decoy_dagger` | — |
| `dgr` | Dagger | 普通 | `items_weapon_knife_dagger` | Bloodpact Shard、Famine、Gull、Jr Eyes 等 17 件 |
| `dir` | Dirk | 普通 | `items_weapon_knife_dirk` | Heart Carver、Requier's Skill、The Diggler |
| `fsk` | Fuma Shuriken | 扩展 | `items_weapon_knife_shuriken` | Quick Death |
| `g33` | The Gidbinn | 普通 | `items_weapon_knife_gidbinn` | — |
| `kgk` | Kagekiri | 精英 | `items_weapon_knife_shuriken` | Quick Death |
| `kri` | Kriss | 普通 | `items_weapon_knife_kriss` | The Golden Spike |
| `m08` | Mythical Balanced Dagger | 普通 | `items_weapon_knife_balanced_knife` | The Surgeon |

#### Daggers（46）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `m14` | Mythical Ceremonial Dagger | 普通 | `items_weapon_knife_ceremonial_dagger` | The Last Rites |
| `m27` | Mythical Balanced Dagger | 普通 | `items_weapon_knife_balanced_knife` | The Surgeon |
| `m39` | Mythical Kagekiri | 普通 | `items_weapon_knife_shuriken` | Quick Death |
| `m47` | Mythical Ancient Spike | 普通 | `items_weapon_knife_blade` | Anguirel、Blade of the Fallen Angel、Ghostflame、Spectral Shard 等 5 件 |
| `nrd` | Ritualistic Dagger | 普通 | `items_weapon_knife_ceremonial_dagger` | The Last Rites |
| `p40` | Dagger | 普通 | `items_weapon_knife_dagger` | Bloodpact Shard、Famine、Gull、Jr Eyes 等 17 件 |
| `p41` | Dirk | 普通 | `items_weapon_knife_dirk` | Heart Carver、Requier's Skill、The Diggler |
| `p42` | Kriss | 普通 | `items_weapon_knife_kriss` | The Golden Spike |
| `p43` | Blade | 普通 | `items_weapon_knife_blade` | Anguirel、Blade of the Fallen Angel、Ghostflame、Spectral Shard 等 5 件 |
| `q39` | Poignard | 扩展 | `items_weapon_knife_dagger` | Bloodpact Shard、Famine、Gull、Jr Eyes 等 17 件 |

#### Daggers（46）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q40` | Rondel | 扩展 | `items_weapon_knife_dirk` | Heart Carver、Requier's Skill、The Diggler |
| `q41` | Cinquedeas | 扩展 | `items_weapon_knife_kriss` | The Golden Spike |
| `q42` | Stilleto | 扩展 | `items_weapon_knife_blade` | Anguirel、Blade of the Fallen Angel、Ghostflame、Spectral Shard 等 5 件 |
| `q71` | Battle Dart | 扩展 | `items_weapon_knife_throwing_knife` | Death's Game、Deathbit、Sunset of the Eastern Sun、The Trainee's Shuriken |
| `srk` | Shuriken | 普通 | `items_weapon_knife_shuriken` | Quick Death |
| `tkf` | Throwing Knife | 普通 | `items_weapon_knife_throwing_knife` | Death's Game、Deathbit、Sunset of the Eastern Sun、The Trainee's Shuriken |

### Polearms（45）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0b7` | Urgrosh | 精英 | `items_weapon_polearm_bardiche` | Bonehew、Dimoak's Hew、Eron's Bardiche、The Meat Scraper |
| `0h0` | Guardian | 精英 | `items_weapon_polearm_halberd` | Husoldal Evo、Infidel's Rule、Woestave |
| `0ns` | Soul Scythe | 精英 | `items_weapon_polearm_necroscythe2` | — |
| `0pa` | Royal Partizan | 精英 | `items_weapon_polearm_poleaxe` | Bill of the Crane Shamans、Call of the Guardian、Defender of the Highlands、Eternal Reign 等 16 件 |
| `0s8` | Shadow Scythe | 精英 | `items_weapon_polearm_scythe` | Blade of Corruption、Blade of Oblivion、Blade of the Reaper、Bone Reaver 等 8 件 |
| `0sy` | Soul Destroyer | 精英 | `items_weapon_polearm_necroscythe2` | — |
| `0vo` | Pole Gauche | 精英 | `items_weapon_polearm_voulge` | Blackleach Blade、Lawful Arm、Steelgoad |
| `0wc` | Death Reaper | 精英 | `items_weapon_polearm_war_scythe` | Eternal Rest、Grim's Burning Dead、Stormspire、The Grim Reaper |
| `7h7` | Great Poleaxe | 精英 | `items_weapon_polearm_halberd` | Husoldal Evo、Infidel's Rule、Woestave |
| `7o7` | Ogre Axe | 精英 | `items_weapon_polearm_bardiche` | Bonehew、Dimoak's Hew、Eron's Bardiche、The Meat Scraper |

#### Polearms（45）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `7pa` | Cryptic Axe | 精英 | `items_weapon_polearm_poleaxe` | Bill of the Crane Shamans、Call of the Guardian、Defender of the Highlands、Eternal Reign 等 16 件 |
| `7s8` | Thresher | 精英 | `items_weapon_polearm_scythe` | Blade of Corruption、Blade of Oblivion、Blade of the Reaper、Bone Reaver 等 8 件 |
| `7vo` | Colossus Voulge | 精英 | `items_weapon_polearm_voulge` | Blackleach Blade、Lawful Arm、Steelgoad |
| `7wc` | Giant Thresher | 精英 | `items_weapon_polearm_war_scythe` | Eternal Rest、Grim's Burning Dead、Stormspire、The Grim Reaper |
| `9b7` | Lochaber Axe | 扩展 | `items_weapon_polearm_bardiche` | Bonehew、Dimoak's Hew、Eron's Bardiche、The Meat Scraper |
| `9h9` | Bec-de-Corbin | 扩展 | `items_weapon_polearm_halberd` | Husoldal Evo、Infidel's Rule、Woestave |
| `9ns` | Dire Scythe | 扩展 | `items_weapon_polearm_necroscythe2` | — |
| `9pa` | Partizan | 扩展 | `items_weapon_polearm_poleaxe` | Bill of the Crane Shamans、Call of the Guardian、Defender of the Highlands、Eternal Reign 等 16 件 |
| `9s8` | Battle Scythe | 扩展 | `items_weapon_polearm_scythe` | Blade of Corruption、Blade of Oblivion、Blade of the Reaper、Bone Reaver 等 8 件 |
| `9sy` | Doom Blade | 扩展 | `items_weapon_polearm_necroscythe2` | — |

#### Polearms（45）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `9vo` | Bill | 扩展 | `items_weapon_polearm_voulge` | Blackleach Blade、Lawful Arm、Steelgoad |
| `9wc` | Grim Scythe | 扩展 | `items_weapon_polearm_war_scythe` | Eternal Rest、Grim's Burning Dead、Stormspire、The Grim Reaper |
| `bar` | Bardiche | 普通 | `items_weapon_polearm_bardiche` | Bonehew、Dimoak's Hew、Eron's Bardiche、The Meat Scraper |
| `hal` | Halberd | 普通 | `items_weapon_polearm_halberd` | Husoldal Evo、Infidel's Rule、Woestave |
| `m05` | Mythical Soul Destroyer | 普通 | `items_weapon_polearm_necroscythe2` | — |
| `m49` | Mythical Death Reaper | 普通 | `items_weapon_polearm_war_scythe` | Eternal Rest、Grim's Burning Dead、Stormspire、The Grim Reaper |
| `m59` | Mythical Demonic Scythe | 普通 | `items_weapon_polearm_necroscythe2` | — |
| `nsy` | Wretched Scythe | 普通 | `items_weapon_polearm_necroscythe2` | — |
| `p49` | Bardiche | 普通 | `items_weapon_polearm_bardiche` | Bonehew、Dimoak's Hew、Eron's Bardiche、The Meat Scraper |
| `p50` | Voulge | 普通 | `items_weapon_polearm_voulge` | Blackleach Blade、Lawful Arm、Steelgoad |

#### Polearms（45）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `p51` | Scythe | 普通 | `items_weapon_polearm_scythe` | Blade of Corruption、Blade of Oblivion、Blade of the Reaper、Bone Reaver 等 8 件 |
| `p52` | Poleaxe | 普通 | `items_weapon_polearm_poleaxe` | Bill of the Crane Shamans、Call of the Guardian、Defender of the Highlands、Eternal Reign 等 16 件 |
| `p53` | Halberd | 普通 | `items_weapon_polearm_halberd` | Husoldal Evo、Infidel's Rule、Woestave |
| `p54` | War Scythe | 普通 | `items_weapon_polearm_war_scythe` | Eternal Rest、Grim's Burning Dead、Stormspire、The Grim Reaper |
| `pax` | Poleaxe | 普通 | `items_weapon_polearm_poleaxe` | Bill of the Crane Shamans、Call of the Guardian、Defender of the Highlands、Eternal Reign 等 16 件 |
| `q48` | Lochaber Axe | 扩展 | `items_weapon_polearm_bardiche` | Bonehew、Dimoak's Hew、Eron's Bardiche、The Meat Scraper |
| `q49` | Bill | 扩展 | `items_weapon_polearm_voulge` | Blackleach Blade、Lawful Arm、Steelgoad |
| `q50` | Battle Scythe | 扩展 | `items_weapon_polearm_scythe` | Blade of Corruption、Blade of Oblivion、Blade of the Reaper、Bone Reaver 等 8 件 |
| `q51` | Partizan | 扩展 | `items_weapon_polearm_poleaxe` | Bill of the Crane Shamans、Call of the Guardian、Defender of the Highlands、Eternal Reign 等 16 件 |
| `q52` | Bec-de-Corbin | 扩展 | `items_weapon_polearm_halberd` | Husoldal Evo、Infidel's Rule、Woestave |

#### Polearms（45）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q53` | Grim Scythe | 扩展 | `items_weapon_polearm_war_scythe` | Eternal Rest、Grim's Burning Dead、Stormspire、The Grim Reaper |
| `scy` | Scythe | 普通 | `items_weapon_polearm_scythe` | Blade of Corruption、Blade of Oblivion、Blade of the Reaper、Bone Reaver 等 8 件 |
| `syn` | Dread Scythe | 普通 | `items_weapon_polearm_necroscythe2` | — |
| `vou` | Voulge | 普通 | `items_weapon_polearm_voulge` | Blackleach Blade、Lawful Arm、Steelgoad |
| `wsc` | War Scythe | 普通 | `items_weapon_polearm_war_scythe` | Eternal Rest、Grim's Burning Dead、Stormspire、The Grim Reaper |

### Staves（36）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `1bs` | Mage Staff | 精英 | `items_weapon_staff_battle_staff` | Morquan's Aura、The Salamander、Warpspear |
| `1cs` | Petrified Staff | 精英 | `items_weapon_staff_gnarled_staff` | Phenom's Rule |
| `1ls` | Mystic Staff | 精英 | `items_weapon_staff_long_staff` | Ribcracker、Serpent Lord、The Fradstik |
| `1ss` | Elder Cane | 精英 | `items_weapon_staff_short_staff` | Bane Ash、Burning Sands、Doomspire、Dragon Staff 等 11 件 |
| `1ws` | Arcane Staff | 精英 | `items_weapon_staff_war_staff` | The Iron Jang Bong、Yoyo's Sanity |
| `6bs` | Shillelah | 精英 | `items_weapon_staff_battle_staff` | Morquan's Aura、The Salamander、Warpspear |
| `6cs` | Elder Staff | 精英 | `items_weapon_staff_gnarled_staff` | Phenom's Rule |
| `6ls` | Stalagmite | 精英 | `items_weapon_staff_long_staff` | Ribcracker、Serpent Lord、The Fradstik |
| `6ss` | Walking Stick | 精英 | `items_weapon_staff_short_staff` | Bane Ash、Burning Sands、Doomspire、Dragon Staff 等 11 件 |
| `6ws` | Archon Staff | 精英 | `items_weapon_staff_war_staff` | The Iron Jang Bong、Yoyo's Sanity |

#### Staves（36）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `8bs` | Gothic Staff | 扩展 | `items_weapon_staff_battle_staff` | Morquan's Aura、The Salamander、Warpspear |
| `8cs` | Cedar Staff | 扩展 | `items_weapon_staff_gnarled_staff` | Phenom's Rule |
| `8ls` | Quarterstaff | 扩展 | `items_weapon_staff_long_staff` | Ribcracker、Serpent Lord、The Fradstik |
| `8ss` | Jo Staff | 扩展 | `items_weapon_staff_short_staff` | Bane Ash、Burning Sands、Doomspire、Dragon Staff 等 11 件 |
| `8ws` | Rune Staff | 扩展 | `items_weapon_staff_war_staff` | The Iron Jang Bong、Yoyo's Sanity |
| `bst` | Battle Staff | 普通 | `items_weapon_staff_battle_staff` | Morquan's Aura、The Salamander、Warpspear |
| `cst` | Gnarled Staff | 普通 | `items_weapon_staff_gnarled_staff` | Phenom's Rule |
| `hst` | Horadric Staff | 普通 | `items_weapon_staff_horadric_staff` | — |
| `lst` | Long Staff | 普通 | `items_weapon_staff_long_staff` | Ribcracker、Serpent Lord、The Fradstik |
| `m11` | Mythical Arcane Staff | 普通 | `items_weapon_staff_war_staff` | The Iron Jang Bong、Yoyo's Sanity |

#### Staves（36）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `m29` | Mythical Petrified Staff | 普通 | `items_weapon_staff_gnarled_staff` | Phenom's Rule |
| `m36` | Mythical Mage Staff | 普通 | `items_weapon_staff_battle_staff` | Morquan's Aura、The Salamander、Warpspear |
| `m50` | Mythical Mystic Staff | 普通 | `items_weapon_staff_long_staff` | Ribcracker、Serpent Lord、The Fradstik |
| `msf` | Staff of Kings | 普通 | `items_weapon_staff_staff_of_the_kings` | — |
| `p55` | Short Staff | 普通 | `items_weapon_staff_short_staff` | Bane Ash、Burning Sands、Doomspire、Dragon Staff 等 11 件 |
| `p56` | Long Staff | 普通 | `items_weapon_staff_long_staff` | Ribcracker、Serpent Lord、The Fradstik |
| `p57` | Gnarled Staff | 普通 | `items_weapon_staff_gnarled_staff` | Phenom's Rule |
| `p58` | Battle Staff | 普通 | `items_weapon_staff_battle_staff` | Morquan's Aura、The Salamander、Warpspear |
| `p59` | War Staff | 普通 | `items_weapon_staff_war_staff` | The Iron Jang Bong、Yoyo's Sanity |
| `q54` | Jo Staff | 扩展 | `items_weapon_staff_short_staff` | Bane Ash、Burning Sands、Doomspire、Dragon Staff 等 11 件 |

#### Staves（36）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q55` | Quarterstaff | 扩展 | `items_weapon_staff_long_staff` | Ribcracker、Serpent Lord、The Fradstik |
| `q56` | Cedar Staff | 扩展 | `items_weapon_staff_gnarled_staff` | Phenom's Rule |
| `q57` | Gothic Staff | 扩展 | `items_weapon_staff_battle_staff` | Morquan's Aura、The Salamander、Warpspear |
| `q58` | Rune Staff | 扩展 | `items_weapon_staff_war_staff` | The Iron Jang Bong、Yoyo's Sanity |
| `sst` | Short Staff | 普通 | `items_weapon_staff_short_staff` | Bane Ash、Burning Sands、Doomspire、Dragon Staff 等 11 件 |
| `wst` | War Staff | 普通 | `items_weapon_staff_war_staff` | The Iron Jang Bong、Yoyo's Sanity |

### Claws（35）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `0kl` | Raging Knuckle | 精英 | `items_weapon_h2h_brass_knuckle` | Manifer of Slugger |
| `0rm` | Wrecking Arm | 精英 | `items_weapon_h2h_arm` | — |
| `7ar` | Suwayyah | 精英 | `items_weapon_h2h_katar` | Black Gypsum、Burning Sleeve、Ghoul's Touch、Jade Talon 等 6 件 |
| `7cs` | Battle Cestus | 精英 | `items_weapon_h2h_hatchet_hands` | Shadow Slice |
| `7lw` | Feral Claws | 精英 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `7qr` | Scissors Suwayyah | 精英 | `items_weapon_h2h_scissors_katar` | Royal Grapple |
| `7tw` | Runic Talons | 精英 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `7wb` | Wrist Sword | 精英 | `items_weapon_h2h_katar` | Black Gypsum、Burning Sleeve、Ghoul's Touch、Jade Talon 等 6 件 |
| `7xf` | War Fist | 精英 | `items_weapon_h2h_hatchet_hands` | Shadow Slice |
| `9ar` | Quhab | 扩展 | `items_weapon_h2h_katar` | Black Gypsum、Burning Sleeve、Ghoul's Touch、Jade Talon 等 6 件 |

#### Claws（35）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `9cs` | Hand Scythe | 扩展 | `items_weapon_h2h_hatchet_hands` | Shadow Slice |
| `9kl` | Tekko | 扩展 | `items_weapon_h2h_brass_knuckle` | Manifer of Slugger |
| `9lw` | Greater Claws | 扩展 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `9qr` | Scissors Quhab | 扩展 | `items_weapon_h2h_scissors_katar` | Royal Grapple |
| `9rm` | Rock Buster | 扩展 | `items_weapon_h2h_arm` | — |
| `9tw` | Greater Talons | 扩展 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `9wb` | Wrist Spike | 扩展 | `items_weapon_h2h_katar` | Black Gypsum、Burning Sleeve、Ghoul's Touch、Jade Talon 等 6 件 |
| `9xf` | Fascia | 扩展 | `items_weapon_h2h_hatchet_hands` | Shadow Slice |
| `arm` | Battering Arm | 普通 | `items_weapon_h2h_arm` | — |
| `axf` | Hatchet Hands | 普通 | `items_weapon_h2h_hatchet_hands` | Shadow Slice |

#### Claws（35）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `btl` | Blade Talons | 普通 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `ces` | Cestus | 普通 | `items_weapon_h2h_hatchet_hands` | Shadow Slice |
| `clw` | Claws | 普通 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `kkl` | Brass Knuckle | 普通 | `items_weapon_h2h_brass_knuckle` | Manifer of Slugger |
| `ktr` | Katar | 普通 | `items_weapon_h2h_katar` | Black Gypsum、Burning Sleeve、Ghoul's Touch、Jade Talon 等 6 件 |
| `m13` | Mythical Scissors Suwayyah | 普通 | `items_weapon_h2h_scissors_katar` | Royal Grapple |
| `m51` | Mythical Raging Knuckle | 普通 | `items_weapon_h2h_brass_knuckle` | Manifer of Slugger |
| `m52` | Mythical Wrecking Arm | 普通 | `items_weapon_h2h_arm` | — |
| `m58` | Mythical Runic Talons | 普通 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `q73` | Greater Talons | 扩展 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |

#### Claws（35）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `q74` | Wrist Sword | 精英 | `items_weapon_h2h_katar` | Black Gypsum、Burning Sleeve、Ghoul's Touch、Jade Talon 等 6 件 |
| `q75` | Battle Cestus | 精英 | `items_weapon_h2h_hatchet_hands` | Shadow Slice |
| `q76` | Feral Claws | 精英 | `items_weapon_h2h_claws` | Bartuc's Cut-Throat、Clavo Platino、Diamond Cuff、Doom's Apprentice 等 20 件 |
| `skr` | Scissors Katar | 普通 | `items_weapon_h2h_scissors_katar` | Royal Grapple |
| `wrb` | Wrist Blade | 普通 | `items_weapon_h2h_katar` | Black Gypsum、Burning Sleeve、Ghoul's Touch、Jade Talon 等 6 件 |

### Crossbows（26）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `1hx` | Odysseus Crossbow | 精英 | `items_weapon_bow_heavy_crossbow` | — |
| `1lx` | Choice Crossbow | 精英 | `items_weapon_bow_light_crossbow` | Rapid Frenzy |
| `1mx` | Marksman Crossbow | 精英 | `items_weapon_bow_crossbow` | Cataclysm、Deadly Hunter、Firespitter、Scope of the Hawk 等 5 件 |
| `1rx` | Assassin Crossbow | 精英 | `items_weapon_bow_repeating_crossbow` | — |
| `6hx` | Colossus Crossbow | 精英 | `items_weapon_bow_heavy_crossbow` | — |
| `6lx` | Pellet Bow | 精英 | `items_weapon_bow_light_crossbow` | Rapid Frenzy |
| `6mx` | Gorgon Crossbow | 精英 | `items_weapon_bow_crossbow` | Cataclysm、Deadly Hunter、Firespitter、Scope of the Hawk 等 5 件 |
| `6rx` | Demon Crossbow | 精英 | `items_weapon_bow_repeating_crossbow` | — |
| `8hx` | Balista | 扩展 | `items_weapon_bow_heavy_crossbow` | — |
| `8lx` | Arbalest | 扩展 | `items_weapon_bow_light_crossbow` | Rapid Frenzy |

#### Crossbows（26）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `8mx` | Siege Crossbow | 扩展 | `items_weapon_bow_crossbow` | Cataclysm、Deadly Hunter、Firespitter、Scope of the Hawk 等 5 件 |
| `8rx` | Chu-Ko-Nu | 扩展 | `items_weapon_bow_repeating_crossbow` | — |
| `hxb` | Heavy Crossbow | 普通 | `items_weapon_bow_heavy_crossbow` | — |
| `lxb` | Light Crossbow | 普通 | `items_weapon_bow_light_crossbow` | Rapid Frenzy |
| `m02` | Mythical Odysseus Crossbow | 普通 | `items_weapon_bow_heavy_crossbow` | — |
| `m25` | Mythical Marksman Crossbow | 普通 | `items_weapon_bow_crossbow` | Cataclysm、Deadly Hunter、Firespitter、Scope of the Hawk 等 5 件 |
| `mxb` | Crossbow | 普通 | `items_weapon_bow_crossbow` | Cataclysm、Deadly Hunter、Firespitter、Scope of the Hawk 等 5 件 |
| `p68` | Light Crossbow | 普通 | `items_weapon_bow_light_crossbow` | Rapid Frenzy |
| `p69` | Crossbow | 普通 | `items_weapon_bow_crossbow` | Cataclysm、Deadly Hunter、Firespitter、Scope of the Hawk 等 5 件 |
| `p70` | Heavy Crossbow | 普通 | `items_weapon_bow_heavy_crossbow` | — |

#### Crossbows（26）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `p71` | Repeating Crossbow | 普通 | `items_weapon_bow_repeating_crossbow` | — |
| `q67` | Arbalest | 扩展 | `items_weapon_bow_light_crossbow` | Rapid Frenzy |
| `q68` | Siege Crossbow | 扩展 | `items_weapon_bow_crossbow` | Cataclysm、Deadly Hunter、Firespitter、Scope of the Hawk 等 5 件 |
| `q69` | Balista | 扩展 | `items_weapon_bow_heavy_crossbow` | — |
| `q70` | Chu-Ko-Nu | 扩展 | `items_weapon_bow_repeating_crossbow` | — |
| `rxb` | Repeating Crossbow | 普通 | `items_weapon_bow_repeating_crossbow` | — |

### Orbs（19）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `m07` | Mythical Dimensional Shard | 普通 | `items_weapon_orb_dragon_stone` | Death's Fathom、Orb of the Red Dragon、The Oculus |
| `ob1` | Eagle Orb | 普通 | `items_weapon_orb_eagle_orb` | Xiao Ji Ji |
| `ob2` | Sacred Globe | 普通 | `items_weapon_orb_sacred_globe` | Cruel Heart、Eschuta's Temper |
| `ob3` | Smoked Sphere | 普通 | `items_weapon_orb_smoked_sphere` | Hell's Torment |
| `ob4` | Clasped Orb | 普通 | `items_weapon_orb_clasped_orb` | Apocalypse Stone、Auraura's Jewel、Azimuth's Regard、Drannor's Claw 等 9 件 |
| `ob5` | Dragon Stone | 普通 | `items_weapon_orb_dragon_stone` | Death's Fathom、Orb of the Red Dragon、The Oculus |
| `ob6` | Glowing Orb | 扩展 | `items_weapon_orb_eagle_orb` | Xiao Ji Ji |
| `ob7` | Crystalline Globe | 扩展 | `items_weapon_orb_sacred_globe` | Cruel Heart、Eschuta's Temper |
| `ob8` | Cloudy Sphere | 扩展 | `items_weapon_orb_smoked_sphere` | Hell's Torment |
| `ob9` | Sparkling Ball | 扩展 | `items_weapon_orb_clasped_orb` | Apocalypse Stone、Auraura's Jewel、Azimuth's Regard、Drannor's Claw 等 9 件 |

#### Orbs（19）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `oba` | Swirling Crystal | 扩展 | `items_weapon_orb_dragon_stone` | Death's Fathom、Orb of the Red Dragon、The Oculus |
| `obb` | Heavenly Stone | 精英 | `items_weapon_orb_eagle_orb` | Xiao Ji Ji |
| `obc` | Eldritch Orb | 精英 | `items_weapon_orb_sacred_globe` | Cruel Heart、Eschuta's Temper |
| `obd` | Demon Heart | 精英 | `items_weapon_orb_smoked_sphere` | Hell's Torment |
| `obe` | Vortex Orb | 精英 | `items_weapon_orb_clasped_orb` | Apocalypse Stone、Auraura's Jewel、Azimuth's Regard、Drannor's Claw 等 9 件 |
| `obf` | Dimensional Shard | 精英 | `items_weapon_orb_dragon_stone` | Death's Fathom、Orb of the Red Dragon、The Oculus |
| `q83` | Swirling Crystal | 扩展 | `items_weapon_orb_dragon_stone` | Death's Fathom、Orb of the Red Dragon、The Oculus |
| `q84` | Eldritch Orb | 精英 | `items_weapon_orb_sacred_globe` | Cruel Heart、Eschuta's Temper |
| `q85` | Dimensional Shard | 精英 | `items_weapon_orb_dragon_stone` | Death's Fathom、Orb of the Red Dragon、The Oculus |

## 护甲（414 个代码）

### Armor（99）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `2ar` | Ancient Armor | 普通 | `items_armor_armor_ancient_armor` | Steel of Legends |
| `2cl` | Scale Mail | 普通 | `items_armor_armor_scale_mail` | Crow Caw、Fearless Garb、Hawkmail |
| `2ea` | Leather Armor | 普通 | `items_armor_armor_leather_armor` | Blinkbat's Form、Gecko's Leather、Skin of the Vipermagi |
| `2hn` | Chain Mail | 普通 | `items_armor_armor_chain_mail` | Acero Frio、Ancient Guardian、Armor of the Deep、Armor of the Dragon Mage 等 28 件 |
| `2la` | Hard Leather Armor | 普通 | `items_armor_armor_hard_leather_armor` | Ragegarb、Skin of the Flayed One、The Centurion |
| `2ld` | Field Plate | 普通 | `items_armor_armor_field_plate` | Leviathan、Rockfleece、Toothrow |
| `2lt` | Plate Mail | 普通 | `items_armor_armor_plate_mail` | Boneflesh、Flashpoint Armor |
| `2ng` | Ring Mail | 普通 | `items_armor_armor_ring_mail` | Darkglow、Mail of the Shadows、Spirit Forge |
| `2pl` | Splint Mail | 普通 | `items_armor_armor_splint_mail` | Arkaine's Valor、Iceblink、Krujoy's Mail、Skullder's Ire |
| `2rs` | Breast Plate | 普通 | `items_armor_armor_breast_plate` | Duriel's Shell、Rasputin's Chestplate、Venom Ward |

#### Armor（99）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `2th` | Gothic Plate | 普通 | `items_armor_armor_gothic_plate` | Atma's Wail、Plate of Spikes、Rattlecage |
| `2tp` | Light Plate | 普通 | `items_armor_armor_light_plate` | Heavenly Garb、Que-Hegan's Wisdom |
| `2tu` | Studded Leather | 普通 | `items_armor_armor_studded_leather` | Rathma's Protector、The Gladiator's Bane、Twitchthroe |
| `2ui` | Quilted Armor | 普通 | `items_armor_armor_quilted_armor` | Greyform、Ormus' Robes、The Spirit Shroud |
| `2ul` | Full Plate Mail | 普通 | `items_armor_armor_full_plate_mail` | Black Hades、Lightbringer's Revenge、Steel Carapace |
| `4ar` | Ornate Armor | 扩展 | `items_armor_armor_ancient_armor` | Steel of Legends |
| `4cl` | Tigulated Mail | 扩展 | `items_armor_armor_scale_mail` | Crow Caw、Fearless Garb、Hawkmail |
| `4ea` | Serpentskin Armor | 扩展 | `items_armor_armor_leather_armor` | Blinkbat's Form、Gecko's Leather、Skin of the Vipermagi |
| `4hn` | Mesh Armor | 扩展 | `items_armor_armor_chain_mail` | Acero Frio、Ancient Guardian、Armor of the Deep、Armor of the Dragon Mage 等 28 件 |
| `4la` | Demonhide Armor | 扩展 | `items_armor_armor_hard_leather_armor` | Ragegarb、Skin of the Flayed One、The Centurion |

#### Armor（99）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `4ld` | Sharktooth Armor | 扩展 | `items_armor_armor_field_plate` | Leviathan、Rockfleece、Toothrow |
| `4lt` | Templar Coat | 扩展 | `items_armor_armor_plate_mail` | Boneflesh、Flashpoint Armor |
| `4ng` | Linked Mail | 扩展 | `items_armor_armor_ring_mail` | Darkglow、Mail of the Shadows、Spirit Forge |
| `4pl` | Russet Armor | 扩展 | `items_armor_armor_splint_mail` | Arkaine's Valor、Iceblink、Krujoy's Mail、Skullder's Ire |
| `4rs` | Cuirass | 扩展 | `items_armor_armor_breast_plate` | Duriel's Shell、Rasputin's Chestplate、Venom Ward |
| `4th` | Embossed Plate | 扩展 | `items_armor_armor_gothic_plate` | Atma's Wail、Plate of Spikes、Rattlecage |
| `4tp` | Mage Plate | 扩展 | `items_armor_armor_light_plate` | Heavenly Garb、Que-Hegan's Wisdom |
| `4tu` | Trellised Armor | 扩展 | `items_armor_armor_studded_leather` | Rathma's Protector、The Gladiator's Bane、Twitchthroe |
| `4ui` | Ghost Armor | 扩展 | `items_armor_armor_quilted_armor` | Greyform、Ormus' Robes、The Spirit Shroud |
| `4ul` | Chaos Armor | 扩展 | `items_armor_armor_full_plate_mail` | Black Hades、Lightbringer's Revenge、Steel Carapace |

#### Armor（99）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `aar` | Ancient Armor | 普通 | `items_armor_armor_ancient_armor` | Steel of Legends |
| `br2` | Breast Plate_old | 普通 | `items_armor_armor_breast_plate` | Duriel's Shell、Rasputin's Chestplate、Venom Ward |
| `brs` | Breast Plate | 普通 | `items_armor_armor_breast_plate` | Duriel's Shell、Rasputin's Chestplate、Venom Ward |
| `chn` | Chain Mail | 普通 | `items_armor_armor_chain_mail` | Acero Frio、Ancient Guardian、Armor of the Deep、Armor of the Dragon Mage 等 28 件 |
| `elv` | Elven Chain | 普通 | `items_armor_armor_elven_chain` | Corrupted Sanctuary |
| `fld` | Field Plate | 普通 | `items_armor_armor_field_plate` | Leviathan、Rockfleece、Toothrow |
| `ful` | Full Plate Mail | 普通 | `items_armor_armor_full_plate_mail` | Black Hades、Lightbringer's Revenge、Steel Carapace |
| `gth` | Gothic Plate | 普通 | `items_armor_armor_gothic_plate` | Atma's Wail、Plate of Spikes、Rattlecage |
| `hla` | Hard Leather Armor | 普通 | `items_armor_armor_hard_leather_armor` | Ragegarb、Skin of the Flayed One、The Centurion |
| `lea` | Leather Armor | 普通 | `items_armor_armor_leather_armor` | Blinkbat's Form、Gecko's Leather、Skin of the Vipermagi |

#### Armor（99）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ltp` | Light Plate | 普通 | `items_armor_armor_light_plate` | Heavenly Garb、Que-Hegan's Wisdom |
| `m06` | Mythical Gemstoned Armor | 普通 | `items_armor_armor_studded_leather` | Rathma's Protector、The Gladiator's Bane、Twitchthroe |
| `m60` | Mythical Light Plate | 普通 | `items_armor_armor_light_plate` | Heavenly Garb、Que-Hegan's Wisdom |
| `plt` | Plate Mail | 普通 | `items_armor_armor_plate_mail` | Boneflesh、Flashpoint Armor |
| `qui` | Quilted Armor | 普通 | `items_armor_armor_quilted_armor` | Greyform、Ormus' Robes、The Spirit Shroud |
| `rng` | Ring Mail | 普通 | `items_armor_armor_ring_mail` | Darkglow、Mail of the Shadows、Spirit Forge |
| `scl` | Scale Mail | 普通 | `items_armor_armor_scale_mail` | Crow Caw、Fearless Garb、Hawkmail |
| `shl` | Spiked Shoulder | 普通 | `items_armor_armor_spiked_armor` | Deflective Spikes |
| `spl` | Splint Mail | 普通 | `items_armor_armor_splint_mail` | Arkaine's Valor、Iceblink、Krujoy's Mail、Skullder's Ire |
| `stu` | Studded Leather | 普通 | `items_armor_armor_studded_leather` | Rathma's Protector、The Gladiator's Bane、Twitchthroe |

#### Armor（99）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `uar` | Sacred Armor | 精英 | `items_armor_armor_ancient_armor` | Steel of Legends |
| `ucl` | Loricated Mail | 精英 | `items_armor_armor_scale_mail` | Crow Caw、Fearless Garb、Hawkmail |
| `uea` | Wyrmhide | 精英 | `items_armor_armor_leather_armor` | Blinkbat's Form、Gecko's Leather、Skin of the Vipermagi |
| `uhn` | Boneweave | 精英 | `items_armor_armor_chain_mail` | Acero Frio、Ancient Guardian、Armor of the Deep、Armor of the Dragon Mage 等 28 件 |
| `ula` | Scarab Husk | 精英 | `items_armor_armor_hard_leather_armor` | Ragegarb、Skin of the Flayed One、The Centurion |
| `uld` | Kraken Shell | 精英 | `items_armor_armor_field_plate` | Leviathan、Rockfleece、Toothrow |
| `ult` | Hellforged Plate | 精英 | `items_armor_armor_plate_mail` | Boneflesh、Flashpoint Armor |
| `ung` | Diamond Mail | 精英 | `items_armor_armor_ring_mail` | Darkglow、Mail of the Shadows、Spirit Forge |
| `upl` | Balrog Skin | 精英 | `items_armor_armor_splint_mail` | Arkaine's Valor、Iceblink、Krujoy's Mail、Skullder's Ire |
| `urs` | Great Hauberk | 精英 | `items_armor_armor_breast_plate` | Duriel's Shell、Rasputin's Chestplate、Venom Ward |

#### Armor（99）（表7）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `uth` | Lacquered Plate | 精英 | `items_armor_armor_gothic_plate` | Atma's Wail、Plate of Spikes、Rattlecage |
| `utp` | Archon Plate | 精英 | `items_armor_armor_light_plate` | Heavenly Garb、Que-Hegan's Wisdom |
| `utu` | Wire Fleece | 精英 | `items_armor_armor_studded_leather` | Rathma's Protector、The Gladiator's Bane、Twitchthroe |
| `uui` | Dusk Shroud | 精英 | `items_armor_armor_quilted_armor` | Greyform、Ormus' Robes、The Spirit Shroud |
| `uul` | Shadow Plate | 精英 | `items_armor_armor_full_plate_mail` | Black Hades、Lightbringer's Revenge、Steel Carapace |
| `xar` | Ornate Armor | 扩展 | `items_armor_armor_ancient_armor` | Steel of Legends |
| `xcl` | Tigulated Mail | 扩展 | `items_armor_armor_scale_mail` | Crow Caw、Fearless Garb、Hawkmail |
| `xea` | Serpentskin Armor | 扩展 | `items_armor_armor_leather_armor` | Blinkbat's Form、Gecko's Leather、Skin of the Vipermagi |
| `xhh` | Thorned Armor | 扩展 | `items_armor_armor_spiked_armor` | Deflective Spikes |
| `xhn` | Mesh Armor | 扩展 | `items_armor_armor_chain_mail` | Acero Frio、Ancient Guardian、Armor of the Deep、Armor of the Dragon Mage 等 28 件 |

#### Armor（99）（表8）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `xla` | Demonhide Armor | 扩展 | `items_armor_armor_hard_leather_armor` | Ragegarb、Skin of the Flayed One、The Centurion |
| `xld` | Sharktooth Armor | 扩展 | `items_armor_armor_field_plate` | Leviathan、Rockfleece、Toothrow |
| `xlt` | Templar Coat | 扩展 | `items_armor_armor_plate_mail` | Boneflesh、Flashpoint Armor |
| `xlv` | Drow Adamantite Chain | 扩展 | `items_armor_armor_elven_chain` | Corrupted Sanctuary |
| `xng` | Linked Mail | 扩展 | `items_armor_armor_ring_mail` | Darkglow、Mail of the Shadows、Spirit Forge |
| `xpl` | Russet Armor | 扩展 | `items_armor_armor_splint_mail` | Arkaine's Valor、Iceblink、Krujoy's Mail、Skullder's Ire |
| `xrs` | Cuirass | 扩展 | `items_armor_armor_breast_plate` | Duriel's Shell、Rasputin's Chestplate、Venom Ward |
| `xth` | Embossed Plate | 扩展 | `items_armor_armor_gothic_plate` | Atma's Wail、Plate of Spikes、Rattlecage |
| `xtp` | Mage Plate | 扩展 | `items_armor_armor_light_plate` | Heavenly Garb、Que-Hegan's Wisdom |
| `xtu` | Trellised Armor | 扩展 | `items_armor_armor_studded_leather` | Rathma's Protector、The Gladiator's Bane、Twitchthroe |

#### Armor（99）（表9）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `xui` | Ghost Armor | 扩展 | `items_armor_armor_quilted_armor` | Greyform、Ormus' Robes、The Spirit Shroud |
| `xul` | Chaos Armor | 扩展 | `items_armor_armor_full_plate_mail` | Black Hades、Lightbringer's Revenge、Steel Carapace |
| `yar` | Archaic Armor | 精英 | `items_armor_armor_victors_silk` | Lothar's Cape、Shroud of Azalin、Silks of the Victor、Templar's Might 等 5 件 |
| `ycl` | Dragon Scale | 精英 | `items_armor_armor_scale_mail` | Crow Caw、Fearless Garb、Hawkmail |
| `yea` | Viper Skin | 精英 | `items_armor_armor_leather_armor` | Blinkbat's Form、Gecko's Leather、Skin of the Vipermagi |
| `yhh` | Spiked Armor | 精英 | `items_armor_armor_spiked_armor` | Deflective Spikes |
| `yhn` | Chain Shirt | 精英 | `items_armor_armor_chain_mail` | Acero Frio、Ancient Guardian、Armor of the Deep、Armor of the Dragon Mage 等 28 件 |
| `yla` | Demon Carapace | 精英 | `items_armor_armor_hard_leather_armor` | Ragegarb、Skin of the Flayed One、The Centurion |
| `yld` | Combat Plate | 精英 | `items_armor_armor_field_plate` | Leviathan、Rockfleece、Toothrow |
| `ylt` | Plated Cuirass | 精英 | `items_armor_armor_plate_mail` | Boneflesh、Flashpoint Armor |

#### Armor（99）（表10）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ylv` | Sylvan Chain | 精英 | `items_armor_armor_elven_chain` | Corrupted Sanctuary |
| `yng` | Heavy Mail | 精英 | `items_armor_armor_ring_mail` | Darkglow、Mail of the Shadows、Spirit Forge |
| `ypl` | Demon Fleece | 精英 | `items_armor_armor_splint_mail` | Arkaine's Valor、Iceblink、Krujoy's Mail、Skullder's Ire |
| `yrs` | Chest Guard | 精英 | `items_armor_armor_breast_plate` | Duriel's Shell、Rasputin's Chestplate、Venom Ward |
| `yth` | Royal Armor | 精英 | `items_armor_armor_gothic_plate` | Atma's Wail、Plate of Spikes、Rattlecage |
| `ytp` | Archmage Plate | 精英 | `items_armor_armor_light_plate` | Heavenly Garb、Que-Hegan's Wisdom |
| `ytu` | Gemstoned Armor | 精英 | `items_armor_armor_studded_leather` | Rathma's Protector、The Gladiator's Bane、Twitchthroe |
| `yui` | Padded Armor | 精英 | `items_armor_armor_quilted_armor` | Greyform、Ormus' Robes、The Spirit Shroud |
| `yul` | Ceremonial Armor | 精英 | `items_armor_armor_full_plate_mail` | Black Hades、Lightbringer's Revenge、Steel Carapace |

### Shield（52）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `2it` | Kite Shield | 普通 | `items_armor_shield_kite_shield` | Guardian Angel、Link's Mirror |
| `2ml` | Small Shield | 普通 | `items_armor_shield_small_shield` | — |
| `2ow` | Tower Shield | 普通 | `items_armor_shield_tower_shield` | — |
| `2pk` | Spiked Shield | 普通 | `items_armor_shield_spiked_shield` | — |
| `2rg` | Large Shield | 普通 | `items_armor_shield_large_shield` | — |
| `2sh` | Bone Shield | 普通 | `items_armor_shield_bone_shield` | — |
| `2ts` | Gothic Shield | 普通 | `items_armor_shield_gothic_shield` | — |
| `2uc` | Buckler | 普通 | `items_armor_shield_buckler` | — |
| `4it` | Dragon Shield | 扩展 | `items_armor_shield_kite_shield` | Guardian Angel、Link's Mirror |
| `4ml` | Round Shield | 扩展 | `items_armor_shield_small_shield` | — |

#### Shield（52）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `4ow` | Pavise | 扩展 | `items_armor_shield_tower_shield` | — |
| `4pk` | Barbed Shield | 扩展 | `items_armor_shield_spiked_shield` | — |
| `4rg` | Scutum | 扩展 | `items_armor_shield_large_shield` | — |
| `4sh` | Grim Shield | 扩展 | `items_armor_shield_bone_shield` | — |
| `4ts` | Ancient Shield | 扩展 | `items_armor_shield_gothic_shield` | — |
| `4uc` | Defender | 扩展 | `items_armor_shield_buckler` | — |
| `bsh` | Bone Shield | 普通 | `items_armor_shield_bone_shield` | — |
| `buc` | Buckler | 普通 | `items_armor_shield_buckler` | — |
| `fts` | Fortress Shield | 普通 | `items_armor_shield_fortress_shield` | — |
| `gts` | Gothic Shield | 普通 | `items_armor_shield_gothic_shield` | — |

#### Shield（52）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `kit` | Kite Shield | 普通 | `items_armor_shield_kite_shield` | Guardian Angel、Link's Mirror |
| `lrg` | Large Shield | 普通 | `items_armor_shield_large_shield` | — |
| `sml` | Small Shield | 普通 | `items_armor_shield_small_shield` | — |
| `sp2` | Spiked Shield_old | 普通 | `items_armor_shield_spiked_shield` | — |
| `spk` | Spiked Shield | 普通 | `items_armor_shield_spiked_shield` | — |
| `tow` | Tower Shield | 普通 | `items_armor_shield_tower_shield` | — |
| `uit` | Monarch | 精英 | `items_armor_shield_kite_shield` | Guardian Angel、Link's Mirror |
| `uml` | Luna | 精英 | `items_armor_shield_small_shield` | — |
| `uow` | Aegis | 精英 | `items_armor_shield_tower_shield` | — |
| `upk` | Blade Barrier | 精英 | `items_armor_shield_spiked_shield` | — |

#### Shield（52）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `urg` | Hyperion | 精英 | `items_armor_shield_large_shield` | — |
| `ush` | Troll Nest | 精英 | `items_armor_shield_bone_shield` | — |
| `uts` | Ward | 精英 | `items_armor_shield_gothic_shield` | — |
| `uuc` | Heater | 精英 | `items_armor_shield_buckler` | — |
| `xft` | Reflection Shield | 扩展 | `items_armor_shield_fortress_shield` | — |
| `xit` | Dragon Shield | 扩展 | `items_armor_shield_kite_shield` | Guardian Angel、Link's Mirror |
| `xml` | Round Shield | 扩展 | `items_armor_shield_small_shield` | — |
| `xow` | Pavise | 扩展 | `items_armor_shield_tower_shield` | — |
| `xpk` | Barbed Shield | 扩展 | `items_armor_shield_spiked_shield` | — |
| `xrg` | Scutum | 扩展 | `items_armor_shield_large_shield` | — |

#### Shield（52）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `xsh` | Grim Shield | 扩展 | `items_armor_shield_bone_shield` | — |
| `xts` | Ancient Shield | 扩展 | `items_armor_shield_gothic_shield` | — |
| `xuc` | Defender | 扩展 | `items_armor_shield_buckler` | — |
| `yft` | Ceremonial Shield | 精英 | `items_armor_shield_fortress_shield` | — |
| `yit` | Military Shield | 精英 | `items_armor_shield_kite_shield` | Guardian Angel、Link's Mirror |
| `yml` | Desert Shield | 精英 | `items_armor_shield_small_shield` | — |
| `yow` | Royal Guard | 精英 | `items_armor_shield_tower_shield` | — |
| `ypk` | Thorned Shield | 精英 | `items_armor_shield_spiked_shield` | — |
| `yrg` | Giant Buckler | 精英 | `items_armor_shield_large_shield` | — |
| `ysh` | Demon Shield | 精英 | `items_armor_shield_bone_shield` | — |

#### Shield（52）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `yts` | Body Shield | 精英 | `items_armor_shield_gothic_shield` | — |
| `yuc` | Petrified Buckler | 精英 | `items_armor_shield_buckler` | — |

### Helm（51）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `2ap` | Cap/hat | 普通 | `items_armor_helmet_cap_hat` | Harlequin Crest、Peasant Crown |
| `2h9` | Bone Helm | 普通 | `items_armor_helmet_bone_helm` | Ancient Kaa's Soul、Disturbing Visions、Dracula's Wit、Giant Skull 等 10 件 |
| `2hl` | Full Helm | 普通 | `items_armor_helmet_full_helm` | — |
| `2hm` | Great Helm | 普通 | `items_armor_helmet_great_helm` | Adrenaline Rush、Coldfist's Icy Stare、Helm of the Dead King、Howltusk 等 14 件 |
| `2kp` | Skull Cap | 普通 | `items_armor_helmet_skull_cap` | Tarnhelm、Warriors Coif |
| `2lm` | Helm | 普通 | `items_armor_helmet_helm` | Arreat's Faceplate、Burial Mask of Marduuk、Cap of the Blessed、Crown of the Mountain King 等 10 件 |
| `2rn` | Crown | 普通 | `items_armor_helmet_crown` | Arthur's Crown、Crown of Ages、Leoric's Rule、Undead Crown |
| `2sk` | Mask | 普通 | `items_armor_helmet_mask` | Andariel's Visage、Blackhorn's Face、Fearful Bane、The Face of Horror |
| `4ap` | War Hat | 扩展 | `items_armor_helmet_cap_hat` | Harlequin Crest、Peasant Crown |
| `4h9` | Grim Helm | 扩展 | `items_armor_helmet_bone_helm` | Ancient Kaa's Soul、Disturbing Visions、Dracula's Wit、Giant Skull 等 10 件 |

#### Helm（51）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `4hl` | Basinet | 扩展 | `items_armor_helmet_full_helm` | — |
| `4hm` | Winged Helm | 扩展 | `items_armor_helmet_great_helm` | Adrenaline Rush、Coldfist's Icy Stare、Helm of the Dead King、Howltusk 等 14 件 |
| `4kp` | Sallet | 扩展 | `items_armor_helmet_skull_cap` | Tarnhelm、Warriors Coif |
| `4lm` | Casque | 扩展 | `items_armor_helmet_helm` | Arreat's Faceplate、Burial Mask of Marduuk、Cap of the Blessed、Crown of the Mountain King 等 10 件 |
| `4rn` | Grand Crown | 扩展 | `items_armor_helmet_crown` | Arthur's Crown、Crown of Ages、Leoric's Rule、Undead Crown |
| `4sk` | Death Mask | 扩展 | `items_armor_helmet_mask` | Andariel's Visage、Blackhorn's Face、Fearful Bane、The Face of Horror |
| `bhm` | Bone Helm | 普通 | `items_armor_helmet_bone_helm` | Ancient Kaa's Soul、Disturbing Visions、Dracula's Wit、Giant Skull 等 10 件 |
| `cap` | Cap/hat | 普通 | `items_armor_helmet_cap_hat` | Harlequin Crest、Peasant Crown |
| `crn` | Crown | 普通 | `items_armor_helmet_crown` | Arthur's Crown、Crown of Ages、Leoric's Rule、Undead Crown |
| `dwc` | Dwarven Crown | 普通 | `items_armor_helmet_crown_of_thieves` | Crown of Thieves |

#### Helm（51）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `fhl` | Full Helm | 普通 | `items_armor_helmet_full_helm` | — |
| `ghm` | Great Helm | 普通 | `items_armor_helmet_great_helm` | Adrenaline Rush、Coldfist's Icy Stare、Helm of the Dead King、Howltusk 等 14 件 |
| `hlm` | Helm | 普通 | `items_armor_helmet_helm` | Arreat's Faceplate、Burial Mask of Marduuk、Cap of the Blessed、Crown of the Mountain King 等 10 件 |
| `msk` | Mask | 普通 | `items_armor_helmet_mask` | Andariel's Visage、Blackhorn's Face、Fearful Bane、The Face of Horror |
| `skp` | Skull Cap | 普通 | `items_armor_helmet_skull_cap` | Tarnhelm、Warriors Coif |
| `uap` | Shako | 精英 | `items_armor_helmet_cap_hat` | Harlequin Crest、Peasant Crown |
| `uh9` | Bone Visage | 精英 | `items_armor_helmet_bone_helm` | Ancient Kaa's Soul、Disturbing Visions、Dracula's Wit、Giant Skull 等 10 件 |
| `uhl` | Giant Conch | 精英 | `items_armor_helmet_full_helm` | — |
| `uhm` | Spired Helm | 精英 | `items_armor_helmet_great_helm` | Adrenaline Rush、Coldfist's Icy Stare、Helm of the Dead King、Howltusk 等 14 件 |
| `ukp` | Hydraskull | 精英 | `items_armor_helmet_skull_cap` | Tarnhelm、Warriors Coif |

#### Helm（51）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ulm` | Armet | 精英 | `items_armor_helmet_helm` | Arreat's Faceplate、Burial Mask of Marduuk、Cap of the Blessed、Crown of the Mountain King 等 10 件 |
| `urn` | Corona | 精英 | `items_armor_helmet_crown` | Arthur's Crown、Crown of Ages、Leoric's Rule、Undead Crown |
| `usk` | Demonhead | 精英 | `items_armor_helmet_mask` | Andariel's Visage、Blackhorn's Face、Fearful Bane、The Face of Horror |
| `xap` | War Hat | 扩展 | `items_armor_helmet_cap_hat` | Harlequin Crest、Peasant Crown |
| `xdw` | Dwarven Helm | 扩展 | `items_armor_helmet_crown_of_thieves` | Crown of Thieves |
| `xh9` | Grim Helm | 扩展 | `items_armor_helmet_bone_helm` | Ancient Kaa's Soul、Disturbing Visions、Dracula's Wit、Giant Skull 等 10 件 |
| `xhl` | Basinet | 扩展 | `items_armor_helmet_full_helm` | — |
| `xhm` | Winged Helm | 扩展 | `items_armor_helmet_great_helm` | Adrenaline Rush、Coldfist's Icy Stare、Helm of the Dead King、Howltusk 等 14 件 |
| `xkp` | Sallet | 扩展 | `items_armor_helmet_skull_cap` | Tarnhelm、Warriors Coif |
| `xlm` | Casque | 扩展 | `items_armor_helmet_helm` | Arreat's Faceplate、Burial Mask of Marduuk、Cap of the Blessed、Crown of the Mountain King 等 10 件 |

#### Helm（51）（表5）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `xrn` | Grand Crown | 扩展 | `items_armor_helmet_crown` | Arthur's Crown、Crown of Ages、Leoric's Rule、Undead Crown |
| `xsk` | Death Mask | 扩展 | `items_armor_helmet_mask` | Andariel's Visage、Blackhorn's Face、Fearful Bane、The Face of Horror |
| `yap` | Hood | 精英 | `items_armor_helmet_cap_hat` | Harlequin Crest、Peasant Crown |
| `ydw` | Dwarven Battle Helm | 精英 | `items_armor_helmet_crown_of_thieves` | Crown of Thieves |
| `yh9` | Demon Skull | 精英 | `items_armor_helmet_bone_helm` | Ancient Kaa's Soul、Disturbing Visions、Dracula's Wit、Giant Skull 等 10 件 |
| `yhl` | Gladiator Helm | 精英 | `items_armor_helmet_full_helm` | — |
| `yhm` | Tusk Helm | 精英 | `items_armor_helmet_great_helm` | Adrenaline Rush、Coldfist's Icy Stare、Helm of the Dead King、Howltusk 等 14 件 |
| `ykp` | Fedora | 精英 | `items_armor_helmet_skull_cap` | Tarnhelm、Warriors Coif |
| `ylm` | Guardian Helm | 精英 | `items_armor_helmet_helm` | Arreat's Faceplate、Burial Mask of Marduuk、Cap of the Blessed、Crown of the Mountain King 等 10 件 |
| `yrn` | Royal Crown | 精英 | `items_armor_helmet_crown` | Arthur's Crown、Crown of Ages、Leoric's Rule、Undead Crown |

#### Helm（51）（表6）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ysk` | Devil Mask | 精英 | `items_armor_helmet_mask` | Andariel's Visage、Blackhorn's Face、Fearful Bane、The Face of Horror |

### Belt（34）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `3hb` | Girdle(H) | 普通 | `items_armor_belt_girdle_h` | Bladebuckle、Harness of the Gods、Thundergod's Vigor |
| `3lb` | Sash(L) | 普通 | `items_armor_belt_sash_l` | Arachnid Mesh、Imperial Sash、Lenymo、String of Ears |
| `3mb` | Belt(M) | 普通 | `items_armor_belt_belt_m` | Band of Constriction、Battlecharge、Blazeband、Circle of the Ancients 等 18 件 |
| `3tb` | Heavy Belt | 普通 | `items_armor_belt_heavy_belt` | Blustone's Belt、Goldwrap、Snowclash |
| `3vb` | Light Belt | 普通 | `items_armor_belt_light_belt` | Nosferatu's Coil、Raimen's Belt of Fear、Razortail、Snakecord |
| `5hb` | War Belt | 扩展 | `items_armor_belt_girdle_h` | Bladebuckle、Harness of the Gods、Thundergod's Vigor |
| `5lb` | Demonhide Sash | 扩展 | `items_armor_belt_sash_l` | Arachnid Mesh、Imperial Sash、Lenymo、String of Ears |
| `5mb` | Mesh Belt | 扩展 | `items_armor_belt_belt_m` | Band of Constriction、Battlecharge、Blazeband、Circle of the Ancients 等 18 件 |
| `5tb` | Battle Belt | 扩展 | `items_armor_belt_heavy_belt` | Blustone's Belt、Goldwrap、Snowclash |
| `5vb` | Sharkskin Belt | 扩展 | `items_armor_belt_light_belt` | Nosferatu's Coil、Raimen's Belt of Fear、Razortail、Snakecord |

#### Belt（34）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ahb` | Girdle | 精英 | `items_armor_belt_girdle_h` | Bladebuckle、Harness of the Gods、Thundergod's Vigor |
| `alb` | Hemp Band | 精英 | `items_armor_belt_sash_l` | Arachnid Mesh、Imperial Sash、Lenymo、String of Ears |
| `atb` | Military Belt | 精英 | `items_armor_belt_heavy_belt` | Blustone's Belt、Goldwrap、Snowclash |
| `avb` | Rogue Belt | 精英 | `items_armor_belt_light_belt` | Nosferatu's Coil、Raimen's Belt of Fear、Razortail、Snakecord |
| `bmb` | Merchant Belt | 精英 | `items_armor_belt_belt_m` | Band of Constriction、Battlecharge、Blazeband、Circle of the Ancients 等 18 件 |
| `hbl` | Girdle(H) | 普通 | `items_armor_belt_girdle_h` | Bladebuckle、Harness of the Gods、Thundergod's Vigor |
| `lbl` | Sash(L) | 普通 | `items_armor_belt_sash_l` | Arachnid Mesh、Imperial Sash、Lenymo、String of Ears |
| `m10` | Mythical Hemp Band | 普通 | `items_armor_belt_sash_l` | Arachnid Mesh、Imperial Sash、Lenymo、String of Ears |
| `mbl` | Belt(M) | 普通 | `items_armor_belt_belt_m` | Band of Constriction、Battlecharge、Blazeband、Circle of the Ancients 等 18 件 |
| `msb` | Muscle Belt | 普通 | `items_armor_belt_muscle_wrap` | — |

#### Belt（34）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `tbl` | Heavy Belt | 普通 | `items_armor_belt_heavy_belt` | Blustone's Belt、Goldwrap、Snowclash |
| `uhc` | Colossus Girdle | 精英 | `items_armor_belt_girdle_h` | Bladebuckle、Harness of the Gods、Thundergod's Vigor |
| `ulc` | Spiderweb Sash | 精英 | `items_armor_belt_sash_l` | Arachnid Mesh、Imperial Sash、Lenymo、String of Ears |
| `umc` | Mithril Coil | 精英 | `items_armor_belt_belt_m` | Band of Constriction、Battlecharge、Blazeband、Circle of the Ancients 等 18 件 |
| `utc` | Troll Belt | 精英 | `items_armor_belt_heavy_belt` | Blustone's Belt、Goldwrap、Snowclash |
| `uvc` | Vampirefang Belt | 精英 | `items_armor_belt_light_belt` | Nosferatu's Coil、Raimen's Belt of Fear、Razortail、Snakecord |
| `vbl` | Light Belt | 普通 | `items_armor_belt_light_belt` | Nosferatu's Coil、Raimen's Belt of Fear、Razortail、Snakecord |
| `xms` | Titan Brace | 扩展 | `items_armor_belt_muscle_wrap` | — |
| `yms` | Gladiator Wrap | 精英 | `items_armor_belt_muscle_wrap` | — |
| `zhb` | War Belt | 扩展 | `items_armor_belt_girdle_h` | Bladebuckle、Harness of the Gods、Thundergod's Vigor |

#### Belt（34）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `zlb` | Demonhide Sash | 扩展 | `items_armor_belt_sash_l` | Arachnid Mesh、Imperial Sash、Lenymo、String of Ears |
| `zmb` | Mesh Belt | 扩展 | `items_armor_belt_belt_m` | Band of Constriction、Battlecharge、Blazeband、Circle of the Ancients 等 18 件 |
| `ztb` | Battle Belt | 扩展 | `items_armor_belt_heavy_belt` | Blustone's Belt、Goldwrap、Snowclash |
| `zvb` | Sharkskin Belt | 扩展 | `items_armor_belt_light_belt` | Nosferatu's Coil、Raimen's Belt of Fear、Razortail、Snakecord |

### Boots（33）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `2hb` | Plate Boots | 普通 | `items_armor_boot_plate_boots` | Gore Rider、Lightmaster's Walk、Shadow Dancer、Tearhaunch |
| `2lb` | Leather Boots | 普通 | `items_armor_boot_leather_boots` | Boots of Aether、Boots of Firewalk、Boots of the Serpent、Boots of the Valiant 等 16 件 |
| `2mb` | Chain Boots | 普通 | `items_armor_boot_chain_boots` | Marrowwalk、Orcish Walkgarb、Silkweave、Treads of Cthon |
| `2tb` | Light Plate Boots | 普通 | `items_armor_boot_light_plate_boots` | Goblin Toe、Vindalay's Sole、War Traveler |
| `2vb` | Heavy Boots | 普通 | `items_armor_boot_heavy_boots` | Gorefoot、Icelander's Wear、Sandstorm Trek、Waterwalk |
| `4hb` | War Boots | 扩展 | `items_armor_boot_plate_boots` | Gore Rider、Lightmaster's Walk、Shadow Dancer、Tearhaunch |
| `4lb` | Demonhide Boots | 扩展 | `items_armor_boot_leather_boots` | Boots of Aether、Boots of Firewalk、Boots of the Serpent、Boots of the Valiant 等 16 件 |
| `4mb` | Mesh Boots | 扩展 | `items_armor_boot_chain_boots` | Marrowwalk、Orcish Walkgarb、Silkweave、Treads of Cthon |
| `4tb` | Battle Boots | 扩展 | `items_armor_boot_light_plate_boots` | Goblin Toe、Vindalay's Sole、War Traveler |
| `4vb` | Sharkskin Boots | 扩展 | `items_armor_boot_heavy_boots` | Gorefoot、Icelander's Wear、Sandstorm Trek、Waterwalk |

#### Boots（33）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `dbt` | Dimensional Boots | 普通 | `items_armor_boot_crystal_boots` | Wren's Reinforced Tech Boots |
| `hbt` | Plate Boots | 普通 | `items_armor_boot_plate_boots` | Gore Rider、Lightmaster's Walk、Shadow Dancer、Tearhaunch |
| `lbt` | Leather Boots | 普通 | `items_armor_boot_leather_boots` | Boots of Aether、Boots of Firewalk、Boots of the Serpent、Boots of the Valiant 等 16 件 |
| `mbt` | Chain Boots | 普通 | `items_armor_boot_chain_boots` | Marrowwalk、Orcish Walkgarb、Silkweave、Treads of Cthon |
| `tbt` | Light Plate Boots | 普通 | `items_armor_boot_light_plate_boots` | Goblin Toe、Vindalay's Sole、War Traveler |
| `uhb` | Myrmidon Greaves | 精英 | `items_armor_boot_plate_boots` | Gore Rider、Lightmaster's Walk、Shadow Dancer、Tearhaunch |
| `ulb` | Wyrmhide Boots | 精英 | `items_armor_boot_leather_boots` | Boots of Aether、Boots of Firewalk、Boots of the Serpent、Boots of the Valiant 等 16 件 |
| `umb` | Boneweave Boots | 精英 | `items_armor_boot_chain_boots` | Marrowwalk、Orcish Walkgarb、Silkweave、Treads of Cthon |
| `utb` | Mirrored Boots | 精英 | `items_armor_boot_light_plate_boots` | Goblin Toe、Vindalay's Sole、War Traveler |
| `uvb` | Scarabshell Boots | 精英 | `items_armor_boot_heavy_boots` | Gorefoot、Icelander's Wear、Sandstorm Trek、Waterwalk |

#### Boots（33）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `vbt` | Heavy Boots | 普通 | `items_armor_boot_heavy_boots` | Gorefoot、Icelander's Wear、Sandstorm Trek、Waterwalk |
| `xbt` | Mystile Boots | 扩展 | `items_armor_boot_crystal_boots` | Wren's Reinforced Tech Boots |
| `xhb` | War Boots | 扩展 | `items_armor_boot_plate_boots` | Gore Rider、Lightmaster's Walk、Shadow Dancer、Tearhaunch |
| `xlb` | Demonhide Boots | 扩展 | `items_armor_boot_leather_boots` | Boots of Aether、Boots of Firewalk、Boots of the Serpent、Boots of the Valiant 等 16 件 |
| `xmb` | Mesh Boots | 扩展 | `items_armor_boot_chain_boots` | Marrowwalk、Orcish Walkgarb、Silkweave、Treads of Cthon |
| `xtb` | Battle Boots | 扩展 | `items_armor_boot_light_plate_boots` | Goblin Toe、Vindalay's Sole、War Traveler |
| `xvb` | Sharkskin Boots | 扩展 | `items_armor_boot_heavy_boots` | Gorefoot、Icelander's Wear、Sandstorm Trek、Waterwalk |
| `ybt` | Spirit Boots | 精英 | `items_armor_boot_crystal_boots` | Wren's Reinforced Tech Boots |
| `yhb` | Gladiator Boots | 精英 | `items_armor_boot_plate_boots` | Gore Rider、Lightmaster's Walk、Shadow Dancer、Tearhaunch |
| `ylb` | Rogue Boots | 精英 | `items_armor_boot_leather_boots` | Boots of Aether、Boots of Firewalk、Boots of the Serpent、Boots of the Valiant 等 16 件 |

#### Boots（33）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ymb` | Sepulcher Boots | 精英 | `items_armor_boot_chain_boots` | Marrowwalk、Orcish Walkgarb、Silkweave、Treads of Cthon |
| `ytb` | Plated Boots | 精英 | `items_armor_boot_light_plate_boots` | Goblin Toe、Vindalay's Sole、War Traveler |
| `yvb` | Viper Boots | 精英 | `items_armor_boot_heavy_boots` | Gorefoot、Icelander's Wear、Sandstorm Trek、Waterwalk |

### Gloves（33）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `2hg` | Gaunlets(H) | 普通 | `items_armor_glove_gaunlets_h` | Frostburn、Heartrand's Gaunts、Hellmouth、Steelrend |
| `2lg` | Gloves(L) | 普通 | `items_armor_glove_gloves_l` | Death's Grip、Gloves of Nor Tiraj、Gloves of the Dark Mage、Greiz's Legion 等 15 件 |
| `2mg` | Bracers(M) | 普通 | `items_armor_glove_bracers_m` | Chance Guards、Ghoulhide、Gloves of Firebrand、Soul Drainer |
| `2tg` | Light Gauntlets | 普通 | `items_armor_glove_light_gauntlets` | Darkflight Hand、Lava Gout、Magefist |
| `2vg` | Heavy Gloves | 普通 | `items_armor_glove_heavy_gloves` | Bloodfist、Dracul's Grasp、Gravepalm、Hand of Grog |
| `4hg` | War Gauntlets | 扩展 | `items_armor_glove_gaunlets_h` | Frostburn、Heartrand's Gaunts、Hellmouth、Steelrend |
| `4lg` | Demonhide Gloves | 扩展 | `items_armor_glove_gloves_l` | Death's Grip、Gloves of Nor Tiraj、Gloves of the Dark Mage、Greiz's Legion 等 15 件 |
| `4mg` | Heavy Bracers | 扩展 | `items_armor_glove_bracers_m` | Chance Guards、Ghoulhide、Gloves of Firebrand、Soul Drainer |
| `4tg` | Battle Gauntlets | 扩展 | `items_armor_glove_light_gauntlets` | Darkflight Hand、Lava Gout、Magefist |
| `4vg` | Sharkskin Gloves | 扩展 | `items_armor_glove_heavy_gloves` | Bloodfist、Dracul's Grasp、Gravepalm、Hand of Grog |

#### Gloves（33）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `hgl` | Gaunlets(H) | 普通 | `items_armor_glove_gaunlets_h` | Frostburn、Heartrand's Gaunts、Hellmouth、Steelrend |
| `irg` | Iron Guards | 普通 | `items_armor_glove_iron_guards` | Fireheart's Hand |
| `lgl` | Gloves(L) | 普通 | `items_armor_glove_gloves_l` | Death's Grip、Gloves of Nor Tiraj、Gloves of the Dark Mage、Greiz's Legion 等 15 件 |
| `mgl` | Bracers(M) | 普通 | `items_armor_glove_bracers_m` | Chance Guards、Ghoulhide、Gloves of Firebrand、Soul Drainer |
| `tgl` | Light Gauntlets | 普通 | `items_armor_glove_light_gauntlets` | Darkflight Hand、Lava Gout、Magefist |
| `uhg` | Ogre Gauntlets | 精英 | `items_armor_glove_gaunlets_h` | Frostburn、Heartrand's Gaunts、Hellmouth、Steelrend |
| `ulg` | Bramble Mitts | 精英 | `items_armor_glove_gloves_l` | Death's Grip、Gloves of Nor Tiraj、Gloves of the Dark Mage、Greiz's Legion 等 15 件 |
| `umg` | Vambraces | 精英 | `items_armor_glove_bracers_m` | Chance Guards、Ghoulhide、Gloves of Firebrand、Soul Drainer |
| `utg` | Crusader Gauntlets | 精英 | `items_armor_glove_light_gauntlets` | Darkflight Hand、Lava Gout、Magefist |
| `uvg` | Vampirebone Gloves | 精英 | `items_armor_glove_heavy_gloves` | Bloodfist、Dracul's Grasp、Gravepalm、Hand of Grog |

#### Gloves（33）（表3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `vgl` | Heavy Gloves | 普通 | `items_armor_glove_heavy_gloves` | Bloodfist、Dracul's Grasp、Gravepalm、Hand of Grog |
| `xhg` | War Gauntlets | 扩展 | `items_armor_glove_gaunlets_h` | Frostburn、Heartrand's Gaunts、Hellmouth、Steelrend |
| `xig` | Imperial Guards | 扩展 | `items_armor_glove_iron_guards` | Fireheart's Hand |
| `xlg` | Demonhide Gloves | 扩展 | `items_armor_glove_gloves_l` | Death's Grip、Gloves of Nor Tiraj、Gloves of the Dark Mage、Greiz's Legion 等 15 件 |
| `xmg` | Heavy Bracers | 扩展 | `items_armor_glove_bracers_m` | Chance Guards、Ghoulhide、Gloves of Firebrand、Soul Drainer |
| `xtg` | Battle Gauntlets | 扩展 | `items_armor_glove_light_gauntlets` | Darkflight Hand、Lava Gout、Magefist |
| `xvg` | Sharkskin Gloves | 扩展 | `items_armor_glove_heavy_gloves` | Bloodfist、Dracul's Grasp、Gravepalm、Hand of Grog |
| `yhg` | Titan Bracers | 精英 | `items_armor_glove_gaunlets_h` | Frostburn、Heartrand's Gaunts、Hellmouth、Steelrend |
| `yig` | Royal Guards | 精英 | `items_armor_glove_iron_guards` | Fireheart's Hand |
| `ylg` | Spellcaster Gloves | 精英 | `items_armor_glove_gloves_l` | Death's Grip、Gloves of Nor Tiraj、Gloves of the Dark Mage、Greiz's Legion 等 15 件 |

#### Gloves（33）（表4）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ymg` | Sepulcher Gloves | 精英 | `items_armor_glove_bracers_m` | Chance Guards、Ghoulhide、Gloves of Firebrand、Soul Drainer |
| `ytg` | Gladiator Bracers | 精英 | `items_armor_glove_light_gauntlets` | Darkflight Hand、Lava Gout、Magefist |
| `yvg` | Viper Hands | 精英 | `items_armor_glove_heavy_gloves` | Bloodfist、Dracul's Grasp、Gravepalm、Hand of Grog |

### Pelt（20）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `dr1` | Wolf Head | 普通 | `items_armor_pelt_wolf_head` | Aire Libre、Cerebus' Bite、Con Dar Warpaint、Fang's Valor 等 7 件 |
| `dr2` | Hawk Helm | 普通 | `items_armor_pelt_hawk_helm` | Shadow Crow |
| `dr3` | Antlers | 普通 | `items_armor_pelt_antlers` | Alizee's Flaming Horns、Spirit Keeper |
| `dr4` | Falcon Mask | 普通 | `items_armor_pelt_falcon_mask` | Ravenlore、Razor Beak |
| `dr5` | Spirit Mask | 普通 | `items_armor_pelt_spirit_mask` | Jalal's Mane、Starwolf's Facade |
| `dr6` | Alpha Helm | 扩展 | `items_armor_pelt_wolf_head` | Aire Libre、Cerebus' Bite、Con Dar Warpaint、Fang's Valor 等 7 件 |
| `dr7` | Griffon Headress | 扩展 | `items_armor_pelt_hawk_helm` | Shadow Crow |
| `dr8` | Hunter's Guise | 扩展 | `items_armor_pelt_antlers` | Alizee's Flaming Horns、Spirit Keeper |
| `dr9` | Sacred Feathers | 扩展 | `items_armor_pelt_falcon_mask` | Ravenlore、Razor Beak |
| `dra` | Totemic Mask | 扩展 | `items_armor_pelt_spirit_mask` | Jalal's Mane、Starwolf's Facade |

#### Pelt（20）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `drb` | Blood Spirt | 精英 | `items_armor_pelt_wolf_head` | Aire Libre、Cerebus' Bite、Con Dar Warpaint、Fang's Valor 等 7 件 |
| `drc` | Sun Spirit | 精英 | `items_armor_pelt_hawk_helm` | Shadow Crow |
| `drd` | Earth Spirit | 精英 | `items_armor_pelt_antlers` | Alizee's Flaming Horns、Spirit Keeper |
| `dre` | Sky Spirit | 精英 | `items_armor_pelt_falcon_mask` | Ravenlore、Razor Beak |
| `drf` | Dream Spirit | 精英 | `items_armor_pelt_spirit_mask` | Jalal's Mane、Starwolf's Facade |
| `m15` | Mythical Dream Spirit | 普通 | `items_armor_pelt_spirit_mask` | Jalal's Mane、Starwolf's Facade |
| `qda` | Totemic Mask | 扩展 | `items_armor_pelt_spirit_mask` | Jalal's Mane、Starwolf's Facade |
| `qdb` | Blood Spirt | 精英 | `items_armor_pelt_wolf_head` | Aire Libre、Cerebus' Bite、Con Dar Warpaint、Fang's Valor 等 7 件 |
| `qdd` | Earth Spirit | 精英 | `items_armor_pelt_antlers` | Alizee's Flaming Horns、Spirit Keeper |
| `qde` | Sky Spirit | 精英 | `items_armor_pelt_falcon_mask` | Ravenlore、Razor Beak |

### Grimoire（19）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `w1a` | Burnt Text | 扩展 | `items_armor_grimoires_oldbook` | — |
| `w1b` | Occult Tome | 精英 | `items_armor_grimoires_tome_book` | — |
| `w1c` | Blasphemous Compendium | 精英 | `items_armor_grimoires_compendium` | Paper Cuts |
| `w1d` | Blasphemous Grimoire | 精英 | `items_armor_grimoires_grimoire` | Book of Mirrors、Chains of the Damned、Litany of Scorched Earth、Spark of Death 等 12 件 |
| `wa1` | Old Book | 普通 | `items_armor_grimoires_oldbook` | — |
| `wa2` | Tome | 普通 | `items_armor_grimoires_tome_book` | — |
| `wa3` | Codex | 普通 | `items_armor_grimoires_codex` | Searing Rites |
| `wa4` | Compendium | 普通 | `items_armor_grimoires_compendium` | Paper Cuts |
| `wa5` | Grimoire | 普通 | `items_armor_grimoires_grimoire` | Book of Mirrors、Chains of the Damned、Litany of Scorched Earth、Spark of Death 等 12 件 |
| `wa6` | Burnt Text | 扩展 | `items_armor_grimoires_oldbook` | — |

#### Grimoire（19）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `wa7` | Dark Tome | 扩展 | `items_armor_grimoires_tome_book` | — |
| `wa8` | Dark Codex | 扩展 | `items_armor_grimoires_codex` | Searing Rites |
| `wa9` | Possessed Compendium | 扩展 | `items_armor_grimoires_compendium` | Paper Cuts |
| `waa` | Possessed Grimoire | 扩展 | `items_armor_grimoires_grimoire` | Book of Mirrors、Chains of the Damned、Litany of Scorched Earth、Spark of Death 等 12 件 |
| `wab` | Forgotten Volume | 精英 | `items_armor_grimoires_oldbook` | — |
| `wac` | Occult Tome | 精英 | `items_armor_grimoires_tome_book` | — |
| `wad` | Occult Codex | 精英 | `items_armor_grimoires_codex` | Searing Rites |
| `wae` | Blasphemous Compendium | 精英 | `items_armor_grimoires_compendium` | Paper Cuts |
| `waf` | Blasphemous Grimoire | 精英 | `items_armor_grimoires_grimoire` | Book of Mirrors、Chains of the Damned、Litany of Scorched Earth、Spark of Death 等 12 件 |

### Primal Helm（19）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ba1` | Jawbone Cap | 普通 | `items_armor_helmet_jawbone_cap` | Hinge of Sinnew |
| `ba2` | Fanged Helm | 普通 | `items_armor_helmet_fanged_helm` | Crusheye、Wolfhowl |
| `ba3` | Horned Helm | 普通 | `items_armor_helmet_horned_helm` | Demonhorn's Edge、The Raging Bull |
| `ba4` | Assault Helmet | 普通 | `items_armor_helmet_assault_helmet` | Army of One、Halaberd's Reign |
| `ba5` | Avenger Guard | 普通 | `items_armor_helmet_avenger_guard` | Arreat's Face、The Augmentor |
| `ba6` | Jawbone Visor | 扩展 | `items_armor_helmet_jawbone_cap` | Hinge of Sinnew |
| `ba7` | Lion Helm | 扩展 | `items_armor_helmet_fanged_helm` | Crusheye、Wolfhowl |
| `ba8` | Rage Mask | 扩展 | `items_armor_helmet_horned_helm` | Demonhorn's Edge、The Raging Bull |
| `ba9` | Savage Helmet | 扩展 | `items_armor_helmet_assault_helmet` | Army of One、Halaberd's Reign |
| `baa` | Slayer Guard | 扩展 | `items_armor_helmet_avenger_guard` | Arreat's Face、The Augmentor |

#### Primal Helm（19）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `bab` | Carnage Helm | 精英 | `items_armor_helmet_jawbone_cap` | Hinge of Sinnew |
| `bac` | Fury Visor | 精英 | `items_armor_helmet_fanged_helm` | Crusheye、Wolfhowl |
| `bad` | Destroyer Helm | 精英 | `items_armor_helmet_horned_helm` | Demonhorn's Edge、The Raging Bull |
| `bae` | Conquerer Crown | 精英 | `items_armor_helmet_assault_helmet` | Army of One、Halaberd's Reign |
| `baf` | Guardian Crown | 精英 | `items_armor_helmet_avenger_guard` | Arreat's Face、The Augmentor |
| `qba` | Slayer Guard | 扩展 | `items_armor_helmet_avenger_guard` | Arreat's Face、The Augmentor |
| `qbc` | Fury Visor | 精英 | `items_armor_helmet_fanged_helm` | Crusheye、Wolfhowl |
| `qbd` | Destroyer Helm | 精英 | `items_armor_helmet_horned_helm` | Demonhorn's Edge、The Raging Bull |
| `qbe` | Conquerer Crown | 精英 | `items_armor_helmet_assault_helmet` | Army of One、Halaberd's Reign |

### Auric Shields（18）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `pa1` | Targe | 普通 | `items_armor_shield_targe` | Dogma |
| `pa2` | Rondache | 普通 | `items_armor_shield_rondache` | Alma Negra、Archer's Bane、Faith、Godspeed 等 9 件 |
| `pa3` | Heraldic Shield | 普通 | `items_armor_shield_heraldic_shield` | Diablo's Crest |
| `pa4` | Aerin Shield | 普通 | `items_armor_shield_aerin_shield` | Dragonscale、Herald of Zakarum、The Bishop |
| `pa5` | Crown Shield | 普通 | `items_armor_shield_crown_shield` | King's Blessing |
| `pa6` | Akaran Targe | 扩展 | `items_armor_shield_targe` | Dogma |
| `pa7` | Akaran Rondache | 扩展 | `items_armor_shield_rondache` | Alma Negra、Archer's Bane、Faith、Godspeed 等 9 件 |
| `pa8` | Protector Shield | 扩展 | `items_armor_shield_heraldic_shield` | Diablo's Crest |
| `pa9` | Guilded Shield | 扩展 | `items_armor_shield_aerin_shield` | Dragonscale、Herald of Zakarum、The Bishop |
| `paa` | Royal Shield | 扩展 | `items_armor_shield_crown_shield` | King's Blessing |

#### Auric Shields（18）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `pab` | Sacred Targe | 精英 | `items_armor_shield_targe` | Dogma |
| `pac` | Sacred Rondache | 精英 | `items_armor_shield_rondache` | Alma Negra、Archer's Bane、Faith、Godspeed 等 9 件 |
| `pad` | Ancient Shield | 精英 | `items_armor_shield_heraldic_shield` | Diablo's Crest |
| `pae` | Zakarum Shield | 精英 | `items_armor_shield_aerin_shield` | Dragonscale、Herald of Zakarum、The Bishop |
| `paf` | Vortex Shield | 精英 | `items_armor_shield_crown_shield` | King's Blessing |
| `qp9` | Guilded Shield | 扩展 | `items_armor_shield_aerin_shield` | Dragonscale、Herald of Zakarum、The Bishop |
| `qpc` | Sacred Rondache | 精英 | `items_armor_shield_rondache` | Alma Negra、Archer's Bane、Faith、Godspeed 等 9 件 |
| `qpe` | Zakarum Shield | 精英 | `items_armor_shield_aerin_shield` | Dragonscale、Herald of Zakarum、The Bishop |

### Voodoo Heads（18）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ne1` | Preserved Head | 普通 | `items_armor_voodoo_head_preserved_head` | Wirt's Skull |
| `ne2` | Zombie Head | 普通 | `items_armor_voodoo_head_zombie_head` | — |
| `ne3` | Unraveller Head | 普通 | `items_armor_voodoo_head_unraveller_head` | — |
| `ne4` | Gargoyle Head | 普通 | `items_armor_voodoo_head_gargoyle_head` | Boneflame、Pitspawn's Gaze |
| `ne5` | Demon Head | 普通 | `items_armor_voodoo_head_demon_head` | Andariel's Face、Darkforce Spawn、Homunculus |
| `ne6` | Mummified Trophy | 扩展 | `items_armor_voodoo_head_preserved_head` | Wirt's Skull |
| `ne7` | Fetish Trophy | 扩展 | `items_armor_voodoo_head_zombie_head` | — |
| `ne8` | Sexton Trophy | 扩展 | `items_armor_voodoo_head_unraveller_head` | — |
| `ne9` | Cantor Trophy | 扩展 | `items_armor_voodoo_head_gargoyle_head` | Boneflame、Pitspawn's Gaze |
| `nea` | Heirophant Trophy | 扩展 | `items_armor_voodoo_head_demon_head` | Andariel's Face、Darkforce Spawn、Homunculus |

#### Voodoo Heads（18）（表2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `neb` | Minion Skull | 精英 | `items_armor_voodoo_head_preserved_head` | Wirt's Skull |
| `ned` | Overseer Skull | 精英 | `items_armor_voodoo_head_unraveller_head` | — |
| `nee` | Succubae Skull | 精英 | `items_armor_voodoo_head_gargoyle_head` | Boneflame、Pitspawn's Gaze |
| `nef` | Bloodlord Skull | 精英 | `items_armor_voodoo_head_demon_head` | Andariel's Face、Darkforce Spawn、Homunculus |
| `neg` | Hellspawn Skull | 精英 | `items_armor_voodoo_head_zombie_head` | — |
| `qna` | Heirophant Trophy | 扩展 | `items_armor_voodoo_head_gargoyle_head` | Boneflame、Pitspawn's Gaze |
| `qne` | Succubae Skull | 精英 | `items_armor_voodoo_head_demon_head` | Andariel's Face、Darkforce Spawn、Homunculus |
| `qnf` | Bloodlord Skull | 精英 | `items_armor_voodoo_head_demon_head` | Andariel's Face、Darkforce Spawn、Homunculus |

### Circlet（9）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `ci0` | Circlet | 普通 | `items_armor_circlet_circlet` | — |
| `ci1` | Coronet | 扩展 | `items_armor_circlet_coronet` | Zan-Esus' Commitment |
| `ci2` | Tiara | 精英 | `items_armor_circlet_tiara` | Kira's Guardian |
| `ci3` | Diadem | 精英 | `items_armor_circlet_diadem` | Griffon's Eye |
| `ci4` | Faceguard | 扩展 | `items_armor_circlet_faceguard` | Sightless Archer |
| `cix` | Hachigane | 普通 | `items_armor_circlet_hachigane` | Hijikata's Heart-blood |
| `m20` | Mythical Diadem | 普通 | `items_armor_circlet_diadem` | Griffon's Eye |
| `qi2` | Tiara | 扩展 | `items_armor_circlet_tiara` | Kira's Guardian |
| `qi3` | Diadem | 精英 | `items_armor_circlet_diadem` | Griffon's Eye |

### Cloak（3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `clk` | Cloak | 普通 | `items_armor_armor_cloak` | — |
| `xlk` | Summoner's Cloak | 扩展 | `items_armor_armor_cloak` | — |
| `ylk` | Enchanted Cloak | 精英 | `items_armor_armor_cloak` | — |

### Robe（3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `rob` | Robe | 普通 | `items_armor_armor_cape` | — |
| `xrb` | Mage Robe | 扩展 | `items_armor_armor_robe` | Darkmage's Robe |
| `yrb` | Archmage Robe | 精英 | `items_armor_armor_archmage_robe2` | — |

### Spirit Crown（3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `eht` | Spirit Crown | 普通 | `items_armor_circlet_spirit_crown` | Sparhawk's Spirit |
| `xht` | Ethereal Crown | 扩展 | `items_armor_circlet_spirit_crown` | Sparhawk's Spirit |
| `yht` | Enchanted Crown | 精英 | `items_armor_circlet_spirit_crown` | Sparhawk's Spirit |

## 杂项（28 个代码）

### amul（3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `amu` | Amulet |  | `items_misc_amulet_amulet` | Crescent Moon、Entropy Locket、Eye of the Beholder、Metalgrid |
| `au9` | LoD Amulet (soc) |  | `items_misc_amulet_amulet` | Crescent Moon、Entropy Locket、Eye of the Beholder、Metalgrid |
| `mam` | Mythical Amulet |  | `items_misc_amulet_amulet` | Crescent Moon、Entropy Locket、Eye of the Beholder、Metalgrid |

### ring（3）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `mrn` | Mythical Ring |  | `items_misc_ring_ring` | Fallen Star、Opalvein、Sling |
| `rin` | Ring |  | `items_misc_ring_ring` | Fallen Star、Opalvein、Sling |
| `rn9` | LoD Ring (soc) |  | `items_misc_ring_ring` | Fallen Star、Opalvein、Sling |

### aamu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `aam` | Ass Amulet |  | `items_misc_amulet_assassin_amulet` | Dweia's Revenge、Sub Sanity、Talisman of Kisshoten |

### arin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `arn` | Ass Ring |  | `items_misc_ring_assassin_ring` | Killjoy's Attitude、Lilith's Heart、Red Rose Petal |

### arrm（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `aq2` | Magic Arrows | 普通 | `items_misc_quiver_arrows` | Arrows of the Ice Queen、Kenji's Winged Arrows、Legolas' Quiver、Quiver of Prince Ashitaka 等 5 件 |

### bamu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `bam` | Bar Amulet |  | `items_misc_amulet_barb_amulet` | Khisanth、Smaqdoun's Painful Pride、Talisman of Bishamonten |

### boqm（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `cq2` | Magic Bolts | 普通 | `items_misc_quiver_bolts` | Borgoff's Bolts、Casca's Deadly Bolts、Delthanes' Enchanted Bolts、Infernal Apocalypse 等 5 件 |

### brin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `brg` | Bar Ring |  | `items_misc_ring_barb_ring` | Madawc's Frenzy、The Mad Celt's Shining Sparkly、Violet Petal |

### damu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `dam` | Dru Amulet |  | `items_misc_amulet_druid_amulet` | Grim Creaper、Talisman of Hotei、Yagul's Bloody Rage |

### drin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `drn` | Dru Ring |  | `items_misc_ring_druid_ring` | Alakashar Rahl、Dandelion Petal、Yagul's Wrath |

### lcha（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `cm3` | Grand Charm |  | `items_misc_charm_charm_large` | Gheed's Fortune、The Unknown Hero |

### mcha（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `cm2` | Large Charm |  | `items_misc_charm_charm_medium` | — |

### namu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `nam` | Nec Amulet |  | `items_misc_amulet_necro_amulet` | Daeveran's Stone、Talisman of Ebisu |

### nrin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `nrn` | Nec Ring |  | `items_misc_ring_necro_ring` | BlackMage's Knucklebone、Cactus Petal、Vorador's Essence |

### ocha（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `cm4` | Odd Charm |  | `items_misc_charm_odd_charm` | Deviant Cell |

### pamu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `pam` | Pal Amulet |  | `items_misc_amulet_pala_amulet` | BlackKnight's Holy Signet、Holy Deviant、Talisman of Daikokuten |

### prin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `prn` | Pal Ring |  | `items_misc_ring_pala_ring` | Rock of Aadeyen、The Tipsy Donut、White Rose Petal |

### samu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `sam` | Sor Amulet |  | `items_misc_amulet_sorceress_amulet` | Jade's Locket |

### scha（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `cm1` | Small Charm |  | `items_misc_charm_charm_small` | Vlad Tepe's Sustenance |

### srin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `srn` | Sor Ring |  | `items_misc_ring_sorceress_ring` | Forget-Me-Not Petal、Killashandra Ree's Black Crystal |

### wamu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `wam` | War Amulet |  | `items_misc_amulet_warlock_amulet` | Black Lotus、Morgoth's Unbound Madness、Talisman of Izanami |

### wrin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `wrn` | War Ring |  | `items_misc_ring_warlock_ring` | Fellstone、Wanderer's Omen、Wilting Petal |

### zamu（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `zam` | Ama Amulet |  | `items_misc_amulet_ama_amulet` | Plague's Last Arrowhead、Talisman of Benzaiten、Valhalla's Pendant |

### zrin（1）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `zrn` | Ama Ring |  | `items_misc_ring_ama_ring` | Dfuzzz's Fingerguard、Elven Blessing、Lily Petal |

## 其他（2 个代码）

### jewl（2）

| 代码 | 物品名 | 阶级 | 图片 | 该底材上的独特装备 |
|---|---|---|---|---|
| `jew` | Jewel |  | — | — |
| `mjw` | Mythical Jewel |  | — | — |

## 宝石（48 个代码）

> 两张 art 表**不覆盖宝石**，本节映射由 `gems.txt` 的 `name` 列与图片文件名比对得出。
> 数据表把黑曜石写作 `Obsidian`，图片名用 `onyx`；蓝宝石两边都拼作 `Saphire`（官方原样拼写错误）。

| 代码 | 名称 | 图片 |
|---|---|---|
| `gsv` | Amethyst | `items_misc_gem_amethyst` |
| `gpv` | Blemished Amethyst | `items_misc_gem_blemished_amethyst` |
| `gpw` | Blemished Diamond | `items_misc_gem_blemished_diamond` |
| `gpg` | Blemished Emerald | `items_misc_gem_blemished_emerald` |
| `gpk` | Blemished Obsidian | `items_misc_gem_blemished_onyx` |
| `gpr` | Blemished Ruby | `items_misc_gem_blemished_ruby` |
| `gpb` | Blemished Saphire | `items_misc_gem_blemished_saphire` |
| `skz` | Blemished Skull | `items_misc_gem_blemished_skull` |
| `gpy` | Blemished Topaz | `items_misc_gem_blemished_topaz` |
| `gcv` | Chipped Amethyst | `items_misc_gem_chipped_amethyst` |

#### 宝石（48 个代码）（表2）

| 代码 | 名称 | 图片 |
|---|---|---|
| `gcw` | Chipped Diamond | `items_misc_gem_chipped_diamond` |
| `gcg` | Chipped Emerald | `items_misc_gem_chipped_emerald` |
| `gck` | Chipped Obsidian | `items_misc_gem_chipped_onyx` |
| `gcr` | Chipped Ruby | `items_misc_gem_chipped_ruby` |
| `gcb` | Chipped Saphire | `items_misc_gem_chipped_saphire` |
| `skc` | Chipped Skull | `items_misc_gem_chipped_skull` |
| `gcy` | Chipped Topaz | `items_misc_gem_chipped_topaz` |
| `gsw` | Diamond | `items_misc_gem_diamond` |
| `gsg` | Emerald | `items_misc_gem_emerald` |
| `gfv` | Flawed Amethyst | `items_misc_gem_flawed_amethyst` |

#### 宝石（48 个代码）（表3）

| 代码 | 名称 | 图片 |
|---|---|---|
| `gfw` | Flawed Diamond | `items_misc_gem_flawed_diamond` |
| `gfg` | Flawed Emerald | `items_misc_gem_flawed_emerald` |
| `gfk` | Flawed Obsidian | `items_misc_gem_flawed_onyx` |
| `gfr` | Flawed Ruby | `items_misc_gem_flawed_ruby` |
| `gfb` | Flawed Saphire | `items_misc_gem_flawed_saphire` |
| `skf` | Flawed Skull | `items_misc_gem_flawed_skull` |
| `gfy` | Flawed Topaz | `items_misc_gem_flawed_topaz` |
| `gzv` | Flawless Amethyst | `items_misc_gem_flawless_amethyst` |
| `glw` | Flawless Diamond | `items_misc_gem_flawless_diamond` |
| `glg` | Flawless Emerald | `items_misc_gem_flawless_emerald` |

#### 宝石（48 个代码）（表4）

| 代码 | 名称 | 图片 |
|---|---|---|
| `gzk` | Flawless Obsidian | `items_misc_gem_flawless_onyx` |
| `glr` | Flawless Ruby | `items_misc_gem_flawless_ruby` |
| `skl` | Flawless Skull | `items_misc_gem_flawless_skull` |
| `gly` | Flawless Topaz | `items_misc_gem_flawless_topaz` |
| `glb` | Flwless Saphire | `items_misc_gem_flawless_saphire` |
| `gsk` | Obsidian | `items_misc_gem_onyx` |
| `gvb` | Perfect Amethyst | `items_misc_gem_perfect_amethyst` |
| `gwb` | Perfect Diamond | `items_misc_gem_perfect_diamond` |
| `ggb` | Perfect Emerald | `items_misc_gem_perfect_emerald` |
| `gbk` | Perfect Obsidian | `items_misc_gem_perfect_onyx` |

#### 宝石（48 个代码）（表5）

| 代码 | 名称 | 图片 |
|---|---|---|
| `grb` | Perfect Ruby | `items_misc_gem_perfect_ruby` |
| `gbb` | Perfect Saphire | `items_misc_gem_perfect_saphire` |
| `skb` | Perfect Skull | `items_misc_gem_perfect_skull` |
| `gyb` | Perfect Topaz | `items_misc_gem_perfect_topaz` |
| `gsr` | Ruby | `items_misc_gem_ruby` |
| `gsb` | Saphire | `items_misc_gem_saphire` |
| `sku` | Skull | `items_misc_gem_skull` |
| `gsy` | Topaz | `items_misc_gem_topaz` |

## 符文（94 个代码）

> 符文图片齐全，共 94 张。注意 `r50` 数据表名写 `Nul Rune`，图片文件名为 `null_rune`。
> 符文编号体系见 `mod_gameplay_guide.md` 7.3 节：`r01~r50` 汉字/元素符文、`r51~r83` LoD 传统、`r84~r97` 概念符文。

| 代码 | 名称 | 图片 |
|---|---|---|
| `r01` | I Rune | `items_misc_rune_i_rune` |
| `r02` | U Rune | `items_misc_rune_u_rune` |
| `r03` | Shi Rune | `items_misc_rune_shi_rune` |
| `r04` | Ka Rune | `items_misc_rune_ka_rune` |
| `r05` | N Rune | `items_misc_rune_n_rune` |
| `r06` | Ku Rune | `items_misc_rune_ku_rune` |
| `r07` | Yo Rune | `items_misc_rune_yo_rune` |
| `r08` | Ki Rune | `items_misc_rune_ki_rune` |
| `r09` | Ri Rune | `items_misc_rune_ri_rune` |
| `r10` | Mi Rune | `items_misc_rune_mi_rune` |

#### 符文（94 个代码）（表2）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r11` | Ya Rune | `items_misc_rune_ya_rune` |
| `r12` | A Rune | `items_misc_rune_a_rune` |
| `r13` | Tsu Rune | `items_misc_rune_tsu_rune` |
| `r14` | Chi Rune | `items_misc_rune_chi_rune` |
| `r15` | Sa Rune | `items_misc_rune_sa_rune` |
| `r16` | Yu Rune | `items_misc_rune_yu_rune` |
| `r17` | Ke Rune | `items_misc_rune_ke_rune` |
| `r18` | E Rune | `items_misc_rune_e_rune` |
| `r19` | Ko Rune | `items_misc_rune_ko_rune` |
| `r20` | Ra Rune | `items_misc_rune_ra_rune` |

#### 符文（94 个代码）（表3）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r21` | O Rune | `items_misc_rune_o_rune` |
| `r22` | Ho Rune | `items_misc_rune_ho_rune` |
| `r23` | Me Rune | `items_misc_rune_me_rune` |
| `r24` | Ru Rune | `items_misc_rune_ru_rune` |
| `r25` | Ta Rune | `items_misc_rune_ta_rune` |
| `r26` | To Rune | `items_misc_rune_to_rune` |
| `r27` | Wa Rune | `items_misc_rune_wa_rune` |
| `r28` | Ha Rune | `items_misc_rune_ha_rune` |
| `r29` | Na Rune | `items_misc_rune_na_rune` |
| `r30` | Ni Rune | `items_misc_rune_ni_rune` |

#### 符文（94 个代码）（表4）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r31` | Se Rune | `items_misc_rune_se_rune` |
| `r32` | Fu Rune | `items_misc_rune_fu_rune` |
| `r33` | Ma Rune | `items_misc_rune_ma_rune` |
| `r34` | Hi Rune | `items_misc_rune_hi_rune` |
| `r35` | Mo Rune | `items_misc_rune_mo_rune` |
| `r36` | No Rune | `items_misc_rune_no_rune` |
| `r37` | Te Rune | `items_misc_rune_te_rune` |
| `r38` | Ro Rune | `items_misc_rune_ro_rune` |
| `r39` | So Rune | `items_misc_rune_so_rune` |
| `r40` | Mu Rune | `items_misc_rune_mu_rune` |

#### 符文（94 个代码）（表5）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r41` | Ne Rune | `items_misc_rune_ne_rune` |
| `r42` | Re Rune | `items_misc_rune_re_rune` |
| `r43` | Su Rune | `items_misc_rune_su_rune` |
| `r44` | He Rune | `items_misc_rune_he_rune` |
| `r45` | Nu Rune | `items_misc_rune_nu_rune` |
| `r46` | Wo Rune | `items_misc_rune_wo_rune` |
| `r50` | Nul Rune | `items_misc_rune_null_rune` |
| `r51` | El Rune | `items_misc_rune_el_rune` |
| `r52` | Eld Rune | `items_misc_rune_eld_rune` |
| `r53` | Tir Rune | `items_misc_rune_tir_rune` |

#### 符文（94 个代码）（表6）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r54` | Nef Rune | `items_misc_rune_nef_rune` |
| `r55` | Eth Rune | `items_misc_rune_eth_rune` |
| `r56` | Ith Rune | `items_misc_rune_ith_rune` |
| `r57` | Tal Rune | `items_misc_rune_tal_rune` |
| `r58` | Ral Rune | `items_misc_rune_ral_rune` |
| `r59` | Ort Rune | `items_misc_rune_ort_rune` |
| `r60` | Thul Rune | `items_misc_rune_thul_rune` |
| `r61` | Amn Rune | `items_misc_rune_amn_rune` |
| `r62` | Sol Rune | `items_misc_rune_sol_rune` |
| `r63` | Shael Rune | `items_misc_rune_shael_rune` |

#### 符文（94 个代码）（表7）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r64` | Dol Rune | `items_misc_rune_dol_rune` |
| `r65` | Hel Rune | `items_misc_rune_hel_rune` |
| `r66` | Io Rune | `items_misc_rune_io_rune` |
| `r67` | Lum Rune | `items_misc_rune_lum_rune` |
| `r68` | Ko Rune | `items_misc_rune_ko_rune` |
| `r69` | Fal Rune | `items_misc_rune_fal_rune` |
| `r70` | Lem Rune | `items_misc_rune_lem_rune` |
| `r71` | Pul Rune | `items_misc_rune_pul_rune` |
| `r72` | Um Rune | `items_misc_rune_um_rune` |
| `r73` | Mal Rune | `items_misc_rune_mal_rune` |

#### 符文（94 个代码）（表8）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r74` | Ist Rune | `items_misc_rune_ist_rune` |
| `r75` | Gul Rune | `items_misc_rune_gul_rune` |
| `r76` | Vex Rune | `items_misc_rune_vex_rune` |
| `r77` | Ohm Rune | `items_misc_rune_ohm_rune` |
| `r78` | Lo Rune | `items_misc_rune_lo_rune` |
| `r79` | Sur Rune | `items_misc_rune_sur_rune` |
| `r80` | Ber Rune | `items_misc_rune_ber_rune` |
| `r81` | Jah Rune | `items_misc_rune_jah_rune` |
| `r82` | Cham Rune | `items_misc_rune_cham_rune` |
| `r83` | Zod Rune | `items_misc_rune_zod_rune` |

#### 符文（94 个代码）（表9）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r84` | Moon Rune | `items_misc_rune_moon_rune` |
| `r85` | Fire Rune | `items_misc_rune_fire_rune` |
| `r86` | Water Rune | `items_misc_rune_water_rune` |
| `r87` | Wood Rune | `items_misc_rune_wood_rune` |
| `r88` | Metal Rune | `items_misc_rune_metal_rune` |
| `r89` | Earth Rune | `items_misc_rune_earth_rune` |
| `r90` | Sun Rune | `items_misc_rune_sun_rune` |
| `r91` | Thunder Rune | `items_misc_rune_thunder_rune` |
| `r92` | Wind Rune | `items_misc_rune_wind_rune` |
| `r93` | Dragon Rune | `items_misc_rune_dragon_rune` |

#### 符文（94 个代码）（表10）

| 代码 | 名称 | 图片 |
|---|---|---|
| `r94` | Life Rune | `items_misc_rune_life_rune` |
| `r95` | Death Rune | `items_misc_rune_death_rune` |
| `r96` | Heaven Rune | `items_misc_rune_heaven_rune` |
| `r97` | God Rune | `items_misc_rune_god_rune` |

## 特殊宝石（36 个代码，均无图片）

> **重要**：这 12 种特殊宝石（每种 3 档品质）在插件图片目录中**没有任何图片文件**，
> 不是本索引遗漏，是插件本身未提供。玩家问外观时只能描述文字，不要编造图片名。

| 代码 | 名称 | 图片 |
|---|---|---|
| `xl0` | Flawed Frozen Soul | —（插件无图） |
| `xl1` | Flawed Shadow Quartz | —（插件无图） |
| `xl2` | Flawed Bleeding Stone | —（插件无图） |
| `xl3` | Flawed Burning Surphur | —（插件无图） |
| `xl4` | Flawed Dark Azurite | —（插件无图） |
| `xl5` | Flawed Bitter Peridot | —（插件无图） |
| `xl6` | Flawed Pulsing Opal | —（插件无图） |
| `xl7` | Flawed Enigmatic Cinnabar | —（插件无图） |
| `xl8` | Flawed Tomb Jade | —（插件无图） |
| `xl9` | Flawed Solid Mercury | —（插件无图） |

#### 特殊宝石（36 个代码，均无图片）（表2）

| 代码 | 名称 | 图片 |
|---|---|---|
| `xlx` | Flawed Storm Amber | —（插件无图） |
| `xly` | Flawed Tainted Tourmarine | —（插件无图） |
| `xr0` | Chipped Frozen Soul | —（插件无图） |
| `xr1` | Chipped Shadow Quartz | —（插件无图） |
| `xr2` | Chipped Bleeding Stone | —（插件无图） |
| `xr3` | Chipped Burning Surphur | —（插件无图） |
| `xr4` | Chipped Dark Azurite | —（插件无图） |
| `xr5` | Chipped Bitter Peridot | —（插件无图） |
| `xr6` | Chipped Pulsing Opal | —（插件无图） |
| `xr7` | Chipped Enigmatic Cinnabar | —（插件无图） |

#### 特殊宝石（36 个代码，均无图片）（表3）

| 代码 | 名称 | 图片 |
|---|---|---|
| `xr8` | Chipped Tomb Jade | —（插件无图） |
| `xr9` | Chipped Solid Mercury | —（插件无图） |
| `xrx` | Chipped Storm Amber | —（插件无图） |
| `xry` | Chipped Tainted Tourmarine | —（插件无图） |
| `xt0` | Frozen Soul | —（插件无图） |
| `xt1` | Shadow Quartz | —（插件无图） |
| `xt2` | Bleeding Stone | —（插件无图） |
| `xt3` | Burning Surphur | —（插件无图） |
| `xt4` | Dark Azurite | —（插件无图） |
| `xt5` | Bitter Peridot | —（插件无图） |

#### 特殊宝石（36 个代码，均无图片）（表4）

| 代码 | 名称 | 图片 |
|---|---|---|
| `xt6` | Pulsing Opal | —（插件无图） |
| `xt7` | Enigmatic Cinnabar | —（插件无图） |
| `xt8` | Tomb Jade | —（插件无图） |
| `xt9` | Solid Mercury | —（插件无图） |
| `xtx` | Storm Amber | —（插件无图） |
| `xty` | Tainted Tourmarine | —（插件无图） |

## 独特装备名 → 底材代码 反查表

玩家通常报的是独特装备的中文/英文名，不是代码。用这张表反查。

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Aakta's Defense | `items_armor_armor_aaktas_defense` | 精英 | — |
| Ace in the Hole | `items_weapon_sword_warlock_blade` | 普通 | Swords |
| Acero Frio | `items_armor_armor_chain_mail` | 精英 | — |
| Adrenaline Rush | `items_armor_helmet_great_helm` | 精英 | — |
| Aegis of Corruption | `mythical_aegisofcorruption` |  | — |
| Agent of the Light | `items_weapon_scepter_scepter` | 精英 | Wands and scepters |
| Aire Libre | `items_armor_pelt_wolf_head` | 精英 | — |
| Alakashar Rahl | `items_misc_ring_druid_ring` |  | — |
| Albrieght's Bonemask | `items_armor_helmet_wormskull` | 普通 | — |
| Alea Jacta Est | `items_weapon_axe_deathspade` | 精英 | Axes |

#### 独特装备名 → 底材代码 反查表（表2）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Alizee's Flaming Horns | `items_armor_pelt_antlers` | 普通 | — |
| Alma Negra | `items_armor_shield_rondache` | 精英 | — |
| Ancient Guardian | `items_armor_armor_chain_mail` | 扩展 | — |
| Ancient Kaa's Soul | `items_armor_helmet_bone_helm` | 扩展 | — |
| Ancient Piercer | `items_weapon_bow_short_battle_bow` | 普通 | Bows |
| Ancient Totem of Scosglen | `mythical_ancienttotemofscosglen` |  | — |
| Andariel's Face | `items_armor_voodoo_head_demon_head` | 普通 | — |
| Andariel's Visage | `items_armor_helmet_mask` | 精英 | — |
| Anguirel | `items_weapon_knife_blade` | 普通 | Daggers |
| Annihilus | `items_misc_charm_annihilus` |  | — |

#### 独特装备名 → 底材代码 反查表（表3）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Apocalypse Stone | `items_weapon_orb_clasped_orb` | 扩展 | Orbs |
| Arachnid Mesh | `items_armor_belt_sash_l` | 精英 | — |
| Arc's Skewer | `items_weapon_mace_bloodrise` | 普通 | Maces and hammers |
| Archer's Bane | `items_armor_shield_rondache` | 普通 | — |
| Arioc's Needle | `items_weapon_spear_spear` | 精英 | Spears |
| Arkaine's Valor | `items_armor_armor_splint_mail` | 扩展 | — |
| Arm of King Leoric | `items_weapon_wand_gravenspine` | 扩展 | Wands and scepters |
| Arm of the Skeleton | `items_weapon_wand_arm_skeleton` | 精英 | Wands and scepters |
| Armor of the Deep | `items_armor_armor_chain_mail` | 扩展 | — |
| Armor of the Dragon Mage | `items_armor_armor_chain_mail` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表4）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Armor of the Wind | `items_armor_armor_armor_of_the_wind` | 扩展 | — |
| Army of One | `items_armor_helmet_assault_helmet` | 普通 | — |
| Arreat's Face | `items_armor_helmet_avenger_guard` | 扩展 | — |
| Arreat's Faceplate | `items_armor_helmet_helm` | 精英 | — |
| Arreat's Peak | `items_weapon_hammer_great_maul` | 普通 | Maces and hammers |
| Arrows of the Ice Queen | `items_misc_quiver_arrows` | 普通 | — |
| Ars Al'Diabolos | `items_armor_grimoires_ars_aldiablolos` | 精英 | — |
| Ars Dul'Mephistos | `items_armor_grimoires_ars_aldiablolos` | 精英 | — |
| Ars Tor'Baalos | `items_armor_grimoires_ars_aldiablolos` | 精英 | — |
| Artemis' Wrath | `items_weapon_bow_long_bow` | 精英 | Bows |

#### 独特装备名 → 底材代码 反查表（表5）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Arthur's Crown | `items_armor_helmet_crown` | 精英 | — |
| Astreon's Iron Ward | `items_weapon_scepter_war_scepter` | 精英 | Wands and scepters |
| Athena's Wrath | `items_weapon_polearm_athenas_wrath` | 扩展 | Polearms |
| Athulua's Final Hunt | `mythical_athuluasfinalhunt` |  | — |
| Atlastrust | `items_armor_armor_haemosus_adament` | 精英 | — |
| Atma's Scarab | `items_misc_amulet_atma_scarab` |  | — |
| Atma's Wail | `items_armor_armor_gothic_plate` | 扩展 | — |
| Auraura's Jewel | `items_weapon_orb_clasped_orb` | 扩展 | Orbs |
| Avatar of Nature's Infused Horns | `mythical_avatarofnaturesinfusedhorns` |  | — |
| Axe of Fechmar | `items_weapon_axe_large_axe` | 普通 | Axes |

#### 独特装备名 → 底材代码 反查表（表6）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Axe of Souls | `items_weapon_axe_axe_of_souls` | 普通 | Axes |
| Axe of the Elements | `items_weapon_axe_the_gnasher` | 扩展 | Axes |
| Azimuth's Regard | `items_weapon_orb_clasped_orb` | 扩展 | Orbs |
| Azurewrath | `items_weapon_sword_crystal_sword` | 精英 | Swords |
| Baal's Eye | `items_misc_body_part_baals_eye` | 精英 | Orbs |
| Baal's Vile Whisper | `mythical_baalsvilewhisper` |  | — |
| Backbiter | `items_weapon_spear_spear` | 精英 | Spears |
| Baezil's Vortex | `items_weapon_mace_flail` | 扩展 | Maces and hammers |
| Bakou's Sharpshooter | `items_weapon_bow_long_bow` | 普通 | Bows |
| Band of Constriction | `items_armor_belt_belt_m` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表7）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Bane Ash | `items_weapon_staff_short_staff` | 普通 | Staves |
| Baranar's Star | `items_weapon_mace_bloodrise` | 精英 | Maces and hammers |
| Barbaric Devastator | `items_weapon_axe_the_minataur` | 精英 | Axes |
| Bartuc's Cut-Throat | `items_weapon_h2h_claws` | 扩展 | Claws |
| Battle Hymn | `items_weapon_axe_hand_axe` | 扩展 | Axes |
| Battlecharge | `items_armor_belt_belt_m` | 扩展 | — |
| Beads of the Guardian | `items_misc_amulet_amulet4` |  | — |
| Beast of the Night | `items_armor_helmet_beast_of_the_night` | 精英 | — |
| Beowulf's Mask | `items_armor_helmet_beowulf_mask` | 精英 | — |
| Biggin's Bonnet | `items_armor_helmet_war_bonnet` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表8）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Bill of the Crane Shamans | `items_weapon_polearm_poleaxe` | 扩展 | Polearms |
| Bing Sz Wang | `items_weapon_sword_claymore` | 扩展 | Swords |
| Black Armor | `items_armor_armor_chain_mail` | 扩展 | — |
| Black Death | `items_weapon_sword_long_sword` | 扩展 | Swords |
| Black Gypsum | `items_weapon_h2h_katar` | 扩展 | Claws |
| Black Hades | `items_armor_armor_full_plate_mail` | 扩展 | — |
| Black Hole | `items_armor_shield_black_hole` | 精英 | — |
| Black Lotus | `items_misc_amulet_warlock_amulet` |  | — |
| BlackKnight's Holy Signet | `items_misc_amulet_pala_amulet` |  | — |
| BlackMage's Knucklebone | `items_misc_ring_necro_ring` |  | — |

#### 独特装备名 → 底材代码 反查表（表9）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Blackbog's Sharp | `items_weapon_knife_the_jade_tan_do` | 扩展 | Daggers |
| Blackened Blade of Arkanon | `items_weapon_sword_blacktongue` | 精英 | Swords |
| Blackhand Key | `items_weapon_wand_blackhand_key` | 扩展 | Wands and scepters |
| Blackhorn's Face | `items_armor_helmet_mask` | 扩展 | — |
| Blackleach Blade | `items_weapon_polearm_voulge` | 扩展 | Polearms |
| Blackoak Shield | `items_armor_shield_umbral_disk` | 精英 | — |
| Blacktongue | `items_weapon_sword_blacktongue` | 普通 | Swords |
| Blade of Ali Baba | `items_weapon_sword_falchion` | 扩展 | Swords |
| Blade of Corruption | `items_weapon_polearm_scythe` | 精英 | Polearms |
| Blade of Oblivion | `items_weapon_polearm_scythe` | 普通 | Polearms |

#### 独特装备名 → 底材代码 反查表（表10）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Blade of Righteousness | `items_weapon_sword_long_sword` | 精英 | Swords |
| Blade of the Fallen Angel | `items_weapon_knife_blade` | 精英 | Swords |
| Blade of the Reaper | `items_weapon_polearm_scythe` | 扩展 | Polearms |
| Bladebone | `items_weapon_axe_double_axe` | 普通 | Axes |
| Bladebuckle | `items_armor_belt_girdle_h` | 普通 | — |
| Blanchwood Vest | `items_armor_armor_blanchwood_vest` | 精英 | — |
| Blastbark | `items_weapon_bow_long_war_bow` | 普通 | Bows |
| Blazeband | `items_armor_belt_belt_m` | 精英 | — |
| Blessed Avenger | `items_weapon_scepter_grand_scepter` | 普通 | Wands and scepters |
| Blinkbat's Form | `items_armor_armor_leather_armor` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表11）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Blizzard's Sword | `items_weapon_sword_flamberge` | 普通 | Swords |
| Blood Crescent | `items_weapon_sword_blood_crescent` | 普通 | Swords |
| Blood Raven's Charge | `items_weapon_bow_hellclap` | 精英 | Bows |
| Blood Splinter | `items_weapon_club_stoutnail` | 扩展 | Maces and hammers |
| Bloodfist | `items_armor_glove_heavy_gloves` | 普通 | — |
| Bloodletter | `items_weapon_sword_short_sword` | 扩展 | Swords |
| Bloodmoon | `items_weapon_sword_hexfire` | 精英 | Swords |
| Bloodpact Shard | `items_weapon_knife_dagger` | 精英 | Daggers |
| Bloodraven's Arch | `items_weapon_bow_short_bow` | 精英 | Bows |
| Bloodrise | `items_weapon_mace_bloodrise` | 普通 | Maces and hammers |

#### 独特装备名 → 底材代码 反查表（表12）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Bloodthief | `items_weapon_spear_brandistock` | 普通 | Spears |
| Bloodtree Stump | `items_weapon_hammer_maul` | 扩展 | Maces and hammers |
| Blustone's Belt | `items_armor_belt_heavy_belt` | 普通 | — |
| Bohemian Stone | `items_misc_gem_bohemian_stone` |  | — |
| Bone Reaver | `items_weapon_polearm_scythe` | 精英 | Polearms |
| Boneflame | `items_armor_voodoo_head_gargoyle_head` | 精英 | — |
| Boneflesh | `items_armor_armor_plate_mail` | 普通 | — |
| Bonehew | `items_weapon_polearm_bardiche` | 精英 | Polearms |
| Bonemash | `items_weapon_mace_bonemash` | 普通 | Maces and hammers |
| Boneshade | `items_weapon_wand_gravenspine` | 精英 | Wands and scepters |

#### 独特装备名 → 底材代码 反查表（表13）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Boneslayer Blade | `items_weapon_axe_brainhew` | 扩展 | Axes |
| Bonesnap | `items_weapon_hammer_bonesob` | 普通 | Maces and hammers |
| Book of Mirrors | `items_armor_grimoires_grimoire` | 普通 | — |
| Boots of Aether | `items_armor_boot_leather_boots` | 精英 | — |
| Boots of Firewalk | `items_armor_boot_leather_boots` | 普通 | — |
| Boots of the Serpent | `items_armor_boot_leather_boots` | 精英 | — |
| Boots of the Valiant | `items_armor_boot_leather_boots` | 扩展 | — |
| Borgoff's Bolts | `items_misc_quiver_bolts` | 普通 | — |
| Bow of the Stars | `items_weapon_bow_long_war_bow` | 普通 | Bows |
| Brainhew | `items_weapon_axe_brainhew` | 普通 | Axes |

#### 独特装备名 → 底材代码 反查表（表14）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Brilliance | `items_armor_armor_chain_mail` | 精英 | — |
| Bruenor's Cranium | `items_armor_circlet_bruenors_cranium` | 精英 | — |
| Bul-Kathos' Rage | `items_weapon_hammer_bonesob` | 普通 | Maces and hammers |
| Bul-Kathos' Wedding Band | `items_misc_ring_bul_kathos_wedding_band` |  | — |
| Burial Mask of Marduuk | `items_armor_helmet_helm` | 扩展 | — |
| Buriza-Do Kyanon | `mythical_burizadokyanon` |  | — |
| Burning Sands | `items_weapon_staff_short_staff` | 精英 | Staves |
| Burning Sleeve | `items_weapon_h2h_katar` | 普通 | Claws |
| Butcher's Pupil | `items_weapon_axe_deathspade` | 扩展 | Axes |
| Butcher's Tenderizer | `items_weapon_mace_bloodrise` | 精英 | Maces and hammers |

#### 独特装备名 → 底材代码 反查表（表15）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Bverrit Keep | `items_armor_shield_bverrit_keep` | 普通 | — |
| Cactus Petal | `items_misc_ring_necro_ring` |  | — |
| Caesar's Revenge | `items_weapon_mace_caesar_revenge` | 精英 | Maces and hammers |
| Call of the Guardian | `items_weapon_polearm_poleaxe` | 精英 | Polearms |
| Cap of the Blessed | `items_armor_helmet_helm` | 扩展 | — |
| Cap of the Raven | `items_armor_helmet_war_bonnet` | 普通 | — |
| Carin Shard | `items_weapon_wand_yew_wand` | 扩展 | Wands and scepters |
| Carrion Wind | `items_misc_ring_carrion_wind` |  | — |
| Casca's Deadly Bolts | `items_misc_quiver_bolts` | 普通 | — |
| Cataclysm | `items_weapon_bow_crossbow` | 扩展 | Crossbows |

#### 独特装备名 → 底材代码 反查表（表16）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Caveman's Fury | `items_weapon_club_caveman_fury` | 精英 | Maces and hammers |
| Celestial Avenger | `items_weapon_sword_plague_bearer` | 扩展 | Swords |
| Celestial Shard | `items_misc_gem_celestial_shard` |  | — |
| Cerebus' Bite | `items_armor_pelt_wolf_head` | 精英 | — |
| Chains of Binding | `items_armor_armor_chain_mail` | 精英 | — |
| Chains of the Damned | `items_armor_grimoires_grimoire` | 精英 | — |
| Chance Guards | `items_armor_glove_bracers_m` | 普通 | — |
| Chaos Launcher | `items_weapon_bow_hellcast` | 精英 | Crossbows |
| Chillcobble | `items_armor_boot_leather_boots` | 扩展 | — |
| Chromatic Ire | `items_weapon_staff_lazarus_spire` | 扩展 | Staves |

#### 独特装备名 → 底材代码 反查表（表17）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Cinderspark | `items_weapon_wand_cinderspark` | 扩展 | Wands and scepters |
| Circle of the Ancients | `items_armor_belt_belt_m` | 扩展 | — |
| Clavo Platino | `items_weapon_h2h_claws` | 精英 | Claws |
| Cliffkiller | `items_weapon_bow_long_battle_bow` | 扩展 | Bows |
| Cloudcrack | `items_weapon_sword_blacktongue` | 扩展 | Swords |
| Coif of Glory | `items_armor_helmet_coif_of_glory` | 普通 | — |
| Coldfist's Icy Stare | `items_armor_helmet_great_helm` | 精英 | — |
| Coldkill | `items_weapon_axe_the_gnasher` | 扩展 | Axes |
| Coldsteel Eye | `items_weapon_sword_blood_crescent` | 扩展 | Swords |
| Collar of the Minotaur | `items_misc_amulet_amulet3` |  | — |

#### 独特装备名 → 底材代码 反查表（表18）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Con Dar Warpaint | `items_armor_pelt_wolf_head` | 扩展 | — |
| Constricting Ring | `items_misc_ring_constricting_ring` |  | — |
| Corpsefire's Head | `items_armor_shield_corpsefire_head` | 普通 | — |
| Corpsemourn | `items_armor_armor_corpsemourn` | 扩展 | — |
| Corrupted Sanctuary | `items_armor_armor_elven_chain` | 普通 | — |
| Cottonmouth Jacket | `items_armor_armor_chain_mail` | 精英 | — |
| Crainte Vomir | `items_weapon_sword_shadowfang` | 扩展 | Swords |
| Cranebeak | `items_weapon_axe_mindrend` | 精英 | Axes |
| Crescent Moon | `items_misc_amulet_amulet` |  | — |
| Crow Caw | `items_armor_armor_scale_mail` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表19）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Crown of Ages | `items_armor_helmet_crown` | 精英 | — |
| Crown of Thieves | `items_armor_helmet_crown_of_thieves` | 扩展 | — |
| Crown of the Mountain King | `items_armor_helmet_helm` | 普通 | — |
| Cruel Heart | `items_weapon_orb_sacred_globe` | 普通 | Orbs |
| Crusheye | `items_armor_helmet_fanged_helm` | 普通 | — |
| Crushflange | `items_weapon_mace_mace` | 普通 | Maces and hammers |
| Culwen's Point | `items_weapon_sword_war_sword` | 普通 | Swords |
| Cyclop's Protector | `items_armor_shield_cyclop_protector` | 精英 | — |
| Daedalus' Bolts | `items_weapon_quiver_daedalus_bolts` | 普通 | — |
| Daeveran's Stone | `items_misc_amulet_necro_amulet` |  | — |

#### 独特装备名 → 底材代码 反查表（表20）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Dandelion Petal | `items_misc_ring_druid_ring` |  | — |
| Dark Clan Crusher | `items_weapon_club_felloak` | 扩展 | Maces and hammers |
| Dark Knight's Dread | `items_weapon_axe_hand_axe` | 精英 | Axes |
| Darkflight Hand | `items_armor_glove_light_gauntlets` | 普通 | — |
| Darkforce Spawn | `items_armor_voodoo_head_demon_head` | 精英 | — |
| Darkglow | `items_armor_armor_ring_mail` | 普通 | — |
| Darkmage's Robe | `items_armor_armor_robe` | 普通 | — |
| Darksight Helm | `items_armor_helmet_duskdeep` | 扩展 | — |
| Darkteflan | `items_weapon_sword_two_handed_sword` | 普通 | Swords |
| Darth Maul | `items_weapon_club_darth_maul` | 精英 | Maces and hammers |

#### 独特装备名 → 底材代码 反查表（表21）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Deadly Hunter | `items_weapon_bow_crossbow` | 精英 | Crossbows |
| Deadly Precision | `items_weapon_bow_doomspittle` | 精英 | Crossbows |
| Death Cleaver | `items_weapon_axe_war_axe` | 精英 | Axes |
| Death's Cowl | `items_armor_helmet_deaths_cowl` | 精英 | — |
| Death's Fathom | `items_weapon_orb_dragon_stone` | 精英 | Orbs |
| Death's Game | `items_weapon_knife_throwing_knife` | 精英 | Daggers |
| Death's Grip | `items_armor_glove_gloves_l` | 精英 | — |
| Death's Scythe | `items_weapon_polearm_scythe` | 扩展 | Polearms |
| Death's Web | `items_weapon_wand_grim_wand` | 精英 | Wands and scepters |
| Deathbit | `items_weapon_knife_throwing_knife` | 扩展 | Daggers |

#### 独特装备名 → 底材代码 反查表（表22）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Deathspade | `items_weapon_axe_deathspade` | 普通 | Axes |
| Defender of Justice | `items_armor_shield_the_ward` | 普通 | — |
| Defender of the Highlands | `items_weapon_polearm_poleaxe` | 扩展 | Polearms |
| Defense of Atlantis | `items_weapon_spear_spear` | 精英 | Spears |
| Deflective Spikes | `items_armor_armor_spiked_armor` | 精英 | — |
| Delirium | `items_weapon_sword_warlock_blade` | 精英 | Swords |
| Delthanes' Enchanted Bolts | `items_misc_quiver_bolts` | 普通 | — |
| Demon Bane | `items_weapon_scepter_war_scepter` | 普通 | Wands and scepters |
| Demon Limb | `items_weapon_club_stoutnail` | 精英 | Maces and hammers |
| Demon Machine | `items_weapon_bow_doomspittle` | 扩展 | Crossbows |

#### 独特装备名 → 底材代码 反查表（表23）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Demon Skin | `items_armor_armor_chain_mail` | 扩展 | — |
| Demon Slayer | `items_weapon_scepter_scepter` | 扩展 | Wands and scepters |
| Demon's Arch | `items_weapon_javelin_short_spear` | 精英 | Spears |
| Demonfever | `items_weapon_mace_mace` | 扩展 | Maces and hammers |
| Demonhorn's Edge | `items_armor_helmet_horned_helm` | 精英 | — |
| Demonic Voidstone | `items_misc_gem_demonic_voidstone` |  | — |
| Demonspeed | `items_armor_boot_leather_boots` | 扩展 | — |
| Demonspike Coat | `items_armor_armor_chain_mail` | 扩展 | — |
| Deviant Cell | `items_misc_charm_odd_charm` |  | — |
| Devilish Fear | `items_weapon_sword_claymore` | 普通 | Swords |

#### 独特装备名 → 底材代码 反查表（表24）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Dfuzzz's Fingerguard | `items_misc_ring_ama_ring` |  | — |
| Diablo's Crest | `items_armor_shield_heraldic_shield` | 普通 | — |
| Diablo's Horns | `items_armor_helmet_diablos_horns` | 精英 | — |
| Diamond Cuff | `items_weapon_h2h_claws` | 普通 | Claws |
| Diamondedge | `items_weapon_sword_lightsabre` | 精英 | Swords |
| Dimoak's Hew | `items_weapon_polearm_bardiche` | 普通 | Polearms |
| Disturbing Visions | `items_armor_helmet_bone_helm` | 扩展 | — |
| Djinn Slayer | `items_weapon_sword_blood_crescent` | 精英 | Swords |
| Dogma | `items_armor_shield_targe` | 普通 | — |
| Doom's Apprentice | `items_weapon_h2h_claws` | 扩展 | Claws |

#### 独特装备名 → 底材代码 反查表（表25）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Doombringer | `items_weapon_sword_blacktongue` | 精英 | Swords |
| Doomfletch's Prism | `mythical_doomfletchsprism` |  | — |
| Doomslinger | `items_weapon_bow_doomspittle` | 普通 | Crossbows |
| Doomspire | `items_weapon_staff_short_staff` | 扩展 | Staves |
| Double Bite | `items_weapon_axe_axe` | 扩展 | Axes |
| Dracul's Grasp | `items_armor_glove_heavy_gloves` | 精英 | — |
| Dracula's Wit | `items_armor_helmet_bone_helm` | 精英 | — |
| Dragon Eye | `items_misc_ring_dragon_eye` |  | — |
| Dragon Staff | `items_weapon_staff_short_staff` | 精英 | Staves |
| Dragon's Breach | `items_armor_shield_steelclash` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表26）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Dragon's Breath | `items_weapon_spear_spear` | 精英 | Spears |
| Dragonscale | `items_armor_shield_aerin_shield` | 精英 | — |
| Drannor's Claw | `items_weapon_orb_clasped_orb` | 普通 | Orbs |
| Dreadfang | `items_weapon_sword_dreadfang` | 精英 | Swords |
| Dreamflange | `items_weapon_mace_mace` | 扩展 | Maces and hammers |
| Drizzt's Mithril | `items_armor_armor_chain_mail` | 扩展 | — |
| Duriel's Claws of Festering Agony | `mythical_durielsclawsoffesteringagony` |  | — |
| Duriel's Shell | `items_armor_armor_breast_plate` | 扩展 | — |
| Duskdeep | `items_armor_helmet_duskdeep` | 普通 | — |
| Dwarf Star | `items_misc_ring_dwarf_star` |  | — |

#### 独特装备名 → 底材代码 反查表（表27）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Dwarven Spirits | `items_armor_helmet_helm` | 扩展 | — |
| Dweia's Revenge | `items_misc_amulet_assassin_amulet` |  | — |
| Eaglehorn | `items_weapon_bow_long_battle_bow` | 扩展 | Bows |
| Earth Shifter | `items_weapon_hammer_great_maul` | 精英 | Maces and hammers |
| Earthshaker | `items_weapon_hammer_war_hammer` | 扩展 | Maces and hammers |
| El'druin, Excalibur of the Light | `mythical_eldruinexcaliburofthelight` |  | — |
| Electrifying Vortex | `items_misc_gem_electrifying_vortex` |  | — |
| Elemental Jewel | `items_misc_ring_elemental_jewel` |  | — |
| Elven Blessing | `items_misc_ring_ama_ring` |  | — |
| Elzix's Treasure | `items_armor_shield_mosers_blessed_circle` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表28）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Ember of Creation | `mythical_emberofcreation` |  | — |
| Endlesshail | `items_weapon_bow_piercerib` | 扩展 | Bows |
| Enigma | `items_weapon_bow_short_bow` | 精英 | Bows |
| Ensnare | `items_weapon_h2h_claws` | 扩展 | Claws |
| Entropy Locket | `items_misc_amulet_amulet` |  | — |
| Eron's Bardiche | `items_weapon_polearm_bardiche` | 普通 | Polearms |
| Eschuta's Temper | `items_weapon_orb_sacred_globe` | 精英 | Orbs |
| Essence of Trang-Oul | `items_weapon_wand_gravenspine` | 精英 | Wands and scepters |
| Eternal Hourglass of the Timeless Sands | `mythical_eternalhourglassofthetimelesssands` |  | — |
| Eternal Reign | `items_weapon_polearm_poleaxe` | 精英 | Polearms |

#### 独特装备名 → 底材代码 反查表（表29）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Eternal Rest | `items_weapon_polearm_war_scythe` | 普通 | Polearms |
| Ethereal Edge | `items_weapon_axe_broad_axe` | 精英 | Axes |
| Excalibria | `items_weapon_h2h_claws` | 精英 | Claws |
| Excalibur | `items_weapon_sword_scimitar` | 扩展 | Swords |
| Executioner's Justice | `items_weapon_axe_giant_axe` | 精英 | Axes |
| Eye of the Beholder | `items_misc_amulet_amulet` |  | — |
| Eye of the Witch | `items_misc_amulet_amulet2` |  | — |
| Faith | `items_armor_shield_rondache` | 精英 | — |
| Falcon's Pride | `items_weapon_sword_giant_sword` | 普通 | Swords |
| Fallen Star | `items_misc_ring_ring` |  | — |

#### 独特装备名 → 底材代码 反查表（表30）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Famine | `items_weapon_knife_dagger` | 精英 | Daggers |
| Fang's Valor | `items_armor_pelt_wolf_head` | 普通 | — |
| Fangs of the King Cobra | `items_weapon_h2h_claws` | 扩展 | Claws |
| Fearful Bane | `items_armor_helmet_mask` | 普通 | — |
| Fearless Garb | `items_armor_armor_scale_mail` | 普通 | — |
| Felloak | `items_weapon_club_felloak` | 普通 | Maces and hammers |
| Fellstone | `items_misc_ring_warlock_ring` |  | — |
| Firebrander | `items_weapon_bow_hunters_bow` | 普通 | Bows |
| Fireheart's Hand | `items_armor_glove_iron_guards` | 普通 | — |
| Firelizard's Talons | `items_weapon_h2h_claws` | 精英 | Claws |

#### 独特装备名 → 底材代码 反查表（表31）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Firespitter | `items_weapon_bow_crossbow` | 普通 | Crossbows |
| Flamebellow | `items_weapon_sword_kinemils_awl` | 精英 | Swords |
| Flashpoint Armor | `items_armor_armor_plate_mail` | 普通 | — |
| Fleshchew | `items_weapon_axe_stormrider` | 扩展 | Axes |
| Fleshrender | `items_weapon_club_stoutnail` | 扩展 | Maces and hammers |
| Fleshripper | `items_weapon_knife_the_jade_tan_do` | 精英 | Daggers |
| Flickerheel | `items_armor_boot_leather_boots` | 扩展 | — |
| Fluffy Rabbit's Hare-y Javelin | `items_weapon_javelin_maiden_javelin` | 普通 | Spears |
| Flying Impaler | `items_weapon_javelin_throwing_spear` | 普通 | Spears |
| Focus of Unlife | `items_weapon_axe_axe` | 精英 | Axes |

#### 独特装备名 → 底材代码 反查表（表32）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Forget-Me-Not Petal | `items_misc_ring_sorceress_ring` |  | — |
| Forzan's Rage | `items_weapon_spear_brandistock` | 普通 | Spears |
| Free Lance | `items_weapon_javelin_glaive` | 普通 | Spears |
| Frost Shard | `items_weapon_sword_ginthers_rift` | 扩展 | Swords |
| Frostarc | `items_weapon_bow_short_bow` | 普通 | Bows |
| Frostburn | `items_armor_glove_gaunlets_h` | 普通 | — |
| Frostmourne | `mythical_frostmourne` |  | — |
| Frostwind | `items_weapon_sword_hellplague` | 精英 | Swords |
| Frozen Apocalypse | `items_misc_gem_frozen_apocalypse` |  | — |
| Frozen Soulbearer | `items_armor_armor_frozen_soulbearer` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表33）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Fuego | `items_weapon_bow_stag_bow` | 普通 | Bows |
| Futurebreeze | `items_weapon_javelin_javelin` | 扩展 | Spears |
| Gargoyle's Bite | `items_weapon_javelin_throwing_spear` | 精英 | Spears |
| Gecko's Leather | `items_armor_armor_leather_armor` | 普通 | — |
| Gerke's Sanctuary | `items_armor_shield_bverrit_keep` | 扩展 | — |
| Gheed's Fortune | `items_misc_charm_charm_large` |  | — |
| Gheed's Wager | `items_armor_belt_belt_m` | 精英 | — |
| Ghostflame | `items_weapon_knife_blade` | 精英 | Daggers |
| Ghoul's Touch | `items_weapon_h2h_katar` | 普通 | Claws |
| Ghoulhide | `items_armor_glove_bracers_m` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表34）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Giant Skull | `items_armor_helmet_bone_helm` | 精英 | — |
| Gift of the Sea | `items_weapon_spear_spear` | 扩展 | Spears |
| Gilded Spikes | `items_weapon_javelin_javelin` | 扩展 | Spears |
| Gimmershred | `items_weapon_axe_throwing_axe` | 精英 | Axes |
| Ginther's Rift | `items_weapon_sword_ginthers_rift` | 扩展 | Swords |
| Girdle of Giant Strength | `items_armor_belt_belt_m` | 精英 | — |
| Glacial Form | `items_weapon_sword_glacial_form` | 精英 | Swords |
| Gleamscythe | `items_weapon_sword_gleamscythe` | 普通 | Swords |
| Gloom's Trap | `items_armor_belt_belt_m` | 扩展 | — |
| Gloves of Firebrand | `items_armor_glove_bracers_m` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表35）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Gloves of Nor Tiraj | `items_armor_glove_gloves_l` | 扩展 | — |
| Gloves of the Dark Mage | `items_armor_glove_gloves_l` | 精英 | — |
| Glowblast | `items_weapon_axe_large_axe` | 普通 | Axes |
| Glowharness | `items_armor_belt_belt_m` | 普通 | — |
| Gnat Sting | `items_weapon_bow_short_bow` | 精英 | Bows |
| Goblin Toe | `items_armor_boot_light_plate_boots` | 普通 | — |
| Godspeed | `items_armor_shield_rondache` | 精英 | — |
| Gold Digger | `items_weapon_axe_mindrend` | 精英 | Axes |
| Goldark's Strap | `items_armor_belt_belt_m` | 普通 | — |
| Goldfinger | `items_weapon_bow_long_bow` | 精英 | Bows |

#### 独特装备名 → 底材代码 反查表（表36）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Goldskin | `items_armor_armor_goldskin` | 普通 | — |
| Goldstrike Arch | `items_weapon_bow_long_war_bow` | 扩展 | Bows |
| Goldwrap | `items_armor_belt_heavy_belt` | 普通 | — |
| Golem Shell | `items_armor_helmet_coif_of_glory` | 精英 | — |
| Gonnermouth's Blade | `items_weapon_sword_bastard_sword` | 普通 | Swords |
| Gore Rider | `items_armor_boot_plate_boots` | 扩展 | — |
| Gorefoot | `items_armor_boot_heavy_boots` | 普通 | — |
| Goreshovel | `items_weapon_axe_broad_axe` | 普通 | Axes |
| Gorgon Slayer | `items_armor_shield_gorgon_slayer` | 扩展 | — |
| Gotterdammerung | `items_armor_helmet_helm` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表37）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Gravenspine | `items_weapon_wand_gravenspine` | 普通 | Wands and scepters |
| Gravepalm | `items_armor_glove_heavy_gloves` | 扩展 | — |
| Greiz's Legion | `items_armor_glove_gloves_l` | 精英 | — |
| Greyform | `items_armor_armor_quilted_armor` | 普通 | — |
| Griffon's Eye | `items_armor_circlet_diadem` | 精英 | — |
| Grim Creaper | `items_misc_amulet_druid_amulet` |  | — |
| Grim's Burning Dead | `items_weapon_polearm_war_scythe` | 扩展 | Polearms |
| Grimbold's Flail | `items_weapon_mace_flail` | 普通 | Maces and hammers |
| Griswold's Edge | `items_weapon_sword_griswolds_edge` | 普通 | Swords |
| Griswold's Revenge | `items_weapon_axe_brainhew` | 扩展 | Axes |

#### 独特装备名 → 底材代码 反查表（表38）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Guardian Angel | `items_armor_shield_kite_shield` | 扩展 | — |
| Guardian Naga | `items_weapon_axe_war_axe` | 扩展 | Axes |
| Gull | `items_weapon_knife_dagger` | 普通 | Daggers |
| Gut Siphon | `items_weapon_bow_doomspittle` | 精英 | Crossbows |
| Hacker | `items_weapon_axe_axe` | 扩展 | Axes |
| Hadriel's Barricade | `items_armor_shield_rondache` | 扩展 | — |
| Hail of Bolts | `items_weapon_javelin_javelin` | 普通 | Spears |
| Halaberd's Reign | `items_armor_helmet_assault_helmet` | 精英 | — |
| Hammer of Bogardan | `items_weapon_hammer_war_hammer` | 精英 | Maces and hammers |
| Hand of Blessed Light | `items_weapon_scepter_war_scepter` | 扩展 | Wands and scepters |

#### 独特装备名 → 底材代码 反查表（表39）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Hand of Grog | `items_armor_glove_heavy_gloves` | 普通 | — |
| Hands of the Assassin | `items_armor_glove_gloves_l` | 扩展 | — |
| Harlequin Crest | `items_armor_helmet_cap_hat` | 精英 | — |
| Harness of the Gods | `items_armor_belt_girdle_h` | 普通 | — |
| Haste of Athulua | `items_armor_boot_leather_boots` | 扩展 | — |
| Hawkmail | `items_armor_armor_scale_mail` | 普通 | — |
| Head Hunter's Glory | `items_armor_shield_wall_of_the_eyeless` | 精英 | — |
| Head of the Cerberus | `items_armor_helmet_bone_helm` | 精英 | — |
| Headhunter | `mythical_headhunter` |  | — |
| Headstriker | `items_weapon_sword_broad_sword` | 扩展 | Swords |

#### 独特装备名 → 底材代码 反查表（表40）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Heart Carver | `items_weapon_knife_dirk` | 扩展 | Daggers |
| Heart of Jewels | `items_armor_helmet_heart_of_jewels` | 精英 | — |
| Heart of the Moon | `items_armor_boot_leather_boots` | 精英 | — |
| Heart of the Succubi | `items_weapon_orb_clasped_orb` | 精英 | Orbs |
| Heartrand's Gaunts | `items_armor_glove_gaunlets_h` | 普通 | — |
| Heartseeker | `items_weapon_bow_short_bow` | 扩展 | Bows |
| Heaven's Gate | `items_armor_shield_rondache` | 精英 | — |
| Heaven's Light | `items_weapon_scepter_scepter` | 精英 | Wands and scepters |
| Heavenly Garb | `items_armor_armor_light_plate` | 普通 | — |
| Hell's Torment | `items_weapon_orb_smoked_sphere` | 普通 | Orbs |

#### 独特装备名 → 底材代码 反查表（表41）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Hellcast | `items_weapon_bow_hellcast` | 普通 | Crossbows |
| Hellclap | `items_weapon_bow_hellclap` | 普通 | Bows |
| Hellfire Torch | `items_misc_torch_torch` |  | — |
| Hellforge's Finest | `items_armor_armor_chain_mail` | 精英 | — |
| Hellmouth | `items_armor_glove_gaunlets_h` | 扩展 | — |
| Hellplague | `items_weapon_sword_hellplague` | 普通 | Swords |
| Hellrack | `items_weapon_bow_hellcast` | 精英 | Crossbows |
| Hellrust | `items_armor_armor_chain_mail` | 精英 | — |
| Hellslayer | `items_weapon_axe_the_chieftan` | 精英 | Axes |
| Hellwarden's Will | `items_armor_helmet_helm` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表42）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Helm of the Dead King | `items_armor_helmet_great_helm` | 扩展 | — |
| Hephasto's Last Project | `items_weapon_axe_hand_axe` | 精英 | Axes |
| Herald of Zakarum | `items_armor_shield_aerin_shield` | 扩展 | — |
| Herculean Grip | `items_armor_glove_gloves_l` | 精英 | — |
| Hermes' Gift | `items_armor_boot_leather_boots` | 精英 | — |
| Hewson's Poleaxe | `items_weapon_polearm_poleaxe` | 普通 | Polearms |
| Hexfire | `items_weapon_sword_hexfire` | 扩展 | Swords |
| Hidden Knowledge | `items_armor_grimoires_tome` | 普通 | — |
| High-General's Pick | `items_weapon_axe_mindrend` | 普通 | Axes |
| Highlord's Wrath | `items_misc_amulet_highlords_wrath` |  | — |

#### 独特装备名 → 底材代码 反查表（表43）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Hijikata's Heart-blood | `items_armor_circlet_hachigane` | 普通 | — |
| Hinge of Sinnew | `items_armor_helmet_jawbone_cap` | 普通 | — |
| Holy Avenger | `items_weapon_sword_scimitar` | 精英 | Swords |
| Holy Deviant | `items_misc_amulet_pala_amulet` |  | — |
| Holy Icon | `items_weapon_scepter_scepter` | 普通 | Wands and scepters |
| Homunculus | `items_armor_voodoo_head_demon_head` | 扩展 | — |
| Hone Sundan | `items_weapon_spear_spetum` | 扩展 | Spears |
| Horizon's Tornado | `items_weapon_mace_flail` | 精英 | Maces and hammers |
| Horns of Allesthir | `items_armor_pelt_wolf_head` | 扩展 | — |
| Hotspur | `items_armor_boot_leather_boots` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表44）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Howltusk | `items_armor_helmet_great_helm` | 普通 | — |
| Humongous | `items_weapon_axe_giant_axe` | 普通 | Axes |
| Husoldal Evo | `items_weapon_polearm_halberd` | 扩展 | Polearms |
| Iceblink | `items_armor_armor_splint_mail` | 普通 | — |
| Icelander's Wear | `items_armor_boot_heavy_boots` | 普通 | — |
| Iceshard | `items_weapon_axe_war_axe` | 精英 | Axes |
| Icestorm Shard | `items_misc_gem_icestorm_shard` |  | — |
| Ichorsting | `items_weapon_bow_ichorsting` | 普通 | Crossbows |
| Icing Death | `items_weapon_sword_hexfire` | 精英 | Swords |
| Icon of Sin | `items_armor_shield_icon_of_sin` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表45）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Ideal Craft | `items_misc_gem_ideal_craft` |  | — |
| Illusionary Pain | `items_weapon_spear_spear` | 扩展 | Spears |
| Imperial Sash | `items_armor_belt_sash_l` | 普通 | — |
| Imperial War Guard | `items_armor_shield_rondache` | 扩展 | — |
| Imperius' Undying Wrath | `mythical_imperiusundyingwrath` |  | — |
| Inarius' Fall | `items_weapon_sword_long_sword` | 扩展 | Swords |
| Inarius' Rod of Infinite Thought | `mythical_inariusrodofinfinitethought` |  | — |
| Infernal Apocalypse | `items_misc_quiver_bolts` | 普通 | — |
| Infernal Gemstone | `items_misc_gem_infernal_gemstone` |  | — |
| Infernostride | `items_armor_boot_leather_boots` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表46）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Infidel's Rule | `items_weapon_polearm_halberd` | 普通 | Polearms |
| Infinite Thought | `items_weapon_sword_mana_blade` | 普通 | Swords |
| Inifuss Branch | `items_weapon_club_felloak` | 普通 | Maces and hammers |
| Instrument of Destruction | `items_weapon_polearm_poleaxe` | 扩展 | Polearms |
| Instrument of Purification | `items_weapon_scepter_scepter` | 精英 | Wands and scepters |
| Intoxicating Crystal | `items_misc_gem_intoxicating_crystal` |  | — |
| Iris of End Times | `items_weapon_quiver_iris_of_end_times` | 普通 | — |
| Iron Fist | `items_armor_glove_gloves_l` | 精英 | — |
| Iron Pelt | `items_armor_armor_ironpelt` | 扩展 | — |
| Iron Thimble | `items_misc_ring_iron_thimble` |  | — |

#### 独特装备名 → 底材代码 反查表（表47）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Ironlord's Plate | `items_armor_armor_ironlord_plate` | 普通 | — |
| Ironslice | `items_weapon_sword_gleamscythe` | 普通 | Swords |
| Ironstone | `items_weapon_hammer_war_hammer` | 普通 | Maces and hammers |
| Islestrike | `items_weapon_axe_double_axe` | 扩展 | Axes |
| Izeal's Vise | `items_armor_armor_goldskin` | 精英 | — |
| Jade Talon | `items_weapon_h2h_katar` | 精英 | Claws |
| Jade's Locket | `items_misc_amulet_sorceress_amulet` |  | — |
| Jalal's Mane | `items_armor_pelt_spirit_mask` | 扩展 | — |
| Jeldaria's Focus | `items_weapon_sword_long_sword` | 扩展 | Swords |
| Jindujun | `items_misc_gem_jindujun` |  | — |

#### 独特装备名 → 底材代码 反查表（表48）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Johan's Picket | `items_weapon_javelin_javelin` | 精英 | Spears |
| Jr Eyes | `items_weapon_knife_dagger` | 扩展 | Daggers |
| Judgement | `items_weapon_scepter_scepter` | 精英 | Wands and scepters |
| Jugalator | `items_weapon_knife_dagger` | 普通 | Daggers |
| Justicar Militiari | `items_weapon_hammer_the_gavel_of_pain` | 扩展 | Maces and hammers |
| Kaihlanna's Pride | `items_weapon_spear_spear` | 扩展 | Spears |
| Kaija's Gown | `items_armor_armor_kaijas_gown` | 精英 | — |
| Karaniis' Bow of Incandescence | `items_weapon_bow_short_bow` | 精英 | Bows |
| Karcheus' Ward | `items_armor_shield_mosers_blessed_circle` | 扩展 | — |
| Kashya's Issue | `items_weapon_bow_long_bow` | 普通 | Bows |

#### 独特装备名 → 底材代码 反查表（表49）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Keeper of the Tides | `items_weapon_polearm_poleaxe` | 精英 | Polearms |
| Kelpie Snare | `items_weapon_spear_razortine` | 扩展 | Spears |
| Kenji's Winged Arrows | `items_misc_quiver_arrows` | 普通 | — |
| Khelek's Crystal Band | `items_misc_ring_khelek_ring` |  | — |
| Khisanth | `items_misc_amulet_barb_amulet` |  | — |
| Killashandra Ree's Black Crystal | `items_misc_ring_sorceress_ring` |  | — |
| Killjoy's Attitude | `items_misc_ring_assassin_ring` |  | — |
| Kinemil's Awl | `items_weapon_sword_kinemils_awl` | 普通 | Swords |
| King's Blessing | `items_armor_shield_crown_shield` | 普通 | — |
| Kira's Guardian | `items_armor_circlet_tiara` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表50）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Knell Striker | `items_weapon_scepter_scepter` | 普通 | Wands and scepters |
| Knowledge | `items_armor_helmet_rockstopper` | 扩展 | — |
| Koth's Cudgel | `items_weapon_club_felloak` | 扩展 | Maces and hammers |
| Krok's Basher | `items_weapon_axe_the_gnasher` | 普通 | Axes |
| Krujoy's Mail | `items_armor_armor_splint_mail` | 普通 | — |
| Kuko Shakaku | `items_weapon_bow_kuko_shakaku` | 扩展 | Bows |
| LED | `items_weapon_javelin_pilum` | 普通 | Spears |
| Lacerator | `items_weapon_axe_balanced_axe` | 精英 | Axes |
| Lady Eboshi's Greed | `items_misc_gem_lady_eboshis_greed` |  | — |
| Lady Raven's Power | `items_armor_shield_pelta_lunata` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表51）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Laertes' Treasure | `items_armor_belt_belt_m` | 精英 | — |
| Lance Guard | `items_armor_shield_lance_guard` | 扩展 | — |
| Lance of Celestia | `items_weapon_spear_maiden_pike` | 普通 | Spears |
| Lance of Yaggai | `items_weapon_spear_spetum` | 普通 | Spears |
| Langer Briser | `items_weapon_bow_langer_briser` | 扩展 | Crossbows |
| Larias' Licentious Lament | `items_misc_gem_larias_licentious_lament` |  | — |
| Larzuk's Aim | `items_weapon_spear_spear` | 普通 | Spears |
| Larzuk's Innovation | `items_armor_helmet_great_helm` | 精英 | — |
| Lava Gout | `items_armor_glove_light_gauntlets` | 扩展 | — |
| Lawful Arm | `items_weapon_polearm_voulge` | 普通 | Polearms |

#### 独特装备名 → 底材代码 反查表（表52）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Leadcrow | `items_weapon_bow_leadcrow` | 普通 | Crossbows |
| Leader of the Light | `items_armor_shield_rondache` | 精英 | — |
| Leather of Luck | `items_armor_glove_gloves_l` | 普通 | — |
| Legolas' Quiver | `items_misc_quiver_arrows` | 普通 | — |
| Lenymo | `items_armor_belt_sash_l` | 普通 | — |
| Leoric's Plate | `items_armor_armor_chain_mail` | 精英 | — |
| Leoric's Rule | `items_armor_helmet_crown` | 普通 | — |
| Leviathan | `items_armor_armor_field_plate` | 精英 | — |
| Liberation | `items_weapon_scepter_scepter` | 扩展 | Wands and scepters |
| Lich King's Essence | `mythical_lichkingsessence` |  | — |

#### 独特装备名 → 底材代码 反查表（表53）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Lidless Wall | `items_armor_shield_lidless_wall` | 扩展 | — |
| Lifebane | `items_weapon_axe_axe` | 扩展 | Axes |
| Lifecleaver | `items_weapon_axe_the_minataur` | 扩展 | Axes |
| Lightbringer's Revenge | `items_armor_armor_full_plate_mail` | 普通 | — |
| Lightfoot | `items_weapon_spear_spear` | 精英 | Spears |
| Lightmaster's Walk | `items_armor_boot_plate_boots` | 普通 | — |
| Lightsabre | `items_weapon_sword_lightsabre` | 精英 | Swords |
| Lilith's Heart | `items_misc_ring_assassin_ring` |  | — |
| Lily Petal | `items_misc_ring_ama_ring` |  | — |
| Link's Mirror | `items_armor_shield_kite_shield` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表54）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Litany of Scorched Earth | `items_armor_grimoires_grimoire` | 精英 | — |
| Lockheart's Grip | `items_armor_glove_gloves_l` | 扩展 | — |
| Lord of Carnage | `items_weapon_axe_the_chieftan` | 普通 | Axes |
| Lothar's Cape | `items_armor_armor_victors_silk` | 精英 | — |
| Lothar's Will | `items_misc_charm_charm_large3` |  | — |
| Lovers' Pendant | `items_misc_amulet_amulet1` |  | — |
| Lucrecius' Power | `items_weapon_wand_gravenspine` | 普通 | Wands and scepters |
| Lunar Charm | `items_armor_helmet_lunar_charm` | 精英 | — |
| Lux Aeterna, Hope of Dawn | `mythical_luxaeternahopeofdawn` |  | — |
| Lycander's Aim | `items_weapon_bow_reflex_bow` | 扩展 | Bows |

#### 独特装备名 → 底材代码 反查表（表55）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Lycander's Flank | `items_weapon_spear_maiden_pike` | 扩展 | Spears |
| Madawc's Frenzy | `items_misc_ring_barb_ring` |  | — |
| Maelstrom | `items_weapon_wand_yew_wand` | 普通 | Wands and scepters |
| Magefist | `items_armor_glove_light_gauntlets` | 普通 | — |
| Magelord's Assistant | `items_weapon_staff_short_staff` | 精英 | Staves |
| Magewrath | `items_weapon_bow_hellclap` | 扩展 | Bows |
| Magica Strife | `items_weapon_orb_clasped_orb` | 扩展 | Orbs |
| Magma Spike | `items_weapon_sword_long_sword` | 扩展 | Swords |
| Magnium | `items_weapon_bow_hellcast` | 扩展 | Crossbows |
| Maija's Menace | `items_weapon_bow_long_bow` | 精英 | Bows |

#### 独特装备名 → 底材代码 反查表（表56）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Mail of the Shadows | `items_armor_armor_ring_mail` | 普通 | — |
| Mail of the Sun | `items_armor_armor_chain_mail` | 普通 | — |
| Malah's Aid | `items_weapon_spear_spear` | 扩展 | Spears |
| Manald Heal | `items_misc_ring_manald_heal` |  | — |
| Mang Song's Lesson | `items_weapon_staff_skullcollector` | 精英 | Staves |
| Manifer of Slugger | `items_weapon_h2h_brass_knuckle` | 普通 | Claws |
| Mara's Kaleidoscope | `items_misc_amulet_maras_kaleidoscope` |  | — |
| Marrowwalk | `items_armor_boot_chain_boots` | 精英 | — |
| Master of Puppets | `items_weapon_polearm_scythe` | 普通 | Polearms |
| Measured Wrath | `items_armor_grimoires_measured_wrath` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表57）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Meat Cleaver | `items_weapon_axe_the_chieftan` | 精英 | Axes |
| Medusa's Gaze | `items_armor_shield_bverrit_keep` | 精英 | — |
| Mephisto's Nightmare | `mythical_mephistosnightmare` |  | — |
| Mephisto's Will | `mythical_mephistoswill` |  | — |
| Mercenary's Brace | `items_armor_shield_stormguild` | 普通 | — |
| Messerschmidt's Reaver | `items_weapon_axe_brainhew` | 精英 | Axes |
| Metalgrid | `items_misc_amulet_amulet` |  | — |
| Miller's Hammer | `items_weapon_hammer_millers_hammer` | 精英 | Maces and hammers |
| Minotaur's Sidearm | `items_weapon_axe_hand_axe` | 扩展 | Axes |
| Mithril Shield | `items_armor_shield_the_ward` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表58）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Mithril Sword | `items_weapon_sword_long_sword` | 扩展 | Swords |
| Mitsurugi's Aide | `items_weapon_sword_long_sword` | 精英 | Swords |
| Mjolnir | `mythical_mjolnir` |  | — |
| Moby's Demise | `items_weapon_javelin_javelin` | 精英 | Spears |
| Mojabi's Face | `items_armor_helmet_mojabi_face` | 精英 | — |
| Monkey King's Bar | `mythical_monkeykingsbar` |  | — |
| Moonbeam | `items_weapon_bow_short_bow` | 精英 | Bows |
| Moonfall | `items_weapon_mace_bloodrise` | 扩展 | Maces and hammers |
| Mordenkainen's Dagger | `items_weapon_knife_dagger` | 精英 | Daggers |
| Morgoth's Unbound Madness | `items_misc_amulet_warlock_amulet` |  | — |

#### 独特装备名 → 底材代码 反查表（表59）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Morgue | `items_weapon_knife_dagger` | 扩展 | Daggers |
| Morquan's Aura | `items_weapon_staff_battle_staff` | 普通 | Staves |
| Moser's Blessed Circle | `items_armor_shield_mosers_blessed_circle` | 扩展 | — |
| Mountain's Skin | `items_armor_armor_chain_mail` | 扩展 | — |
| Muramasa Sword | `items_weapon_sword_katana` | 精英 | Swords |
| Murderous Axe | `items_weapon_axe_broad_axe` | 普通 | Axes |
| Mythical Highlord's Wrath | `mythical_mythicalhighlordswrath` |  | — |
| Nagelring | `items_misc_ring_nagelring` |  | — |
| Natalya's Bloodied Executioner | `mythical_natalyasbloodiedexecutioner` |  | — |
| Nature's Peace | `items_misc_ring_natures_peace` |  | — |

#### 独特装备名 → 底材代码 反查表（表60）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Necromancer's Essense | `items_armor_helmet_necromancers_essence` | 精英 | — |
| Necromonic Tool | `items_weapon_wand_yew_wand` | 普通 | Wands and scepters |
| Nexus Star | `items_misc_gem_nexus_star` |  | — |
| Nightscape | `items_armor_armor_chain_mail` | 精英 | — |
| Nightsmoke | `items_armor_belt_belt_m` | 普通 | — |
| Nightwing's Veil | `items_armor_helmet_great_helm` | 精英 | — |
| Nine Lives Stealer | `items_weapon_polearm_poleaxe` | 精英 | Polearms |
| Nokozan Relic | `items_misc_amulet_nokozan_relic` |  | — |
| Nord's Tenderizer | `items_weapon_club_felloak` | 精英 | Maces and hammers |
| Nosferatu's Coil | `items_armor_belt_light_belt` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表61）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Numenorean Iron | `items_weapon_sword_griswolds_edge` | 普通 | Swords |
| Obsidian Helm | `items_armor_helmet_coif_of_glory` | 普通 | — |
| Olympian's Javelin | `items_weapon_javelin_javelin` | 精英 | Spears |
| Olympus Hand | `items_weapon_javelin_javelin` | 扩展 | Spears |
| Ondal's Wisdom | `items_weapon_staff_lazarus_spire` | 精英 | Staves |
| Opalvein | `items_misc_ring_ring` |  | — |
| Orb of the Horadrim | `items_weapon_orb_clasped_orb` | 精英 | Orbs |
| Orb of the Red Dragon | `items_weapon_orb_dragon_stone` | 普通 | Orbs |
| Orcish Walkgarb | `items_armor_boot_chain_boots` | 普通 | — |
| Orion | `mythical_orion` |  | — |

#### 独特装备名 → 底材代码 反查表（表62）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Ormus' Robes | `items_armor_armor_quilted_armor` | 精英 | — |
| Orpheus' Pillar of Hope | `mythical_orpheuspillarofhope` |  | — |
| Oxhorn | `items_weapon_bow_long_bow` | 扩展 | Bows |
| Palashia's Defense | `items_armor_armor_palashia_defense` | 扩展 | — |
| Pandora's Quiver | `items_misc_quiver_bolts` | 普通 | — |
| Paper Cuts | `items_armor_grimoires_compendium` | 普通 | — |
| Partizan of Light | `items_weapon_polearm_poleaxe` | 扩展 | Polearms |
| Peasant Crown | `items_armor_helmet_cap_hat` | 扩展 | — |
| Pelta Lunata | `items_armor_shield_pelta_lunata` | 普通 | — |
| Phalzyr's Frenzy | `items_weapon_sword_short_sword` | 普通 | Swords |

#### 独特装备名 → 底材代码 反查表（表63）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Phase Visor | `items_armor_helmet_great_helm` | 扩展 | — |
| Phenom's Rule | `items_weapon_staff_gnarled_staff` | 普通 | Staves |
| Phoenix Tail | `items_armor_pelt_wolf_head` | 扩展 | — |
| Phrozen Heart | `items_armor_shield_phrozen_heart` | 普通 | — |
| Pierre Tombale Couant | `items_weapon_polearm_poleaxe` | 扩展 | Polearms |
| Piotyr's Plate | `items_armor_armor_chain_mail` | 扩展 | — |
| Pitspawn's Gaze | `items_armor_voodoo_head_gargoyle_head` | 普通 | — |
| Plague Bearer | `items_weapon_sword_plague_bearer` | 扩展 | Swords |
| Plague's Last Arrowhead | `items_misc_amulet_ama_amulet` |  | — |
| Plaguebearer | `items_weapon_sword_plague_bearer` | 普通 | Bows |

#### 独特装备名 → 底材代码 反查表（表64）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Plate of Spikes | `items_armor_armor_gothic_plate` | 普通 | — |
| Pluckeye | `items_weapon_bow_short_bow` | 普通 | Bows |
| Polar Boltcaster | `items_weapon_bow_hellcast` | 普通 | Crossbows |
| Polar Edge | `items_weapon_h2h_claws` | 精英 | Claws |
| Pompeii's Wrath | `items_weapon_axe_mindrend` | 扩展 | Axes |
| Poseidon's Trident | `items_weapon_spear_trident` | 普通 | Spears |
| Protection Circuit | `items_weapon_h2h_katar` | 精英 | Claws |
| Pus Spitter | `items_weapon_bow_pus_spiter` | 扩展 | Crossbows |
| Qoto's Bow of Fortuitous Battle | `items_weapon_bow_doomspittle` | 扩展 | Crossbows |
| Que-Hegan's Wisdom | `items_armor_armor_light_plate` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表65）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Quick Death | `items_weapon_knife_shuriken` | 普通 | Daggers |
| Quill Giant's Spine | `items_weapon_h2h_claws` | 扩展 | Claws |
| Quiver of Prince Ashitaka | `items_misc_quiver_arrows` | 普通 | — |
| Quiveraiden | `items_weapon_bow_long_battle_bow` | 普通 | Bows |
| Radament's Rotting Skull | `items_armor_shield_radaments_skull` | 普通 | — |
| Radament's Sphere | `items_armor_shield_the_ward` | 扩展 | — |
| Ragegarb | `items_armor_armor_hard_leather_armor` | 普通 | — |
| Raging Wolf | `items_armor_helmet_great_helm` | 普通 | — |
| Raiden's Staff | `items_weapon_spear_raiden_staff` | 精英 | Spears |
| Raimen's Belt of Fear | `items_armor_belt_light_belt` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表66）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Rain of Pain | `items_weapon_quiver_rain_of_pain` | 普通 | — |
| Rainbow Rocket | `items_weapon_javelin_javelin` | 精英 | Spears |
| Rainbow's Power | `items_weapon_sword_rainbow_power` | 普通 | Swords |
| Raja's Majesty | `items_weapon_h2h_claws` | 精英 | Claws |
| Raka's Folly | `items_weapon_axe_brainhew` | 普通 | Axes |
| Rakanishu's Staff | `items_weapon_club_club` | 扩展 | Maces and hammers |
| Rakescar | `items_weapon_axe_war_axe` | 普通 | Axes |
| Rapid Frenzy | `items_weapon_bow_light_crossbow` | 普通 | Crossbows |
| Rasputin's Chestplate | `items_armor_armor_breast_plate` | 普通 | — |
| Rathma's Blade | `items_weapon_knife_dagger` | 精英 | Daggers |

#### 独特装备名 → 底材代码 反查表（表67）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Rathma's Endlessly Bleeding Spine | `mythical_rathmasendlesslybleedingspine` |  | — |
| Rathma's Eternal Reign | `mythical_rathmaseternalreign` |  | — |
| Rathma's Eternal Skull | `mythical_rathmaseternalskull` |  | — |
| Rathma's Protector | `items_armor_armor_studded_leather` | 普通 | — |
| Rattlecage | `items_armor_armor_gothic_plate` | 普通 | — |
| Raven Claw | `items_weapon_bow_long_bow` | 普通 | Bows |
| Raven Frost | `items_misc_ring_raven_frost` |  | — |
| Raven's Cord | `items_weapon_bow_short_bow` | 扩展 | Bows |
| Raven's Shield | `items_armor_shield_steelclash` | 普通 | — |
| Ravenlord | `items_armor_helmet_ravenlord` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表68）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Ravenlore | `items_armor_pelt_falcon_mask` | 精英 | — |
| Razor Beak | `items_armor_pelt_falcon_mask` | 普通 | — |
| Razor's Edge | `items_weapon_axe_the_gnasher` | 精英 | Axes |
| Razorswitch | `items_weapon_staff_short_staff` | 扩展 | Staves |
| Razortail | `items_armor_belt_light_belt` | 扩展 | — |
| Razortine | `items_weapon_spear_razortine` | 普通 | Spears |
| Reaver of Darkness | `items_weapon_polearm_poleaxe` | 扩展 | Polearms |
| Red Death's Madness | `items_armor_helmet_bone_helm` | 扩展 | — |
| Red Rose Petal | `items_misc_ring_assassin_ring` |  | — |
| Redeemer of the Light | `items_weapon_scepter_great_scepter` | 普通 | Wands and scepters |

#### 独特装备名 → 底材代码 反查表（表69）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Redemption | `items_weapon_scepter_scepter` | 扩展 | Wands and scepters |
| Reins of Power | `items_weapon_sword_long_sword` | 精英 | Swords |
| Requier's Skill | `items_weapon_knife_dirk` | 普通 | Daggers |
| Revenant's Spear of the Vampyr | `items_weapon_javelin_javelin` | 扩展 | Spears |
| Ribcracker | `items_weapon_staff_long_staff` | 扩展 | Staves |
| Ric's Faith | `items_weapon_javelin_short_spear` | 普通 | Spears |
| Righteous Avenger | `items_weapon_scepter_scepter` | 扩展 | Wands and scepters |
| Ring of Vengeance | `items_misc_ring_ring_of_vengeance` |  | — |
| Riphook | `items_weapon_bow_hunters_bow` | 扩展 | Bows |
| Ripsaw | `items_weapon_sword_flamberge` | 普通 | Swords |

#### 独特装备名 → 底材代码 反查表（表70）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Rising Sun | `items_weapon_spear_spear` | 精英 | Spears |
| Rixot's Keen | `items_weapon_sword_short_sword` | 普通 | Swords |
| Roaring Thunder | `items_misc_amulet_roaring_thunder` |  | — |
| Robe of the Phoenix | `items_armor_armor_robe_of_the_phoenix` | 扩展 | — |
| Robe of the White Mage | `items_armor_armor_robe_white_mage` | 扩展 | — |
| Robes of Power | `items_armor_armor_chain_mail` | 精英 | — |
| Robin Hood's Precision | `items_weapon_bow_long_bow` | 扩展 | Bows |
| Rock of Aadeyen | `items_misc_ring_pala_ring` |  | — |
| Rockfleece | `items_armor_armor_field_plate` | 普通 | — |
| Rockstopper | `items_armor_helmet_rockstopper` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表71）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Rod of Zerae | `items_weapon_spear_maiden_spear` | 普通 | Spears |
| Rogerio's Lance | `items_weapon_spear_spetum` | 普通 | Spears |
| Rogue's Bow | `items_weapon_bow_piercerib` | 普通 | Bows |
| Rohmshun | `items_weapon_axe_the_gnasher` | 精英 | Axes |
| Romanary Pelt | `items_armor_shield_pelta_lunata` | 普通 | — |
| Rome's Victory | `items_weapon_sword_long_sword` | 精英 | Swords |
| Rotstring | `items_weapon_bow_short_bow` | 扩展 | Bows |
| Rotting Splinter | `items_weapon_spear_spear` | 精英 | Spears |
| Royal Circlet | `items_armor_helmet_helm` | 扩展 | — |
| Royal Grapple | `items_weapon_h2h_scissors_katar` | 普通 | Claws |

#### 独特装备名 → 底材代码 反查表（表72）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Rumour of Pain | `items_armor_belt_belt_m` | 扩展 | — |
| Rune Master | `items_weapon_axe_double_axe` | 精英 | Axes |
| Runefusion | `items_armor_glove_gloves_l` | 扩展 | — |
| Rusalka's Femur | `items_weapon_wand_wand` | 扩展 | Wands and scepters |
| Rusthandle | `items_weapon_scepter_grand_scepter` | 普通 | Wands and scepters |
| Sadistic Warlord | `items_weapon_axe_mindrend` | 扩展 | Axes |
| Salamander Stone | `items_misc_gem_salamander_stone` |  | — |
| Sandstorm Trek | `items_armor_boot_heavy_boots` | 精英 | — |
| Saracen's Chance | `items_misc_amulet_saracens_chance` |  | — |
| Savannah's Pride | `items_armor_helmet_great_helm` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表73）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Scarab Demon Carapace | `items_armor_armor_chain_mail` | 扩展 | — |
| Scepter of the Sorcerer-Kings | `items_weapon_scepter_scepter` | 精英 | Wands and scepters |
| Schaefer's Hammer | `items_weapon_hammer_war_hammer` | 扩展 | Maces and hammers |
| Scilla's Nimbleness | `items_weapon_bow_reflex_bow` | 普通 | Bows |
| Scope of the Hawk | `items_weapon_bow_crossbow` | 精英 | Crossbows |
| Scourge of the Twin Seas | `items_weapon_sword_blood_crescent` | 扩展 | Swords |
| Scratch of Persia | `items_weapon_h2h_claws` | 普通 | Claws |
| Scratch of the Elements | `items_weapon_h2h_claws` | 扩展 | Claws |
| Searing Rites | `items_armor_grimoires_codex` | 普通 | — |
| Secret of the Ooze | `items_weapon_wand_wand` | 精英 | Wands and scepters |

#### 独特装备名 → 底材代码 反查表（表74）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Septic Needle | `items_weapon_javelin_javelin` | 扩展 | Spears |
| Seraph's Hymn | `items_misc_amulet_seraphs_hymn` |  | — |
| Serpent Lord | `items_weapon_staff_long_staff` | 普通 | Staves |
| Servant's Leathers | `items_armor_helmet_helm` | 精英 | — |
| Sescheronya's Spark | `items_misc_gem_sescheronyas_spark` |  | — |
| Shadow Crow | `items_armor_pelt_hawk_helm` | 普通 | — |
| Shadow Dancer | `items_armor_boot_plate_boots` | 精英 | — |
| Shadow Killer | `items_weapon_h2h_shadowkiller` | 精英 | Claws |
| Shadow Slice | `items_weapon_h2h_hatchet_hands` | 普通 | Claws |
| Shadowfang | `items_weapon_sword_shadowfang` | 普通 | Swords |

#### 独特装备名 → 底材代码 反查表（表75）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Shaftstop | `items_armor_armor_chain_mail` | 扩展 | — |
| Shenk's Mask | `items_armor_helmet_bone_helm` | 精英 | — |
| Shiva's Touch | `items_armor_glove_gloves_l` | 扩展 | — |
| Shroud of Azalin | `items_armor_armor_victors_silk` | 扩展 | — |
| Sightless Archer | `items_armor_circlet_faceguard` | 扩展 | — |
| Silks of the Victor | `items_armor_armor_victors_silk` | 普通 | — |
| Silkweave | `items_armor_boot_chain_boots` | 扩展 | — |
| Silvasa's Dress | `items_armor_armor_chain_mail` | 精英 | — |
| Silver Rule | `items_weapon_hammer_silver_rule` | 普通 | Maces and hammers |
| Sirian's Infinite Knives | `items_weapon_knife_dagger` | 扩展 | Daggers |

#### 独特装备名 → 底材代码 反查表（表76）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Skewer of Krintiz | `items_weapon_sword_krintizs_skewer` | 普通 | Swords |
| Skin of the Flayed One | `items_armor_armor_hard_leather_armor` | 扩展 | — |
| Skin of the Vipermagi | `items_armor_armor_leather_armor` | 扩展 | — |
| Skull Collector | `items_weapon_staff_skullcollector` | 扩展 | Staves |
| Skull Splitter | `items_weapon_axe_mindrend` | 普通 | Axes |
| Skull of Horazon | `items_weapon_wand_blackhand_key` | 扩展 | Wands and scepters |
| Skullbear's Soul | `items_armor_shield_skullbear_soul` | 普通 | — |
| Skullder's Ire | `items_armor_armor_splint_mail` | 扩展 | — |
| Skystrike | `items_weapon_bow_short_bow` | 扩展 | Bows |
| Slave Warrior's Edge | `items_weapon_sword_long_sword` | 精英 | Swords |

#### 独特装备名 → 底材代码 反查表（表77）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Sleight of Hand | `items_weapon_h2h_claws` | 精英 | Claws |
| Sling | `items_misc_ring_ring` |  | — |
| Smaqdoun's Painful Pride | `items_misc_amulet_barb_amulet` |  | — |
| Smiiiff Stone | `items_misc_gem_smiiiff_stone` |  | — |
| Smiles of Fortune | `items_armor_belt_belt_m` | 扩展 | — |
| Snakecord | `items_armor_belt_light_belt` | 普通 | — |
| Snowclash | `items_armor_belt_heavy_belt` | 扩展 | — |
| Solistus' Masamune Edge | `items_weapon_sword_short_sword` | 扩展 | Swords |
| Something Wicked | `items_misc_charm_charm_medium3` |  | — |
| Song of the Damned | `items_weapon_wand_blackhand_key` | 精英 | Wands and scepters |

#### 独特装备名 → 底材代码 反查表（表78）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Soul Drainer | `items_armor_glove_bracers_m` | 精英 | — |
| Soul Harvest | `items_weapon_polearm_soul_harvest` | 普通 | Polearms |
| Soul Reaver | `items_weapon_polearm_poleaxe` | 精英 | Polearms |
| Soul Singer | `items_weapon_sword_hellplague` | 精英 | Swords |
| Soulfeast Tine | `items_weapon_spear_soulfeast_tine` | 扩展 | Spears |
| Soulflay | `items_weapon_sword_claymore` | 普通 | Swords |
| Soulforge | `items_weapon_sword_hexfire` | 扩展 | Swords |
| Soulsear | `items_weapon_h2h_claws` | 普通 | Claws |
| Sparhawk's Spirit | `items_armor_circlet_spirit_crown` | 普通 | — |
| Spark of Death | `items_armor_grimoires_grimoire` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表79）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Sparking Mail | `items_armor_armor_chain_mail` | 普通 | — |
| Sparkmonger | `items_weapon_h2h_claws` | 扩展 | Claws |
| Sparkraven | `items_weapon_bow_short_war_bow` | 普通 | Bows |
| Spartacus' Defense | `items_armor_belt_belt_m` | 精英 | — |
| Spatial Distortion | `items_weapon_orb_clasped_orb` | 精英 | Orbs |
| Spectral Shard | `items_weapon_knife_blade` | 普通 | Daggers |
| Spellcasters Aide | `items_misc_amulet_spellcasters_aide` |  | — |
| Spellsteel | `items_weapon_axe_broad_axe` | 扩展 | Axes |
| Spike Thorn | `items_armor_shield_swordback_hold` | 精英 | — |
| Spikes of Rajamir | `items_armor_shield_swordback_hold` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表80）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Spikes of the Rhyno | `items_armor_armor_chain_mail` | 普通 | — |
| Spikewall | `items_armor_shield_lance_guard` | 扩展 | — |
| Spineripper | `items_weapon_knife_dagger` | 扩展 | Daggers |
| Spire of Honor | `items_weapon_spear_pike` | 扩展 | Spears |
| Spire of Lazarus | `items_weapon_staff_lazarus_spire` | 普通 | Staves |
| Spirit Forge | `items_armor_armor_ring_mail` | 扩展 | — |
| Spirit Keeper | `items_armor_pelt_antlers` | 精英 | — |
| Spirit Ward | `items_armor_shield_the_ward` | 精英 | — |
| Spirit of Genghis Khan | `items_armor_helmet_helm` | 精英 | — |
| Spirit of Life | `items_armor_circlet_spirit_of_life` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表81）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Spirit of the Forest | `items_weapon_club_spirit_of_the_forest` | 精英 | Maces and hammers |
| Spirits of the Dead | `items_armor_boot_leather_boots` | 精英 | — |
| Splitskull Shield | `items_armor_helmet_bone_helm` | 精英 | — |
| Staff of the Horadrim | `items_weapon_staff_short_staff` | 扩展 | Staves |
| Stargate | `items_armor_shield_umbral_disk` | 普通 | — |
| Starshine | `items_weapon_mace_bloodrise` | 扩展 | Maces and hammers |
| Starwolf's Facade | `items_armor_pelt_spirit_mask` | 普通 | — |
| Stealskull | `items_armor_helmet_coif_of_glory` | 扩展 | — |
| Steel Carapace | `items_armor_armor_full_plate_mail` | 精英 | — |
| Steel Pillar | `items_weapon_spear_pike` | 精英 | Spears |

#### 独特装备名 → 底材代码 反查表（表82）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Steel Shade | `items_armor_helmet_coif_of_glory` | 精英 | — |
| Steel of Legends | `items_armor_armor_ancient_armor` | 普通 | — |
| Steelclash | `items_armor_shield_steelclash` | 普通 | — |
| Steeldriver | `items_weapon_hammer_great_maul` | 普通 | Maces and hammers |
| Steelgoad | `items_weapon_polearm_voulge` | 普通 | Polearms |
| Steelrend | `items_armor_glove_gaunlets_h` | 精英 | — |
| Stillness of the Heart | `items_armor_grimoires_grimoire` | 扩展 | — |
| Sting of the Scorpion King | `items_misc_quiver_arrows` | 普通 | — |
| Stone Brenner | `items_weapon_sword_long_sword` | 扩展 | Swords |
| Stone Crusher | `items_weapon_hammer_war_hammer` | 精英 | Maces and hammers |

#### 独特装备名 → 底材代码 反查表（表83）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Stoneraven | `items_weapon_spear_maiden_spear` | 精英 | Spears |
| Stonewall | `items_armor_shield_the_ward` | 精英 | — |
| Storm Seeker | `items_weapon_spear_spear` | 精英 | Spears |
| Storm's Charge | `items_weapon_sword_hellplague` | 普通 | Swords |
| Stormchaser | `items_armor_shield_stormchaser` | 扩展 | — |
| Stormeye | `items_weapon_scepter_war_scepter` | 普通 | Wands and scepters |
| Stormguild | `items_armor_shield_stormguild` | 普通 | — |
| Stormlash | `items_weapon_mace_flail` | 精英 | Maces and hammers |
| Stormrider | `items_weapon_axe_stormrider` | 扩展 | Axes |
| Stormshield | `items_armor_shield_steelclash` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表84）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Stormspike | `items_weapon_knife_stormspike` | 扩展 | Daggers |
| Stormspire | `items_weapon_polearm_war_scythe` | 精英 | Polearms |
| Stormstrike | `items_weapon_bow_pullspite` | 普通 | Bows |
| Stormwynd's Mania | `items_armor_shield_bverrit_keep` | 普通 | — |
| Stoutnail | `items_weapon_club_stoutnail` | 普通 | Maces and hammers |
| Strap of Cythys | `items_armor_belt_belt_m` | 扩展 | — |
| String of Ears | `items_armor_belt_sash_l` | 扩展 | — |
| Sub Sanity | `items_misc_amulet_assassin_amulet` |  | — |
| Suffocation of Indifference | `items_armor_glove_gloves_l` | 扩展 | — |
| Suicide Branch | `items_weapon_wand_wand` | 扩展 | Wands and scepters |

#### 独特装备名 → 底材代码 反查表（表85）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Sultan's Conqueror | `items_weapon_polearm_poleaxe` | 精英 | Polearms |
| Sunblade | `items_weapon_sword_scimitar` | 普通 | Swords |
| Sunset of the Eastern Sun | `items_weapon_knife_throwing_knife` | 扩展 | Daggers |
| Supercharged Rod | `items_weapon_spear_spear` | 普通 | Spears |
| Sureshrill Frost | `items_weapon_mace_mace` | 扩展 | Maces and hammers |
| Swordback Hold | `items_armor_shield_swordback_hold` | 普通 | — |
| Swordguard | `items_weapon_sword_the_patriarch` | 扩展 | Swords |
| Tabula Rasa | `items_armor_grimoires_grimoire` | 精英 | — |
| Tal Rasha's Final Whisper | `mythical_talrashasfinalwhisper` |  | — |
| Tal Rasha's Walking Stick | `items_weapon_staff_skullcollector` | 扩展 | Staves |

#### 独特装备名 → 底材代码 反查表（表86）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Talisman of Benzaiten | `items_misc_amulet_ama_amulet` |  | — |
| Talisman of Bishamonten | `items_misc_amulet_barb_amulet` |  | — |
| Talisman of Daikokuten | `items_misc_amulet_pala_amulet` |  | — |
| Talisman of Ebisu | `items_misc_amulet_necro_amulet` |  | — |
| Talisman of Fukurokuju | `items_misc_amulet_talisman_fukurokuju` |  | — |
| Talisman of Hotei | `items_misc_amulet_druid_amulet` |  | — |
| Talisman of Izanami | `items_misc_amulet_warlock_amulet` |  | — |
| Talisman of Kisshoten | `items_misc_amulet_assassin_amulet` |  | — |
| Tanaris' Judgement | `items_weapon_quiver_tanaris_judgement` | 普通 | — |
| Tarnhelm | `items_armor_helmet_skull_cap` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表87）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Tathamet's Awakening | `mythical_tathametsawakening` |  | — |
| Tattooed Palm | `items_weapon_h2h_katar` | 扩展 | Claws |
| Tavern's Blade | `items_weapon_sword_krintizs_skewer` | 普通 | Swords |
| Tearhaunch | `items_armor_boot_plate_boots` | 普通 | — |
| Tears of Pain | `items_weapon_spear_spear` | 扩展 | Spears |
| Templar Protector | `items_armor_armor_chain_mail` | 扩展 | — |
| Templar's Might | `items_armor_armor_victors_silk` | 精英 | — |
| Terminus Est | `items_weapon_sword_long_sword` | 扩展 | Swords |
| Tetonic Horns | `items_armor_pelt_wolf_head` | 精英 | — |
| The Ancients' Blessing | `items_armor_helmet_great_helm` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表88）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Annihilator | `items_weapon_axe_giant_axe` | 普通 | Axes |
| The Assassin's Stiletto | `items_weapon_knife_dagger` | 精英 | Daggers |
| The Atlantean | `items_weapon_sword_war_sword` | 扩展 | Swords |
| The Augmentor | `items_armor_helmet_avenger_guard` | 普通 | — |
| The Barbaric Totem | `items_weapon_sword_great_sword` | 普通 | Swords |
| The Barricade | `items_armor_shield_bverrit_keep` | 精英 | — |
| The Battlebranch | `items_weapon_polearm_poleaxe` | 普通 | Polearms |
| The Belt of Zeus | `items_armor_belt_belt_m` | 精英 | — |
| The Bishop | `items_armor_shield_aerin_shield` | 普通 | — |
| The Borgov's Skull | `items_armor_helmet_wormskull` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表89）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Butcher's Cleaver | `items_weapon_axe_deathspade` | 扩展 | Axes |
| The Cat's Eye | `items_misc_amulet_the_cats_eye` |  | — |
| The Centurion | `items_armor_armor_hard_leather_armor` | 普通 | — |
| The Chieftain | `items_weapon_axe_the_chieftan` | 普通 | Axes |
| The Cranium Basher | `items_weapon_hammer_great_maul` | 精英 | Maces and hammers |
| The Crimson Faceplate | `items_armor_helmet_great_helm` | 扩展 | — |
| The Cursed Donut | `items_misc_amulet_cursed_donut` |  | — |
| The Deflector | `items_armor_shield_pelta_lunata` | 扩展 | — |
| The Desert Wind | `items_weapon_sword_gleamscythe` | 扩展 | Swords |
| The Diamond Hairband | `items_armor_helmet_diamond_hairband` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表90）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Diggler | `items_weapon_knife_dirk` | 普通 | Daggers |
| The Dragon Chang | `items_weapon_spear_spear` | 普通 | Spears |
| The Dragoon Shaft | `items_weapon_spear_spear` | 扩展 | Spears |
| The Eagle Helm | `items_armor_helmet_eagle_helm` | 扩展 | — |
| The Executioner's Blade | `items_weapon_sword_gleamscythe` | 精英 | Swords |
| The Eye of Etlich | `items_misc_amulet_the_eye_of_etlich` |  | — |
| The Face of Horror | `items_armor_helmet_mask` | 普通 | — |
| The Face of the Sun | `items_armor_shield_stormchaser` | 扩展 | — |
| The Fetid Sprinkler | `items_weapon_scepter_grand_scepter` | 扩展 | Wands and scepters |
| The Fires of Sunlight | `items_weapon_sword_fires_of_sunlight` | 精英 | Swords |

#### 独特装备名 → 底材代码 反查表（表91）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Fradstik | `items_weapon_staff_long_staff` | 普通 | Staves |
| The Freedom of Imprisonment | `items_weapon_h2h_claws` | 精英 | Claws |
| The Gavel of Pain | `items_weapon_hammer_the_gavel_of_pain` | 扩展 | Maces and hammers |
| The General's Tan Do Li Ga | `items_weapon_mace_flail` | 普通 | Maces and hammers |
| The Gladiator's Bane | `items_armor_armor_studded_leather` | 精英 | — |
| The Gnasher | `items_weapon_axe_the_gnasher` | 普通 | Axes |
| The Golden Spike | `items_weapon_knife_kriss` | 普通 | Daggers |
| The Grand Sacrifice | `items_armor_grimoires_grimoire` | 精英 | — |
| The Grandfather | `items_weapon_sword_the_patriarch` | 精英 | Swords |
| The Green Lantern | `items_weapon_wand_iros_torch` | 普通 | Wands and scepters |

#### 独特装备名 → 底材代码 反查表（表92）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Grim Compass | `items_armor_helmet_bone_helm` | 扩展 | — |
| The Grim Reaper | `items_weapon_polearm_war_scythe` | 普通 | Polearms |
| The Grim Reaper's Harvester | `mythical_thegrimreapersharvester` |  | — |
| The Guardian | `items_weapon_bow_short_bow` | 精英 | Bows |
| The Guardian of Time | `items_armor_armor_chain_mail` | 精英 | — |
| The Hand of Broc | `items_armor_glove_gloves_l` | 普通 | — |
| The Hands of Atlas | `items_armor_glove_gloves_l` | 精英 | — |
| The Harp of Souls | `items_weapon_bow_short_bow` | 扩展 | Bows |
| The Heel of Blood | `items_armor_boot_leather_boots` | 精英 | — |
| The Horn of Balor | `items_weapon_knife_dagger` | 精英 | Daggers |

#### 独特装备名 → 底材代码 反查表（表93）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Horror | `items_weapon_club_stoutnail` | 普通 | Maces and hammers |
| The Hurricane | `items_weapon_knife_dagger` | 扩展 | Daggers |
| The Impaler | `items_weapon_spear_spear` | 扩展 | Spears |
| The Iron Jang Bong | `items_weapon_staff_war_staff` | 普通 | Staves |
| The Iron Maiden | `items_armor_armor_chain_mail` | 扩展 | — |
| The Jade Tan Do | `items_weapon_knife_the_jade_tan_do` | 普通 | Daggers |
| The Keening | `items_weapon_bow_short_bow` | 扩展 | Bows |
| The Last Rites | `items_weapon_knife_ceremonial_dagger` | 精英 | Daggers |
| The Lumberjack's Toy | `items_weapon_axe_throwing_axe` | 普通 | Axes |
| The Mad Celt's Shining Sparkly | `items_misc_ring_barb_ring` |  | — |

#### 独特装备名 → 底材代码 反查表（表94）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Mahim-Oak Curio | `items_misc_amulet_the_mahim_oak_curio` |  | — |
| The Meat Scraper | `items_weapon_polearm_bardiche` | 扩展 | Polearms |
| The Miner | `items_weapon_axe_balanced_axe` | 普通 | Axes |
| The Minotaur | `items_weapon_axe_the_minataur` | 扩展 | Axes |
| The Mistress' Leather Collar | `items_misc_amulet_leather_collar` |  | — |
| The Needler | `items_weapon_bow_crossbow` | 扩展 | Crossbows |
| The Oculus | `items_weapon_orb_dragon_stone` | 扩展 | Orbs |
| The One Ring | `items_misc_ring_the_one_ring` |  | — |
| The Opilus Apprentice | `items_weapon_javelin_javelin` | 精英 | Spears |
| The Patriarch | `items_weapon_sword_the_patriarch` | 普通 | Swords |

#### 独特装备名 → 底材代码 反查表（表95）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Penitent | `items_weapon_sword_warlock_blade` | 扩展 | Swords |
| The Perfect Cell | `items_misc_charm_charm_small3` |  | — |
| The Protector | `items_weapon_staff_short_staff` | 精英 | Staves |
| The Raging Bull | `items_armor_helmet_horned_helm` | 普通 | — |
| The Rainbow Cloak | `items_armor_armor_rainbow_cloak` | 普通 | — |
| The Reaper's Toll | `items_weapon_polearm_scythe` | 精英 | Polearms |
| The Redeemer | `items_weapon_scepter_scepter` | 精英 | Wands and scepters |
| The Rising Sun | `items_misc_amulet_the_rising_sun` | 普通 | Swords |
| The Salamander | `items_weapon_staff_battle_staff` | 普通 | Staves |
| The Scalper | `items_weapon_axe_throwing_axe` | 扩展 | Axes |

#### 独特装备名 → 底材代码 反查表（表96）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Secret of Mana | `items_weapon_knife_blade` | 扩展 | Swords |
| The Seduction of Pain | `items_armor_shield_swordback_hold` | 精英 | — |
| The Shield of Pain | `items_armor_shield_shield_of_pain` | 扩展 | — |
| The Skeleton Hunter | `items_weapon_axe_double_axe` | 普通 | Axes |
| The Soul Engine | `mythical_thesoulengine` |  | — |
| The Spirit Shroud | `items_armor_armor_quilted_armor` | 扩展 | — |
| The Staff of Aesculapius | `items_weapon_staff_short_staff` | 扩展 | Staves |
| The Staff of Erana | `items_weapon_staff_short_staff` | 扩展 | Staves |
| The Stone of Jordan | `items_misc_ring_stone_of_jordan` |  | — |
| The Surgeon | `items_weapon_knife_balanced_knife` | 普通 | Daggers |

#### 独特装备名 → 底材代码 反查表（表97）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Tannr Gorerod | `items_weapon_spear_pike` | 普通 | Spears |
| The Ties That Bind | `mythical_thetiesthatbind` |  | — |
| The Tipsy Donut | `items_misc_ring_pala_ring` |  | — |
| The Touch of Death | `items_weapon_polearm_scythe` | 普通 | Polearms |
| The Trainee's Shuriken | `items_weapon_knife_throwing_knife` | 普通 | Daggers |
| The Triune's Harbinger of Apocalypse | `mythical_thetriunesharbingerofapocalypse` |  | — |
| The Unknown Hero | `items_misc_charm_charm_large` |  | — |
| The Vampire | `items_weapon_sword_long_sword` | 扩展 | Swords |
| The Vile Husk | `items_weapon_sword_kinemils_awl` | 扩展 | Swords |
| The Wanderer's Guard | `items_armor_helmet_duskdeep` | 普通 | — |

#### 独特装备名 → 底材代码 反查表（表98）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| The Ward | `items_armor_shield_the_ward` | 普通 | — |
| The Will of Hatred | `items_weapon_polearm_poleaxe` | 扩展 | Polearms |
| Thor's Hammer | `items_weapon_hammer_mjolnir` | 精英 | Maces and hammers |
| Thorgrim's Saviour | `items_weapon_axe_axe` | 精英 | Axes |
| Threaded Spines | `items_weapon_h2h_claws` | 普通 | Claws |
| Throatslitter | `items_weapon_knife_dagger` | 扩展 | Daggers |
| Thunder Star | `items_weapon_mace_mace` | 精英 | Maces and hammers |
| Thundergod's Anger | `items_weapon_h2h_thundergods_anger` | 精英 | Claws |
| Thundergod's Vigor | `items_armor_belt_girdle_h` | 扩展 | — |
| Thunderstroke | `items_weapon_javelin_maiden_javelin` | 精英 | Spears |

#### 独特装备名 → 底材代码 反查表（表99）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Tiamat's Rebuke | `items_armor_shield_steelclash` | 扩展 | — |
| Timeloop | `items_armor_belt_belt_m` | 扩展 | — |
| Titan's Revenge | `items_weapon_javelin_maiden_javelin` | 扩展 | Spears |
| Titan's Wake | `items_weapon_bow_short_bow` | 扩展 | Bows |
| Todesfaelle Flamme | `items_weapon_sword_todesfaelle_flamme` | 扩展 | Swords |
| Tomb Reaver | `items_weapon_polearm_poleaxe` | 精英 | Polearms |
| Tome of Nightmares | `items_armor_grimoires_grimoire` | 普通 | — |
| Toothrow | `items_armor_armor_field_plate` | 扩展 | — |
| Torch of Iro | `items_weapon_wand_iros_torch` | 普通 | Wands and scepters |
| Tortured Souls | `items_armor_shield_tortured_souls` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表100）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Trang'Oul's Claw | `items_weapon_knife_dagger` | 扩展 | Daggers |
| Treads of Cthon | `items_armor_boot_chain_boots` | 普通 | — |
| Treefeller | `items_weapon_axe_deathspade` | 普通 | Axes |
| Tribesman's Focus | `items_weapon_sword_war_sword` | 普通 | Swords |
| Triune's Last Resort | `items_armor_grimoires_grimoire` | 扩展 | — |
| Tsukuyomi's Dying Light | `mythical_tsukuyomisdyinglight` |  | — |
| Twinkle | `items_weapon_sword_blood_crescent` | 精英 | Swords |
| Twitchthroe | `items_armor_armor_studded_leather` | 普通 | — |
| Tyrael's Might | `items_armor_armor_victors_silk` | 精英 | — |
| Umbar's Blade | `items_weapon_sword_short_sword` | 普通 | Swords |

#### 独特装备名 → 底材代码 反查表（表101）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Umbral Disk | `items_armor_shield_umbral_disk` | 普通 | — |
| Ume's Lament | `items_weapon_wand_grim_wand` | 普通 | Wands and scepters |
| Undead Crown | `items_armor_helmet_crown` | 普通 | — |
| Undead's Blight | `items_weapon_bow_short_bow` | 精英 | Bows |
| Unholy Dartgun | `items_weapon_bow_doomspittle` | 普通 | Crossbows |
| Unicorn's Horn | `items_weapon_knife_dagger` | 精英 | Daggers |
| Uthuala's Crest | `items_weapon_spear_pike` | 普通 | Spears |
| Valhalla's Pendant | `items_misc_amulet_ama_amulet` |  | — |
| Valkyrie Wing | `items_armor_helmet_great_helm` | 扩展 | — |
| Vampire Gaze | `items_armor_helmet_wormskull` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表102）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Veil of Steel | `items_armor_helmet_great_helm` | 扩展 | — |
| Venom Grip | `items_armor_glove_gloves_l` | 扩展 | — |
| Venom Ward | `items_armor_armor_breast_plate` | 普通 | — |
| Verdungo's Hearty Cord | `items_armor_belt_belt_m` | 精英 | — |
| Vessel of Souls | `mythical_vesselofsouls` |  | — |
| Vindalay's Sole | `items_armor_boot_light_plate_boots` | 普通 | — |
| Violet Petal | `items_misc_ring_barb_ring` |  | — |
| Viperfork | `items_weapon_spear_brandistock` | 精英 | Spears |
| Visceratuant | `items_armor_shield_pelta_lunata` | 扩展 | — |
| Visor of the Tropics | `items_armor_helmet_visor_of_the_tropics` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表103）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Viz-Jaq'taar's Invention | `items_weapon_h2h_claws` | 精英 | Claws |
| Vizjereis' Knowledge | `items_weapon_staff_skullcollector` | 精英 | Staves |
| Vlad Tepe's Sustenance | `items_misc_charm_charm_small` |  | — |
| Voice of the Abyss | `items_armor_grimoires_grimoire` | 扩展 | — |
| Void Crescent of a Thousand Cuts | `mythical_voidcrescentofathousandcuts` |  | — |
| Voidforge | `mythical_voidforge` |  | — |
| Voidrend | `items_armor_grimoires_grimoire` | 精英 | — |
| Vorador's Essence | `items_misc_ring_necro_ring` |  | — |
| Vulcan's Piledriver | `items_weapon_hammer_vulcan_piledriver` | 扩展 | Maces and hammers |
| Vulcanguard | `items_armor_armor_chain_mail` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表104）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Wall of the Ancient Oak | `items_armor_shield_ancient_oak` | 扩展 | — |
| Wall of the Crusader | `items_armor_shield_rondache` | 扩展 | — |
| Wall of the Eyeless | `items_armor_shield_wall_of_the_eyeless` | 普通 | — |
| Wand of Rathma | `items_weapon_wand_gravenspine` | 扩展 | Wands and scepters |
| Wand of Spirits | `items_weapon_wand_blackhand_key` | 普通 | Wands and scepters |
| Wanderer's Omen | `items_misc_ring_warlock_ring` |  | — |
| War Traveler | `items_armor_boot_light_plate_boots` | 扩展 | — |
| Warlord's Trust | `items_weapon_axe_large_axe` | 扩展 | Axes |
| Warpfist | `items_weapon_h2h_claws` | 扩展 | Claws |
| Warpspear | `items_weapon_staff_battle_staff` | 扩展 | Staves |

#### 独特装备名 → 底材代码 反查表（表105）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Warriors Coif | `items_armor_helmet_skull_cap` | 普通 | — |
| Warshrike | `items_weapon_knife_warshrike` | 精英 | Daggers |
| Waterwalk | `items_armor_boot_heavy_boots` | 扩展 | — |
| White Rose Petal | `items_misc_ring_pala_ring` |  | — |
| Wicked Axe | `items_weapon_axe_axe` | 精英 | Axes |
| Widowmaker | `items_weapon_bow_hellclap` | 精英 | Bows |
| Wild Airs of the Elements | `items_weapon_bow_short_bow` | 精英 | Bows |
| Wilting Petal | `items_misc_ring_warlock_ring` |  | — |
| Windforce | `items_weapon_bow_long_war_bow` | 精英 | Bows |
| Windhammer | `items_weapon_hammer_maul` | 精英 | Maces and hammers |

#### 独特装备名 → 底材代码 反查表（表106）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Winged Embrace | `items_armor_helmet_bone_helm` | 精英 | — |
| Wings of the Fallen Phoenix | `items_weapon_axe_wings_fallen_phoenix` | 精英 | Axes |
| Wirt's Skull | `items_armor_voodoo_head_preserved_head` | 普通 | — |
| Wisdom's Wrap | `items_armor_armor_mage_robe` | 扩展 | — |
| Wisp Projector | `items_misc_ring_wisp` |  | — |
| Witchwild String | `items_weapon_bow_whichwild_string` | 扩展 | Bows |
| Witherstring | `items_weapon_bow_hunters_bow` | 普通 | Bows |
| Wizardspike | `items_weapon_knife_wizardspike` | 扩展 | Daggers |
| Wizendraw | `items_weapon_bow_long_battle_bow` | 普通 | Bows |
| Woestave | `items_weapon_polearm_halberd` | 普通 | Polearms |

#### 独特装备名 → 底材代码 反查表（表107）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Wolf Claw | `items_weapon_axe_axe` | 扩展 | Axes |
| Wolfhowl | `items_armor_helmet_fanged_helm` | 精英 | — |
| Woodfist's Arm | `items_weapon_club_club` | 普通 | Maces and hammers |
| Word of Malediction | `items_armor_grimoires_grimoire` | 扩展 | — |
| Wormskull | `items_armor_helmet_wormskull` | 普通 | — |
| Wraith Flight | `items_weapon_javelin_glaive` | 精英 | Spears |
| Wraithstep | `items_armor_boot_leather_boots` | 精英 | — |
| Wrath of Asmodeus | `items_weapon_orb_clasped_orb` | 精英 | Orbs |
| Wren's Reinforced Tech Boots | `items_armor_boot_crystal_boots` | 扩展 | — |
| Wyrm's Wrap | `items_armor_helmet_great_helm` | 精英 | — |

#### 独特装备名 → 底材代码 反查表（表108）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Xiao Ji Ji | `items_weapon_orb_eagle_orb` | 普通 | Orbs |
| Yaerius' Celestial Beacon | `mythical_yaeriuscelestialbeacon` |  | — |
| Yagul's Bloody Rage | `items_misc_amulet_druid_amulet` |  | — |
| Yagul's Wrath | `items_misc_ring_druid_ring` |  | — |
| Yegg's Firedagger | `items_weapon_knife_dagger` | 普通 | Daggers |
| Yello Jello | `items_misc_charm_charm_medium3` |  | — |
| Yoyo's Sanity | `items_weapon_staff_war_staff` | 普通 | Staves |
| Zakarum Blade | `items_weapon_sword_griswolds_edge` | 扩展 | Swords |
| Zakarum's Hand | `items_weapon_scepter_scepter` | 扩展 | Wands and scepters |
| Zan-Esus' Commitment | `items_armor_circlet_coronet` | 扩展 | — |

#### 独特装备名 → 底材代码 反查表（表109）

| 独特装备（英文） | 图片 | 阶级 | 分类 |
|---|---|---|---|
| Zann Esu's Raiment | `items_weapon_staff_short_staff` | 普通 | Staves |
| Zerae's Gift | `items_weapon_bow_short_bow` | 扩展 | Bows |
| Zerae's Point | `items_weapon_spear_spear` | 扩展 | Spears |
| Zeus' Bolts | `items_weapon_javelin_javelin` | 精英 | Spears |
| Zhoul's Slippers | `items_armor_boot_leather_boots` | 普通 | — |
| Zodiac Band | `items_misc_ring_zodiac_band` |  | — |
| Zuez' Padding | `items_armor_armor_zuez_padding` | 普通 | — |

## 附录：两表图片冲突清单（574 条）

下表列出 `web-base-art.txt` 与 `web-unique-art.txt` 对同一代码给出的不同图片。
正文采用**左列**（base 表，精确模型）。

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `02h` | Judgement Blade | `weapon_sword_two_handed_sword` | `weapon_sword_long_sword` |
| `0b0` | Dark Sword | `weapon_sword_bastard_sword` | `weapon_sword_long_sword` |
| `0b6` | Balanced Hatchet | `weapon_axe_balanced_axe` | `weapon_axe_hand_axe` |
| `0b7` | Urgrosh | `weapon_polearm_bardiche` | `weapon_polearm_poleaxe` |
| `0ba` | Heavy Axe | `weapon_axe_broad_axe` | `weapon_axe_axe` |
| `0be` | Celestial Blade | `weapon_sword_paladin_sword` | `weapon_sword_scimitar` |
| `0bk` | Balanced Dagger | `weapon_knife_balanced_knife` | `weapon_knife_dagger` |
| `0bl` | Ancient Spike | `weapon_knife_blade` | `weapon_knife_dagger` |
| `0br` | Dragon Spear | `weapon_spear_brandistock` | `weapon_spear_spear` |
| `0bs` | Viking Sword | `weapon_sword_broad_sword` | `weapon_sword_long_sword` |

#### 附录：两表图片冲突清单（574 条）（表2）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `0bt` | Split Axe | `weapon_axe_battle_axe` | `weapon_axe_axe` |
| `0bw` | Callous Wand | `weapon_wand_bone_wand` | `weapon_wand_wand` |
| `0cm` | Titan's Dagger | `weapon_sword_claymore` | `weapon_sword_long_sword` |
| `0cr` | Jeweled Edge | `weapon_sword_crystal_sword` | `weapon_sword_long_sword` |
| `0di` | Mithral Knife | `weapon_knife_dirk` | `weapon_knife_dagger` |
| `0fb` | Hellfire Sword | `weapon_sword_flamberge` | `weapon_sword_long_sword` |
| `0fc` | Okrist | `weapon_sword_falchion` | `weapon_sword_long_sword` |
| `0fl` | Dire Flail | `weapon_mace_flail` | `weapon_mace_mace` |
| `0ga` | Guillotine Axe | `weapon_axe_great_axe` | `weapon_axe_axe` |
| `0gd` | Death Blade | `weapon_sword_great_sword` | `weapon_sword_long_sword` |

#### 附录：两表图片冲突清单（574 条）（表3）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `0gi` | Slayer Axe | `weapon_axe_giant_axe` | `weapon_axe_axe` |
| `0gl` | Ahab Spear | `weapon_javelin_glaive` | `weapon_javelin_javelin` |
| `0gm` | Titan's Maul | `weapon_hammer_great_maul` | `weapon_hammer_war_hammer` |
| `0gp` | Seraphic Scepter | `weapon_scepter_great_scepter` | `weapon_scepter_scepter` |
| `0gs` | Lithe Blade | `weapon_sword_giant_sword` | `weapon_sword_long_sword` |
| `0gw` | Demonic Wand | `weapon_wand_grim_wand` | `weapon_wand_wand` |
| `0h0` | Guardian | `weapon_polearm_halberd` | `weapon_polearm_poleaxe` |
| `0ha` | Barbarian Tomahawk | `weapon_axe_hand_axe` | `weapon_axe_axe` |
| `0kl` | Raging Knuckle | `weapon_h2h_brass_knuckle` | `weapon_h2h_katar` |
| `0kr` | Fang Knife | `weapon_knife_kriss` | `weapon_knife_dagger` |

#### 附录：两表图片冲突清单（574 条）（表4）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `0la` | Brawn Axe | `weapon_axe_large_axe` | `weapon_axe_axe` |
| `0m0` | Ancient Maul | `weapon_hammer_maul` | `weapon_hammer_war_hammer` |
| `0mn` | Magic Blade | `weapon_sword_mana_blade` | `weapon_knife_blade` |
| `0mp` | Razor Axe | `weapon_axe_military_pick` | `weapon_axe_axe` |
| `0mt` | Serrated Star | `weapon_mace_morning_star` | `weapon_mace_mace` |
| `0ns` | Soul Scythe | `weapon_polearm_necroscythe2` | `weapon_polearm_scythe` |
| `0p0` | Impaler | `weapon_spear_pike` | `weapon_spear_spear` |
| `0pb` | Elven Bow | `weapon_bow_pullspite` | `weapon_bow_long_bow` |
| `0pi` | Dire Pilum | `weapon_javelin_pilum` | `weapon_javelin_javelin` |
| `0qs` | Holy Scepter | `weapon_scepter_grand_scepter` | `weapon_scepter_scepter` |

#### 附录：两表图片冲突清单（574 条）（表5）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `0rm` | Wrecking Arm | `weapon_h2h_arm` | `weapon_h2h_katar` |
| `0s8` | Shadow Scythe | `weapon_polearm_scythe` | `weapon_polearm_poleaxe` |
| `0s9` | Lissom Spear | `weapon_javelin_short_spear` | `weapon_javelin_javelin` |
| `0sb` | Rapier | `weapon_sword_saber` | `weapon_sword_long_sword` |
| `0sh` | Shillelagh | `weapon_club_druid_club` | `weapon_club_club` |
| `0sm` | Desert Sword | `weapon_sword_scimitar` | `weapon_sword_long_sword` |
| `0sp` | Thorned Club | `weapon_club_spiked_club` | `weapon_club_club` |
| `0ss` | Gladiator Blade | `weapon_sword_short_sword` | `weapon_sword_long_sword` |
| `0st` | Ranseur | `weapon_spear_spetum` | `weapon_spear_spear` |
| `0sy` | Soul Destroyer | `weapon_polearm_necroscythe2` | `weapon_polearm_scythe` |

#### 附录：两表图片冲突清单（574 条）（表6）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `0ta` | Throwing Hatchet | `weapon_axe_throwing_axe` | `weapon_axe_hand_axe` |
| `0tk` | Throwing Dagger | `weapon_knife_throwing_knife` | `weapon_knife_dagger` |
| `0tr` | Grapnel | `weapon_spear_trident` | `weapon_spear_spear` |
| `0ts` | Whale Hunter | `weapon_javelin_throwing_spear` | `weapon_javelin_javelin` |
| `0vo` | Pole Gauche | `weapon_polearm_voulge` | `weapon_polearm_poleaxe` |
| `0wa` | Viking Axe | `weapon_axe_war_axe` | `weapon_axe_axe` |
| `0wc` | Death Reaper | `weapon_polearm_war_scythe` | `weapon_polearm_poleaxe` |
| `0wd` | Trojan Sword | `weapon_sword_war_sword` | `weapon_sword_long_sword` |
| `0ws` | Blessed Scepter | `weapon_scepter_war_scepter` | `weapon_scepter_scepter` |
| `0xb` | Mountain Clan Spear | `weapon_axe_barbarian_taxe` | `weapon_spear_spear` |

#### 附录：两表图片冲突清单（574 条）（表7）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `0yw` | Sepulcher Wand | `weapon_wand_yew_wand` | `weapon_wand_wand` |
| `1bs` | Mage Staff | `weapon_staff_battle_staff` | `weapon_staff_short_staff` |
| `1cb` | Dark Bow | `weapon_bow_composite_bow` | `weapon_bow_short_bow` |
| `1cs` | Petrified Staff | `weapon_staff_gnarled_staff` | `weapon_staff_short_staff` |
| `1hb` | Sharp Bow | `weapon_bow_hunters_bow` | `weapon_bow_short_bow` |
| `1hx` | Odysseus Crossbow | `weapon_bow_heavy_crossbow` | `weapon_bow_crossbow` |
| `1l8` | Marksman Bow | `weapon_bow_long_battle_bow` | `weapon_bow_short_bow` |
| `1lb` | Shade Bow | `weapon_bow_long_bow` | `weapon_bow_short_bow` |
| `1ls` | Mystic Staff | `weapon_staff_long_staff` | `weapon_staff_short_staff` |
| `1lw` | Ancient Bow | `weapon_bow_long_war_bow` | `weapon_bow_short_bow` |

#### 附录：两表图片冲突清单（574 条）（表8）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `1lx` | Choice Crossbow | `weapon_bow_light_crossbow` | `weapon_bow_crossbow` |
| `1rx` | Assassin Crossbow | `weapon_bow_repeating_crossbow` | `weapon_bow_crossbow` |
| `1s8` | Rogue Bow | `weapon_bow_short_battle_bow` | `weapon_bow_short_bow` |
| `1sw` | Arcane Bow | `weapon_bow_short_war_bow` | `weapon_bow_short_bow` |
| `1ws` | Arcane Staff | `weapon_staff_war_staff` | `weapon_staff_short_staff` |
| `4ap` | War Hat | `armor_helmet_cap_hat` | `armor_helmet_helm` |
| `4ar` | Ornate Armor | `armor_armor_ancient_armor` | `armor_armor_chain_mail` |
| `4cl` | Tigulated Mail | `armor_armor_scale_mail` | `armor_armor_chain_mail` |
| `4ea` | Serpentskin Armor | `armor_armor_leather_armor` | `armor_armor_chain_mail` |
| `4h9` | Grim Helm | `armor_helmet_bone_helm` | `armor_helmet_helm` |

#### 附录：两表图片冲突清单（574 条）（表9）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `4hb` | War Boots | `armor_boot_plate_boots` | `armor_boot_leather_boots` |
| `4hg` | War Gauntlets | `armor_glove_gaunlets_h` | `armor_glove_gloves_l` |
| `4hl` | Basinet | `armor_helmet_full_helm` | `armor_helmet_helm` |
| `4hm` | Winged Helm | `armor_helmet_great_helm` | `armor_helmet_helm` |
| `4kp` | Sallet | `armor_helmet_skull_cap` | `armor_helmet_helm` |
| `4la` | Demonhide Armor | `armor_armor_hard_leather_armor` | `armor_armor_chain_mail` |
| `4ld` | Sharktooth Armor | `armor_armor_field_plate` | `armor_armor_chain_mail` |
| `4lt` | Templar Coat | `armor_armor_plate_mail` | `armor_armor_chain_mail` |
| `4mb` | Mesh Boots | `armor_boot_chain_boots` | `armor_boot_leather_boots` |
| `4mg` | Heavy Bracers | `armor_glove_bracers_m` | `armor_glove_gloves_l` |

#### 附录：两表图片冲突清单（574 条）（表10）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `4ml` | Round Shield | `armor_shield_small_shield` | `armor_shield_kite_shield` |
| `4ng` | Linked Mail | `armor_armor_ring_mail` | `armor_armor_chain_mail` |
| `4ow` | Pavise | `armor_shield_tower_shield` | `armor_shield_kite_shield` |
| `4pk` | Barbed Shield | `armor_shield_spiked_shield` | `armor_shield_kite_shield` |
| `4pl` | Russet Armor | `armor_armor_splint_mail` | `armor_armor_chain_mail` |
| `4rg` | Scutum | `armor_shield_large_shield` | `armor_shield_kite_shield` |
| `4rn` | Grand Crown | `armor_helmet_crown` | `armor_helmet_helm` |
| `4rs` | Cuirass | `armor_armor_breast_plate` | `armor_armor_chain_mail` |
| `4sh` | Grim Shield | `armor_shield_bone_shield` | `armor_shield_kite_shield` |
| `4sk` | Death Mask | `armor_helmet_mask` | `armor_helmet_helm` |

#### 附录：两表图片冲突清单（574 条）（表11）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `4tb` | Battle Boots | `armor_boot_light_plate_boots` | `armor_boot_leather_boots` |
| `4tg` | Battle Gauntlets | `armor_glove_light_gauntlets` | `armor_glove_gloves_l` |
| `4th` | Embossed Plate | `armor_armor_gothic_plate` | `armor_armor_chain_mail` |
| `4tp` | Mage Plate | `armor_armor_light_plate` | `armor_armor_chain_mail` |
| `4ts` | Ancient Shield | `armor_shield_gothic_shield` | `armor_shield_kite_shield` |
| `4tu` | Trellised Armor | `armor_armor_studded_leather` | `armor_armor_chain_mail` |
| `4uc` | Defender | `armor_shield_buckler` | `armor_shield_kite_shield` |
| `4ui` | Ghost Armor | `armor_armor_quilted_armor` | `armor_armor_chain_mail` |
| `4ul` | Chaos Armor | `armor_armor_full_plate_mail` | `armor_armor_chain_mail` |
| `4vb` | Sharkskin Boots | `armor_boot_heavy_boots` | `armor_boot_leather_boots` |

#### 附录：两表图片冲突清单（574 条）（表12）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `4vg` | Sharkskin Gloves | `armor_glove_heavy_gloves` | `armor_glove_gloves_l` |
| `5hb` | War Belt | `armor_belt_girdle_h` | `armor_belt_belt_m` |
| `5lb` | Demonhide Sash | `armor_belt_sash_l` | `armor_belt_belt_m` |
| `5tb` | Battle Belt | `armor_belt_heavy_belt` | `armor_belt_belt_m` |
| `5vb` | Sharkskin Belt | `armor_belt_light_belt` | `armor_belt_belt_m` |
| `6cs` | Elder Staff | `weapon_staff_gnarled_staff` | `weapon_staff_short_staff` |
| `6hx` | Colossus Crossbow | `weapon_bow_heavy_crossbow` | `weapon_bow_crossbow` |
| `6l7` | Crusader Bow | `weapon_bow_long_battle_bow` | `weapon_bow_short_bow` |
| `6lw` | Hydra Bow | `weapon_bow_long_war_bow` | `weapon_bow_short_bow` |
| `6rx` | Demon Crossbow | `weapon_bow_repeating_crossbow` | `weapon_bow_crossbow` |

#### 附录：两表图片冲突清单（574 条）（表13）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `6sw` | Ward Bow | `weapon_bow_short_war_bow` | `weapon_bow_short_bow` |
| `6ws` | Archon Staff | `weapon_staff_war_staff` | `weapon_staff_short_staff` |
| `72a` | Ettin Axe | `weapon_axe_double_axe` | `weapon_axe_axe` |
| `72h` | Legend Sword | `weapon_sword_two_handed_sword` | `weapon_sword_long_sword` |
| `7ar` | Suwayyah | `weapon_h2h_katar` | `weapon_h2h_claws` |
| `7b7` | Champion Sword | `weapon_sword_bastard_sword` | `weapon_sword_long_sword` |
| `7b8` | Winged Axe | `weapon_axe_balanced_axe` | `weapon_axe_hand_axe` |
| `7ba` | Silver Edged Axe | `weapon_axe_broad_axe` | `weapon_axe_axe` |
| `7bk` | Winged Knife | `weapon_knife_balanced_knife` | `weapon_knife_dagger` |
| `7bl` | Legend Spike | `weapon_knife_blade` | `weapon_knife_dagger` |

#### 附录：两表图片冲突清单（574 条）（表14）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `7br` | Mancatcher | `weapon_spear_brandistock` | `weapon_spear_spear` |
| `7bt` | Decapitator | `weapon_axe_battle_axe` | `weapon_axe_axe` |
| `7bw` | Lich Wand | `weapon_wand_bone_wand` | `weapon_wand_wand` |
| `7cr` | Phase Blade | `weapon_sword_crystal_sword` | `weapon_sword_long_sword` |
| `7cs` | Battle Cestus | `weapon_h2h_hatchet_hands` | `weapon_h2h_claws` |
| `7di` | Mithral Point | `weapon_knife_dirk` | `weapon_knife_dagger` |
| `7fl` | Scourge | `weapon_mace_flail` | `weapon_mace_mace` |
| `7ga` | Champion Axe | `weapon_axe_great_axe` | `weapon_axe_axe` |
| `7gd` | Colossus Blade | `weapon_sword_great_sword` | `weapon_sword_long_sword` |
| `7gi` | Glorious Axe | `weapon_axe_giant_axe` | `weapon_axe_axe` |

#### 附录：两表图片冲突清单（574 条）（表15）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `7gl` | Ghost Glaive | `weapon_javelin_glaive` | `weapon_javelin_javelin` |
| `7gm` | Thunder Maul | `weapon_hammer_great_maul` | `weapon_hammer_war_hammer` |
| `7gs` | Balrog Blade | `weapon_sword_giant_sword` | `weapon_sword_long_sword` |
| `7gw` | Unearthed Wand | `weapon_wand_grim_wand` | `weapon_wand_wand` |
| `7ha` | Tomahawk | `weapon_axe_hand_axe` | `weapon_axe_axe` |
| `7kr` | Fanged Knife | `weapon_knife_kriss` | `weapon_knife_dagger` |
| `7m7` | Ogre Maul | `weapon_hammer_maul` | `weapon_hammer_war_hammer` |
| `7mp` | War Spike | `weapon_axe_military_pick` | `weapon_axe_axe` |
| `7mt` | Devil Star | `weapon_mace_morning_star` | `weapon_mace_mace` |
| `7o7` | Ogre Axe | `weapon_polearm_bardiche` | `weapon_polearm_poleaxe` |

#### 附录：两表图片冲突清单（574 条）（表16）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `7p7` | War Pike | `weapon_spear_pike` | `weapon_spear_spear` |
| `7qr` | Scissors Suwayyah | `weapon_h2h_scissors_katar` | `weapon_h2h_claws` |
| `7s7` | Balrog Spear | `weapon_javelin_short_spear` | `weapon_javelin_javelin` |
| `7s8` | Thresher | `weapon_polearm_scythe` | `weapon_polearm_poleaxe` |
| `7sb` | Elegant Blade | `weapon_sword_saber` | `weapon_sword_long_sword` |
| `7sm` | Ataghan | `weapon_sword_scimitar` | `weapon_sword_long_sword` |
| `7sp` | Tyrant Club | `weapon_club_spiked_club` | `weapon_club_club` |
| `7ta` | Flying Axe | `weapon_axe_throwing_axe` | `weapon_axe_hand_axe` |
| `7ts` | Winged Harpoon | `weapon_javelin_throwing_spear` | `weapon_javelin_javelin` |
| `7wa` | Berserker Axe | `weapon_axe_war_axe` | `weapon_axe_axe` |

#### 附录：两表图片冲突清单（574 条）（表17）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `7wb` | Wrist Sword | `weapon_h2h_katar` | `weapon_h2h_claws` |
| `7wc` | Giant Thresher | `weapon_polearm_war_scythe` | `weapon_polearm_poleaxe` |
| `7ws` | Caduceus | `weapon_scepter_war_scepter` | `weapon_scepter_scepter` |
| `7xf` | War Fist | `weapon_h2h_hatchet_hands` | `weapon_h2h_claws` |
| `82a` | Duo-Axe | `weapon_axe_double_axe` | `weapon_axe_axe` |
| `8bs` | Gothic Staff | `weapon_staff_battle_staff` | `weapon_staff_short_staff` |
| `8cb` | Double Bow | `weapon_bow_composite_bow` | `weapon_bow_short_bow` |
| `8cs` | Cedar Staff | `weapon_staff_gnarled_staff` | `weapon_staff_short_staff` |
| `8hb` | Razor Bow | `weapon_bow_hunters_bow` | `weapon_bow_short_bow` |
| `8hx` | Balista | `weapon_bow_heavy_crossbow` | `weapon_bow_crossbow` |

#### 附录：两表图片冲突清单（574 条）（表18）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `8l8` | Long Siege Bow | `weapon_bow_long_battle_bow` | `weapon_bow_short_bow` |
| `8lb` | Cedar Bow | `weapon_bow_long_bow` | `weapon_bow_short_bow` |
| `8ls` | Quarterstaff | `weapon_staff_long_staff` | `weapon_staff_short_staff` |
| `8lw` | Gothic Bow | `weapon_bow_long_war_bow` | `weapon_bow_short_bow` |
| `8lx` | Arbalest | `weapon_bow_light_crossbow` | `weapon_bow_crossbow` |
| `8rx` | Chu-Ko-Nu | `weapon_bow_repeating_crossbow` | `weapon_bow_crossbow` |
| `8s8` | Short Siege Bow | `weapon_bow_short_battle_bow` | `weapon_bow_short_bow` |
| `8sw` | Rune Bow | `weapon_bow_short_war_bow` | `weapon_bow_short_bow` |
| `8ws` | Rune Staff | `weapon_staff_war_staff` | `weapon_staff_short_staff` |
| `92a` | Twin Axe | `weapon_axe_double_axe` | `weapon_axe_axe` |

#### 附录：两表图片冲突清单（574 条）（表19）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `92h` | Espadon | `weapon_sword_two_handed_sword` | `weapon_sword_long_sword` |
| `9ar` | Quhab | `weapon_h2h_katar` | `weapon_h2h_claws` |
| `9b7` | Lochaber Axe | `weapon_polearm_bardiche` | `weapon_polearm_poleaxe` |
| `9b8` | Hurlbat | `weapon_axe_balanced_axe` | `weapon_axe_hand_axe` |
| `9b9` | Gothic Sword | `weapon_sword_bastard_sword` | `weapon_sword_long_sword` |
| `9ba` | Bearded Axe | `weapon_axe_broad_axe` | `weapon_axe_axe` |
| `9be` | Divine Blade | `weapon_sword_paladin_sword` | `weapon_sword_scimitar` |
| `9bk` | War Dart | `weapon_knife_balanced_knife` | `weapon_knife_dagger` |
| `9bl` | Stilleto | `weapon_knife_blade` | `weapon_knife_dagger` |
| `9br` | War Fork | `weapon_spear_brandistock` | `weapon_spear_spear` |

#### 附录：两表图片冲突清单（574 条）（表20）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `9bs` | Battle Sword | `weapon_sword_broad_sword` | `weapon_sword_long_sword` |
| `9bt` | Tabar | `weapon_axe_battle_axe` | `weapon_axe_axe` |
| `9bw` | Tomb Wand | `weapon_wand_bone_wand` | `weapon_wand_wand` |
| `9cm` | Dacian Falx | `weapon_sword_claymore` | `weapon_sword_long_sword` |
| `9cr` | Dimensional Blade | `weapon_sword_crystal_sword` | `weapon_sword_long_sword` |
| `9cs` | Hand Scythe | `weapon_h2h_hatchet_hands` | `weapon_h2h_claws` |
| `9di` | Rondel | `weapon_knife_dirk` | `weapon_knife_dagger` |
| `9fb` | Zweihander | `weapon_sword_flamberge` | `weapon_sword_long_sword` |
| `9fc` | Tulwar | `weapon_sword_falchion` | `weapon_sword_long_sword` |
| `9fl` | Knout | `weapon_mace_flail` | `weapon_mace_mace` |

#### 附录：两表图片冲突清单（574 条）（表21）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `9ga` | Gothic Axe | `weapon_axe_great_axe` | `weapon_axe_axe` |
| `9gd` | Executioner Sword | `weapon_sword_great_sword` | `weapon_sword_long_sword` |
| `9gi` | Ancient Axe | `weapon_axe_giant_axe` | `weapon_axe_axe` |
| `9gl` | Spiculum | `weapon_javelin_glaive` | `weapon_javelin_javelin` |
| `9gm` | Martel de Fer | `weapon_hammer_great_maul` | `weapon_hammer_war_hammer` |
| `9gp` | Consecrated Scepter | `weapon_scepter_great_scepter` | `weapon_scepter_scepter` |
| `9gs` | Tusk Sword | `weapon_sword_giant_sword` | `weapon_sword_long_sword` |
| `9gw` | Grave Wand | `weapon_wand_grim_wand` | `weapon_wand_wand` |
| `9h9` | Bec-de-Corbin | `weapon_polearm_halberd` | `weapon_polearm_poleaxe` |
| `9ha` | Hatchet | `weapon_axe_hand_axe` | `weapon_axe_axe` |

#### 附录：两表图片冲突清单（574 条）（表22）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `9kl` | Tekko | `weapon_h2h_brass_knuckle` | `weapon_h2h_katar` |
| `9kr` | Cinquedeas | `weapon_knife_kriss` | `weapon_knife_dagger` |
| `9la` | Military Axe | `weapon_axe_large_axe` | `weapon_axe_axe` |
| `9m9` | War Club | `weapon_hammer_maul` | `weapon_hammer_war_hammer` |
| `9mn` | Energy Blade | `weapon_sword_mana_blade` | `weapon_knife_blade` |
| `9mp` | Crowbill | `weapon_axe_military_pick` | `weapon_axe_axe` |
| `9mt` | Jagged Star | `weapon_mace_morning_star` | `weapon_mace_mace` |
| `9nj` | Wakizashi | `weapon_sword_katana` | `weapon_sword_short_sword` |
| `9ns` | Dire Scythe | `weapon_polearm_necroscythe2` | `weapon_polearm_scythe` |
| `9p9` | Lance | `weapon_spear_pike` | `weapon_spear_spear` |

#### 附录：两表图片冲突清单（574 条）（表23）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `9pb` | Tuigan Bow | `weapon_bow_pullspite` | `weapon_bow_long_bow` |
| `9pi` | Great Pilum | `weapon_javelin_pilum` | `weapon_javelin_javelin` |
| `9qr` | Scissors Quhab | `weapon_h2h_scissors_katar` | `weapon_h2h_claws` |
| `9qs` | Holy Water Sprinkler | `weapon_scepter_grand_scepter` | `weapon_scepter_scepter` |
| `9rd` | Sacrificial Dagger | `weapon_knife_ceremonial_dagger` | `weapon_knife_dagger` |
| `9rm` | Rock Buster | `weapon_h2h_arm` | `weapon_h2h_katar` |
| `9s8` | Battle Scythe | `weapon_polearm_scythe` | `weapon_polearm_poleaxe` |
| `9s9` | Simbilan | `weapon_javelin_short_spear` | `weapon_javelin_javelin` |
| `9sb` | Shamshir | `weapon_sword_saber` | `weapon_sword_long_sword` |
| `9sh` | Shaman Wand | `weapon_club_druid_club` | `weapon_club_club` |

#### 附录：两表图片冲突清单（574 条）（表24）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `9sm` | Cutlass | `weapon_sword_scimitar` | `weapon_sword_long_sword` |
| `9sp` | Barbed Club | `weapon_club_spiked_club` | `weapon_club_club` |
| `9ss` | Gladius | `weapon_sword_short_sword` | `weapon_sword_long_sword` |
| `9st` | Yari | `weapon_spear_spetum` | `weapon_spear_spear` |
| `9sy` | Doom Blade | `weapon_polearm_necroscythe2` | `weapon_polearm_scythe` |
| `9ta` | Francisca | `weapon_axe_throwing_axe` | `weapon_axe_hand_axe` |
| `9tk` | Battle Dart | `weapon_knife_throwing_knife` | `weapon_knife_dagger` |
| `9tr` | Fuscina | `weapon_spear_trident` | `weapon_spear_spear` |
| `9ts` | Harpoon | `weapon_javelin_throwing_spear` | `weapon_javelin_javelin` |
| `9vo` | Bill | `weapon_polearm_voulge` | `weapon_polearm_poleaxe` |

#### 附录：两表图片冲突清单（574 条）（表25）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `9wa` | Naga | `weapon_axe_war_axe` | `weapon_axe_axe` |
| `9wb` | Wrist Spike | `weapon_h2h_katar` | `weapon_h2h_claws` |
| `9wc` | Grim Scythe | `weapon_polearm_war_scythe` | `weapon_polearm_poleaxe` |
| `9wd` | Ancient Sword | `weapon_sword_war_sword` | `weapon_sword_long_sword` |
| `9ws` | Divine Scepter | `weapon_scepter_war_scepter` | `weapon_scepter_scepter` |
| `9xb` | Highland Javelin | `weapon_axe_barbarian_taxe` | `weapon_spear_spear` |
| `9xf` | Fascia | `weapon_h2h_hatchet_hands` | `weapon_h2h_claws` |
| `9yw` | Petrified Wand | `weapon_wand_yew_wand` | `weapon_wand_wand` |
| `abb` | Abyssal Blade | `weapon_sword_warlock_blade` | `weapon_sword_short_sword` |
| `ahb` | Girdle | `armor_belt_girdle_h` | `armor_belt_belt_m` |

#### 附录：两表图片冲突清单（574 条）（表26）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `alb` | Hemp Band | `armor_belt_sash_l` | `armor_belt_belt_m` |
| `am6` | Ashwood Bow | `weapon_bow_stag_bow` | `weapon_bow_long_bow` |
| `am7` | Ceremonial Bow | `weapon_bow_reflex_bow` | `weapon_bow_long_bow` |
| `am8` | Ceremonial Spear | `weapon_spear_maiden_spear` | `weapon_spear_spear` |
| `am9` | Ceremonial Pike | `weapon_spear_maiden_pike` | `weapon_spear_spear` |
| `ama` | Ceremonial Javelin | `weapon_javelin_maiden_javelin` | `weapon_javelin_javelin` |
| `amb` | Matriarchal Bow | `weapon_bow_stag_bow` | `weapon_bow_long_bow` |
| `amc` | Grand Matron Bow | `weapon_bow_reflex_bow` | `weapon_bow_long_bow` |
| `amd` | Matriarchal Spear | `weapon_spear_maiden_spear` | `weapon_spear_spear` |
| `ame` | Matriarchal Pike | `weapon_spear_maiden_pike` | `weapon_spear_spear` |

#### 附录：两表图片冲突清单（574 条）（表27）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `amf` | MatriarchalJavelin | `weapon_javelin_maiden_javelin` | `weapon_javelin_javelin` |
| `apb` | Precision Bow | `weapon_bow_pullspite` | `weapon_bow_long_bow` |
| `arm` | Battering Arm | `weapon_h2h_arm` | `weapon_h2h_katar` |
| `atb` | Military Belt | `armor_belt_heavy_belt` | `armor_belt_belt_m` |
| `avb` | Rogue Belt | `armor_belt_light_belt` | `armor_belt_belt_m` |
| `ba6` | Jawbone Visor | `armor_helmet_jawbone_cap` | `armor_helmet_great_helm` |
| `ba7` | Lion Helm | `armor_helmet_fanged_helm` | `armor_helmet_great_helm` |
| `ba8` | Rage Mask | `armor_helmet_horned_helm` | `armor_helmet_great_helm` |
| `ba9` | Savage Helmet | `armor_helmet_assault_helmet` | `armor_helmet_great_helm` |
| `baa` | Slayer Guard | `armor_helmet_avenger_guard` | `armor_helmet_great_helm` |

#### 附录：两表图片冲突清单（574 条）（表28）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `bab` | Carnage Helm | `armor_helmet_jawbone_cap` | `armor_helmet_great_helm` |
| `bac` | Fury Visor | `armor_helmet_fanged_helm` | `armor_helmet_great_helm` |
| `bad` | Destroyer Helm | `armor_helmet_horned_helm` | `armor_helmet_great_helm` |
| `bae` | Conquerer Crown | `armor_helmet_assault_helmet` | `armor_helmet_great_helm` |
| `baf` | Guardian Crown | `armor_helmet_avenger_guard` | `armor_helmet_great_helm` |
| `bts` | Tribal Spear | `weapon_axe_barbarian_taxe` | `weapon_spear_spear` |
| `ces` | Cestus | `weapon_h2h_hatchet_hands` | `weapon_h2h_claws` |
| `dbt` | Dimensional Boots | `armor_boot_crystal_boots` | `armor_boot_leather_boots` |
| `dd1` | Mythical Death Blade Frostmourne | `weapon_sword_great_sword` | `weapon_sword_long_sword` |
| `dr7` | Griffon Headress | `armor_pelt_hawk_helm` | `armor_pelt_wolf_head` |

#### 附录：两表图片冲突清单（574 条）（表29）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `dr8` | Hunter's Guise | `armor_pelt_antlers` | `armor_pelt_wolf_head` |
| `dr9` | Sacred Feathers | `armor_pelt_falcon_mask` | `armor_pelt_wolf_head` |
| `dra` | Totemic Mask | `armor_pelt_spirit_mask` | `armor_pelt_wolf_head` |
| `drc` | Sun Spirit | `armor_pelt_hawk_helm` | `armor_pelt_wolf_head` |
| `drd` | Earth Spirit | `armor_pelt_antlers` | `armor_pelt_wolf_head` |
| `dre` | Sky Spirit | `armor_pelt_falcon_mask` | `armor_pelt_wolf_head` |
| `drf` | Dream Spirit | `armor_pelt_spirit_mask` | `armor_pelt_wolf_head` |
| `dwc` | Dwarven Crown | `armor_helmet_crown_of_thieves` | `armor_helmet_helm` |
| `fsk` | Fuma Shuriken | `weapon_knife_shuriken` | `weapon_knife_throwing_knife` |
| `kgk` | Kagekiri | `weapon_knife_shuriken` | `weapon_knife_throwing_knife` |

#### 附录：两表图片冲突清单（574 条）（表30）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `m01` | Mythical Marksman Bow | `weapon_bow_long_battle_bow` | `weapon_bow_short_bow` |
| `m02` | Mythical Odysseus Crossbow | `weapon_bow_heavy_crossbow` | `weapon_bow_crossbow` |
| `m03` | Mythical Titan's Maul | `weapon_hammer_great_maul` | `weapon_hammer_war_hammer` |
| `m04` | Mythical Demonic Wand | `weapon_wand_grim_wand` | `weapon_wand_wand` |
| `m05` | Mythical Soul Destroyer | `weapon_polearm_necroscythe2` | `weapon_polearm_scythe` |
| `m06` | Mythical Gemstoned Armor | `armor_armor_studded_leather` | `armor_armor_chain_mail` |
| `m07` | Mythical Dimensional Shard | `weapon_orb_dragon_stone` | `weapon_orb_clasped_orb` |
| `m08` | Mythical Balanced Dagger | `weapon_knife_balanced_knife` | `weapon_knife_dagger` |
| `m09` | Mythical Magic Blade | `weapon_sword_mana_blade` | `weapon_knife_blade` |
| `m10` | Mythical Hemp Band | `armor_belt_sash_l` | `armor_belt_belt_m` |

#### 附录：两表图片冲突清单（574 条）（表31）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `m11` | Mythical Arcane Staff | `weapon_staff_war_staff` | `weapon_staff_short_staff` |
| `m12` | Mythical Seraphic Scepter | `weapon_scepter_great_scepter` | `weapon_scepter_scepter` |
| `m13` | Mythical Scissors Suwayyah | `weapon_h2h_scissors_katar` | `weapon_h2h_claws` |
| `m14` | Mythical Ceremonial Dagger | `weapon_knife_ceremonial_dagger` | `weapon_knife_dagger` |
| `m15` | Mythical Dream Spirit | `armor_pelt_spirit_mask` | `armor_pelt_wolf_head` |
| `m16` | Mythical Rapier | `weapon_sword_saber` | `weapon_sword_long_sword` |
| `m20` | Mythical Diadem | `armor_circlet_diadem` | `armor_circlet_circlet` |
| `m29` | Mythical Petrified Staff | `weapon_staff_gnarled_staff` | `weapon_staff_short_staff` |
| `m30` | Mythical Ancient Bow | `weapon_bow_long_war_bow` | `weapon_bow_short_bow` |
| `m31` | Mythical Matriarchal Javelin | `weapon_javelin_maiden_javelin` | `weapon_javelin_javelin` |

#### 附录：两表图片冲突清单（574 条）（表32）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `m32` | Mythical Whale Hunter | `weapon_javelin_throwing_spear` | `weapon_javelin_javelin` |
| `m34` | Mythical Shillelagh | `weapon_club_druid_club` | `weapon_club_club` |
| `m35` | Mythical Celestial Blade | `weapon_sword_paladin_sword` | `weapon_sword_scimitar` |
| `m36` | Mythical Mage Staff | `weapon_staff_battle_staff` | `weapon_staff_short_staff` |
| `m37` | Mythical Katana | `weapon_sword_katana` | `weapon_sword_short_sword` |
| `m38` | Mythical Arreat's Hatchet | `weapon_axe_barbarian_taxe` | `weapon_spear_spear` |
| `m39` | Mythical Kagekiri | `weapon_knife_shuriken` | `weapon_knife_throwing_knife` |
| `m60` | Mythical Light Plate | `armor_armor_light_plate` | `armor_armor_chain_mail` |
| `m61` | Mythical Abyssal Blade | `weapon_sword_warlock_blade` | `weapon_sword_short_sword` |
| `msb` | Muscle Belt | `armor_belt_muscle_wrap` | `armor_belt_belt_m` |

#### 附录：两表图片冲突清单（574 条）（表33）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `ne6` | Mummified Trophy | `armor_voodoo_head_preserved_head` | `armor_helmet_bone_helm` |
| `ne7` | Fetish Trophy | `armor_voodoo_head_zombie_head` | `armor_helmet_bone_helm` |
| `ne8` | Sexton Trophy | `armor_voodoo_head_unraveller_head` | `armor_helmet_bone_helm` |
| `ne9` | Cantor Trophy | `armor_voodoo_head_gargoyle_head` | `armor_helmet_bone_helm` |
| `nea` | Heirophant Trophy | `armor_voodoo_head_demon_head` | `armor_helmet_bone_helm` |
| `neb` | Minion Skull | `armor_voodoo_head_preserved_head` | `armor_helmet_bone_helm` |
| `ned` | Overseer Skull | `armor_voodoo_head_unraveller_head` | `armor_helmet_bone_helm` |
| `nee` | Succubae Skull | `armor_voodoo_head_gargoyle_head` | `armor_helmet_bone_helm` |
| `nef` | Bloodlord Skull | `armor_voodoo_head_demon_head` | `armor_helmet_bone_helm` |
| `neg` | Hellspawn Skull | `armor_voodoo_head_zombie_head` | `armor_helmet_bone_helm` |

#### 附录：两表图片冲突清单（574 条）（表34）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `njt` | Ninja To | `weapon_sword_katana` | `weapon_sword_short_sword` |
| `nrd` | Ritualistic Dagger | `weapon_knife_ceremonial_dagger` | `weapon_knife_dagger` |
| `nsw` | Nether Sword | `weapon_sword_warlock_blade` | `weapon_sword_short_sword` |
| `nsy` | Wretched Scythe | `weapon_polearm_necroscythe2` | `weapon_polearm_scythe` |
| `ob6` | Glowing Orb | `weapon_orb_eagle_orb` | `weapon_orb_clasped_orb` |
| `ob7` | Crystalline Globe | `weapon_orb_sacred_globe` | `weapon_orb_clasped_orb` |
| `ob8` | Cloudy Sphere | `weapon_orb_smoked_sphere` | `weapon_orb_clasped_orb` |
| `oba` | Swirling Crystal | `weapon_orb_dragon_stone` | `weapon_orb_clasped_orb` |
| `obb` | Heavenly Stone | `weapon_orb_eagle_orb` | `weapon_orb_clasped_orb` |
| `obc` | Eldritch Orb | `weapon_orb_sacred_globe` | `weapon_orb_clasped_orb` |

#### 附录：两表图片冲突清单（574 条）（表35）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `obd` | Demon Heart | `weapon_orb_smoked_sphere` | `weapon_orb_clasped_orb` |
| `obf` | Dimensional Shard | `weapon_orb_dragon_stone` | `weapon_orb_clasped_orb` |
| `pa6` | Akaran Targe | `armor_shield_targe` | `armor_shield_rondache` |
| `pa8` | Protector Shield | `armor_shield_heraldic_shield` | `armor_shield_rondache` |
| `pa9` | Guilded Shield | `armor_shield_aerin_shield` | `armor_shield_rondache` |
| `paa` | Royal Shield | `armor_shield_crown_shield` | `armor_shield_rondache` |
| `pab` | Sacred Targe | `armor_shield_targe` | `armor_shield_rondache` |
| `pad` | Ancient Shield | `armor_shield_heraldic_shield` | `armor_shield_rondache` |
| `pae` | Zakarum Shield | `armor_shield_aerin_shield` | `armor_shield_rondache` |
| `paf` | Vortex Shield | `armor_shield_crown_shield` | `armor_shield_rondache` |

#### 附录：两表图片冲突清单（574 条）（表36）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `pbe` | Blessed Edge | `weapon_sword_paladin_sword` | `weapon_sword_scimitar` |
| `q00` | Hatchet | `weapon_axe_hand_axe` | `weapon_axe_axe` |
| `q02` | Twin Axe | `weapon_axe_double_axe` | `weapon_axe_axe` |
| `q03` | Crowbill | `weapon_axe_military_pick` | `weapon_axe_axe` |
| `q04` | Naga | `weapon_axe_war_axe` | `weapon_axe_axe` |
| `q05` | Military Axe | `weapon_axe_large_axe` | `weapon_axe_axe` |
| `q06` | Bearded Axe | `weapon_axe_broad_axe` | `weapon_axe_axe` |
| `q07` | Tabar | `weapon_axe_battle_axe` | `weapon_axe_axe` |
| `q08` | Gothic Axe | `weapon_axe_great_axe` | `weapon_axe_axe` |
| `q09` | Ancient Axe | `weapon_axe_giant_axe` | `weapon_axe_axe` |

#### 附录：两表图片冲突清单（574 条）（表37）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `q11` | Petrified Wand | `weapon_wand_yew_wand` | `weapon_wand_wand` |
| `q12` | Tomb Wand | `weapon_wand_bone_wand` | `weapon_wand_wand` |
| `q13` | Grave Wand | `weapon_wand_grim_wand` | `weapon_wand_wand` |
| `q16` | Holy Water Sprinkler | `weapon_scepter_grand_scepter` | `weapon_scepter_scepter` |
| `q17` | Divine Scepter | `weapon_scepter_war_scepter` | `weapon_scepter_scepter` |
| `q18` | Barbed Club | `weapon_club_spiked_club` | `weapon_club_club` |
| `q20` | Jagged Star | `weapon_mace_morning_star` | `weapon_mace_mace` |
| `q21` | Knout | `weapon_mace_flail` | `weapon_mace_mace` |
| `q23` | War Club | `weapon_hammer_maul` | `weapon_hammer_war_hammer` |
| `q24` | Martel de Fer | `weapon_hammer_great_maul` | `weapon_hammer_war_hammer` |

#### 附录：两表图片冲突清单（574 条）（表38）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `q25` | Gladius | `weapon_sword_short_sword` | `weapon_sword_long_sword` |
| `q26` | Cutlass | `weapon_sword_scimitar` | `weapon_sword_long_sword` |
| `q27` | Shamshir | `weapon_sword_saber` | `weapon_sword_long_sword` |
| `q28` | Tulwar | `weapon_sword_falchion` | `weapon_sword_long_sword` |
| `q29` | Dimensional Blade | `weapon_sword_crystal_sword` | `weapon_sword_long_sword` |
| `q30` | Battle Sword | `weapon_sword_broad_sword` | `weapon_sword_long_sword` |
| `q32` | Ancient Sword | `weapon_sword_war_sword` | `weapon_sword_long_sword` |
| `q33` | Espadon | `weapon_sword_two_handed_sword` | `weapon_sword_long_sword` |
| `q34` | Dacian Falx | `weapon_sword_claymore` | `weapon_sword_long_sword` |
| `q35` | Tusk Sword | `weapon_sword_giant_sword` | `weapon_sword_long_sword` |

#### 附录：两表图片冲突清单（574 条）（表39）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `q36` | Gothic Sword | `weapon_sword_bastard_sword` | `weapon_sword_long_sword` |
| `q37` | Zweihander | `weapon_sword_flamberge` | `weapon_sword_long_sword` |
| `q38` | Executioner Sword | `weapon_sword_great_sword` | `weapon_sword_long_sword` |
| `q40` | Rondel | `weapon_knife_dirk` | `weapon_knife_dagger` |
| `q41` | Cinquedeas | `weapon_knife_kriss` | `weapon_knife_dagger` |
| `q42` | Stilleto | `weapon_knife_blade` | `weapon_knife_dagger` |
| `q44` | Fuscina | `weapon_spear_trident` | `weapon_spear_spear` |
| `q45` | War Fork | `weapon_spear_brandistock` | `weapon_spear_spear` |
| `q46` | Yari | `weapon_spear_spetum` | `weapon_spear_spear` |
| `q47` | Lance | `weapon_spear_pike` | `weapon_spear_spear` |

#### 附录：两表图片冲突清单（574 条）（表40）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `q48` | Lochaber Axe | `weapon_polearm_bardiche` | `weapon_polearm_poleaxe` |
| `q49` | Bill | `weapon_polearm_voulge` | `weapon_polearm_poleaxe` |
| `q50` | Battle Scythe | `weapon_polearm_scythe` | `weapon_polearm_poleaxe` |
| `q52` | Bec-de-Corbin | `weapon_polearm_halberd` | `weapon_polearm_poleaxe` |
| `q53` | Grim Scythe | `weapon_polearm_war_scythe` | `weapon_polearm_poleaxe` |
| `q55` | Quarterstaff | `weapon_staff_long_staff` | `weapon_staff_short_staff` |
| `q56` | Cedar Staff | `weapon_staff_gnarled_staff` | `weapon_staff_short_staff` |
| `q57` | Gothic Staff | `weapon_staff_battle_staff` | `weapon_staff_short_staff` |
| `q58` | Rune Staff | `weapon_staff_war_staff` | `weapon_staff_short_staff` |
| `q60` | Razor Bow | `weapon_bow_hunters_bow` | `weapon_bow_short_bow` |

#### 附录：两表图片冲突清单（574 条）（表41）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `q61` | Cedar Bow | `weapon_bow_long_bow` | `weapon_bow_short_bow` |
| `q62` | Double Bow | `weapon_bow_composite_bow` | `weapon_bow_short_bow` |
| `q63` | Short Siege Bow | `weapon_bow_short_battle_bow` | `weapon_bow_short_bow` |
| `q64` | Long Siege Bow | `weapon_bow_long_battle_bow` | `weapon_bow_short_bow` |
| `q65` | Rune Bow | `weapon_bow_short_war_bow` | `weapon_bow_short_bow` |
| `q66` | Gothic Bow | `weapon_bow_long_war_bow` | `weapon_bow_short_bow` |
| `q67` | Arbalest | `weapon_bow_light_crossbow` | `weapon_bow_crossbow` |
| `q69` | Balista | `weapon_bow_heavy_crossbow` | `weapon_bow_crossbow` |
| `q70` | Chu-Ko-Nu | `weapon_bow_repeating_crossbow` | `weapon_bow_crossbow` |
| `q71` | Battle Dart | `weapon_knife_throwing_knife` | `weapon_knife_dagger` |

#### 附录：两表图片冲突清单（574 条）（表42）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `q72` | Francisca | `weapon_axe_throwing_axe` | `weapon_axe_hand_axe` |
| `q74` | Wrist Sword | `weapon_h2h_katar` | `weapon_h2h_claws` |
| `q75` | Battle Cestus | `weapon_h2h_hatchet_hands` | `weapon_h2h_claws` |
| `q77` | Ceremonial Bow | `weapon_bow_reflex_bow` | `weapon_bow_long_bow` |
| `q78` | Ceremonial Pike | `weapon_spear_maiden_spear` | `weapon_spear_spear` |
| `q79` | Ceremonial Javelin | `weapon_javelin_maiden_javelin` | `weapon_javelin_javelin` |
| `q80` | Matriarchal Bow | `weapon_bow_stag_bow` | `weapon_bow_long_bow` |
| `q81` | Matriarchal Spear | `weapon_spear_maiden_spear` | `weapon_spear_spear` |
| `q82` | MatriarchalJavelin | `weapon_javelin_maiden_javelin` | `weapon_javelin_javelin` |
| `q83` | Swirling Crystal | `weapon_orb_dragon_stone` | `weapon_orb_clasped_orb` |

#### 附录：两表图片冲突清单（574 条）（表43）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `q84` | Eldritch Orb | `weapon_orb_sacred_globe` | `weapon_orb_clasped_orb` |
| `q85` | Dimensional Shard | `weapon_orb_dragon_stone` | `weapon_orb_clasped_orb` |
| `qba` | Slayer Guard | `armor_helmet_avenger_guard` | `armor_helmet_great_helm` |
| `qbc` | Fury Visor | `armor_helmet_fanged_helm` | `armor_helmet_great_helm` |
| `qbd` | Destroyer Helm | `armor_helmet_horned_helm` | `armor_helmet_great_helm` |
| `qbe` | Conquerer Crown | `armor_helmet_assault_helmet` | `armor_helmet_great_helm` |
| `qda` | Totemic Mask | `armor_pelt_spirit_mask` | `armor_pelt_wolf_head` |
| `qdd` | Earth Spirit | `armor_pelt_antlers` | `armor_pelt_wolf_head` |
| `qde` | Sky Spirit | `armor_pelt_falcon_mask` | `armor_pelt_wolf_head` |
| `qna` | Heirophant Trophy | `armor_voodoo_head_gargoyle_head` | `armor_helmet_bone_helm` |

#### 附录：两表图片冲突清单（574 条）（表44）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `qne` | Succubae Skull | `armor_voodoo_head_demon_head` | `armor_helmet_bone_helm` |
| `qnf` | Bloodlord Skull | `armor_voodoo_head_demon_head` | `armor_helmet_bone_helm` |
| `qp9` | Guilded Shield | `armor_shield_aerin_shield` | `armor_shield_rondache` |
| `qpe` | Zakarum Shield | `armor_shield_aerin_shield` | `armor_shield_rondache` |
| `rob` | Robe | `armor_armor_cape` | `armor_armor_robe` |
| `shc` | Oak Branch | `weapon_club_druid_club` | `weapon_club_club` |
| `shl` | Spiked Shoulder | `armor_armor_spiked_armor` | `armor_armor_chain_mail` |
| `syn` | Dread Scythe | `weapon_polearm_necroscythe2` | `weapon_polearm_scythe` |
| `uap` | Shako | `armor_helmet_cap_hat` | `armor_helmet_helm` |
| `uar` | Sacred Armor | `armor_armor_ancient_armor` | `armor_armor_chain_mail` |

#### 附录：两表图片冲突清单（574 条）（表45）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `uh9` | Bone Visage | `armor_helmet_bone_helm` | `armor_helmet_helm` |
| `uhb` | Myrmidon Greaves | `armor_boot_plate_boots` | `armor_boot_leather_boots` |
| `uhg` | Ogre Gauntlets | `armor_glove_gaunlets_h` | `armor_glove_gloves_l` |
| `uhm` | Spired Helm | `armor_helmet_great_helm` | `armor_helmet_helm` |
| `ulc` | Spiderweb Sash | `armor_belt_sash_l` | `armor_belt_belt_m` |
| `uld` | Kraken Shell | `armor_armor_field_plate` | `armor_armor_chain_mail` |
| `umb` | Boneweave Boots | `armor_boot_chain_boots` | `armor_boot_leather_boots` |
| `umg` | Vambraces | `armor_glove_bracers_m` | `armor_glove_gloves_l` |
| `uml` | Luna | `armor_shield_small_shield` | `armor_shield_kite_shield` |
| `uow` | Aegis | `armor_shield_tower_shield` | `armor_shield_kite_shield` |

#### 附录：两表图片冲突清单（574 条）（表46）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `upk` | Blade Barrier | `armor_shield_spiked_shield` | `armor_shield_kite_shield` |
| `upl` | Balrog Skin | `armor_armor_splint_mail` | `armor_armor_chain_mail` |
| `urn` | Corona | `armor_helmet_crown` | `armor_helmet_helm` |
| `ush` | Troll Nest | `armor_shield_bone_shield` | `armor_shield_kite_shield` |
| `usk` | Demonhead | `armor_helmet_mask` | `armor_helmet_helm` |
| `utb` | Mirrored Boots | `armor_boot_light_plate_boots` | `armor_boot_leather_boots` |
| `utc` | Troll Belt | `armor_belt_heavy_belt` | `armor_belt_belt_m` |
| `uts` | Ward | `armor_shield_gothic_shield` | `armor_shield_kite_shield` |
| `utu` | Wire Fleece | `armor_armor_studded_leather` | `armor_armor_chain_mail` |
| `uui` | Dusk Shroud | `armor_armor_quilted_armor` | `armor_armor_chain_mail` |

#### 附录：两表图片冲突清单（574 条）（表47）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `uul` | Shadow Plate | `armor_armor_full_plate_mail` | `armor_armor_chain_mail` |
| `uvb` | Scarabshell Boots | `armor_boot_heavy_boots` | `armor_boot_leather_boots` |
| `uvc` | Vampirefang Belt | `armor_belt_light_belt` | `armor_belt_belt_m` |
| `uvg` | Vampirebone Gloves | `armor_glove_heavy_gloves` | `armor_glove_gloves_l` |
| `vob` | Voidblade | `weapon_sword_warlock_blade` | `weapon_sword_short_sword` |
| `w1a` | Burnt Text | `armor_grimoires_oldbook` | `armor_grimoires_grimoire` |
| `w1b` | Occult Tome | `armor_grimoires_tome_book` | `armor_grimoires_grimoire` |
| `w1c` | Blasphemous Compendium | `armor_grimoires_compendium` | `armor_grimoires_grimoire` |
| `wa1` | Old Book | `armor_grimoires_oldbook` | `armor_grimoires_grimoire` |
| `wa2` | Tome | `armor_grimoires_tome_book` | `armor_grimoires_tome` |

#### 附录：两表图片冲突清单（574 条）（表48）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `wa6` | Burnt Text | `armor_grimoires_oldbook` | `armor_grimoires_grimoire` |
| `wa7` | Dark Tome | `armor_grimoires_tome_book` | `armor_grimoires_grimoire` |
| `wa8` | Dark Codex | `armor_grimoires_codex` | `armor_grimoires_grimoire` |
| `wa9` | Possessed Compendium | `armor_grimoires_compendium` | `armor_grimoires_grimoire` |
| `wab` | Forgotten Volume | `armor_grimoires_oldbook` | `armor_grimoires_grimoire` |
| `wac` | Occult Tome | `armor_grimoires_tome_book` | `armor_grimoires_grimoire` |
| `wad` | Occult Codex | `armor_grimoires_codex` | `armor_grimoires_grimoire` |
| `wae` | Blasphemous Compendium | `armor_grimoires_compendium` | `armor_grimoires_grimoire` |
| `wrb` | Wrist Blade | `weapon_h2h_katar` | `weapon_h2h_claws` |
| `xap` | War Hat | `armor_helmet_cap_hat` | `armor_helmet_helm` |

#### 附录：两表图片冲突清单（574 条）（表49）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `xar` | Ornate Armor | `armor_armor_ancient_armor` | `armor_armor_chain_mail` |
| `xbt` | Mystile Boots | `armor_boot_crystal_boots` | `armor_boot_leather_boots` |
| `xcl` | Tigulated Mail | `armor_armor_scale_mail` | `armor_armor_chain_mail` |
| `xdw` | Dwarven Helm | `armor_helmet_crown_of_thieves` | `armor_helmet_helm` |
| `xea` | Serpentskin Armor | `armor_armor_leather_armor` | `armor_armor_chain_mail` |
| `xft` | Reflection Shield | `armor_shield_fortress_shield` | `armor_shield_kite_shield` |
| `xh9` | Grim Helm | `armor_helmet_bone_helm` | `armor_helmet_helm` |
| `xhb` | War Boots | `armor_boot_plate_boots` | `armor_boot_leather_boots` |
| `xhg` | War Gauntlets | `armor_glove_gaunlets_h` | `armor_glove_gloves_l` |
| `xhh` | Thorned Armor | `armor_armor_spiked_armor` | `armor_armor_chain_mail` |

#### 附录：两表图片冲突清单（574 条）（表50）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `xhl` | Basinet | `armor_helmet_full_helm` | `armor_helmet_helm` |
| `xhm` | Winged Helm | `armor_helmet_great_helm` | `armor_helmet_helm` |
| `xht` | Ethereal Crown | `armor_circlet_spirit_crown` | `armor_helmet_crown` |
| `xig` | Imperial Guards | `armor_glove_iron_guards` | `armor_glove_gloves_l` |
| `xkp` | Sallet | `armor_helmet_skull_cap` | `armor_helmet_helm` |
| `xla` | Demonhide Armor | `armor_armor_hard_leather_armor` | `armor_armor_chain_mail` |
| `xld` | Sharktooth Armor | `armor_armor_field_plate` | `armor_armor_chain_mail` |
| `xlk` | Summoner's Cloak | `armor_armor_cloak` | `armor_armor_victors_silk` |
| `xlt` | Templar Coat | `armor_armor_plate_mail` | `armor_armor_chain_mail` |
| `xlv` | Drow Adamantite Chain | `armor_armor_elven_chain` | `armor_armor_chain_mail` |

#### 附录：两表图片冲突清单（574 条）（表51）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `xmb` | Mesh Boots | `armor_boot_chain_boots` | `armor_boot_leather_boots` |
| `xmg` | Heavy Bracers | `armor_glove_bracers_m` | `armor_glove_gloves_l` |
| `xml` | Round Shield | `armor_shield_small_shield` | `armor_shield_kite_shield` |
| `xms` | Titan Brace | `armor_belt_muscle_wrap` | `armor_belt_belt_m` |
| `xng` | Linked Mail | `armor_armor_ring_mail` | `armor_armor_chain_mail` |
| `xow` | Pavise | `armor_shield_tower_shield` | `armor_shield_kite_shield` |
| `xpk` | Barbed Shield | `armor_shield_spiked_shield` | `armor_shield_kite_shield` |
| `xpl` | Russet Armor | `armor_armor_splint_mail` | `armor_armor_chain_mail` |
| `xrb` | Mage Robe | `armor_armor_robe` | `armor_armor_mage_robe` |
| `xrg` | Scutum | `armor_shield_large_shield` | `armor_shield_kite_shield` |

#### 附录：两表图片冲突清单（574 条）（表52）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `xrn` | Grand Crown | `armor_helmet_crown` | `armor_helmet_helm` |
| `xrs` | Cuirass | `armor_armor_breast_plate` | `armor_armor_chain_mail` |
| `xsh` | Grim Shield | `armor_shield_bone_shield` | `armor_shield_kite_shield` |
| `xsk` | Death Mask | `armor_helmet_mask` | `armor_helmet_helm` |
| `xtb` | Battle Boots | `armor_boot_light_plate_boots` | `armor_boot_leather_boots` |
| `xtg` | Battle Gauntlets | `armor_glove_light_gauntlets` | `armor_glove_gloves_l` |
| `xth` | Embossed Plate | `armor_armor_gothic_plate` | `armor_armor_chain_mail` |
| `xtp` | Mage Plate | `armor_armor_light_plate` | `armor_armor_chain_mail` |
| `xts` | Ancient Shield | `armor_shield_gothic_shield` | `armor_shield_kite_shield` |
| `xtu` | Trellised Armor | `armor_armor_studded_leather` | `armor_armor_chain_mail` |

#### 附录：两表图片冲突清单（574 条）（表53）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `xuc` | Defender | `armor_shield_buckler` | `armor_shield_kite_shield` |
| `xui` | Ghost Armor | `armor_armor_quilted_armor` | `armor_armor_chain_mail` |
| `xul` | Chaos Armor | `armor_armor_full_plate_mail` | `armor_armor_chain_mail` |
| `xvb` | Sharkskin Boots | `armor_boot_heavy_boots` | `armor_boot_leather_boots` |
| `xvg` | Sharkskin Gloves | `armor_glove_heavy_gloves` | `armor_glove_gloves_l` |
| `yap` | Hood | `armor_helmet_cap_hat` | `armor_helmet_helm` |
| `yar` | Archaic Armor | `armor_armor_victors_silk` | `armor_armor_chain_mail` |
| `ybt` | Spirit Boots | `armor_boot_crystal_boots` | `armor_boot_leather_boots` |
| `ycl` | Dragon Scale | `armor_armor_scale_mail` | `armor_armor_chain_mail` |
| `ydw` | Dwarven Battle Helm | `armor_helmet_crown_of_thieves` | `armor_helmet_helm` |

#### 附录：两表图片冲突清单（574 条）（表54）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `yea` | Viper Skin | `armor_armor_leather_armor` | `armor_armor_chain_mail` |
| `yft` | Ceremonial Shield | `armor_shield_fortress_shield` | `armor_shield_kite_shield` |
| `yh9` | Demon Skull | `armor_helmet_bone_helm` | `armor_helmet_helm` |
| `yhb` | Gladiator Boots | `armor_boot_plate_boots` | `armor_boot_leather_boots` |
| `yhg` | Titan Bracers | `armor_glove_gaunlets_h` | `armor_glove_gloves_l` |
| `yhl` | Gladiator Helm | `armor_helmet_full_helm` | `armor_helmet_helm` |
| `yhm` | Tusk Helm | `armor_helmet_great_helm` | `armor_helmet_helm` |
| `yht` | Enchanted Crown | `armor_circlet_spirit_crown` | `armor_helmet_crown` |
| `yig` | Royal Guards | `armor_glove_iron_guards` | `armor_glove_gloves_l` |
| `ykp` | Fedora | `armor_helmet_skull_cap` | `armor_helmet_helm` |

#### 附录：两表图片冲突清单（574 条）（表55）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `yla` | Demon Carapace | `armor_armor_hard_leather_armor` | `armor_armor_chain_mail` |
| `yld` | Combat Plate | `armor_armor_field_plate` | `armor_armor_chain_mail` |
| `ylk` | Enchanted Cloak | `armor_armor_cloak` | `armor_armor_victors_silk` |
| `ylt` | Plated Cuirass | `armor_armor_plate_mail` | `armor_armor_chain_mail` |
| `ylv` | Sylvan Chain | `armor_armor_elven_chain` | `armor_armor_chain_mail` |
| `ymb` | Sepulcher Boots | `armor_boot_chain_boots` | `armor_boot_leather_boots` |
| `ymg` | Sepulcher Gloves | `armor_glove_bracers_m` | `armor_glove_gloves_l` |
| `yml` | Desert Shield | `armor_shield_small_shield` | `armor_shield_kite_shield` |
| `yms` | Gladiator Wrap | `armor_belt_muscle_wrap` | `armor_belt_belt_m` |
| `yng` | Heavy Mail | `armor_armor_ring_mail` | `armor_armor_chain_mail` |

#### 附录：两表图片冲突清单（574 条）（表56）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `yow` | Royal Guard | `armor_shield_tower_shield` | `armor_shield_kite_shield` |
| `ypk` | Thorned Shield | `armor_shield_spiked_shield` | `armor_shield_kite_shield` |
| `ypl` | Demon Fleece | `armor_armor_splint_mail` | `armor_armor_chain_mail` |
| `yrb` | Archmage Robe | `armor_armor_archmage_robe2` | `armor_armor_archmage_robe` |
| `yrg` | Giant Buckler | `armor_shield_large_shield` | `armor_shield_kite_shield` |
| `yrn` | Royal Crown | `armor_helmet_crown` | `armor_helmet_helm` |
| `yrs` | Chest Guard | `armor_armor_breast_plate` | `armor_armor_chain_mail` |
| `ysh` | Demon Shield | `armor_shield_bone_shield` | `armor_shield_kite_shield` |
| `ysk` | Devil Mask | `armor_helmet_mask` | `armor_helmet_helm` |
| `ytb` | Plated Boots | `armor_boot_light_plate_boots` | `armor_boot_leather_boots` |

#### 附录：两表图片冲突清单（574 条）（表57）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `ytg` | Gladiator Bracers | `armor_glove_light_gauntlets` | `armor_glove_gloves_l` |
| `yth` | Royal Armor | `armor_armor_gothic_plate` | `armor_armor_chain_mail` |
| `ytp` | Archmage Plate | `armor_armor_light_plate` | `armor_armor_chain_mail` |
| `yts` | Body Shield | `armor_shield_gothic_shield` | `armor_shield_kite_shield` |
| `ytu` | Gemstoned Armor | `armor_armor_studded_leather` | `armor_armor_chain_mail` |
| `yuc` | Petrified Buckler | `armor_shield_buckler` | `armor_shield_kite_shield` |
| `yui` | Padded Armor | `armor_armor_quilted_armor` | `armor_armor_chain_mail` |
| `yul` | Ceremonial Armor | `armor_armor_full_plate_mail` | `armor_armor_chain_mail` |
| `yvb` | Viper Boots | `armor_boot_heavy_boots` | `armor_boot_leather_boots` |
| `yvg` | Viper Hands | `armor_glove_heavy_gloves` | `armor_glove_gloves_l` |

#### 附录：两表图片冲突清单（574 条）（表58）

| 代码 | 物品名 | base 表（正文采用） | unique 表 |
|---|---|---|---|
| `zhb` | War Belt | `armor_belt_girdle_h` | `armor_belt_belt_m` |
| `zlb` | Demonhide Sash | `armor_belt_sash_l` | `armor_belt_belt_m` |
| `ztb` | Battle Belt | `armor_belt_heavy_belt` | `armor_belt_belt_m` |
| `zvb` | Sharkskin Belt | `armor_belt_light_belt` | `armor_belt_belt_m` |

> 共 574 条冲突。这是插件设计差异，不是数据错误。

## 待核对项

| 编号 | 项目 | 状态 |
|---|---|---|
| I1 | `archmage_robe` 图片缺失 | `web-unique-art.txt` 引用 `items_armor_armor_archmage_robe`，但实际文件是 `archmage_robe2`。疑似插件笔误，未改动 |
| I2 | 独特装备无独立图 | 游戏内独特装备复用底材图，本索引如实反映。如需独特专属外观图，官方站未提供 |
| I3 | 中文物品名缺失 | 本表物品名取自 `weapons.txt`/`armor.txt` 的英文 name 列。中文名需查 `locale/zhCN` 语言文件，本次未做 |
| I4 | 209 张图片未被映射引用 | 主要是角色立绘（15 张，单张 1-2.6MB）、终局 BOSS 图（18 张）、专精图标（6 张），不属于「物品」，未进库 |
| I5 | 图片随插件更新 | 图片与映射表来自插件 `esr-wiki-overlay`，插件更新后需重跑同步 |
| I6 | `jew`（Jewel 宝石）与 `mjw`（Mythical Jewel 神话宝石）无图片 | 两表均未给这两件提供图片，属插件未覆盖项 |
