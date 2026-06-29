# vlocity-build-tool — DataPack Types Reference

## Table of Contents
1. [Core OmniStudio Types](#core-omnistudio-types)
2. [CPQ / EPC Types](#cpq--epc-types)
3. [UI / Template Types](#ui--template-types)
4. [Rule & Logic Types](#rule--logic-types)
5. [Data & Integration Types](#data--integration-types)
6. [Other / Utility Types](#other--utility-types)
7. [Matching Key Quick Reference](#matching-key-quick-reference)

---

## Core OmniStudio Types

| Type | Primary SObjects | Matching Key Fields | Notes |
|------|-----------------|---------------------|-------|
| **OmniScript** | `OmniScript__c` / `OmniProcess` (v2) + `Element__c` | `Type__c, SubType__c, Language__c` | Includes all child Element records; activates LWC post-deploy |
| **IntegrationProcedure** | `OmniScript__c` (IsProcedure=true) / `OmniProcess` (v2) + `Element__c` | `Type__c, SubType__c, Language__c` | Backend orchestration; also compiles to LWC. Use `ProcedureKey__c` (format: `Type_SubType`) in SOQL for clean IN-list filtering instead of separate Type + SubType conditions. Always add `IsActive__c = true` filter. |
| **DataRaptor** | `DRBundle__c` / `OmniDataTransform` (v2) + `DRMapItem__c` | `Name` | Extract, Transform, Load; used inside OmniScripts and IPs |
| **FlexCard** / **VlocityCard** | `VlocityCard__c` | `Name, Author__c, Version__c` | UI card components; matching key includes Author and Version — watch for version conflicts. **Multiple versions per Name exist** — always filter `Active__c = true` in SOQL to get the active version only: `WHERE Name = 'X' AND %vlocity_namespace%__Active__c = true` |
| **OmniUiCard** | `OmniUiCard__c` | `Name` | Newer OmniStudio UI card format |
| **OmniInteractionConfig** | `OmniInteractionConfig__c` | `DeveloperName` | Interaction configuration for OmniStudio |

---

## CPQ / EPC Types

| Type | Primary SObjects | Matching Key Fields | Notes |
|------|-----------------|---------------------|-------|
| **Product2** | `Product2`, `PricebookEntry`, `ProductChildItem__c`, `AttributeAssignment__c` | `GlobalKey__c` | Most complex type; exports full product hierarchy including pricing |
| **Catalog** | `Catalog__c`, `CatalogRelationship__c`, `CatalogProductRelationship__c` | `GlobalKey__c` | Product catalog container |
| **CalculationMatrix** | `CalculationMatrix__c`, `CalculationMatrixVersion__c`, `CalculationMatrixRow__c` | `Name` | Pricing matrices; rows can be large — consider `manifestOnly` for partial exports |
| **CalculationProcedure** | `CalculationProcedure__c`, `CalculationProcedureVersion__c`, `CalculationProcedureStep__c` | `Name` | Pricing logic procedures |
| **AttributeCategory** | `AttributeCategory__c`, `Attribute__c`, `AttributeBinding__c` | `GlobalKey__c` | Product attributes and binding |
| **PricingVariable** | `PricingVariable__c` | `GlobalKey__c` | CPQ pricing variables |
| **TimePlan** | `TimePlan__c`, `TimePlanItem__c` | `GlobalKey__c` | Recurring charges and time plans |
| **TimePolicy** | `TimePolicy__c` | `GlobalKey__c` | Time-based pricing policy |
| **Promotion** | `Promotion__c`, `PromotionItem__c` | `GlobalKey__c` | Promotional pricing |
| **Offer** | `Offer__c`, `OfferItem__c` | `GlobalKey__c` | Commercial offer bundles |
| **OrderManagementConfig** | `OrderManagementConfig__c` | `DeveloperName` | Order management configuration |
| **Context** | `Context__c`, `ContextScope__c` | `GlobalKey__c` | Pricing context |
| **ContextAction** | `ContextAction__c`, `ContextActionBinding__c` | `GlobalKey__c` | Context-based action rules |

---

## UI / Template Types

| Type | Primary SObjects | Matching Key Fields | Notes |
|------|-----------------|---------------------|-------|
| **VlocityUITemplate** | `VlocityUITemplate__c` | `Name` | Legacy UI layout templates |
| **VlocityUILayout** | `VlocityUILayout__c` | `Name` | UI layout configurations |
| **VlocityStateModel** | `VlocityStateModel__c`, `VlocityStateModelVersion__c` | `Name` | State-based UI models |
| **DocumentTemplate** | `DocumentTemplate__c`, `DocumentTemplateSection__c`, `DocumentTemplateCondition__c` | `GlobalKey__c` | Quote / contract document templates |
| **VlocityCard** | `VlocityCard__c` | `Name, Author__c, Version__c` | Alias for FlexCard in older orgs. **Multiple versions per Name** — always add `AND %vlocity_namespace%__Active__c = true` to SOQL queries |
| **EmailTemplate** | `VlocityEmailTemplate__c` | `Name` | Vlocity-specific email templates |

---

## Rule & Logic Types

| Type | Primary SObjects | Matching Key Fields | Notes |
|------|-----------------|---------------------|-------|
| **Rule** | `Rule__c`, `RuleVariable__c`, `RuleAction__c` | `GlobalKey__c` | Business logic rules |
| **StoryObjectConfiguration** | `StoryObjectConfiguration__c` | `GlobalKey__c` | Story-based object configurations |
| **ManualQueue** | `ManualQueue__c` | `DeveloperName` | Manual approval queue configuration |
| **ContractType** | `ContractType__c` | `GlobalKey__c` | Contract type definitions |
| **ItemImplementation** | `ItemImplementation__c` | `GlobalKey__c` | Implementation item definitions |

---

## Data & Integration Types

| Type | Primary SObjects | Matching Key Fields | Notes |
|------|-----------------|---------------------|-------|
| **SObject** | Any custom SObject records | Configured per object type | Use for individual data records; configure matching key explicitly |
| **VlocityAttachment** | Attachment / ContentVersion | `RecordId, Name` | Attachments linked to Vlocity records |
| **OmniDataTransform** | `OmniDataTransform__c` (v2) | `Name` | v2 name for DataRaptor in newer packages |
| **IntegrationRetryPolicy** | `IntegrationRetryPolicy__c` | `DeveloperName` | Retry configuration for integrations |

---

## Other / Utility Types

| Type | Primary SObjects | Matching Key Fields | Notes |
|------|-----------------|---------------------|-------|
| **VlocityAction** | `VlocityCard__c` (sub-record) / `VlocityAction__c` | `Name` | CPQ/EPC action buttons shown on cards. **No versioning** — one record per Name, no active filter needed. Query by Name directly. |
| **VlocitySearchWidgetSetup** | `VlocitySearchWidgetSetup__c` | `Name` | Search widget configuration |
| **QueryBuilder** | `QueryBuilder__c` | `Name` | Query builder configuration |
| **OrchestrationPlan** | `OrchestrationPlan__c` | `GlobalKey__c` | Order orchestration plans |
| **OrchestrationPlanDetail** | `OrchestrationPlanDetail__c` | `GlobalKey__c` | Orchestration plan steps |
| **OrchestrationItem** | `OrchestrationItem__c` | `GlobalKey__c` | Individual orchestration items |
| **OrchestrationScenario** | `OrchestrationScenario__c` | `GlobalKey__c` | Orchestration scenario definitions |
| **OrchestrationDependencyDefinition** | `OrchestrationDependencyDefinition__c` | `GlobalKey__c` | Dependency between orchestration items |
| **OrderLineItemAction** | `OrderLineItemAction__c` | `GlobalKey__c` | Actions on order line items |
| **EntityFilter** | `EntityFilter__c` | `GlobalKey__c` | Entity-level filters |
| **BatchCalcJobDefinition** | `BatchCalcJobDefinition__c` | `DeveloperName` | Batch calculation job definitions |
| **SystemPropertySet** | `SystemPropertySet__c` | `Name` | System-level property sets |

---

## Matching Key Quick Reference

Matching Keys determine how records are upserted during deploy. They are Custom Metadata records (`VlocityMatchingKey__mdt`) in the org.

| DataPack Type | Default Match Field(s) | Override possible? |
|--------------|----------------------|--------------------|
| OmniScript / IntegrationProcedure | Type, SubType, Language | Yes (v15+) |
| DataRaptor | Name | Yes |
| FlexCard / VlocityCard | Name, Author, Version | Yes — version conflicts common |
| Product2 | GlobalKey__c | Yes |
| Catalog, AttributeCategory, Rule, Promotion | GlobalKey__c | Yes |
| CalculationMatrix, CalculationProcedure | Name | Yes |
| PricebookEntry | Product2Id, Pricebook2Id, CurrencyIsoCode | Yes |
| SObject | Configured per object | Required — must set explicitly |

### Custom Matching Key fields
| Field | API Name | Type |
|-------|----------|------|
| Object API Name | `ObjectAPIName__c` | String |
| Matching Fields | `MatchingKeyFields__c` | Comma-separated text |
| Return Field | `ReturnKeyField__c` | Always "Id" |

Custom Matching Keys defined in the org override managed package defaults (post Vlocity v15).

### Job file override (OverrideSettings)
```yaml
OverrideSettings:
  SObjects:
    Product2:
      FilterFields:
        - vlocity_namespace__JSONAttribute__c
      FolderName:
        - vlocity_namespace__GlobalKey__c
  DataPacks:
    Product2:
      SupportParallel: false
```

---

## Notes on %vlocity_namespace%

Never hardcode the managed package namespace in SOQL or SObject names. Always use `%vlocity_namespace%__` which the tool resolves at runtime to the actual org namespace (`vlocity_cmt`, `vlocity_ins`, `vlocity_ps`, etc.).

**Example:**
```yaml
query: Select Id from %vlocity_namespace%__DRBundle__c where Name LIKE '%Test'
# Becomes: Select Id from vlocity_cmt__DRBundle__c where Name LIKE '%Test'
```
