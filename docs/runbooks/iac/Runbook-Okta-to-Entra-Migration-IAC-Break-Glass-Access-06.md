# Runbook 06: Break-Glass Access

Two emergency administrator accounts and the group every Conditional Access policy must exclude

| Field | Value |
|---|---|
| Version | Draft v4, December 8, 2026 |
| Environment | nonprod and prod. Run once per environment, nonprod first |
| Run from | Entra admin center; Azure Cloud Shell for one check |
| Time needed | 30 minutes |
| Before | Runbook 05, Okta Key Custody |
| Next | Runbook 07, GitHub Settings |

## RACI

**Key:** 🟦 R Responsible · 🟥 A Accountable · 🟪 A/R both · 🟨 C Consulted · ⬜ I Informed

**Roles:** 🧭 ARC IAM Architect · 🔑 ENG IAM Engineer · ⚙️ DEV DevOps Engineer · 🛡️ SEC Security Officer

| Duty | 🧭 ARC | 🔑 ENG | ⚙️ DEV | 🛡️ SEC |
|---|:-:|:-:|:-:|:-:|
| Create the two emergency accounts | 🟨 C | 🟦 R |  | 🟥 A |
| Register a phishing-resistant sign-in method |  | 🟦 R |  | 🟥 A |
| Create the exclusion group | 🟨 C | 🟦 R | ⬜ I | 🟥 A |
| Hold the credentials in independent custody | 🟨 C | ⬜ I |  | 🟪 A/R |
| Test one sign-in and record it | ⬜ I | 🟦 R |  | 🟥 A |
| Accept risks Demo-03 and Demo-05 | 🟨 C |  |  | 🟪 A/R |

## Environments

Each tenant gets its own two accounts and its own group. Nothing is shared. Run this runbook once per tenant.

| Item | nonprod | prod |
|---|---|---|
| Sign-in method | FIDO2 preferred; a long password with an authenticator app is acceptable (Demo-03) | FIDO2 security keys, required |
| Credential custody | Documented, and reachable without Okta or Entra sign-in (Demo-05) | The PAM (Privileged Access Management) solution: dual approval on checkout, rotation after use |
| Sign-in alert | Optional | Any sign-in pages the security team |
| Group object ID | Goes to the `nonprod` entry in Runbook 08, Step 8 | Goes to the `prod` entry |

## 1. Concept

- **Break-glass account.** An administrator account used only when normal sign-in is broken. It must work when Okta, federation or a bad policy locks everyone else out.
- **Exclusion group.** `bg-ca-exclusion` holds only these accounts. Every Conditional Access (CA) policy excludes it.
- **Enforced twice.** The Terraform code excludes the group, and a policy check fails any plan whose CA policy does not.
- **Why now.** The policy check needs the group's object ID, which Runbook 08 writes into the repository.

## 2. Scope

| In scope | Out of scope |
|---|---|
| Two cloud-only accounts with Global Administrator | Sign-in alerting to a monitoring system |
| The group `bg-ca-exclusion` | The quarterly test, after the first one |
| A first sign-in test | Privileged roles for named administrators |

## 3. Before you start

- [ ] Global Administrator in this environment's tenant.
- [ ] Microsoft Entra ID P1 or P2 in the tenant. A role-assignable group needs it.
- [ ] Temporary Access Pass enabled: **Entra ID** > **Authentication methods** > **Policies** > **Temporary Access Pass**.
- [ ] Two FIDO2 security keys, if available. If not, see Demo-03.
- [ ] A place to hold the credentials that does not depend on Okta or Entra sign-in.

## 4. Access decisions

| Decision | Broad (not used) | Narrow (this runbook) | Blast radius of broad | Cost of narrow |
|---|---|---|---|---|
| Who is excluded from CA | Named administrators, as the lab did | The two emergency accounts only | Daily-use accounts bypass every policy | None |
| Group type | Ordinary security group | Role-assignable group | A lower-privileged admin could add a member and bypass every policy | Must be set at creation |
| Use | Day-to-day | Emergencies and the quarterly test | Standing Global Administrator in daily use | None |

| Layer | Decision |
|---|---|
| Authentication (AuthN) | FIDO2 security key, phishing-resistant. Cloud-only, on the `onmicrosoft.com` domain, so sign-in does not depend on federation. |
| Identity | `bg-admin-01`, `bg-admin-02`. Owner: IAM (Identity and Access Management) lead. |
| Authorization (AuthZ) | Global Administrator, permanent. These are the only standing Global Administrators in the client build. |

| ID | Accepted risk | Revisit when |
|---|---|---|
| Demo-03 | nonprod only, and only if no FIDO2 keys: the accounts use a long password and an authenticator app | Never accepted for prod |
| Demo-05 | nonprod only: the credentials are not in a PAM solution | Never accepted for prod |

## 5. Parameters

| Parameter | Your value |
|---|---|
| Tenant domain | `<tenant>.onmicrosoft.com` |
| Group object ID | Printed in Step 4. Runbook 08 needs it |

## 6. Steps

### Step 1. Create the two accounts

For `bg-admin-01` and again for `bg-admin-02`:

1. Entra admin center > **Entra ID** > **Users** > **All users** > **New user** > **Create new user**.
2. User principal name: `bg-admin-01` on the `onmicrosoft.com` domain. Display name: `Break Glass 01`.
3. **Next: Assignments** > **Add role** > **Global Administrator** > **Select**.
4. **Review + create**.

- [ ] Done for both.

### Step 2. Register a sign-in method on each

1. Open the user > **Authentication methods** > **Add authentication method** > **Temporary Access Pass**. Create a one-time pass.
2. In a private browser window, sign in as the account with the pass at `https://aka.ms/mysecurityinfo`.
3. **Add sign-in method** > **Security key**, and register the FIDO2 key. Tenants on passkey profiles label the same choice **Passkey**.
4. Delete the Temporary Access Pass.

Keep the two keys in separate places.

- [ ] Done for both.

### Step 3. Create the exclusion group

1. **Entra ID** > **Groups** > **All groups** > **New group**.
2. Group type: **Security**. Name: `bg-ca-exclusion`.
3. **Microsoft Entra roles can be assigned to the group**: **Yes**. Answer **Yes** to the confirmation. This cannot be changed later.
4. Members: the two break-glass accounts only.
5. **Create**.

- [ ] Done.

### Step 4. Read back the group ID and members

In Cloud Shell:

```powershell
$g = Get-AzADGroup -DisplayName 'bg-ca-exclusion'
$g | Select-Object DisplayName, Id
Get-AzADGroupMember -GroupObjectId $g.Id | Select-Object DisplayName, UserPrincipalName
```

**Expected:** one group, two members, both `bg-admin-` accounts on the `onmicrosoft.com` domain.

- [ ] Done. Group ID recorded in Section 5.

### Step 5. Test one sign-in

1. In a private window, sign in to `https://entra.microsoft.com` as `bg-admin-01` with its key.
2. Entra admin center > **Monitoring & health** > **Sign-in logs**. Open that sign-in.
3. On the **Conditional Access** tab, every policy shows **Not applied**, or the list is empty.

- [ ] Done. Date: ________

## 7. Verify

| Check | Pass when |
|---|---|
| Accounts | Two, cloud-only, on `onmicrosoft.com`, Global Administrator |
| Group | Role-assignable, exactly two members |
| Sign-in | Succeeds with no CA policy applied |
| Custody | The credentials can be reached with Okta and Entra sign-in both down |

## 8. Next step

Go to **Runbook 07, GitHub Settings**. Carry each tenant's group object ID to Runbook 08, Step 8.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| No Temporary Access Pass option | Enable it: **Entra ID** > **Authentication methods** > **Policies** > **Temporary Access Pass**. |
| Security key is not offered | Enable **Passkey (FIDO2)** in the same policy list. |
| A CA policy applied to the test sign-in | That policy does not exclude the group. Fix it before any other change. |

## 10. What was checked

From the project and lab documents:

- Account design: cloud-only, permanent Global Administrator, FIDO2, separate custody, alert on any sign-in.
- The lab also put the owner's account in the exclusion group and excluded it by ID in code. This runbook does not.
- Break-glass credentials belong in the PAM solution for the client, with a path into the vault that does not depend on Okta or Entra.

Checked against vendor documentation, second pass, December 8, 2026:

- Click paths for creating a user with a role on the **Assignments** tab, for a Temporary Access Pass, and for registering a key at My Security Info.
- The group option is labelled **Microsoft Entra roles can be assigned to the group**, needs Microsoft Entra ID P1 or P2, and cannot be changed after creation.
- `Get-AzADGroupMember -GroupObjectId`.

## Sources

- Project: `claude/build-by-hand-enterprise-windows.md`, section 4.2; `claude/slide-by-slide-configuration-runbook.md`, section 8.3; `claude/migration-step-runbooks.md`, break-glass note.
- Lab repository: `policy/ca-break-glass.rego`, `docs/runbooks/entra.md`.
- Microsoft Learn: Create a role-assignable group. https://learn.microsoft.com/azure/active-directory/roles/groups-create-eligible
- Microsoft Learn: Configure Temporary Access Pass. https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass
- Microsoft Learn: How to create, invite, and delete users. https://learn.microsoft.com/entra/fundamentals/add-users
- Microsoft Learn: Get-AzADGroupMember. https://learn.microsoft.com/powershell/module/az.resources/get-azadgroupmember

Draft v4, December 8, 2026. Contains no secrets.
