# vlocity-build-tool

An AI assistant skill for Vlocity / OmniStudio DataPack CI/CD workflows. Works with Claude Code, Cursor, Codex, and Antigravity.

Automatically activates when you mention `vlocity`, `DataPack`, `packExport`, `OmniScript`, `DataRaptor`, `FlexCard`, `IntegrationProcedure`, `VlocityCard`, or any related term.

---

## What it does

Drives the `vlocity_build` CLI for full DataPack lifecycle management:

| Operation | Command |
|-----------|---------|
| Export DataPacks from org | `packExport` |
| Export single item by ID | `packExportSingle` |
| Deploy to target org | `packDeploy` |
| Deploy only changed items | `packGetDiffsAndDeploy` |
| List differences vs org | `packGetDiffs` |
| Resume interrupted job | `packContinue` |
| Retry failed items | `packRetry` |
| Fix org Global Key issues | `cleanOrgData` |
| Fix local Global Key issues | `validateLocalData` |

---

## Features

- **Guided session setup** — prompts for project path, org alias, and dependency depth before writing any job file
- **Job file authoring** — generates correct YAML for export, deploy, manifest, and CI differential deploys
- **SOQL query builder** — guided questions to compose precise export queries per DataPack type (Name filter, version selection, type-specific fields)
- **Version-aware exports** — for OmniScript, IntegrationProcedure, and VlocityCard/FlexCard (3 types with multiple DataPacks per entity), presents options:
  - A — Active only (default/recommended)
  - B — Inactive/draft only
  - C — Specific version number
  - D — By Salesforce ID (`packExportSingle`)
  - E — All versions
- **Conflict resolution** — quick lookup table + step-by-step fix procedures for all common errors
- **Error catalog** — machine-readable `errors/errors.json` for programmatic error matching

---

## File Structure

```
vlocity-build-tool/
├── SKILL.md                        # Main skill (session setup, workflows, job file authoring)
├── CHANGELOG.md                    # Enhancement history
├── references/
│   ├── commands.md                 # Full command reference with all flags
│   ├── datapack-types.md           # 50+ DataPack types with SObject details
│   ├── job-file-options.md         # Complete job file option reference
│   ├── conflict-resolution.md      # Error patterns + step-by-step fix procedures
│   └── soql-builder.md             # Per-type SOQL fields, version options A–E, YAML examples
├── errors/
│   ├── errors.json                 # Machine-readable error catalog
│   └── errors-index.md             # Human-readable error index
└── assets/
    ├── job-export-template.yaml    # Ready-to-use export job template
    ├── job-deploy-template.yaml    # Ready-to-use deploy job template
    └── build.properties.template   # Property file template for username/password auth
```

---

## Installation

### Via skills.sh (recommended)

```bash
npx skills add amitabh-jaiswal/vlocity-build-tool-skill
```

### Manual — Claude Code

```bash
git clone https://github.com/amitabh-jaiswal/vlocity-build-tool-skill.git ~/.claude/skills/vlocity-build-tool
```

### Manual — Codex

```bash
git clone https://github.com/amitabh-jaiswal/vlocity-build-tool-skill.git ~/.codex/skills/vlocity-build-tool
```

### Manual — Cursor / Antigravity (shared path)

```bash
git clone https://github.com/amitabh-jaiswal/vlocity-build-tool-skill.git ~/.agents/skills/vlocity-build-tool
```

Restart your AI assistant session after installing — the skill activates automatically.

### Update to latest version

```bash
cd <install-path>/vlocity-build-tool && git pull
```

---

## Requirements

- Node.js 14+
- `vlocity` npm package: `npm install -g vlocity`
- Salesforce CLI (`sf`): [Install guide](https://developer.salesforce.com/tools/salesforcecli)

---

## Usage Examples

Once installed, just describe what you need in plain language:

> "Export all active OmniScripts of type MACD from my dev org"

> "Create a job file to deploy only the DataRaptors that changed"

> "Export the cpq-header FlexCard active version only"

> "I'm getting 'Duplicate Results found' — how do I fix it?"

Your AI assistant will ask the right questions (org, project path, dependency depth, version filter) and generate the correct job file and command.

---

## Supported DataPack Types

OmniScript · IntegrationProcedure · DataRaptor · FlexCard / VlocityCard · VlocityAction · CalculationMatrix · CalculationProcedure · VlocityStateModel · Product2 · Catalog · Rule · DocumentTemplate · VlocityUITemplate · VlocityUILayout · AttributeCategory · OrchestrationPlan · Promotion · and 30+ more.

---

## Author

**Amitabh Jaiswal**
