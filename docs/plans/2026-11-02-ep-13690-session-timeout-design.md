# EP-13690 — Extend the login session from 30 minutes to 4 hours

- **Story:** EP-13690 — *SEAS - Systém - Predĺženie platnosti prihlasovacej relácie z 30 minút na min. 4 hodiny*
- **Dev Sub-task:** EP-13694
- **Test Sub-task:** EP-13695
- **Epic:** EP-11898 (SEAS - SLA_26)

The Dev and Test sub-task titles say "min. 8 hodín", the Story says 4 hours throughout. The
Story is the source of truth: **4 hours**. The sub-task titles are to be corrected in Jira.

## Problem

A user who does nothing for 30 minutes is logged out and loses unsaved work. The login
session should survive a normal working day of idle time.

The only setting is `<session-timeout>30</session-timeout>` in
`src/main/webapp/WEB-INF/web.xml` — minutes since the last request. `jboss-web.xml` does not
override it, and the value in `web.xml` takes precedence over the WildFly default. The client
has no timeout logic of its own.

## Changes

`web.xml`: `session-timeout` from `30` to `240`.

That is the whole change. After expiry the behaviour stays as it is today — the next action
finds the session gone and the user is sent back to the login page.

## Assumptions (open points in the ticket)

- **Idle timeout, not absolute lifetime.** The 4 hours count from the user's last action.
- **Fixed value.** Not configurable in *Nastavenia systému*.
- **Same for every role.**

The security impact of a longer session on an unattended machine is the client's decision and
does not change the code.

## Observation

`header.js` polls the unread-message count every 5 minutes through an authenticated REST call.
That counts as activity, so a browser tab left open already keeps the session alive. The
logouts users meet are most likely closed or suspended machines, which this change covers.

## Not changed

The client, login, logout and the SAML / OIDC flows.

## Verification

The 4-hour wait cannot reasonably be tested by hand, so:

1. Confirm the deployed `web.xml` carries `240`.
2. Log in, work, log out manually, log in again — all work as before.
3. Optional, locally: with a temporary 1-minute value, confirm that expiry still redirects to
   the login page. Restore `240` afterwards.
