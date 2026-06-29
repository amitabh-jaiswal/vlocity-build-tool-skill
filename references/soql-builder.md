# vlocity-build-tool — SOQL Query Builder Reference

## When to use this file

When a user wants to export specific items by SOQL (not by predefined type name), use the guided question flow below to build the correct `queries:` block. Reference the per-type field table and version options when composing the WHERE clause.

---

## Guided Question Flow

When the user says "export X" with any filtering intent:

**Step 1 — Filter by Name?**
- Exact match: `where Name = 'MyDataRaptor'`
- Pattern: `where Name LIKE 'DR_Quote%'`
- Multiple names: `where Name IN ('DR_Quote1', 'DR_Quote2')`
- No filter: export all of that type

**Step 2 — For VERSIONED types only (OmniScript, IntegrationProcedure, VlocityCard/FlexCard)**
Ask which version:

| Option | Label | When to use |
|--------|-------|-------------|
| **A** | Active only (recommended) | Normal migration — always the safe default |
| **B** | Inactive only | Migrating draft/inactive versions |
| **C** | Specific version number | "I want version 3 specifically" |
| **D** | By Salesforce ID | "I have the org record ID" — most precise, skips SOQL |
| **E** | All versions | Explicitly requested; creates multiple DataPack folders |

**Step 3 — Additional filter?**
- OmniScript/IP: filter by `Type__c` and/or `SubType__c` (e.g. `Type__c = 'MACD'`)
- VlocityCard: filter by `Author__c` (e.g. `Author__c = 'admin'`)
- Product2: filter by `ProductCode` or `GlobalKey__c`

---

## Per-Type SOQL Field Reference

All fields use `%vlocity_namespace%__` prefix at runtime — never hardcode the actual namespace.

| Type | `VlocityDataPackType` | Primary SObject | Key WHERE fields |
|------|----------------------|-----------------|--------------------|
| **OmniScript** | `OmniScript` | `%vlocity_namespace%__OmniScript__c` | `Name`, `%vlocity_namespace%__Type__c`, `%vlocity_namespace%__SubType__c`, `%vlocity_namespace%__Language__c`, `%vlocity_namespace%__IsActive__c`, `%vlocity_namespace%__VersionNumber__c` |
| **IntegrationProcedure** | `IntegrationProcedure` | `%vlocity_namespace%__OmniScript__c` | `Name`, `%vlocity_namespace%__Type__c`, `%vlocity_namespace%__SubType__c`, `%vlocity_namespace%__Language__c`, `%vlocity_namespace%__IsActive__c`, `%vlocity_namespace%__VersionNumber__c` |
| **DataRaptor** | `DataRaptor` | `%vlocity_namespace%__DRBundle__c` | `Name` |
| **FlexCard / VlocityCard** | `VlocityCard` | `%vlocity_namespace%__VlocityCard__c` | `Name`, `%vlocity_namespace%__Author__c`, `%vlocity_namespace%__Version__c`, `%vlocity_namespace%__Active__c` |
| **VlocityAction** | `VlocityAction` | `%vlocity_namespace%__VlocityAction__c` | `Name` |
| **CalculationMatrix** | `CalculationMatrix` | `%vlocity_namespace%__CalculationMatrix__c` | `Name` |
| **CalculationProcedure** | `CalculationProcedure` | `%vlocity_namespace%__CalculationProcedure__c` | `Name` |
| **VlocityStateModel** | `VlocityStateModel` | `%vlocity_namespace%__VlocityStateModel__c` | `Name` |
| **Product2** | `Product2` | `Product2` | `Name`, `ProductCode`, `%vlocity_namespace%__GlobalKey__c` |
| **Catalog** | `Catalog` | `%vlocity_namespace%__Catalog__c` | `Name`, `%vlocity_namespace%__GlobalKey__c` |
| **Rule** | `Rule` | `%vlocity_namespace%__Rule__c` | `Name`, `%vlocity_namespace%__GlobalKey__c` |
| **DocumentTemplate** | `DocumentTemplate` | `%vlocity_namespace%__DocumentTemplate__c` | `Name`, `%vlocity_namespace%__GlobalKey__c` |
| **VlocityUITemplate** | `VlocityUITemplate` | `%vlocity_namespace%__VlocityUITemplate__c` | `Name` |
| **VlocityUILayout** | `VlocityUILayout` | `%vlocity_namespace%__VlocityUILayout__c` | `Name` |
| **AttributeCategory** | `AttributeCategory` | `%vlocity_namespace%__AttributeCategory__c` | `Name`, `%vlocity_namespace%__GlobalKey__c` |
| **OrchestrationPlan** | `OrchestrationPlan` | `%vlocity_namespace%__OrchestrationPlan__c` | `Name`, `%vlocity_namespace%__GlobalKey__c` |
| **Promotion** | `Promotion` | `%vlocity_namespace%__Promotion__c` | `Name`, `%vlocity_namespace%__GlobalKey__c` |

> **Note:** CalculationMatrix, CalculationProcedure, and VlocityStateModel store versions as CHILD records inside the DataPack — they do NOT have multiple top-level DataPacks per Name. No version filter needed in SOQL for these types.

---

## Version Selection — Full Examples

### OmniScript / IntegrationProcedure

```yaml
# Option A — Active only (recommended default)
queries:
  - VlocityDataPackType: OmniScript
    query: >
      Select Id from %vlocity_namespace%__OmniScript__c
      where %vlocity_namespace%__Type__c = 'MACD'
      AND %vlocity_namespace%__IsActive__c = true

# Option B — Inactive / draft versions only
queries:
  - VlocityDataPackType: OmniScript
    query: >
      Select Id from %vlocity_namespace%__OmniScript__c
      where %vlocity_namespace%__Type__c = 'MACD'
      AND %vlocity_namespace%__IsActive__c = false

# Option C — Specific version number
queries:
  - VlocityDataPackType: OmniScript
    query: >
      Select Id from %vlocity_namespace%__OmniScript__c
      where %vlocity_namespace%__Type__c = 'MACD'
      AND %vlocity_namespace%__SubType__c = 'Move'
      AND %vlocity_namespace%__VersionNumber__c = 3

# Option D — By Salesforce ID (skip SOQL, use packExportSingle)
# vlocity -sfdx.username <org> -job Export.yaml packExportSingle \
#   -type OmniScript -id 0abXXXXXXXXXXXXX -depth 0

# Option E — All versions (no filter — exports every version per Type/SubType/Language)
queries:
  - VlocityDataPackType: OmniScript
    query: >
      Select Id from %vlocity_namespace%__OmniScript__c
      where %vlocity_namespace%__Type__c = 'MACD'
```

---

### VlocityCard / FlexCard

```yaml
# Option A — Active version only (recommended)
queries:
  - VlocityDataPackType: VlocityCard
    query: >
      Select Id from %vlocity_namespace%__VlocityCard__c
      where Name = 'cpq-header'
      AND %vlocity_namespace%__Active__c = true

# Option B — Inactive versions only
queries:
  - VlocityDataPackType: VlocityCard
    query: >
      Select Id from %vlocity_namespace%__VlocityCard__c
      where Name = 'cpq-header'
      AND %vlocity_namespace%__Active__c = false

# Option C — Specific version number
queries:
  - VlocityDataPackType: VlocityCard
    query: >
      Select Id from %vlocity_namespace%__VlocityCard__c
      where Name = 'cpq-header'
      AND %vlocity_namespace%__Version__c = 5

# Option D — By Salesforce ID
# vlocity -sfdx.username <org> -job Export.yaml packExportSingle \
#   -type VlocityCard -id 0abXXXXXXXXXXXXX -depth 0

# Option E — All versions (all Name+Author+Version combinations)
queries:
  - VlocityDataPackType: VlocityCard
    query: >
      Select Id from %vlocity_namespace%__VlocityCard__c
      where Name = 'cpq-header'
```

---

### Non-versioned types — simple examples

```yaml
# DataRaptor — by name pattern
queries:
  - VlocityDataPackType: DataRaptor
    query: Select Id from %vlocity_namespace%__DRBundle__c where Name LIKE 'DR_Quote%'

# DataRaptor — multiple specific names
queries:
  - VlocityDataPackType: DataRaptor
    query: >
      Select Id from %vlocity_namespace%__DRBundle__c
      where Name IN ('DR_GetQuoteLines', 'DR_UpdateQuote', 'DR_CloseOrder')

# VlocityAction — by name list
queries:
  - VlocityDataPackType: VlocityAction
    query: >
      Select Id from %vlocity_namespace%__VlocityAction__c
      where Name IN ('SubmitOrder', 'CancelOrder')

# CalculationMatrix — by name
queries:
  - VlocityDataPackType: CalculationMatrix
    query: Select Id from %vlocity_namespace%__CalculationMatrix__c where Name LIKE 'PriceMatrix%'

# Product2 — by GlobalKey
queries:
  - VlocityDataPackType: Product2
    query: >
      Select Id from Product2
      where %vlocity_namespace%__GlobalKey__c IN ('uuid-1', 'uuid-2')

# Product2 — by ProductCode
queries:
  - VlocityDataPackType: Product2
    query: Select Id from Product2 where ProductCode LIKE 'BROADBAND%'
```

---

## SOQL Pattern Quick Reference

| Pattern | Syntax | Example |
|---------|--------|---------|
| Exact match | `= 'Value'` | `where Name = 'MyDR'` |
| Starts with | `LIKE 'Prefix%'` | `where Name LIKE 'DR_%'` |
| Contains | `LIKE '%Keyword%'` | `where Name LIKE '%Quote%'` |
| Multiple values | `IN ('A','B','C')` | `where Name IN ('DR1','DR2')` |
| Boolean active | `= true` / `= false` | `where IsActive__c = true` |
| Version number | `= N` | `where VersionNumber__c = 3` |
| Combine filters | `AND` | `where Type__c = 'X' AND IsActive__c = true` |

> All SOQL must use `%vlocity_namespace%__` prefix for managed package fields and objects. Never hardcode `vlocity_cmt__` or any specific namespace.
