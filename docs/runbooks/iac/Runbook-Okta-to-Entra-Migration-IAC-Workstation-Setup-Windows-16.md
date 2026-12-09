# Runbook 16: Workstation Setup, Windows

A Windows computer ready to build and submit a migration wave, with no pipeline credential on it

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | One computer serves nonprod and prod. Run once per engineer |
| Run from | Windows PowerShell for the installs; VS Code with the PowerShell 7 terminal for the rest |
| Time needed | 45 minutes |
| Before | Runbook 08, Repository Wiring |
| Next | Runbook 14, Wave End to End |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | 🔑 ENG | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|
| Install the tools at the pinned versions | 🟥 A | 🟦 R | 🟨 C |  |
| Set the environment variables | 🟥 A | 🟦 R | 🟨 C |  |
| Sign in to GitHub with the engineer's own account | ⬜ I | 🟦 R | 🟨 C | 🟥 A |
| Prove the computer with the local checks | 🟥 A | 🟦 R | ⬜ I |  |

## Environments

One computer works on both environments. The profile function `Use-IacEnv` switches the variables; nothing is installed twice.

| Item | nonprod | prod |
|---|---|---|
| Switch | `Use-IacEnv nonprod` (the default in every new terminal) | `Use-IacEnv prod` |
| Variables that change | Tenant ID, subscription ID, state storage account | The same three, prod values |
| Azure sign-in from this computer | Only for a step that names it | Only inside a change window, through PIM (Privileged Identity Management) |

## 1. Concept

- **The pipeline does the work.** Plans and applies run in GitHub Actions under the pipeline identities. This computer edits files, checks them, and opens pull requests.
- **Pinned versions.** Terraform 1.16.4 and Conftest 0.71.0 match the pipeline, so a local check and the pipeline's check agree.
- **Package manager first.** Every tool that winget (Windows Package Manager) carries comes from winget. Conftest is not in winget, so it comes from its release page.
- **Identifiers, never secrets.** The environment variables hold tenant IDs and names. No client secret, token or private key is stored on this computer.
- **HCL** is HashiCorp Configuration Language, the language Terraform files are written in. **CLI** is command-line interface.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Git, VS Code with the PowerShell and Terraform extensions, PowerShell 7, Terraform, Conftest, GitHub CLI, Azure CLI | Any pipeline identity, Okta key or state-write role on this computer |
| Non-secret environment variables for both environments | Running `terraform plan` or `apply` against a tenant from this computer |
| A clone of the repository and three local checks | The wave itself (Runbook 14) |

## 3. Before you start

- [ ] Windows 11, or Windows 10 with App Installer, so that `winget --version` works.
- [ ] Administrator rights are not required. Section 6 gives a route for each tool that asks for them.
- [ ] Write access to the repository on GitHub, with MFA (multi-factor authentication) on the account.
- [ ] The values for Section 5, from Runbooks 02 and 07.
- [ ] Open Windows PowerShell: press the Windows key, type PowerShell, press Enter.

## 4. Access decisions

| Decision | Broad (not used) | Narrow (this runbook) | Blast radius of broad | Cost of narrow |
|---|---|---|---|---|
| Azure credential on the computer | A pipeline identity's secret in an environment variable | None. Terraform runs in the pipeline | A stolen laptop can change the tenant | Local checks stop at `validate`; the plan is read in the pull request |
| Okta credential | The reader key copied down for convenience | None. Inventory files are read from the repository | A long-lived key leaves the vault | None |
| GitHub sign-in | A classic token with every scope, stored in a file | Browser sign-in with the default scopes, held in the system credential store | The token can change workflows and settings in every repository | One browser prompt |
| Azure sign-in as a person | Standing Contributor | Signed out by default; a named step signs in, with a time-boxed role | A hijacked session writes state | A sign-in per task |
| Environment variables | Secrets in the profile | Identifiers only | A profile is plain text, synced and backed up | None |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | The engineer's own GitHub and Entra accounts, with MFA (multi-factor authentication). No shared account. |
| Identity | The engineer, by name. No service identity lives on this computer. Review the engineer's repository role every 6 months. |
| Authorization (AuthZ) | GitHub: Write on the repository, not Admin. Azure and Okta: nothing standing. Runbooks 09 and 14 grant what a step needs and remove it the same day. |

## 5. Parameters

Fill these in once. Step 5 writes them into the PowerShell profile.

| Variable | Value | Read by | Secret |
|---|---|---|---|
| `IAC_ENV` | `nonprod` or `prod` | The engineer, and the prompt line `Use-IacEnv` prints | No |
| `ARM_TENANT_ID` | This environment's Entra tenant ID | Terraform's azuread provider and azurerm backend, Azure CLI steps | No |
| `ARM_SUBSCRIPTION_ID` | The subscription that holds the state storage | Terraform's azurerm backend | No |
| `ARM_USE_AZUREAD` | `true` | Terraform's azurerm backend: sign in with Entra ID, never an account key | No |
| `TF_STATE_SA` | This environment's state storage account | The `-backend-config` value used in Runbooks 08 and 09 | No |
| `GH_REPO` | `<GitHub organization>/<repository name>` | GitHub CLI, so `gh` commands need no `--repo` | No |
| `CHECKPOINT_DISABLE` | `1` | Terraform: no version-check calls to HashiCorp | No |
| `TF_PLUGIN_CACHE_DIR` | A folder in the home directory | Terraform: providers download once | No |

Never set on this computer: `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `OKTA_API_PRIVATE_KEY`, `GH_TOKEN`.

## 6. Steps

### Step 1. Install the tools with winget

```powershell
$ids = 'Microsoft.PowerShell', 'Git.Git', 'Microsoft.VisualStudioCode', 'GitHub.cli', 'Microsoft.AzureCLI'
foreach ($id in $ids) { winget install --id $id --exact --source winget }
winget install --id Hashicorp.Terraform --exact --source winget --version 1.16.4
```

| Tool | winget ID | If Windows asks for an administrator, or winget is blocked |
|---|---|---|
| PowerShell 7 | `Microsoft.PowerShell` | Installs per user. Page: `https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-windows` |
| Git | `Git.Git` | `https://git-scm.com/downloads/win` |
| VS Code | `Microsoft.VisualStudioCode` | The User Installer at `https://code.visualstudio.com/download` |
| GitHub CLI | `GitHub.cli` | The Windows zip at `https://github.com/cli/cli/releases`, unpacked as in Step 2 |
| Azure CLI | `Microsoft.AzureCLI` | The ZIP package at `https://aka.ms/installazurecliwindowszipx64`, unpacked as in Step 2. It needs no administrator |
| Terraform 1.16.4 | `Hashicorp.Terraform` | The Windows zip at `https://releases.hashicorp.com/terraform/1.16.4/`, unpacked as in Step 2 |

MSI is Microsoft Installer, the package type that usually asks for an administrator. The winget package for Azure CLI is an MSI.

Close Windows PowerShell. Open **PowerShell 7** from the Start menu for every step below.

- [ ] Done.

### Step 2. Install Conftest from its release page

Conftest is not published to winget. This downloads the pinned release, checks it against the publisher's checksum list, and unpacks it into a per-user folder on the PATH (the list of folders Windows searches for programs).

```powershell
$ver  = '0.71.0'
$base = "https://github.com/open-policy-agent/conftest/releases/download/v$ver"
$file = "conftest_${ver}_Windows_x86_64.zip"
$bin  = Join-Path $env:LOCALAPPDATA 'iac-tools'
$zip  = Join-Path $env:TEMP $file
New-Item -ItemType Directory $bin -Force | Out-Null
Invoke-WebRequest "$base/$file" -OutFile $zip
$sums = (Invoke-WebRequest "$base/checksums.txt").Content
$hash = (Get-FileHash $zip -Algorithm SHA256).Hash.ToLower()
if ($sums -notmatch "$hash\s+$([regex]::Escape($file))") { throw 'Checksum mismatch. Do not unpack.' }
Expand-Archive $zip $bin -Force; Remove-Item $zip
$path = [Environment]::GetEnvironmentVariable('Path', 'User')
if ($path -notlike "*$bin*") { [Environment]::SetEnvironmentVariable('Path', "$path;$bin", 'User') }
$env:Path += ";$bin"
conftest --version
```

**Expected:** `Conftest: 0.71.0`. Release page: `https://github.com/open-policy-agent/conftest/releases/tag/v0.71.0`.

The same folder takes any tool from Step 1 that had to come as a zip: unpack it into `$bin`.

- [ ] Done.

### Step 3. Confirm the versions and allow the profile to load

```powershell
$PSVersionTable.PSVersion.ToString()
git --version; terraform version; gh --version; az version; code --version
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

**Expected:** PowerShell 7.x and `Terraform v1.16.4`. `RemoteSigned` for the current user lets the profile in Step 5 run, and needs no administrator.

> **Watch for:** a command "not recognized" straight after install. Close every terminal and open PowerShell 7 again so the new PATH is read.

- [ ] Done.

### Step 4. Set up VS Code

Open VS Code, then its terminal with Ctrl + backtick.

```powershell
'ms-vscode.powershell', 'hashicorp.terraform', 'redhat.vscode-yaml', 'tsandall.opa' |
    ForEach-Object { code --install-extension $_ }
code --list-extensions
```

**Expected:** the four names in the list. PowerShell and HashiCorp Terraform are required. YAML and Open Policy Agent add checking for the workflow and policy files.

Set the terminal: in VS Code, open the Command Palette (Ctrl + Shift + P), run **Terminal: Select Default Profile**, and choose **PowerShell**.

- [ ] Done.

### Step 5. Set the environment variables

```powershell
$block = @'
# >>> identity-as-code
$IacEnvs = @{
    nonprod = @{ Tenant = '<nonprod tenant ID>'; Sub = '<nonprod subscription ID>'; StateSa = '<nonprod storage account>' }
    prod    = @{ Tenant = '<prod tenant ID>'; Sub = '<prod subscription ID>'; StateSa = '<prod storage account>' }
}
function Use-IacEnv {
    param([ValidateSet('nonprod', 'prod')][string]$Name = 'nonprod')
    $e = $IacEnvs[$Name]
    $env:IAC_ENV = $Name
    $env:ARM_TENANT_ID = $e.Tenant
    $env:ARM_SUBSCRIPTION_ID = $e.Sub
    $env:ARM_USE_AZUREAD = 'true'
    $env:TF_STATE_SA = $e.StateSa
    "Environment: $Name, tenant $($e.Tenant)"
}
$env:GH_REPO = '<GitHub organization>/<repository name>'
$env:CHECKPOINT_DISABLE = '1'
$env:TF_PLUGIN_CACHE_DIR = Join-Path $HOME '.terraform.d/plugin-cache'
Use-IacEnv nonprod | Out-Null
# <<< identity-as-code
'@
$p = $PROFILE.CurrentUserAllHosts
New-Item -ItemType Directory (Split-Path $p) -Force | Out-Null
New-Item -ItemType Directory (Join-Path $HOME '.terraform.d/plugin-cache') -Force | Out-Null
if (-not (Test-Path $p)) { New-Item -ItemType File $p | Out-Null }
if (-not (Select-String -Path $p -Pattern 'identity-as-code' -Quiet)) { Add-Content $p $block }
. $p
Use-IacEnv nonprod
```

**Expected:** `Environment: nonprod, tenant <the nonprod tenant ID>`. Every new PowerShell terminal, including the one inside VS Code, now starts with these variables set.

> **Watch for:** the block is added once. To change a value later, edit the profile: `code $PROFILE.CurrentUserAllHosts`.

```powershell
Get-ChildItem Env: | Where-Object Name -match '^(IAC_|ARM_|TF_|GH_REPO|CHECKPOINT)' | Sort-Object Name | Format-Table Name, Value
```

**Expected:** the eight names in Section 5 and no others. If `ARM_CLIENT_SECRET` or `GH_TOKEN` appears, remove it from the profile and from the system settings before going on.

- [ ] Done.

### Step 6. Sign in to GitHub and clone the repository

```powershell
gh auth login --hostname github.com --git-protocol https --web
gh auth status
gh repo clone $env:GH_REPO (Join-Path $HOME 'Projects/<repository name>')
code (Join-Path $HOME 'Projects/<repository name>')
```

**Expected:** `gh auth status` shows the engineer's own account. The repository opens in VS Code.

> **Watch for:** do not add the `workflow` scope. A wave changes files under `entra/`, never `.github/workflows/`.

Azure stays signed out. When a later step names an Azure sign-in from this computer, use:

```powershell
az login --tenant $env:ARM_TENANT_ID
az account set --subscription $env:ARM_SUBSCRIPTION_ID
```

and finish with `az logout`.

- [ ] Done.

### Step 7. Run the local checks

In the repository folder, in the VS Code terminal:

```powershell
terraform fmt -check -recursive entra
terraform "-chdir=entra/platform" init -backend=false -input=false
terraform "-chdir=entra/platform" validate
```

**Expected:** no output from `fmt`, "Terraform has been successfully initialized", then "Success! The configuration is valid." `-backend=false` means no state is read and no Azure sign-in is needed.

The pipeline's policy self-test is a Bash script. This is the same test in PowerShell:

```powershell
Push-Location policy
$data = 'fixtures/legacy-context.json'
conftest test --policy . --data $data fixtures/pass-plan.json
if ($LASTEXITCODE -ne 0) { Write-Warning 'FAIL: pass fixture denied' }
$out = (conftest test --no-color --policy . --data $data fixtures/fail-plan.json) -join "`n"
if ($LASTEXITCODE -eq 0) { Write-Warning 'FAIL: fail fixture passed' }
'exclude bg-ca-exclusion', 'start report-only', 'must not be destroyed' | ForEach-Object {
    if ($out -notmatch [regex]::Escape($_)) { Write-Warning "FAIL: missing denial: $_" }
}
Pop-Location
```

**Expected:** the pass fixture passes, the fail fixture lists three denials, and no warning is printed.

- [ ] Done.

## 7. Verify

| Check | Pass when |
|---|---|
| Versions | Terraform 1.16.4, Conftest 0.71.0, PowerShell 7 |
| Variables | The eight names in Section 5, no secret names |
| GitHub | `gh auth status` shows the engineer's account |
| Local checks | `fmt`, `validate` and the policy self-test all pass |
| Azure | `az account show` reports no signed-in account |

## 8. Next step

Go to **Runbook 14, Wave End to End**. Part B starts in this repository folder.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| winget cannot find version 1.16.4 | `winget show --id Hashicorp.Terraform --versions`. If it is not listed, use the zip from `https://releases.hashicorp.com/terraform/1.16.4/` and Step 2's folder. |
| An installer asks for an administrator | Cancel it and take the route in Step 1's table. |
| "Unsupported Terraform Core version" at `init` | Another Terraform is first on the PATH. `Get-Command terraform -All` shows each copy. |
| The profile does not load: "running scripts is disabled" | Step 3's `Set-ExecutionPolicy` line was skipped, or a group policy overrides it. `Get-ExecutionPolicy -List` shows which. |
| The variables are empty in VS Code | The terminal is Windows PowerShell 5 or Command Prompt. Repeat the default-profile choice in Step 4. |
| `gh auth login` cannot open a browser | Run it again and choose the one-time code, then open `https://github.com/login/device`. |

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- winget installs PowerShell 7 as an MSIX package by default from 7.6, which installs per user.
- The winget IDs for Git, VS Code, GitHub CLI, Azure CLI and Terraform. Azure CLI also ships as a ZIP package that needs no administrator.
- Conftest publishes Windows builds on its release page and lists Homebrew, Scoop and Mise as package managers. It is not in winget.
- Terraform's azurerm backend reads `ARM_USE_AZUREAD`, `ARM_TENANT_ID` and `ARM_SUBSCRIPTION_ID`, and signs in through the Azure CLI.

From the lab repository:

- The pipeline pins Terraform 1.16.4 with `hashicorp/setup-terraform` and installs Conftest with its own script. `policy/test.sh` runs the pass fixture, the fail fixture, and looks for three denial messages.
- Every Terraform root sets `required_version = "= 1.16.4"`, so another version stops at `init`.

## Sources

- Lab repository: `policy/test.sh`, `.github/workflows/plan.yml`, `entra/waves/wave-01/versions.tf`.
- Microsoft Learn: Install PowerShell on Windows. https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-windows
- Microsoft Learn: Install Azure CLI on Windows. https://learn.microsoft.com/cli/azure/install-azure-cli-windows
- Microsoft Learn: WinGet. https://learn.microsoft.com/en-us/windows/package-manager/
- HashiCorp: Install Terraform. https://developer.hashicorp.com/terraform/install
- Conftest: Installation. https://www.conftest.dev/install/
- GitHub CLI. https://github.com/cli/cli
- HashiCorp: azurerm backend. https://developer.hashicorp.com/terraform/language/backend/azurerm

Draft v4, December 8, 2026. Contains no secrets.
