# Runbook 12: Okta Inventory

The Okta org described as Terraform files, checked against the live org every night

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Azure Cloud Shell, PowerShell; then PowerShell on the Windows PC; then GitHub |
| Time needed | Half a day for a small org. Tidying generated code is most of it |
| Before | Runbook 11, Verify and Evidence |
| Next | Runbook 13, Entra Brownfield Import |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer · 📋 CHG Change Manager · 👤 APP Application Owner

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ☁️ CLD | ⚙️ DEV | 🛡️ SEC | 📋 CHG | 👤 APP |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Grant and remove temporary access to the key |  |  | ⬜ I | 🟦 R |  | 🟥 A |  |  |
| List Okta objects and build import blocks | 🟥 A | 🟨 C | 🟦 R |  |  |  |  |  |
| Generate the draft configuration | 🟥 A |  | 🟦 R |  |  |  |  |  |
| Tidy the draft into the repository | 🟥 A | 🟨 C | 🟦 R |  | 🟨 C |  |  |  |
| Add the record-imports workflow step | 🟥 A |  |  |  | 🟦 R | 🟨 C |  |  |
| Record imports and run the snapshot | 🟥 A |  | 🟦 R |  |  |  | ⬜ I |  |
| Keep personal data out of Git |  |  | 🟦 R |  | 🟨 C | 🟥 A |  |  |
| Prove the monitor; announce the app freeze | 🟥 A |  | 🟦 R |  |  |  | ⬜ I | ⬜ I |

## Environments

Each Okta org has its own inventory folder, state and snapshot run. Run this runbook for the nonprod org first, then the prod org.

| Item | nonprod | prod |
|---|---|---|
| Purpose | Rehearse the import and settle the tidy rules | The real specification the migration is built from |
| Folder and state | `okta-inventory/nonprod`, container `tfstate-okta-nonprod` | `okta-inventory/prod`, container `tfstate-okta-prod` |
| Size | Small | The full estate: about 1,100 apps by the client roadmap. Work one object type at a time and expect rate limits |
| Your access to the key | Granted for this runbook, removed in Step 6 | The same, activated through PIM (Privileged Identity Management) under a change record |
| A red snapshot | A prompt to tidy | The change-freeze alarm for the migration |

## 1. Concept

- **Inventory.** Every Okta configuration object written as a Terraform resource. It is the specification the Entra side is translated from.
- **Import.** Terraform records an existing object in state without changing it. An `import` block names the resource and the object's ID.
- **Generated configuration.** Terraform can write a first draft of each resource from the live object. The draft needs tidying before it is kept.
- **Never applied.** The inventory changes nothing in Okta. The reader could not write even if asked.
- **Nightly snapshot.** A plan of the inventory against Okta. No difference is green. Any difference means Okta changed outside the process, and the run goes red. This is the change-freeze monitor for the migration.
- **Personal data stays out of Git.** Users, memberships and per-user assignments go to the `okta-exports` container.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Groups, apps and their group assignments | Users and memberships, which go to Blob only |
| Password, session and authentication policies and their rules | Authenticators and the enrollment policy, a known gap in the lab |
| Network zones, custom authorization servers | Translating anything to Entra (Runbook 14) |
| Recording the imports in state; the nightly snapshot | |

## 3. Before you start

- [ ] Runbooks 01 to 11 are complete for this environment and its snapshot has run green on an empty inventory.
- [ ] Owner, or Role Based Access Control Administrator, on the resource group.
- [ ] The Okta client ID and key ID.

Steps 1 to 6 run in one Cloud Shell session. If it recycles, paste the Section 5 block and start again at Step 2.

## 4. Access decisions

Generating configuration needs a person to read Okta once, in bulk.

| | Broad (the lab, not used) | Narrow (this runbook) |
|---|---|---|
| Where the key is | A file in the engineer's home folder | Read from the vault into one Cloud Shell session, deleted at the end |
| Your access to the key | Standing | Key Vault Secrets User on the one secret, removed in Step 6 |
| Blast radius | The key sits on a workstation indefinitely | A read-only key is exposed to one short-lived session |
| Who records imports | An engineer, with write access to state | The reader, in the pipeline, with a guard that refuses any plan that is not import-only |
| Cost | None | About 15 minutes, and one workflow step |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | You: interactive Cloud Shell sign-in. Okta: private key JWT (JSON Web Token) as `iac-okta-reader`. |
| Identity | `iac-okta-reader` for every Okta call, whether you or the pipeline runs it. |
| Authorization (AuthZ) | Eight read scopes. Your vault role is time-boxed to this runbook. |

## 5. Parameters

```powershell
$EnvName      = 'nonprod'   # or 'prod'
$TenantId     = '<tenant ID for this environment>'
$SubId        = '<subscription ID>'
$Rg           = '<resource group>'
$Kv           = '<key vault name>'
$Secret       = 'okta-reader-key'
$OktaOrg      = '<org name>'
$OktaBase     = 'okta.com'   # 'oktapreview.com' for a preview org
$OktaUrl      = "https://$OktaOrg.$OktaBase"
$OktaClientId = '<iac-okta-reader client ID>'
$OktaKeyId    = '<key ID>'
$work         = Join-Path $HOME 'okta-gen'
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
New-Item -ItemType Directory $work -Force | Out-Null; Set-Location $work
```

## 6. Steps

### Step 1. Give yourself read access to the one secret

```powershell
$me = (Get-AzADUser -SignedIn).Id
$secretScope = "$((Get-AzKeyVault -VaultName $Kv -ResourceGroupName $Rg).ResourceId)/secrets/$Secret"
New-AzRoleAssignment -ObjectId $me -RoleDefinitionName 'Key Vault Secrets User' -Scope $secretScope | Out-Null
"Granted $(Get-Date -Format 'HH:mm'). Remove in Step 6."
```

Wait three minutes.

- [ ] Done.

### Step 2. Get a read token

```powershell
$rsa = [System.Security.Cryptography.RSA]::Create()
$rsa.ImportFromPem((Get-AzKeyVaultSecret -VaultName $Kv -Name $Secret -AsPlainText))
function ConvertTo-B64Url([byte[]]$Bytes) {
    [Convert]::ToBase64String($Bytes).TrimEnd('=').Replace('+', '-').Replace('/', '_')
}
$utf8 = [Text.Encoding]::UTF8; $now = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$head  = @{ alg = 'RS256'; typ = 'JWT'; kid = $OktaKeyId } | ConvertTo-Json -Compress
$claim = @{ iss = $OktaClientId; sub = $OktaClientId; aud = "$OktaUrl/oauth2/v1/token"
            iat = $now; exp = $now + 300; jti = [guid]::NewGuid().ToString() } | ConvertTo-Json -Compress
$unsigned = (ConvertTo-B64Url ($utf8.GetBytes($head))) + '.' + (ConvertTo-B64Url ($utf8.GetBytes($claim)))
$sig = $rsa.SignData($utf8.GetBytes($unsigned), [Security.Cryptography.HashAlgorithmName]::SHA256,
    [Security.Cryptography.RSASignaturePadding]::Pkcs1)
```

```powershell
$form = @{
    grant_type = 'client_credentials'
    scope = 'okta.apps.read okta.groups.read okta.policies.read ' +
        'okta.authorizationServers.read okta.networkZones.read'
    client_assertion_type = 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer'
    client_assertion = $unsigned + '.' + (ConvertTo-B64Url $sig)
}
$tok = Invoke-RestMethod -Method Post -Uri "$OktaUrl/oauth2/v1/token" -Body $form
$H = @{ Authorization = "Bearer $($tok.access_token)"; Accept = 'application/json' }
$rsa.Dispose(); "Token scopes: $($tok.scope)"
```

**Expected:** five scopes listed.

- [ ] Done.

### Step 3. Load two helpers

`Get-Okta` follows Okta's paging. `Add-Import` builds one import block and returns the resource name it used.

```powershell
function Get-Okta([string]$Path) {
    $uri = "$OktaUrl$Path"
    while ($uri) {
        $res = Invoke-WebRequest -Uri $uri -Headers $H
        $res.Content | ConvertFrom-Json | ForEach-Object { $_ }
        $next = @($res.Headers['Link']) -split ',' | Where-Object { $_ -match 'rel="next"' }
        $uri = if ($next) { ($next -replace '.*<(.+)>.*', '$1').Trim() } else { $null }
    }
}
$blocks = [System.Collections.Generic.List[string]]::new()
function Add-Import([string]$Type, [string]$Name, [string]$Id) {
    $slug = ($Name.ToLower() -replace '[^a-z0-9]+', '_').Trim('_')
    $blocks.Add("import {`n  to = ${Type}.${slug}`n  id = `"$Id`"`n}`n")
    $slug
}
```

- [ ] Done.

### Step 4. Build import blocks for groups and apps

```powershell
Get-Okta '/api/v1/groups?limit=200' | Where-Object type -eq 'OKTA_GROUP' |
    ForEach-Object { Add-Import 'okta_group' $_.profile.name $_.id | Out-Null }
```

```powershell
$appType = @{
    SAML_2_0 = 'okta_app_saml'; OPENID_CONNECT = 'okta_app_oauth'; AUTO_LOGIN = 'okta_app_auto_login'
    BROWSER_PLUGIN = 'okta_app_swa'; BOOKMARK = 'okta_app_bookmark'
    SECURE_PASSWORD_STORE = 'okta_app_secure_password_store'; BASIC_AUTH = 'okta_app_basic_auth'
}
$skipped = @()
Get-Okta '/api/v1/apps?limit=200' | Where-Object status -eq 'ACTIVE' | ForEach-Object {
    $own = $_.name -match '^(saasure|okta_|flow)'
    if ($own -or -not $appType[$_.signOnMode]) { $skipped += $_.label; return }
    $slug = Add-Import $appType[$_.signOnMode] $_.label $_.id
    $blocks.Add("import {`n  to = okta_app_group_assignments.${slug}`n  id = `"$($_.id)`"`n}`n")
}
"Skipped: $($skipped -join ', ')"
```

**Expected:** the skipped list holds Okta's own apps, such as the Admin Console and Dashboard. Any business app in it has a sign-on mode the map does not cover: add it by hand.

- [ ] Done.

### Step 5. Build import blocks for policies, zones and authorization servers

```powershell
$polType = @{
    PASSWORD     = 'okta_policy_password', 'okta_policy_rule_password'
    OKTA_SIGN_ON = 'okta_policy_signon', 'okta_policy_rule_signon'
    ACCESS_POLICY = 'okta_app_signon_policy', 'okta_app_signon_policy_rule'
}
foreach ($t in $polType.Keys) {
    Get-Okta "/api/v1/policies?type=$t" | Where-Object { -not $_.system } | ForEach-Object {
        $p = $_; Add-Import $polType[$t][0] $p.name $p.id | Out-Null
        Get-Okta "/api/v1/policies/$($p.id)/rules" | ForEach-Object {
            Add-Import $polType[$t][1] "$($p.name)_$($_.name)" "$($p.id)/$($_.id)" | Out-Null
        }
    }
}
```

```powershell
Get-Okta '/api/v1/zones' | Where-Object { -not $_.system } |
    ForEach-Object { Add-Import 'okta_network_zone' $_.name $_.id | Out-Null }
Get-Okta '/api/v1/authorizationServers' | Where-Object name -ne 'default' |
    ForEach-Object { Add-Import 'okta_auth_server' $_.name $_.id | Out-Null }
$blocks -join "`n" | Set-Content imports.tf
"$($blocks.Count) import blocks written"
Remove-Variable tok, H
```

Authorization server scopes, claims, policies and rules are added by hand. Their ID formats:

| Resource | Import ID |
|---|---|
| `okta_auth_server_scope`, `_claim`, `_policy` | `<server id>/<child id>` |
| `okta_auth_server_policy_rule` | `<server id>/<policy id>/<rule id>` |

- [ ] Done. Blocks: ____

### Step 6. Generate the draft configuration, then remove the key and your access

```powershell
@"
terraform {
  required_providers {
    okta = { source = "okta/okta", version = "= 7.0.0" }
  }
}
provider "okta" {
  org_name         = "$OktaOrg"
  base_url         = "$OktaBase"
  client_id        = "$OktaClientId"
  scopes = [
    "okta.apps.read", "okta.users.read", "okta.groups.read", "okta.policies.read",
    "okta.authorizationServers.read", "okta.idps.read", "okta.schemas.read", "okta.networkZones.read",
  ]
  max_api_capacity = 50
}
"@ | Set-Content main.tf
```

```powershell
$keyFile = Join-Path $work 'reader.pem'
Get-AzKeyVaultSecret -VaultName $Kv -Name $Secret -AsPlainText | Set-Content $keyFile -NoNewline
$env:OKTA_API_PRIVATE_KEY = $keyFile; $env:OKTA_API_PRIVATE_KEY_ID = $OktaKeyId
terraform init -input=false
terraform plan -input=false -generate-config-out=generated.tf
```

**Expected:** a plan that lists only imports, and a new file `generated.tf`. `max_api_capacity = 50` holds the run to half of Okta's rate limit.

```powershell
Remove-Item $keyFile; Remove-Item Env:OKTA_API_PRIVATE_KEY, Env:OKTA_API_PRIVATE_KEY_ID
Remove-AzRoleAssignment -ObjectId $me -RoleDefinitionName 'Key Vault Secrets User' -Scope $secretScope
Get-ChildItem $work -Filter *.tf | Select-Object Name, Length
```

Download `okta-gen/imports.tf` and `okta-gen/generated.tf` with Cloud Shell's **Manage files** > **Download**, then close the session.

> **Watch for:** if `plan` stops on one object, remove that import block, re-run, and add the object by hand later. Note it in the findings log.

- [ ] Done. Key file deleted, role removed.

### Step 7. Tidy the draft into the repository

On the Windows PC, on a new branch. Put `imports.tf` in `okta-inventory/<env>/`. Split `generated.tf` into one file per type, as the lab did: `groups.tf`, `app-<name>.tf`, `policies-password.tf`, `policies-session.tf`, `policies-app-signon.tf`, `network-zones.tf`, `auth-servers.tf`. Then delete `generated.tf`.

| Tidy rule | Why |
|---|---|
| Replace literal IDs with references, for example `okta_group.it.id` | The plan stays stable and the links between objects are readable |
| Delete every `= null` line | Noise from generation |
| Wrap policy rule constraints in `jsonencode()` | The provider compares them as text |
| On catalog apps, remove fields the provider sets itself | They show as drift every night |

HCL is HashiCorp Configuration Language, the language these files are written in.

- [ ] Done.

### Step 8. Add the step that records imports

In `.github/workflows/snapshot.yml`, add an input under `workflow_dispatch:`:

```yaml
  workflow_dispatch:
    inputs:
      record_imports:
        description: Record import blocks in state. Changes nothing in Okta
        type: boolean
        default: false
```

Add this step straight after "terraform init":

```yaml
      - name: Record imports
        if: github.event_name == 'workflow_dispatch' && inputs.record_imports
        working-directory: okta-inventory/${{ matrix.org_key }}
        run: |
          terraform plan -input=false -no-color -out="$RUNNER_TEMP/imports.tfplan"
          terraform show -json "$RUNNER_TEMP/imports.tfplan" |
            jq -e '[.resource_changes[]?.change.actions[]] | all(. == "no-op")' > /dev/null ||
            { echo "::error::plan is not import-only; nothing recorded"; exit 1; }
          terraform apply -input=false -no-color "$RUNNER_TEMP/imports.tfplan"
```

The step runs once per Okta org. The guard stops unless every action is a no-op, which is what an import whose code matches the live object looks like. Open a change issue, then a pull request with the `Change:` line, and merge it.

- [ ] Done. Pull request: ________

### Step 9. Record the imports, then run a plain snapshot

1. **Actions** > **snapshot** > **Run workflow** > tick **record_imports** > **Run workflow**.
2. If the guard stops the run, the summary shows which resources differ. Tidy them by pull request and repeat.
3. Run **snapshot** again with the box clear.

The run covers both orgs. An org whose folder has no new import blocks records nothing.

**Expected:** the second run is green with "No drift".

- [ ] Done. Run link: ________

### Step 10. Prove the monitor works

1. In the Okta Admin Console, change the description of one group.
2. Run **snapshot**. **Expected:** red, "Okta drift", with the plan in the summary.
3. Put the description back. Run **snapshot**. **Expected:** green.

- [ ] Done.

## 7. Verify

| Check | Pass when |
|---|---|
| Coverage | Every in-scope object type has a file in `okta-inventory/<env>/` |
| Snapshot | Green two nights running |
| Monitor | One deliberate change was caught |
| Export | `okta-exports/<date>/` holds the per-user JSON |
| Counts | `docs/inventory-counts.md` on the `inventory-counts` branch shows the org's counts |
| Git | No user data in the repository |

## 8. Next step

Go to **Runbook 13, Entra Brownfield Import**. From today, the Okta apps planned for a wave are frozen: a red snapshot is the alarm.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| Every Okta call fails from Cloud Shell or the runner, and works from the office | The app has a network zone restriction: Okta > the app > **General** > **Client IP Restriction**. The setting appears only when the org enables network restrictions for the token endpoint. Allow the caller's zone. |
| `ImportFromPem` fails | The stored key is incomplete. Runbook 05, Steps 3 and 4. |
| Two resources get the same name | Two objects share a label. Rename one resource in `imports.tf`. |
| The plan cannot read an object type | The reader needs another read scope. Grant it in Okta and add it to the register. |
| Okta returns 429 | Rate limit. Wait a minute and re-run the block. |
| The snapshot is red after Step 9 | The plan in the summary shows a field that differs. Tidy that field. |
| A system rule shows a network condition as drift | Known in the lab: the API returns no conditions for system rules. Remove the field from the code. |

## 10. What was checked

From the lab repository, read on December 8, 2026:

- Resource types and import ID formats, from the lab's 29 import blocks.
- The provider block, its eight scopes and `max_api_capacity`.
- The provider reads the key path from `OKTA_API_PRIVATE_KEY` and the key ID from `OKTA_API_PRIVATE_KEY_ID`.
- The tidy rules, the known gaps and the catalog-app drift, from `okta-inventory/README.md`.
- The snapshot plans with `-lock=false` and fails on any difference.

Checked against vendor documentation, second pass, December 8, 2026:

- The Okta sign-on modes in the map are the full set Okta defines for the resource types used: SAML 2.0, OpenID Connect, auto login, browser plug-in, bookmark, secure password store and basic authentication.
- In a plan's JSON, an import carries an `importing` object and the action `no-op` when nothing else changes. The guard in the workflow step reads exactly that.
- `terraform plan -generate-config-out` writes configuration for import blocks that have none.
- Okta restricts a service app by network zone per app, and only when the org enables that feature. Nothing blocks Cloud Shell or GitHub-hosted runners by default.
- Cloud Shell's download is **Manage files** > **Download**.

## Sources

- Lab repository: `okta-inventory/README.md`, `okta-inventory/imports.tf`, `okta-inventory/providers.tf`, `okta-inventory/verify-reader.sh`, `.github/workflows/snapshot.yml`, `docs/runbooks/okta.md`.
- Project: `claude/migration-step-runbooks.md`, runbook S1; `claude/slide-by-slide-configuration-runbook.md`, section 11.
- Okta Developer: Enable Terraform access for your Okta org. https://developer.okta.com/docs/guides/terraform-enable-org-access/main/
- HashiCorp: Generating configuration. https://developer.hashicorp.com/terraform/language/import/generating-configuration
- HashiCorp: JSON output format. https://developer.hashicorp.com/terraform/internals/json-format
- Okta Support: Network restrictions for OAuth token endpoint. https://support.okta.com/help/s/article/network-restrictions-for-oauth-token-endpoint
- Microsoft Learn: How to use the new user interface for Azure Cloud Shell. https://learn.microsoft.com/en-us/azure/cloud-shell/new-ui-shell-window

Draft v4, December 8, 2026. Contains no secrets.
