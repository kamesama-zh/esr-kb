# 全局与模组插件知识库

采集时间：2026-12-05 07:35 ｜ 采集方式：`plugin_info.py` 直读 DLL 的 `PluginInfo` + 加载器启动日志的 `[PLUGIN]` 清单 + 各插件 `config/*.toml`

> **路径基准说明**：本文档所有路径均为相对路径，按前缀分三个基准：
> - 游戏内路径（`d2rloader\…`、`Mods\…`、`logs\…`）→ 基准为**游戏安装目录**（即 D2RLoader 所在的游戏根目录）；例：`d2rloader\plugins` 为全局插件目录。
> - 玩家存档路径（`Saved Games\Diablo II Resurrected\…`）→ 基准为**用户主目录**（`C:\Users\<用户名>`）；例：`Saved Games\Diablo II Resurrected\mods\Eastern_Sun_Resurrected\LootFilters\` 为玩家自己的过滤器规则目录。
> - 工程/工作区路径（`插件\…`）→ 基准为**模组工程根目录**（即含 `插件/` 与 `Mods/` 的项目根）；例：`插件\_工作区\ruffneckk-suite\src` 为其下源码目录。
> - 构建用的 ASCII 门牌（junction）只写作用与所指相对路径，不写盘符。

## 0. 环境基线

| 项 | 值 |
|---|---|
| 游戏 build | **93847**（3.3.x） |
| 加载器 | **D2RLoader v1.3.1-beta** |
| 模组 | `Mods/Eastern_Sun_Resurrected`（ESR） |
| 插件总数（本次启动） | **131 项**（含 mod 级） |
| 两级插件目录 | **global**：`d2rloader\plugins`（22 项）<br>**mod**：`Mods\Eastern_Sun_Resurrected\d2rloader\plugins`（其余，多为 CelestialRayOne 的模组功能包） |
| 启用规则 | 看扩展名：`*.dll` 才加载；去掉 `.dll` = 停用（本机惯用，不留 `.bak`） |
| 配置 | global → `d2rloader\config\<id>.toml`；mod → 同名机制 |

> 本文档重点：**22 个全局插件** + 三个 mod 级插件（**ESR Wiki Overlay**、**护身符背包**、**Loot Filter 掉落过滤器**）。

---

## 1. 全局插件总表（22 项 · 用途 + 怎么用）

### 1.1 本机自建 / 自行修改（升级时别被覆盖！）

| 文件 | 名称 / 版本 | 有什么用 | 怎么用 |
|---|---|---|---|
| `stash-page-grid.dll` | OC Stash Page Grid **0.5.63**（自建） | 仓库页码格 + 搜索框；**含自建「词条/属性文本搜索」**（调游戏 tooltip 构建器 `+0x2BD480` 取每件物品提示文本，`runtimeId` 缓存 TTL 300s，去符号子串匹配） | 打开仓库 → 点页码格跳页；在搜索框输入名字或词条（如 `全技能`、`生命`、`增强伤害`，多词按"与"）；`search_ui_scale_percent` 调界面大小；`native_ime` 控制输入法路线 |
| `d2rl-ruffneckk-mapsense.dll` | RuffnecKk MapSense 2.2.12 + **本机改动** | 小地图增强：揭示地图、标记怪物（分级/免疫）、物体标记、导航线 | 屏幕上的小启动器点开设置面板；`Tab` 看地图；本机改动后**宝藏哥布林=红色十字+名称**、**邪恶翁=带星标黄标** |

### 1.2 RuffnecKk Suite（第三方，MIT，源码在本机 `_工作区/ruffneckk-suite/src`）

| 文件 | 名称 / 版本 | 有什么用 | 怎么用 |
|---|---|---|---|
| `d2rl-ruffneckk-bulk-currency-deposit.dll` | Automatic Materials Deposit 1.25.9 | 一键把所有支持的材料存入仓库对应格 | 仓库面板里的专属按钮（与 `stash-page-grid` 同一按钮，不重复加） |
| `d2rl-ruffneckk-floating-damage.dll` | 漂浮伤害 1.5.3 | 战斗飘字 + 滚动 DPS | 默认自动显示，样式在 `config/ruffneckk-floating-damage.toml` |
| `d2rl-ruffneckk-mass-identify.dll` | MassID 2.2.2 | 用鉴定书一次鉴定所选容器 | 选中容器 → 使用鉴定书；相关配置见 `ruffneckk-mass-identify.toml` |
| `d2rl-ruffneckk-remote-stash.dll` | Remote Stash 2.4.18 | 任意地点打开个人/共享仓库 | **`SHIFT+R`**（`hotkey_enabled=true`，可在 toml 改键） |
| `d2rl-ruffneckk-vendor-stock-refresh.dll` | Vendor Stock Refresh 2.1.0 | 一键刷新商人货架（洗货） | 商人界面里的刷新按钮 |
| `d2rl-stash-quick-pages.dll` | Stash Quick Pages 1.0.6 | 共享仓库上方一排可配置标签按钮，点击直接跳页 | 打开共享仓库 → 点标签；位置/数量在 `stash-quick-pages.toml` |

### 1.3 其它第三方

| 文件 | 名称 / 版本 / 作者 | 有什么用 | 怎么用 |
|---|---|---|---|
| `Always Show Sockets.dll` | Always Show Sockets 1.3.1+rev.2 · PyreFly | 原生孔位常显与样式 | 默认生效，配置 `Always Show Sockets.toml` |
| `pyre-perf.dll` | Pyre Performance Optimizations 1.3.1+rev.4 · PyreFly | 高密度战斗下帧节奏与模拟吞吐优化 | 默认生效，无需操作 |
| `d2rl-auto-organize.dll` | 自动整理背包 1.96.1 · 呆狸狸 | 背包/共享仓库按类型分组的整理（置换环定向解环） | **`F10` 整理背包 / `F11` 分类整理（当前页+N）/ `F9` 同 F11 / `Ctrl+F11` 预览**；仓库面板三按钮：排序仓库 / 分页整理仓库 / 整理背包 |
| `d2rl-buffhud.dll` | Buff HUD 1.3.1+rev.3 · MindH1ve | 可配置 buff 倒计时 HUD | 默认显示；`buffhud.toml` 调样式 |
| `d2rl-gold-pet.dll` | Gold Pet Auto Pickup 1.9.1 · 呆狸狸 | 自动拾取金币/符文/宝石/ESR 材料，可自动存仓 | **`6` 开关拾取 / `F7` 打开 UI**；`gold-pet.toml` 控制分组与过滤 |
| `d2rl-cjkfix.dll` | CJK Text Overflow Fix 0.1.1 · muyi | 修长中文 UI 行触发文本池守卫崩溃（死亡界面等） | 默认生效，无需操作 |
| `d2rl-item-dump.dll` | D2R Item Dump 1.0.0 · 呆狸狸 | 把背包物品 code 导出到日志（排错/做过滤表用） | 按插件说明触发；输出在 `logs/item-dump.log` |
| `d2rl-item-quality-backgrounds.dll` | Item Quality Backgrounds 1.2.13-overlay · yinyin333333 | 物品品质底色 + 禁止标记 + typeColors | 默认生效；`item-quality-backgrounds.toml` 调色 |
| `d2rl-niushen-stash-stack-99999-v0.4.1.dll` | Advanced Stash Stack Limit 99999 0.4.1 · 牛神 | 高级仓库堆叠上限提到 99999（离线兼容模组） | 默认生效 |
| `d2rl-orb-values.dll` | Orb Values 1.0.1 · wild-healer | 血蓝球中间常显数值（无 "Life/Mana" 前缀） | 默认生效；`orb-values.toml` 调样式 |

#### 1.3 其它第三方（表2）

| 文件 | 名称 / 版本 / 作者 | 有什么用 | 怎么用 |
|---|---|---|---|
| `d2rl-quickcast-over-hud.dll` | Quickcast over HUD 1.0.0 · wild-healer | 光标压在底栏时仍能快速施法 | 默认生效 |
| `xinwang-tooltip-probe.dll` | xinwang-tooltip-probe 1.5.23 · 隔壁大王 | 扩充装备面板文字显示上限（长词条不截断） | 默认生效；`xinwang-tooltip-probe.toml` |

### 1.4 无 PluginInfo 的辅助 DLL

| 文件 | 说明 | 怎么用 |
|---|---|---|
| `00-d2rl-chain-hook.dll` | Universal Chain Hook 1.3.1+rev.8（PyreFly）的链式钩子基座，`00-` 前缀保证最先加载 | 无需操作，其它插件自动串接 |
| `d2rl-auto-belt-refill.dll` | 自动补腰带 0.35.9（AutoBeltRefill） | **`0` 填充腰带 / `+` 存快照**（`auto-belt-refill.toml`） |

---

## 2. 模组级插件详解（3 项）

这三者不在 `d2rloader\plugins`，而在 **模组自己的插件目录**（相对游戏安装目录）：
`Mods\Eastern_Sun_Resurrected\d2rloader\plugins\`

### 2.1 ESR Wiki Overlay 1.7.0（作者 Sully）

| 项 | 内容 |
|---|---|
| 文件 | `d2rl-esr-wiki-overlay.dll` + 数据目录 `esr-wiki-overlay/`（`wiki-data.txt`、`cube-wiki-data.txt`、`ias-calculator.html`、`skills-data.json`、`images/`、`locales/<语言>/…`） |
| 有什么用 | **游戏内只读 Wiki + 赫拉迪克方块配方**两个窗口。查词缀/符文之语/装备/技能数据；专精 perk 也能按名字和 tooltip 文本搜；带 IAS 计算器；多语言数据 |
| 怎么打开 | ① 暂停/ESC 界面里的 **ESR Wiki 按钮**；② 方块界面里的配方按钮；③ 游戏控制台输入 **`eswiki`**；④ 在游戏"控制设置"里给动作 **`Open ESR Wiki` 绑键**（默认**未绑定**） |
| 搜索语法 | `frost poison` = 多词"与"（任意顺序/任意行）；`"cold damage"` = 精确短语；`-fire` / `-"fire damage"` = 排除；大小写与重音不敏感（`cafe` 命中 `Café`）。2 个字母以内的词须为词首 |
| 特殊交互 | 搜索时专精页也参与匹配：匹配的 perk 显示 `Specializations › 专精名` 标签，点它跳到该专精并在棋盘上框出 perk；不匹配 perk 变暗，命中专精带金框 |
| 注意 | 只读，不改游戏数据；升级时 **dll 与同名数据目录要一起换**（数据格式随版本变） |

### 2.2 护身符背包 1.0.0（作者 Dimentio）

| 项 | 内容 |
|---|---|
| 文件 | `d2rl-charm-inv.dll` + 数据 `d2rl-charm-inv.mpq`（`data/global/excel/d2rloader/charm-inv/charminv`、`charminvtypes` 自定义表） |
| 有什么用 | **独立的护符背包**：身上的护符不占普通背包格子，腾出主背包空间 |
| **关键前提（新版必读）** | **板子 / 符咒必须放进护符背包才生效**——只放在普通主背包里是**不生效**的。回答「板子/符咒为什么没效果 / 没生效」类问题时先确认这一点 |
| 怎么用 | 两种开启方式：① 玩家背包旁边的按钮里有「**打开符咒背包**」按钮；② 在设置里绑定**快捷键**打开。护符背包由插件生成，是玩家背包**之外**的独立背包。打开后用新增的护符区放/取护符；护符栏的可用类型由 `charminvtypes` 表定义（加载日志可见 `Custom table ready: d2rloader/charm-inv/charminv (RotW, 1 rows x 66 bytes)`） |
| 关联插件 | `d2rl-celestialrayone-charm-dedup.dll`（CelestialRayOne）负责护符去重/叠加规则，两者常一起用 |
| 注意 | 它是 mod 级插件 + 自定义数据表，**换 ESR 版本后要同步更新 mpq**，否则表结构不匹配会不生效或报错 |

### 2.3 Loot Filter 掉落过滤器

> 标题补充：CelestialRayOne

> 2026-12-06 补充。它不是"一个 DLL + 一份 toml"那么简单，而是**加载器插件 + JSON 规则包 + 官方指南**三件套；发布包 `插件过滤器规则.zip` 只含规则包，不含 DLL。

| 项 | 内容 |
|---|---|
| 文件 | 插件：`Mods\Eastern_Sun_Resurrected\d2rloader\plugins\d2rl-celestialrayone-loot-filter.dll`（**mod 级**，`d2rloader\plugins` 下那是全局级）<br>配置：`Mods\Eastern_Sun_Resurrected\d2rloader\config\celestialrayone.loot-filter.toml`<br>日志：`Mods\Eastern_Sun_Resurrected\d2rloader\logs\celestialrayone.loot-filter.log` |
| 有什么用 | D2RLAN 风格 JSON 掉落过滤器：按物品代码、类型、词缀、孔数、品质等条件，给地面物品改名、改标签底色/边框、发聊天提示、播音效、画小地图图标和掉落光柱，或整条隐藏。**一条规则出错只关掉该条，其余照常工作** |
| 规则放哪 | 模组自带（基准=游戏安装目录）：`Mods\Eastern_Sun_Resurrected\LootFilters\`（`esr-default-filter.json` 302 条 / 4 级 / 默认 3 级，另有官方指南 `ESR Loot Filter Guide.pdf`）<br>玩家自己的（基准=用户主目录）：`Saved Games\Diablo II Resurrected\mods\Eastern_Sun_Resurrected\LootFilters\`（本机的 `sully.json` 在这里） |
| 怎么装 | 把发布包里的 `LootFilters` **整个文件夹**解压到上述玩家存档 mod 目录（与 `Settings.json` 同级）。`selection.json` 决定启用哪份规则；**游戏运行中改动规则或选择会立即生效** |
| 怎么激活 | ① ESR 启动器的 **Loot Filter** 页选规则和等级（它负责写 `selection.json`）；② 没有启动器时，在 toml 设 `default_filter = "esr-default-filter.json"`（**文件名带扩展名**），玩家未选定前一直用它；③ 手改 `selection.json` 的 `activeFilter`：`shipped:<文件>` = 模组目录、`user:<文件>` = 玩家目录、`none` = 关闭 |
| 游戏内切换 | **选项 → 控制 → Loot Filter** 绑键（**默认无键**）：`Next Filter Level` 逐级切换并播报；`Show Hidden Items` 临时显示被隐藏标签，再按一次还原。游戏自带掉落过滤器关闭时也会显示全部标签并使隐藏物可拾取 |
| 控制台 | **`lootfilter`** 显示当前规则、等级、各功能钩子状态、规则数与问题数；**`lootfilter reload`** 重新读取 `selection.json` 和规则文件 |
| 隐藏规则 | 被隐藏的地面物品没有标签，且鼠标/手柄都无法悬停、指向、拾取；**金币例外**（自动拾取）。只有地面物品会被隐藏。`Show Hidden Items` 或关掉游戏自带过滤器可恢复 |

**本机当前状态（2026-12-06 复核）**


#### 2.3 Loot Filter 掉落过滤器（表2）

| 项 | 值 |
|---|---|
| 启用规则 | `user:sully.json` = "Sully 东日掉落过滤器（简中）带属性百分比过滤" · 作者 kahaik |
| 等级 | **4 = 极严格－终局地图**（其余：1 开荒 / 2 严格－噩梦 / 3 很严格－地狱（进图前）） |
| 规则规模 | 354 条；其中聊天提示 111、改名 106、标签边框 124、标签底色 94、隐藏 45、图标 2、掉落光 2 |
| 声音 | `selection.json` 里 `playSounds: true`、`chatNotifications: true`；规则引用 8 个 mp3（gong / map / mid / mythical / other / t5_map / tink / unique） |
| 发布包原话 | **"这玩意有提示音，容易被吓到"**。关声音：把 `playSounds` 改 `false`（或启动器 Play sounds 开关）；音量由 toml 的 `file_sound_volume`（默认 80）与规则 `soundVolume` 叠加 |

**规则语法速查**（摘自官方 14 页指南；完整版见 `Mods\Eastern_Sun_Resurrected\LootFilters\ESR Loot Filter Guide.pdf`）

- **文件骨架**：`formatVersion: 1` + `title/author/version/description` + `filterLevels[{id,name}]` + `defaultLevel` + 可选 `soundVolume` / `notifications` / `qualityColors` / `styles` / `rules`；允许 `//` 注释。
- **匹配顺序**：一条规则内所有条件 **AND**，一个列表内是 **OR**；自上而下逐条执行，后条覆盖前条的改名/底色/边框/图标/掉落光，聊天提示与音效**累加**；`hide: true` 立即终止后续规则；`hideIfOtherConditionsFail` 用于"只显示带孔的这种底材"这类需求。
- **常用条件**：`itemCodes` / `excludeItemCodes`、`itemTypes` / `excludeItemTypes`（含父类型）、`quality`、`baseTier`、`itemLevel`、`sockets` / `maxSockets`、`isFullySocketed` / `isEthereal` / `isIdentified` / `isRuneword`、`uniqueOrSetIds`、`itemStats` / `itemStatsAnyOf`、`playerStats` / `playerStatsAnyOf`、`location`（默认 `onGround`）、`difficulty`、`areas`、`activeInLevels`。
- **数值写法**：单值 `5`、数组 `[1,2]`、范围 `{"min":3,"max":5}`；属性检查 `{"stat":"item_numsockets","param":0,"op":">=","value":2}`，`op` 支持 `== != > >= < <= between`（默认 `>=`）。
- **常用动作**：`hide`、`hideIfOtherConditionsFail`、`replaceName` / `namePrefix` / `nameSuffix`（`{name}` = 游戏原名）、`labelBackground [r,g,b,a]`、`labelBorder {color,width}`、`chatMessage` / `chatMessageWhenHidden`、`notify`、`sound`、`soundVolume`、`icon {iconName,iconSize,color}`、`droplight {color}`（或 `{}` 用白光）、`useStyle`。
- **文本**：`{name}`、`{string:KEY}`（游戏内翻译串，如 `{string:r01}`）、`ÿc0`~`ÿcV` 颜色码；多语言可写成 `{"zhCN":"…","enUS":"…"}`，缺语言回退 enUS。**D2RLAN 的 `{red}` 一类标签不支持**。
- **styles** 只放动作，由规则的 `useStyle` 引用；规则自身动作优先于 style。

**已知坑（本机相关）**

1. 本机玩家规则目录里的音效文件夹叫 **`soundssss`**，而插件按指南找 **`sounds`**；模组自带目录里是正确拼写。若提示音不响，先核对目录名——插件日志会记录找不到的声音/图标文件（缺文件的那条规则仍生效）。
2. **MapSense 占用了小地图单位绘制钩子**，按官方指南，此时过滤器图标（`.sprite`）不会显示，日志会写明；标签/聊天/音效/品质颜色不受影响。本机的 `d2rl-ruffneckk-mapsense.dll` 正是这个情况。
3. 小地图图标与掉落光柱**仅 HD 图形模式有效**，旧图形模式没有。掉落光柱还依赖 mod 的 `overlay.txt` 中有名为 `droplight` 的循环行，以及 mod 数据目录里的 `fx_horadric_light.particles`；缺任一项都会在日志中说明原因。
4. 颜色码 `ÿcN`~`ÿcV` 在 ESR 的 color-codes-2x-letters 补丁下与原生 3.3 的字母映射不同；跨 mod 写规则要按目标 mod 对照。
5. D2RLoader 版本不匹配时，插件会逐功能检查代码并关掉不匹配项，其余继续工作，具体关了什么看日志。排查可先把 toml 的 `debug_log` 改 `true`，逐条记录物品判定结果与规则命中原因。

---

## 3. 已停用（去掉 `.dll`）与非插件文件

### 3.1 停用插件（改回 `.dll` 即可启用）

| 文件 | 名称 / 版本 | 有什么用 | 为什么停着 |
|---|---|---|---|
| `d2rl-stash-search` | Stash Search (ESR 适配层) 1.10.18-esr2 | 官方属性文本搜索（hook 官方原版匹配函数） | **与 `stash-page-grid` 搜索框抢键**；属性搜索已由 page-grid 自建实现。换回它须先把 page-grid 的 `search_enabled=false` |
| `aaa-i-hate-tomls` | I Hate TOMLs 1.1.0 | 游戏内窗口列出运行中插件及其设置 | 排查用，平时关 |
| `d2rl-buff-list-text` | Buff 文本列表 1.8.0 | 用文字列表替代 buff 图标 + 倒计时 | 与 Buff HUD 功能重叠 |
| `d2rl-inventory-slots` | Inventory Slots 1.0.4 | 背包外挂槽位（方块/书/钥匙） | 与护身符背包功能重叠 |
| `d2rl-item-spawner` | Item Spawner 2.0.4 | 作弊生成物品（ImGui 面板 + 控制台 `si`） | 平时关 |
| `statbook` | 属性书 0.1.2 | 角色面板属性书（主题属性页 + 全部属性搜索） | 按需开 |
| `Ultrawide` | Ultrawide | 超宽屏适配 | 按需开 |

### 3.2 非插件文件

| 文件 | 作用 |
|---|---|
| `d2rl-stash-search.backend.bin` | Stash Search 官方原版本体（适配层 `LoadLibraryExW` 加载，**不可改名/改字节**，适配层校验 SHA256） |
| `RuffnecKkMapSenseMapgen.exe` | MapSense 地图生成工具（独立进程） |
| `mu_strings.json`、`buff-list-text.position.txt` | 运行期数据/位置记忆 |
| `d2rl-auto-organize.mpq`、`d2rl-buffhud.mpq`、`d2rl-gold-pet.mpq`、`d2rl-item-quality-backgrounds.mpq`、`d2rl-ruffneckk-mass-identify.mpq`、`d2rl-stash-search.mpq` | 插件数据（sizes/names/layout 等） |

---

## 4. 本机踩过的坑（维护必读）

1. **游戏 build 必须与 mod/loader 对齐**：`d2rloader\data\compiler\3.3.0\manifest.json` 写死 `gameBuild: 93847`；不一致会 `no valid snapshot` → 每次启动全量重编 TXT，并伴随技能串断言与按 RVA 装钩失败。正常标志是日志里出现 `[SNAPSHOT] Validated the current base compiler snapshot.`
2. **插件目录不留备份残留**：旧版一律放工作区快照（`插件/<插件名>/<版本>/`）。
3. **两个搜索框不要同时开**（`d2rl-stash-search` 与 `stash-page-grid.search_enabled`）。
4. **`editNativeItem` 对待本机仓库句柄返回 `Busy(6)`**，随后引擎断言 `UnitGetType(hItem)==UNIT_ITEM` 崩 —— 取原生物品指针不要走这条。
5. **ABI 4 不是万能钥匙**：page-grid 整包 ABI3→ABI4（0.5.53~0.5.58）换来崩溃，已回滚 ABI3。
6. **MapSense 日志不含逐单位信息**（`monster pipeline` / `objects/labels` 只进游戏内诊断面板）。
7. **本地构建 MapSense**：先 `vcvars64.bat`；用项目自带 cmake 全路径；目标名 `ruffneckk_mapsense`；全量构建会挂在 `plugins/mass-identify/src/plugin.cpp:186`（cp936，缺 `/utf-8`），与本任务无关。

---

## 5. 更新插件时的检查清单

- [ ] 是否覆盖了本机自建/改过的两个文件（`stash-page-grid.dll`、`d2rl-ruffneckk-mapsense.dll`）？覆盖前先导出到工作区
- [ ] mod 级插件（Wiki / 护身符背包 / Loot Filter）是否 **dll 与数据目录/mpq 同步更新**
- [ ] Loot Filter 升级后：`selection.json` 的 `activeFilter` 与等级是否仍指向预期规则；玩家规则目录的音效文件夹名是否为 `sounds`；新规则引用的图标/音效是否都在包里
- [ ] 是否需要同步 `.mpq` 数据目录（sizes/names/layout）
- [ ] 启动后看 `logs\d2rloader.log`：有无 `could not be loaded`；`[PLUGIN]` 清单里目标插件版本是否变化
- [ ] 每个插件自述日志在 `logs\<plugin-id>.log`（"插件自己 return false" 的真话只写在这里）

## 6. 工程索引

| 目标 | 路径 |
|---|---|
| page-grid 变更与修复总结 | `插件\stash-page-grid\项目变更与修复总结-2026-12-05.md` |
| page-grid 版本快照 | `插件\stash-page-grid\{0.5.51, 0.5.60~0.5.63, probe1~6}` |
| MapSense 源码/构建 | `插件\_工作区\ruffneckk-suite\{src,build}`（构建时分别以 ASCII 门牌 `rfsuite` / `rfsuite_build` 挂载到这两个相对路径，避免 MSVC 因非 ASCII 路径截断） |
| MapSense 改动与回滚 | `插件\mapsense-extras\设计-哥布林与邪恶翁标记.md`、`原版-2.2.12\` |
| 词条搜索逆向资料 | `插件\分析-stash-search\` |
| 通用工具链 | `插件\_工具链\{toolchain,scripts,dist,patches,backup}` |
| Wiki 插件本体与说明 | 相对**游戏安装目录**：`Mods\Eastern_Sun_Resurrected\d2rloader\plugins\esr-wiki-overlay\README.md`（此项基准为游戏根，表内其余项基准为工程根） |
| Loot Filter 官方指南（14 页） | 相对**游戏安装目录**：`Mods\Eastern_Sun_Resurrected\LootFilters\ESR Loot Filter Guide.pdf`；规则样例 `esr-default-filter.json` 同目录 |
| Loot Filter 玩家规则 | 相对**用户主目录**：`Saved Games\Diablo II Resurrected\mods\Eastern_Sun_Resurrected\LootFilters\` |
