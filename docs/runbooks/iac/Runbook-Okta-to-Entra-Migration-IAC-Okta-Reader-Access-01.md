# Runbook 01: Okta Reader Access

A read-only Okta service app for the inventory, with eight scopes and a read-only role

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per Okta org, nonprod first |
| Run from | Okta Admin Console; PowerShell for one check |
| Time needed | 20 minutes |
| Before | Nothing. This is the first runbook |
| Next | Runbook 02, Entra State Storage |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · 🔐 OKT Okta Administrator · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | 🔑 ENG | 🔐 OKT | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|:-:|
| Confirm the org runs Identity Engine | 🟥 A | ⬜ I | 🟦 R |  |  |
| Create the service app | 🟥 A |  | 🟦 R | ⬜ I |  |
| Grant the eight read scopes | 🟥 A |  | 🟦 R |  | 🟨 C |
| Assign the read-only admin role | 🟨 C |  | 🟦 R |  | 🟥 A |
| Record the client ID and hand it on | 🟥 A | ⬜ I | 🟦 R | ⬜ I |  |
| Accept risk Demo-04 | 🟦 R |  | 🟨 C |  | 🟥 A |

## Environments

Each Okta org gets its own `iac-okta-reader`. Run this runbook once in the nonprod org, then once in the prod org.

| Item | nonprod | prod |
|---|---|---|
| Okta org | The nonprod or preview org | The prod org |
| Admin role | Read-Only Administrator is acceptable (Demo-04) | A custom read-only role on a resource set |
| Your access | Super Administrator for the scope grants | Super Administrator activated for this task only, under a change record |

Suggested order for the whole set: Runbooks 01 to 07 for nonprod, then for prod; Runbook 08 once; Runbook 09 per environment; Runbook 10 onward with nonprod first.

## 1. Concept

- **Service app.** A non-human Okta identity that the pipeline signs in as. It has no password and no user session.
- **Scopes and role work together.** A scope names an area of the Okta API (application programming interface). An admin role names what the app may touch. A call succeeds only when both allow it.
- **Read-only twice over.** The app gets read scopes only and a read-only role, so a write is refused even if the pipeline code is wrong.
- **No key yet.** The app's private key is generated in Runbook 05, when the vault exists, so the key never rests on a workstation.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Service app `iac-okta-reader` | The app's private key (Runbook 05) |
| Eight read scopes | Importing Okta objects (Runbook 12) |
| A read-only admin role | The cutover app `iac-okta-cutover` (Runbook 14) |

## 3. Before you start

- [ ] An Okta admin account. Granting API scopes needs Super Administrator.
- [ ] The org's domain, for example `example.okta.com` or `example.oktapreview.com`.

## 4. Access decisions

| Decision | Broad (not used) | Narrow (this runbook) | Blast radius of broad | Cost of narrow |
|---|---|---|---|---|
| Token type | SSWS token (Okta's legacy API token) | OAuth 2.0 service app with a private key | The token carries everything its creator can do and does not expire while used | None |
| Admin role | Super Administrator, which Okta's quick start suggests | Read-Only Administrator | Full control of the source org | None |
| Scopes | Manage scopes | Eight read scopes | The pipeline could change Okta | None |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | Private key JWT (JSON Web Token). Key added in Runbook 05. |
| Identity | `iac-okta-reader`. Owner: Okta engineering. |
| Authorization (AuthZ) | Eight read scopes, Read-Only Administrator. |

| ID | Accepted risk | Revisit when |
|---|---|---|
| Demo-04 | nonprod only: Read-Only Administrator covers the whole org, not a resource set | Never accepted for prod |

## 5. Parameters

| Parameter | Your value | Rule |
|---|---|---|
| `$OktaOrg` | | The part of the domain before the first dot, without `-admin` |
| `$OktaBase` | okta.com | Or `oktapreview.com` |
| Client ID | | Recorded in Step 5 |

```powershell
$OktaOrg  = '<org name>'
$OktaBase = 'okta.com'   # 'oktapreview.com' for a preview org
$OktaUrl  = "https://$OktaOrg.$OktaBase"
```

## 6. Steps

### Step 1. Confirm the org runs Identity Engine

```powershell
(Invoke-RestMethod "$OktaUrl/.well-known/okta-organization").pipeline
```

**Expected:** `idx`. Any other value means Classic Engine, which this method does not support.

- [ ] Done.

### Step 2. Create the service app

1. Admin Console > **Applications** > **Applications**.
2. **Create App Integration** > **API Services** > **Next**.
3. Name: `iac-okta-reader`. **Save**.

- [ ] Done.

### Step 3. Grant the eight read scopes

On the app's **Okta API Scopes** tab, select **Grant** beside each of these and no others:

| Scope | Lets the inventory read |
|---|---|
| `okta.apps.read` | Applications and assignments |
| `okta.users.read` | Users, for the per-user export |
| `okta.groups.read` | Groups and members |
| `okta.policies.read` | Password, session and authentication policies |
| `okta.authorizationServers.read` | Custom authorization servers |
| `okta.idps.read` | Identity providers |
| `okta.schemas.read` | Profile attributes |
| `okta.networkZones.read` | Network zones |

- [ ] Done.

### Step 4. Assign the read-only role

1. On the app's **Admin roles** tab, select **Edit assignments**.
2. **Add assignment**. Role: **Read-Only Administrator** for nonprod. For prod, a custom read-only role limited to a resource set.
3. **Save Changes**.

- [ ] Done.

### Step 5. Turn off the proof-of-possession requirement and record the client ID

1. On the **General** tab, select **Edit** in **General Settings**.
2. Clear **Require Demonstrating Proof of Possession (DPoP) header in token requests**. **Save**.
3. Copy the **Client ID** from **Client Credentials** into Section 5.

> **Watch for:** the repository's scripts request tokens without a DPoP header. With the box ticked, the snapshot's export step fails with an `invalid_dpop_proof` error.

- [ ] Done. Client ID recorded.

## 7. Verify

| Check | Pass when |
|---|---|
| Scopes | Exactly eight are granted, all ending in `.read` |
| Role | One role, Read-Only Administrator |
| Keys | None yet |
| SSWS tokens | None created for this work. **Security** > **API** > **Tokens** |

The live test, a token request and a refused write, is in Runbook 05, Step 6.

## 8. Next step

Go to **Runbook 02, Entra State Storage**. Keep the client ID; Runbooks 05, 07 and 08 need it.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| No **API Services** option | Your account lacks the role to create apps. Use a Super Administrator. |
| **Grant** is greyed out | Granting scopes needs Super Administrator. |
| Step 1 returns nothing | Check the domain. Preview orgs use `oktapreview.com`. |

## 10. What was checked

Checked against vendor documentation on December 8, 2026:

- Okta's click path for an API Services app, granting scopes, and assigning an admin role.
- Okta's guide suggests Organization or Super Administrator and recommends a narrower role for production.

From the lab repository, where it ran once:

- The eight scopes and the Read-Only Administrator role (`okta-inventory/providers.tf`, `docs/runbooks/okta.md`).
- The scripts request tokens with a signed JWT and no DPoP header.

Checked against vendor documentation, second pass, December 8, 2026:

- The setting is **Require Demonstrating Proof of Possession (DPoP) header in token requests**, in the app's **General Settings**.
- Okta turns that setting on by default for every new service app.

## Sources

- Project: `claude/slide-by-slide-configuration-runbook.md`, section 11.
- Lab repository: `okta-inventory/README.md`, `okta-inventory/providers.tf`, `okta-inventory/verify-reader.sh`, `docs/runbooks/okta.md`.
- Okta Developer: Enable Terraform access for your Okta org. https://developer.okta.com/docs/guides/terraform-enable-org-access/main/
- Okta Support: Receiving use_dpop_nonce error. https://support.okta.com/help/s/article/receiving-use-dpop-nonce-error-when-requesting-access-token

Draft v4, December 8, 2026. Contains no secrets.
