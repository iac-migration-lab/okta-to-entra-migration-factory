# Runbook 05: Okta Key Custody

A Key Vault for the Okta reader's private key, a live test of the reader, and access to that one secret only

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Azure Cloud Shell, PowerShell; Okta Admin Console |
| Time needed | 40 minutes |
| Before | Runbook 04, Storage Roles |
| Next | Runbook 06, Break-Glass Access |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ☁️ CLD | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Create the Key Vault | 🟥 A |  |  | 🟦 R |  | 🟨 C |
| Generate the key in Okta | 🟥 A |  | 🟦 R |  |  | ⬜ I |
| Store the key in the vault |  |  | 🟦 R | 🟨 C |  | 🟥 A |
| Test the reader: reads, write refused | 🟥 A |  | 🟦 R |  |  | ⬜ I |
| Grant the reader identity access to the one secret | 🟥 A | ⬜ I |  | 🟦 R |  |  |
| Remove temporary access and clean up |  |  | ⬜ I | 🟦 R |  | 🟥 A |
| Schedule key rotation |  |  | 🟦 R |  | ⬜ I | 🟥 A |

## Environments

Run this runbook once per environment: nonprod first, then prod, each in its own Cloud Shell session signed in to that tenant. Each Okta org has its own key, held in its own vault.

| Item | nonprod | prod |
|---|---|---|
| Vault | In the nonprod subscription | In the prod subscription |
| Soft-delete retention | 7 days | 90 days |
| Okta org | nonprod | prod |
| Fallback to a GitHub secret (AR-08) | Acceptable for a short rehearsal | Not acceptable |
| Your vault role | Granted for this runbook, removed in Step 8 | The same, activated through PIM (Privileged Identity Management) |

## 1. Concept

- **The one long-lived secret.** Okta does not accept GitHub's short-lived token, so the reader signs in with a private key. Everything else in the pipeline has no stored secret.
- **Vault custody.** The key gets an expiry date, every read is logged, and one identity can read it.
- **Generate and store in one sitting.** The key goes from the Okta console to the vault through one paste. It is never saved to a file.
- **Private key JWT (JSON Web Token).** The reader signs a short token with the key; Okta checks the signature against the public half and returns an access token limited to the app's scopes.

## 2. Scope

| In scope | Out of scope |
|---|---|
| One Key Vault using Azure RBAC (role-based access control) | The workflow step that reads the key (Runbook 08) |
| A new key on `iac-okta-reader`, stored with a 90-day expiry | The cutover key (Runbook 14) |
| A token test and a refused write | Private networking for the vault |
| One role for the reader identity, on that one secret | |

## 3. Before you start

- [ ] Runbooks 01 to 04 are complete.
- [ ] Owner, or Role Based Access Control Administrator, on the resource group.
- [ ] Okta admin access to edit `iac-okta-reader`.
- [ ] A vault name: 3 to 24 characters, letters, digits and dashes, unique across Azure.

## 4. Access decisions

| | Broad: GitHub environment secret | Narrow: Key Vault (this runbook) |
|---|---|---|
| What the lab workflows expect | Yes. Secret `OKTA_PRIVATE_KEY` in `okta-read` | No. One workflow step changes in Runbook 08 |
| Expiry | None | 90 days |
| Who can read it | Any job in the `okta-read-<env>` environment | The reader identity, this secret only |
| Audit | Environment use | Every read |
| Cost | 5 minutes | 40 minutes and one workflow step |

The key opens read-only access to one Okta org, so the damage either way is disclosure, not change.

| Layer | Decision |
|---|---|
| Authentication (AuthN) | You: interactive, multi-factor. Workflow: GitHub OIDC (OpenID Connect) as `iac-reader-nonprod`. Okta: private key JWT. |
| Identity | `iac-reader-nonprod` reads the secret. `iac-okta-reader` owns the key. |
| Authorization (AuthZ) | Reader: Key Vault Secrets User on `okta-reader-key`. You: Key Vault Secrets Officer on the vault, removed in Step 8. |

| ID | Accepted risk | Revisit when |
|---|---|---|
| AR-03 | The Okta key is a long-lived secret | Okta supports federation, or any sign of a leak |
| AR-04 | The vault has a public endpoint | Before the first prod apply |
| AR-08 | Only if you use the fallback in Section 9 | Record the date in Runbook 11 |

## 5. Parameters

| Parameter | Your value | Rule |
|---|---|---|
| `$Kv` | | Suggested: `kv-<short-name>-iac-np` or `-prd` |
| `$OktaUrl` | | For example `https://example.okta.com` |
| `$OktaClientId` | | From Runbook 01 |
| `$OktaKeyId` | | Recorded in Step 3 |
| Rotation due | | Today plus 80 days |

```powershell
$TenantId     = '<tenant ID for this environment>'
$SubId        = '<subscription ID>'
$Rg           = '<resource group>'
$Region       = 'westus3'
$Kv           = 'kv-<short-name>-iac-<np or prd>'
$EnvName      = 'nonprod'   # or 'prod'
$Secret       = 'okta-reader-key'
$Retention    = 7   # 90 for prod
$OktaUrl      = 'https://<org>.okta.com'
$OktaClientId = '<client ID from Runbook 01>'
Set-AzContext -Tenant $TenantId -Subscription $SubId | Out-Null
```

## 6. Steps

### Step 1. Create the vault

```powershell
Register-AzResourceProvider -ProviderNamespace Microsoft.KeyVault | Out-Null
$tags = @{ owner = 'iam-platform'; purpose = 'iac-pipeline-secrets'; env = $EnvName }
New-AzKeyVault -Name $Kv -ResourceGroupName $Rg -Location $Region `
    -EnablePurgeProtection -SoftDeleteRetentionInDays $Retention -Tag $tags | Out-Null
$vault = Get-AzKeyVault -VaultName $Kv -ResourceGroupName $Rg
$vault | Select-Object VaultName, EnableRbacAuthorization, EnablePurgeProtection
```

**Expected:** both True.

> **Watch for:** `MissingSubscriptionRegistration` means the provider is still registering. Wait a minute and re-run.

> **Watch for:** purge protection cannot be turned off, and a deleted vault holds its name for the retention period.

- [ ] Done.

### Step 2. Give yourself write access for this runbook

```powershell
$me = (Get-AzADUser -SignedIn).Id
New-AzRoleAssignment -ObjectId $me -RoleDefinitionName 'Key Vault Secrets Officer' `
    -Scope $vault.ResourceId | Out-Null
"Granted $(Get-Date -Format 'HH:mm'). Remove in Step 8."
```

Wait three minutes before Step 4.

- [ ] Done.

### Step 3. Generate the key in Okta

1. Admin Console > **Applications** > **Applications** > `iac-okta-reader` > **General**.
2. **Client Credentials** > **Edit**. Client authentication: **Public key / Private key**.
3. **Add key** > **Generate new key**.
4. Under **Private key**, select **PEM**, then **Copy to clipboard**. Okta shows it once.
5. **Done**, then **Save**.
6. Copy the key ID (KID) shown beside the new key.

```powershell
$OktaKeyId = '<key ID>'
```

- [ ] Done. Key ID recorded.

### Step 4. Store the key

Stop this session saving what you paste:

```powershell
Set-PSReadLineOption -HistorySaveStyle SaveNothing
```

Paste the block, replace the middle line with the whole key including its BEGIN and END lines, press Enter:

```powershell
$pem = @'
<paste the private key here>
'@
```

```powershell
$value = ConvertTo-SecureString $pem.Trim() -AsPlainText -Force
Set-AzKeyVaultSecret -VaultName $Kv -Name $Secret -SecretValue $value `
    -ContentType 'application/x-pem-file' -Expires (Get-Date).AddDays(90).ToUniversalTime() `
    -Tag @{ owner = 'iam-platform'; oktaApp = 'iac-okta-reader'; kid = $OktaKeyId } |
    Select-Object Name, Expires
Remove-Variable pem, value; Clear-Host
```

**Expected:** `okta-reader-key` with an expiry 90 days out.

- [ ] Done.

### Step 5. Build a signed token request from the stored key

This reads the key back from the vault, so it also proves the stored copy is intact.

```powershell
$rsa = [System.Security.Cryptography.RSA]::Create()
$rsa.ImportFromPem((Get-AzKeyVaultSecret -VaultName $Kv -Name $Secret -AsPlainText))
function ConvertTo-B64Url([byte[]]$Bytes) {
    [Convert]::ToBase64String($Bytes).TrimEnd('=').Replace('+', '-').Replace('/', '_')
}
```

```powershell
$utf8  = [Text.Encoding]::UTF8
$now   = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$head  = @{ alg = 'RS256'; typ = 'JWT'; kid = $OktaKeyId } | ConvertTo-Json -Compress
$claim = @{ iss = $OktaClientId; sub = $OktaClientId; aud = "$OktaUrl/oauth2/v1/token"
            iat = $now; exp = $now + 300; jti = [guid]::NewGuid().ToString() } | ConvertTo-Json -Compress
$unsigned = (ConvertTo-B64Url ($utf8.GetBytes($head))) + '.' + (ConvertTo-B64Url ($utf8.GetBytes($claim)))
$sig = $rsa.SignData($utf8.GetBytes($unsigned), [Security.Cryptography.HashAlgorithmName]::SHA256,
    [Security.Cryptography.RSASignaturePadding]::Pkcs1)
$jwt = $unsigned + '.' + (ConvertTo-B64Url $sig)
$rsa.Dispose()
```

**Expected:** no errors. An error on `ImportFromPem` means the stored text is not a complete key: repeat Steps 3 and 4.

- [ ] Done.

### Step 6. Test the reader: it reads, and a write is refused

```powershell
$form = @{
    grant_type = 'client_credentials'; scope = 'okta.apps.read okta.groups.read'
    client_assertion_type = 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer'
    client_assertion = $jwt
}
$tok = Invoke-RestMethod -Method Post -Uri "$OktaUrl/oauth2/v1/token" -Body $form
$H = @{ Authorization = "Bearer $($tok.access_token)"; Accept = 'application/json' }
"Token scopes: $($tok.scope)"
```

```powershell
foreach ($t in 'groups', 'apps') {
    $list = Invoke-RestMethod -Uri "$OktaUrl/api/v1/$($t)?limit=200" -Headers $H
    "{0,-8} {1}" -f $t, @($list).Count
}
```

```powershell
try {
    Invoke-RestMethod -Method Post -Uri "$OktaUrl/api/v1/groups" -Headers $H `
        -ContentType 'application/json' -Body '{"profile":{"name":"iac-reader-write-test"}}' | Out-Null
    Write-Warning 'WRITE SUCCEEDED. Delete group iac-reader-write-test and fix Runbook 01.'
} catch { "Write refused: HTTP $([int]$_.Exception.Response.StatusCode). Expect 403." }
Remove-Variable tok, H, jwt
```

**Expected:** a scope list, a count for groups and apps, and "Write refused: HTTP 403".

- [ ] Done.

### Step 7. Let the reader identity read this one secret

```powershell
$sp = Get-AzADServicePrincipal -DisplayName "iac-reader-$EnvName"
New-AzRoleAssignment -ObjectId $sp.Id -RoleDefinitionName 'Key Vault Secrets User' `
    -Scope "$($vault.ResourceId)/secrets/$Secret" | Select-Object DisplayName, Scope
```

**Expected:** one row. The scope ends in `/secrets/okta-reader-key`.

- [ ] Done.

### Step 8. Remove your own access and clean up

```powershell
Remove-AzRoleAssignment -ObjectId $me -RoleDefinitionName 'Key Vault Secrets Officer' `
    -Scope $vault.ResourceId
```

- [ ] Your role is removed.
- [ ] The clipboard is cleared by copying something else.
- [ ] The Cloud Shell session is closed.
- [ ] Any older key on `iac-okta-reader` is set to Inactive, then deleted.
- [ ] The rotation date is in your calendar.

## 7. Verify

| Check | Pass when |
|---|---|
| Vault | Azure RBAC on, purge protection on |
| Secret | `okta-reader-key`, expiry set |
| Reader test | Token issued, counts returned, write refused with 403 |
| Roles | The reader holds Secrets User on the secret. You hold nothing on the vault |

## 8. Next step

Go to **Runbook 06, Break-Glass Access**. Carry `$Kv`, the client ID and the key ID to Runbook 07.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| 403 on `Set-AzKeyVaultSecret` | The Step 2 role is not effective yet. Wait and retry. |
| `invalid_client` at the token request | The key ID or client ID does not match the key. Compare with the Okta app. |
| `invalid_dpop_proof` | Clear the DPoP requirement. Runbook 01, Step 5. |
| EnableRbacAuthorization is False | `Update-AzKeyVault -VaultName $Kv -ResourceGroupName $Rg -DisableRbacAuthorization $false`. |

**Fallback: GitHub environment secret, nonprod only.** No vault. Record AR-08 in Runbook 11. Repository > **Settings** > **Environments** > **okta-read-<env>** > **Environment secrets** > **Add Secret**. Name `OKTA_PRIVATE_KEY`; value: the whole key.

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- `New-AzKeyVault` and `Set-AzKeyVaultSecret` parameters. New vaults default to Azure RBAC.
- Azure RBAC for Key Vault can be assigned on one secret.
- Okta's click path for generating a key and copying it as PEM.

From the lab repository:

- The token request in Steps 5 and 6 is a PowerShell port of `okta-inventory/verify-reader.sh`: same claims, same endpoint, same write test.

Checked against vendor documentation, second pass, December 8, 2026:

- Okta shows the **Key ID (KID)** in the app's **Public keys** list after the key is saved.
- `Update-AzKeyVault` now takes `-DisableRbacAuthorization $false` to turn Azure RBAC on. The troubleshooting row was corrected.

## Sources

- Project: `claude/build-by-hand-enterprise-windows.md`, sections 5.3 and 7.4.
- Lab repository: `okta-inventory/verify-reader.sh`, `.github/workflows/snapshot.yml`, `docs/runbooks/okta.md`.
- Microsoft Learn: New-AzKeyVault. https://learn.microsoft.com/powershell/module/az.keyvault/New-azKeyVault
- Microsoft Learn: Azure RBAC for Key Vault. https://learn.microsoft.com/azure/key-vault/general/rbac-guide
- Okta Developer: Enable Terraform access for your Okta org. https://developer.okta.com/docs/guides/terraform-enable-org-access/main/
- Microsoft Learn: Update-AzKeyVault. https://learn.microsoft.com/powershell/module/az.keyvault/update-azkeyvault
- Okta Help: Manage secrets and keys for OIDC app client authentication. https://help.okta.com/en-us/Content/Topics/Apps/oauth-client-cred-mgmt.htm

Draft v4, December 8, 2026. Contains no secrets.
