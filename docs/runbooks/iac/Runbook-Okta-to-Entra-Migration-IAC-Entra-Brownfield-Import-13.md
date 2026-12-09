# Runbook 13: Entra Brownfield Import

What already exists in the Entra tenant, brought under code without changing it

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Azure Cloud Shell, PowerShell; PowerShell on the Windows PC; GitHub |
| Time needed | Two to four hours, by object count |
| Before | Runbook 12, Okta Inventory |
| Next | Runbook 14, Wave End to End |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer · 📋 CHG Change Manager · 👤 APP Application Owner

| Duty | 🧭 ARC | 🔑 ENG | ☁️ CLD | ⚙️ DEV | 🛡️ SEC | 📋 CHG | 👤 APP |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Decide what is in scope to import | 🟪 A/R | 🟨 C |  |  | 🟨 C |  | 🟨 C |
| Build import blocks and the draft configuration | 🟥 A | 🟦 R |  |  |  |  |  |
| Check every policy excludes break-glass | ⬜ I | 🟦 R |  |  | 🟥 A |  |  |
| Tidy the draft into entra/legacy | 🟥 A | 🟦 R |  | 🟨 C |  |  |  |
| Seed the root's state | 🟥 A |  | 🟦 R | ⬜ I |  |  |  |
| Pull request, zero-change plan, merge, apply | 🟥 A | 🟦 R |  | 🟨 C |  | ⬜ I |  |
| Freeze portal changes |  | 🟦 R |  |  | 🟥 A | 🟨 C | ⬜ I |
| Build the policy decision workbook | 🟦 R | 🟨 C |  |  | 🟥 A |  | 🟨 C |

## Environments

The objects that already exist differ in each tenant, so each tenant gets its own legacy folder and its own state. Run this runbook for nonprod first, then prod.

| Item | nonprod | prod |
|---|---|---|
| Folder | `entra/legacy-nonprod` | `entra/legacy-prod` |
| Volume | Few or none. Create two or three policies by hand to rehearse | Substantial: years of portal-built Conditional Access |
| Reading the tenant | Your admin account | Global Reader, activated through PIM (Privileged Identity Management) |
| Approval to record imports | Optional reviewer | The `prod` reviewer, who is not the author |
| Freeze notice | Informal | Formal notice to each policy owner, with the emergency path stated |

## 1. Concept

- **Brownfield.** The Conditional Access (CA) policies, named locations, groups and apps that people built by hand before the migration.
- **Import, not rebuild.** Terraform records each object in state and keeps a matching description in `entra/legacy/`. The object itself is untouched.
- **Zero-change plan.** The import is faithful when the plan shows imports and nothing to add, change or destroy.
- **Two locks against deletion.** Every legacy resource carries `prevent_destroy`, and a policy rule fails any plan that deletes from `entra/legacy/`.
- **What it buys.** Nightly drift detection on these objects, and no collision when a wave creates something new.

## 2. Scope

| In scope | Out of scope |
|---|---|
| CA policies, named locations, custom authentication strengths | Deciding which policies to keep, change or retire |
| Groups that those policies reference | Every app registration in the tenant. Decide the app scope with the client |
| A legacy root per tenant, `entra/legacy-<env>` | Any change to an imported object |

## 3. Before you start

- [ ] Runbooks 01 to 12 are complete.
- [ ] A reader role in the tenant that can see CA policies. Global Reader is enough.
- [ ] An open change issue with a current window.

> **Watch for:** a new nonprod tenant may have nothing to import. If Step 2 writes no blocks, record "no brownfield" in the findings log, create no legacy folder for that tenant, and go to Runbook 14. To rehearse this runbook, first create two or three CA policies in report-only mode by hand, each excluding `bg-ca-exclusion`.

## 4. Access decisions

| | Broad (the lab, not used) | Narrow (this runbook) |
|---|---|---|
| Reading the tenant to generate code | A certificate added to `iac-reader`, kept on a workstation | Your own sign-in in Cloud Shell, read-only |
| Blast radius | A long-lived credential for a pipeline identity sits on a workstation | None beyond your existing read access |
| Recording the imports | A local apply by the owner | The applier, through the pull request and the `nonprod` approval |
| Cost | None | Authentication strengths may need writing by hand. See Step 3 |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | You: interactive Cloud Shell sign-in. Pipeline: GitHub OIDC (OpenID Connect). |
| Identity | You read and draft. The planner previews. The applier records the imports. |
| Authorization (AuthZ) | Nothing new. Importing needs read permissions only; the applier already has them. |

## 5. Parameters

```powershell
$EnvName  = 'nonprod'   # or 'prod'
$TenantId = '<tenant ID for this environment>'
$SubId    = '<subscription ID>'
$work     = Join-Path $HOME 'entra-gen'
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
az account set --subscription $SubId
New-Item -ItemType Directory $work -Force | Out-Null; Set-Location $work
```

## 6. Steps

### Step 1. Load two helpers

`Get-Graph` reads a Microsoft Graph list and follows its paging. `Add-Import` builds one import block.

```powershell
function Get-Graph([string]$Path) {
    $uri = "https://graph.microsoft.com/v1.0/$Path"
    while ($uri) {
        $raw = Invoke-AzRestMethod -Uri $uri -ResourceId 'https://graph.microsoft.com'
        $res = $raw.Content | ConvertFrom-Json
        if ($res.error) { Write-Warning "${Path}: $($res.error.message)"; return }
        $res.value; $uri = $res.'@odata.nextLink'
    }
}
$blocks = [System.Collections.Generic.List[string]]::new()
function Add-Import([string]$Type, [string]$Name, [string]$Id) {
    $slug = ($Name.ToLower() -replace '[^a-z0-9]+', '_').Trim('_')
    $blocks.Add("import {`n  to = ${Type}.${slug}`n  id = `"$Id`"`n}`n")
}
```

- [ ] Done.

### Step 2. Build the import blocks

Import IDs are full Graph paths, not bare IDs.

```powershell
$ca = @(Get-Graph 'identity/conditionalAccess/policies')
$ca | ForEach-Object {
    Add-Import 'azuread_conditional_access_policy' $_.displayName `
        "/identity/conditionalAccess/policies/$($_.id)" }
Get-Graph 'identity/conditionalAccess/namedLocations' | ForEach-Object {
    Add-Import 'azuread_named_location' $_.displayName `
        "/identity/conditionalAccess/namedLocations/$($_.id)" }
Get-Graph 'policies/authenticationStrengthPolicies' | Where-Object policyType -eq 'custom' |
    ForEach-Object {
        Add-Import 'azuread_authentication_strength_policy' $_.displayName `
            "/policies/authenticationStrengthPolicies/$($_.id)" }
```

```powershell
$groupIds = $ca.conditions.users | ForEach-Object { $_.includeGroups; $_.excludeGroups } |
    Where-Object { $_ } | Sort-Object -Unique
foreach ($id in $groupIds) {
    $g = Get-AzADGroup -ObjectId $id
    if ($g.DisplayName -ne 'bg-ca-exclusion') { Add-Import 'azuread_group' $g.DisplayName "/groups/$id" }
}
$blocks -join "`n" | Set-Content imports.tf
"$($blocks.Count) import blocks written"
```

**Expected:** a count. The break-glass group is left out on purpose: it is looked up by ID, never managed by the pipeline.

Check every CA policy for the break-glass exclusion now:

```powershell
$bg = (Get-AzADGroup -DisplayName 'bg-ca-exclusion').Id
$ca | Where-Object { $_.conditions.users.excludeGroups -notcontains $bg } | Select-Object displayName, state
```

**Expected:** nothing. Any policy listed can lock out the emergency accounts. Raise it with the policy's owner before going on.

- [ ] Done. Blocks: ____

### Step 3. Generate the draft configuration

```powershell
@"
terraform {
  required_providers {
    azuread = { source = "hashicorp/azuread", version = "= 3.10.0" }
  }
}
provider "azuread" {
  tenant_id = "$TenantId"
}
"@ | Set-Content main.tf
terraform init -input=false
terraform plan -input=false -generate-config-out=generated.tf
```

**Expected:** a plan that lists only imports, ending `Plan: <n> to import, 0 to add, 0 to change, 0 to destroy.`, and `generated.tf`. Nothing is written to the tenant. Terraform signs in through the Azure CLI (command-line interface), which the parameter block pointed at this tenant.

> **Watch for:** a 403 on authentication strengths. The lab found that an interactive sign-in could not read them. Remove those import blocks, re-run, and write those resources by hand from the portal.

Download `entra-gen/imports.tf` and `entra-gen/generated.tf` with **Manage files** > **Download**.

- [ ] Done.

### Step 4. Tidy the draft into entra/legacy

On the Windows PC, on a new branch. Create this tenant's folder from the lab's scaffold:

```powershell
$EnvName = 'nonprod'   # or 'prod'
git switch main; git pull; git switch -c "legacy-import-$EnvName"
$dir = "entra/legacy-$EnvName"
New-Item -ItemType Directory $dir -Force | Out-Null
Copy-Item entra/legacy/backend.tf, entra/legacy/providers.tf, entra/legacy/versions.tf, entra/legacy/variables.tf $dir
(Get-Content "$dir/backend.tf" -Raw).Replace('entra/legacy/', "entra/legacy-$EnvName/") |
    Set-Content "$dir/backend.tf" -NoNewline
```

The first time only, make the pipeline find a legacy folder per tenant, in the same pull request. In `.github/scripts/tf-roots.sh`:

```bash
for r in "entra/legacy-$tk" entra/platform entra/waves/*; do [[ -f "$r/tenants/$tk.tfvars" ]] && roots+=("$r"); done
```

In `policy/legacy-no-destroy.rego`, so the deletion lock covers both folders:

```rego
	startswith(data.context.root, "entra/legacy")
```

Then delete the lab's `entra/legacy` folder, which describes the lab tenant.

Put `imports.tf` in the new folder. Split `generated.tf` into `ca-policies.tf`, `named-locations.tf`, `auth-strengths.tf` and `groups.tf`, then delete it.

| Tidy rule | Why |
|---|---|
| Add `lifecycle { prevent_destroy = true }` to every resource | The first lock against deletion |
| Replace the break-glass group ID with `var.bg_ca_exclusion_group_id`, and declare that variable as in Runbook 08, Step 8 | The ID differs per tenant |
| Replace other literal IDs with references between resources | Stable plans |
| Do not carry over the lab's `locals.tf` or its `owner_user_id` | Only break-glass accounts are excluded from policy |
| Keep each object as found, including a wrong name or scope | The import records reality. Fixes come later, each as its own change |

HCL is HashiCorp Configuration Language, the language these files are written in. Config example for one resource after tidying:

```hcl
resource "azuread_conditional_access_policy" "block_legacy_auth" {
  display_name = "Block legacy authentication"
  state        = "enabled"
  # generated arguments stay as generated

  lifecycle {
    prevent_destroy = true
  }
}
```

- [ ] Done.

### Step 5. Switch the root on and seed its state

```powershell
New-Item -ItemType Directory "$dir/tenants" -Force | Out-Null
@"
tenant_key               = "$EnvName"
tenant_id                = "<tenant ID for this environment>"
bg_ca_exclusion_group_id = "<this tenant's bg-ca-exclusion ID>"
"@ | Set-Content "$dir/tenants/$EnvName.tfvars"
```

Then run **Runbook 09** for this environment with this one key, and return here:

```powershell
$Keys = @("entra/legacy-$EnvName/terraform.tfstate")
```

- [ ] Done.

### Step 6. Open the pull request and read the plan

```powershell
git add -A
git commit -m "legacy: import existing Entra objects ($EnvName)"
git push -u origin "legacy-import-$EnvName"
```

Open the pull request with the `Change: github:<issue number>` line.

**Expected:** `plan (<env>)` shows `entra/legacy-<env>` with "Plan: N to import, 0 to add, 0 to change, 0 to destroy".

> **Watch for:** any number to change means the code does not match the live object. Correct the code, not the object, and push again. Repeat until it is zero.

- [ ] Done. Plan: ____ to import, 0 to change.

### Step 7. Merge and record the imports

1. Merge. **Actions** > **apply**. For prod, the reviewer approves.
2. **Expected:** `entra/legacy-<env>` ends "applied, clean".
3. Run **drift** by hand. **Expected:** green.

- [ ] Done. Run link: ________

### Step 8. Freeze portal changes

Tell the owners of the imported objects that portal edits now raise a drift issue each night. A needed change goes through a pull request, or through the portal under an emergency change that is then written into code within one business day.

- [ ] Done. Notice sent: ________

## 7. Verify

| Check | Pass when |
|---|---|
| Plan | `entra/legacy-<env>` shows "No changes" on the next pull request |
| Locks | Every legacy resource has `prevent_destroy` |
| Break-glass | Step 2's check returned nothing, or each gap has an owner and a date |
| Drift | A manual drift run is green |

Test the second lock once: on a branch, delete one resource block from the legacy folder and open a pull request. The plan must fail. Close it unmerged.

## 8. Next step

Go to **Runbook 14, Wave End to End**. Alongside it, build the decision workbook: for each imported CA policy, record its use from the sign-in logs, its overlap with other policies and any dependency on Okta, then decide keep, change or retire.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `Get-Graph` warns "Insufficient privileges" | Your sign-in cannot read that object type. Activate Global Reader, or write those resources by hand. |
| "Cannot import non-existent remote object" | The ID is not a full Graph path, or the object was deleted. Compare with Step 2's formats. |
| The plan wants to change an excluded location | A CA policy's excluded location needs the bare location ID. The lab used `basename(...)` on the resource ID. |
| `403 AuthorizationPermissionMismatch` on the plan | The state key was not seeded. Runbook 09. |
| The plan fails on `prevent_destroy` | Something would be deleted. That is the lock working. Restore the resource block. |

## 10. What was checked

From the lab repository, read on December 8, 2026:

- Import ID formats, from the lab's nine legacy import blocks.
- The two deletion locks and the policy rule that enforces the second.
- The lessons used above: full Graph paths, the missing break-glass exclusions on hand-built policies, the bare location ID, and the 403 on authentication strengths.
- `tf-roots.sh` applies a plan whose only actions are imports, then re-plans and requires no changes.

Checked against vendor documentation, second pass, December 8, 2026:

- Microsoft documents `Invoke-AzRestMethod` with a `https://graph.microsoft.com` address for Microsoft Graph calls.
- Terraform signs in through the Azure CLI only. The parameter block now points the CLI at this tenant.
- An import-only plan ends `Plan: <n> to import, 0 to add, 0 to change, 0 to destroy.`
- Configuration generation stops on a resource whose arguments conflict. Remove that block and write the resource by hand, as Step 3 says.

## Sources

- Lab repository: `entra/legacy/README.md`, `entra/legacy/imports.tf`, `entra/legacy/locals.tf`, `policy/`, `.github/scripts/tf-roots.sh`, `docs/runbooks/entra.md`.
- Project: `claude/migration-step-runbooks.md`, runbook S2; `claude/slide-by-slide-configuration-runbook.md`, section 12.2.
- Microsoft Learn: Invoke-AzRestMethod. https://learn.microsoft.com/powershell/module/az.accounts/invoke-azrestmethod
- Microsoft Learn: Authenticate Terraform to Azure. https://learn.microsoft.com/azure/developer/terraform/authenticate-to-azure
- HashiCorp: Generating configuration. https://developer.hashicorp.com/terraform/language/import/generating-configuration

Draft v4, December 8, 2026. Contains no secrets.
