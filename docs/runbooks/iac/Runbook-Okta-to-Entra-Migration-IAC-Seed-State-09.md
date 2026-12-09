# Runbook 09: Seed the State

An empty Terraform state file for each switched-on Entra root, so the read-only planner has something to read

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Windows PC for one command; Azure Cloud Shell, PowerShell, for the rest |
| Time needed | 20 minutes |
| Before | Runbook 08, Repository Wiring |
| Next | Runbook 10, First Runs |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | ☁️ CLD | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|
| Collect the state keys | 🟥 A |  | 🟦 R |  |
| Grant the temporary data role | ⬜ I | 🟦 R |  | 🟥 A |
| Create the state files | 🟥 A | 🟦 R | ⬜ I |  |
| Remove the temporary role | ⬜ I | 🟦 R |  | 🟥 A |

## Environments

Run this runbook once per environment: nonprod first, then prod, each in its own Cloud Shell session signed in to that tenant.

| Item | nonprod | prod |
|---|---|---|
| Container | `tfstate-nonprod` | `tfstate-prod` |
| Storage account | The nonprod account | The prod account |
| Your temporary role | Granted and removed by you | Activated through PIM (Privileged Identity Management) under a change record, removed the same day |
| Keys | The roots that have `tenants/nonprod.tfvars` | The roots that have `tenants/prod.tfvars` |

## 1. Concept

- **The planner cannot create state.** It holds a read-only role, so its first plan on a new root fails with `403 AuthorizationPermissionMismatch`.
- **Seed once.** An identity that can write creates the empty file. After that the applier maintains it.
- **Key.** A state file's path inside its container, for example `entra/platform/terraform.tfstate`.
- **No repository needed.** The file is created from its key alone, so Cloud Shell needs no GitHub credential.
- **Repeat per new root.** `entra/legacy` in Runbook 13 and each wave in Runbook 14 come back here.

## 2. Scope

| In scope | Out of scope |
|---|---|
| One empty state file per switched-on Entra root | Okta inventory state. The reader can write its own container |
| A data role for you, removed the same day | Any change to the tenant |

## 3. Before you start

- [ ] Runbook 08 is complete on a branch.
- [ ] Owner, or Role Based Access Control Administrator, on the resource group.
- [ ] The state keys of the switched-on roots. In the repository folder on the Windows PC:

```powershell
$EnvName = 'nonprod'   # or 'prod'
Get-ChildItem entra -Recurse -Filter "$EnvName.tfvars" | ForEach-Object {
    $root = $_.Directory.Parent.FullName
    (Select-String -Path "$root\backend.tf" -Pattern 'key\s*=\s*"([^"]+)"').Matches[0].Groups[1].Value
}
```

After Runbook 08 this prints one key: `entra/platform/terraform.tfstate`.

## 4. Access decisions

| | Broad (not used) | Narrow (this runbook) |
|---|---|---|
| Who creates state | The planner gets write access | You, once, with a role removed the same day |
| Blast radius | Any pull request, from any branch, could write or delete state for good | Your account can write one container for about 15 minutes |
| Cost | None | This runbook, per new root |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | Your interactive Cloud Shell sign-in. Terraform uses it through the Azure CLI (command-line interface). No account key. |
| Identity | Your admin account, for this bootstrap task. |
| Authorization (AuthZ) | Storage Blob Data Contributor on `tfstate-<env>`, granted in Step 1 and removed in Step 4. |

## 5. Parameters

Replace the key list with the output from Section 3.

```powershell
$TenantId = '<tenant ID for this environment>'
$SubId    = '<subscription ID>'
$Rg       = '<resource group>'
$Sa       = '<storage account>'
$EnvName  = 'nonprod'   # or 'prod'
$Keys     = @('entra/platform/terraform.tfstate')
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
$saId  = (Get-AzStorageAccount -ResourceGroupName $Rg -Name $Sa).Id
$scope = "$saId/blobServices/default/containers/tfstate-$EnvName"
$me    = (Get-AzADUser -SignedIn).Id
$role  = 'Storage Blob Data Contributor'
```

## 6. Steps

### Step 1. Give yourself the temporary role

```powershell
New-AzRoleAssignment -ObjectId $me -RoleDefinitionName $role -Scope $scope | Out-Null
"Granted $(Get-Date -Format 'HH:mm'). Remove in Step 4."
```

Wait three to five minutes.

- [ ] Done. Time granted: ________

### Step 2. Make a working folder with an empty backend block

HCL is HashiCorp Configuration Language, the language Terraform files are written in.

```powershell
$work = Join-Path $HOME 'seed-state'
New-Item -ItemType Directory -Path $work -Force | Out-Null
@'
terraform {
  backend "azurerm" {
    use_azuread_auth = true
  }
}
'@ | Set-Content (Join-Path $work 'backend.tf')
az account set --subscription $SubId
az account show --query '{tenant:tenantId, subscription:name}' -o table
terraform version
```

**Expected:** the tenant and subscription for this environment. Terraform signs in to Azure through the Azure CLI (command-line interface), not through Azure PowerShell, so the CLI must point at the same subscription.

- [ ] Done. Terraform version: ________

### Step 3. Create each state file

```powershell
foreach ($k in $Keys) {
    terraform "-chdir=$work" init -input=false -reconfigure `
        "-backend-config=storage_account_name=$Sa" `
        "-backend-config=container_name=tfstate-$EnvName" `
        "-backend-config=key=$k"
    if ($LASTEXITCODE -ne 0) { Write-Warning "init failed for $k" }
}
```

**Expected:** "Terraform has been successfully initialized" for each key. No warnings.

> **Watch for:** 403 `AuthorizationPermissionMismatch` means the Step 1 role is not effective yet. Wait and re-run. It is safe to run twice.

Confirm the files exist:

```powershell
$ctx = New-AzStorageContext -StorageAccountName $Sa -UseConnectedAccount
Get-AzStorageBlob -Container "tfstate-$EnvName" -Context $ctx | Select-Object Name, Length
```

**Expected:** one row per key.

- [ ] Done.

### Step 4. Remove your role and clean up

```powershell
Remove-AzRoleAssignment -ObjectId $me -RoleDefinitionName $role -Scope $scope
Remove-Item $work -Recurse -Force
Get-AzRoleAssignment -Scope $scope | Where-Object ObjectId -eq $me | Select-Object RoleDefinitionName
```

**Expected:** the last command prints nothing.

- [ ] Done. Time removed: ________

## 7. Verify

| Check | Pass when |
|---|---|
| State files | One blob per key in `tfstate-<env>` |
| Your access | No data role on the container |

## 8. Next step

Go to **Runbook 10, First Runs**. When this runbook is used for a later root, return to the runbook that sent you here.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| "Key based authentication is not permitted" | The backend block is missing `use_azuread_auth = true`. Repeat Step 2. |
| "Error building ARM Config" | Terraform cannot use the Cloud Shell sign-in. Run `az account set --subscription $SubId` and retry. |
| No blob after a successful init | This Terraform version did not write an empty state. Run `terraform init` from the real root on a machine with the repository and the pinned version, with the same three `-backend-config` values. |
| The planner still fails on a root | Its key is not in `$Keys`, or differs from its `backend.tf`. Compare with Section 3. |
| The session closed before Step 4 | Open a new one, paste the Section 5 block, run Step 4. |

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- The azurerm backend needs `use_azuread_auth` to use a container role.
- `storage_account_name`, `container_name` and `key` can be passed with `-backend-config`.

From the lab repository:

- The lab creates state the same way, with `terraform init -reconfigure -backend-config=container_name=...` from the root folder and the owner's own sign-in (`docs/runbooks/azure.md`, `entra/waves/README.md`).
- The planner's failure on a missing state file is `403 AuthorizationPermissionMismatch`.

Checked against vendor documentation, second pass, December 8, 2026:

- Terraform signs in to Azure through the Azure CLI only. Step 2 now points the CLI at this environment's subscription.
- `New-AzStorageContext -UseConnectedAccount` authorizes blob calls with the signed-in identity.
- Cloud Shell carries a recent Terraform. Terraform 1.x reads state written by another 1.x release, so the pinned pipeline version reads these files.

## Sources

- Lab repository: `docs/runbooks/azure.md`, `entra/waves/README.md`, `.github/scripts/tf-roots.sh`.
- Project: `demo-tenant-state-storage-runbook.docx`, Section 8.
- HashiCorp: azurerm backend. https://developer.hashicorp.com/terraform/language/backend/azurerm
- Microsoft Learn: Authenticate Terraform to Azure. https://learn.microsoft.com/azure/developer/terraform/authenticate-to-azure
- Microsoft Learn: Run PowerShell commands with Microsoft Entra credentials to access blob data. https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-data-operations-powershell

Draft v4, December 8, 2026. Contains no secrets.
