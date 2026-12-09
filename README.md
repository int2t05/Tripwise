<p align="center">
  <img src="build/icon.svg" width="76" alt="Tripwise Icon">
</p>

<h1 align="center">Tripwise</h1>

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">Turn guides, maps, weather, and conversation into an iteratively editable travel plan.</p>

<p align="center">
  <a href="https://github.com/int2t05/Tripwise/actions/workflows/desktop.yml"><img src="https://github.com/int2t05/Tripwise/actions/workflows/desktop.yml/badge.svg?branch=main" alt="Desktop validation"></a>
  · <a href="https://github.com/int2t05/Tripwise/releases">Download Preview</a>
  · <a href="LICENSE">MIT</a>
</p>

Tripwise is an open-source desktop travel planning Agent. It gathers trip constraints through conversation, surfaces real tool calls, data sources, and verification hints, and builds a structured itinerary you can revise item by item and save as versioned plans.

## Interface

![Tripwise workspace: trips, draft plan, and sources](docs/images/tripwise-workspace.png)

![Item-by-item revision history](docs/images/plan-revision.png)

Screenshots use isolated mock travel data for UI demonstration only.

## Usage

### Download

Download installers and `SHA256SUMS` from [GitHub Releases](https://github.com/int2t05/Tripwise/releases):

| OS | File |
| --- | --- |
| macOS Apple Silicon | `Tripwise-<version>-arm64.dmg` (or portable ZIP) |
| Windows x64 | `Tripwise-<version>-x64-setup.exe` (or portable ZIP) |
| Linux x64 | `Tripwise-<version>-x64.AppImage` |

### Configure Models & Connectors

Open **Settings -> Connections & Privacy** on first launch and configure any OpenAI Chat Completions-compatible endpoint, model name, and API key. Map, weather, search, and MCP connectors can be added on demand.

### Planning Workflow

1. Create a trip with origin, destination, dates, arrival/departure times, budget, pace, and preferences.
2. Refine luggage, dietary, transit, and lodging constraints in chat.
3. Inspect the Agent's actual tool calls, sources, and caveats alongside the day-by-day plan.
4. Request revisions via chat or inline editors; each turn produces a diffed draft without overwriting saved versions until confirmed.

## Development

Requires Node.js `>=22.12.0` and npm.

```bash
git clone https://github.com/int2t05/Tripwise.git
cd Tripwise
npm ci
npm run dev
```

```bash
npm run check
npm run test:e2e:desktop
```

## Documentation & License

- [PRD](docs/PRD.md) · [Project Status](docs/PROJECT-STATUS.md) · [Tech Architecture](docs/design/TECH.md) · [UI/UX](docs/design/UIUX.md) · [MCP Catalog](docs/integrations/MCP-CATALOG.md) · [CHANGELOG](CHANGELOG.md) · [CONTRIBUTING](CONTRIBUTING.md)
- Licensed under [MIT](LICENSE).
