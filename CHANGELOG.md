# vlocity-build-tool Skill Changelog

Each line = one enhancement. Format: `DATE | CHANGE | FILE`

---

2026-06-26 | Initial skill creation with 11 files: SKILL.md, references (commands, datapack-types, job-file-options, conflict-resolution), errors catalog (errors.json, errors-index.md), and asset templates | All files
2026-06-26 | Added Session Setup Step 3: dependency depth question (maxDepth / manifestOnly) asked before writing any job file. Updated Export by type example, manifest example, Export Workflow note, Deploy Workflow note. Confirmed ignoreDependencies is NOT a valid attribute. | SKILL.md
2026-06-26 | Corrected Step 3: dependency question is now ALWAYS asked for every export (critical — never skip), but only once per session for deploys. | SKILL.md
2026-06-26 | Added active-version query guidance: VlocityCard requires Active__c = true filter (multiple versions per Name); VlocityAction has no versioning. Added "Active version queries" table and examples to SKILL.md Job File Authoring section. Updated datapack-types.md VlocityCard rows and added VlocityAction row. | SKILL.md, references/datapack-types.md
2026-06-26 | Added SOQL query builder guidance + version selection options A–E (active, inactive, specific version, by ID, all versions) for OmniScript, IntegrationProcedure, VlocityCard. Created new references/soql-builder.md with full per-type filterable fields, complete SOQL examples, and SOQL pattern quick-reference. Expanded SKILL.md active-version table to correctly cover all 3 versioned types and clarify that CalculationMatrix/Procedure/VlocityStateModel do NOT need version SOQL filters. Updated export template SOQL examples. | SKILL.md, references/soql-builder.md, assets/job-export-template.yaml
2026-06-26 | Added ProcedureKey__c guidance for IntegrationProcedure: use compound key (Type_SubType format) in SOQL IN-list instead of separate Type__c + SubType__c conditions. Updated datapack-types.md IntegrationProcedure row and SKILL.md SOQL query builder step 3. | SKILL.md, references/datapack-types.md
