# Runbook 08: Repository Wiring

Make one repository serve nonprod and prod: two tenant keys, values read from GitHub variables, nothing environment-specific in files

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once; the pull request can carry nonprod alone and add prod later |
| Run from | PowerShell on the Windows PC, in the repository folder |
| Time needed | 90 minutes |
| Before | Runbook 07, GitHub Settings |
| Next | Runbook 09, Seed the State |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ☁️ CLD Cloud Platform Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer · 📋 CHG Change Manager

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ☁️ CLD | ⚙️ DEV | 🛡️ SEC | 📋 CHG |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Audit the hard-coded values | 🟥 A | 🟨 C |  |  | 🟦 R |  |  |
| Take environment values out of the backends; add tenant files | 🟥 A | 🟨 C |  | 🟨 C | 🟦 R |  |  |
| Make plan, apply and drift run per environment | 🟥 A |  |  |  | 🟦 R |  |  |
| Make the snapshot read variables and the vault | 🟥 A |  | 🟨 C |  | 🟦 R | 🟨 C |  |
| Give each Okta org its own inventory folder | 🟥 A |  | 🟨 C |  | 🟦 R |  |  |
| Make the break-glass group ID per tenant |  | 🟨 C |  |  | 🟦 R | 🟥 A |  |
| Open the pull request | 🟥 A |  |  |  | 🟦 R |  | ⬜ I |

## Environments

| Item | nonprod | prod |
|---|---|---|
| Tenant key | `nonprod` | `prod` |
| State containers | `tfstate-nonprod`, `tfstate-okta-nonprod` | `tfstate-prod`, `tfstate-okta-prod` |
| Okta inventory folder | `okta-inventory/nonprod` | `okta-inventory/prod` |
| Apply order | First, as the rehearsal | Second, after its reviewer approves |
| Name prefix | For example `NP` | For example `PRD` |

To start with nonprod alone, leave the prod entry out of each matrix in Steps 4 to 6 and add it in a later pull request, once Runbooks 01 to 07 are done for prod.

## 1. Concept

- **Tenant key.** A short name for one environment, `nonprod` or `prod`. It selects a variable file, a state container and a set of GitHub variables.
- **Root.** A folder Terraform runs in, with its own state file. A root takes part in an environment only if it has `tenants/<tenant key>.tfvars`.
- **One code base, two tenants.** The same files are planned and applied once per tenant key. Only the per-environment values differ.
- **Promotion.** A merge applies to nonprod first. Prod waits for its reviewer, then applies the same code.
- **Start with one root.** Only `entra/platform` is switched on here. `entra/legacy` comes on in Runbook 13 and each wave in Runbook 14.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Backends, tenant files, the Okta provider blocks | Okta inventory content (Runbook 12) |
| Four workflows and `tf-roots.sh`, made two-environment | The cutover workflow's key handling (Runbook 14) |
| The break-glass group ID, per tenant | Merging. The pull request merges in Runbook 10 |

## 3. Before you start

- [ ] Runbooks 01 to 07 are complete for every environment this pull request includes.
- [ ] Git works on the Windows PC and the working tree is clean: `git status`.
- [ ] Each tenant's break-glass group object ID, from Runbook 06.

## 4. Access decisions

This runbook edits files only. It grants nothing. The edits keep each environment's identity out of reach of the other.

| Edit | Lab | After this runbook | Why |
|---|---|---|---|
| Identity per job | One applier and one planner for both copies | Each job reads its own environment's client ID and tenant ID | A nonprod job cannot obtain a prod token |
| Storage account | Hard-coded in every `backend.tf` | Passed in from a variable | Each environment has its own account |
| Drift job | No environment; trusts any workflow on `main` | `entra-read-<env>` | The reader's credential trusts one named environment |
| Okta key | GitHub secret | Read from that environment's Key Vault | Expiry, audit and one reader |
| Owner account excluded from Conditional Access (CA) policies | Yes | Removed in Runbooks 13 and 14 | Only break-glass accounts bypass policy |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | Your Git sign-in to the client's GitHub. |
| Identity | You, as the author. |
| Authorization (AuthZ) | Write access to the repository. The ruleset keeps the change off `main` until a pull request merges. |

## 5. Parameters

```powershell
$Tenants = @{
    nonprod = @{ TenantId = '<nonprod tenant ID>'; Prefix = 'NP';  BgGroup = '<nonprod bg-ca-exclusion ID>'
                 OktaOrg = '<nonprod org name>'; OktaBase = 'oktapreview.com'; OktaClient = '<nonprod reader client ID>' }
    prod    = @{ TenantId = '<prod tenant ID>';    Prefix = 'PRD'; BgGroup = '<prod bg-ca-exclusion ID>'
                 OktaOrg = '<prod org name>';    OktaBase = 'okta.com';        OktaClient = '<prod reader client ID>' }
}
```

`Prefix` starts the display name of every object the pipeline creates. Remove the `prod` entry to wire nonprod alone.

## 6. Steps

### Step 1. Branch, then list what is hard-coded

```powershell
git switch main; git pull
git switch -c pipeline-wiring
```

```powershell
$files = Get-ChildItem -Recurse -File -Include *.tf, *.tfvars, *.yml, *.sh, *.json, *.rego |
    Where-Object FullName -notmatch '[\\/]\.(git|terraform)[\\/]'
$audit = 'storage_account_name|container_name|--account-name|OKTA_ORG_URL:|org_name|client_id\s*=|' +
    'tenant_key:|container=|tf-roots\.sh (plan|apply|drift)|bg_ca_exclusion_group_id\s*:?='
$files | Select-String -Pattern $audit |
    ForEach-Object { '{0}:{1}  {2}' -f (Resolve-Path -Relative $_.Path), $_.LineNumber, $_.Line.Trim() }
```

**Expected:** every line the next steps change. Keep the list; Section 7 runs it again.

- [ ] Done.

### Step 2. Take the storage account and container out of the backends

Both are passed in at run time, so no file names an environment.

```powershell
Get-ChildItem okta-inventory, entra -Recurse -Filter backend.tf | ForEach-Object {
    $keep = Get-Content $_.FullName |
        Where-Object { $_ -notmatch '^\s*(storage_account_name|container_name)\s*=' }
    Set-Content $_.FullName $keep
}
```

**Expected:** each `backend.tf` keeps `key` and `use_azuread_auth` only.

- [ ] Done.

### Step 3. Switch on the platform root for each tenant key

```powershell
Get-ChildItem entra -Recurse -Filter *.tfvars | Remove-Item
New-Item -ItemType Directory entra/platform/tenants -Force | Out-Null
foreach ($k in $Tenants.Keys) {
    @"
tenant_key  = "$k"
tenant_id   = "$($Tenants[$k].TenantId)"
name_prefix = "$($Tenants[$k].Prefix)"
"@ | Set-Content "entra/platform/tenants/$k.tfvars"
}
```

**Expected:** one `.tfvars` per tenant key under `entra/platform/tenants`. Open `groups.tf` and `named-locations.tf`: these are what the first apply creates in each tenant.

- [ ] Done.

### Step 4. Make tf-roots.sh take the storage account from a variable

In `.github/scripts/tf-roots.sh`, replace the `case` block:

```bash
case "$tk" in
  nonprod|prod) container="tfstate-$tk" ;;
  *) echo "::error::unknown tenant_key $tk"; exit 1 ;;
esac
```

In the `terraform init` line of the main loop, add the storage account beside the container:

```bash
    -backend-config="storage_account_name=$TF_STATE_SA" -backend-config="container_name=$container" \
```

- [ ] Done.

### Step 5. Make plan and apply read per-environment values

`.github/workflows/plan.yml`. Replace the `plan` job's `strategy` and `env`, and give the job a fixed name so the check is `plan (nonprod)` and `plan (prod)`:

```yaml
  plan:
    name: plan (${{ matrix.tenant_key }})
    needs: policy-selftest
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false
      matrix:
        include:
          - tenant_key: nonprod
            client_id: ${{ vars.PLANNER_CLIENT_ID_NONPROD }}
            tenant_id: ${{ vars.AZURE_TENANT_ID_NONPROD }}
            state_sa: ${{ vars.TF_STATE_SA_NONPROD }}
          - tenant_key: prod
            client_id: ${{ vars.PLANNER_CLIENT_ID_PROD }}
            tenant_id: ${{ vars.AZURE_TENANT_ID_PROD }}
            state_sa: ${{ vars.TF_STATE_SA_PROD }}
    env:
      ARM_USE_OIDC: "true"
      ARM_USE_AZUREAD: "true"
      ARM_CLIENT_ID: ${{ matrix.client_id }}
      ARM_TENANT_ID: ${{ matrix.tenant_id }}
      TF_STATE_SA: ${{ matrix.state_sa }}
      TF_IN_AUTOMATION: "1"
```

`.github/workflows/apply.yml`. Delete `ARM_CLIENT_ID` and `ARM_TENANT_ID` from the workflow-level `env`. Add this block to both the `nonprod` and the `prod` job, and set each job's command to its own key:

```yaml
    env:
      ARM_CLIENT_ID: ${{ vars.AZURE_CLIENT_ID }}
      ARM_TENANT_ID: ${{ vars.AZURE_TENANT_ID }}
      TF_STATE_SA: ${{ vars.TF_STATE_SA }}
```

```yaml
        run: .github/scripts/tf-roots.sh apply nonprod
```

The `prod` job keeps `needs: nonprod` and `environment: prod`, and runs `apply prod`.

- [ ] Done.

### Step 6. Make drift and snapshot run once per environment

`.github/workflows/drift.yml`, the `drift` job:

```yaml
  drift:
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false
      matrix:
        tenant_key: [nonprod, prod]
    environment: entra-read-${{ matrix.tenant_key }}
    env:
      ARM_USE_OIDC: "true"
      ARM_USE_AZUREAD: "true"
      ARM_CLIENT_ID: ${{ vars.AZURE_CLIENT_ID }}
      ARM_TENANT_ID: ${{ vars.AZURE_TENANT_ID }}
      TF_STATE_SA: ${{ vars.TF_STATE_SA }}
      TF_IN_AUTOMATION: "1"
```

```yaml
        run: .github/scripts/tf-roots.sh drift ${{ matrix.tenant_key }}
```

`.github/workflows/snapshot.yml`, the `snapshot` job. Add the matrix, bind the environment, and read the Okta address from a variable:

```yaml
    strategy:
      fail-fast: false
      max-parallel: 1
      matrix:
        org_key: [nonprod, prod]
    environment: okta-read-${{ matrix.org_key }}
```

```yaml
      OKTA_ORG_URL: ${{ vars.OKTA_ORG_URL }}
```

Replace the step "Okta private key to a temp file":

```yaml
      - name: Okta private key to a temp file
        run: |
          umask 077
          az keyvault secret download --vault-name "${{ vars.KEY_VAULT }}" \
            --name okta-reader-key --file "$RUNNER_TEMP/okta-reader.pem"
          echo "OKTA_API_PRIVATE_KEY=$RUNNER_TEMP/okta-reader.pem" >> "$GITHUB_ENV"
          echo "OKTA_PRIVATE_KEY_FILE=$RUNNER_TEMP/okta-reader.pem" >> "$GITHUB_ENV"
```

Set both Terraform steps to `working-directory: okta-inventory/${{ matrix.org_key }}`, and the `init` command to:

```yaml
        run: >
          terraform init -input=false -no-color
          -backend-config="storage_account_name=${{ vars.TF_STATE_SA }}"
          -backend-config="container_name=tfstate-okta-${{ matrix.org_key }}"
```

In the upload step use `--account-name "${{ vars.TF_STATE_SA }}"`. In the counts step, set `COUNTS_FILE: docs/inventory-counts-${{ matrix.org_key }}.md` and use that file name in the three places the commit step names `docs/inventory-counts.md`.

> **Watch for:** `max-parallel: 1` stops the two runs pushing to the `inventory-counts` branch at the same moment.

- [ ] Done.

### Step 7. Give each Okta org its own inventory folder

```powershell
foreach ($k in $Tenants.Keys) {
    $d = "okta-inventory/$k"; New-Item -ItemType Directory $d -Force | Out-Null
    Copy-Item okta-inventory/backend.tf, okta-inventory/versions.tf, okta-inventory/providers.tf $d
    $t = Get-Content "$d/providers.tf" -Raw
    $t = $t -replace '(org_name\s*=\s*)"[^"]*"', "`$1`"$($Tenants[$k].OktaOrg)`""
    $t = $t -replace '(base_url\s*=\s*)"[^"]*"', "`$1`"$($Tenants[$k].OktaBase)`""
    $t = $t -replace '(client_id\s*=\s*)"[^"]*"', "`$1`"$($Tenants[$k].OktaClient)`""
    Set-Content "$d/providers.tf" $t -NoNewline
}
Get-ChildItem okta-inventory -Filter *.tf -File | Remove-Item
```

**Expected:** `okta-inventory/nonprod` and `okta-inventory/prod`, each with three files. The lab's object files, which described the lab org, are gone. Runbook 12 fills each folder from its own org.

- [ ] Done.

### Step 8. Make the break-glass group ID per tenant

The ID differs in each tenant, so it becomes a value per tenant key.

In `policy/ca-break-glass.rego`, replace the single ID with a lookup:

```rego
bg_ca_exclusion_group_ids := {
	"nonprod": "<nonprod bg-ca-exclusion ID>",
	"prod": "<prod bg-ca-exclusion ID>",
}

bg_ca_exclusion_group_id := bg_ca_exclusion_group_ids[data.context.tenant_key]
```

In Terraform, each root that uses the ID declares a variable and reads it from its tenant file. `entra/platform` does not use it; Runbooks 13 and 14 add these two pieces when they switch a root on:

```hcl
variable "bg_ca_exclusion_group_id" {
  description = "Object ID of bg-ca-exclusion in this tenant"
  type        = string
}
```

```hcl
bg_ca_exclusion_group_id = "<this tenant's bg-ca-exclusion ID>"
```

> **Watch for:** the policy self-test reads `policy/fixtures/legacy-context.json`. Add a tenant key to it, `{"context": {"root": "entra/legacy", "tenant_key": "nonprod"}}`, and set the excluded group in `pass-plan.json` to the nonprod ID, or the passing sample fails.

- [ ] Done.

### Step 9. Commit, push, open the pull request

```powershell
git add -A
git commit -m "pipeline: two tenant keys, per-environment variables, vault-held Okta key"
git push -u origin pipeline-wiring
```

Open the pull request in the browser. **Do not merge.** Its checks fail until Runbook 09 creates the state files. Runbook 10 merges it.

- [ ] Done. Pull request: ________

## 7. Verify

Run the Step 1 audit block again.

| Check | Pass when |
|---|---|
| Backends | No `storage_account_name` or `container_name` in any `backend.tf` |
| Tenant keys | `nonprod` and `prod` in `tf-roots.sh`, the plan, drift and snapshot matrices, and the two apply jobs |
| Identity | No workflow reads `APPLIER_CLIENT_ID`, `READER_CLIENT_ID` or an unsuffixed `PLANNER_CLIENT_ID` |
| Okta | Two inventory folders; `OKTA_ORG_URL` reads `vars` |
| Break-glass | The policy rule holds one ID per tenant key |
| Lab values | Nothing lab-specific remains |

## 8. Next step

Go to **Runbook 09, Seed the State**, once per environment.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `git switch` refuses | Commit or stash local changes first. |
| A file shows every line changed in `git diff` | Line endings changed. `git checkout -- <file>` and edit it in an editor that keeps LF. |
| The plan check later fails on `terraform fmt` | Indentation in an edited `.tf` file. Match the neighbouring lines. |
| `plan (prod)` fails while prod is not built yet | Remove the prod matrix entries until Runbooks 01 to 07 are done for prod. |
| `TF_STATE_SA: unbound variable` | The job did not set `TF_STATE_SA`. Check the `env` block from Step 5 or 6. |

## 10. What was checked

From the lab repository, read on December 8, 2026:

- Every file the steps change, and the lines in them.
- `tf-roots.sh` already passes a context with the tenant key to the policy check, which the lookup in Step 8 reads.
- The snapshot reads the key from `OKTA_PRIVATE_KEY_FILE` and Terraform from `OKTA_API_PRIVATE_KEY`.
- The lab ran two copies in one tenant with one set of identities. Its own notes list a per-tenant break-glass lookup as not built.

Checked against vendor documentation, second pass, December 8, 2026:

- GitHub allows the `vars` context inside `strategy`, so a matrix `include` can read repository variables.
- GitHub allows the `matrix` context in `environment`, so one job definition can target `entra-read-<env>` and `okta-read-<env>`.
- Job-level `env` accepts `vars` and `secrets`.
- `azure/login` with `allow-no-subscriptions: true` signs in for work that needs no subscription. Microsoft's Key Vault sample for GitHub Actions uses the same sign-in and the Key Vault Secrets User role.

## Sources

- Lab repository: `.github/workflows/`, `.github/scripts/tf-roots.sh`, `okta-inventory/`, `entra/`, `policy/ca-break-glass.rego`.
- Project: `claude/port-to-windows.md`, section 6; `claude/repo-readme-client-edition.md`, sections 5 and 10; `claude/multi-tenant-model.md`.
- Microsoft Learn: az keyvault secret. https://learn.microsoft.com/en-us/cli/azure/keyvault/secret
- GitHub Docs: Contexts reference, context availability. https://docs.github.com/en/actions/reference/workflows-and-actions/contexts
- Azure Login action. https://github.com/azure/login
- Microsoft Learn: Integrate Azure Key Vault into a GitHub Actions workflow. https://learn.microsoft.com/en-us/azure/developer/github/github-actions-key-vault

Draft v4, December 8, 2026. Contains no secrets.
