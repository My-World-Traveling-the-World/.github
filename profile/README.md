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

**云游四海（PlainCraft）** 是一套围绕 **Minecraft 1.21.1 Fabric** 构建的长线整合生态与开源自研模组集合。生态以**宏观世界生成秩序**为核心——让自然流域（溪流、河流、湖泊）、绵延山脊的万里长城、连接聚落的路网与桥隧，以及圣域/巨城地标在同一张主世界地形上**按序协同生成、互不冲突**；同时提供围绕开放世界长途探索的地图叠图、季节过渡、商业集市、性能调度、并发安全与本地化兼容组件。

---

## 🎯 项目理念

1. **严格世界生成秩序**：水系先行、长城依山避水、道路于施工期校验水文与墙体保护——绝不为追求启动速度而牺牲地形逻辑一致性。
2. **契约先行，零脆性耦合**：通过独立的公共世界生成 API（`PlainCraft-Worldgen-API` / `roadweaver_api`）解耦就绪广播、负载让路、结构预留与远景几何预览，取代易在版本升级时静默失效的反射硬耦合。
3. **主世界隔离与存盘安全**：核心世界生成状态绑定独立世界实例与 `RandomState`，严格隔离下界与末地；使用 WAL 日志、原子写盘与玩家编辑墓碑，保护玩家建筑与存档一致性。
4. **诚实文档与工程可维护**：清晰区分「✅ 已实现」「🧪 实验性」「🚧 开发中」「📋 计划中」「⚠️ 已知限制」，不夸大尚未接通的预留能力。

---

## 🧩 模组生态全景

云游四海生态按职责分为五大层级（组织内全部 **44 个模组/组件仓库**均已公开展示）：

| 层级 | 定位 | 代表项目 |
| --- | --- | --- |
| **1. 公共契约层** | 零 Mixin、零游戏逻辑的独立前置接口 | `PlainCraft-Worldgen-API`（`roadweaver_api`） |
| **2. 宏观地形三部曲** | 主世界水系、长城与路网的严格串行生成 | `Streams-Reflowing` → `PlainCraft-Great-Wall` → `Roadweaver-Remastered` |
| **3. 圣域与地标** | 大型预设快照、Voxy LOD 注入与懒加载巨树 | `PlainCraft-Golden-Erdtree-Sanctuary`、`PlainCraft-Holy-Name-City`、`PlainCraft-Erdtree-Sapling` |
| **4. 调度与加速套件** | 预生成、硬件调优、高速巡航、OpenCL 与高度扩展 | `PlainCraft-Chunky-AutoGen`、`PlainCraft-AutoTune`、`PlainCraft-HyperSpeed-LOD-Cruise` 等 |
| **5. 玩法、表现与稳定性** | 沉浸进食、集市、季节过渡、音频/输入/容器防护与汉化 | `ImmersiveEating-fabric1.21.1`、`SeasonBlend`、`trade_post` 及各兼容补丁 |

---

## 📦 正式模组列表

### 核心世界生成、基础库与玩法模组

| 模组 | Mod ID | 主要功能 | 当前版本 | 仓库 | 文档 |
| --- | --- | --- | --- | --- | --- |
| 🔌 **公共世界生成 API** | `roadweaver_api` | 就绪广播、结构预留、负载信号、远景几何与道路叠图契约 | `1.3.0` | [PlainCraft-Worldgen-API](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-API) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-API/blob/main/docs/README.md) |
| 🌊 **河流重流** | `streamsreflowing` | 流域板块水系、瀑布湖泊、开局预热与 `RiverPlanApi` | `2.12.8-fix19` | [Streams-Reflowing](https://github.com/My-World-Traveling-the-World/Streams-Reflowing) | [文档中心](https://github.com/My-World-Traveling-the-World/Streams-Reflowing/blob/main/docs/README.md) |
| 🏯 **万里长城** | `plaincraft_great_wall` | 地形感知长城选线、5 类模板建筑、烽火台 WAL、夜巡驻军与 FTB 任务接口 | `0.7.156-api-standardization` | [PlainCraft-Great-Wall](https://github.com/My-World-Traveling-the-World/PlainCraft-Great-Wall) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Great-Wall/blob/main/docs/README.md) |
| 🛤️ **道路重制版** | `roadweaver` | 测地线拓扑、Finsler+弹性带选线、桥隧涵洞、H 地图、J 键 3D 编辑器 | `2.3.1-1.21.1-plaincraft-direct-core.0.9.321` | [Roadweaver-Remastered](https://github.com/My-World-Traveling-the-World/Roadweaver-Remastered) | [文档中心](https://github.com/My-World-Traveling-the-World/Roadweaver-Remastered/blob/main/docs/README.md) |
| 🌳 **黄金树圣域** | `plaincraft_erdtree_sanctuary` | `.mca` 快照与 Voxy LOD 二进制快速重定位、4 档群系、和平区与树苗退路 | `0.7.18` | [PlainCraft-Golden-Erdtree-Sanctuary](https://github.com/My-World-Traveling-the-World/PlainCraft-Golden-Erdtree-Sanctuary) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Golden-Erdtree-Sanctuary/blob/main/docs/README.md) |
| 🏛️ **圣名之城** | `ac_nailong_1` | 城市 `.mca` 快照重定位、延迟合并写入 Voxy LOD，自动避让黄金树圣域 | `0.2.5` | [PlainCraft-Holy-Name-City](https://github.com/My-World-Traveling-the-World/PlainCraft-Holy-Name-City) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Holy-Name-City/blob/main/docs/README.md) |
| 🌱 **黄金树树苗** | `plaincraft_erdtree_sapling` | 创造模式黄金树苗、`erdtree_chunked_v1.idx` 分块流式放置与 Chunky 桥接 | `1.5.0` | [PlainCraft-Erdtree-Sapling](https://github.com/My-World-Traveling-the-World/PlainCraft-Erdtree-Sapling) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Erdtree-Sapling/blob/main/docs/README.md) |
| 🍖 **万象沉浸式进食** | `food` | 18 种菜肴第一人称 GeckoLib 进食动画、关键帧音效与镜头晃动 | `1.3.1-fabric-1.21.1` | [ImmersiveEating-fabric1.21.1](https://github.com/My-World-Traveling-the-World/ImmersiveEating-fabric1.21.1) | [移植说明](https://github.com/My-World-Traveling-the-World/ImmersiveEating-fabric1.21.1/blob/main/PORT-NOTES.md) |
| 🍂 **季节平滑过渡** | `seasonblend` | 配合 HomeostaticSeasons 实现植被水体逐圈平滑渐变与四季转场演出 | `0.1.0` | [SeasonBlend](https://github.com/My-World-Traveling-the-World/SeasonBlend) | [README](https://github.com/My-World-Traveling-the-World/SeasonBlend/blob/main/README.md) |
| 🏪 **村庄集市** | `tradepost` | 按村动态定价、收购、汇兑、捐赠与秘宝交易系统 | `0.2.1` | [trade_post](https://github.com/My-World-Traveling-the-World/trade_post) | [README](https://github.com/My-World-Traveling-the-World/trade_post/blob/main/README.md) |
| 🗺️ **道路 Diorama 叠图（独立历史兼容包）** | — | 在 Diorama 全屏地图叠加显示 RoadWeaver 3D 路线（⚠️ 该能力已内置整合至 `Roadweaver-Remastered`） | `独立兼容包` | [PlainCraft-Roadweaver-Diorama-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-Roadweaver-Diorama-Compat) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Roadweaver-Diorama-Compat/blob/main/README.md) |

### 调度、地形、OpenCL 与世界生成扩展（14 项）

| 模组 | 主要功能 | 当前版本 | 仓库 | 文档 |
| --- | --- | --- | --- | --- |
| 🗺️ **Chunky 自动预生成** | 区域预生成调度、昼夜冻结与负载协同 | `0.7.47-chunky-runtime` | [PlainCraft-Chunky-AutoGen](https://github.com/My-World-Traveling-the-World/PlainCraft-Chunky-AutoGen) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Chunky-AutoGen/blob/main/docs/README.md) |
| 🎛️ **自动硬件调优** | 按硬件与负载动态调整视距、线程与预算 | `0.1.31-honest-version` | [PlainCraft-AutoTune](https://github.com/My-World-Traveling-the-World/PlainCraft-AutoTune) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-AutoTune/blob/main/docs/README.md) |
| 🚀 **高速巡航调度** | 飞行高速移动时动态协调区块、LOD 与河流采样 | `0.2.4-honest-version` | [PlainCraft-HyperSpeed-LOD-Cruise](https://github.com/My-World-Traveling-the-World/PlainCraft-HyperSpeed-LOD-Cruise) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-HyperSpeed-LOD-Cruise/blob/main/docs/README.md) |
| 🧩 **世界生成配置菜单** | 统一整理创建新世界页面的地形与调度配置入口 | `0.2.0-local` | [PlainCraft-Worldgen-Config-Menu](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-Config-Menu) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Worldgen-Config-Menu/blob/main/docs/README.md) |
| 📦 **整合包引导初始化** | `preLaunch` 早期同步 MineMenu 与 Photon 默认配置 | `0.4.0-photon-profile-v4` | [PlainCraft-Pack-Bootstrap](https://github.com/My-World-Traveling-the-World/PlainCraft-Pack-Bootstrap) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Pack-Bootstrap/blob/main/docs/README.md) |
| ⛰️ **实验性 6000 高度补丁** | 修改 `BlockPos` 位宽扩展世界高度并适配 Tectonic | `0.1.0` | [PlainCraft-Height-6000-Patch](https://github.com/My-World-Traveling-the-World/PlainCraft-Height-6000-Patch) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Height-6000-Patch/blob/main/docs/README.md) |
| ⚙️ **Lithostitched-C2ME OpenCL 兼容** | Lithostitched 噪声节点的 C2ME OpenCL 发射器适配 | `0.1.1-c2me027` | [PlainCraft-Lithostitched-C2ME-OpenCL-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-Lithostitched-C2ME-OpenCL-Compat) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Lithostitched-C2ME-OpenCL-Compat/blob/main/docs/README.md) |
| 🧭 **Lithostitched 群系优化器** | Lithostitched / TerraBlender 群系解析缓存与 OpenCL 桥接 | `0.1.6.5-local` | [PlainCraft-Lithostitched-Biome-Optimizer](https://github.com/My-World-Traveling-the-World/PlainCraft-Lithostitched-Biome-Optimizer) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Lithostitched-Biome-Optimizer/blob/main/README.md) |
| 🖥️ **OpenCL 物理显卡选择器** | 独显优先策略与特定 AMD/Intel 核显放行 | `0.2.0-local` | [PlainCraft-Integrated-GPU-OpenCL-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-Integrated-GPU-OpenCL-Compat) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Integrated-GPU-OpenCL-Compat/blob/main/README.md) |
| ✨ **传送防抖与目的地预载** | 识别真实传送意图、7×7 预载、VSS 流控挂起与过场保护 | `0.2.4-local` | [PlainCraft-Twilight-Teleport-Intent-Filter](https://github.com/My-World-Traveling-the-World/PlainCraft-Twilight-Teleport-Intent-Filter) | [文档中心](https://github.com/My-World-Traveling-the-World/PlainCraft-Twilight-Teleport-Intent-Filter/blob/main/docs/README.md) |
| 🛡️ **阻塞区块调用安全护栏** | 消除 Tide、Lithium 与容器邻接查询的阻塞区块读取 | `0.1.1-log-rate-limit` | [PlainCraft-Blocking-Chunk-Call-Safety](https://github.com/My-World-Traveling-the-World/PlainCraft-Blocking-Chunk-Call-Safety) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Blocking-Chunk-Call-Safety/blob/main/README.md) |
| 🗺️ **探索地图防卡顿** | 跳过探索地图完成时耗时的 128×128 初始群系预览 | `0.1.0-local` | [PlainCraft-Exploration-Map-NoStall](https://github.com/My-World-Traveling-the-World/PlainCraft-Exploration-Map-NoStall) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Exploration-Map-NoStall/blob/main/README.md) |
| 🏘️ **Towns and Towers C2ME 兼容** | 修正草丛装饰跨区块写入与回退问题 | `0.1.0-local` | [PlainCraft-Towns-Towers-C2ME-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-Towns-Towers-C2ME-Compat) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Towns-Towers-C2ME-Compat/blob/main/README.md) |
| 🏝️ **Trek 结构优化器** | 提前剪枝空 Trek 结构起点并修正岛屿结构高度 | `0.1.2-local` | [PlainCraft-Trek-Structure-Optimizer](https://github.com/My-World-Traveling-the-World/PlainCraft-Trek-Structure-Optimizer) | [README](https://github.com/My-World-Traveling-the-World/PlainCraft-Trek-Structure-Optimizer/blob/main/README.md) |

### 客户端、稳定性、音频、ASM 补丁与汉化（16 项）

| 模组 | 类型 | 主要功能 | 仓库 |
| --- | --- | --- | --- |
| ⚡ **C2ME 运行期 QoS** | ASM 补丁 | C2ME 0.4.0-alpha.0.27 并发动态限流与 AVX2 夹紧 | [PlainCraft-C2ME-Runtime-QoS](https://github.com/My-World-Traveling-the-World/PlainCraft-C2ME-Runtime-QoS) |
| 🔤 **JECharacters 线程安全补丁** | ASM 补丁 | `transformationStack` 改为 `ThreadLocal` 保护多线程转换 | [PlainCraft-JECharacters-Threadsafe-Patch](https://github.com/My-World-Traveling-the-World/PlainCraft-JECharacters-Threadsafe-Patch) |
| 📷 **Exposure 暗房崩溃修复** | ASM 补丁 | 修复暗房快速切换照片触发负下标越界崩溃 | [PlainCraft-Exposure-Lightroom-Crash-Fix](https://github.com/My-World-Traveling-the-World/PlainCraft-Exposure-Lightroom-Crash-Fix) |
| 🧱 **IPLA 地面物品守卫** | ASM 补丁 | 防止跨模组方块实体误转型导致崩溃 | [PlainCraft-IPLA-LayingItem-Guard](https://github.com/My-World-Traveling-the-World/PlainCraft-IPLA-LayingItem-Guard) |
| 🐹 **仓鼠食物堆叠修复** | Mixin 补丁 | 统一仓鼠食物组件映射解决同类食物无法堆叠 | [PlainCraft-Adorable-Hamster-Food-Stack-Fix](https://github.com/My-World-Traveling-the-World/PlainCraft-Adorable-Hamster-Food-Stack-Fix) |
| 🎮 **客户端输入与渲染安全** | Mixin 补丁 | 防护无效 GLFW 按键、粒子纹理缺失与空摄像机崩溃 | [PlainCraft-Client-Input-Safety](https://github.com/My-World-Traveling-the-World/PlainCraft-Client-Input-Safety) |
| 💬 **E33Chat 前景兼容** | Mixin 补丁 | 修复 E33 聊天气泡与原版按钮前景重复绘制 | [PlainCraft-E33Chat-Foreground-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-E33Chat-Foreground-Compat) |
| 🦾 **Friends&Foes 稳定性补丁** | Mixin 补丁 | 跳过铜傀儡缺失关键帧动画避免客户端崩溃 | [PlainCraft-FriendsAndFoes-Stability](https://github.com/My-World-Traveling-the-World/PlainCraft-FriendsAndFoes-Stability) |
| 🎒 **Pocket Repose 稳定性补丁** | Mixin 补丁 | 修复容器坏槽位越界并消除阻塞区块扫描 | [PlainCraft-Pocket-Repose-Stability](https://github.com/My-World-Traveling-the-World/PlainCraft-Pocket-Repose-Stability) |
| 🐸 **Refined Buckets 青蛙桶修复** | 资源包模组 | 内置资源包修正三种青蛙桶 3D 模型 | [PlainCraft-Refined-Buckets-Frog-Model-Fix](https://github.com/My-World-Traveling-the-World/PlainCraft-Refined-Buckets-Frog-Model-Fix) |
| 🔊 **声音引擎并发护栏** | Mixin 补丁 | 主线程编组与遍历快照化消除跨线程 CME 崩溃 | [PlainCraft-SoundEngine-Concurrency-Guard](https://github.com/My-World-Traveling-the-World/PlainCraft-SoundEngine-Concurrency-Guard) |
| 📊 **Spark 配置菜单** | 界面与控制 | 控制 Spark 后台自动采样并保留手动 `/spark` 指令 | [PlainCraft-Spark-Config-Menu](https://github.com/My-World-Traveling-the-World/PlainCraft-Spark-Config-Menu) |
| 🎙️ **语音聊天鉴权重试** | 兼容补丁 | EasyAuth 登录后自动重试 Simple Voice Chat 握手 | [PlainCraft-VoiceChat-Auth-Retry](https://github.com/My-World-Traveling-the-World/PlainCraft-VoiceChat-Auth-Retry) |
| 🏔️ **Voxy 维度与季节兼容** | Mixin 补丁 | Voxy 维度切换脏区段安全释放与可选季节着色兼容 | [PlainCraft-Voxy-HomeostaticSeasons-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-Voxy-HomeostaticSeasons-Compat) |
| 🌐 **整合包文本汉化补丁** | 本地化资源 | 补齐整合包进度与 Atmospheric Fauna 简繁中文 | [PlainCraft-Localization-Fixes](https://github.com/My-World-Traveling-the-World/PlainCraft-Localization-Fixes) |
| 🖥️ **菜单汉化补丁** | 本地化资源 | 补充配置菜单与硬编码界面的中文翻译并兼容 Sodium | [PlainCraft-Menu-Localization](https://github.com/My-World-Traveling-the-World/PlainCraft-Menu-Localization) |

### 已归档历史兼容补丁（3 项，⚠️ 当前整合包未启用）

<details>
<summary>点击展开已归档的 TaCZ / Wings 兼容仓库列表</summary>

| 模组 | 状态 | 说明 | 仓库 |
| --- | --- | --- | --- |
| 🔫 **TaCZ 枪械工作台渲染安全补丁** | ⚠️ 已归档（未启用） | 修复空材料标签渲染崩溃（当前整合包未安装 TaCZ） | [PlainCraft-TaCZ-Gunsmith-Render-Safety](https://github.com/My-World-Traveling-the-World/PlainCraft-TaCZ-Gunsmith-Render-Safety) |
| 📦 **TaCZ 枪包转换工具** | ⚠️ 已归档（未启用） | 转换旧版 TaCZ 枪包标签、配方与价格规则 | [PlainCraft-TaCZ-Pack-Upgrader](https://github.com/My-World-Traveling-the-World/PlainCraft-TaCZ-Pack-Upgrader) |
| 🪽 **Wings/TaCZ/Punchy 渲染兼容** | ⚠️ 已归档（未启用） | 旧渲染防重层补丁与未接线的 Wings 跨维度恢复源码存档 | [PlainCraft-Wings-TaCZ-Punchy-Render-Compat](https://github.com/My-World-Traveling-the-World/PlainCraft-Wings-TaCZ-Punchy-Render-Compat) |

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
    SAP["PlainCraft-Erdtree-Sapling\n(黄金树树苗)"]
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
    SAP --> ES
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

- **新手与玩家**：建议从各项目首页的「安装与依赖」「玩法指南」「配置说明」入手（[道路文档](https://github.com/My-World-Traveling-the-World/Roadweaver-Remastered/blob/main/docs/README.md) · [长城文档](https://github.com/My-World-Traveling-the-World/PlainCraft-Great-Wall/blob/main/docs/README.md) · [河流文档](https://github.com/My-World-Traveling-the-World/Streams-Reflowing/blob/main/docs/README.md)）。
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
