# Runbook 14: Wave End to End

One batch of applications moved from Okta to Entra: build, test, cut over, validate, and roll back if needed

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | PowerShell on the Windows PC; GitHub; Okta Admin Console; Azure Cloud Shell for the one-time setup |
| Time needed | One-time setup: 90 minutes. Each wave: one to two days of work across a two to three week calendar |
| Before | Runbook 13, Entra Brownfield Import |
| Next | The next wave. Repeat Part B |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer · 📋 CHG Change Manager · 👤 APP Application Owner

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ☁️ CLD | ⚙️ DEV | 🛡️ SEC | 📋 CHG | 👤 APP |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| One-time: build the cutover identity | 🟨 C |  | 🟦 R | 🟦 R | 🟨 C | 🟥 A |  |  |
| One-time: accept AR-05 and AR-06 | 🟦 R | 🟨 C |  |  |  | 🟥 A |  |  |
| Plan the wave and confirm the gates | 🟪 A/R |  | 🟨 C |  |  |  | 🟨 C | 🟨 C |
| Open the build and cutover change records |  | 🟦 R |  |  |  |  | 🟥 A | 🟨 C |
| Build the apps and report-only policy | 🟥 A | 🟦 R | 🟨 C |  |  |  |  | 🟨 C |
| Read the plan; merge; approve the apply | 🟥 A | 🟦 R |  |  | 🟨 C |  | ⬜ I |  |
| Test sign-in through Entra |  | 🟦 R | 🟨 C |  |  |  |  | 🟥 A |
| Cut over the Okta side |  | 🟨 C | 🟦 R |  |  | ⬜ I | 🟥 A | ⬜ I |
| Re-point the application |  | 🟨 C | 🟨 C |  |  |  |  | 🟪 A/R |
| Validate and sign off |  | 🟦 R |  |  |  | ⬜ I | ⬜ I | 🟥 A |
| Reconcile the Okta inventory | 🟥 A |  | 🟦 R |  | ⬜ I |  |  |  |
| Roll back an app if a trigger is met |  | 🟨 C | 🟦 R |  |  | ⬜ I | 🟥 A | 🟦 R |

## Environments

One pull request builds the wave in both tenants: nonprod applies first, prod after approval. Cutover runs separately in each Okta org.

| Item | nonprod | prod |
|---|---|---|
| Purpose | Rehearse the build, the tests, the cutover and a timed rollback drill | The real cutover, inside an approved change window |
| Users | Test accounts | Real users. Notify owners, users and the service desk 5 days ahead |
| Cutover identity | `iac-okta-cutover` in the nonprod org; `iac-cutover-nonprod`; environment `okta-cutover-nonprod` | The same in the prod org; `iac-cutover-prod`; `okta-cutover-prod` |
| Validation window | As short as the rehearsal needs | 30, 14 or 7 days by criticality tier |
| Risks AR-05 and AR-06 | Accepted for the nonprod applier first | Accepted separately for the prod applier |
| Rollback | Drilled and timed before any prod cutover | Used only on a trigger in Section 8 |

Do not cut over an app in prod until the same app has been cut over and rolled back once in nonprod.

## 1. Concept

- **Wave.** A small batch of apps built, tested and cut over together, so a problem affects a few apps and not all of them. Each wave is its own folder with its own state file.
- **Build is not cutover.** The Entra version of each app is created and tested while Okta still serves every user. Nothing changes for users until cutover.
- **Cutover has two halves.** Remove the app's group assignments in Okta, and re-point the app itself to Entra. The Okta app stays in place.
- **Okta is the fallback.** Rollback puts the assignments back. Nothing is deleted from Okta in the change that moves an app, and the Entra side is never deleted in a rollback.
- **Report-only first.** A new Conditional Access (CA) policy logs what it would do and blocks nothing. Turning it on is a separate change.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Part A, once: the cutover identity and the applier's two deferred permissions | Moving users' sign-in with Staged Rollout and the Okta redirect. Design only; see Step B9 |
| Part B, per wave: folder, apps, tests, cutover, validation, inventory update | Provisioning cutover to SailPoint, endpoint work, domain conversion |
| Rollback of one app | Decommissioning the Okta app, after the validation window |

## 3. Before you start

- [ ] This computer is set up: Runbook 15 (Mac) or Runbook 16 (Windows).
Gates for every wave:

- [ ] Runbooks 01 to 13 are complete. The snapshot and drift runs are green.
- [ ] Each app in the wave has an owner, a rollback owner and a rollback method.
- [ ] The wave's Okta apps are frozen. A red snapshot means someone changed one.
- [ ] A break-glass sign-in was tested in the last 7 days.
- [ ] An approved change issue covers the build. A second one will cover the cutover window.

## 4. Access decisions

| Decision | Broad (not used) | Narrow (this runbook) | Blast radius of broad | Cost of narrow |
|---|---|---|---|---|
| Who removes Okta assignments | An Okta administrator, by hand | `iac-okta-cutover`, through a gated workflow | Unlogged, unrepeatable changes by a broad admin role | Part A, once |
| Cutover app's reach | `okta.apps.manage` on every app | The same scope, with an admin role limited to this wave's apps | Any app's assignments can be removed | A role edit per wave |
| Cutover app's state | Always active | Deactivated between waves | A leaked key works at any time | Two clicks per cutover |
| Cutover key | GitHub environment secret, as in the lab | Key Vault, read by a dedicated identity | No expiry, no read log | Part A, Steps A2 to A4 |
| Each cutover run | Runs on trigger | Needs the `okta-cutover-<env>` reviewer and a change record | One person can cut over alone | A second person |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | Okta: private key JWT (JSON Web Token) as `iac-okta-cutover`. Azure: GitHub OIDC (OpenID Connect) as `iac-cutover-nonprod`. |
| Identity | The engineer needs repository write only. The applier changes Entra. The cutover app changes Okta assignments. |
| Authorization (AuthZ) | Cutover app: `okta.apps.manage`, Application Administrator on the wave's apps. `iac-cutover-nonprod`: Key Vault Secrets User on `okta-cutover-key`, no Graph permissions. |

| ID | Risk | Decision needed |
|---|---|---|
| AR-05 | The applier gains `AppRoleAssignment.ReadWrite.All`. It needs this to assign groups to apps. It could also grant itself any Graph permission | Accept in Step A5, with the date, or apps cannot be assigned |
| AR-06 | The applier gains `Policy.ReadWrite.ApplicationConfiguration`, for claims | Accept in Step A5 |
| AR-09 | Only if you skip Steps A2 to A4: the cutover key is a GitHub environment secret | Record in Runbook 11 |

## 5. Parameters

Windows PC, in the repository folder:

```powershell
$Wave = 'wave-01'; $From = 'wave-00'
$Tenants = @{
    nonprod = @{ TenantId = '<nonprod tenant ID>'; Prefix = 'NP';  BgGroup = '<nonprod bg-ca-exclusion ID>' }
    prod    = @{ TenantId = '<prod tenant ID>';    Prefix = 'PRD'; BgGroup = '<prod bg-ca-exclusion ID>' }
}
```

Cloud Shell, for Part A, once per environment:

```powershell
$TenantId = '<tenant ID for this environment>'; $SubId = '<subscription ID>'
$Rg = '<resource group>'; $Kv = '<key vault name>'; $EnvName = 'nonprod'   # or 'prod'
$SubPrefix = '<subject prefix from Runbook 03, Step 1>'
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
```

## 6. Part A: one-time setup before the first cutover

### Step A1. Create the Okta cutover app

1. Admin Console > **Applications** > **Create App Integration** > **API Services**. Name: `iac-okta-cutover`.
2. **Okta API Scopes**: grant `okta.apps.manage` only.
3. **Admin roles** > **Edit assignments** > **Application Administrator**. Beside **Applications**, select **Edit** and choose only the apps in this wave. **Save changes**.
4. **General**: clear the DPoP requirement, as in Runbook 01, Step 5. Record the client ID.

- [ ] Done.

### Step A2. Store its key and deactivate the app

Follow **Runbook 05, Steps 2 to 4 and 8** for the app `iac-okta-cutover`, with the secret name below. Then deactivate the app in Okta: **Applications** > the app > **Deactivate**.

```powershell
$Secret = 'okta-cutover-key'
```

- [ ] Done. Key ID recorded. App deactivated.

### Step A3. Create the identity that reads that key

```powershell
$n   = "iac-cutover-$EnvName"
$app = New-AzADApplication -DisplayName $n -SignInAudience AzureADMyOrg
$sp  = New-AzADServicePrincipal -ApplicationId $app.AppId
New-AzADAppFederatedCredential -ApplicationObjectId $app.Id -Name 'github-env-okta-cutover' `
    -Issuer 'https://token.actions.githubusercontent.com' -Audience 'api://AzureADTokenExchange' `
    -Subject "${SubPrefix}:environment:okta-cutover-$EnvName" | Select-Object Name, Subject
```

```powershell
$vault = Get-AzKeyVault -VaultName $Kv -ResourceGroupName $Rg
New-AzRoleAssignment -ObjectId $sp.Id -RoleDefinitionName 'Key Vault Secrets User' `
    -Scope "$($vault.ResourceId)/secrets/okta-cutover-key" | Select-Object DisplayName, Scope
"AZURE_CLIENT_ID for okta-cutover: $($app.AppId)"
```

- [ ] Done.

### Step A4. Create the GitHub environment and change the workflow

Environment `okta-cutover-<env>`, as in Runbook 07: a required reviewer, **Prevent self-review** on, `main` only. Environment variables:

| Variable | Value |
|---|---|
| `AZURE_CLIENT_ID` | From Step A3 |
| `AZURE_TENANT_ID` | This environment's tenant |
| `KEY_VAULT` | This environment's vault |
| `OKTA_ORG_URL` | This environment's Okta org |
| `OKTA_CUTOVER_CLIENT_ID` | From Step A1 |
| `OKTA_CUTOVER_KEY_ID` | From Step A2 |

In `.github/workflows/okta-cutover.yml`, add an input for the org, bind the environment and the cutover map to it, and read the org address from a variable:

```yaml
      org:
        description: Okta org
        type: choice
        options: [nonprod, prod]
```

```yaml
    environment: okta-cutover-${{ inputs.org }}
    env:
      OKTA_ORG_URL: ${{ vars.OKTA_ORG_URL }}
      MAP: .github/okta-cutover-apps.${{ inputs.org }}.json
```

Add `id-token: write` under `permissions:`, then replace the step "Okta private key to a temp file" with:

```yaml
      - uses: azure/login@a641126d1b8aa4d1fa005f4f92df94a3a4c4c906 # v3.1.0
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          allow-no-subscriptions: true
      - name: Okta private key to a temp file
        run: |
          umask 077
          az keyvault secret download --vault-name "${{ vars.KEY_VAULT }}" \
            --name okta-cutover-key --file "$RUNNER_TEMP/okta-cutover.pem"
          echo "OKTA_PRIVATE_KEY_FILE=$RUNNER_TEMP/okta-cutover.pem" >> "$GITHUB_ENV"
```

Merge by pull request with a `Change:` line.

- [ ] Done. Pull request: ________

### Step A5. Grant the applier its two deferred permissions

Record AR-05 and AR-06 as accepted in Runbook 11, with today's date, before running this.

```powershell
$graph = Get-AzADServicePrincipal -ApplicationId '00000003-0000-0000-c000-000000000000'
$roles = $graph.AppRole
$sp    = Get-AzADServicePrincipal -DisplayName "iac-applier-$EnvName"
foreach ($p in 'AppRoleAssignment.ReadWrite.All', 'Policy.ReadWrite.ApplicationConfiguration') {
    $role = $roles | Where-Object Value -eq $p
    New-AzADServicePrincipalAppRoleAssignment -ServicePrincipalId $sp.Id `
        -ResourceId $graph.Id -AppRoleId $role.Id | Out-Null
    "granted $p"
}
```

The applier now holds eight Graph permissions. Update the expected count in Runbook 11, Step 1.

- [ ] Done. Date accepted: ________

## 7. Part B: run the wave

### Step B1. Create the wave folder

```powershell
git switch main; git pull; git switch -c $Wave
Copy-Item "entra/waves/$From" "entra/waves/$Wave" -Recurse
$b = "entra/waves/$Wave/backend.tf"
(Get-Content $b -Raw).Replace("waves/$From/", "waves/$Wave/") | Set-Content $b -NoNewline
```

```powershell
New-Item -ItemType Directory "entra/waves/$Wave/tenants" -Force | Out-Null
foreach ($k in $Tenants.Keys) {
    @"
tenant_key               = "$k"
tenant_id                = "$($Tenants[$k].TenantId)"
name_prefix              = "$($Tenants[$k].Prefix)"
ca_prefix                = "$($Tenants[$k].Prefix)"
bg_ca_exclusion_group_id = "$($Tenants[$k].BgGroup)"
"@ | Set-Content "entra/waves/$Wave/tenants/$k.tfvars"
}
```

Keep `data.tf`, `variables.tf`, `providers.tf`, `versions.tf`. Delete the copied app files and write this wave's. In `data.tf`, delete `owner_user_id` and the break-glass ID, and declare the `bg_ca_exclusion_group_id` variable as in Runbook 08, Step 8. Any value that differs between tenants, such as an app address, becomes a variable set in each tenant file.

- [ ] Done.

### Step B2. Seed the wave's state

Run **Runbook 09** once per environment with this key, and return here:

```powershell
$Keys = @('entra/waves/wave-01/terraform.tfstate')
```

- [ ] Done.

### Step B3. Write each app from its Okta inventory file

Read `okta-inventory/app-<name>.tf` for the sign-in addresses, audience, name ID format, attribute statements and assigned groups. The lab's `entra/waves/wave-01/app-it-tools.tf` is the pattern for a SAML (Security Assertion Markup Language) app:

| Resource | Purpose |
|---|---|
| `azuread_application_from_template` | Creates the app from Entra's non-gallery template |
| `azuread_service_principal` with `preferred_single_sign_on_mode = "saml"` | Switches it to SAML. This must come before the identifier |
| `azuread_application_identifier_uri` | The audience. Unique in the tenant, so it may differ from Okta's |
| `azuread_application_redirect_uris` | The app's assertion consumer address |
| `azuread_service_principal_token_signing_certificate` and one `msgraph_update_resource` | The signing certificate, made active |
| `azuread_app_role_assignment` | Assigns a platform group. Never an individual user |
| `msgraph_update_resource` on `claimsPolicy` | The claims, matched to Okta's attribute statements |

For an OIDC (OpenID Connect) app: an app registration, a service principal, redirect addresses and a group assignment. Hand client credentials to the app owner through the client's secret process, never through the repository.

- [ ] Done.

### Step B4. Add the wave's CA policy, report-only

Translate the Okta authentication policy rules that cover these apps. HCL is HashiCorp Configuration Language, the language these files are written in.

```hcl
resource "azuread_conditional_access_policy" "wave_mfa" {
  display_name = "${var.ca_prefix}-CA11 - Wave-01 apps - Require MFA - Finance - Any location"
  state        = "enabledForReportingButNotEnforced"

  conditions {
    client_app_types = ["all"]
    applications {
      included_applications = [azuread_service_principal.it_tools.client_id]
    }
    users {
      included_groups = [data.azuread_group.staff["finance"].object_id]
      excluded_groups = [var.bg_ca_exclusion_group_id]
    }
  }

  grant_controls {
    operator          = "OR"
    built_in_controls = ["mfa"]
  }
}
```

MFA is multi-factor authentication. Two policy rules check this file on every plan: the break-glass group is excluded, and a new policy starts report-only.

- [ ] Done.

### Step B5. Open the pull request and read the plan

```powershell
git add -A
git commit -m "${Wave}: build apps and report-only CA policy"
git push -u origin $Wave
```

Open the pull request with `Change: github:<issue number>`.

**Expected:** four green checks. In `plan (nonprod)` and `plan (prod)`, the wave shows the same additions. Every create is one you meant; nothing is changed or destroyed in another root.

- [ ] Done. Plan: ____ to add.

### Step B6. Merge and apply

Merge. **Actions** > **apply**. The `nonprod` job applies. Leave the run waiting at `prod`, run Step B7 in nonprod, then have the reviewer approve `prod` and run Step B7 again in prod.

**Expected:** in each tenant the wave ends "applied, clean", or "applied, clean after a 2nd apply". A new SAML app needs the second apply because Entra adds a scope the code does not declare.

- [ ] Done. Run link: ________

### Step B7. Test through Entra

Okta still serves every user. These tests use Entra directly.

| Test | How | Pass when |
|---|---|---|
| Assigned user | Private window > `https://myapps.microsoft.com` > sign in > open the tile | The app opens |
| Claims | Compare what the app received with the Okta attribute statements | Same names and values, apart from agreed changes such as group names |
| Unassigned user | Sign in as a user outside the assigned groups | Error `AADSTS50105` |
| CA policy | Entra admin center > **Sign-in logs** > the test sign-in > **Report-only** tab | The policy shows the expected report-only result |

Save dated screenshots to `docs/evidence/`, with personal details cropped.

- [ ] Done. Evidence saved.

### Step B8. Prepare the cutover

1. Run **snapshot** by hand. Note the run ID in the cutover change issue. Its export is the rollback source.
2. By pull request, add each app to `.github/okta-cutover-apps.<env>.json`, one file per Okta org, with its Okta app ID and group IDs in assignment priority order, taken from `okta-inventory/imports.tf`:

```json
{
  "<app label>": {
    "app_id": "<okta app id>",
    "groups": [{ "name": "<group name>", "id": "<okta group id>" }]
  }
}
```

3. In the same pull request, add the app label to the `options:` list of the `app` input in `.github/workflows/okta-cutover.yml`.
4. In that Okta org, set the cutover app's Application Administrator role to this wave's apps.

- [ ] Done. Snapshot run ID: ________

### Step B9. Move the users' sign-in (Design)

In the client design, each user's sign-in moves to Entra before the apps cut over: first a Staged Rollout group in Entra, then a routing attribute in Okta, in that order. This is designed and not built in the repository, and it needs a domain federated to Okta, which a cloud-only nonprod tenant does not have.

- [ ] nonprod without a federated domain: skipped. prod: follow `claude/redirection-migration.md` and migration step runbooks S4 and S6.

### Step B10. Cut over

Inside the cutover change window. Run it in nonprod first, follow it with the rollback in Section 8 as a timed drill, then cut over again. Only then schedule prod.

1. Okta > **Applications** > **Applications** > **Inactive** > `iac-okta-cutover` > **Activate**. Note the time. Open **Admin roles** and confirm Application Administrator lists this wave's apps.
2. **Actions** > **okta-cutover** > **Run workflow**. Org: this environment. App: the app. Action: `list`. The reviewer approves. Keep the output.
3. Run it again. Action: `remove`. Change: `github:<cutover issue number>`. The reviewer approves.
4. The app owner re-points the app to Entra: new metadata, certificate or sign-on address. Keep Okta's metadata address in the change issue.
5. A wave user signs in through Entra.
6. Okta > `iac-okta-cutover` > **Deactivate**.

**Expected:** the run summary shows the assigned groups before, and none after.

- [ ] Done. Time activated: ____ Time deactivated: ____

### Step B11. Validate and reconcile

1. The validation window starts now: 30, 14 or 7 days by the app's criticality tier.
2. The next snapshot is red by design: Okta no longer matches the inventory. Confirm the plan shows only the removed assignments.
3. By pull request, remove those groups from `okta_app_group_assignments` in `okta-inventory/app-<name>.tf`. The next snapshot is green.
4. Watch Entra sign-in failures for the app, and service desk tickets tagged with the wave.
5. At the end of the window the app owner signs off. Close both change issues with `change:closed`.

- [ ] Done. Window ends: ________

## 8. Roll back one app

| Trigger | Action |
|---|---|
| An assigned user cannot sign in through Entra | Roll back |
| A claim is missing or wrong | Roll back, fix by pull request, re-enter through the gates |
| An unassigned user gets in | Roll back at once and treat it as a security incident |

1. Okta > `iac-okta-cutover` > **Activate**.
2. **Actions** > **okta-cutover** > Action: `restore`. Change: the change reference. It puts the groups back in their original priority order.
3. The app owner points the app back to Okta's saved metadata.
4. A wave user signs in through Okta. Record the elapsed time. Target: under 15 minutes.
5. Deactivate `iac-okta-cutover`. Revert the inventory pull request if it merged.

The Entra side stays in its wave for the next attempt.

## 9. Next step

- **Next wave:** repeat Part B with the next folder name. An app lives in exactly one wave.
- **After each validation window:** retire the Okta app under its own change, then remove it from `okta-inventory/` and the cutover map by pull request.
- **Turn a CA policy on:** after at least five business days of report-only results, one pull request that changes only `state = "enabled"` on that one policy.

## 10. Troubleshooting

| Symptom | Fix |
|---|---|
| `HostNameNotOnVerifiedDomain` on the apply | The identifier was added before SAML mode. Keep the order in Step B3. |
| "Permission being assigned was not found" | The app's "User" role is missing from the code. Declare it. |
| `Authorization_RequestDenied` on a group assignment or claims policy | Step A5 was not run. |
| Cutover: "token request failed ... is iac-okta-cutover active?" | Activate the app in Okta. |
| Cutover: "app ... is not in okta-cutover-apps.json" | Step B8 did not merge. |
| The wave plan is "skipped" on a pull request | The platform root has pending creates the wave reads. Merge the platform change first. |

## 11. What was checked

From the lab repository, read on December 8, 2026:

- The cutover workflow's inputs, its three actions, its change gate, and the format of the cutover map.
- The SAML app pattern and the CA policy, from `entra/waves/wave-01/`.
- The post-apply results, including the second apply for new SAML apps.
- The sign-in tests, rollback steps and validation windows.
- The wave apps use the msgraph provider, version 0.5.0 in the lab, for the signing key and claims.

Checked against vendor documentation, second pass, December 8, 2026:

- Okta's Application Administrator role can be limited to named app instances, from the role's **Applications** > **Edit** control.
- `Application.ReadWrite.OwnedBy` is enough for `azuread_application_from_template`. AR-02 stays unused.
- Assigning groups to apps and writing claims policies need the two deferred permissions granted in Part A.

## Sources

- Lab repository: `entra/waves/README.md`, `entra/waves/wave-01/`, `.github/workflows/okta-cutover.yml`, `.github/scripts/okta-cutover.sh`, `.github/okta-cutover-apps.json`, `docs/runbooks/entra.md`, `docs/runbooks/okta.md`.
- Project: `claude/migration-step-runbooks.md`, runbooks S5 and S7; `claude/repo-readme-client-edition.md`, sections 7 and 8; `claude/slide-by-slide-configuration-runbook.md`, sections 19 and 20.
- Okta Help: Use standard roles. https://help.okta.com/en-us/Content/Topics/security/custom-admin-role/use-standard-roles.htm
- Microsoft Learn: applicationTemplate instantiate. https://learn.microsoft.com/en-us/graph/api/applicationtemplate-instantiate

Draft v4, December 8, 2026. Contains no secrets.
