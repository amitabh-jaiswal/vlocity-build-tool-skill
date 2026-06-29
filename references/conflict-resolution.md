# vlocity-build-tool — Conflict Resolution Reference

## Quick Lookup: Error → Fix

| Error Pattern | Category | Severity | Cause | Fix Command |
|---------------|----------|----------|-------|-------------|
| `Duplicate Results found for * WHERE *` | global-key | Blocking | Multiple org records share the same Global Key | `cleanOrgData` |
| `No match found for *.* = *` | matching-key | Blocking | Referenced record not in target org | Deploy dependency → `packRetry` |
| `Multiple Imported Records will incorrectly create the same Salesforce Record` | data-integrity | Blocking | Source data has duplicates before export | Remove source duplicates → re-export |
| `Not Found` (during export) | dependency | Blocking | Referenced object deleted or renamed in source org | Fix source org data → re-export |
| Missing Global Keys in org (blank GlobalKey__c) | global-key | Blocking | Vlocity triggers were off when records were created | `cleanOrgData` |
| Duplicate Global Keys in local JSON files | global-key | Blocking | Export captured duplicate keys | `validateLocalData --fixLocalGlobalKeys` |
| `Error: Stale object reference * not found` | dependency | Warning | Local project references a record that no longer exists in org | `checkStaleObjects` → `refreshProject` |
| `Error: Parent record not found for *` | dependency | Blocking | Parent DataPack failed and `supportForceDeploy` is false | Fix parent → `packRetry` |
| LWC compilation fails after activation | lwc | Warning | Puppeteer/Chrome not available or LWC compiler version mismatch | Set `ignoreLWCActivationOS: true` or `keepOSActiveWhenLWCDeploymentFails: true` |
| `Error: required field missing on * in VlocityMatchingKey` | matching-key | Blocking | Matching Key references a field that doesn't exist in org | Update or add the Matching Key custom metadata record |
| `Session expired or invalid` | auth | Blocking | Salesforce session timed out mid-job | Re-auth → `packContinue` |
| Proxy connection error / ECONNREFUSED | network | Blocking | Corporate proxy not configured | Add `sf.httpProxy` to property file |

---

## Detailed Fix Procedures

### ERR-001: Duplicate Global Keys in org

**Error text:** `Duplicate Results found for DRBundle__c WHERE vlocity_cmt__GlobalKey__c = '<key>'`

**Cause:** Two or more records in the org share the same GlobalKey__c value. This happens when Vlocity triggers were disabled during record creation, allowing duplicates to form.

**Fix:**
```bash
vlocity -sfdx.username <org> -job Job.yaml cleanOrgData
```
`cleanOrgData` adds missing Global Keys to records that lack them and removes stale duplicates. Safe to run multiple times.

**Verify:** Re-run `packExport` — the error should not recur.

---

### ERR-002: No match found (missing dependency)

**Error text:** `No match found for OmniScript__c.Type__c = 'MACD' SubType__c = 'Move' Language__c = 'English'`

**Cause:** The DataPack references another DataPack (a dependency) that hasn't been deployed to the target org yet.

**Fix:**
1. Identify what's missing from the error message (Type, SubType, Language or Name).
2. Deploy the missing DataPack first:
   ```bash
   vlocity -sfdx.username <org> -job Deploy.yaml packExportSingle -key OmniScript/MACD_Move_English
   vlocity -sfdx.username <org> -job Deploy.yaml packDeploy
   ```
3. Then retry the original deploy:
   ```bash
   vlocity -sfdx.username <org> -job Deploy.yaml packRetry
   ```

**Verify:** `packRetry` completes without the same error.

---

### ERR-003: Duplicate records in source data

**Error text:** `Multiple Imported Records will incorrectly create the same Salesforce Record`

**Cause:** The source org contains duplicate records with the same matching key values. The export captured both, and deploy can't distinguish which to use.

**Fix:**
1. In the **source org**, identify and delete the duplicate record.
2. Re-export from the source org:
   ```bash
   vlocity -sfdx.username source@org.com -job Export.yaml packExport
   ```
3. Commit the clean export and redeploy.

---

### ERR-004: Duplicate Global Keys in local files

**Error text:** `[validateLocalData] Duplicate GlobalKey found: '<key>' in DataRaptor/MyDR`

**Cause:** Two local JSON files contain the same GlobalKey value, likely from a botched export or manual file copy.

**Fix:**
```bash
vlocity -sfdx.username <org> -job Job.yaml validateLocalData --fixLocalGlobalKeys
```
This auto-reassigns new unique keys to duplicates.

**Verify:** Re-run `validateLocalData` (without `--fixLocalGlobalKeys`) — should report no issues.

---

### ERR-005: Stale object references

**Error text:** `Error: Stale object reference 'Product2/abc123' not found in local project`

**Cause:** The project folder references a DataPack that was deleted or renamed locally.

**Fix:**
```bash
# Step 1: Identify all stale references
vlocity -sfdx.username <org> -job Job.yaml checkStaleObjects

# Step 2: Rebuild folder structure
vlocity -sfdx.username <org> -job Job.yaml refreshProject
```

---

### ERR-006: LWC compilation failure

**Error text:** `Error activating LWC for OmniScript: <details>`

**Cause:** Puppeteer can't launch Chrome, or the LWC compiler version doesn't match the org's package version.

**Fixes (in order of preference):**

Option A — Skip LWC compilation (DataPack still activates, but no LWC component):
```yaml
ignoreLWCActivationOS: true
ignoreLWCActivationCards: true
```

Option B — Keep active even if LWC fails:
```yaml
keepOSActiveWhenLWCDeploymentFails: true
```

Option C — Pin the compiler version to match your org's package version:
```yaml
lwcCompilerVersion: "900.469"
```

Option D — Specify Chrome binary explicitly:
```yaml
puppeteerExecutablePath: /usr/bin/google-chrome
puppeteerHeadless: true
```

---

### ERR-007: Authentication / session errors

**Error text:** `INVALID_SESSION_ID` or `Session expired or invalid`

**Cause:** The Salesforce session expired during a long-running job.

**Fix:**
1. Re-authenticate your org with sf CLI:
   ```bash
   sf org login web --alias <alias>
   # or for sandbox
   sf org login web --alias <alias> --instance-url https://test.salesforce.com
   ```
2. Resume the interrupted job:
   ```bash
   vlocity -sfdx.username <alias> -job Job.yaml packContinue
   ```

---

### ERR-008: Network / proxy errors

**Error text:** `ECONNREFUSED` or `connect ETIMEDOUT`

**Cause:** Corporate proxy not configured.

**Fix:** Add to your property file:
```properties
sf.httpProxy = http://proxyhost:port
# with auth:
sf.httpProxy = http://user:pass@proxyhost:port
```

---

## packContinue vs packRetry Decision Tree

```
Job failed or was interrupted?
│
├── Was it interrupted mid-job (Ctrl-C, network drop, timeout)?
│   → Use packContinue  (resumes from last checkpoint, skips completed items)
│
└── Did it complete but with errors in specific DataPacks?
    ├── Have you fixed the underlying issue (deployed dependency, cleaned org data)?
    │   → Use packRetry  (resets error items to ready, reruns only those)
    └── Have you NOT fixed the issue yet?
        → Fix the issue first, THEN use packRetry
```

---

## Diagnostic Commands

```bash
# See what errors were recorded
cat VlocityBuildErrors.log

# Full job log
cat VlocityBuildLog.yaml

# Historical logs
ls vlocity-temp/logs/

# List all exportable keys in org (to check what's available)
vlocity -sfdx.username <org> -job Job.yaml packGetAllAvailableExports

# Check local data integrity
vlocity -sfdx.username <org> -job Job.yaml validateLocalData

# Check all project references exist
vlocity -sfdx.username <org> -job Job.yaml checkStaleObjects
```

---

> Machine-readable version of all error patterns: `../errors/errors.json`
