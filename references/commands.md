# vlocity-build-tool — Full Command Reference

## Command Syntax

```bash
vlocity -sfdx.username <alias>  -job <file>.yaml  <command>  [flags]
# or
vlocity -propertyfile <file>.properties  -job <file>.yaml  <command>  [flags]
```

---

## Export Commands

| Command | Description |
|---------|-------------|
| `packExport` | Export all DataPacks matching the job file queries |
| `packExportSingle` | Export a single DataPack by type + ID |
| `packExportAllDefault` | Export all DataPack types defined as defaults in the tool |

### packExport
```bash
vlocity -sfdx.username <org> -job Export.yaml packExport
# Export only one type
vlocity -sfdx.username <org> -job Export.yaml packExport -key DataRaptor
```

### packExportSingle
```bash
# No dependencies
vlocity -sfdx.username <org> -job Export.yaml packExportSingle \
  -type DataRaptor -id 0ab000000000001 -depth 0

# All dependencies
vlocity -sfdx.username <org> -job Export.yaml packExportSingle \
  -type OmniScript -id 0ab000000000002 -depth -1

# By DataPack key
vlocity -sfdx.username <org> -job Export.yaml packExportSingle \
  -key OmniScript/MACD_Move_English
```

### packExportAllDefault
```bash
vlocity -sfdx.username <org> -job Export.yaml packExportAllDefault
```

---

## Deploy Commands

| Command | Description |
|---------|-------------|
| `packDeploy` | Deploy all DataPacks in project to org |
| `packGetDiffsAndDeploy` | Deploy only DataPacks that differ from org |

### packDeploy
```bash
vlocity -sfdx.username <org> -job Deploy.yaml packDeploy
```

### packGetDiffsAndDeploy
```bash
# Deploy only items changed vs current org state
vlocity -sfdx.username <org> -job Deploy.yaml packGetDiffsAndDeploy
```

---

## Recovery / Continuation Commands

| Command | When to use |
|---------|------------|
| `packContinue` | Job was interrupted (timeout, network drop, Ctrl-C) — resume from checkpoint |
| `packRetry` | Job completed with errors after you've fixed the root cause — re-run errors only |

```bash
vlocity -sfdx.username <org> -job Job.yaml packContinue
vlocity -sfdx.username <org> -job Job.yaml packRetry
```

---

## Diff Commands

| Command | Description |
|---------|-------------|
| `packGetDiffs` | List DataPacks that differ between local project and org |

```bash
vlocity -sfdx.username <org> -job Export.yaml packGetDiffs
# Output: table of DataPackKeys with difference status
```

---

## Validation & Fix Commands

| Command | Description |
|---------|-------------|
| `validateLocalData` | Check local files for missing/duplicate Global Keys |
| `cleanOrgData` | Fix org-side Global Key issues (add missing, remove stale duplicates) |
| `checkStaleObjects` | Verify all project references exist in org or locally |
| `refreshProject` | Rebuild folder structure; resolve missing references |
| `packUpdateSettings` | Refresh DataPack settings to current tool version |

```bash
# Always run after export before committing
vlocity -sfdx.username <org> -job Job.yaml validateLocalData --fixLocalGlobalKeys

# Fix org data
vlocity -sfdx.username <org> -job Job.yaml cleanOrgData

# Check for stale references
vlocity -sfdx.username <org> -job Job.yaml checkStaleObjects

# Rebuild folder structure
vlocity -sfdx.username <org> -job Job.yaml refreshProject

# Update settings
vlocity -sfdx.username <org> -job Job.yaml packUpdateSettings
```

---

## Advanced Commands

| Command | Description |
|---------|-------------|
| `packBuildFile` | Combine all DataPacks into a single deployable JSON file |
| `packGetAllAvailableExports` | List all exportable DataPack keys in the org |
| `runJavaScript` | Execute a Node.js script with vlocity API context |
| `runApex` | Execute Anonymous Apex in the org |
| `refreshVlocityBase` | Deploy and activate base Vlocity DataPacks from managed package |
| `installVlocityInitial` | Full initial install (new orgs only — run once) |

```bash
# Build single file
vlocity -sfdx.username <org> -job Job.yaml packBuildFile
# Output: AllDataPacks.json (or configured buildFile path)

# List all available exports
vlocity -sfdx.username <org> -job Job.yaml packGetAllAvailableExports

# Run custom JS
vlocity -sfdx.username <org> -job Job.yaml runJavaScript -js scripts/myScript.js

# Run Apex
vlocity -sfdx.username <org> -job Job.yaml runApex -apex scripts/MyApex.cls

# Initialize new sandbox (ONE TIME ONLY)
vlocity -sfdx.username <org> --nojob installVlocityInitial
```

---

## CLI Flags Reference

| Flag | Type | Description |
|------|------|-------------|
| `-sfdx.username <alias>` | String | Use sf CLI authorized org |
| `-propertyfile <path>` | String | Path to property file (default: `build.properties`) |
| `-job <path>` | String | Path to job YAML file |
| `-key <Type/Name>` | String | Target specific DataPack (e.g. `DataRaptor/MyDR`) |
| `-type <Type>` | String | DataPack type for single export |
| `-id <SalesforceId>` | String | Salesforce record ID for single export |
| `-depth <Integer>` | Integer | Dependency depth: `0`=none, `-1`=all |
| `-manifest '<JSON>'` | JSON | JSON array of DataPack keys to process |
| `--json` | Flag | Output results as JSON |
| `--json-pretty` | Flag | Output results as formatted JSON |
| `--verbose` | Flag | Show additional logging detail |
| `--fixLocalGlobalKeys` | Flag | Auto-repair missing/duplicate keys locally (use with `validateLocalData`) |
| `--nojob` | Flag | Run without a job file (use CLI defaults) |
| `--simpleLogging` | Flag | Remove color from console output (CI-friendly) |
| `--sandbox` | Flag | Set login URL to `test.salesforce.com` |

---

## Log Files

| File | Content |
|------|---------|
| `VlocityBuildLog.yaml` | Summary of current command execution |
| `VlocityBuildErrors.log` | Errors from current job |
| `vlocity-temp/logs/<JobName>-<Timestamp>-<Command>.yaml` | Persistent per-run archive |
