---
name: vlocity-build-tool
description: "Drive the vlocity_build CLI (packExport, packDeploy, packGetDiffs, packGetDiffsAndDeploy, packContinue, packRetry, cleanOrgData, validateLocalData) for OmniStudio / Vlocity DataPack CI/CD workflows. TRIGGER when: user mentions vlocity, DataPack, packExport, packDeploy, packGetDiffs, OmniScript, DataRaptor, FlexCard, IntegrationProcedure, CalculationMatrix, VlocityCard, vlocity_build, build.properties, job YAML, cross-org migration, DataPack conflict, Global Key, matching key, org-to-org deploy, packRetry, or packContinue. Also trigger for requests to diff, export, or deploy any Vlocity or OmniStudio metadata. DO NOT TRIGGER for: standard Salesforce metadata deploy (use deploy-safe), standard Apex/Flow/LWC work (use generating-apex or generating-flow), or general sf CLI usage unrelated to DataPacks."
compatibility: Requires Node.js 14+, vlocity npm package, Salesforce CLI (sf)
metadata:
  version: "1.0"
  last_updated: "2026-06-26"
  allowed-tools: Bash Read Write Edit
---

## Session Setup

Before constructing any vlocity command or job file, check whether these two values have already been established in this conversation:

**1. Project path** — the `projectPath` for job files (e.g. `./vlocity`, `./datapacks`).
- If NOT yet confirmed: ask "What is the project path for your DataPacks folder? (e.g. `./vlocity`)"
- Once confirmed: use it in every job file and command for the rest of this session.
- Do NOT ask again unless the user explicitly says to use a different path.

**2. Target org** — the Salesforce org alias or username for `-sfdx.username`.
- If NOT yet confirmed: run `sf org display --json 2>/dev/null | grep -o '"username":"[^"]*"'` to detect the current default, then ask:
  "Should I use `<detected-username>` (your current default org), or a different org alias?"
- Once confirmed: use it in every `-sfdx.username` flag for the rest of this session.
- Do NOT ask again unless the user says "use a different org" or names a new alias.

**3. Dependency depth** — controls how many levels of parent/child dependencies are pulled during export or deploy.
- **For EXPORT operations: ALWAYS ask, every time, even if already answered earlier in the session.** Dependency scope is critical for exports — a wrong setting silently pulls too much or too little data.
- **For DEPLOY operations:** ask only if not yet confirmed in this conversation; once confirmed, reuse for the rest of the session.
- Ask:
  > "How should dependencies be handled?
  > a) **All dependencies** (default) — `maxDepth: -1`
  > b) **No dependencies** — `maxDepth: 0`
  > c) **Specific depth** — `maxDepth: N` (e.g. `1` = first-level only)
  > d) **Manifest-only, zero deps** — `manifestOnly: true` + `maxDepth: 0` *(only valid when a `manifest:` list is also provided)*"
- Once confirmed: add the appropriate attribute(s) to the job file being constructed.
- **Note:** `ignoreDependencies` is NOT a valid attribute — use `maxDepth` only.

> If all three values are already confirmed in the conversation, skip this section entirely.

---

## Overview

`vlocity_build` is a Node.js CLI for Vlocity/OmniStudio DataPack CI/CD. It exports OmniScripts, DataRaptors, FlexCards, Products, and 50+ metadata types from a Salesforce org into version-controlled JSON folders, and deploys them to target orgs.

| Term | Meaning |
|------|---------|
| **DataPack** | Versioned export of one component, stored as `Type/Name/` folder with JSON files |
| **DataPackKey** | Unique identifier: `DataPackType/UniqueName` — also the local folder path |
| **Global Key** | GUID on each record used to match records across orgs during deploy |
| **Matching Key** | Custom Metadata defining which fields uniquely identify a record (controls upsert) |
| **Job File** | YAML config driving which components to export/deploy and how |
| **%vlocity_namespace%** | Placeholder replaced at runtime with the org's actual managed package namespace |

---

## Quick Reference

| Need | Command |
|------|---------|
| Export all types in job file | `packExport` |
| Export single item | `packExportSingle -type X -id <ID> -depth 0` |
| Export all default types | `packExportAllDefault` |
| Deploy to target org | `packDeploy` |
| Deploy only changed items | `packGetDiffsAndDeploy` |
| List differences vs org | `packGetDiffs` |
| Resume interrupted job | `packContinue` |
| Restart failed items only | `packRetry` |
| Fix org Global Key issues | `cleanOrgData` |
| Fix local Global Key issues | `validateLocalData --fixLocalGlobalKeys` |
| Check stale references | `checkStaleObjects` |
| Build single deployable file | `packBuildFile` |

> Full command reference with all flags: `references/commands.md`

---

## Authentication

### Method 1: Salesforce CLI (recommended — no stored credentials)
```bash
vlocity -sfdx.username <alias-or-username> -job <jobfile>.yaml packExport
```
Uses your existing `sf` CLI session. Works with scratch orgs, sandboxes, and production.

### Method 2: Property file (username + password)
```bash
vlocity -propertyfile build.properties -job <jobfile>.yaml packExport
```
Property file format — see `assets/build.properties.template`:
```properties
sf.username  = user@org.com
sf.password  = PasswordSecurityToken
sf.loginUrl  = https://login.salesforce.com    # https://test.salesforce.com for sandbox
```

### Method 3: OAuth / Access Token
```bash
vlocity packExport -sf.accessToken <token> -sf.instanceUrl <url>
```
Add `oauthConnection: true` to your job file when using this method.

### Multi-org setup
Create one property file per environment and pass the right one per operation:
```
build_source.properties    build_target.properties    build_uat.properties
```

---

## Job File Authoring

Every vlocity operation is driven by a job file. The only required field is `projectPath`.

### Minimal
```yaml
projectPath: ./vlocity
```

### Export by predefined type names (recommended)
```yaml
projectPath: ./vlocity
maxDepth: -1        # -1 = all deps (default), 0 = none, N = N levels deep
queries:
  - DataRaptor
  - OmniScript
  - IntegrationProcedure
  - FlexCard
```

### Export by SOQL
```yaml
projectPath: ./vlocity
queries:
  - VlocityDataPackType: DataRaptor
    query: Select Id from %vlocity_namespace%__DRBundle__c where Name LIKE '%Migration'
```

### Deploy specific items only (manifest)
```yaml
projectPath: ./vlocity
manifest:
  - DataRaptor/MyDataRaptor
  - OmniScript/MACD_Move_English
manifestOnly: true   # export/deploy ONLY listed items — no dependencies pulled
maxDepth: 0          # redundant when manifestOnly: true, but explicit for clarity
```

### CI differential deploy
```yaml
projectPath: ./vlocity
gitCheck: true           # deploy only DataPacks changed since last git commit
# gitCheckKey: DataRaptor  # scope to one type
```

### Apex hooks
```yaml
preJobApex:
  Deploy: DeactivateTemplatesAndLayouts.cls
postStepApex:
  Deploy: EPCProductJSONUpdate.cls
```

### Active version queries — IMPORTANT

Three types have **multiple top-level DataPacks per logical entity** (different versions are separate exportable DataPacks). Always filter these explicitly:

| Type | Has multiple DataPacks per Name? | Active field | Version field |
|------|----------------------------------|-------------|--------------|
| **VlocityCard / FlexCard** | YES | `%vlocity_namespace%__Active__c` | `%vlocity_namespace%__Version__c` |
| **OmniScript** | YES | `%vlocity_namespace%__IsActive__c` | `%vlocity_namespace%__VersionNumber__c` |
| **IntegrationProcedure** | YES | `%vlocity_namespace%__IsActive__c` | `%vlocity_namespace%__VersionNumber__c` |
| **DataRaptor** | No versioning | — | — |
| **CalculationMatrix / Procedure** | No — version rows are internal children | — | — |
| **VlocityAction** | No — one record per Name | — | — |

For the three versioned types, version selection options when writing SOQL:
- **A — Active only** (default/recommended): add `AND %vlocity_namespace%__IsActive__c = true`
- **B — Inactive only** (migrating drafts): add `AND %vlocity_namespace%__IsActive__c = false`
- **C — Specific version**: add `AND %vlocity_namespace%__VersionNumber__c = 3`
- **D — By Salesforce ID**: use `packExportSingle -type X -id <ID> -depth 0` (skip SOQL entirely)
- **E — All versions**: no filter (exports every version — creates duplicate DataPack folders, use with caution)

```yaml
# OmniScript — active only (Option A)
queries:
  - VlocityDataPackType: OmniScript
    query: >
      Select Id from %vlocity_namespace%__OmniScript__c
      where %vlocity_namespace%__Type__c = 'MACD'
      AND %vlocity_namespace%__IsActive__c = true

# VlocityCard — active only (Option A)
queries:
  - VlocityDataPackType: VlocityCard
    query: >
      Select Id from %vlocity_namespace%__VlocityCard__c
      where Name = 'cpq-header' AND %vlocity_namespace%__Active__c = true
```

### SOQL query builder — how to ask

When the user wants to export specific items by SOQL, ask these questions in order:

1. **Filter by Name?** → exact (`= 'X'`), pattern (`LIKE 'X%'`), or list (`IN ('A','B')`)
2. **For OmniScript, IntegrationProcedure, VlocityCard/FlexCard only — which version?**
   Present Options A–E above. Default to A (active only) if unsure.
3. **For OmniScript/IP — filter by Type__c and/or SubType__c?** (e.g. `Type__c = 'MACD'`). For IntegrationProcedure, prefer `ProcedureKey__c IN ('Type_SubType', ...)` — it's the compound key and is cleaner than separate Type + SubType conditions.
4. **For VlocityCard — filter by Author__c?**

> Full per-type SOQL field reference, all version examples, and pattern guide: `references/soql-builder.md`

> Complete job file option reference: `references/job-file-options.md`
> Ready-to-use templates: `assets/job-export-template.yaml`, `assets/job-deploy-template.yaml`

---

## Export Workflow

### Standard export pattern
```bash
# 1. Export
vlocity -sfdx.username <org> -job Export.yaml packExport

# 2. Retry any failures
vlocity -sfdx.username <org> -job Export.yaml packRetry

# 3. Resume if interrupted mid-job
vlocity -sfdx.username <org> -job Export.yaml packContinue
```

> **Dependency depth:** Set `maxDepth: -1` (all deps), `maxDepth: 0` (no deps), or `maxDepth: N` (N levels) in the job file. Add `manifestOnly: true` alongside a `manifest:` list to export only the listed items with zero dependency pull.

### Export a single item
```bash
# Export with no dependencies (-depth 0)
vlocity -sfdx.username <org> -job Export.yaml packExportSingle \
  -type DataRaptor -id <SalesforceId> -depth 0

# Export with all dependencies (-depth -1)
vlocity -sfdx.username <org> -job Export.yaml packExportSingle \
  -type OmniScript -id <SalesforceId> -depth -1
```

### Export all available defaults
```bash
vlocity -sfdx.username <org> -job Export.yaml packExportAllDefault
```

### Validate after export (always do this before committing)
```bash
vlocity -sfdx.username <org> -job Export.yaml validateLocalData --fixLocalGlobalKeys
```

**Log files generated:**
- `VlocityBuildLog.yaml` — current job summary
- `VlocityBuildErrors.log` — errors from current job
- `vlocity-temp/logs/` — persistent archive per job run

---

## Deploy Workflow

### Standard deploy pattern
```bash
# 1. Deploy
vlocity -sfdx.username <org> -job Deploy.yaml packDeploy

# 2. Retry failures after fixing root cause
vlocity -sfdx.username <org> -job Deploy.yaml packRetry

# 3. Resume if interrupted
vlocity -sfdx.username <org> -job Deploy.yaml packContinue
```

> **Dependency depth:** Set `maxDepth` in the job file to control which dependencies are included. A deploy with a `manifest:` list will always include only the listed keys; add `manifestOnly: true` to enforce zero dependency expansion.

### Deploy only changed items vs target org
```bash
vlocity -sfdx.username <org> -job Deploy.yaml packGetDiffsAndDeploy
```

### LWC compilation after deploy
OmniScripts and FlexCards compile to LWC after activation. Job file options:
```yaml
puppeteerHeadless: true                         # run headless (no browser window)
keepOSActiveWhenLWCDeploymentFails: true        # keep items active even if LWC fails
# ignoreLWCActivationOS: true                   # skip OmniScript LWC compilation
# ignoreLWCActivationCards: true                # skip FlexCard LWC compilation
# lwcCompilerVersion: "900.469"                 # pin specific compiler version
```

---

## Diff & Compare

### List DataPacks that differ from the org
```bash
vlocity -sfdx.username <org> -job Export.yaml packGetDiffs
```
Output shows which local DataPacks differ from what's currently in the org.

### Deploy only differences
```bash
vlocity -sfdx.username <org> -job Deploy.yaml packGetDiffsAndDeploy
```

### Org-to-org migration sequence
```bash
# Step 1: Export from source org
vlocity -sfdx.username source@org.com -job Export.yaml packExport
vlocity -sfdx.username source@org.com -job Export.yaml packRetry

# Step 2: Validate and commit exported files to git

# Step 3: Deploy to target org
vlocity -sfdx.username target@org.com -job Deploy.yaml packDeploy
vlocity -sfdx.username target@org.com -job Deploy.yaml packRetry
```

---

## Conflict Resolution

### Common errors at a glance

| Symptom | Fix Command |
|---------|-------------|
| `Duplicate Results found for X WHERE Y` | `cleanOrgData` |
| `No match found for SObject.Field` | Deploy missing dependency → `packRetry` |
| `Multiple Imported Records will incorrectly create the same Salesforce Record` | Remove source duplicates → re-export |
| Missing Global Keys in org | `cleanOrgData` |
| Duplicate Global Keys in local files | `validateLocalData --fixLocalGlobalKeys` |
| `Not Found` on export | Fix source org data → re-export |
| Stale project references | `checkStaleObjects` → `refreshProject` |

### Fix commands
```bash
# Fix org-side Global Key issues (add missing, remove stale duplicates)
vlocity -sfdx.username <org> -job Job.yaml cleanOrgData

# Fix local file Global Key issues
vlocity -sfdx.username <org> -job Job.yaml validateLocalData --fixLocalGlobalKeys

# Verify all project references exist in org
vlocity -sfdx.username <org> -job Job.yaml checkStaleObjects

# Rebuild folder structure and resolve missing references
vlocity -sfdx.username <org> -job Job.yaml refreshProject
```

> Machine-readable error catalog: `errors/errors.json`
> Full human-readable error reference: `references/conflict-resolution.md`

---

## DataPack Types Quick Guide

| Type | Primary SObject | Matching Key Fields |
|------|----------------|---------------------|
| OmniScript | OmniScript__c / OmniProcess | Type, SubType, Language |
| IntegrationProcedure | OmniScript__c (IsProcedure=true) | Type, SubType, Language |
| DataRaptor | DRBundle__c / OmniDataTransform | Name |
| FlexCard / VlocityCard | VlocityCard__c | Name, Author__c, Version__c |
| Product2 | Product2 + PricebookEntry | GlobalKey__c |
| Catalog | Catalog__c | GlobalKey__c |
| CalculationMatrix | CalculationMatrix__c | Name |
| VlocityUITemplate | VlocityUITemplate__c | Name |
| DocumentTemplate | DocumentTemplate__c | GlobalKey__c |
| Rule | Rule__c | GlobalKey__c |
| AttributeCategory | AttributeCategory__c | GlobalKey__c |
| SObject | Any custom SObject | Configured per object |

> Full type reference (50+ types) with SObject details and quirks: `references/datapack-types.md`

---

## Troubleshooting

### packContinue vs packRetry — when to use which
- **packContinue** — resumes from the last checkpoint. Use when a job was interrupted (network drop, timeout, Ctrl-C). Skips already-completed items.
- **packRetry** — resets all error-state items to "ready" and reruns only them. Use after fixing an underlying issue (e.g. deployed a missing dependency).

### Namespace issues
All SOQL in job files must use the `%vlocity_namespace%__` prefix — never hardcode `vlocity_cmt__` or any specific namespace. The tool substitutes at runtime.

### Proxy environments
```properties
sf.httpProxy = http://user:pass@proxyhost:port
```

### Enforce tool version across team
In org Custom Settings: `General Setting` → Name = `VBTRequiredVersion`, Value = desired version string.

### LWC fails but metadata is correct
```yaml
keepOSActiveWhenLWCDeploymentFails: true
ignoreLWCActivationOS: true
```

### Check installed tool version
```bash
vlocity --version
npm list -g vlocity
```

---

## Skill Enhancement

This skill grows with your usage. Trigger an enhancement by saying:
- **"Add this to the vlocity skill"** — your AI assistant appends to the right reference file
- **"Remember this error pattern"** — your AI assistant adds to `errors/errors.json` + `errors-index.md`
- **"Save this as a vlocity template"** — your AI assistant adds a new file to `assets/`
- **"Update the vlocity skill with what we just found"** — general-purpose update

Every enhancement is logged with a timestamp in `CHANGELOG.md` at the skill root.

**Error catalog for external tools:** `~/.agents/skills/vlocity-build-tool/errors/errors.json`
Parse this file to match error strings and retrieve exact fix commands programmatically.
