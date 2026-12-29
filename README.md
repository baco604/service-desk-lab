# service-desk-lab: Identity service desk operations in Authentik

Built in a personal lab. This lab works four "I can't log in" tickets in Authentik. They're four different problems, and two of them are traps: one shouldn't be granted at all, and one isn't an authentication problem. Every ticket starts in the **event log**, not with the user's own theory.

Earlier labs: [jml-lab](https://github.com/baco604/jml-lab) · [authentik-mfa-lab](https://github.com/baco604/authentik-mfa-lab) · [sso-lab](https://github.com/baco604/sso-lab) · [rbac-lab](https://github.com/baco604/rbac-lab) · [grafana-oidc-lab](https://github.com/baco604/grafana-oidc-lab)

## The four tickets

| Ticket | What the user said | What it actually was | How I resolved it |
|---|---|---|---|
| 1 | "I forgot my password" | Real password failures on an active account | Set password (no recovery flow on this brand), then verified the login in the log |
| 2 | "I'm locked out" | A **deactivated leaver** from Lab 1, not a lockout | **Not a service desk fix:** escalate to HR and the manager. Reactivated only because Lab 7 needs it |
| 3 | "I lost my phone and can't do MFA" | Unreachable TOTP device | Deleted the old authenticator and re-enrolled a new one. MFA stayed on |
| 4 | "I can't get into WordPress" | **Authorization**, not authentication | Changed the department in OrangeHRM and ran the mover. Didn't edit the group or widen the binding |

**Ticket zero, before any of them:** verify the caller with a callback to the number on file and confirmation through a known channel. Public facts, like anything on a LinkedIn profile, don't count, because that's exactly what help desk social engineers use.

## What I found

### Ticket 2: the log lies by omission

I set a password on the deactivated leaver and logged in with it. The user saw **"Invalid password"** even though the password was right. Then I compared that failed-login event with a genuine wrong-password failure from Ticket 1, field by field, using the raw event data:

| Field | Genuine wrong password (Ticket 1 user) | Correct password, **deactivated** account (Ticket 2 leaver) |
|---|---|---|
| action | `login_failed` | `login_failed` |
| stage | `default-authentication-password` | `default-authentication-password` |
| password | masked | masked |
| anything saying "inactive" | — | **nothing** |

They're identical. If I'd trusted the log, I'd have closed this as a password reset and handed a terminated employee their access back. **The active flag in Directory > Users is the only place that holds the answer.** Authentik also asked me just one question before reactivating: *are you sure?* There was no reason field, no approver and no alert, so the control here is the analyst knowing the request isn't theirs to grant.

### Ticket 4: no authentication failure to find

The user logged in fine and simply had no WordPress tile. A password reset or MFA fix would have changed nothing. The fix was at the source: HR moved them into Group A's department, and `mover.py` added them to `dept-avengers` and removed them from their old group. Group B is still not bound to WordPress, because I moved the person, not the fence.

## Evidence (screenshots from my lab)

Usernames and client IPs are blurred.

**Ticket 1: two failed logins → password set → successful login**
![Ticket 1 log](screenshots/01-ticket1-log-failures-reset-login.png)

**Ticket 2: the leaver's trail.** Bottom to top: deactivated by the Lab 1 leaver on Dec 9 → password set → failed login that looks like a typo → reactivated by the admin (`Model updated`), the change Lab 7 looks for.
![Ticket 2 log](screenshots/02-ticket2-leaver-log-trail.png)

**Ticket 3: one authenticator left, the newly enrolled one** (created, confirmed and used minutes after the old one was deleted)
![Ticket 3 MFA](screenshots/03-ticket3-new-authenticator.png)

**Ticket 4: failed login (a typo while reproducing it), a clean login with no WordPress, then WordPress authorized after the HR move**
![Ticket 4 log](screenshots/04-ticket4-log-login-then-authorized.png)

**Ticket 4: the fix lives in HR.** Sub Unit is set to Group A's department in OrangeHRM.
![OrangeHRM sub unit](screenshots/05-ticket4-orangehrm-subunit.png)

**Ticket 4: WordPress is still bound only to `dept-avengers`.** Group B was never added.
![Bindings](screenshots/06-ticket4-group-b-still-unbound.png)

## How this maps to other platforms (concepts, not hands-on claims)

| What I did in Authentik | Active Directory | Microsoft Entra ID | Okta |
|---|---|---|---|
| Read Events > Logs first | Event IDs 4625 (failed logon) / 4740 (lockout) | Sign-in logs | System Log |
| Password reset (recovery link preferred) | `Set-ADAccountPassword -Reset` | Reset password / SSPR | Reset Password (email link) |
| Deactivated ≠ locked out | Disabled vs locked (`Unlock-ADAccount`) | Block sign-in vs smart lockout | Deactivated/Suspended vs Locked out |
| Delete lost authenticator, re-enroll | n/a (MFA comes from another product) | Require re-register MFA + Revoke sessions, Temporary Access Pass | Reset Authenticators + Clear User Sessions |
| Access fixed at the HR source | Group change via provisioning sync | Dynamic group on department / app assignment | Group rule on department |

See [RUNBOOK.md](RUNBOOK.md) for the triage procedure.
