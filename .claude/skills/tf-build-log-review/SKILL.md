---
name: tf-build-log-review
description: "Read-only review of a GCP Cloud Build log for a Terraform plan or apply. Use when given a Cloud Build URL or build ID (or a lower-env and prod pair) to find destroys, cascades, in-place updates that delete data, access-breaking IAM, missing groups, naming anomalies and plans that cannot be trusted (pipeline, repo, platform) across BigQuery, Dataproc, Composer, GCS and IAM, and produce a ticket-ready BLOCK/REVIEW/PASS report."
---

# Terraform Cloud Build log review

Review the build like a platform architect who has already been burned once: a BigQuery dataset got the wrong name, the prod plan showed the replacement, nobody caught it in a long log, and apply failed on a protected dataset. Make that impossible to miss, and go further: a plan can look clean while it hides a change, differs from what will actually be applied, or will be rejected by GCP halfway through. Find every change that can delete data, break access, or fail apply halfway; prove whether the plan itself can be trusted; check it against live GCP; and hand back a report a teammate can paste into a Jira ticket.

## Non-negotiables

1. **Read-only.** Run only the commands in the allowlist. Never run `terraform`. Never create, update, delete or set anything in GCP, Git, Jira or Confluence. The only local writes allowed are scratch files in the work dir (outside the repo).
2. **Evidence or it did not happen.** Every finding cites log line numbers (or `file:line` for repo findings) and the exact lines (`before -> after`).
3. **Destroys are never summarized away.** Every destroy, replace or data-deleting update of a critical resource gets its own row at the top of the report.
4. **Unknown is not safe.** `(known after apply)` or `(sensitive value)` on an identity or access field, a permission-denied live check, a commit that is not available locally, or an inventory that does not reconcile is UNVERIFIED, never OK.
5. **Account for 100% of the plan.** For every plan in the log, the parsed inventory must reconcile with Terraform's `Plan:` line.
6. **A green build is not evidence.** The plan is trusted only after the plan trust checks (Step 5) pass.
7. **Do not paste the raw log into chat.** Work from files, the index and line ranges.
8. **No secrets in output.** Redact anything that looks like a key, token, password, private key or connection string.

## Team config (edit once, commit with the skill)

```yaml
env_markers:                 # token -> env; matched against substitutions, var-files, workspaces, project IDs, names, SQL
  prod: [prod, prd]
  uat:  [uat, stg, stage, preprod, qa]
  dev:  [dev, sbx, sandbox, test]
env_projects:                # optional: known project IDs per env; sharpens cross-env checks
  prod: []
  uat:  []
  dev:  []
dataset_naming_regex: ""     # optional. Blank = infer the convention from sibling datasets in the same project
protected_names: []          # datasets, buckets, SAs that must never be destroyed in any env
runtime_service_accounts: [] # Composer / Dataproc / pipeline SAs; losing a role on these = outage
large_plan_threshold: 50     # total changes above this = suggest splitting the PR
max_plan_age_hours: 24       # reviewed plan older than this when apply starts = stale
```

If a value is blank, infer it and state what you inferred in the report header.

## Inputs

- **Single mode:** one Cloud Build URL or build ID.
- **Compare mode:** two builds of the same commit, lower env first, then prod (see Step 12).
- Optional: PR link or Jira key for the report header.

Accepted URL shapes:

- `https://console.cloud.google.com/cloud-build/builds;region=<REGION>/<BUILD_ID>?project=<PROJECT>`
- `https://console.cloud.google.com/cloud-build/builds/<BUILD_ID>?project=<PROJECT>` (global region)

If the project is numeric, resolve it with `gcloud projects describe <NUMBER> --format="value(projectId)"`. If anything cannot be derived, ask once for the missing piece. If gcloud asks for reauthentication, tell the user to run `gcloud auth login` and stop.

## Command allowlist (read-only)

| Purpose | Allowed |
|---|---|
| Build | `gcloud builds describe`, `gcloud builds log`, `gcloud builds list`, `gcloud builds triggers describe` |
| Logs | `gcloud logging read`, `gcloud storage cat` (build log and plan artifact objects only) |
| BigQuery | `bq show`, `bq ls` (no `bq query`, `bq rm`, `bq mk`, `bq update`) |
| IAM / identity | `gcloud projects describe`, `gcloud projects get-iam-policy`, `gcloud iam service-accounts describe`, `gcloud identity groups describe` |
| Platform | `gcloud org-policies describe <CONSTRAINT> --project=<P> --effective`, `gcloud services list --enabled`, `gcloud compute regions describe` |
| Services | `gcloud composer environments describe`, `gcloud dataproc clusters describe`, `gcloud metastore services describe`, `gcloud storage buckets describe` |
| Repo | `git log`, `git show`, `git diff`, `git grep`, `git ls-tree`, `git cat-file` (no fetch, pull, checkout, commit, push) |
| Files | `Get-Content`, `Select-String`, `Import-Csv`, `ConvertFrom-Json`, `grep`, `sed -n`, `awk` on files in the work dir |

Anything else: do not run it. If the analysis seems to need it, say what and why in the report.

## Shell notes

- Commands are PowerShell (Windows PowerShell 5.1 and PowerShell 7). Each block is self-contained: set the variables at its top to the values from Step 1, and it reloads what it needs from the work dir. Run each block as one command.
- Windows PowerShell can strip embedded double quotes when calling `gcloud` (a .cmd file). If a filter with quotes fails or returns nothing, retry with each `"` escaped as `\"`.
- Bash-only agents: normalize with the `sed` line in Step 3 and build the index with `grep -nE` using the same patterns; do the counting and comparisons by reading the outputs.

## Workflow

### Step 1. Resolve the build

```powershell
$Url     = '<cloud build url>'
$BuildId = [regex]::Match($Url, '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}').Value
$Region  = [regex]::Match($Url, ';region=([a-z0-9-]+)').Groups[1].Value; if (-not $Region) { $Region = 'global' }
$Project = [regex]::Match($Url, '[?&]project=([^&#]+)').Groups[1].Value
$Work    = Join-Path ([IO.Path]::GetTempPath()) "tfreview/$BuildId"
New-Item -ItemType Directory -Force -Path $Work | Out-Null
gcloud builds describe $BuildId --region=$Region --project=$Project --format=json | Set-Content "$Work/build.json" -Encoding utf8
"Work=$Work BuildId=$BuildId Region=$Region Project=$Project"
```

From `build.json` record: `status`, `createTime`, `finishTime`, `buildTriggerId`, `serviceAccount`, `substitutions` (env keys such as `_ENV`, `_ENVIRONMENT`, `_TF_WORKSPACE`, var-file keys, plus `COMMIT_SHA`, `BRANCH_NAME`, `REPO_NAME`, `_PR_NUMBER`), each step's `id`, `entrypoint`, `args`, `status`, `options.logging`, `logsBucket`, `artifacts`.

**Target env.** Derive from, in order: substitutions, step args (`-var-file=`, `workspace select`, `-chdir=`, backend `prefix`), project ID tokens, `env_projects`. Map with `env_markers`. If signals disagree, that is H02. If status is `WORKING` or `QUEUED`, review what exists and mark the report PARTIAL.

### Step 2. Fetch the log

Stop at the first method that yields a non-empty file containing `Terraform`.

A. Default:
```powershell
gcloud builds log $BuildId --region=$Region --project=$Project 2> "$Work/fetch.err" | Set-Content "$Work/raw.log" -Encoding utf8
```

B. If `options.logging` is `CLOUD_LOGGING_ONLY`, or A failed or came back empty. Use an explicit time window: `gcloud logging read` silently returns only the last 1 day by default.
```powershell
$Start  = gcloud builds describe $BuildId --region=$Region --project=$Project --format='value(createTime)'
$Filter = 'resource.type="build" AND resource.labels.build_id="{0}" AND timestamp>="{1}"' -f $BuildId, $Start
gcloud logging read $Filter --project=$Project --order=asc --format='value(textPayload)' | Set-Content "$Work/raw.log" -Encoding utf8
```
This path loses the `Starting Step` markers, so step-level checks in Step 5 become UNVERIFIED unless step boundaries are clear from the text.

C. If `logsBucket` is set and A failed: `gcloud storage cat "<logsBucket>/log-$BuildId.txt"` into `raw.log`.

D. Last resort: ask the user to download the log from the build page and give you the file path.

### Step 3. Normalize

Strip ANSI color codes and the `Step #N - "id": ` prefix. Keep the `Starting Step #N` lines; they mark step boundaries.

```powershell
$Work = '<work dir>'
$esc = [char]27
Get-Content "$Work/raw.log" | ForEach-Object {
  ($_ -replace "$esc\[[0-9;]*[A-Za-z]", '') -replace '^Step #\d+( - "[^"]*")?: ?', ''
} | Set-Content "$Work/clean.log" -Encoding utf8
```

Bash: `sed -E 's/\r$//; s/\x1b\[[0-9;]*[A-Za-z]//g; s/^Step #[0-9]+( - "[^"]*")?: ?//' "$WORK/raw.log" > "$WORK/clean.log"`

If the log contains a JSON plan (a line with `"resource_changes"`), use it as the primary source: for each `resource_changes[]` take `address`, `type`, `change.actions`, `change.replace_paths` and identity fields from `change.before` / `change.after`. Use the text plan only for context.

### Step 4. Index, inventory, reconcile

One script. Set `$Target` from Step 1 and `$Markers` from the team config.

```powershell
$Work    = '<work dir>'
$Target  = '<prod|uat|dev>'
$Markers = @{ prod = @('prod','prd'); uat = @('uat','stg','stage','preprod','qa'); dev = @('dev','sbx','sandbox','test') }
$Log     = "$Work/clean.log"

$other = ($Markers.Keys | Where-Object { $_ -ne $Target } | ForEach-Object { $Markers[$_] }) -join '|'
$P = [ordered]@{
  HDR   = '# \S+( \(deposed object \w+\))? (will be created|will be destroyed|will be updated in-place|must be replaced|will be replaced|is tainted, so must be replaced|will be read during apply|has moved to|will be imported|will no longer be managed by Terraform)'
  WHY   = '# \((because|moved from|imported from|depends on a resource)'
  FORCE = '# forces replacement'
  SUM   = '(Plan: [0-9]+ to|No changes\.|Apply complete! Resources:|Destroy complete! Resources:)'
  DIAG  = '(Error|Warning): |ERROR: build step'
  DRIFT = '(Objects have changed outside of Terraform|changes made outside of Terraform|# \S+ (has changed|has been deleted)$)'
  APPLY = ': (Creating|Destroying|Modifying|Creation complete|Destruction complete|Modifications complete)'
  REFR  = ': Refreshing state\.\.\.'
  PIPE  = '(-target=|Resource targeting is in effect|Applied changes may be incomplete|-refresh=false|-lock=false|-replace=|\|\| *true|set \+e)'
  UNK   = '\b(dataset_id|table_id|name|project|location|region|bucket|account_id|cluster_name|service_id|environment_id|member|members)\s+=.*\((known after apply|sensitive value)\)'
  SENS  = '\(sensitive value\)'
  PROT  = '\b(deletion_protection|delete_contents_on_destroy|force_destroy|disable_on_destroy)\s+='
  EXP   = '\b(expiration_time|default_table_expiration_ms|default_partition_expiration_ms|partition_expiration_ms|expiration_ms|max_time_travel_hours|retention_duration_seconds|retention_period|point_in_time_recovery_enabled)\s+='
  INPL  = '\b(schema|image_version|pypi_packages|env_variables|airflow_config_overrides|tier|require_partition_filter|query|definition_body|params)\s+=|type\s+= "Delete"|\b(versioning|lifecycle_rule|soft_delete_policy|retention_policy|backup_configuration|condition)\s+\{'
  PRIN  = '(group|serviceAccount|user|domain):[A-Za-z0-9._%+@-]+|principal(Set)?://\S+|\b(group_by_email|user_by_email|iam_member|special_group)\s+='
  XENV  = "(^|[^a-z0-9])($other)([^a-z0-9]|$)"
  VER   = '(Terraform v[0-9]+\.[0-9]+|Installing hashicorp/|Installed hashicorp/|Using previously-installed hashicorp/)'
}
$starts = @(Select-String -Path $Log -Pattern '^Starting Step #' -CaseSensitive)
function Get-Step([int]$n) { (($starts | Where-Object LineNumber -lt $n | Select-Object -Last 1).Line) -replace '^Starting ', '' }

# Index: key, line, step, text
$rows = foreach ($k in $P.Keys) {
  $cs = $k -ne 'XENV'
  Select-String -Path $Log -Pattern $P[$k] -CaseSensitive:$cs |
    ForEach-Object { "{0}`t{1}`t{2}`t{3}" -f $k, $_.LineNumber, (Get-Step $_.LineNumber), $_.Line.Trim() }
}
$rows | Set-Content "$Work/index.tsv" -Encoding utf8

# Inventory from headers
$act = @{ 'will be created'='create'; 'will be destroyed'='destroy'; 'will be updated in-place'='update';
          'must be replaced'='replace'; 'will be replaced'='replace'; 'is tainted, so must be replaced'='replace';
          'will be read during apply'='read'; 'will be imported'='import'; 'will no longer be managed by Terraform'='forget' }
$inv = Select-String -Path $Log -Pattern $P.HDR -CaseSensitive | ForEach-Object {
  $m = [regex]::Match($_.Line.Trim(), '^# (?<a>\S+)(?<d> \(deposed object \w+\))? (?<x>.+?)(,.*)?$')
  $a = $m.Groups['a'].Value; $x = $m.Groups['x'].Value
  $parts = ($a -replace '\[[^\]]*\]', '').Split('.')
  [pscustomobject]@{
    Line    = $_.LineNumber
    Step    = Get-Step $_.LineNumber
    Address = $a
    Type    = $parts[-2]
    Data    = ($parts.Count -ge 3 -and $parts[-3] -eq 'data')
    Deposed = [bool]$m.Groups['d'].Value
    Action  = $(if ($x -like 'has moved to*') { 'move' } elseif ($act.ContainsKey($x)) { $act[$x] } else { $x })
  }
}
$inv | Export-Csv "$Work/inventory.csv" -NoTypeInformation

# Reconcile each inventory row to the next Plan: line after it
$sums = @(Select-String -Path $Log -Pattern 'Plan: (([0-9]+) to import, )?([0-9]+) to add, ([0-9]+) to change, ([0-9]+) to destroy' -CaseSensitive)
"--- reconcile"
foreach ($s in $sums) {
  $prev = ($sums | Where-Object LineNumber -lt $s.LineNumber | Select-Object -Last 1).LineNumber
  if (-not $prev) { $prev = 0 }
  $seg = $inv | Where-Object { $_.Line -gt $prev -and $_.Line -lt $s.LineNumber -and -not $_.Data }
  $g = $s.Matches[0].Groups
  $c = @{}; foreach ($k in 'create','update','replace','destroy') { $c[$k] = @($seg | Where-Object Action -eq $k).Count }
  $parsed   = "add={0} change={1} destroy={2}" -f ($c.create + $c.replace), $c.update, ($c.destroy + $c.replace)
  $declared = "add={0} change={1} destroy={2}" -f $g[3].Value, $g[4].Value, $g[5].Value
  "{0}`t{1}`tline {2}`tdeclared {3}`tparsed {4}" -f $(if ($parsed -eq $declared) {'OK'} else {'MISMATCH'}), (Get-Step $s.LineNumber), $s.LineNumber, $declared, $parsed
}

# Refresh heuristic (P04): steps that change existing resources but never refreshed
"--- refresh"
$refreshSteps = @(Select-String -Path $Log -Pattern $P.REFR -CaseSensitive | ForEach-Object { Get-Step $_.LineNumber })
foreach ($grp in ($inv | Where-Object { $_.Action -in 'update','replace','destroy' } | Group-Object Step)) {
  $n = @($refreshSteps | Where-Object { $_ -eq $grp.Name }).Count
  "{0}`tchanges to existing: {1}`trefresh lines: {2}{3}" -f $grp.Name, $grp.Count, $n, $(if ($n -eq 0) { "`tSUSPECT refresh disabled" } else { '' })
}
"--- index counts"
$rows | ForEach-Object { ($_ -split "`t")[0] } | Group-Object -NoElement | ForEach-Object { "{0}`t{1}" -f $_.Name, $_.Count }
```

**Reconcile rule:** add = create + replace, change = update, destroy = destroy (including deposed) + replace. Imports can shift counts; a mismatch fully explained by imports is OK. Any other MISMATCH: re-scan the segment for wrapped or unusual headers. If it still does not reconcile, that is H12 and the verdict cannot be PASS.

A log can hold several plans (multiple roots, tenants or steps). Treat each `Plan:` line as its own segment, labelled with its step and working dir (look back for `-chdir=`, `cd `, backend prefix).

### Step 5. Plan trust checks

The question here is not "what does the plan say" but "is this plan the whole truth, and is it what will actually be applied".

**5a. Pipeline (from `build.json` and the log)**

```powershell
$Work = '<work dir>'
$b    = Get-Content "$Work/build.json" -Raw | ConvertFrom-Json
$inv  = @(Import-Csv "$Work/inventory.csv")
$idx  = @(Import-Csv "$Work/index.tsv" -Delimiter "`t" -Header Key, Line, Step, Text)
$steps = foreach ($s in $b.steps) {
  [pscustomobject]@{ Id = $(if ($s.id) { $s.id } else { $s.name }); Status = $s.status
                     Cmd = ((@($s.entrypoint) + @($s.args)) | Where-Object { $_ }) -join ' ' }
}
$flags = '-target|-refresh=false|-lock=false|-replace=|-auto-approve|-detailed-exitcode|\|\|\s*true|set \+e|exit 0|\|\s*(grep|tee|head|tail)\b'
"--- steps"
foreach ($s in $steps) {
  $hit = ([regex]::Matches($s.Cmd, $flags) | ForEach-Object { $_.Value } | Select-Object -Unique) -join ', '
  $err = @($idx | Where-Object { $_.Key -eq 'DIAG' -and $_.Text -match 'Error:' -and $_.Step -like "*`"$($s.Id)`"*" }).Count
  "{0}`tstatus={1}`terrors-in-log={2}`tflags=[{3}]{4}" -f $s.Id, $s.Status, $err, $hit, $(if ($s.Status -eq 'SUCCESS' -and $err -gt 0) { "`tMASKED ERROR (P02)" } else { '' })
}
"--- apply uses reviewed plan?"
$planFiles = @($steps | ForEach-Object { [regex]::Matches($_.Cmd, '-out[= ]("?)([^\s"]+)\1') | ForEach-Object { $_.Groups[2].Value } })
foreach ($a in ($steps | Where-Object { $_.Cmd -match '\bapply\b' })) {
  $usesFile  = @($planFiles | Where-Object { $a.Cmd -like "*$_*" }).Count -gt 0
  $ownPlan   = @($inv | Where-Object { $_.Step -like "*`"$($a.Id)`"*" -and $_.Action -ne 'read' }).Count
  "{0}`tplan file passed={1}`tprinted its own plan rows={2}{3}" -f $a.Id, $usesFile, $ownPlan, $(if (-not $usesFile -or $ownPlan -gt 0) { "`tRE-PLANNED (P01)" } else { '' })
}
"--- service account: $($b.serviceAccount)"
```

Then, by reading `build.json`, the step commands and the log:
- If a step calls a script (`.sh`, `.ps1`, `make`, `python`), read it at the commit (`git show <SHA>:<path>`) and apply the same flag checks to its contents. If the build config is a file in the repo, read it the same way; for inline trigger configs use `gcloud builds triggers describe <TRIGGER_ID> --region=<REGION> --project=<PROJECT>`.
- **Plan-only builds:** find where apply happens (same trigger with a condition, or a separate trigger). Check whether that apply consumes this build's plan file (an artifact in GCS, or `apply <planfile>`). If you cannot tell, P01 is UNVERIFIED.
- **Plan/apply consistency:** var-file, workspace, `-chdir`, backend prefix, build service account and commit must match between the reviewed plan and the apply.
- **Plan age:** for apply builds, find the build that produced the reviewed plan; if apply started more than `max_plan_age_hours` after it and the plan has critical rows, that is P07. A saved plan is rejected when state changed, but not when live GCP changed.
- **Pipeline output hiding:** pipes through `grep`, `tee`, `head` or `tail` without `set -o pipefail` can turn a failed plan into a green step. `-detailed-exitcode` returns 0 (no changes), 1 (error), 2 (changes); a wrapper that treats 1 as success masks errors.

**5b. Repo (at `COMMIT_SHA`, without checking out)**

```powershell
$Sha = '<COMMIT_SHA>'
git cat-file -e "$($Sha)^{commit}" 2>$null
if ($LASTEXITCODE -ne 0) { "commit $Sha not local: repo checks UNVERIFIED, ask the user to pull" } else {
  "--- ignore_changes";   git grep -n -E 'ignore_changes' $Sha -- '*.tf'
  "--- data sources";     git grep -n -E '^[[:space:]]*data[[:space:]]+"google_' $Sha -- '*.tf'
  "--- module sources";   git grep -n -E '^[[:space:]]*(source|version)[[:space:]]*=' $Sha -- '*.tf'
  "--- provider pins";    git grep -n -E 'required_version|version[[:space:]]*=[[:space:]]*"[~>=<! ]' $Sha -- '*.tf'
  "--- lock files";       git ls-tree -r --name-only $Sha | Select-String '\.terraform\.lock\.hcl$'
  "--- import/moved/removed"; git grep -n -E '^[[:space:]]*(import|moved|removed)[[:space:]]*\{' $Sha -- '*.tf'
  "--- IAM conditions";   git grep -n -E 'request\.time|condition[[:space:]]*\{' $Sha -- '*.tf' '*.tfvars'
}
```

Then:
- **ignore_changes:** read each hit's resource block (`git show <SHA>:<path>`). Ignoring `access`, `members`, `policy_data`, `schema`, `lifecycle_rule`, `versioning`, `retention_*` or `condition` on a critical type means the plan cannot show drift there: R01, and verify that attribute live.
- **Data sources:** read each block. A literal `project`, `dataset_id`, `bucket`, `name` or SA email carrying another env's token, or an `env_projects` ID from another env, is R02. Data sources read at plan time are never printed in the plan, so this is invisible in the log.
- **Target env var-file:** `git grep -n -i -E '<XENV pattern from Step 4>' <SHA> -- '<target env tfvars path>'`. Another env's values in the target env's var-file is R02.
- **Modules:** pinned = `?ref=` a tag (`v1.2.3`) or a 40-character SHA; local paths are fine. A git source with no `?ref=` or `?ref=main|master|develop|HEAD`, or a registry module without `version`, is P08. If module source repos are not local, say module internals (including their `ignore_changes`) were not inspected.
- **Providers:** constraints without an upper bound (`>=` only) and no committed `.terraform.lock.hcl` next to the root module mean provider versions can differ between envs: P08.
- **Code correlation:** for each CRIT or HIGH finding, locate the change with `git show <SHA> --stat`, `git show <SHA> -- <path>`, or `git log -S "<old name>" --oneline`, and quote `file:line`.

### Step 6. Classify by type

| Class | Types | Why |
|---|---|---|
| Data-bearing | `google_bigquery_dataset`, `google_bigquery_table` (not views), `google_storage_bucket`, `google_dataproc_metastore_service`, `google_spanner_instance`, `google_spanner_database`, `google_sql_database_instance`, `google_sql_database`, `google_bigtable_instance`, `google_bigtable_table`, `google_firestore_database`, `google_filestore_instance`, `google_pubsub_subscription`, `google_secret_manager_secret` | Destroy, replace or some updates delete data, backlog or secret versions |
| Stateful runtime | `google_composer_environment`, `google_dataproc_cluster`, `google_dataflow_job`, `google_dataflow_flex_template_job`, `google_bigquery_data_transfer_config`, `google_bigquery_routine`, `google_bigquery_connection`, `google_cloud_scheduler_job`, `google_datastream_stream`, BigQuery views | Replace or disruptive update = outage, lost run history, broken consumers |
| Identity and crypto | `google_kms_crypto_key`, `google_service_account`, `google_project_service` | KMS destroy makes CMEK data unreadable; a recreated SA does NOT inherit the old SA's grants; destroying a project service can disable the API for the whole project |
| Access control | `*_iam_policy`, `*_iam_binding`, `*_iam_member`, `google_bigquery_dataset_access`, `google_bigquery_dataset` when `access` blocks change | Principals gain or lose access at apply time |
| Standard | everything else | Counted; deep-read only if destroyed or replaced |

Label-, tag- or description-only updates are INFO: count them, do not deep-read.

### Step 7. Deep-read every critical row

Deep-read: every destroy, replace, forget and import of any type; every update on a data-bearing, stateful, identity or access-control type; every `read` data source whose result feeds a name; every XENV, SENS, UNK and INPL index hit inside a resource block. Read from the header line to its closing `}` (cap 300 lines; past that, read only the `-`, `~`, `forces replacement` and identity lines).

```powershell
Get-Content '<work dir>/clean.log' | Select-Object -Skip (<from> - 1) -First (<to> - <from> + 1)
```
Bash: `sed -n "<from>,<to>p" "$WORK/clean.log"`

Capture per resource:
- **Identity** before -> after: `dataset_id`, `table_id`, `name`, `project`, `location`, `region`, `bucket`, `account_id`.
- **Cause:** every line ending in `# forces replacement` with its before -> after, and any `# (because ...)` line (`not in configuration`, `key [...] is not in for_each map`, `index [n] is out of range for count`, `its containing module is not in configuration`).
- **Order:** `-/+` = destroy then create (default). `+/-` = create before destroy. A `(deposed object ...)` means an earlier apply failed partway through a create-before-destroy; find that build and say why.
- **Protections:** `deletion_protection`, `delete_contents_on_destroy`, `force_destroy`, `disable_on_destroy`. If hidden as unchanged, resolve them from the repo or live check; do not assume.
- **Access:** every principal added (`+`) or removed (`-`) per role, including dataset `access {}` blocks, `members` lists and IAM `condition {}` blocks (expression, title, any `request.time <` expiry date).
- **Schema (tables):** inside `schema = jsonencode(`, any removed element (`- {` with `- name = "<column>"`) on an update is a column drop. A column drop is applied in place, without a `# forces replacement` marker.
- **Deletion and recovery settings:** expirations; bucket `lifecycle_rule` with `type = "Delete"` added or its `age` shortened; `versioning` `enabled` true -> false; `soft_delete_policy` `retention_duration_seconds` lowered (0 disables soft delete); `retention_policy` removed or shortened; dataset `max_time_travel_hours` lowered (range 48 to 168); Cloud SQL backups or point-in-time recovery turned off.
- **Strings that carry references:** view `query`, routine `definition_body`, transfer config `params`, Composer `env_variables` and `airflow_config_overrides`, Dataproc job args. Look for another env's token or project ID (XENV hits) buried in the string diff.
- **Disruptive in-place changes:** Composer `image_version`, `pypi_packages`, `env_variables`, `airflow_config_overrides` (environment update that restarts Airflow components and can fail on dependency conflicts); Cloud SQL `tier` (instance restart); BigQuery `require_partition_filter` false -> true (existing queries without a partition filter start failing).
- **Hidden values:** `(sensitive value)` on an identity or access attribute of a critical row is UNVERIFIED; resolve the intended value from the repo.

### Step 8. Apply the anomaly rules

Severity is `prod / non-prod`. Anything touching `protected_names` is CRITICAL in every env.

**Data and access**

| ID | Severity | Trigger | Why it matters |
|---|---|---|---|
| C01 | CRIT / HIGH | Data-bearing or stateful resource with action destroy, replace or forget, or a `-replace=` on one | Data or runtime state deleted, or apply fails halfway on a protection |
| C02 | CRIT / HIGH | Replacement cascade: a parent replace forces children (`dataset_id`, `bucket`, `project` marked `# forces replacement` on tables, views, routines, IAM, access, transfer configs) | Each child is a separate data loss, and Terraform destroys children before the parent |
| C03 | CRIT / HIGH | Access loss: authoritative IAM (`*_iam_policy`, `*_iam_binding`) or a dataset `access` block removes a principal; a `*_iam_member` or `google_bigquery_dataset_access` is destroyed; any `runtime_service_accounts` entry loses a role | Humans or pipelines lose access the moment apply runs |
| C04 | CRIT | Any `Error:` in plan or apply | Plan cannot be trusted, or state is already partially applied |
| C05 | CRIT / HIGH | `google_kms_crypto_key`, `google_service_account` or `google_project_service` destroyed or replaced | Unreadable CMEK data, orphaned grants on a recreated SA, API disabled project-wide |
| H01 | HIGH | Identity or access field `(known after apply)` or `(sensitive value)` on create or replace of a critical type | The final value cannot be verified at plan time |
| H02 | HIGH | Env mismatch anywhere: a name, project, var-file, SQL string, view query, routine body, transfer param, Composer env var or job arg carries another env's token or project ID; or env signals disagree | Wrong-env wiring that looks like a normal diff |
| H03 | HIGH | New or changed name breaks `dataset_naming_regex`, is an outlier against sibling datasets, or is within edit distance 2 of an existing live name without being equal | The wrong-name incident pattern, caught at the first env it appears in |
| H04 | HIGH | Protection weakened: `deletion_protection` true -> false, `delete_contents_on_destroy` false -> true, `force_destroy` false -> true | Sets up silent data loss on the next destroy |
| H05 | HIGH (inherits C01 if data-bearing) | Address churn: destroy and create of the same type with the same GCP identity, or a `because index/key/not in configuration` reason | A refactor that needs `moved` blocks; without them Terraform deletes real infrastructure |
| H06 | HIGH | Create of a name that already exists live (and is not destroyed earlier in the same plan) | 409 at apply and a partial apply |
| H07 | HIGH | A principal (group, SA) or a referenced dataset or table does not exist live | Apply fails mid-way; the missing-group pattern |
| H08 | HIGH | Delayed deletion or shorter recovery: expiration added or shortened; bucket Delete rule added or shortened; versioning off; soft delete lowered or off; retention policy removed or shortened; `max_time_travel_hours` lowered; backups or PITR off | Data disappears later, or can no longer be recovered, from an "update" that looks routine |
| H09 | HIGH | Location or region change on a data resource, or a table schema change marked `# forces replacement` (dropping and adding columns in one change, adding a REQUIRED column, changing a type) | Full recreate of the table or dataset |
| H10 | HIGH | Mixed IAM management on one dataset: `access` blocks plus `google_bigquery_dataset_iam_*` or `google_bigquery_dataset_access`, or `google_bigquery_dataset_iam_*` on a dataset with authorized views | The resources fight each other; dataset IAM resources remove authorized view access |
| H11 | HIGH | Drift on a critical resource that this plan will revert (labels or description only: INFO) | Someone changed it by hand; apply undoes that silently |
| H12 | HIGH | Inventory does not reconcile with the `Plan:` line after a re-scan | Something in the plan was not reviewed |
| H13 | CRIT / HIGH | Column drop on a table update (in place, no replacement marker) | That column's data is deleted while the plan says "update" |
| H14 | HIGH | IAM `condition` added or changed, especially a `request.time <` expiry | Access that silently disappears on a date, or a binding that never matches |
| H15 | HIGH / MED | Disruptive in-place update: Composer image or package or env var changes, Cloud SQL tier, `require_partition_filter` turned on | Outage or broken consumers from an "update" |
| H16 | HIGH | `import` whose block also changes access, members, policy, schema or deletion settings | Import reads as harmless but overwrites live settings on first apply |

**Plan trust**

| ID | Severity | Trigger | Why it matters |
|---|---|---|---|
| P01 | CRIT / HIGH | Apply does not use the reviewed plan file (no `-out` file passed to apply, or the apply step printed its own plan) | What gets applied is a new plan nobody reviewed |
| P02 | CRIT | Errors masked: a step marked SUCCESS whose log has `Error:`; `\|\| true`, `set +e` or `exit 0` around terraform; pipes without `pipefail`; `-detailed-exitcode` 1 treated as success | The green build is lying |
| P03 | HIGH | `-target` used, or "Resource targeting is in effect" | Partial plan; dependents and drift outside the target are not shown |
| P04 | HIGH | `-refresh=false`, or a step that changes existing resources with zero `Refreshing state...` lines | Plan built on stale state; drift is invisible |
| P05 | HIGH | `-lock=false` | Concurrent runs can corrupt state |
| P06 | HIGH | Plan and apply differ in var-file, workspace, `-chdir`, backend prefix, service account or commit | The reviewed plan is for a different target |
| P07 | HIGH | Apply starts more than `max_plan_age_hours` after the reviewed plan, with critical rows | Live GCP may have changed since review |
| P08 | MED | Unpinned code: module git refs to a branch or no ref, registry module without `version`, provider constraints without an upper bound, no committed lock file, or Terraform/provider version differs from the previous build of the trigger | Code changes under you with no diff in your PR; envs drift apart |
| R01 | HIGH | `ignore_changes` on a critical attribute of a resource in this plan's scope | The plan cannot show drift there by design |
| R02 | HIGH | Data source or target-env var-file with another env's literal project, dataset, bucket or SA | Wrong-env lookup with zero diff in the plan |

**Platform and ownership (from live checks)**

| ID | Severity | Trigger | Why it matters |
|---|---|---|---|
| O01 | CRIT / HIGH | Two owners: the same drift (same address and attribute) in 2 or more recent builds of the trigger, or an authoritative resource removes a principal that nothing in this repo references | Another repo, team or console user manages it; each apply undoes the other |
| O02 | HIGH | Org policy will reject: location not allowed by `gcp.resourceLocations`, member domain not allowed by `iam.allowedPolicyMemberDomains`, CMEK required by `gcp.restrictNonCmekServices` but no key set | Apply fails partway through |
| O03 | HIGH | API for a created type not enabled in the target project | Apply fails partway through |
| O04 | HIGH | Build service account has no role in the project policy that covers a created type (UNVERIFIED if it could be granted at folder or org level) | Plan passes, apply returns 403 |
| O05 | MED | SA created and granted roles in the same apply, or a resource that needs the new SA created in the same apply | IAM propagation lag makes apply fail intermittently |
| O06 | MED | Composer or Dataproc create in a region without CPU or IP quota headroom | Create fails after other changes applied |
| M02 | MED | Deprecation warnings | Future breakage |
| M03 | MED | Plan larger than `large_plan_threshold`, or one build mixes data, IAM and runtime changes | Review risk; suggest splitting |
| I01 | INFO | Label, tag or description-only updates | Counted only |

**Verdict.** BLOCK: any CRIT, any plan or apply error, or the build failed. REVIEW: any HIGH, or any UNVERIFIED trust check or live check on a critical row. PASS: everything else. A PASS still lists what was checked.

### Step 9. Dependency and blast radius (architect pass)

For every CRIT or HIGH finding, answer these in the report:

1. **What else in this plan moves with it?** Group by shared identity (same `dataset_id`, bucket, SA email). A dataset replace cascades to every table, view, routine, IAM and access resource and transfer config that references its `dataset_id`.
2. **What does the destroy order do?** Terraform destroys dependents before their dependency. In a dataset plus tables `-/+`, the tables are deleted first. If they have `deletion_protection = false`, their data is gone before the dataset destroy even runs. If the dataset destroy then fails (unmanaged tables inside, `delete_contents_on_destroy = false`), apply stops halfway: managed tables gone, old dataset still there, new dataset not created.
3. **Does create-before-destroy collide?** With `+/-` on a resource whose GCP name is fixed (dataset, bucket, SA, Composer env, Dataproc cluster), the create fails with 409 unless the name changed.
4. **What outside this plan depends on it?** Live: unmanaged tables (live tables minus planned `table_id`s), authorized views, scheduled queries. Repo: `git grep -n "<name>" <SHA>` across DAGs, SQL, Dataproc job configs and other Terraform roots; list hits by file.
5. **Who loses access, and who else owns it?** Per resource and role: principals removed, human group or runtime SA, any `runtime_service_accounts` hit. For each removed principal, `git grep` the repo; no hit means someone outside this repo granted it (O01).
6. **Prod forecast (non-prod builds).** For every destroy, replace or data-deleting update in a lower env, state what the same commit will do in prod, where the data is real, unmanaged tables are likely and protections are on: expected data loss, or expected apply failure at which resource. In a non-prod review this is the most important section.

### Step 10. Live verification (read-only)

Run what the findings need, CRIT rows first, about 50 calls at most. Record every check in the report. PERMISSION_DENIED means UNVERIFIED, never OK.

| Check | When | Command | Read it as |
|---|---|---|---|
| Dataset metadata | Every dataset destroyed, replaced, updated, created, or referenced but not created | `bq show --format=prettyjson <PROJECT>:<DATASET>` | Not found on destroy = state out of sync (HIGH). Not found on a reference = H07. Shows location, access list, expirations, time travel |
| Dataset contents | Destroy or replace targets | `bq ls --max_results=10000 --format=prettyjson <PROJECT>:<DATASET>` | Unmanaged = live tables not in the plan; any unmanaged table means the dataset destroy will fail |
| Table size | Up to 20 tables destroyed, replaced or losing columns | `bq show --format=prettyjson <PROJECT>:<DATASET>.<TABLE>` | `numRows`, `numBytes`, `expirationTime` quantify the loss |
| Sibling names | Any dataset created or renamed | `bq ls --max_results=1000 --format=prettyjson <PROJECT>:` | Infer the convention; edit distance 2 or less to an existing name = likely typo (H03) |
| Create collision | Every create of a named dataset, bucket, SA, Composer env, Dataproc cluster, metastore | the matching describe or show command | Exists = H06; fix with an `import` block |
| Group exists | Every `group:` principal added, or kept by an authoritative resource | `gcloud identity groups describe <EMAIL> --format="value(name)"` | NOT_FOUND = H07. PERMISSION_DENIED = UNVERIFIED; weak fallback: present in the target's current live IAM means it exists |
| SA exists | Every `serviceAccount:` principal added | `gcloud iam service-accounts describe <EMAIL> --project=<project from the email domain>` | Skip Google service agents (`gcp-sa-`, `cloudservices`) |
| Live IAM | Every authoritative IAM change | `gcloud projects get-iam-policy <PROJECT> --format=json`, or the access list from `bq show` | Live principals not in the planned set = who loses access, including ones the plan never names |
| Org policy | Any create with a location, any new principal domain, any create of a CMEK-capable data resource | `gcloud org-policies describe gcp.resourceLocations --project=<PROJECT> --effective` (same for `iam.allowedPolicyMemberDomains`, `gcp.restrictNonCmekServices`) | Disallowed value = O02 |
| Enabled APIs | Any type created that the project has not used before | `gcloud services list --enabled --project=<PROJECT> --format="value(config.name)"` | Missing service = O03 (bigquery, bigquerydatatransfer, bigqueryconnection, composer, dataproc, metastore, storage, pubsub, secretmanager, cloudkms, iam, sqladmin, dataflow, spanner, cloudscheduler `.googleapis.com`) |
| Apply SA roles | Any create or IAM change | From `get-iam-policy`, the roles bound to `serviceAccount` from `build.json` | Missing an obvious role for a created type (BigQuery data owner or admin, project IAM admin, SA admin, Composer admin, Dataproc editor, Storage admin) = O04, UNVERIFIED if folder or org grants are possible |
| Quota | Composer or Dataproc create | `gcloud compute regions describe <REGION> --project=<PROJECT> --format=json` | CPUS and IN_USE_ADDRESSES headroom (O06) |
| Recurring drift | This build has drift, or an authoritative IAM change | `gcloud builds list --region=<REGION> --project=<PROJECT> --filter='buildTriggerId="<TRIGGER_ID>"' --limit=4 --format="value(id,createTime,status,substitutions.COMMIT_SHA)"`, then fetch those logs and scan only DRIFT and VER lines | Same drift on 2 or more builds = O01; version changes = P08 |
| Runtime services | Composer, Dataproc, metastore changes | `gcloud composer environments describe <NAME> --location=<REGION> --project=<PROJECT>` (same pattern for `dataproc clusters` with `--region`, `metastore services` with `--location`) | State, version, what an update or replace would interrupt |
| Bucket | Bucket destroyed, replaced, updated or created | `gcloud storage buckets describe gs://<NAME> --format=json` | Retention, versioning, soft delete, lifecycle rules. Assume non-empty unless proven otherwise |

### Step 11. Apply log analysis (only if an apply ran)

1. If the apply step printed its own plan (P01), compare that inventory row by row with the reviewed plan and list every difference.
2. From the APPLY index rows, list each address as completed, failed, in progress at failure, or not started.
3. Read every `Error:` diagnostic in full (from `Error:` to the closing `╵`). Map it to an address through its `with <address>,` line.
4. Interpret common errors:
   - `resourceInUse` or "is still in use": dataset not empty and `delete_contents_on_destroy = false`.
   - `deletion_protection`: protected table or instance; Terraform refuses to destroy it.
   - `prevent_destroy`: lifecycle guard tripped at plan time.
   - 409 or "already exists": create collision; needs an `import` block.
   - "does not exist", "not found", "Invalid member": missing principal, dataset or table.
   - "violates constraint": org policy (O02).
   - "has not been used" or "is disabled" for an API: O03.
   - 403 or PERMISSION_DENIED: the build SA lacks a permission (O04).
   - 412 or "concurrent policy changes": IAM etag race; a rerun usually clears it.
5. State consequence: exactly what state now holds versus what live GCP looks like (example: "tables X and Y deleted, old dataset still exists, new dataset not created; the next plan will show creates for X and Y"). List recovery options. Do not run them.

### Step 12. Compare mode (two builds)

1. Run Steps 1 to 7 for both builds.
2. Normalize identity values by replacing env tokens with `<env>`.
3. Produce a table: address, lower-env action, prod action, note.
4. Flag:
   - Same address, different action. Create in the lower env but replace or destroy in prod is the dataset-rename pattern: CRIT.
   - Resources only in the prod plan.
   - Identity values that still differ after env normalization (naming drift).
   - Drift present only in prod.
   - Different Terraform or provider versions, or different trust check results, between the two builds.
5. The verdict follows the prod build.

## Fix playbook (recommend; never execute)

- **Dataset or bucket renamed.** GCP cannot rename either. Safest: revert to the existing name. If the new name is required: add the new resource alongside the old one, copy the data, move consumers, then retire the old resource in a separate change, with a `removed` block (`lifecycle { destroy = false }`, Terraform 1.7+) if it must stay in GCP. Never let a Terraform replace move data.
- **Pure address change** (same GCP name, new address, count to for_each, module refactor): `moved { from = <old> to = <new> }` (Terraform 1.1+), one per instance; re-plan and expect 0 to destroy.
- **Create collides with an existing resource:** `import { to = <address>, id = "<import id>" }` (Terraform 1.5+), for example `projects/<PROJECT>/datasets/<DATASET>`, after confirming who owns it and diffing its live settings.
- **Missing group or SA:** create it or fix the email before applying. Never accept a partial apply as the fix.
- **Authoritative IAM removing principals:** add the missing members or switch to `*_iam_member`; confirm with the access owner.
- **Table schema changes:** never drop a column in the same change that ships other work; add new columns, backfill, and drop later in a separate, explicitly approved change.
- **Apply not using the reviewed plan:** plan with `-out=<file>`, keep the file as a build artifact, and apply exactly that file.
- **Masked errors:** `set -euo pipefail` in shell steps; treat `-detailed-exitcode` 1 as failure.
- **`ignore_changes` on critical attributes:** remove it, or keep it and add a scheduled drift check for those attributes.
- **Cross-env literals:** drive project and dataset names from the env var-file, and add variable `validation` or a lifecycle `precondition` (Terraform 1.2+) that rejects another env's IDs.
- **Two owners:** agree one owner per role or dataset; use additive `*_iam_member` where several teams grant the same role.
- **SA created and granted in one apply:** split into two changes or add an explicit dependency and wait.
- **Hardening for prod data:** `lifecycle { prevent_destroy = true }` on prod datasets and buckets, so the plan fails loudly instead of the apply failing halfway; keep `delete_contents_on_destroy = false`; keep table `deletion_protection = true`.

## Report template (paste-ready)

```markdown
## Terraform build review: <BLOCK | REVIEW | PASS> <PARTIAL?>
**Build:** <id> | trigger <name> | env <env> | project <project> | status <status> | commit <short sha> | <PR / Jira>
**Terraform / google provider:** <versions> | **Log:** <builds log | logging | gcs | file>, <N> lines
**Plan:** <add> to add, <change> to change, <destroy> to destroy (<import> import) | reconciled: <yes | no, see H12>
**Why this verdict:** <one sentence naming the single biggest risk>

### Can we trust this plan?
| Check | Result | Evidence |
|---|---|---|
| Apply uses the reviewed plan file | OK / FLAG / UNVERIFIED | |
| No masked errors (step status vs log) | | |
| Full plan (no -target) | | |
| Refreshed against live (no -refresh=false) | | |
| State locking on | | |
| Plan and apply match (var-file, workspace, SA, commit) | | |
| Plan age at apply | | |
| Code pinned (modules, providers, lock file) | | |
| No ignore_changes hiding critical attributes | | |
| No cross-env literals (data sources, var-file, SQL) | | |
| Platform ready (org policy, APIs, apply SA, quota) | | |
| Single owner (no recurring drift) | | |

### Critical changes
| # | Sev | Rule | Resource | Action | Cause (before -> after) | Evidence | Impact |
|---|---|---|---|---|---|---|---|

### Blast radius
- **<resource>:** cascade <...>; outside-plan dependents <...>; destroy order <...>

### Access impact
| Resource | Role | Removed | Added | Condition | Principal exists live? |
|---|---|---|---|---|---|

### Live checks
| Check | Command | Result |
|---|---|---|

### Prod forecast
<non-prod builds only: what the same commit does in prod>

### Recommended fixes
1. **#<n>:** <fix, with a short HCL snippet if it helps>

### Questions for the author
- <specific question per finding, e.g. "Is renaming X to Y intentional? Who reads X today?">

### Appendix: full change inventory
<grouped by step, then module, then service; one line each: action, address, log line. More than 100 rows: list non-trivial rows and count the rest>
```

Keep everything above the appendix to about 80 lines. No filler, no restating the method. If nothing critical was found, say so in one line and keep the trust table and inventory.

## Efficiency rules

- Read the Step 4 output (reconcile, refresh, index counts) and the Step 5a output first; open log ranges only for rows that need a deep read.
- Target about 15 tool calls for a clean plan and 50 for a risky one.
- Skip live checks that no finding needs; skip the recurring-drift check when the build has no drift and no authoritative IAM change.
- Stop deep-reading a resource once identity, cause, order, protections and evidence are captured.
- Do not re-fetch logs within a session; reuse the work dir.
