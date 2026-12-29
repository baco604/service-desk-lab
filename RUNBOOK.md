# RUNBOOK: Identity service desk triage (password, deactivated account, lost MFA device, app access)

**What it does:** Takes any "I can't log in" ticket from the user's description to the actual cause, fixes it at the layer where the cause lives, and says which requests the service desk must not grant.

**When to run it:** Every time a "can't log in" ticket arrives. **Before anything else, verify the caller (Ticket zero):**
1. Call back on the phone number already on file, not the one they're calling from.
2. Confirm a detail only the real employee and HR have, such as their manager confirming the request through a known channel. Don't accept anything an attacker could look up.

A fact from their LinkedIn profile doesn't count: anyone can read it, and help desk social engineering (the Scattered Spider pattern) relies on exactly that kind of public detail. Treat urgency ("my manager is waiting") as a reason to slow down.

**Before you run it:** Read **Events > Logs** for the user first. It tells you what happened: failed login, successful login, model changes, application authorizations. **What it can't tell you:** whether the account is deactivated. A correct password against a disabled account logs as an ordinary `login_failed` at `default-authentication-password` with a masked password, identical to a typo. The active flag in **Directory > Users** is the only place that holds that fact.

**Run order:**
1. **Event log:** is there an authentication failure at all? If the login succeeded, it's not a credential problem. Go to step 4.
2. **Active flag (Directory > Users):** if **Active = No**, stop. That's a deactivation, not a lockout. Don't reset the password and don't re-enable the account. Escalate to HR and the user's manager. (Authentik has no automatic lockout by default, so on this setup "I'm locked out" is never a real lockout.)
3. **MFA devices (Credentials / Tokens > MFA Authenticators):** for a lost device, verify the caller, delete the stale authenticator, end any sessions you can't account for, and have the user re-enroll while you're still on the line. Never exempt them from MFA.
4. **Group membership / application binding:** if they authenticated but can't reach an app, it's authorization. Get the manager's approval, then fix the source: the HR department in OrangeHRM, followed by `mover.py`. Never edit a `dept-` group by hand, and never bind another group to the app.

Check in this order because each step rules out a whole class of fix. A password reset can't fix a deactivated account, an MFA issue or an authorization problem, so it should only ever be the last thing you reach for.

**How you know it worked:**

| Ticket | What the event log shows after the fix |
|---|---|
| 1. Forgot password | `Failed login` x2 → `Password set` → `Login` (the success follows the failures) |
| 2. Deactivated leaver | `Failed login` that looks like a typo. Resolution is an escalation, not a log entry. (For the lab only, the reactivation shows as `Model updated` by the admin, and Lab 7 goes looking for it.) |
| 3. Lost MFA device | Old TOTP device `Model deleted` by the admin → new TOTP device `Model created` by the user → later login challenged against the new device |
| 4. Can't reach WordPress | `Login` with no failure (authentication was fine) → the mover updates the `dept-` groups → `Application authorized: WordPress` |

**If it goes wrong:**
- **You reactivated the wrong account:** open it in Directory > Users and click **Deactivate**. Don't re-run `leaver.py`. It would also switch off the Lab 1 leaver that was reactivated on purpose, and Lab 7 needs that account active. Nothing is lost: deactivated accounts aren't deleted.
- **The password reset had no effect:** the account is deactivated. Check the active flag before touching any credential.
- **No MFA prompt after deleting the device:** check `default-authentication-mfa-validation`. *Not configured action* must be **Force the user to configure an authenticator**.
- **Group fixed but no WordPress tile:** Authentik caches each user's tile list. Open the group, click Edit and save it unchanged, then reload. The access itself already works.
- **A recovery link isn't available:** this brand has no recovery flow, so use Set password and treat it as second-best. In production, send an **Email recovery link** to the address on file, so the analyst never knows the user's password.
