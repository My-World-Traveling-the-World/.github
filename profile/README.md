<div align="center">

# 🌏 云游四海 · PlainCraft

### My World - Traveling the World

**面向 Minecraft `1.21.1`（Fabric）的世界生成、宏观地形工程、玩法联动与性能稳定性模组生态**

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-green?style=flat-square)
![Loader](https://img.shields.io/badge/Fabric%20Loader-%3E%3D0.16.10-blue?style=flat-square)
![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/Worldgen-Strict%20Serial-purple?style=flat-square)

[生态全景](#-模组生态全景) · [正式模组](#-正式模组列表) · [世界生成架构](#️-世界生成架构) · [联动关系](#-模组联动关系图) · [开发者 API](#-开发者-api) · [参与开发](#-参与开发)

</div>

---

## 🌏 云游四海项目介绍

**云游四海（PlainCraft）** 是一套围绕 **Minecraft 1.21.1 Fabric** 构建的长线整合生态与自研模组集合。生态以**宏观世界生成秩序**为核心——让自然流域（溪流、河流、湖泊）、绵延山脊的万里长城、连接聚落的路网与桥隧，以及圣域/巨城地标在同一张主世界地形上**按序协同生成、互不冲突**；同时提供围绕开放世界长途探索的地图叠图、季节过渡、商业集市、性能调度、并发安全与本地化兼容组件。

---

## 🎯 项目理念

1. **严格世界生成秩序**：水系先行、长城依山避水、道路于施工期校验水文与墙体保护——绝不为追求启动速度而牺牲地形逻辑一致性。
2. **契约先行，零脆性耦合**：通过独立的公共世界生成 API（`PlainCraft-Worldgen-API` / `roadweaver_api`）解耦就绪广播、负载让路、结构预留与远景几何预览，取代易在版本升级时静默失效的反射硬耦合。
3. **主世界隔离与存盘安全**：核心世界生成状态绑定独立世界实例与 `RandomState`，严格隔离下界与末地；使用 WAL 日志、原子写盘与玩家编辑墓碑，保护玩家建筑与存档一致性。
4. **诚实文档与工程可维护**：清晰区分「✅ 已实现」「🧪 实验性」「🚧 开发中」「📋 计划中」「⚠️ 已知限制」，不夸大尚未接通的预留能力。

---

## 🧩 模组生态全景

云游四海生态按职责分为五大层级：

| 层级 | 定位 | 代表项目 |
| --- | --- | --- |
| **1. 公共契约层** | 零 Mixin、零游戏逻辑的独立前置接口 | `PlainCraft-Worldgen-API`（`roadweaver_api`） |
| **2. 宏观地形三部曲** | 主世界水系、长城与路网的严格串行生成 | `Streams-Reflowing` → `PlainCraft-Great-Wall` → `Roadweaver-Remastered` |
| **3. 圣域与地标** | 大型预设快照、Voxy LOD 注入与懒加载巨树 | `PlainCraft-Golden-Erdtree-Sanctuary`、`PlainCraft-Holy-Name-City`、`PlainCraft-Erdtree-Sapling` |
| **4. 调度与加速套件** | 预生成、硬件调优、高速巡航、OpenCL 与高度扩展 | `PlainCraft-Chunky-AutoGen`、`PlainCraft-AutoTune`、`PlainCraft-HyperSpeed-LOD-Cruise` 等 |
| **5. 玩法、表现与稳定性** | 沉浸进食、集市、季节过渡、音频/输入/容器防护与汉化 | `ImmersiveEating-fabric1.21.1`、`SeasonBlend`、`trade_post` 及各兼容补丁 |

---

## 📦 正式模组列表

### 公开核心与玩法仓库

| 模组 | Mod ID | 主要功能 | 当前版本 | 仓库 | 文档 |
| --- | --- | --- | --- | --- | --- |
| 🔌 **公共世界生成 API** | `roadweaver_api` | 就绪广播、结构预留、负载信号、远景几何与道路叠图契约 | `1.3.0` | [PlainCraft-Worldgen-API](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-API) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-API/blob/main/docs/README.md) |
| 🌊 **河流重流** | `streamsreflowing` | 流域板块水系、瀑布湖泊、开局预热与 `RiverPlanApi` | `2.12.8-fix19` | [Streams-Reflowing](https://github.com/My-World-Traveling-the-World/Streams-Reflowing) | [文档中心](https://github.com/My-World-Traveling-the-World/Streams-Reflowing/blob/main/docs/README.md) |
| 🏯 **万里长城** | `plaincraft_great_wall` | 地形感知长城选线、5 类模板建筑、烽火台 WAL、夜巡驻军与 FTB 任务接口 | `0.7.156-api-standardization` | [PlainCraft-Great-Wall](https://github.com/My-World-Traveling-the-World/PlainCraft-Great-Wall) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Great-Wall/blob/main/docs/README.md) |
| 🛤️ **道路重制版** | `roadweaver` | 测地线拓扑、Finsler+弹性带选线、桥隧涵洞、H 地图、J 键 3D 编辑器 | `2.3.1-1.21.1-plaincraft-direct-core.0.9.321` | [Roadweaver-Remastered](https://github.com/My-World-Traveling-the-World/Roadweaver-Remastered) | [文档中心](https://github.com/My-World-Traveling-the-World/Roadweaver-Remastered/blob/main/docs/README.md) |
| 🍖 **万象沉浸式进食** | `food` | 18 种菜肴第一人称 GeckoLib 进食动画、关键帧音效与镜头晃动 | `1.3.1-fabric-1.21.1` | [ImmersiveEating-fabric1.21.1](https://github.com/My-World-Traveling-the-World/ImmersiveEating-fabric1.21.1) | [移植说明](https://github.com/My-World-Traveling-the-World/ImmersiveEating-fabric1.21.1/blob/main/PORT-NOTES.md) |
| 🍂 **季节平滑过渡** | `seasonblend` | 配合 HomeostaticSeasons 实现植被水体逐圈平滑渐变与四季转场演出 | `0.1.0` | [SeasonBlend](https://github.com/My-World-Traveling-the-World/SeasonBlend) | [README](https://github.com/My-World-Traveling-the-World/SeasonBlend/blob/main/README.md) |
| 🏪 **村庄集市** | `tradepost` | 按村动态定价、收购、汇兑、捐赠与秘宝交易系统 | `0.2.1` | [trade_post](https://github.com/My-World-Traveling-the-World/trade_post) | [README](https://github.com/My-World-Traveling-the-World/trade_post/blob/main/README.md) |
| 🗺️ **道路 Diorama 叠图（独立兼容包）** | — | 在 Diorama 全屏地图叠加显示 RoadWeaver 3D 路线（⚠️ 该能力现已内置整合至新版道路主仓库） | `独立历史兼容包` | [PlainCraft-Roadweaver-Diorama-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-Roadweaver-Diorama-Compat) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Roadweaver-Diorama-Compat/blob/main/README.md) |

### 私有生态配套仓库（组织内部维护）

<details>
<summary>点击展开 36 个私有自研配套、优化、兼容与归档仓库索引</summary>

#### 圣域、巨城与奇观（3 项）
- `PlainCraft-Golden-Erdtree-Sanctuary`（`plaincraft_erdtree_sanctuary` `0.7.18`）：黄金树圣域快照重定位、Voxy LOD 注入、和平区与 4 档群系。
- `PlainCraft-Holy-Name-City`（`ac_nailong_1` `0.2.5`）：圣名之城快照重定位、延迟合并写入 Voxy LOD，自动避让黄金树圣域。
- `PlainCraft-Erdtree-Sapling`（`plaincraft_erdtree_sapling` `1.5.0`）：创造模式黄金树苗、`erdtree_chunked_v1.idx` 分块流式放置与 Chunky 桥接。

#### 调度、地形、OpenCL 与世界生成扩展（14 项）
- `PlainCraft-Chunky-AutoGen`（`0.7.47-chunky-runtime`）：Chunky 自动预生成、昼夜冻结与负载协同。
- `PlainCraft-AutoTune`（`0.1.31-honest-version`）：按硬件与运行状态动态调优线程、视距与区块预算。
- `PlainCraft-HyperSpeed-LOD-Cruise`（`0.2.4-honest-version`）：高速飞行时动态协调真实区块、LOD 渲染与河流任务。
- `PlainCraft-Worldgen-Config-Menu`（`0.2.0-local`）：统一创建世界页面地形配置按钮与菜单聚合。
- `PlainCraft-Pack-Bootstrap`（`0.4.0-photon-profile-v4`）：启动早期安装与更新 MineMenu、Photon 默认配置。
- `PlainCraft-Height-6000-Patch`（`0.1.0`）：实验性扩展世界建造高度并适配 Tectonic 高度配置。
- `PlainCraft-Lithostitched-C2ME-OpenCL-Compat`（`0.1.1-c2me027`）：Lithostitched 噪声节点的 C2ME OpenCL 发射器适配。
- `PlainCraft-Lithostitched-Biome-Optimizer`（`0.1.6.5-local`）：Lithostitched / TerraBlender 群系解析缓存与 OpenCL 气候桥接。
- `PlainCraft-Integrated-GPU-OpenCL-Compat`（`0.2.0-local`）：C2ME OpenCL 物理显卡优先级与核显放行策略。
- `PlainCraft-Twilight-Teleport-Intent-Filter`（`0.2.4-local`）：真实传送识别、目的地预载入与过场保护。
- `PlainCraft-Blocking-Chunk-Call-Safety`（`0.1.1-log-rate-limit`）：减少 Tide、Lithium 与容器邻接查询的阻塞区块读取。
- `PlainCraft-Exploration-Map-NoStall`（`0.1.0-local`）：跳过探索地图初始群系预览避免主线程卡顿。
- `PlainCraft-Towns-Towers-C2ME-Compat`（`0.1.0-local`）：修正 Towns and Towers 数据包草丛放置跨区块写入问题。
- `PlainCraft-Trek-Structure-Optimizer`（`0.1.2-local`）：提前剪枝空 Trek 结构起点并修正岛屿结构高度。

#### 客户端、稳定性、音频、ASM 补丁与汉化（16 项）
- `PlainCraft-C2ME-Runtime-QoS`：C2ME 0.4.0-alpha.0.27 运行期并发限流与 AVX2 保护的 ASM 字节码补丁。
- `PlainCraft-JECharacters-Threadsafe-Patch`：JECharacters 文本转换多线程递归状态保护的 ASM 补丁。
- `PlainCraft-Exposure-Lightroom-Crash-Fix`：Exposure 暗房快速切换照片负下标崩溃修复的 ASM 补丁。
- `PlainCraft-IPLA-LayingItem-Guard`：IPLA 地面物品方块的跨模组方块实体误转型修复 ASM 补丁。
- `PlainCraft-Adorable-Hamster-Food-Stack-Fix`（`0.1.0-local`）：统一仓鼠食物组件修复同种食物无法堆叠。
- `PlainCraft-Client-Input-Safety`（`0.1.4`）：防护无效 GLFW 按键、粒子纹理缺失与空摄像机崩溃。
- `PlainCraft-E33Chat-Foreground-Compat`（`1.0.3-e33chat24x`）：修复 E33 聊天气泡与原版按钮前景重复绘制。
- `PlainCraft-FriendsAndFoes-Stability`（`0.1.0-local`）：跳过铜傀儡缺失关键帧动画避免崩溃。
- `PlainCraft-Pocket-Repose-Stability`（`0.1.3-pocket-repose-1.5.4`）：修复 Pocket Repose 容器坏槽位越界与阻塞区块读取。
- `PlainCraft-Refined-Buckets-Frog-Model-Fix`（`0.1.0-local`）：内置资源包修复 Refined Buckets 青蛙桶模型。
- `PlainCraft-SoundEngine-Concurrency-Guard`（`0.1.0-soundengine-concurrency-guard`）：声音引擎线程编组与遍历快照护栏。
- `PlainCraft-Spark-Config-Menu`（`0.2.0-local`）：Spark 后台自动采样控制与配置界面。
- `PlainCraft-VoiceChat-Auth-Retry`（`0.1.0-local`）：EasyAuth 登录后自动重试 Simple Voice Chat 握手。
- `PlainCraft-Voxy-HomeostaticSeasons-Compat`（`0.2.0-local`，产物名 `plaincraft-voxy-compat`）：Voxy 维度切换释放与可选季节色兼容。
- `PlainCraft-Localization-Fixes`（`0.2.0-local`）：整合包进度文本与 Atmospheric Fauna 简繁中文本地化。
- `PlainCraft-Menu-Localization`（`0.1.6-local`）：配置菜单与硬编码界面的中文汉化补丁。

#### 归档历史补丁（3 项，当前整合包未启用）
- `PlainCraft-TaCZ-Gunsmith-Render-Safety`（`0.1.0-local`）：TaCZ 枪械工作台空材料标签渲染安全补丁。
- `PlainCraft-TaCZ-Pack-Upgrader`（`0.1.0-local`）：旧版 TaCZ 枪包标签、配方与价格转换工具。
- `PlainCraft-Wings-TaCZ-Punchy-Render-Compat`（`0.1.0-local`）：旧 TaCZ + Punchy 2.7d 渲染补丁与未接线的 Wings 跨维度恢复源码存档。

</details>

---

## 🔧 公共基础库与 🔌 开发者 API

所有跨模组世界生成契约均托管在独立的零侵入前置库 **[PlainCraft-Worldgen-API](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-API)**（Mod ID: `roadweaver_api`，当前版本 `1.3.0`，MIT 协议）：

| 模块 / 契约 | 所属仓库 | 核心接口 | 说明 |
| --- | --- | --- | --- |
| **公共世界生成 API** | `PlainCraft-Worldgen-API` | `RoadWeaverApi`、`RoadNetworkApi`、`StructureReservationApi`、`PlanningLifecycleApi`、`PlanningReadinessApi`、`RiverReadinessApi` / `RiverReadinessBroadcast`、`GreatWallReadinessRegistry` / `Api`、`ChunkyRuntimeRegistry` / `Api`、`CruiseSignalsRegistry` / `Api`、`RoadLoadSignalsRegistry`、`StreamsThreadControl`、`WorldgenPreviewApi`、`RoadOverlayApi` | 含 3 个包共 27 个公开类型；无 Maven 仓库，通过本地契约 JAR（`contractJar` / `devModJar` / `contractIntermediaryJar`）接入 |
| **河流规划只读契约** | `Streams-Reflowing` | `dev.streamsreflowing.api.RiverPlanApi` (`VERSION = 1`) | 零 MC 依赖契约 JAR（`planContractJar` → `streams-plan-api.jar`），提供 `startup()`、`open()`、`column()`、`lake()`、`platesNear()`、`macroWaterScope()` |
| **长城对外接口** | `PlainCraft-Great-Wall` | `local.plaincraft.greatwall.api.WallBeaconApi`、`WallRoadApi` | 通过 `interopJar` 产出 `plaincraft-great-wall-interop.jar`，供 FTB Quests 任务与道路施工/校验查重 |

> [!NOTE]
> 长城侧 `NegotiatedGateService` / `WallArchBackfill`（门洞协商）与道路侧规划期避让目前仍为未对接的规划任务（`L02`），当前合装中道路仅在施工、地形混合与终态校验阶段查询 `WallRoadApi` 并在墙脚停止。

---

## 🏗️ 世界生成架构

当 **河流（Streams Reflowing）**、**万里长城（PlainCraft Great Wall）** 与 **道路（RoadWeaver Remastered）** 同装开启新世界时，三者在服务端 `MinecraftServer` 启动阶段严格**串行**执行，**绝不并行抢跑**：

```mermaid
flowchart TD
    A["创建或加载主世界"] --> B["1. Streams Reflowing\n(createLevels / prepareLevels, priority 900)"]
    B --> C{"RiverStartupReadiness\n结果门"}
    C -- "COMPLETE / DISABLED" --> D["RiverReadinessBroadcast 广播就绪"]
    C -- "FAILED / STOPPED" --> E["门控阻断: 下游拒绝对残缺水系规划"]
    D --> F["2. PlainCraft Great Wall\n(prepareLevels, priority 950)"]
    F --> G["查询 RiverPlanApi.open() 冻结宏观水文\n完成选线、精采与 4 段预热窗口编译"]
    G --> H{"WallRoadGuard 恢复完整\n且非终态失败?"}
    H -- "是" --> I["PrewarmProgress.finish(true)\n向 GreatWallReadinessRegistry 宣告就绪"]
    H -- "否" --> J["PrewarmProgress.finish(false)\n阻断道路开局启动"]
    I --> K["3. RoadWeaver Remastered\n(prepareLevels HEAD)"]
    K --> L["RoadStartupGate 轮询河流与长城就绪\n查询 RiverPlanApi 规划路网与桥梁\n施工与校验阶段查询 WallRoadApi"]
    L --> M["世界进入正常运行"]
```

---

## 🔗 模组联动关系图

```mermaid
flowchart LR
    API["PlainCraft-Worldgen-API\n(roadweaver_api 1.3.0)"]
    SR["Streams-Reflowing\n(河流重流)"]
    GW["PlainCraft-Great-Wall\n(万里长城)"]
    RW["Roadweaver-Remastered\n(道路重制版)"]
    CA["PlainCraft-Chunky-AutoGen\n(预生成调度)"]
    AT["PlainCraft-AutoTune\n(硬件调优)"]
    HS["PlainCraft-HyperSpeed-LOD-Cruise\n(高速巡航)"]
    TP["PlainCraft-Twilight-Teleport-Intent-Filter\n(传送防抖)"]
    ES["PlainCraft-Golden-Erdtree-Sanctuary\n(黄金树圣域)"]
    HC["PlainCraft-Holy-Name-City\n(圣名之城)"]
    FTB["FTB Quests\n(自定义任务)"]

    API --> SR
    API --> GW
    API --> RW
    API --> CA
    API --> HS
    API --> TP

    SR -- "RiverReadinessApi + RiverPlanApi" --> GW
    SR -- "RiverPlanApi + StreamsThreadControl" --> RW
    GW -- "WallRoadApi (施工与校验) + GreatWallReadiness" --> RW
    GW -- "WallBeaconApi (beacon_count / beacon_specific)" --> FTB
    ES -. "反射布局避让 (2600 格)" .-> GW
    ES -. "距离与方位角避让 (>=5000 / 90°)" .-> HC
    CA -- "RoadLoadSignals + ChunkyRuntime" --> RW
    CA -- "ChunkyRuntimeApi" --> AT
    HS -- "CruiseSignals + RoadLoadSignals" --> RW
    HS -. "Mixin/反射流控" .-> SR
    TP -- "RoadLoadSignals (TELEPORT)" --> RW
```

---

## 📚 文档导航

- **新手与玩家**：建议从各公开仓库首页的「安装与依赖」「玩法指南」「配置说明」入手（[道路文档](https://github.com/My-World-Traveling-the-World/Roadweaver-Remastered/blob/main/docs/README.md) · [长城文档](https://github.com/My-World-Traveling-the-World/PlainCraft-Great-Wall/blob/main/docs/README.md) · [河流文档](https://github.com/My-World-Traveling-the-World/Streams-Reflowing/blob/main/docs/README.md)）。
- **整合包与服主**：重点关注 `PlainCraft-Worldgen-API` 单份安装要求、严格串行启动顺序、C2ME 版本锁定（长城需 `0.4.0-alpha.0.27+1.21.1`）及配置哈希冻结机制。
- **开发者与联动作者**：先阅读 [PlainCraft-Worldgen-API 文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-API/blob/main/docs/README.md) 与 [API 参考](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-API/blob/main/docs/api/reference.md)，再查阅 [Rivers RiverPlanApi](https://github.com/My-World-Traveling-the-World/Streams-Reflowing/blob/main/docs/api/README.md) 与 [Great Wall API](https://github.com/My-World-Traveling-the-World/PlainCraft-Great-Wall/blob/main/docs/api/README.md)。

---

## 🗺️ 项目发展方向

1. **世界生成深化**：推进长城超出首轮 4 段预热窗口的远端续建（`W21`）、道路规划级长城避让与城门协商对接（`L02`/`W26`）、高海拔长坡实机复测（`A104`）。
2. **构建与体验完善**：补齐道路 `modmenu` 配置入口、统一河流与长城可移植构建输入、消除已记录的配置菜单回调/截断缺陷。
3. **跨模组实机验收**：在完整整合包与独立服务端环境下完成全链路端到端压测与冷启动稳定性验收。

---

## 🤝 参与开发与 💬 问题反馈

- 各项目统一采用 `main` 单主分支开发，提交前请遵循对应仓库的 `CONTRIBUTING.md`。
- 提交 Bug 或功能建议时，请使用仓库内置的 Issue / PR 模板，并附上 Minecraft、Fabric Loader、`roadweaver_api` 版本及完整日志（避免包含本机隐私路径或令牌）。

---

## 📜 授权及致谢

- 云游四海各项目保留各自独立的开源协议与版权声明，请在使用或再分发前务必核对对应仓库根目录的 `LICENSE`、`NOTICE` 与 `fabric.mod.json`（例如 `Streams-Reflowing` 上游为 `nicejohn` All Rights Reserved，仅内置 OpenCL 层为 MIT；`ImmersiveEating-fabric1.21.1` 代码为 GPL-3.0 而美术资产为 CC BY-NC-ND 4.0）。
- 感谢上游模组与开源生态作者：`shiroha-233`（RoadWeaver）、`nicejohn`（StreamsReflowing）、`XianYue`（ImmersiveEating）、`Countered`（settlement-roads-new）及 FabricMC / Architectury / C2ME / Voxy / Diorama 社区。
