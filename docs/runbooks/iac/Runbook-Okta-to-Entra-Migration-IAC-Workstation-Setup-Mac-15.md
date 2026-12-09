# Runbook 15: Workstation Setup, Mac

A Mac computer ready to build and submit a migration wave, with no pipeline credential on it

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | One computer serves nonprod and prod. Run once per engineer |
| Run from | Terminal for the installs; VS Code with the PowerShell terminal for the rest |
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
- **Package manager first.** Every tool comes from Homebrew, the package manager for macOS. Download pages are listed for a computer where Homebrew is not allowed.
- **Identifiers, never secrets.** The environment variables hold tenant IDs and names. No client secret, token or private key is stored on this computer.
- **HCL** is HashiCorp Configuration Language, the language Terraform files are written in. **CLI** is command-line interface.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Git, VS Code with the PowerShell and Terraform extensions, PowerShell 7, Terraform, Conftest, GitHub CLI, Azure CLI | Any pipeline identity, Okta key or state-write role on this computer |
| Non-secret environment variables for both environments | Running `terraform plan` or `apply` against a tenant from this computer |
| A clone of the repository and three local checks | The wave itself (Runbook 14) |

## 3. Before you start

- [ ] An administrator account on the Mac. Homebrew's installer asks for it once.
- [ ] Homebrew. If `brew --version` fails, install it from `https://brew.sh`.
- [ ] Write access to the repository on GitHub, with MFA (multi-factor authentication) on the account.
- [ ] The values for Section 5, from Runbooks 02 and 07.
- [ ] Open Terminal: press Command + Space, type Terminal, press Return. On a Windows-labelled keyboard, Command is the Alt key.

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

Fill these in once. Step 4 writes them into the PowerShell profile.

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

### Step 1. Install the tools

In Terminal:

```bash
brew update
brew install git gh azure-cli conftest tfenv powershell
brew install --cask visual-studio-code
```

| Tool | Homebrew name | Download page, if Homebrew is not allowed |
|---|---|---|
| Git | `git` | `https://git-scm.com/downloads/mac` |
| GitHub CLI | `gh` | `https://github.com/cli/cli/releases` |
| Azure CLI | `azure-cli` | `https://learn.microsoft.com/cli/azure/install-azure-cli-macos` |
| Conftest | `conftest` | `https://github.com/open-policy-agent/conftest/releases/tag/v0.71.0` |
| Terraform, through tfenv | `tfenv` | `https://releases.hashicorp.com/terraform/1.16.4/` |
| PowerShell 7 | `powershell` | `https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-macos` |
| VS Code | `visual-studio-code` (cask) | `https://code.visualstudio.com/download` |

> **Watch for:** an older PowerShell installed with `brew install --cask powershell`. That cask is retired. Run `brew uninstall --cask powershell` first, then the line above.

- [ ] Done.

### Step 2. Pin Terraform

Homebrew's Terraform is always the newest release. tfenv installs the exact version the pipeline uses.

```bash
tfenv install 1.16.4
tfenv use 1.16.4
terraform version
conftest --version
```

**Expected:** `Terraform v1.16.4`. Conftest reports 0.71.0 or newer; Homebrew carries only the current release. The pipeline's Conftest decides a pull request, so a newer local copy is a convenience check.

> **Watch for:** `brew install hashicorp/tap/terraform` on the same Mac. It conflicts with tfenv. Use one, and this runbook uses tfenv.

- [ ] Done.

### Step 3. Set up VS Code

Open VS Code once from Applications, then open its terminal with Control + backtick. Make Homebrew visible to PowerShell:

```bash
pwsh -NoProfile -Command "New-Item -ItemType Directory (Split-Path \$PROFILE.CurrentUserAllHosts) -Force | Out-Null; Add-Content \$PROFILE.CurrentUserAllHosts '\$(/opt/homebrew/bin/brew shellenv) | Invoke-Expression'"
```

On an Intel Mac, replace `/opt/homebrew` with `/usr/local`. Then start PowerShell by typing `pwsh`, and run:

```powershell
'ms-vscode.powershell', 'hashicorp.terraform', 'redhat.vscode-yaml', 'tsandall.opa' |
    ForEach-Object { code --install-extension $_ }
code --list-extensions
```

**Expected:** the four names in the list. PowerShell and HashiCorp Terraform are required. YAML and Open Policy Agent add checking for the workflow and policy files.

Set the terminal: in VS Code, open the Command Palette (Command + Shift + P; on a Windows-labelled keyboard, Alt + Shift + P), run **Terminal: Select Default Profile**, and choose **pwsh**.

- [ ] Done.

### Step 4. Set the environment variables

In the PowerShell terminal:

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

### Step 5. Sign in to GitHub and clone the repository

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

### Step 6. Run the local checks

In the repository folder, in the VS Code terminal:

```powershell
terraform fmt -check -recursive entra
terraform "-chdir=entra/platform" init -backend=false -input=false
terraform "-chdir=entra/platform" validate
```

**Expected:** no output from `fmt`, "Terraform has been successfully initialized", then "Success! The configuration is valid." `-backend=false` means no state is read and no Azure sign-in is needed.

```powershell
bash policy/test.sh
```

**Expected:** the last line is `policy self-test OK`. This is the same script the pipeline runs.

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
| `brew: command not found` in PowerShell | Step 3's profile line is missing, or the Mac is Intel and the path is `/usr/local`. |
| `terraform version` shows another version | `tfenv use 1.16.4`, then `which terraform` must point into tfenv. Remove any other Terraform. |
| "Unsupported Terraform Core version" at `init` | The same cause. The roots accept 1.16.4 only. |
| `code: command not found` | In VS Code, Command Palette > **Shell Command: Install 'code' command in PATH**. |
| The variables are empty in VS Code | The terminal is zsh. Repeat the default-profile choice in Step 3 and open a new terminal. |
| `gh repo clone` asks which repository | `GH_REPO` is empty. Run `Use-IacEnv nonprod` and check Step 4. |

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- PowerShell on macOS now installs with `brew install powershell`. The cask and the `powershell/tap` formulas are retired.
- HashiCorp's Homebrew tap installs the current Terraform. tfenv, itself a Homebrew formula, installs a named version.
- Conftest, GitHub CLI and Azure CLI are Homebrew formulas. VS Code is a cask.
- Terraform's azurerm backend reads `ARM_USE_AZUREAD`, `ARM_TENANT_ID` and `ARM_SUBSCRIPTION_ID`, and signs in through the Azure CLI.

From the lab repository:

- The pipeline pins Terraform 1.16.4 with `hashicorp/setup-terraform` and installs Conftest with its own script. `policy/test.sh` runs the pass fixture, the fail fixture, and looks for three denial messages.
- Every Terraform root sets `required_version = "= 1.16.4"`, so another version stops at `init`.

## Sources

- Lab repository: `policy/test.sh`, `.github/workflows/plan.yml`, `entra/waves/wave-01/versions.tf`.
- Homebrew. https://brew.sh
- Microsoft Learn: Alternate ways to install PowerShell. https://learn.microsoft.com/en-us/powershell/scripting/install/alternate-install-methods
- tfenv. https://github.com/tfutils/tfenv
- HashiCorp: Install Terraform. https://developer.hashicorp.com/terraform/install
- Conftest: Installation. https://www.conftest.dev/install/
- GitHub CLI. https://github.com/cli/cli
- HashiCorp: azurerm backend. https://developer.hashicorp.com/terraform/language/backend/azurerm

Draft v4, December 8, 2026. Contains no secrets.
