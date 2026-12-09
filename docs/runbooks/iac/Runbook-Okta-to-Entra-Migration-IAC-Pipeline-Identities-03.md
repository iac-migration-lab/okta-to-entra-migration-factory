# Runbook 03: Pipeline Identities

Three Entra app registrations for the workflows, with federated credentials and no secrets

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Azure Cloud Shell, PowerShell |
| Time needed | 40 minutes |
| Before | Runbook 02, Entra State Storage |
| Next | Runbook 04, Storage Roles |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | 🔑 ENG | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|
| Work out the GitHub subject format | 🟥 A | 🟨 C | 🟦 R |  |
| Create the three app registrations | 🟥 A | 🟦 R | ⬜ I |  |
| Add the federated credentials | 🟥 A | 🟦 R | 🟨 C | ⬜ I |
| Grant Graph permissions (admin consent) | 🟨 C | 🟦 R |  | 🟥 A |
| Verify no secrets; hand client IDs to DevOps | 🟥 A | 🟦 R | ⬜ I |  |
| Decide the deferred permissions (AR-05, AR-06) | 🟦 R | 🟨 C |  | 🟥 A |

## Environments

Run this runbook once per environment: nonprod first, then prod, each in its own Cloud Shell session signed in to that tenant.

| Item | nonprod | prod |
|---|---|---|
| Identities | `iac-reader-nonprod`, `iac-planner-nonprod`, `iac-applier-nonprod` | The same three with the `-prod` suffix, in the prod tenant |
| Trusted GitHub environments | `nonprod`, `okta-read-nonprod`, `entra-read-nonprod` | `prod`, `okta-read-prod`, `entra-read-prod` |
| Who grants Graph permissions | Your admin account | A Privileged Role Administrator activated through PIM (Privileged Identity Management), recorded in the change |
| Deferred permissions (AR-05, AR-06) | Accepted for nonprod in Runbook 14 | Accepted separately for prod |

The subject prefix in Step 1 is the same for both environments, because it names the repository.

## 1. Concept

- **Three identities, three jobs.** The reader watches, the planner previews, the applier changes. Only the applier can write to Entra.
- **Federated credential.** Entra trusts a short-lived token that GitHub issues to one workflow run. Nothing is stored, so nothing can leak.
- **Subject.** The text in GitHub's token that says which repository and trigger asked. Entra matches it character for character.
- **Graph application permission.** What an identity may do in the tenant with no user present. Assigning it is the admin consent.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Three app registrations and service principals | Storage roles (Runbook 04) |
| Four federated credentials | Key Vault access (Runbook 05) |
| Graph permissions | GitHub variables (Runbook 07) |

## 3. Before you start

- [ ] Privileged Role Administrator or Global Administrator in this environment's tenant.
- [ ] The GitHub organization and repository names, as in the URL.
- [ ] The repository's subject format. If the GitHub CLI (command-line interface) is available anywhere you are signed in:

```powershell
gh api repos/<org>/<repo>/actions/oidc/customization/sub
gh api repos/<org>/<repo> --jq '{repo_id: .id, owner_id: .owner.id}'
```

`use_immutable_subject: true` means the immutable format. Without the CLI, see Step 1.

## 4. Access decisions

| Decision | Broad (lab, not used) | Narrow (this runbook) | Blast radius of broad | Cost of narrow |
|---|---|---|---|---|
| Credential | Client secret | Federated credential only | A leaked secret works from anywhere | None |
| Reader trust | Any workflow on `main` | The `entra-read-<env>` environment | Any merged workflow can act as the reader | One line in `drift.yml` (Runbook 08) |
| Applier, applications | `Application.ReadWrite.All` | `Application.ReadWrite.OwnedBy` | Every application in the tenant | An ownership step for apps the applier did not create |
| Applier, two risky permissions | Granted on day one | Deferred to the first wave | See AR-05 | One consent step in Runbook 14 |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | GitHub OIDC (OpenID Connect) federation. No secrets, no certificates. Each tenant trusts only its own environments. |
| Identity | `iac-reader-nonprod`, `iac-planner-nonprod`, `iac-applier-nonprod`. Owner: IAM (Identity and Access Management) platform. Review every 6 months. |
| Authorization (AuthZ) | Reader and planner: `Directory.Read.All`, `Policy.Read.All`. Applier: those plus `Application.Read.All`, `Application.ReadWrite.OwnedBy`, `Group.ReadWrite.All`, `Policy.ReadWrite.ConditionalAccess`. No directory roles. |

| ID | Risk | Status |
|---|---|---|
| AR-05 | `AppRoleAssignment.ReadWrite.All` lets the applier assign groups to apps, and also grant itself any Graph permission | Deferred to Runbook 14 |
| AR-06 | `Policy.ReadWrite.ApplicationConfiguration`, for claims policies | Deferred to Runbook 14 |
| AR-02 | `Application.ReadWrite.All` | Not used |

## 5. Parameters

| Parameter | Your value | Rule |
|---|---|---|
| `$TenantId` | | Demo Entra tenant ID |
| `$Org`, `$Repo` | | As in the repository URL |
| `$EnvName` | nonprod | Environment of the apply job |
| `$SubPrefix` | | Set in Step 1 |

```powershell
$TenantId = '<tenant ID for this environment>'
$Org      = '<GitHub organization>'
$Repo     = '<repository name>'
$EnvName  = 'nonprod'   # or 'prod'
$Issuer   = 'https://token.actions.githubusercontent.com'
$Audience = 'api://AzureADTokenExchange'
Set-AzContext -Tenant $TenantId | Out-Null
```

## 6. Steps

### Step 1. Set the subject prefix

Run one of the two lines.

```powershell
$SubPrefix = "repo:$Org/$Repo"
```

```powershell
$SubPrefix = "repo:$Org@<owner id>/$Repo@<repo id>"
```

| Format | Applies to |
|---|---|
| Name-based, first line | Repositories created before July 15, 2026 that have not opted in, been renamed or been transferred |
| Immutable, second line | Repositories created, renamed or transferred after that date, and any that opted in. The lab repository uses this format |

> **Watch for:** if you cannot tell, use the first line. The first sign-in in Runbook 10 then fails with `AADSTS700213`, and the error text shows the subject GitHub sent. Section 9 has the fix.

- [ ] Done. Format: ________

### Step 2. Create the apps and service principals

Safe to run twice. It reuses what exists.

```powershell
$apps = @{}
foreach ($n in "iac-reader-$EnvName", "iac-planner-$EnvName", "iac-applier-$EnvName") {
    $app = Get-AzADApplication -DisplayName $n | Select-Object -First 1
    if (-not $app) { $app = New-AzADApplication -DisplayName $n -SignInAudience AzureADMyOrg }
    $sp = Get-AzADServicePrincipal -ApplicationId $app.AppId
    if (-not $sp) { $sp = New-AzADServicePrincipal -ApplicationId $app.AppId }
    $apps[$n] = [pscustomobject]@{ Name = $n; AppId = $app.AppId; ObjId = $app.Id; SpId = $sp.Id }
}
$apps.Values | Format-Table Name, AppId, SpId
```

**Expected:** three rows.

- [ ] Done.

### Step 3. Add the federated credentials

```powershell
$fic = @(
    @{ App = "iac-reader-$EnvName";  Name = 'github-env-okta-read';  Suffix = "environment:okta-read-$EnvName" }
    @{ App = "iac-reader-$EnvName";  Name = 'github-env-entra-read'; Suffix = "environment:entra-read-$EnvName" }
    @{ App = "iac-planner-$EnvName"; Name = 'github-pull-request';   Suffix = 'pull_request' }
    @{ App = "iac-applier-$EnvName"; Name = "github-env-$EnvName";   Suffix = "environment:$EnvName" }
)
```

```powershell
foreach ($f in $fic) {
    New-AzADAppFederatedCredential -ApplicationObjectId $apps[$f.App].ObjId -Name $f.Name `
        -Issuer $Issuer -Audience $Audience -Subject "${SubPrefix}:$($f.Suffix)" |
        Select-Object Name, Subject
}
```

**Expected:** four rows.

> **Watch for:** GitHub sends the `pull_request` subject only when the plan job names no environment. The repository's `plan.yml` names none.

- [ ] Done.

### Step 4. Define the Graph permissions

```powershell
$graph = Get-AzADServicePrincipal -ApplicationId '00000003-0000-0000-c000-000000000000'
$roles = $graph.AppRole
$read  = 'Directory.Read.All', 'Policy.Read.All'
$perms = @{
    "iac-reader-$EnvName"  = $read
    "iac-planner-$EnvName" = $read
    "iac-applier-$EnvName" = $read + 'Application.Read.All', 'Application.ReadWrite.OwnedBy',
        'Group.ReadWrite.All', 'Policy.ReadWrite.ConditionalAccess'
}
```

- [ ] Done.

### Step 5. Grant them

```powershell
foreach ($n in $perms.Keys) {
    $have = @(Get-AzADServicePrincipalAppRoleAssignment -ServicePrincipalId $apps[$n].SpId).AppRoleId
    foreach ($p in $perms[$n]) {
        $role = $roles | Where-Object Value -eq $p
        if (-not $role) { Write-Warning "$p not found"; continue }
        if ($have -contains $role.Id) { continue }
        New-AzADServicePrincipalAppRoleAssignment -ServicePrincipalId $apps[$n].SpId `
            -ResourceId $graph.Id -AppRoleId $role.Id | Out-Null
        "$n  +  $p"
    }
}
```

**Expected:** ten lines: two, two and six. No warnings.

- [ ] Done.

## 7. Verify

```powershell
$apps.Values | ForEach-Object {
    [pscustomobject]@{
        Name     = $_.Name
        Secrets  = @(Get-AzADAppCredential -ObjectId $_.ObjId).Count +
                   @(Get-AzADSpCredential -ObjectId $_.SpId).Count
        Subjects = (Get-AzADAppFederatedCredential -ApplicationObjectId $_.ObjId).Subject -join ' ; '
        Graph    = @(Get-AzADServicePrincipalAppRoleAssignment -ServicePrincipalId $_.SpId).Count
    }
} | Format-List
```

| Check | Pass when |
|---|---|
| Secrets | 0 for all three |
| Subjects | Reader two, planner one, applier one |
| Graph | 2, 2 and 6 |

Print the values Runbook 07 needs. They are identifiers, not secrets.

```powershell
$E = $EnvName.ToUpper()
[ordered]@{
    "AZURE_TENANT_ID (all three environments)"     = $TenantId
    "AZURE_CLIENT_ID on $EnvName"                   = $apps["iac-applier-$EnvName"].AppId
    "AZURE_CLIENT_ID on okta-read- and entra-read-" = $apps["iac-reader-$EnvName"].AppId
    "PLANNER_CLIENT_ID_$E (repository)"             = $apps["iac-planner-$EnvName"].AppId
    "AZURE_TENANT_ID_$E (repository)"               = $TenantId
} | Format-Table -AutoSize
```

## 8. Next step

Go to **Runbook 04, Storage Roles**. Copy the values above into Runbook 07, Section 5, in the column for this environment.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `Authorization_RequestDenied` in Step 5 | Missing directory role, or Cloud Shell's token cannot grant app roles. Portal: Entra admin center > App registrations > the app > API permissions > Add a permission > Microsoft Graph > Application permissions > select > Add permissions > Grant admin consent. |
| `AADSTS700213` at a workflow sign-in | Subject mismatch. Copy the subject from the error and run the block below. |
| Secrets is not 0 | Remove it: `Remove-AzADSpCredential -ObjectId <SpId>`. |
| A variable is empty | Paste the Section 5 block, then Step 2. |

```powershell
$appName = "iac-applier-$EnvName"; $credName = "github-env-$EnvName"
$c = Get-AzADAppFederatedCredential -ApplicationObjectId $apps[$appName].ObjId |
    Where-Object Name -eq $credName
Update-AzADAppFederatedCredential -ApplicationObjectId $apps[$appName].ObjId `
    -FederatedCredentialId $c.Id -Subject '<subject from the error text>'
```

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- GitHub's two subject formats and the July 15, 2026 default for new, renamed and transferred repositories.
- The `pull_request` subject is sent only when the job names no environment.
- Parameters of the federated credential and app role assignment cmdlets.

From the lab repository:

- Which identity each workflow uses, and that `plan.yml` names no environment.
- The lab applier's seven permissions. This runbook grants six, swaps `All` for `OwnedBy` and defers two.

Checked against vendor documentation, second pass, December 8, 2026:

- Azure PowerShell returns the Microsoft Graph role list as `AppRole`. Step 4 now reads that property only.
- A signed-in user needs Privileged Role Administrator or higher to grant a Graph app role. Microsoft documents the grant from an Azure PowerShell session.
- `Application.ReadWrite.OwnedBy` is enough to create an app from a gallery template, in both the Graph API and the azuread provider documentation.
- Conditional Access policies need `Policy.ReadWrite.ConditionalAccess`, `Policy.Read.All` and `Application.Read.All`. The applier holds all three.
- `Get-AzADAppCredential` and `Get-AzADSpCredential` list both keys and passwords. Section 7 uses them to prove there are none.

## Sources

- Project: `claude/build-by-hand-enterprise-windows.md`, section 6; `claude/slide-by-slide-configuration-runbook.md`, sections 10.1 and 10.3.
- Lab repository: `.github/workflows/`, `docs/runbooks/github-pipeline.md`.
- GitHub Docs: OpenID Connect reference. https://docs.github.com/en/actions/reference/security/oidc
- Microsoft Learn: New-AzADAppFederatedCredential. https://learn.microsoft.com/powershell/module/az.resources/new-azadappfederatedcredential
- Microsoft Learn: Migrate GitHub Actions federated credentials to immutable subjects. https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-github-immutable-subjects
- Microsoft Learn: Grant an appRoleAssignment to a service principal. https://learn.microsoft.com/graph/api/serviceprincipal-post-approleassignments
- Microsoft Learn: applicationTemplate instantiate. https://learn.microsoft.com/en-us/graph/api/applicationtemplate-instantiate
- Microsoft Learn: Create conditionalAccessPolicy. https://learn.microsoft.com/graph/api/conditionalaccessroot-post-policies

Draft v4, December 8, 2026. Contains no secrets.
