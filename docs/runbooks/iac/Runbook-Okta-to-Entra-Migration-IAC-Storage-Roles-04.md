# Runbook 04: Storage Roles

Blob access for each pipeline identity, matched to what its workflow does

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Azure Cloud Shell, PowerShell |
| Time needed | 10 minutes |
| Before | Runbook 03, Pipeline Identities |
| Next | Runbook 05, Okta Key Custody |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | 🔑 ENG | ☁️ CLD | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|:-:|
| Define which identity gets which container | 🟦 R |  | 🟨 C | 🟨 C | 🟥 A |
| Assign the five roles | 🟥 A | ⬜ I | 🟦 R | ⬜ I |  |
| Verify nothing sits above container scope | 🟥 A |  | 🟦 R |  | ⬜ I |
| Accept risk AR-01 | 🟦 R |  |  | 🟨 C | 🟥 A |

## Environments

Run this runbook once per environment: nonprod first, then prod, each in its own Cloud Shell session signed in to that tenant.

| Item | nonprod | prod |
|---|---|---|
| Storage account | The nonprod account | The prod account, in the prod tenant |
| Containers | `tfstate-nonprod`, `tfstate-okta-nonprod`, `okta-exports` | `tfstate-prod`, `tfstate-okta-prod`, `okta-exports` |
| Identities | The `-nonprod` three | The `-prod` three |
| Your role to assign | Owner on the resource group | Role Based Access Control Administrator on the resource group, through PIM (Privileged Identity Management) |

## 1. Concept

- **Data role.** Permission to read or write blobs. Being Owner of the account does not include it.
- **Container scope.** Each role is assigned on one container, never on the account or subscription.
- **Read is enough to plan.** A plan run with `-lock=false` only reads state. The repository already plans this way for pull requests, drift and the snapshot.
- **Only the applier writes Entra state.**

## 2. Scope

| In scope | Out of scope |
|---|---|
| Five role assignments | Your own temporary access (Runbook 09) |
| A check that nothing sits above container scope | Key Vault roles (Runbook 05) |

## 3. Before you start

- [ ] Runbooks 02 and 03 are complete.
- [ ] Owner, or Role Based Access Control Administrator, on the resource group.

## 4. Access decisions

| Workflow | Identity | Storage action | Role | Container |
|---|---|---|---|---|
| `plan.yml` | Planner | Reads Entra state | Storage Blob Data Reader | `tfstate-<env>` |
| `apply.yml` | Applier | Reads and writes Entra state | Storage Blob Data Contributor | `tfstate-<env>` |
| `drift.yml` | Reader | Reads Entra state | Storage Blob Data Reader | `tfstate-<env>` |
| `snapshot.yml` | Reader | Reads Okta inventory state; records imports | Storage Blob Data Contributor | `tfstate-okta-<env>` |
| `snapshot.yml` | Reader | Uploads the per-user export | Storage Blob Data Contributor | `okta-exports` |

| | Broad (lab, not used) | Narrow (this runbook) |
|---|---|---|
| Reader's state access | Contributor on the container that also holds Entra state | Read-only on Entra state; write only on the Okta inventory container |
| Blast radius | A workflow running as the reader could overwrite Entra state | The reader can change only inventory state, which is never applied to a live platform |
| Cost | None | One `container_name` value in `okta-inventory/backend.tf` (Runbook 08) |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | Unchanged: GitHub OIDC (OpenID Connect). |
| Identity | The three pipeline identities. |
| Authorization (AuthZ) | The five rows above. |

| ID | Accepted risk | Revisit when |
|---|---|---|
| AR-01 | Plans run with `-lock=false`, so a plan during an apply can show a stale difference | A stale-plan incident |

## 5. Parameters

```powershell
$TenantId = '<tenant ID for this environment>'
$SubId    = '<subscription ID>'
$Rg       = '<resource group>'
$Sa       = '<storage account>'
$EnvName  = 'nonprod'   # or 'prod'
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
$base = "$((Get-AzStorageAccount -ResourceGroupName $Rg -Name $Sa).Id)/blobServices/default/containers"
```

## 6. Steps

### Step 1. Define the assignments

```powershell
$dc = 'Storage Blob Data Contributor'
$dr = 'Storage Blob Data Reader'
$map = @(
    @{ App = "iac-applier-$EnvName"; Role = $dc; Box = "tfstate-$EnvName" }
    @{ App = "iac-planner-$EnvName"; Role = $dr; Box = "tfstate-$EnvName" }
    @{ App = "iac-reader-$EnvName";  Role = $dr; Box = "tfstate-$EnvName" }
    @{ App = "iac-reader-$EnvName";  Role = $dc; Box = "tfstate-okta-$EnvName" }
    @{ App = "iac-reader-$EnvName";  Role = $dc; Box = 'okta-exports' }
)
```

- [ ] Done.

### Step 2. Assign them

Safe to run twice.

```powershell
foreach ($m in $map) {
    $sp = Get-AzADServicePrincipal -DisplayName $m.App | Select-Object -First 1
    if (-not $sp) { Write-Warning "$($m.App) not found"; continue }
    $scope = "$base/$($m.Box)"
    if (Get-AzRoleAssignment -ObjectId $sp.Id -Scope $scope -RoleDefinitionName $m.Role) { continue }
    New-AzRoleAssignment -ObjectId $sp.Id -RoleDefinitionName $m.Role -Scope $scope | Out-Null
    "assigned  $($m.App)  $($m.Role)  $($m.Box)"
}
```

**Expected:** five lines on the first run. No warnings.

- [ ] Done.

## 7. Verify

```powershell
Get-AzRoleAssignment | Where-Object DisplayName -like 'iac-*' |
    Sort-Object DisplayName, Scope |
    Select-Object DisplayName, RoleDefinitionName,
        @{ n = 'Container'; e = { ($_.Scope -split '/containers/')[1] } }
```

| Check | Pass when |
|---|---|
| Rows | Five |
| Container column | Filled on every row. An empty value means a role above container scope: remove it |
| Reader on `tfstate-<env>` | Reader, not Contributor |

## 8. Next step

Go to **Runbook 05, Okta Key Custody**. Role assignments take a few minutes to become effective; they are not used until Runbook 10.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `AuthorizationFailed` | You need Owner, or Role Based Access Control Administrator, on the resource group. |
| "not found" warning | Complete Runbook 03, or correct the name. |
| A workflow gets 403 `AuthorizationPermissionMismatch` on state | The state file does not exist yet (Runbook 09), or the role is on the wrong container. |

**Fallback, the lab pattern.** Use only if the Okta inventory cannot move to its own container. Record AR-07 in Runbook 11.

```powershell
$sp = Get-AzADServicePrincipal -DisplayName "iac-reader-$EnvName"
New-AzRoleAssignment -ObjectId $sp.Id -RoleDefinitionName $dc -Scope "$base/tfstate-$EnvName"
```

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- HashiCorp recommends Storage Blob Data Contributor on the container for an identity that writes state.

From the lab repository:

- `tf-roots.sh` runs `init` and `plan` with `-lock=false` in plan and drift mode, and with a lock only in apply mode.
- `snapshot.yml` plans `okta-inventory` with `-lock=false`.
- The lab gave the reader Contributor on the shared state container; this runbook does not.

Checked against vendor documentation, second pass, December 8, 2026:

- Terraform signs in with the identity's Microsoft Entra token when `use_azuread_auth` is set, so the container roles in this runbook are the only access it has.

## Sources

- Project: `demo-tenant-state-storage-runbook.docx`, Step 6.
- Lab repository: `.github/scripts/tf-roots.sh`, `.github/workflows/snapshot.yml`, `docs/runbooks/azure.md`.
- HashiCorp: azurerm backend. https://developer.hashicorp.com/terraform/language/backend/azurerm

Draft v4, December 8, 2026. Contains no secrets.
