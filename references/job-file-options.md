# vlocity-build-tool — Job File Options Reference

## Required

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `projectPath` | String | **required** | Absolute or relative path to the DataPacks project folder |

---

## Common Options

| Option | Type | Default | Description | Example |
|--------|------|---------|-------------|---------|
| `expansionPath` | String | `.` | Secondary folder within projectPath for expanded DataPacks | `datapacks` |
| `queries` | Array | — | Types or SOQL queries to export | see below |
| `manifest` | Array | — | Specific DataPackKeys to include | `['DataRaptor/MyDR']` |
| `manifestOnly` | Boolean | `false` | Export ONLY items explicitly listed in manifest (no extra dependencies) | `true` |
| `maxDepth` | Integer | `-1` | Dependency traversal depth. `-1` = all, `0` = none | `0` |
| `activate` | Boolean | `true` | Activate all imported items after deploy | `false` |
| `gitCheck` | Boolean | `false` | Deploy only DataPacks changed since last git commit | `true` |
| `gitCheckKey` | String | — | Scope `gitCheck` to one folder/type name | `DataRaptor` |

---

## Export Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `defaultMaxParallel` | Integer | `1` | Number of parallel export processes |
| `exportBuildFile` | String | — | Write raw export output to this file (not directly deployable) |

---

## Deploy Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `maximumDeployCount` | Integer | `1000` | Max DataPacks per single deploy batch |
| `autoUpdateSettings` | Boolean | `true` | Run `packUpdateSettings` before every deploy |
| `useVlocityTriggers` | Boolean | `true` | Toggle Vlocity triggers on/off during deploy |
| `supportForceDeploy` | Boolean | `false` | Deploy a DataPack even if its parent failed |
| `ignoreAllErrors` | Boolean | `false` | Continue deploy despite errors (not recommended for production) |
| `buildFile` | String | `AllDataPacks.json` | Output filename for `packBuildFile` command |

---

## LWC / Compilation Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `ignoreLWCActivationOS` | Boolean | `false` | Skip OmniScript LWC compilation after activation |
| `ignoreLWCActivationCards` | Boolean | `false` | Skip FlexCard LWC compilation after activation |
| `keepOSActiveWhenLWCDeploymentFails` | Boolean | `false` | Keep OmniScript active even if LWC compilation fails |
| `lwcCompilerVersion` | String | latest | Pin a specific LWC compiler version (e.g. `900.469`) |
| `puppeteerHeadless` | Boolean | `true` | Run Chrome headless for LWC compilation |
| `puppeteerExecutablePath` | String | — | Path to a custom Chrome binary |
| `useSfCli` | Boolean | `false` | Use own sf CLI instance for LWC deployment |

---

## Authentication Options (in job file)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `oauthConnection` | Boolean | `false` | Use OAuth authentication (required when using `-sf.accessToken`) |
| `npmAuthKey` | String | — | Auth key for Vlocity's private NPM registry (LWC compiler) |

---

## Apex & JavaScript Hooks

| Option | Type | Description | Example |
|--------|------|-------------|---------|
| `preJobApex` | Object | Run Apex BEFORE the job starts, keyed by operation | `Deploy: MyScript.cls` |
| `postJobApex` | Object | Run Apex AFTER the job completes, keyed by operation | `Deploy: CleanupScript.cls` |
| `postStepApex` | Object | Run Apex after each DataPack step, keyed by operation | `Deploy: EPCUpdate.cls` |
| `preJobJavaScript` | String | Run Node.js script before job (path relative to projectPath) | `scripts/pre.js` |
| `postJobJavaScript` | String | Run Node.js script after job completes | `scripts/post.js` |

### Hook keys
Operations that can be used as hook keys: `Export`, `Deploy`, `Delete`

### JavaScript hook signature
```javascript
module.exports = function(vlocity, currentContextData, jobInfo, callback) {
  // vlocity.jsForceConnection available for Salesforce API calls
  callback();
};
```

---

## Override Settings

Override per-type DataPack behavior. Rarely needed; consult Vlocity documentation for your specific case.

```yaml
OverrideSettings:
  DataPacks:
    Product2:
      SupportParallel: false        # Force sequential processing for this type
      
  SObjects:
    Product2:
      FilterFields:
        - vlocity_namespace__JSONAttribute__c   # Exclude these fields from export
      FolderName:
        - vlocity_namespace__GlobalKey__c       # Use this field as folder name
```

---

## Queries Reference

### Pre-defined type names (use exactly as-is)
```yaml
queries:
  - DataRaptor
  - OmniScript
  - IntegrationProcedure
  - FlexCard
  - VlocityCard
  - Product2
  - Catalog
  - CalculationMatrix
  - CalculationProcedure
  - AttributeCategory
  - DocumentTemplate
  - VlocityUITemplate
  - VlocityUILayout
  - Rule
  - Promotion
  - Offer
  - TimePlan
  - TimePolicy
  - PricingVariable
  - OrchestrationPlan
  - OrchestrationScenario
  - ManualQueue
  - ContractType
  - StoryObjectConfiguration
  - SystemPropertySet
  - BatchCalcJobDefinition
  - QueryBuilder
  - VlocitySearchWidgetSetup
  - OmniInteractionConfig
```

### Explicit SOQL query format
```yaml
queries:
  - VlocityDataPackType: DataRaptor
    query: Select Id from %vlocity_namespace%__DRBundle__c where Name LIKE '%Migration'
  - VlocityDataPackType: OmniScript
    query: Select Id from %vlocity_namespace%__OmniScript__c where Type__c = 'MACD'
```

---

## Complete Example Job Files

### Export job — all types
```yaml
projectPath: ./vlocity
queries:
  - DataRaptor
  - OmniScript
  - IntegrationProcedure
  - FlexCard
  - Product2
maxDepth: -1
defaultMaxParallel: 1
```

### Export job — specific items via manifest
```yaml
projectPath: ./vlocity
manifest:
  - DataRaptor/GetQuoteLineItems
  - OmniScript/MACD_Move_English
  - Product2/7e0b4fa5-4290-d439-ba96-f1a1c3708b0b
manifestOnly: true
maxDepth: 0
```

### Deploy job — full with hooks
```yaml
projectPath: ./vlocity
activate: true
maximumDeployCount: 1000
autoUpdateSettings: true
useVlocityTriggers: true
ignoreLWCActivationOS: false
puppeteerHeadless: true
preJobApex:
  Deploy: DeactivateTemplatesAndLayouts.cls
postStepApex:
  Deploy: EPCProductJSONUpdate.cls
```

### Deploy job — CI differential
```yaml
projectPath: ./vlocity
activate: true
gitCheck: true
maximumDeployCount: 500
ignoreAllErrors: false
```
