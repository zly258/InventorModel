<h1 align="center">InventorModel</h1>

<p align="center"><b>让外部 AI Agent 通过 MCP 和精简 DSL 创建 Autodesk Inventor 原生参数化零件：输出可编辑 IPT，而不是一次性网格。</b></p>

<p align="center">
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-3776AB?style=flat-square" alt=".NET 8.0"> <img src="https://img.shields.io/badge/Platform-Windows%20x64-4B5563?style=flat-square" alt="Platform Windows x64"> <img src="https://img.shields.io/badge/Inventor-2023-4B5563?style=flat-square" alt="Autodesk Inventor 2023"> <img src="https://img.shields.io/badge/MCP-stdio-4F46E5?style=flat-square" alt="MCP stdio"> <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-22C55E?style=flat-square" alt="License: Apache-2.0"></a>
</p>

InventorModel 为外部 AI 客户端提供精简、粗粒度的 Model Context Protocol（MCP）工具接口以及紧凑的 `.ivmodel` 建模 DSL，并将其编译为原生的 Autodesk Inventor 草图、参数与零件特征。最终产出的是标准、可继续编辑的 `.ipt` 原生零件文件，而非网格模型或一次性产物。

项目保持明确的边界：**仅聚焦零件建模、MCP 与 Skills**，不内嵌聊天界面、大模型接入层、Agent 运行时或 Inventor Addin 插件。

## 核心亮点

| 特性 | 解决的问题 |
|---|---|
| 紧凑的 `.ivmodel` DSL | 用单一持久化文本表达参数、草图、约束和特征，避免大模型在数十个底层 CAD 接口间反复试错。 |
| 原生可编辑 `.ipt` 输出 | 在 Inventor 事务（Transaction）内创建真实草图、参数和零件特征，失败时可干净回滚。 |
| 会话级增量更新 | 每个 MCP 会话维护单一工作零件，自动选择成本最低的安全更新路径：无操作、参数更新、特征更新、局部结构重建或同文档全量重建。 |
| 确定性校验 + 四视图渲染 | `build` 与 `modify` 直接返回结构化检查结果（实体数、包围盒、草图约束状态、特征健康度），随后可通过四视图 PNG（`front`、`top`、`right`、`iso`）做视觉核验。 |
| 标准 Skill 协议包 | 内置 `Skills/inventor-model`，让 AI 客户端直接遵循已验证的 DSL 语法、工具调用顺序、拓扑查询规则与重试纪律。 |

## 系统架构

InventorModel 将 DSL 解析规划层与 Autodesk Inventor COM 执行层解耦，统一由独立的 `stdio` MCP 服务端对外暴露：

```text
┌────────────────────┐   reads    ┌────────────────────────┐
│ External AI Client │───────────▶│ Skills/inventor-model  │
└────────────────────┘            └────────────────────────┘
          │
          │ MCP (stdio)
          ▼
┌──────────────────────────────────────────────────────────┐
│                 InventorModel.Mcp (.exe)                 │
│     MCP handshake, tool dispatch, session management     │
└────────────────────────────┬─────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
┌──────────────────────────┐  ┌────────────────────────────┐
│    InventorModel.Core    │  │   InventorModel.Inventor   │
│  DSL parser, validator,  │  │  COM session, sketches,    │
│  diff, rebuild planner   │  │  features, inspect, render │
└──────────────────────────┘  └─────────────┬──────────────┘
                                            │
                                            │ COM Interop
                                            ▼
                              ┌────────────────────────────┐
                              │   Autodesk Inventor 2023   │
                              │   (native editable .ipt)   │
                              └────────────────────────────┘
```

### 仓库模块

- `src/InventorModel.Core` — 独立于 Inventor 的 DSL 词法/语法解析、表达式求值、校验器、语义差异分析、局部结构重建规划、工作区与日志诊断。
- `src/InventorModel.Inventor` — Autodesk Inventor COM 对接、可见实例启动、单工作零件生命周期、增量更新、事务管理、模型检查、拓扑查询与四视图渲染。
- `src/InventorModel.Mcp` — 独立的 MCP `stdio` 服务端（`InventorModel.exe`），也是项目唯一的运行时入口。
- `tests/InventorModel.Core.Tests` — 解析器、校验器、语义差异与重建规划单元测试。
- `tests/InventorModel.Inventor.Tests` — 按需运行的真实 Inventor 集成测试，用于验证文档生命周期与增量更新行为。

### 产品边界

当前仅支持零件（Part）建模。装配体（Assembly）、工程图（Drawing）、钣金（Sheet Metal）、结构件（Frame）、CAM 以及 Inventor Addin 安装包均不在当前范围内。

## 使用示例

以下为仓库内置的最小 `.ivmodel` 示例，见 [examples/01_plate.ivmodel](./examples/01_plate.ivmodel)：

```text
part Plate
param width = 100
param height = 60
param thickness = 10

sketch base on XY
  centerrect 0 0 width height
end

extrude body from base depth thickness join
```

通过 `build` 工具提交上述源码后，服务端会完成语法和语义校验，按需启动或附着到可见的 Inventor 2023 实例，创建会话工作零件并返回结构化检查摘要。

针对当前工作零件的轻量级局部修改，可通过 `modify` 工具提交增量指令，底层复用与增量 `build` 相同的安全原地更新器：

```text
set width = 120
edit hole1 diameter 12
edit extrude1 depth 25
edit fillet1 radius 4
suppress fillet1
unsuppress fillet1
delete hole1
```

更多已验证的 `.ivmodel` 示例位于 [examples/](./examples/) 目录：`01_plate.ivmodel`、`02_flange.ivmodel`、`03_shaft.ivmodel`、`04_bracket.ivmodel`、`05_sweep.ivmodel`、`06_loft.ivmodel`、`07_shell.ivmodel`、`08_constraints.ivmodel` 和 `09_stepped_shaft.ivmodel`。

## 快速安装

### 环境要求

- Windows x64
- Autodesk Inventor 2023（包含 `Autodesk.Inventor.Interop.dll`）
- .NET 8.0 SDK（`net8.0-windows`）

### 从源码构建

克隆仓库后运行开发构建脚本（自动执行还原、`x64` 构建以及 `InventorModel.Core.Tests` 单元测试）：

```powershell
git clone https://github.com/zly258/InventorModel.git
cd InventorModel
.\build.ps1 -Clean
```

如需同时运行真实 Inventor 集成测试：

```powershell
.\build.ps1 -Clean -RunInventorTests
```

脚本默认读取 `C:\Program Files\Autodesk\Inventor 2023`。如果 Inventor 安装在其他路径，可在运行 `build.ps1` 前设置环境变量覆盖：

```powershell
$env:InventorInstallRoot = "D:\Program Files\Autodesk\Inventor 2023"
$env:InventorInteropPath = "D:\Program Files\Autodesk\Inventor 2023\Bin\Public Assemblies\Autodesk.Inventor.Interop.dll"
.\build.ps1 -Clean
```

开发构建产物输出至 `bin\x64\<Configuration>\`（默认为 `bin\x64\Debug\InventorModel.exe`）。无需安装任何 Inventor Addin 插件。

## 快速开始

1. 在支持 MCP 的 AI 客户端中注册 `InventorModel.exe`（按本机实际构建路径修改）：

```json
{
  "mcpServers": {
    "inventor-model": {
      "command": "C:\\path\\to\\InventorModel\\bin\\x64\\Debug\\InventorModel.exe"
    }
  }
}
```

2. 在 AI 客户端中加载仓库提供的 `Skills/inventor-model` Skill 包，使模型按规范使用 `.ivmodel` 语法和工具调用顺序。

3. 按推荐的 MCP 闭环完成建模与保存：

```text
build
  ├─ inspect        （build 与 modify 会自动返回结构化检查结果）
  ├─ geometry       （仅在需要精确面/边索引时调用）
  ├─ render         （输出 640 px 四视图 PNG：front、top、right、iso）
  ├─ modify / build （仅当校验结果发现问题时修正）
  └─ save           （保存为原生 .ipt 文件）
```

## MCP 工具

`InventorModel.Mcp` 通过 MCP `stdio` 提供 10 个粗粒度工具：

| 工具 | 用途 |
|---|---|
| `validate` | 仅校验 `.ivmodel` 语法与语义，不启动或操作 Inventor。 |
| `status` | 纯查询：检查 Inventor 是否在运行以及当前会话工作零件状态，不触发启动。 |
| `start_inventor` | 显式启动或附着到可见的 Inventor 实例，不创建文档。 |
| `new_part` | 显式创建新的会话工作零件，仅在开始全新模型时使用。 |
| `build` | 将完整 `.ivmodel` 源码同步到会话工作零件，在安全前提下优先增量更新。 |
| `modify` | 对当前工作零件应用受支持的局部变更（`set`、`edit`、`suppress`、`unsuppress`、`delete`）。 |
| `inspect` | 检查参数、草图、特征、整体包围盒、草图约束状态与模型健康度。 |
| `geometry` | 查询当前版本有界的边/面拓扑索引，用于精确倒角、圆角等修饰特征。 |
| `render` | 渲染 `front.png`、`top.png`、`right.png`、`iso.png` 四张校验视图（默认 640 px）。 |
| `save` | 将当前工作零件保存为原生 `.ipt` 文件。 |

### 当前建模能力

- **草图图元与约束**：点、直线、圆、精确圆弧、椭圆、矩形、中心矩形、槽口、多边形、样条曲线、常用几何约束及驱动尺寸。
- **零件特征**：拉伸（正向、反向、对称）、旋转（全局轴或草图直线轴）、扫掠、放样、钻孔（正向或反向）、选择性圆角、选择性倒角、抽壳、矩形阵列、环形阵列、镜像。

## 配置与工作区

### 运行时工作区与日志

MCP 运行期间的可写数据统一存放在 `%USERPROFILE%\Documents\InventorModel`：

```text
%USERPROFILE%\Documents\InventorModel\
├─ Workspace\
│  └─ Sessions\
│     └─ YYYYMMDD\
│        └─ mcp-HHmmss-xxxxxxxx\
│           ├─ renders\
│           ├─ scripts\
│           ├─ output\
│           └─ temp\
└─ Logs\
   └─ runtime.log
```

生效的 `.ivmodel` 源码与中间渲染图保留在独立会话目录中；仅当调用方在 `save` 中显式指定目标路径时，才会将最终 `.ipt` 写入工作区之外。

### Skill 包目录结构

```text
Skills/inventor-model/
├─ SKILL.md
├─ skill.manifest.json
└─ references/
   ├─ dsl.md
   ├─ sketches.md
   ├─ features.md
   ├─ tools.md
   ├─ verification.md
   ├─ patterns.md
   └─ strategy.md
```

### 当前限制

- 仅支持零件建模，不包含装配体、工程图、钣金、结构件或 CAM。
- 面/边索引仅在当前模型修订版内有效，并非跨结构重建的持久化标识。
- 除基础基准轴与草图直线外的任意基准面和基准轴支持有限。
- 高级孔特征变体与原生螺纹特征尚未完善。
- 复杂结构性修改可能回退为在同一工作零件内执行完整重建。

## 相关文档

| 主题 | 内容说明 | 链接 |
|---|---|---|
| DSL 语法参考 | `.ivmodel` 语法、表达式、草图、约束与特征规范 | [docs/DSL.md](./docs/DSL.md) |
| 系统架构说明 | 分层边界、执行模型与增量重建策略 | [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) |
| 路线图 | 阶段规划与能力边界说明 | [docs/ROADMAP.md](./docs/ROADMAP.md) |
| AI Skill 规范 | 面向 AI 客户端的操作约定、调用顺序与校验门槛 | [Skills/inventor-model/SKILL.md](./Skills/inventor-model/SKILL.md) |
| 示例模型 | 9 个 `.ivmodel` 示例，涵盖板件、轴类、扫掠、放样与抽壳 | [examples/](./examples/) |

## 许可证

InventorModel 基于 **Apache License 2.0** 开源，在遵循许可证条款的前提下允许商业使用、修改与再分发。

完整条款请参见 [LICENSE](./LICENSE)。Copyright 2026 zly258.
