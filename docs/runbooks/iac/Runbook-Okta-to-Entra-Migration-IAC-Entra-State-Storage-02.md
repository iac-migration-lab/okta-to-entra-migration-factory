# Runbook 02: Entra State Storage

The Azure Storage account that holds Terraform state and the Okta exports

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026. Replaces the demo tenant state storage runbook, draft v1 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Azure Cloud Shell, PowerShell |
| Time needed | 25 minutes |
| Before | Runbook 01, Okta Reader Access |
| Next | Runbook 03, Pipeline Identities |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | 🔑 ENG | ☁️ CLD | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|:-:|
| Confirm the subscription and tenant | 🟥 A | ⬜ I | 🟦 R |  |  |
| Create the resource group and storage account | 🟥 A |  | 🟦 R | ⬜ I | 🟨 C |
| Turn on versioning, soft delete and the delete lock | 🟥 A |  | 🟦 R |  | 🟨 C |
| Create the three containers | 🟥 A | ⬜ I | 🟦 R | ⬜ I |  |
| Verify and file the evidence | 🟥 A |  | 🟦 R |  | ⬜ I |
| Accept risks Demo-01 and AR-04 | 🟦 R |  | 🟨 C |  | 🟥 A |

## Environments

Run this runbook once per environment: nonprod first, then prod, each in its own Cloud Shell session signed in to that tenant.

| Item | nonprod | prod |
|---|---|---|
| Subscription | In the nonprod tenant | In the prod tenant. Nothing is shared between the two |
| Redundancy | `Standard_LRS`, locally redundant | `Standard_ZRS`, zone redundant |
| Your role | Owner on the subscription is acceptable (Demo-01) | Owner on the resource group only, activated through PIM (Privileged Identity Management) |
| Network | Public endpoint with RBAC (role-based access control) only (AR-04) | Decide before the first prod apply: build private networking, or re-accept AR-04 with a new date |

## 1. Concept

- **State.** Terraform's record of what it manages. It can hold sensitive values, so it lives in storage and never in Git.
- **One container per purpose.** Entra state, Okta inventory state and the per-user Okta export each get a container, so each identity can be given exactly one.
- **Entra sign-in only.** Account keys are switched off. Every reader and writer is a named identity with a role on one container.
- **Recoverable.** Versioning and soft delete keep earlier copies of every state file.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Resource group, storage account, three containers | Roles for the pipeline identities (Runbook 04) |
| Versioning, soft delete, a delete lock | Key Vault (Runbook 05) |
| | Private networking, a budget alert, anything for prod |

## 3. Before you start

- [ ] The subscription sits in this environment's Entra tenant. Step 1 checks.
- [ ] Owner on the subscription.
- [ ] A storage account name: 3 to 24 lowercase letters and digits, unique across Azure.

Open Cloud Shell: sign in to the Azure portal as that tenant's admin, then open `https://portal.azure.com/?feature.azureconsole.shell=pwsh#cloudshell`. On first launch choose **No storage account required**.

> **Watch for:** Cloud Shell recycles an idle session after about 20 minutes. Paste the Section 5 block again to restore the variables.

## 4. Access decisions

| Decision | Broad (not used) | Narrow (this runbook) | Blast radius of broad | Cost of narrow |
|---|---|---|---|---|
| Pipeline access | Account key, or a role on the subscription | One data role on one container per identity | Read and write every state file | 10 minutes in Runbook 04 |
| Your own access | Standing data role | None. A same-day role when needed | Your account can alter state at any time | The portal shows an authorization error when you browse a container |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | You: interactive sign-in with multi-factor authentication. Pipelines: GitHub OIDC (OpenID Connect). Shared key access is off. |
| Identity | The pipeline identities from Runbook 03. Never your own account. |
| Authorization (AuthZ) | Assigned in Runbook 04, at container scope. A delete lock protects the account. |

| ID | Accepted risk | Revisit when |
|---|---|---|
| Demo-01 | nonprod only: your account holds standing Owner on the subscription | Never accepted for prod |
| AR-04 | The account has a public endpoint, protected by RBAC (role-based access control) only | Before the first prod apply |

## 5. Parameters

| Parameter | Your value | Rule |
|---|---|---|
| `$TenantId` | | Demo Entra tenant ID |
| `$SubId` | | Subscription ID |
| `$Region` | westus3 | Any allowed region |
| `$Rg` | | Suggested: `rg-<short-name>-iac-nonprod` |
| `$Sa` | | Suggested: `st<shortname>iactfstatenp` |
| `$EnvName` | nonprod | Leave as is |

```powershell
$EnvName  = 'nonprod'   # or 'prod'
$TenantId = '<tenant ID for this environment>'
$SubId    = '<subscription ID in that tenant>'
$Region   = 'westus3'
$Rg       = "rg-<short-name>-iac-$EnvName"
$Sa       = 'st<shortname>iactfstate<np or prd>'
$Sku      = 'Standard_LRS'   # 'Standard_ZRS' for prod
$svc      = @{ ResourceGroupName = $Rg; StorageAccountName = $Sa }
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
```

## 6. Steps

### Step 1. Confirm the subscription and the name

```powershell
Get-AzSubscription -SubscriptionId $SubId | Select-Object Name, HomeTenantId, State
Get-AzStorageAccountNameAvailability -Name $Sa
```

**Expected:** HomeTenantId is this environment's tenant. State is Enabled. NameAvailable is True.

> **Watch for:** a different HomeTenantId means stop. Pipeline identities from one tenant cannot hold roles on a subscription in another directory.

- [ ] Done.

### Step 2. Register the storage resource provider

```powershell
Register-AzResourceProvider -ProviderNamespace Microsoft.Storage | Out-Null
Get-AzResourceProvider -ProviderNamespace Microsoft.Storage |
    Select-Object ProviderNamespace, RegistrationState -Unique
```

**Expected:** Registered. Re-run the second command until it is.

- [ ] Done.

### Step 3. Create the resource group

```powershell
$tags = @{ owner = 'iam-platform'; purpose = 'iac-state'; env = $EnvName }
New-AzResourceGroup -Name $Rg -Location $Region -Tag $tags |
    Select-Object ResourceGroupName, ProvisioningState
```

**Expected:** Succeeded.

- [ ] Done.

### Step 4. Create the storage account

```powershell
$p = @{
    ResourceGroupName = $Rg; Name = $Sa; Location = $Region
    SkuName = $Sku; Kind = 'StorageV2'
    AllowSharedKeyAccess = $false; AllowBlobPublicAccess = $false
    MinimumTlsVersion = 'TLS1_2'; EnableHttpsTrafficOnly = $true
}
New-AzStorageAccount @p | Select-Object StorageAccountName, ProvisioningState
```

**Expected:** Succeeded, after 20 to 40 seconds. `$Sku` sets the redundancy for this environment.

- [ ] Done.

### Step 5. Turn on versioning and soft delete

```powershell
Update-AzStorageBlobServiceProperty @svc -IsVersioningEnabled $true | Out-Null
Enable-AzStorageBlobDeleteRetentionPolicy @svc -RetentionDays 30 | Out-Null
Enable-AzStorageContainerDeleteRetentionPolicy @svc -RetentionDays 30 | Out-Null
```

**Expected:** no errors.

- [ ] Done.

### Step 6. Create the three containers

```powershell
foreach ($c in "tfstate-$EnvName", "tfstate-okta-$EnvName", 'okta-exports') {
    New-AzRmStorageContainer @svc -Name $c -PublicAccess None | Select-Object Name, PublicAccess
}
```

| Container | Holds |
|---|---|
| `tfstate-<env>` | State for every Entra root |
| `tfstate-okta-<env>` | State for the Okta inventory |
| `okta-exports` | Per-user Okta export. Personal data |

- [ ] Done.

### Step 7. Lock the account against deletion

```powershell
$lock = @{
    LockName = 'lock-iac-state'; LockLevel = 'CanNotDelete'
    ResourceGroupName = $Rg; ResourceName = $Sa
    ResourceType = 'Microsoft.Storage/storageAccounts'
}
New-AzResourceLock @lock -Force | Select-Object Name
```

- [ ] Done.

## 7. Verify

```powershell
Get-AzStorageAccount -ResourceGroupName $Rg -Name $Sa |
    Select-Object AllowSharedKeyAccess, AllowBlobPublicAccess, MinimumTlsVersion
Get-AzStorageBlobServiceProperty @svc | Select-Object IsVersioningEnabled,
    @{ n = 'SoftDeleteDays'; e = { $_.DeleteRetentionPolicy.Days } }
Get-AzRmStorageContainer @svc | Select-Object Name, PublicAccess
```

| Check | Pass when |
|---|---|
| Shared key and anonymous access | Both False |
| Transport security | `TLS1_2` |
| Versioning and soft delete | True, and 30 days |
| Containers | Exactly three, all None |

Copy the output into the build evidence. It contains no secrets.

## 8. Next step

Go to **Runbook 03, Pipeline Identities**. Keep `$Rg` and `$Sa`; Runbooks 04, 05, 07, 08 and 09 use them.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `MissingSubscriptionRegistration` | Repeat Step 2 and wait for Registered. |
| The name is not available | Change `$Sa` and re-run Step 1. |
| The portal says you have no access to a container | By design. Your account holds no data role. |
| A variable is empty | The session recycled. Paste the Section 5 block. |

**Teardown, nonprod only.** This deletes every state file:

```powershell
Remove-AzResourceLock -LockName 'lock-iac-state' -ResourceGroupName $Rg `
    -ResourceName $Sa -ResourceType 'Microsoft.Storage/storageAccounts' -Force
Remove-AzResourceGroup -Name $Rg -Force
```

## 10. What was checked

Checked against vendor documentation, November 24 and December 8, 2026:

- Storage account parameters, versioning, blob and container soft delete, and container creation through the management plane.
- The Terraform azurerm backend signs in with Entra ID when `use_azuread_auth` is set.

Changed from draft v1:

- A third container, `tfstate-okta-<env>`, so the reader never needs write access to Entra state.
- Role assignments moved to Runbook 04; backend and GitHub values moved to Runbooks 07 and 08.

Checked against vendor documentation, second pass, December 8, 2026:

- `Get-AzSubscription` returns `HomeTenantId`.
- `New-AzResourceLock` takes the lock name, level, resource name, resource type, resource group and `-Force` used in Step 6.

## Sources

- Project: `demo-tenant-state-storage-runbook.docx`; `claude/build-by-hand-enterprise-windows.md`, section 5.
- Lab repository: `docs/runbooks/azure.md`.
- HashiCorp: azurerm backend. https://developer.hashicorp.com/terraform/language/backend/azurerm
- Microsoft Learn: New-AzResourceLock. https://learn.microsoft.com/powershell/module/az.resources/new-azresourcelock

Draft v4, December 8, 2026. Contains no secrets.
