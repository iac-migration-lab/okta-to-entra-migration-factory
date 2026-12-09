# Runbook 10: First Runs

Each workflow run once, the first change applied to nonprod then prod, and the gates proven

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. One pull request reaches both: nonprod first, prod after approval |
| Run from | A browser for GitHub; Azure Cloud Shell for one check |
| Time needed | Two hours, then two nights |
| Before | Runbook 09, Seed the State |
| Next | Runbook 11, Verify and Evidence |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer · 📋 CHG Change Manager

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ⚙️ DEV | 🛡️ SEC | 📋 CHG |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Open the change record | ⬜ I | 🟦 R |  |  |  | 🟥 A |
| Read the plan on the wiring pull request | 🟥 A | 🟦 R |  | 🟨 C |  |  |
| Merge; check nonprod; approve prod | 🟥 A | 🟦 R |  |  | ⬜ I | ⬜ I |
| Run the snapshot by hand | 🟥 A |  | 🟦 R | 🟨 C |  |  |
| Make the checks required | 🟨 C |  |  | 🟦 R | 🟥 A |  |
| Prove the gates refuse |  |  |  | 🟦 R | 🟥 A | ⬜ I |
| Run drift and the induced-drift test | 🟥 A | 🟦 R |  |  | ⬜ I |  |
| Close the change; watch two nights | ⬜ I |  |  | 🟦 R |  | 🟥 A |

## Environments

| Item | nonprod | prod |
|---|---|---|
| Plan check | `plan (nonprod)` | `plan (prod)` |
| Apply | Runs after the change gate. No approval unless you set one | Waits for the `prod` reviewer, who is not the author |
| Role of the apply | Rehearsal. A failure stops the run before prod | The real change |
| Snapshot and drift | One run per environment, in `okta-read-nonprod` and `entra-read-nonprod` | The same, in the prod environments |

If the wiring pull request carries nonprod alone, every prod item below waits for the pull request that adds prod.

## 1. Concept

- **One path to Entra.** A change is a pull request. The pipeline plans it for both tenants, checks it against policy and a change record, then applies it after merge.
- **Promotion.** The same merge applies to nonprod, re-plans until clean, and only then offers prod for approval.
- **Four workflows.** `plan` on every pull request; `apply` after a merge that touches `entra/` or `policy/`; `snapshot` nightly against each Okta org; `drift` nightly against each tenant.
- **Change gate.** Every pull request names a change record that is approved and inside its time window. Here, a change record is a GitHub issue; the client build reads ServiceNow.
- **The first change is the wiring.** The Runbook 08 pull request switches on `entra/platform`, so merging it creates the platform groups and named locations in each tenant.

## 2. Scope

| In scope | Out of scope |
|---|---|
| The wiring pull request, merged and applied to both tenants | Okta inventory content (Runbook 12) |
| A manual snapshot and drift run per environment | Brownfield import (Runbook 13) |
| Required checks on `main` | The cutover workflow (Runbook 14) |
| Tests that a gate refuses | |

## 3. Before you start

- [ ] Runbooks 01 to 09 are complete for each environment in the wiring.
- [ ] The Runbook 08 pull request is open.
- [ ] The `prod` reviewer is available, and is not the author.

## 4. Access decisions

Nothing new is granted. This runbook tests the limits already built.

| Path | Identity | Can change a live platform? | Gate |
|---|---|---|---|
| `plan` | Each tenant's planner | No | None needed |
| `apply` | Each tenant's applier | Yes, its own tenant only | Pull request, change gate, and for prod a reviewer |
| `snapshot` | Each tenant's reader and its Okta reader | No | `okta-read-<env>`, `main` only |
| `drift` | Each tenant's reader | No | `entra-read-<env>`, `main` only |

The first pull request merges before the checks are required, because GitHub can only require a check it has seen. Step 5 closes that gap the same day.

## 5. Parameters

| Item | Your value |
|---|---|
| Change issue number | |
| Wiring pull request number | |
| Check names, as shown on the pull request | |
| Run links: apply, snapshot, drift | |
| First and second green night | |

## 6. Steps

### Step 1. Open the change record

1. **Issues** > **New issue**. Title: `Pipeline first run`.
2. Body, with a window that covers today and tomorrow in UTC (Coordinated Universal Time):

```
window_start: 2026-12-09T00:00:00Z
window_end: 2026-12-11T00:00:00Z
```

3. Labels: `change` and `change:scheduled`. Note the issue number.

- [ ] Done. Issue: ________

### Step 2. Pass the checks on the wiring pull request

1. Edit the pull request description. First line:

```
Change: github:<issue number>
```

2. On the **Checks** tab, select **Re-run all jobs**.

**Expected:** four green checks: `policy-selftest`, `change-gate / check`, `plan (nonprod)`, `plan (prod)`. Each plan lists `entra/platform` with the same count to add and nothing to change or destroy.

> **Watch for:** the two plans should match apart from the name prefix. A difference means the tenants are not alike; understand it before merging.

- [ ] Done. Plans: ____ to add in each.

### Step 3. Merge; let nonprod apply; approve prod

1. Merge the pull request.
2. **Actions** > **apply** > the new run. After the change gate, the `nonprod` job applies.
3. Check nonprod: its summary ends "applied, clean".
4. The run now waits at `prod`. The reviewer selects **Review deployments** > tick `prod` > **Approve and deploy**.

**Expected:** `entra/platform` ends "applied, clean" for both tenant keys.

Confirm in Cloud Shell, once per tenant, with that tenant's prefix:

```powershell
Set-AzContext -Tenant '<tenant ID>' | Out-Null
Get-AzADGroup -DisplayNameStartsWith 'NP' | Select-Object DisplayName, Id
```

> **Watch for:** do not approve prod if nonprod is not "applied, clean". Fix by pull request and let the run start again.

- [ ] nonprod applied.
- [ ] prod approved and applied. Run link: ________

### Step 4. Run the snapshot by hand

**Actions** > **snapshot** > **Run workflow** > branch `main`. It runs once per Okta org.

| Check, per environment | Pass when |
|---|---|
| Azure sign-in | Succeeds with no stored secret |
| Key | Downloaded from that environment's Key Vault; no key text in the log |
| Okta plan | "No drift", because the inventory is empty until Runbook 12 |
| Export | That environment's `okta-exports` has a folder for today |
| Counts | The `inventory-counts` branch has a commit per org |

> **Watch for:** if an org refuses the connection, it may restrict its admin API (application programming interface) by network zone. GitHub-hosted runners are then outside the allowed zone. Record the finding; this is the open question in the project notes, and prod is where it is most likely.

- [ ] nonprod green.
- [ ] prod green. Run link: ________

### Step 5. Make the checks required

1. **Settings** > **Rules** > **Rulesets** > `protect-main`.
2. Turn on **Require status checks to pass**, then add the four check names from Step 2 as required checks. A check is named after its job, so type each name exactly.
3. Turn on **Require branches to be up to date before merging**. **Save changes**.

- [ ] Done.

### Step 6. Prove the gates refuse

Close each test pull request without merging.

| Test | How | Pass when |
|---|---|---|
| No change record | Open a pull request with a one-line edit under `entra/` and no `Change:` line | `change-gate / check` fails and merging is blocked |
| Change outside its window | Point a pull request at an issue whose window has ended | The gate fails with "outside the window" |
| A branch cannot act as a reader | Run **snapshot** from a branch other than `main` | Both jobs are refused by the environment branch rule |
| The author cannot approve prod | The author opens **Review deployments** on a waiting apply | `prod` cannot be approved by that person |

- [ ] Done. Evidence saved.

### Step 7. Run drift, then cause drift once

1. **Actions** > **drift** > **Run workflow** on `main`. **Expected:** both jobs green, no issue.
2. In the nonprod tenant, change the description of one platform group by hand.
3. Run **drift** again. **Expected:** the nonprod job is red and one issue labelled `drift` shows the difference. The prod job stays green. Nothing is reverted.
4. Put the description back. Run **drift** once more; close the issue when it is green.

Run the induced-drift test in nonprod only.

- [ ] Done. Issue: ________

### Step 8. Close the change and wait two nights

1. On the change issue, replace `change:scheduled` with `change:closed` and close it.
2. Let the schedules run. GitHub often starts them hours late; that is normal.

- [ ] First night: snapshot and drift green for both environments. Date: ________
- [ ] Second night: the same. Date: ________

## 7. Verify

| Check | Pass when |
|---|---|
| Apply | One run; "applied, clean" for nonprod and for prod |
| Order | prod applied only after nonprod was clean and a reviewer approved |
| Required checks | Four, on `protect-main` |
| Gates | Four refusals with evidence |
| Drift | Detected once in nonprod, reported, not reverted |
| Nightly | Two green nights, both workflows, both environments |

## 8. Next step

Go to **Runbook 11, Verify and Evidence**, once per environment. The two nights can run while you do it.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `AADSTS700213` at sign-in | Subject mismatch. Runbook 03, Section 9. The error names the environment in the subject. |
| `403 AuthorizationPermissionMismatch` in a plan | That environment's state file is missing. Runbook 09. |
| A job signs in to the wrong tenant | A variable is set at repository level as well as on the environment. Runbook 07, Section 9. |
| Change gate: "needs exactly one change:<state> label" | The issue needs `change` plus one state label. |
| `Authorization_RequestDenied` in the apply | That tenant's applier lacks a Graph permission. Runbook 03, Section 7. |
| "not clean after apply" | An attribute Entra sets itself. Read the plan in the log and add it to the code by pull request. |
| Nobody can approve prod | The reviewer triggered the run and self-review is prevented. A second person approves. |
| Snapshot fails at the key step | That environment's reader role on the secret, or its `KEY_VAULT` variable. Runbooks 05 and 07. |

## 10. What was checked

From the lab repository, read on December 8, 2026:

- Triggers, jobs and check names of the four workflows. `apply` runs only when a merge touches `entra/**` or `policy/**`.
- `apply` runs the `nonprod` job, then the `prod` job, which needs the first and waits for the `prod` environment's reviewer.
- The change gate's rules and failure messages, and the post-apply result text.
- The lab's four required checks were the policy self-test, the change gate and one plan per tenant key.

Checked against vendor documentation:

- Required reviewers, prevent self-review and deployment branch rules.

Checked against vendor documentation, second pass, December 8, 2026:

- The ruleset rule is **Require status checks to pass**, with **Require branches to be up to date before merging** beneath it. A workflow check is named after its job.
- `Get-AzADGroup -DisplayNameStartsWith`.

## Sources

- Lab repository: `.github/pipeline-guide.md`, `.github/workflows/`, `.github/scripts/change-gate.sh`, `docs/change-gate-design.md`, `docs/runbooks/github-pipeline.md`, `docs/runbooks/entra.md`.
- Project: `claude/port-to-windows.md`, section 9; `claude/repo-readme-client-edition.md`, section 6.
- GitHub Docs: Deployments and environments. https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
- GitHub Docs: Available rules for rulesets. https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- Microsoft Learn: Get-AzADGroup. https://learn.microsoft.com/powershell/module/az.resources/get-azadgroup

Draft v4, December 8, 2026. Contains no secrets.
