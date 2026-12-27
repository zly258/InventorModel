<h1 align="center">InventorModel</h1>

<p align="center"><b>Turn AI-generated .ivmodel descriptions into native, editable Inventor IPT parts using MCP, persistent parameters, sketches and features rather than disposable meshes.</b></p>

<p align="center">
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-3776AB?style=flat-square" alt=".NET 8.0"> <img src="https://img.shields.io/badge/Platform-Windows%20x64-4B5563?style=flat-square" alt="Platform Windows x64"> <img src="https://img.shields.io/badge/Inventor-2023-4B5563?style=flat-square" alt="Autodesk Inventor 2023"> <img src="https://img.shields.io/badge/MCP-stdio-4F46E5?style=flat-square" alt="MCP stdio"> <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-22C55E?style=flat-square" alt="License: Apache-2.0"></a>
</p>

InventorModel gives external AI clients a small, coarse-grained Model Context Protocol (MCP) tool surface and a compact `.ivmodel` DSL, then compiles that DSL into native Autodesk Inventor sketches, parameters, and Part features. The output is a standard editable `.ipt` file rather than a mesh or disposable generated artifact.

The project is intentionally scoped to **Part modeling, MCP, and Skills only**. It does not bundle a chat UI, LLM provider, Agent runtime, or Inventor Addin.

## Highlights

| Highlight | Why it matters |
|---|---|
| Compact `.ivmodel` DSL | Expresses parameters, sketches, constraints, and features in a single persistent representation instead of dozens of fragile low-level CAD tool calls. |
| Native editable `.ipt` output | Creates real Inventor sketches, parameters, and Part features inside Inventor Transactions so failed operations roll back cleanly. |
| Incremental session updates | Maintains one working Part per MCP session and picks the cheapest safe update path: no-op, parameter update, feature update, local structural rebuild, or same-document full rebuild. |
| Deterministic + visual verification | Returns structured inspection (body count, envelope, sketch constraint state, feature health) from `build` and `modify`, followed by four-view PNG renders (`front`, `top`, `right`, `iso`). |
| Canonical Skill package | Ships `Skills/inventor-model` so AI clients follow verified DSL syntax, tool ordering, topology-query rules, and retry discipline without guessing. |

## Architecture

InventorModel separates DSL parsing and planning from Autodesk Inventor COM execution behind a standalone `stdio` MCP server:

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

### Repository modules

- `src/InventorModel.Core` — Inventor-independent DSL tokenizer/parser, expression evaluator, validator, semantic differ, local structural rebuild planner, workspace, and diagnostics.
- `src/InventorModel.Inventor` — Autodesk Inventor COM integration, visible startup, working Part lifecycle, incremental updaters, transactions, inspection, geometry queries, and four-view rendering.
- `src/InventorModel.Mcp` — Standalone MCP `stdio` server (`InventorModel.exe`) and the only runtime entry point.
- `tests/InventorModel.Core.Tests` — Unit tests for parser, validator, semantic diff, and rebuild planning.
- `tests/InventorModel.Inventor.Tests` — Opt-in integration tests validating live Inventor lifecycle and incremental updates.

### Product boundary

Part modeling only. Assembly, Drawing, Sheet Metal, Frame, CAM, and Inventor Addin packaging are outside the current scope.

## Usage Example

A minimal `.ivmodel` part definition from [examples/01_plate.ivmodel](./examples/01_plate.ivmodel):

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

Submitting this model through the `build` MCP tool validates the source, attaches to or starts a visible Inventor 2023 instance, creates the session working Part, and returns a structured inspection summary.

For small conversational edits against the active working Part, the `modify` tool accepts targeted deltas using the same in-place updater as incremental `build`:

```text
set width = 120
edit hole1 diameter 12
edit extrude1 depth 25
edit fillet1 radius 4
suppress fillet1
unsuppress fillet1
delete hole1
```

Additional verified `.ivmodel` examples are included in [examples/](./examples/): `01_plate.ivmodel`, `02_flange.ivmodel`, `03_shaft.ivmodel`, `04_bracket.ivmodel`, `05_sweep.ivmodel`, `06_loft.ivmodel`, `07_shell.ivmodel`, `08_constraints.ivmodel`, and `09_stepped_shaft.ivmodel`.

## Quick Install

### Prerequisites

- Windows x64
- Autodesk Inventor 2023 (with `Autodesk.Inventor.Interop.dll`)
- .NET 8.0 SDK (`net8.0-windows`)

### Build from source

Clone the repository and run the development build script (which restores, builds `x64`, and runs `InventorModel.Core.Tests`):

```powershell
git clone https://github.com/zly258/InventorModel.git
cd InventorModel
.\build.ps1 -Clean
```

To run the live Autodesk Inventor integration tests as well:

```powershell
.\build.ps1 -Clean -RunInventorTests
```

The default Inventor installation path is `C:\Program Files\Autodesk\Inventor 2023`. If Inventor is installed elsewhere, override the environment variables before running `build.ps1`:

```powershell
$env:InventorInstallRoot = "D:\Program Files\Autodesk\Inventor 2023"
$env:InventorInteropPath = "D:\Program Files\Autodesk\Inventor 2023\Bin\Public Assemblies\Autodesk.Inventor.Interop.dll"
.\build.ps1 -Clean
```

Development build output is written to `bin\x64\<Configuration>\` (default `bin\x64\Debug\InventorModel.exe`). No Inventor Addin installation step is required.

## Quick Start

1. Register `InventorModel.exe` in your MCP-compatible AI client configuration (update the path to match your local build):

```json
{
  "mcpServers": {
    "inventor-model": {
      "command": "C:\\path\\to\\InventorModel\\bin\\x64\\Debug\\InventorModel.exe"
    }
  }
}
```

2. Load the canonical Skill package from `Skills/inventor-model` in your AI client so it uses the verified `.ivmodel` grammar and MCP call sequence.

3. Follow the standard modeling loop through MCP:

```text
build
  ├─ inspect        (returned automatically by build and modify)
  ├─ geometry       (only when exact current face/edge indexes are needed)
  ├─ render         (four-view PNG verification: front, top, right, iso at 640 px)
  ├─ modify / build (only when verification evidence requires a fix)
  └─ save           (writes the native .ipt file)
```

## MCP Tools

`InventorModel.Mcp` exposes 10 coarse-grained tools over MCP `stdio`:

| Tool | Purpose |
|---|---|
| `validate` | Dry-run validation of `.ivmodel` syntax and semantics without touching Inventor. |
| `status` | Pure query reporting whether Inventor is running and the current session working Part without launching Inventor. |
| `start_inventor` | Explicitly start or attach to a visible Autodesk Inventor instance without creating a document. |
| `new_part` | Explicitly create a new session working Part when starting a genuinely new model. |
| `build` | Synchronize a complete `.ivmodel` model into the session working Part using incremental updates when safe. |
| `modify` | Apply a supported local delta (`set`, `edit`, `suppress`, `unsuppress`, `delete`) to the working Part. |
| `inspect` | Inspect parameters, sketches, features, bounding envelope, sketch constraint state, and model health. |
| `geometry` | Query bounded current edge/face topology indexes for precise finishing operations. |
| `render` | Render `front.png`, `top.png`, `right.png`, and `iso.png` verification views (default 640 px). |
| `save` | Save the active working Part as a native `.ipt` file. |

### Modeling capabilities

- **Sketches**: point, line, circle, exact circular arc, ellipse, rectangle, centered rectangle, slot, polygon, spline, geometric constraints, and driving dimensions.
- **Part features**: extrude (positive, negative, symmetric), revolve (global-axis or sketch-line axis), sweep, loft, drilled hole (positive or negative), selective fillet, selective chamfer, shell, rectangular pattern, circular pattern, and mirror.

## Configuration and Workspace

### Runtime workspace and logs

Writable MCP runtime data is stored under `%USERPROFILE%\Documents\InventorModel`:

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

Effective `.ivmodel` sources and intermediate renders remain inside the isolated session folder. A final `.ipt` file is written outside the workspace only when the MCP caller provides an explicit destination path to `save`.

### Skill package structure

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

### Current limitations

- Part modeling only; no Assembly, Drawing, Sheet Metal, Frame, or CAM support.
- Face and edge indexes are revision-local rather than persistent identities across structural rebuilds.
- Arbitrary datum planes and axes beyond current base-axis and sketch-line support are limited.
- Advanced hole variants and native thread features are not yet complete.
- Complex structural edits may fall back to a full rebuild of the same session working Part.

## Documentation

| Topic | What it covers | Link |
|---|---|---|
| DSL reference | `.ivmodel` syntax, expressions, sketches, constraints, and features | [docs/DSL.md](./docs/DSL.md) |
| System architecture | Layer boundaries, execution model, and incremental rebuild design | [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) |
| Roadmap | Planned milestones and scope boundaries | [docs/ROADMAP.md](./docs/ROADMAP.md) |
| AI Skill contract | Operating rules, tool ordering, and verification gates for AI clients | [Skills/inventor-model/SKILL.md](./Skills/inventor-model/SKILL.md) |
| Sample models | Nine `.ivmodel` examples covering plates, shafts, sweeps, lofts, and shells | [examples/](./examples/) |

## License

InventorModel is licensed under the **Apache License 2.0**. Commercial use, modification, and redistribution are permitted under the license terms.

See [LICENSE](./LICENSE) for the full text. Copyright 2026 zly258.
