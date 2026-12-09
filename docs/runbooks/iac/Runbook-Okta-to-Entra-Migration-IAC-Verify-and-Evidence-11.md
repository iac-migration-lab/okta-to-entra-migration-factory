# Runbook 11: Verify and Evidence

A read-only check of what was built, a manual checklist, and the access register

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Azure Cloud Shell, PowerShell; a browser |
| Time needed | 30 minutes |
| Before | Runbook 10, First Runs |
| Next | Runbook 12, Okta Inventory |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer · 📋 CHG Change Manager

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ☁️ CLD | ⚙️ DEV | 🛡️ SEC | 📋 CHG |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Run the read-only checks | 🟥 A | 🟦 R |  | 🟨 C |  |  |  |
| Fix any failure in its owning runbook | 🟥 A | 🟦 R |  | 🟦 R | 🟦 R |  |  |
| Complete the GitHub and Okta manual checks | 🟥 A |  | 🟦 R |  | 🟦 R |  |  |
| Save the evidence | 🟥 A |  |  |  | 🟦 R | ⬜ I |  |
| Maintain the access register | 🟦 R | 🟨 C | 🟨 C | 🟨 C |  | 🟥 A |  |
| Date and accept the risks | 🟦 R |  |  |  |  | 🟥 A | ⬜ I |

## Environments

Run this runbook once per environment: nonprod first, then prod, each in its own Cloud Shell session signed in to that tenant. Keep one copy of Sections 7 and 8 per environment.

| Item | nonprod | prod |
|---|---|---|
| Risks marked Demo- | May be accepted, with a date | Cannot be accepted. Each is closed by the narrow control |
| Expected reviewer | Optional on `nonprod` | Required on `prod`, self-review prevented |
| Human admin access | Standing roles are tolerated | Roles activated through PIM (Privileged Identity Management) only |
| Review cadence | At each change | At each change, and monthly |

## 1. Concept

- **Verify what exists, not what was intended.** The checks read the live settings and compare them with the narrow design.
- **Evidence.** The output is saved, so a reviewer can see the state on a date without access to the tenant.
- **Access register.** One row per identity: how it signs in, what it may do, who owns it, when it is reviewed.
- **Run it again** after any change to an identity, a role or a setting.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Four short read-only checks | Fixing what they find. Each failure names its runbook |
| A manual checklist for GitHub and Okta | Log streaming and alerting |
| The access register and accepted risks | |

## 3. Before you start

- [ ] Runbooks 01 to 10 are complete.
- [ ] The names and IDs from the earlier runbooks.

## 4. Access decisions

Read access only. The checks read role assignments and settings, never the stored key.

| Layer | Decision |
|---|---|
| Authentication (AuthN) | Your interactive Cloud Shell sign-in. |
| Identity | Your own account. |
| Authorization (AuthZ) | Read only. A data role still on your account is reported as a failure. |

## 5. Parameters

```powershell
$TenantId = '<tenant ID for this environment>'
$SubId    = '<subscription ID>'
$Rg       = '<resource group>'
$Sa       = '<storage account>'
$Kv       = '<key vault name, or empty>'
$EnvName  = 'nonprod'   # or 'prod'
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
$r = [System.Collections.Generic.List[object]]::new()
function Add-Check($Area, $Check, $Pass, $Detail) {
    $r.Add([pscustomobject]@{ Area = $Area; Check = $Check
        Result = if ($Pass) { 'PASS' } else { 'FAIL' }; Detail = "$Detail" })
}
```

## 6. Steps

### Step 1. Check the identities

```powershell
$expect = @{ "iac-reader-$EnvName" = 2; "iac-planner-$EnvName" = 2; "iac-applier-$EnvName" = 6 }
foreach ($n in $expect.Keys) {
    $app = Get-AzADApplication -DisplayName $n | Select-Object -First 1
    $sp  = Get-AzADServicePrincipal -ApplicationId $app.AppId
    $sec = @(Get-AzADAppCredential -ObjectId $app.Id).Count +
           @(Get-AzADSpCredential -ObjectId $sp.Id).Count
    Add-Check 'Identity' "$n has no secret" ($sec -eq 0) "secrets: $sec"
    $sub = @((Get-AzADAppFederatedCredential -ApplicationObjectId $app.Id).Subject)
    Add-Check 'Identity' "$n trusts no branch" (@($sub -match ':ref:').Count -eq 0) ($sub -join ' ; ')
    $g = @(Get-AzADServicePrincipalAppRoleAssignment -ServicePrincipalId $sp.Id).Count
    Add-Check 'Identity' "$n Graph permissions" ($g -eq $expect[$n]) "have $g, expect $($expect[$n])"
    $wide = @(Get-AzRoleAssignment -ObjectId $sp.Id |
        Where-Object { $_.Scope -notmatch '/containers/[^/]+$|/secrets/[^/]+$' })
    Add-Check 'Identity' "$n Azure roles are narrow" ($wide.Count -eq 0) "wide: $($wide.Count)"
}
```

- [ ] Done.

### Step 2. Check storage

```powershell
$sa = Get-AzStorageAccount -ResourceGroupName $Rg -Name $Sa
Add-Check 'Storage' 'Shared key access off' ($sa.AllowSharedKeyAccess -eq $false) $sa.AllowSharedKeyAccess
Add-Check 'Storage' 'Anonymous access off' ($sa.AllowBlobPublicAccess -eq $false) $sa.AllowBlobPublicAccess
$b = Get-AzStorageBlobServiceProperty -ResourceGroupName $Rg -StorageAccountName $Sa
Add-Check 'Storage' 'Versioning on' ($b.IsVersioningEnabled -eq $true) $b.IsVersioningEnabled
Add-Check 'Storage' 'Soft delete 30 days' ($b.DeleteRetentionPolicy.Days -eq 30) $b.DeleteRetentionPolicy.Days
$boxes = (Get-AzRmStorageContainer -ResourceGroupName $Rg -StorageAccountName $Sa).Name
foreach ($c in "tfstate-$EnvName", "tfstate-okta-$EnvName", 'okta-exports') {
    Add-Check 'Storage' "Container $c" ($boxes -contains $c) ''
}
```

- [ ] Done.

### Step 3. Check the vault and your own access

```powershell
if ($Kv) {
    $v = Get-AzKeyVault -VaultName $Kv -ResourceGroupName $Rg
    Add-Check 'Key Vault' 'Azure RBAC on' ($v.EnableRbacAuthorization -eq $true) $v.EnableRbacAuthorization
    Add-Check 'Key Vault' 'Purge protection on' ($v.EnablePurgeProtection -eq $true) $v.EnablePurgeProtection
    $atVault = @(Get-AzRoleAssignment -Scope $v.ResourceId |
        Where-Object { $_.RoleDefinitionName -like 'Key Vault*' -and $_.Scope -eq $v.ResourceId })
    Add-Check 'Key Vault' 'No data role at vault scope' ($atVault.Count -eq 0) ($atVault.DisplayName -join ', ')
}
$me = (Get-AzADUser -SignedIn).Id
$mine = @(Get-AzRoleAssignment -ObjectId $me |
    Where-Object RoleDefinitionName -match 'Blob Data|Key Vault Secrets|Key Vault Administrator')
Add-Check 'Your access' 'No leftover data role' ($mine.Count -eq 0) ($mine.RoleDefinitionName -join ', ')
```

- [ ] Done.

### Step 4. Print the result

```powershell
$r | Format-Table Area, Check, Result, Detail -AutoSize -Wrap
"{0} PASS, {1} FAIL  {2}" -f @($r | Where-Object Result -eq 'PASS').Count,
    @($r | Where-Object Result -eq 'FAIL').Count, (Get-Date -Format 'yyyy-MM-dd HH:mm')
```

**Expected:** every row PASS.

| Failing check | Go to |
|---|---|
| A secret on an identity, or a branch subject | Runbook 03 |
| Graph permission count | Runbook 03. A higher count is correct after Runbook 14 adds the deferred permissions |
| Azure roles not narrow | Runbook 04 |
| Storage | Runbook 02 |
| Key Vault | Runbook 05 |
| Leftover data role on your account | Runbook 05, Step 8 or Runbook 09, Step 4 |

- [ ] Done. PASS: ____ FAIL: ____

### Step 5. Manual checks

- [ ] **GitHub environments.** Three for this environment, each `main` only; `prod` has a reviewer who is not the author.
- [ ] **GitHub secrets.** None, or only `OKTA_PRIVATE_KEY` in `okta-read-nonprod` if you used the fallback.
- [ ] **GitHub ruleset.** `protect-main` active, no bypass, four required checks.
- [ ] **Gate tests.** The three refusals from Runbook 10, Step 6 have evidence.
- [ ] **Okta reader.** Eight read scopes, Read-Only Administrator, one active key.
- [ ] **Okta write refused.** Runbook 05, Step 6 recorded HTTP 403.
- [ ] **Break-glass.** A test sign-in on record; the group has two members.
- [ ] **Nightly runs.** Two green nights of snapshot and drift.

### Step 6. Save the evidence

By pull request to `docs/build/evidence/`. None of it contains a secret.

- [ ] The Step 4 table, as `pipeline-verify-<date>.txt`.
- [ ] Screenshots of the GitHub settings pages.
- [ ] Links to the first apply, snapshot and drift runs.
- [ ] Sections 7 and 8 below, filled in.

## 7. Access register

| # | Identity | Type | AuthN | AuthZ | Owner | Review |
|---|---|---|---|---|---|---|
| E1 | `iac-reader-<env>` | Entra service principal | GitHub OIDC (OpenID Connect): `okta-read-<env>`, `entra-read-<env>` | Graph read. Blob: Reader on `tfstate-<env>`; Contributor on `tfstate-okta-<env>`, `okta-exports`. Secrets User on `okta-reader-key` | | |
| E2 | `iac-planner-<env>` | Entra service principal | GitHub OIDC: `pull_request` | Graph read. Blob: Reader on `tfstate-<env>` | | |
| E3 | `iac-applier-<env>` | Entra service principal | GitHub OIDC: `<env>`; prod is approval-gated | Graph: six permissions. Blob: Contributor on `tfstate-<env>` | | |
| O1 | `iac-okta-reader` | Okta service app | Private key JWT (JSON Web Token); key in Key Vault | Eight read scopes; Read-Only Administrator | | Key due: |
| B1 | `bg-admin-01`, `bg-admin-02` | Entra users | FIDO2 | Global Administrator, permanent | | Quarterly test |
| H1 | Named administrators | Entra users | Interactive, multi-factor | nonprod: Owner on the subscription. prod: PIM-activated roles on the resource group. No data roles | | |

## 8. Accepted risks

Write Accepted, Not used or Deferred, with a date. A risk is accepted only when dated.

| ID | Risk | Status and date | Revisit when |
|---|---|---|---|
| Demo-01 | nonprod only: standing Owner on the subscription | | Never accepted for prod |
| Demo-02 | nonprod only: self-approval of pull requests and deployments | | Never accepted for prod |
| Demo-03 | nonprod only: break-glass without FIDO2 keys | | Never accepted for prod |
| Demo-04 | nonprod only: Okta reader role covers the whole org | | Never accepted for prod |
| Demo-05 | nonprod only: break-glass credentials not in a PAM (Privileged Access Management) solution | | Never accepted for prod |
| AR-01 | Plans run with `-lock=false` | | A stale-plan incident |
| AR-02 | Applier holds `Application.ReadWrite.All` | Not used | Only if `OwnedBy` cannot work |
| AR-03 | Okta key is a long-lived secret | | Okta supports federation |
| AR-04 | Public endpoints on storage and the vault | | Due now for prod: build private networking or re-accept with a new date |
| AR-05 | Applier holds `AppRoleAssignment.ReadWrite.All` | Deferred | Runbook 14 |
| AR-06 | Applier holds `Policy.ReadWrite.ApplicationConfiguration` | Deferred | Runbook 14 |
| AR-07 | Reader can write Entra state | Not used | Only with the Runbook 04 fallback |
| AR-08 | Okta key as a GitHub secret with no expiry | Not used | nonprod only, with the Runbook 05 fallback |

## 9. Next step

The pipeline is built and proven. Go to **Runbook 12, Okta Inventory**, which gives it the source to migrate from.

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- The cmdlets that read federated credentials and Graph app role assignments.
- Azure RBAC (role-based access control) for Key Vault can be scoped to one secret.

Checked against vendor documentation, second pass, December 8, 2026:

- `Get-AzADUser -SignedIn`, `Get-AzADAppCredential -ObjectId` and `Get-AzADSpCredential -ObjectId`.
- `Get-AzStorageBlobServiceProperty` returns the versioning and delete-retention settings read in the script.

## Sources

- Project: `claude/build-by-hand-enterprise-windows.md`, sections 10 to 12.
- Lab repository: `docs/permission-register.md` (structure), `docs/runbooks/`.
- Runbooks 01 to 10 of this set.
- Microsoft Learn: Get-AzADSpCredential. https://learn.microsoft.com/powershell/module/az.resources/get-azadspcredential

Draft v4, December 8, 2026. Contains no secrets.
