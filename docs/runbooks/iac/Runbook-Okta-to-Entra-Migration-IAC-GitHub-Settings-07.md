# Runbook 07: GitHub Settings

Environments, variables, labels and the rule on main that the workflows depend on

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Steps 1 to 4 run once per environment, nonprod first. Steps 5 and 6 run once |
| Run from | A browser, signed in to GitHub |
| Time needed | 40 minutes for the first environment, 20 for the second |
| Before | Runbook 06, Break-Glass Access |
| Next | Runbook 08, Repository Wiring |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer · 📋 CHG Change Manager

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ⚙️ DEV | 🛡️ SEC | 📋 CHG |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Create environments and protection rules | 🟥 A |  |  | 🟦 R | 🟨 C |  |
| Name the deployment reviewers | 🟥 A |  |  | 🟦 R | 🟨 C | 🟨 C |
| Add repository and environment variables | 🟥 A | ⬜ I | ⬜ I | 🟦 R |  |  |
| Create the change and drift labels | ⬜ I |  |  | 🟦 R |  | 🟥 A |
| Protect main with a ruleset | 🟨 C |  |  | 🟦 R | 🟥 A |  |
| Verify and capture the settings | 🟥 A |  |  | 🟦 R | ⬜ I |  |

## Environments

One repository serves both environments. Each environment has its own three GitHub environments, so each job is bound to one tenant's identity.

| Setting | nonprod | prod |
|---|---|---|
| Apply environment | `nonprod` | `prod` |
| Read environments | `okta-read-nonprod`, `entra-read-nonprod` | `okta-read-prod`, `entra-read-prod` |
| Reviewer on the apply environment | Optional. None lets the rehearsal apply run on merge | Required, with **Prevent self-review** on |
| Self-approval (Demo-02) | Acceptable | Not acceptable |

## 1. Concept

- **Environment.** A named gate in GitHub. A job that names it gets its variables and must pass its rules. The name is also part of the subject Entra checks.
- **Same variable name, different value.** `AZURE_CLIENT_ID` exists on every environment and holds that environment's identity. A job reads the value for the environment it runs in.
- **The planner is the exception.** A pull request job names no environment, so its values are repository variables with an environment suffix.
- **Ruleset.** A rule on `main` that forces every change through a pull request and its checks.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Six environments, three per environment key | Environments `okta-cutover-<env>` (Runbook 14) |
| Environment variables and six repository variables | Required status checks (Runbook 10) |
| Eight labels, one ruleset | Organization settings and teams |

## 3. Before you start

- [ ] Runbooks 01 to 06 are complete for the environment you are setting up.
- [ ] Admin access on this one repository. Organization owner is not needed.
- [ ] For prod: a reviewer who does not author changes.

## 4. Access decisions

| Decision | Broad (not used) | Narrow (this runbook) | Blast radius of broad | Cost of narrow |
|---|---|---|---|---|
| How settings are made | A personal access token with admin scope | The browser, your own sign-in | A leaked token can change settings until it expires | About 20 minutes of clicks |
| Environments | One set shared by nonprod and prod | A set per environment | A nonprod job could obtain a prod identity | Three more environments |
| Who may apply to prod | The author | A named reviewer, never the author | One person can change production alone | A second person |
| Who may use any identity | Any branch | `main` only | A branch could run as the reader or applier | None |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | You: the client's single sign-on. Workflows: GitHub OIDC (OpenID Connect). |
| Identity | `<env>` binds a job to that tenant's applier; `okta-read-<env>` and `entra-read-<env>` to its reader. A pull request job gets the planners. |
| Authorization (AuthZ) | `prod` needs a reviewer on every run. All six environments deploy from `main` only. |

| ID | Accepted risk | Applies to | Revisit when |
|---|---|---|---|
| Demo-02 | You approve your own pull requests and deployments | nonprod only | A second person joins. Never accepted for prod |

## 5. Parameters

None of these is a secret. Fill one column per environment.

**Environment variables.** The same names on each environment, with that environment's values.

| Variable | On which environments | Value from | nonprod | prod |
|---|---|---|---|---|
| `AZURE_TENANT_ID` | All three | Runbook 03 | | |
| `TF_STATE_SA` | All three | Runbook 02, the storage account | | |
| `AZURE_CLIENT_ID` | `<env>` | Runbook 03, the applier | | |
| `AZURE_CLIENT_ID` | `okta-read-<env>`, `entra-read-<env>` | Runbook 03, the reader | | |
| `OKTA_ORG_URL` | `okta-read-<env>` | The Okta org address | | |
| `OKTA_CLIENT_ID` | `okta-read-<env>` | Runbook 01 | | |
| `OKTA_KEY_ID` | `okta-read-<env>` | Runbook 05 | | |
| `KEY_VAULT` | `okta-read-<env>` | Runbook 05, the vault name | | |

**Repository variables,** for the planner.

| Variable | Value from |
|---|---|
| `PLANNER_CLIENT_ID_NONPROD`, `PLANNER_CLIENT_ID_PROD` | Runbook 03, each tenant's planner |
| `AZURE_TENANT_ID_NONPROD`, `AZURE_TENANT_ID_PROD` | Runbook 03 |
| `TF_STATE_SA_NONPROD`, `TF_STATE_SA_PROD` | Runbook 02 |

The lab used one tenant, so it kept one set of names at repository level. Runbook 08 changes the workflows to read the names above.

## 6. Steps

### Step 1. Create the three environments for this environment key

For `<env>`, `okta-read-<env>` and `entra-read-<env>`:

1. Repository > **Settings** > **Environments** > **New environment**.
2. Enter the name. **Configure environment**.

- [ ] Done for nonprod.
- [ ] Done for prod.

### Step 2. Set the protection rules

| Environment | Required reviewers | Deployment branches |
|---|---|---|
| `nonprod` | Optional | Selected branches: `main` |
| `prod` | Required. **Prevent self-review** on | Selected branches: `main` |
| `okta-read-<env>`, `entra-read-<env>` | None. Their jobs run on a schedule | Selected branches: `main` |

In each environment:

1. If a reviewer applies: **Required reviewers** > add the person or team > **Save protection rules**.
2. **Deployment branches** > **Selected branches and tags** > **Add deployment branch or tag rule** > **Branch** > `main` > **Add rule**.

- [ ] Done for nonprod.
- [ ] Done for prod.

### Step 3. Add the environment variables

For each of the three environments: **Settings** > **Environments** > the environment > **Environment variables** > **Add Variable**. Use the first table in Section 5.

- [ ] Done for nonprod.
- [ ] Done for prod.

### Step 4. Add the planner's repository variables

**Settings** > **Secrets and variables** > **Actions** > **Variables** tab > **New repository variable**. Add the three names for this environment from the second table in Section 5.

- [ ] Done for nonprod.
- [ ] Done for prod.

### Step 5. Create the labels (once)

**Issues** > **Labels** > **New label**. Create eight:

`change`, `change:draft`, `change:assess`, `change:scheduled`, `change:implement`, `change:closed`, `change:cancelled`, `drift`.

- [ ] Done.

### Step 6. Protect main (once)

1. **Settings** > **Rules** > **Rulesets** > **New ruleset** > **New branch ruleset**.
2. Name: `protect-main`. Enforcement status: **Active**. Bypass list: empty.
3. Target branches: **Add target** > **Include default branch**.
4. Turn on **Restrict deletions**, **Block force pushes**, and **Require a pull request before merging** with 1 required approval. With no second person, 0, and only until prod is switched on.
5. Leave **Require status checks to pass** off. Runbook 10, Step 5 turns it on.
6. **Create**.

> **Watch for:** do not protect the `inventory-counts` branch. The snapshot pushes to it.

- [ ] Done.

## 7. Verify

| Check | Pass when |
|---|---|
| Environments | Three per environment key; each allows `main` only |
| Reviewer | `prod` has one, with self-review prevented |
| Environment variables | Every row of the first Section 5 table is set, per environment |
| Repository variables | Three per environment key |
| Secrets | None at any level, unless you used the Runbook 05 fallback |
| Labels and ruleset | Eight labels; `protect-main` active at `https://github.com/<org>/<repo>/rules` |

Take a screenshot of each page for the build evidence.

## 8. Next step

Go to **Runbook 08, Repository Wiring**, once this runbook is done for every environment the wiring will include.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| No **Settings** tab | You lack admin on the repository. Ask for admin on this repository only. |
| **Required reviewers** is unavailable | The plan does not include it for private repositories. Enterprise plans do. |
| A scheduled job waits forever | Its environment has a reviewer. Remove it from the read environments. |
| A job reads the wrong tenant's value | The variable is set at repository level as well. Delete the repository-level copy. |

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- Click paths for environments, required reviewers, prevent self-review, deployment branch rules and environment variables.
- Click path for a branch ruleset.

From the lab repository:

- The variable names the lab workflows read, the eight labels, and that the lab put a reviewer on `prod` and none on `nonprod`.

Checked against vendor documentation, second pass, December 8, 2026:

- An environment variable takes precedence over a repository variable of the same name, which takes precedence over an organization variable.
- Environment variables reach a job only after it starts on the runner. The workflows in Runbook 08 read them in `env` and in steps, never in `strategy`, `if` or the job name.
- Click paths for repository variables (**Variables** tab > **New repository variable**) and for rulesets (**Settings** > **Rules** > **Rulesets**).

## Sources

- Lab repository: `.github/pipeline-guide.md`, `.github/workflows/`, `docs/runbooks/github-pipeline.md`.
- Project: `claude/slide-by-slide-configuration-runbook.md`, sections 15.1 and 15.2; `claude/multi-tenant-model.md`.
- GitHub Docs: Managing environments for deployment. https://docs.github.com/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment
- GitHub Docs: Creating rulesets for a repository. https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository
- GitHub Docs: Variables reference. https://docs.github.com/en/actions/reference/workflows-and-actions/variables

Draft v4, December 8, 2026. Contains no secrets.
