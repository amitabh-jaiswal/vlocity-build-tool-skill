# vlocity-build-tool — Error Index

Quick-reference table. Machine-readable source: `errors.json`

| ID | Error Pattern | Category | Severity | Fix Summary |
|----|--------------|----------|----------|-------------|
| ERR-001 | `Duplicate Results found for * WHERE *` | global-key | Blocking | `cleanOrgData` |
| ERR-002 | `No match found for *.* = *` | matching-key | Blocking | Deploy dependency → `packRetry` |
| ERR-003 | `Multiple Imported Records will incorrectly create the same Salesforce Record` | data-integrity | Blocking | Remove source duplicate → re-export → redeploy |
| ERR-004 | `Not Found` (during export) | dependency | Blocking | Fix source org data → re-export |
| ERR-005 | `*Duplicate GlobalKey*` | global-key | Blocking | `validateLocalData --fixLocalGlobalKeys` |
| ERR-006 | `*Stale object reference*not found*` | dependency | Warning | `checkStaleObjects` → `refreshProject` |
| ERR-007 | `*Error activating LWC*` | lwc | Warning | Set `ignoreLWCActivationOS: true` or pin `lwcCompilerVersion` |
| ERR-008 | `INVALID_SESSION_ID` | auth | Blocking | Re-auth with `sf org login web` → `packContinue` |
| ERR-009 | `Session expired or invalid` | auth | Blocking | Re-auth with `sf org login web` → `packContinue` |
| ERR-010 | `ECONNREFUSED*` | network | Blocking | Add `sf.httpProxy` to property file |
| ERR-011 | `connect ETIMEDOUT*` | network | Blocking | Add `sf.httpProxy` → `packContinue` |
| ERR-012 | `*required field missing on * in VlocityMatchingKey*` | matching-key | Blocking | Fix VlocityMatchingKey__mdt record in org → `packRetry` |

---

## Categories

| Category | Description |
|----------|-------------|
| `global-key` | Issues with GlobalKey__c values — missing, duplicate, or stale |
| `matching-key` | Issues with VlocityMatchingKey__mdt configuration |
| `dependency` | Missing or stale references between DataPacks or org records |
| `lwc` | LWC compilation failures after OmniScript/FlexCard activation |
| `auth` | Salesforce session or authentication problems |
| `network` | Proxy, firewall, or connectivity issues |
| `data-integrity` | Duplicate data in source or target org |

## Adding New Errors

When a new error is found and resolved, add an entry to `errors.json` using the next `ERR-NNN` id, then add a row to this table and log it in `../CHANGELOG.md`.
