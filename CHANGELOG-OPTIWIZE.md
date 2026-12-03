# CHANGELOG

All notable changes to this module will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Types of changes

`Added` for new features.
`Changed` for changes in existing functionality.
`Deprecated` for soon-to-be removed features.
`Removed` for now removed features.
`Fixed` for any bug fixes.
`Security` in case of vulnerabilities.

---

### [2.92.0] - 2026-12-01

#### Added

- **Restore from backup** — Restore an archived backup onto a device from the panel, as a configuration restore or a binary clone, with compatibility checks and confirmation.
- **Restore during onboarding** — The provisioner wizard can onboard a neighbour from another device's backup instead of a template, and reports whether the import worked.
- **Backup fleet health** — The Backups page shows every device's backup state and attempt history, flags unhealthy ones and, for super-admins, covers all customers at once.
- **Stale backup alerts** — Devices with no recent successful backup, or none at all, raise a notification in the bell.
- **GFS retention** — Backup retention keeps the latest, weekly, monthly and yearly copies, set for the platform and per customer, with a preview before saving.
- **NO MAC download** — Backups of .rsc exports offer a download without the router's hardware MAC addresses, ready to import on another device.
- **Model and version matrix** — A dashboard card crosses device model with RouterOS version, colours each cell by its worst CVE and opens the matching device list.
- **Not provisioned card** — The dashboard counts not provisioned devices next to online and offline ones.
- **Session limits** — Per customer, admins set a maximum session length and an inactivity timeout; an installation can also end sessions when the browser closes.
- **Favourite templates** — Star templates once and every user of the customer sees the stars, with a favourites filter in the list and pickers.
- **Onboarding date sort** — The device list gains a sortable Onboarding column; devices without a recorded date show a dash and sort last.
- **Admin password set** — Admins can set another user's password from the edit user page.
- **User lookup API** — API keys can look up a user by e-mail and create users, for automatic subscription activation.
- **keepDeviceReachable update** — A community template updates the reachability script of RouterOS 7 devices onboarded before 2.92, ending the deprecation warning they log at boot.

#### Security

- **Session revalidation** — Every request checks that the account still exists and keeps its role, so a deleted or demoted user loses access at once.
- **User edit hardening** — Tenant admins can no longer promote themselves or edit users of another tenant.
- **API key limits** — API keys can manage backup retention and set passwords, but can never touch a super-admin's login.
- **CVE report export** — The PDF export of the CVE report escapes device and CVE text, closing a stored script injection.
- **SD-WAN force flag** — The force deploy value can no longer inject commands into the router's SD-WAN script.
- **Zabbix upload filter** — The /monitoring and /zabbix paths refuse multipart and large uploads, and the separate Zabbix hostname is gone.

#### Changed

- **Backup quarantine** — Files outside the retention policy are quarantined and deleted after a grace period, no longer at once.
- **Backup list loading** — The per-customer backup list reads the attempt history instead of querying storage for every device.
- **Role denial status** — A user without the required role gets a 403 "not authorized" answer instead of being treated as a logged out session.
- **Template listing API** — GET /admin/templates takes an optional customer_id, and each row says whether the template is a favourite.
- **SD-WAN WireGuard gate** — RouterOS 7 deploys wait for the concentrator's WireGuard peers; a stalled sync blocks peer changes and raises an alarm.

#### Fixed

- **Permission group change** — Assigning a permission group to a user who already has one updates it instead of failing; it applies at the next login.
- **Shield check** — The SD-WAN wizards explain when Shield cannot be activated instead of logging the user out, and check the right SD-WAN type.
- **SD-WAN blocked deploys** — The panel says why a deploy is refused, and Force Redeploy now actually forces it.
- **Dashboard device counts** — Online and offline cards match the device list their links open.
- **Device selection** — "Select all filtered" selects exactly the filtered devices, and devices ticked by hand no longer lose their selection within a minute.
- **Device list paging** — Paging no longer shows a device twice or skips one when sorting by a column with repeated values.
- **User management** — Forgot password finds the account by username or contact e-mail, editing one field keeps the others, and a taken username is explained.
- **Permissions and marketplace** — The permissions page names every DNS filter, IP threat filter and licence action, and the marketplace hides cards the user cannot open.
- **Edit pages on reload** — Customer and user edit pages keep their data after a reload or a pasted link.
- **Missing backup download** — Downloading a backup that no longer exists answers "not found" instead of a server error.
- **RouterOS 7.24 keyword** — Onboarding no longer prints a deprecation warning on RouterOS 7.24, and the service allow-list keeps working once the old keyword goes.
- **RouterOS 7.25 onboarding** — Onboarding a device or a provisioner on RouterOS 7.25 no longer stops while an SSH or API session is open on it.
- **Audit log batches** — One invalid audit entry no longer discards the whole batch, and binary bodies are stored as a placeholder.
- **Audit log disk use** — The audit log takes much less disk space, and space freed by the archive is reused.
- **OpenVPN repairs** — The VPN address repair and the closing of a router's old session after a WAN change now work on Kubernetes and busy servers.
- **WAN failover timeout** — Applying the failover with silent PPPoE probes completes with those lines down, instead of running out of time and rebooting the router.
- **DNS filter on-premise** — The DNS filter listens on the installation's management VPN address, and the local resolver no longer restart-loops after a crash.

---

### [2.91.10] - 2026-11-24

Hotfix release.

#### Added

- **WAN failover in Usage** — Licenses and Statistics show WAN failover quantity and use, and the licence form sets it.

#### Changed

- **WAN failover quota** — Activating WAN failover on one device more than the licence allows is refused, as for DNS filter and IP threat filter.

#### Fixed

- **Licence save** — Saving a licence keeps the quotas the form does not show and reports a failed save; the usage CSV survives commas in names.

#### Removed

- **FlashStart content filtering** — The discontinued FlashStart service is gone from Statistics, Licenses, Marketplace and Dashboard.

---

### [2.91.9] - 2026-11-23

Hotfix release.

#### Fixed

- **Billing data on Supabase** — DNS filter, IP threat filter, WAN failover and the Core / Core Plus plan now reach the central billing data too.
- **Usage report to the central** — The hourly report to the OptiWize Central Server counts WAN failover, and no longer leaves out devices that never connected.

---

### [2.91.8] - 2026-11-18

Hotfix release.

#### Added

- **WAN failover reply routing** — The router answers from the WAN each connection came in on: every public address stays reachable while another line is active.

#### Fixed

- **WAN failover preflight** — A customer's own reply routing no longer blocks the activation: only an output rule that can divert the failover probe does.
- **WAN failover on PPPoE** — Lines are re-dialed one at a time, so applying, re-applying or removing the failover never leaves the router without internet.
- **Management after a WAN change** — A router that reconnects to another OpenVPN instance is reachable at once, instead of losing management for minutes.

---

### [2.91.7] - 2026-11-16

Hotfix release.

#### Fixed

- **Stuck ConfGuard checks** — A router that stops answering no longer blocks ConfGuard: the job fails within its deadline, and devices left checking resume on their own.
- **Backups** — A silent router no longer holds a backup slot for ever, and a backup still running is never started a second time.
- **Provisioning jobs** — A script on a router slow to answer is no longer marked failed while it is still running, and its result is recorded.

---

### [2.91.6] - 2026-11-11

Hotfix release.

#### Fixed

- **Password reset link** — A reset link lasts one hour on every installation: west of UTC it was already expired, east of UTC it lasted longer.

---

### [2.91.5] - 2026-11-10

Hotfix release.

#### Fixed

- **Forced device delete** — FORCE removes a device whose router does not answer at once, instead of failing with a generic error and leaving the device listed.

#### Changed

- **Router check before delete** — The panel checks the router first: an unreachable one, or a device waiting for onboarding, leaves the dashboard only, as the confirmation says.
- **Delete messages** — The panel says when the router was not touched, explains a device busy with another change, and a device deleted or moved meanwhile.
- **One selected device** — Deleting a selection of one device works as the row's Delete; the bulk confirmation says the routers are not touched.

---

### [2.91.4] - 2026-11-10

Hotfix release.

#### Fixed

- **Custom SSH port** — The mass import reachability check uses each row's SSH port instead of always trying port 22.
- **Daily recheck** — CSV lines rejected at upload stay in error instead of being requeued and onboarded without backup and monitoring.
- **Device-mode home** — A router in device-mode home goes to error with a note asking to switch to advanced, instead of going on to onboarding.
- **SSH drop during onboarding** — A router that stops answering over SSH during onboarding fails on its own, instead of failing every onboarding running at that moment.
- **Onboarding error note** — The note of a failed onboarding shows only the fields it has, without empty VPN labels.
- **Onboarding download** — A router that cannot download the onboarding script stops with the reason, instead of "Cannot open import file" or a false home mode warning.
- **Mass import notes** — Onboarding errors are written in English, and VPN counts appear only when the VPN was checked.

---

### [2.91.3] - 2026-10-29

Hotfix release.

#### Security

- **User management** — Tenant admins can no longer edit other tenants' users; changing a user's role or customer, or removing them from user management, logs them out.
- **Policy groups** — Tenant admins can no longer edit or delete system groups, other tenants' groups or their own assignment; changing a user's group logs them out.
- **Password reset** — The reset link uses only the platform domain or the user's own tenant domain, and a reset closes every open session.

#### Added

- **Mass import notes** — The mass import CSV accepts an optional `note` column, copied into the notes of each device it onboards.
- **Services at onboarding** — Two optional CSV columns, `backup` and `monitoring`, turn those services on for each device the mass import creates.
- **SD-WAN filter** — The advanced device filter selects devices with or without an active SD-WAN.
- **Template description** — Job creation and quick launch show the description of the selected template.
- **DNS filter exemptions** — Per device, exempt hosts skip the DNS content filter and DNS traffic to the customer's own resolvers is no longer redirected.

#### Changed

- **Admin role changes** — A tenant admin can promote and demote users of their own tenant, never their own role or a super-admin.

#### Fixed

- **Device delete** — A device whose router still runs the DNS content filter cannot be deleted, nor can its customer or tenant, until the filter is removed.
- **Unresponsive routers** — Monitoring activation, SLA runs and job pushes give up on a router that stops answering instead of hanging until a restart.
- **Mass import onboarding** — Router names are read whole, a failed onboarding removes only the device it created, and the SSH check survives dropped connections.
- **Bulk selection filters** — "Select all filtered" for jobs and bulk actions keeps every filter of the device list, tenant included.
- **Tenant updates** — `PUT /tenants/{id}` changes only the fields it receives: absent or empty fields keep their value.
- **Device list labels** — The notes filter is translated, and a language change also updates the device table's search fields.
- **Policy group change** — Changing the policy group of an existing user saves without the "already assigned" error.
- **Permission refusals** — A refused permission change shows its message and no longer closes the session.
- **User policy page** — Saving a user's group from the User policy page works again, and clicking a group's name in the user form keeps it selected.
- **Session refresh** — A database hiccup during a session refresh no longer logs the user out, and permission changes apply within 15 minutes.

---

### [2.91.2] - 2026-10-27

Hotfix release.

#### Changed

- **API keys** — Users, policies, permissions, CVE lists, announcements and changelog administration accept an API key; a key alone can never create or open a super-admin login.

---

### [2.91.1] - 2026-10-23

Hotfix release.

#### Changed

- **WAN Failover dynamic routing** — Routers with OSPF, BGP, customer routing tables or recursive defaults can activate WAN Failover; a super-admin confirms what interacts with it.
- **SD-WAN legacy wizards** — The broken edit wizards for contracts without a device are gone; the panel says such a contract cannot be edited.

#### Fixed

- **SD-WAN saves** — Saving an SD-WAN or Lite configuration no longer recreates its tunnels, keeps the deploy settings and redeploys the router only when needed.
- **Concentrator sync** — A concentrator that stops taking changes is noticed, and the router deploy waits for it instead of breaking the tunnels.
- **SD-WAN concurrent changes** — One change per contract runs at a time; add-ip, remove-ip and close router deploys no longer half-apply or fail.
- **SD-WAN API answers** — Create without a device, add-ip, remove-ip and device delete give one clear answer instead of crashing or a false success.
- **Device move** — Backups, Confguard and supout files follow a device to its new customer, also when the move is refused or a job is running.
- **WAN Failover callbacks** — Simultaneous callbacks from one router are all accepted and handled in one pass, also across an API restart.
- **WAN Failover notifications** — Notifications go out after the router's callback is answered, so slow mail no longer logs a failure on the router.
- **Confguard busy devices** — An action on a device busy with a job or a move says so instead of being silently skipped.
- **IP Threat Filter activation** — A device whose activation failed on the router turns to error and is retried, instead of staying pending.

---

### [2.91.0] - 2026-10-14

#### Added

- **SLA reports** — Downtime, availability and breaches of a 75-100% target per device and fleet, for periods up to a year, with honest data coverage (Core Plus).
- **Availability recorder** — The new sla-worker service records the outages of monitored devices from Zabbix, with up to a year of history.
- **Availability timeline** — The device page shows downs, their cause, restarts and unmeasured time over any range up to 92 days.
- **Business hours** — Policies on their own local clock add a business hours figure next to the round the clock one.
- **Saved reports** — Daily, weekly or monthly reports run by themselves at a local time and catch up after an outage.
- **PDF, email and archive** — Every report gets a PDF under the tenant's brand in four languages, emailed with a private 30 day link and archived.
- **Device logbook** — Customers note provider faults, works and outages next to the downs they explain; no figure ever changes.
- **Unmonitored devices** — SLA pages mark devices without monitoring and say whether a report still uses data collected before.
- **WAN section** — Reports show each uplink's faults, availability, traffic and, where the probe is on, loss, delay and jitter; never device downtime.

#### Fixed

- **Audit log batches** — A binary or truncated request body no longer makes the audit log lose a batch of rows.

---

### [2.90.2] - 2026-10-09

Hotfix release.

#### Fixed

- **WAN Failover wizard** — Step 1 names what blocks the device, such as an unmanaged routing table, instead of always blaming the RouterOS version.

---

### [2.90.1] - 2026-10-07

Hotfix release.

#### Added

- **Forced WAN Failover** — A super-admin can force a WAN Failover slot through the API when the live scan cannot certify it, as on MikroCloud routers.
- **Manual override notice** — A forced activation shows a read-only notice in the panel and stays editable, reorderable and removable from the web.
- **WAN Failover diagnosis** — The candidates API can list every interface with the reason it is not offered.

#### Fixed

- **On-premise backups** — On stacks with the bundled S3 storage, the backup scrubber no longer deletes the backups of other devices.
- **Device file operations** — Moving or renaming a device and the Confguard and supout clean-ups touch only that device's and that customer's files.
- **WAN Failover callbacks** — Routers no longer log "WANn callback failed" right after a WAN Failover activation.

---

### [2.90.0] - 2026-09-17

#### Added

- **WAN Failover** — Activate it from a wizard, follow live status with per-WAN traffic and events, and get failover and failback alerts.
- **PPPoE subscribers** — Every device gets a tab listing its subscribers, connected and not, with address, uptime and profile.
- **Cross-region login** — Multi-region installations resolve which regional instance holds an account, so users no longer have to pick their own region.

#### Security

- **Internal API gate** — An internal gate that opened to anyone when its token was left unset now refuses by default.

#### Changed

- **RouterOS accounts tab** — The tab listing the router's system accounts is renamed to say so, instead of promising subscribers it never showed.
- **WinBox 4.4 and 3.43** — The in-browser WinBox is updated, and opens in the light or dark theme chosen in the panel.

#### Fixed

- **Monitoring opt-out** — Turning off monitoring alerts silences every subscription of that user, not one, and drifted subscriptions are repaired once.
- **VPN addresses** — A connected device no longer loses its VPN address to a stale session, and an address already lost comes back within a minute.
- **Canary rollouts** — Staged rollouts start when scheduled, advance in order, and honour a configurable nightly maintenance window instead of skipping stages.
- **CVE exposure** — Devices are no longer reported vulnerable to CVEs the release they run already fixes, and real vulnerabilities stopped being hidden.
- **Upgrade target** — The release a device is told to install is the one on its own RouterOS branch, never a major migration presented as a security patch.
- **Notification position** — Panel notifications appear where they belong across the interface.
- **Unreachable VPN devices** — A device connected over OpenVPN but unreachable has its route repaired within a minute, and a replaced session can no longer delete it.
- **DNS filter lockout** — A device with content filtering enabled keeps resolving its own management tunnel endpoint, so a brief outage no longer locks it out permanently.
- **Blocklist warm-up** — The filtering resolver retries a failed first warm pass within seconds instead of six hours, and reports ready only once every list is on disk.

---

### [2.89.1] - 2026-09-03

#### Fixed

- **Configuration comparison no longer hangs on large configurations** — both compare
  pages and the single-backup viewer move to Monaco Editor, with its native find and
  a gzip-compressed diff response.
- **ConfGuard compare folds what is not drift** — platform-written commands, blank
  lines, comments and the self-changing export header collapse into expandable
  blocks. Nothing is deleted; unified mode still diffs the header.
- **"Differences Only" is back on both compare pages** — a toggle that collapses
  every stretch more than three lines away from a real difference.
- **IP Threat Filter updates converge again** — past a set number of removals
  the server sends a full list snapshot instead of a per-address diff:
  hours become about 43 seconds.
- **An interrupted update no longer leaves a device behind** — progress is recorded
  after each list, the re-entrancy guard reads the job table instead of a stale flag,
  and a list that could not be dropped reports as pending removal.
- **Backups no longer stop silently on large configurations** — the on-device ramdisk
  goes from a fixed 5 MB to at most 16 MB, sized to what the device can afford rather
  than pinned at the ceiling, which used to crash memory-tight routers.
- **Flash is always the fallback** — at every failure point, for backups and ConfGuard
  exports alike; ConfGuard's sized-ramdisk boundary drops from RouterOS 7.8 to 7.7.
- **The DoH/DoT list no longer takes DNS down with it** — a blocklist now carries an
  enforcement profile beside its content: this one drops ports 443 and 853 only,
  leaving plain DNS on 53 alone.
- **DNS filter: the anti-bypass covers the transports it claimed to** — port 853
  towards any destination and 443 towards known DoH servers, on TCP and UDP,
  forwarded and router-originated. HTTP/3 and QUIC used to walk past.
- **"Sync now" on a device that is already healthy** — the action appears whenever a
  list is actually missing (`7/8`) and disappears at `8/8`, instead of forcing a fake
  policy edit.

---

### [2.89.0] - 2026-09-01

#### Security

- **Assigning permissions can no longer grant more than you have** — refusals with `403 PERMISSION_AMPLIFICATION`; system/global/other-tenant policy groups untouchable by non super-admins; the panel offers only grantable groups.
- **42 marketplace-module routes now check the actual permission** — SD-WAN 2.0, Elastic IP, Content Filtering, UAnia Shield, Marketplace requests.
- **A non super-admin can no longer edit or delete a super-admin, nor change roles** — an admin saving a super-admin's form used to demote them silently.
- **Admins could reach customers of other tenants** — ownership is now verified for real; system-customer writes (mutating GETs included) are super-admin only.
- **Elastic IP release enforces ownership inside the write, and is audited**.
- **Deleting a device removes all platform scripts from the router** — `oobPoll` no longer survives with its OOB token in clear text.

#### Added

- **DNS Content Filtering** — self-hosted DNS filtering: category blocklists (HaGeZi/UT1/Aegis), per-application blocking via Netify, SafeSearch, custom allow/block domains, automatic CPE provisioning, per-customer fail-closed/fail-open posture.
- **IP Threat Filter** — threat-IP blocklists with policy groups, custom per-customer lists, self-healing pull-based delivery and a server-side provisioning watchdog.
- **Central license enforcement** — fail-closed license client with hard login block, transactional device caps.
- **CVE central mirror + Stats V3** — signed central `cve:mikrotik` feed instead of local scraping.
- **Signed-feed freshness & anti-rollback** — expired or rolled-back feed manifests refused, fail-static.
- **Billing counters and licence quotas for the two new services**.
- **Theme switch in the top bar**.

#### Changed

- **Licence quantities: unlimited is empty, `0` denies** — existing licence limits remain unchanged on upgrade.
- **Marketplace Elastic IP action renamed "Unassign"** — it never deleted anything.
- **Login sessions move to a `session:` Redis namespace** — everyone is signed out once at first start.

#### Fixed

- **ConfGuard stops reporting drift nobody caused** — orchestrator-churned commands excluded, wrapping-independent checksums; RouterOS 7.0–7.7 supported via flash fallback; golden exports no longer abandoned in S3.
- **The nightly database backup produces a dump that restores** — CRLF corruption, masked failures, wrong container name, dead cron fragments.
- **One password rule, everywhere** — single server-enforced policy (10–72 chars, upper+lower+digit), `400 WEAK_PASSWORD`; a too-long password can no longer brick the account.
- **An expired session returns you to the login page** — no more blank panel.
- **Dark/light theme readability pass** and the device-map popup opens the device detail page.
- **Elastic IP refusals are readable and the pool is IPv4-only** — translated 409/400 instead of raw 500s.
- **A brand-new installation no longer deadlocks at first start** — the database crash-looped while a dependent service waited for it to be stable; every region built so far hit it silently.
- **Fresh installs no longer crash-loop on the automator API key** — the automator API key now resolves the administrator by username instead of a hardcoded id, and the workflow import retries on every boot.
- **New tenants get the installation's own domain** — a new tenant's domain defaults to the installation's own instead of the hardcoded EU value; existing rows untouched.

---

### [2.88.3] - 2026-08-31

#### Fixed

- **The login page follows the browser language** — On first contact the panel picks the interface language from `navigator.languages`, matched against the languages it ships (English, Italian, Spanish, Indonesian), falling back to English. The compiled-in default moves from `it` to `en` (`VUE_APP_I18N_LOCALE` still only seeds the pre-store default). The Indonesian translation had been shipping since 2.85.0; the login page simply never used it.
- **Visitors who never chose a language are healed too** — Earlier releases persisted the Italian default to localStorage on first load, so every past visitor carries a stored `it` they never chose. A stored locale is now honoured only when set by an explicit user action (`localeSource: "user"`); anything else is re-detected from the browser at every visit.

#### Added

- **Language selector on the login page** — A switcher in the top-right corner of the pre-login layout (login, forgot-password, SSO pages), with the same languages as the one inside the panel. A language picked here is remembered on that browser and survives the login.

### [2.88.2] - 2026-08-19

#### Fixed

- **SD-WAN tunnels stopped establishing on CPEs running RouterOS 7.24** — RouterOS 7.24 reworked WireGuard: with `allowed-address=0.0.0.0/0` alone the peer no longer picks up traffic destined to the concentrator point-to-point address, so the CPE answered `host unreachable` from its own tunnel address and never started the handshake (`rx=0 tx=0`, empty `current-endpoint-address`). The SD-WAN service was entirely down on every CPE already on 7.24, and every CPE on an earlier release broke the moment it was upgraded. The deploy scripts now prepend the explicit `/32` of the concentrator point-to-point address to `0.0.0.0/0`, and the tunnels come up in about four seconds. `0.0.0.0/0` is kept: with the `/32` alone the tunnels establish but data traffic stays blocked. Backward compatible, verified on 7.21 and 7.22.
- **A device repaired by hand stayed repaired only until the next deploy** — every deploy rewrote the peers with the faulty value and put the tunnels back down. It no longer does. A CPE picks the fix up at its next SD-WAN deploy: this release removes the cause, it does not on its own repair a device that is already down.
- **The failure was silent** — no alarm told it apart from a line fault, so the customer noticed before we did.

### [2.88.1] - 2026-08-16

#### Fixed

- **Password reset from the email link was failing for everyone** — Following the "forgot password" link and confirming a new password answered `Invalid or expired token` and left the old password in place, on every instance. The token was never the cause: the reset rewrote the whole user profile to change one field, the theme preference travelled through it empty, `users_theme_preference_check` refused the write, and the endpoint reported that failure as a bad token. The reset now updates the password alone. Regression present since 2.87.0, the release that introduced the theme preference.
- **The reset link survives a server-side failure** — The token is consumed only after the new password has been stored, so a failed attempt can be retried with the same link. An already used link keeps being refused.
- **A reset that worked is no longer reported as failed** — A failure to delete the used token, after the password had been stored, told the user the reset had failed while it had succeeded.
- **A failed reset says what went wrong** — An unknown, used or expired token is a `400` carrying `error_code: INVALID_RESET_TOKEN`; a rejected password a `400` with `WEAK_PASSWORD`; anything failing server-side a `500` with the reason logged, instead of a `400` blaming the token. The reset page picks its message from that code, in all four interface languages, and the previously untranslated `forgotPassword.invalidToken` key now has text.
- **The theme chosen by the user survives a password reset.**

---

### [2.88.0] - 2026-08-04

#### Security

- **Session-bound device access** — Console (CLI), Winbox (GUI) and Troubleshooting no longer carry the access credential in the link: the panel mints a short-lived, single-use ticket and the target service authorizes it against the logged-in session, so a copied URL cannot be reopened, shared or used from another browser.
- **Device-access authorization hardened** — Ownership and per-user device-access permission are revalidated when the ticket is redeemed, not only when it is issued, so a revoked user loses access immediately.
- **Rate-limited access-link minting** — Ticket generation is throttled per client.
- **Whitelabel SSO gate** — The SSO provider list and login redirect are served only on the canonical host (the host of `SSO_BASE_URL`), so customers on their own domain no longer see the operator's Google/Microsoft buttons.
- **Log injection prevention on SSO login** — The `provider` path parameter is sanitised before logging.

#### Changed

- **Access-token lifetime is now 15 minutes** — `ACCESS_TOKEN_DURATION` is read as minutes, so the shipped `900` meant 15 hours; templates now set `15`. Refresh-token lifetime unchanged, sessions continue via silent refresh.
- **Isolated Winbox session per browser tab** — Concurrent Winbox tabs no longer interfere; live tab sessions are bounded by the new optional `WEBWINBOX_MAX_WEB_SESSIONS`.
- **Winbox session resolution capped at 3840x2160** — Previously clamped only from below, so it followed whatever size the client requested.
- **Compressed database backups** — `cron_db_backup.sh` pipes `pg_dumpall` through `pigz -p 4` (fallback `gzip`), producing `*-dbbackup.sql.gz`.
- **Release announcements expire after 2 weeks** — Inserted with `end_time = start_time + 14 days` instead of no expiry. Announcements from earlier releases, which never expired, are closed by migration `189`; announcements created from the admin UI are not touched.

#### Fixed

- **Winbox stops starting after a few dozen sessions** — Each closed session leaked SysV shared-memory segments; after ~50-66 opens the container exhausted `kernel.shmmni` and every new session failed with "x11vnc is not accepting connections yet". Segments are now released on close and a background sweep reclaims what a hard kill leaves behind.
- **Winbox session shutdown killed no process** — With more than one screen-sharing process on a slot the kill command was malformed, leaving the slot occupied.
- **Winbox start failures were invisible** — The reason reported on exit is logged instead of discarded, and the logged retry count matches the attempts actually made.
- **Spurious logouts under concurrent requests** — The web panel shares a single token refresh across simultaneous calls (e.g. Troubleshooting "Run All").
- **Console service startup** — `webssh` starts reliably and answers `503` when its database backend is unreachable, instead of a misleading authorization error.
- **Light theme readability** — Login card and Device Detail shell corrected in light mode.

---

### [2.87.0] - 2026-07-22

#### Added

- **Device Detail hub** — One consolidated page per device: info, live telemetry, monitoring charts (1h/6h/24h/7-day, fullscreen), live MikroTik system info (resources, interfaces, DHCP leases, users), device logs, CVE exposure, ConfGuard drift, plus quick access to OOB, troubleshooting and job history.
- **Light / dark theme** — Profile appearance preference (System, Light, Dark) applied across the whole web panel.
- **Welcome tour** — Guided first-login tour of the main areas, replayable from the profile.
- **Single sign-on** — Sign in with Google, Microsoft or GitHub (per-user opt-in) in addition to local username + password.
- **Acknowledge all announcements** — Confirm all pending announcements at once (`POST /announcements/ack-all`).
- **New interface languages** — Spanish (ES) and Bahasa Indonesia (ID).

#### Changed

- **Add Device** — Template tab removed; the device is validated and created directly from the main form.

#### Fixed

- **SDWAN route-flap "no such item"** — `sdwan-wimi` and `sdwan-check-tunX` resolve routes by stable selector at action time, eliminating the unhandled exception and the stale-lock "failsafe triggered" messages.
- **New template missing from Quick Launch** — Template CRUD now invalidates the session cache so the Quick Launch dropdown updates immediately, no reload.
- **ConfGuard actions on small viewports** — Restore/Diff/History and other actions stay accessible; full text labels shown.
- **Multiple device groups** — Shown as distinct badges instead of a single comma-joined element.
- **Cross-locale cleanup** — Removed a duplicate key, closed unbalanced HTML tags, fixed broken Google Authenticator URLs, restored placeholder parity across `en`/`it`/`id`/`es`.

#### Security

- **SDWAN log ingest authenticated** — `POST /customers/:customerID/sdwan/log/:contractID` now authenticates devices with their per-device OOB token bound to the contract; body capped at 64 KiB, max 200 entries per POST. Closes an unauthenticated cross-tenant write / IDOR and an unbounded-body DoS.

---

### [2.86.0] - 2026-06-17

#### Added

- **Public changelog page** — Redesigned `/changelog`: sticky year/version rail with scroll-spy, live search, tag filters, light/dark theme, per-release image lightbox.
- **Release newsletter** — Profile opt-in email subscription (IT/EN) and a super-admin admin panel to preview, send and track per-release newsletters; brandable (branded/whitelabel) email with optional per-release CTA.
- **Audit log (NIS2)** — Full audit trail of every API request with 24-month retention, semantic actions, role-scoped consultation page, filters, activity heat graph, stats and CSV export; tiered postgres/S3 storage with tamper-evident manifests.
- **Granular dashboard permissions** — Per-box permissions for the Platform Overview and Tenant Overview sections.
- **Supout ZIP download** — Download all artifacts of a Supout acquisition as a single ZIP.

#### Changed

- **Logout clears permissions** — User permissions are wiped from memory at logout.

#### Fixed

- **Login blocked on misconfigured permissions** — Admin dashboard sections now require both the role and the permission, so a misconfiguration no longer cascades into token refreshes that lock the user out.
- **Permission check false positives** — UI permission check is now an exact match instead of a substring match.
- **Supout single-artifact download (401)** — Single-artifact download now uses an authenticated request.
- **Profile subscription identity** — A profile subscription is keyed by user, so changing the contact email updates the existing row instead of duplicating it.
- **Missing translations** — Added IT/EN strings for the dashboard insights "no data" message and the `view_all_customers` / `profile_changelog_subscription` permission labels.

---

### [2.85.0] - 2026-06-08

#### Added

- **Fuzzy device search by name** — Searching devices by name is now a true server-side fuzzy search (typo-tolerant), with a dedicated "Device ID" box for exact lookups by ID. Wrap a name in double quotes for an exact, case-insensitive match.

#### Changed

- **Dedicated permission for the all-customers toggle** — The "show devices of all customers" toggle on the devices page is now controlled by a dedicated `device:view_all_customers` permission instead of a hardcoded role check. Granted by default to super-admins and admins; revocable per policy group.
- **Elastic IP — cascading (faceted) filters** — Selecting a filter narrows the other dropdowns to consistent values and clears selections that are no longer valid, on both the admin Elastic IP view and the customer Marketplace → Elastic IP page.

#### Fixed

- **Marketplace — request modal dropdown** — The options dropdown in the Professional Services / Training request modal now displays its entries correctly.
- **Policies / User Policies — pagination layout** — The pagination controls are now rendered correctly below the table instead of being displaced to the right of it.
- **Elastic IP Manager — availability** — An IP released by the SDWAN but still reserved to a customer is no longer shown as "Free"; it now gets a dedicated "Reserved (unused)" badge.

#### Security

- **WebSSH / WebWinbox access hardening** — Authenticated WebSocket sessions, `HttpOnly`/`Secure`/`SameSite=Strict` cookies, no anonymous SSH/VNC proxying; the SSH target is resolved from the database by `device_id` (no client-supplied host/credentials).
- **SeaweedFS S3 bound to loopback** — The S3 API (port 8333) is now published only on `127.0.0.1`, not on all host interfaces.
- **Admin dashboard off plain-HTTP entrypoint** — The admin SPA is no longer served on the 8090 `direct` entrypoint; it is reachable only via HTTPS on 443.

---

### [2.84.1] - 2026-06-03

#### Fixed

- **Backup retention now keeps the most recent backups** — Daily backup retention ranks backups by the real backup date (parsed from the file name) instead of the S3 upload time. After a bulk migration all upload times collapse into a single window, so the previous criterion could keep arbitrary backups and delete the genuinely recent ones. Recent daily backups are now reliably preserved per device and per type.
- **Stricter backup cleanup on the device flash** — Orphan-file cleanup on the device flash root now matches only files generated by the system; it no longer deletes any of your own files that happen to start with `export-` or `backup-`.
- **Whitelabel-friendly backup file names** — Generated backup file names no longer carry the `optiwize-` prefix (now `export-` / `backup-`), so the on-device file names are vendor-neutral. Legacy `optiwize-` files already on the flash are still recognised by the cleanup.

#### Changed

- **Backup S3 migration script** — The migration script now tags objects with the real backup date instead of the file copy time, and adds a `--wipe-active` flag to safely empty the active backup folder before a clean re-upload.

---

### [2.84.0] - 2026-06-01

#### Changed

- **Faster first load for the web panel** — Static assets are now gzip-compressed and the content-hashed JS/CSS/font/image files are cached for a year (`immutable`), while `index.html` stays `no-cache`. On a cold cache the first-load transfer drops by roughly 75%. The production bundle is also lighter: source maps are no longer shipped and unused Moment.js locales are stripped.
- **On-premise: CORE PLUS plan gate now applies to super-admins** — On on-premise installations a super-admin is now subject to the CORE PLUS plan of the customer they are operating on (locks PLUS features for CORE customers, restores them for CORE PLUS). On cloud, super-admins keep full PLUS access as before.

#### Fixed

- **CORE / CORE PLUS per-plan device caps (Unlimited vs zero)** — Flagging a plan as *Unlimited* now correctly resets its cap to unlimited on save, and an explicit `0` is preserved and shown as "zero devices allowed" instead of being treated as unlimited. The signed license token and the on-premise license-status endpoint now report per-plan caps as `null` (unlimited), `0` (zero), or a finite number, distinctly.
- **On-premise sidebar lock on customer switch** — Switching the active customer now refreshes the sidebar lock state, so CORE PLUS menus unlock or re-lock based on the selected customer's plan.

---

### [2.83.0] - 2026-05-28

#### Added

- **CORE / CORE PLUS plan tiers** — A new commercial distinction is introduced at tenant level. **CORE** (default) includes all existing features. **CORE PLUS** unlocks the full Job System (scheduled, recurring, canary jobs) and Pipeline Templates. The plan is assigned per-tenant via the Licenses admin page.

#### Fixed

- **Radius (overlay disk saturation)** — Disabled the `detail` and `unix` accounting modules in FreeRADIUS; they were writing unrotated files on the container overlay, accumulating up to ~4 GB in production.
- **Traefik (overlay disk saturation)** — Removed `accessLog.filePath` from `traefik.yml.template`; access logs now write to container stdout capped by Docker log rotation.
- **Webwinbox (Wine tmp leak)** — Added cleanup of orphaned wineserver socket directories at session end.
- **Webwinbox (SQL injection)** — `retrieveDeviceData` now uses a parameterized query for `device_id`.
- **Webwinbox (Xvfb retry loop)** — Fixed reuse of a consumed `*exec.Cmd` in the retry loop.
- **Webwinbox (race condition)** — Wine prefix cleanup goroutine now checks session generation before acting.

---

### [2.82.0] - 2026-05-21

#### Added

- **Login/Sidebar background** — Two new environment variables (`VUE_APP_LOGIN_BG`, `VUE_APP_SIDEBAR_BG`) allow choosing custom background images for the login page and the sidebar.

#### Changed

- **Command Palette (Cmd+K)** — CVE Management and Supout added to the quick-navigation list.

#### Fixed

- **Tenant/Customer deletion** — `DELETE /tenants/:id` no longer returns HTTP 500 due to FK constraint violations. A structured cleanup orchestrator deprovisions external resources (SDWAN, Wireguard, Zabbix, S3) before the DB delete.
- **Export CSV / C-Guard badge / CVE badge permissions** — These device-list actions now correctly enforce their respective permissions (`device:device_export_csv`, `device:confguard_badge`, `device:cve_badge`).
- **CVE Management permissions** — The CVE Management page now requires a dedicated `cve:cve_list` permission instead of the incorrect `device:device_list`.
- **API Documentation (Scalar)** — `/api-docs/v1` is accessible again; duplicate path in `openapi.yaml` fixed, Scalar now bundled locally.
- **Content Filtering** — Activation error message no longer exposes FlashStart API details to the client.

---

### [2.81.0] - 2026-05-08

#### Added

- **Supout — MikroTik Diagnostic Snapshots** — A new Supout page (`/supout`) lets you collect and view MikroTik support output files (`.rif`) directly from the platform. Click **Run** on any device to trigger an acquisition; the system downloads and unpacks the support file, retaining the last 3 snapshots per device. Text artifacts can be viewed inline; all artifacts can be downloaded. The acquisition can also be triggered from the device Troubleshooting page.
- **CVE Exposure Monitoring** — Each device in the device list now shows a CVE status badge: **red** (`CVE: N`) = exposed, **green** (`CVE: OK`) = clean, **grey** (`CVE: ?`) = not yet scanned. Clicking the badge opens a detail dialog with active CVEs, CVSS scores, severity labels, and a **Download PDF** button for a print-ready report. Both dashboards now include a **CVE Exposure** donut chart. A nightly cron job syncs CVE data from NVD API v2.0 and MikroTik's security advisory page.
- **CVE NVD Status** — Each CVE shows a color-coded `vulnStatus` badge (`Analyzed`, `Modified`, `Awaiting Analysis`, `Deferred`, `Rejected`).
- **Dashboard — Device Map** — An interactive map is now included in Platform Overview (filtered by role) and Customer Stats (scoped to the selected customer). Pins are color-coded by device status.
- **Dashboard — Permission Inspector** — Super-admins can activate "Show Permissions" from the dashboard toolbar: each section and chart shows an orange border with the controlling permission name.
- **Diagnostics Console — dark UI** — The Troubleshooting page Diagnostics Console has been redesigned with a dark glassmorphism theme with dedicated chart components for Ping, Bandwidth, and Traceroute.

#### Changed

- **Dashboard — role-aware visibility** — Super-Admin sees Platform Overview + Tenant Overview + Customer Stats; Admin sees Tenant Overview + Customer Stats; User sees only Customer Stats.
- **Dashboard — charts reorganized** — Insight charts in a consistent 3+3 grid: row 1 (Confguard Drift, CVE Exposure, Offline Aging), row 2 (Device Stability, Resource Saturation, Deployment Velocity). All chart cards support collapse/expand.
- **Dashboard — Health Gauge colors** — Adaptive by threshold: < 50% red, 50–70% orange, 70–90% yellow, ≥ 90% green.
- **CVE source links** — Each CVE shows two source links: **NVD** and **CVE.org**.
- **Device list — CVE Exposure filter** — New advanced filter with options: All / Yes / No / Not scanned.

#### Fixed

- **RouterOS version filter** — The advanced filter for RouterOS version now uses semantic integer-array comparison in PostgreSQL, fixing incorrect results for versions like `7.10.x` vs `7.9.x`.
- **Pipeline — post-reboot callback naming** — The post-reboot scheduler/script name now includes the step ID, preventing removal by a concurrent cleanup from a parallel step.

---

### [2.80.0] - 2026-04-28

#### Added

- **Run After Jobs** — A job can now be configured to start automatically as soon as another job completes (regardless of outcome). Useful for chaining operations: e.g. run a firmware update, then automatically apply a configuration template once it finishes.
- **Template output capture** — Scripts can use `:return "value"` to surface a result string directly in the job progress view. The output is shown in the "Error / Output" column on success rows and included in CSV exports.

#### Changed

- **Safe execution — RouterOS 6.x / 7.x compatibility** — The safe execution scaffold (backup + rollback) is now compatible with RouterOS 6.x and no longer requires RouterOS 7.x+. Version detection happens at runtime on the device.
- **Job delivery — unified via job-worker** — All provisioning jobs are now dispatched through Redis and executed exclusively by job-worker. The `JOB_EXECUTION_MODE` environment variable has been removed.
- **Job Progress — "Error / Output" column** — The "Error" column is renamed "Error / Output". On success rows that returned a value via `:return`, the output is shown in green monospace with a copy button.
- **Device list — job execution hint** — A persistent hint bar guides users to select one or more devices to access the CREATE JOB and QUICK LAUNCH buttons.
- **Pipeline Templates — step condition UI** — The condition selector is hidden on the first step. Steps 2+ show a descriptive line explaining what the selected condition does.

#### Fixed

- **Pipeline deployment across customers** — A super-admin can now deploy a pipeline template owned by one customer on devices of a different customer without receiving a "template not found" error.
- **Device list — tenant filter for super-admin** — The tenant filter dropdown now shows all tenants in the system, not just those present on the current page.
- **Retry — automatic redirect** — After retrying a failed job, the UI navigates automatically to the new job without an intermediate dialog.
- **Raw script preview** — In the job detail page for `raw_script` jobs, a "View Raw Script" button shows the executed MikroTik script with syntax highlighting.
- **Job history — parent job link** — The Job Progress page now shows a link to the parent job when `run_after_job_id` is set.

---

### [2.79.0] - 2026-04-22

#### Changed

- **Faster page loading** — All list and table pages now display an animated content skeleton while data loads from the server. This eliminates blank white flashes and makes the interface feel noticeably more responsive, especially on slower connections.
- **Device list — search always visible** — The search bar and per-page selector remain visible even when a search or filter returns no results. A clear "No devices found" message now appears below the toolbar instead of hiding the controls entirely.
- **"No results" messages** — The device list and template list now show a styled empty-state message when a search returns no matches, instead of silently showing an empty table.
- **SDWAN wizard — improved layout** — Fields in the SDWAN provisioning wizard (Description, SDWAN type, Concentrator, Elastic IP) are now stacked in a single column for a cleaner, more readable layout. The Description field uses the full available width.
- **Command Palette — new shortcuts** — Job History, Canary Analytics, and Pipeline Templates are now reachable via the Command Palette (Cmd+K / Ctrl+K). The palette also supports keyword-based search for faster navigation.
- **Pipeline Templates — syntax-highlighted step previews** — Step previews in the Pipeline Template list now use the Monaco editor with MikroTik RSC syntax highlighting instead of a plain text block.

#### Fixed

- **Login and user management — case-insensitive usernames and emails** — Users can now log in regardless of how they capitalize their username or email address. Usernames and email addresses are stored and compared in a case-insensitive manner across all operations (login, registration, profile update, password reset), preventing duplicate accounts caused by inconsistent casing.
- **Job Worker — reliable error reporting in safe execution** — Addressed an issue where job execution could fail silently due to errors in user-provided templates. The worker now reliably captures and reports template errors (from ROS 7.13+), ensuring that deployment failures are properly logged and visible in the UI.


---

### [2.78.0] - 2026-04-17

#### Added

- **Device Notes** — You can now attach a free-text note to any device. Notes are visible in the creation wizard, the edit form, and the device list (hover the note icon to preview the content). You can also search devices by note text from the filter toolbar.
- **Address & location on devices** — A new Address field with real-time autocomplete lets you find any location by typing a street, city, or place name. Selecting a result automatically fills in the GPS coordinates. The address is shown directly under the device name in the list.
- **GPS Coordinates & interactive map preview** — Devices can now store latitude and longitude. Coordinates can be entered manually or filled automatically from the address field. Clicking the map icon (in the edit form or the device list) opens a full interactive map showing the device's position. In the edit form, the pin is **draggable** — move it to the exact spot and click "Save position" to update the coordinates.
- **Device Map** — The Dashboard now includes an interactive map showing all your devices that have GPS coordinates, displayed on OpenStreetMap. Each pin is color-coded: **green** = online, **red** = offline, **gray** = not yet provisioned. Click a pin to see the device name, status, last contact time, and address. What you see adapts to your role: super-admins see the entire fleet, admins see their tenant's devices, users see their own customer's devices.
- **CSV Export** — The device list now has an "Export CSV" button in the toolbar. It downloads the currently visible devices as a spreadsheet file, including all columns plus notes, address, and GPS coordinates.
- **Active filter counter** — When you have filters applied in the device list, the filter panel header now shows exactly how many are active (e.g. "2 active filters"), so you always know at a glance whether your view is filtered.
- **Troubleshooting — improved results and smarter inputs** — The Troubleshooting page has been redesigned with a cleaner two-panel layout (tool selector on top, results below). Ping now shows a summary bar with packet count, min/avg/max round-trip time, packet loss, and overall status. The Ping, Traceroute, and Bandwidth Test tools now include a source address selector that shows the device's actual IP interfaces, so you no longer need to type the address manually. Ping and Traceroute also have an interface selector. Bandwidth Test direction now shows plain labels (Download / Upload) instead of raw codes.
- **WebWinBox — Dark mode** — WebWinBox now automatically matches your operating system's dark or light theme preference.
- **WebWinBox — Security hardening** — This release includes several security improvements to the WebWinBox component that tighten isolation between sessions and reduce the attack surface: session-level process isolation, file system restrictions, blocked auto-update channel, and environment variable filtering. See the Technical Notes section for details.

#### Changed

- **WebWinBox — updated internals** — The WebWinBox container has been rebuilt on a more modern and leaner base (Debian 13), with Wine upgraded to version 10 and WinBox4 updated to v4.1. The result is a smaller, faster image with better compatibility.
- **Confguard — date column** — The "Last Checked" column is now wider and no longer wraps on smaller screens.

#### Fixed

- **Device list — online/offline filter not working** — The "Online" filter was incorrectly returning zero results even when devices were actively communicating. This was caused by a timezone mismatch in the underlying query. Fixed.
- **Device list — model filter not working** — The model filter required an exact match (including correct casing), making it nearly impossible to use in practice. It now works as a partial, case-insensitive search, consistent with the other filter fields.


### [2.77.0] - 2026-04-15

#### Added

- **Elastic IP Audit**: new compliance-grade audit page for tracking all elastic IP assignments, with current state, full history, and point-in-time queries (ElasticIpAudit.vue)
- Added CMD+K command palette entry for quick access to Elastic IP Audit page 


#### Fixed

- **Critical**: Replaced `panic()` with proper error handling in WireGuard key generation to prevent server crashes on failure (controller/sdwan.go)
- **Elastic IP Audit**: fixed SQL bug in `GetFullAuditHistory` where `region_name` column did not exist in the base table (only in the VIEW); fixed to use `COALESCE(r.name, '')` via JOIN (pgsql_elastic_ip_audit.go)
- **Webpanel layout fixes**: added `tag="div"` to `ValidationObserver` instances to prevent form collapse; added missing `md-size-100` classes; removed redundant wrapper div in `ListPolicies.vue`; fixed orphaned CSS in `Stats.vue` and `Licenses.vue` that caused layout corruption.


### [2.76.0] - 2026-04-13

#### Added

- **Bulk C.Guard Activate/Deactivate (admin)**: new admin endpoints with preview dialog showing eligibility counts before execution. Supports filter-based and explicit device selection across all customers/tenants
- **Bulk Device Delete (admin)**: new admin endpoint with preview dialog. Async execution with full cleanup flow (monitoring, backup, RADIUS)
- **Selection Banner**: contextual action bar appears when devices are selected, showing count and available actions (Create Job, Quick Launch, C.Guard Lock/Unlock, Delete, Clear)
- **Row Highlighting**: selected devices are visually highlighted with blue background when using bulk selection
- **RouterOS Version Slider**: replaced broken custom slider with noUiSlider component (same as template editor), with editable min/max version inputs

#### Changed

- **Device List Toolbar**: restructured into 3 layers — primary toolbar (Add/Refresh), selection bar (toggle + Select All/Customer), contextual banner (actions on selection)
- **All Customers Toggle**: moved from standalone position at page top into selection bar, next to Select All/Select Customer buttons
- **Advanced Filters Layout**: split into separate rows — ROS slider + IP search, then Monitor/Backup/Confguard/Direct each in its own 25% column
- **Quick Launch**: fixed bulk selection support in admin mode — shows correct device count, uses cross-customer endpoint for ID resolution
- **Per-Page Options**: removed "All" option to prevent loading thousands of devices at once (max 500)
- **Elastic IP Admin**: fixed broken page layout by replacing md-layout flex wrapper with block container
- **Button Labels**: "Select All" → "Select All Devices", "Select Customer" → "Select Customer's Devices"

#### Fixed

- Switch toggle "All Customers" was aligned left instead of right
- RouterOS version slider was non-functional inside md-field wrapper
- Elastic IP Admin page cards displayed horizontally instead of vertically
- C.Guard and Delete buttons did not work with virtual bulk selection (selectionMode)
- Quick Launch showed "no devices selected" when using Select All in admin mode


### [2.75.0] - 2026-04-10

#### Added

- **Platform Overview (super-admin)**: KPI cards (total/online/offline + trend), health gauge, service coverage, top 10 customers, ROS & model distribution, tenant heatmap, top 10 offline devices
- **Platform Insights (super-admin)**: resource saturation (CPU/MEM), ConfGuard drift, uptime stability, offline aging, deployment velocity
- **Per-Customer Widgets (all users)**: service coverage, ROS & model distribution, ConfGuard drift, offline aging, resource saturation, uptime stability
- **Monthly Trend Charts**: 30-day trend alongside existing weekly and yearly
- **Filters**: searchable tenant dropdown + status filter (online/offline)
- **Auto-Refresh**: 60s countdown with LIVE indicator, pauses on hidden tab
- **Help Tooltips**: "?" icon on every chart with detailed explanation
- **Drag & Drop**: reorderable dashboard sections with localStorage persistence
- **Compact Mode**: reduced spacing for NOC/wall displays
- **Keyboard Shortcuts**: R=refresh, C=compact, Ctrl+K=search tenant
- **Fullscreen Charts**: expand icon on distribution tables

#### Changed

- Replaced Chartist.js with ApexCharts (animations, tooltips, gradients)
- Redesigned all cards and chart containers (custom components, no template headers)
- Replaced `<a href>` links with `<router-link>`


### [2.74.1] - 2026-04-09

#### Added

- **Provisioner Transaction-Based Creation**: provisioner creation now uses a database transaction to ensure atomicity of provisioner record + IP pool insertion
- **Confguard Cron Countdown**: live countdown timer in confguard toolbar showing time until the next automated drift check, calculated server-side from `CONFGUARD_CHECK_CRON` via new `GET /confguard/schedule` endpoint
- **Confguard Force Check All**: new "Check All" button (super-admin only) to force an immediate drift check on all active confguard devices for the selected customer via new `POST /customers/:customerID/confguard/check-all` endpoint

#### Fixed

- **Provisioner IP Insert**: cast text literals to `inet` type in provisioner IP bulk insert query — fixes 400 error on provisioner creation


### [2.74.0] - 2026-04-08

#### Fixed

- **Zombie Reaper**: added PID 1 zombie reaper goroutine (`waitpid`) and `cmd.Wait()` calls on all fire-and-forget child processes (WinBox, Openbox, noVNC) to prevent zombie accumulation — removed dead `killDefunctProcesses` function
- **Slot Allocator**: decoupled port/display allocation from CPE ID using a slot-based pool — fixes session failure for CPE IDs >= 5536 (port overflow)

#### Added

- **Session Limits**: max concurrent sessions configurable via `WEBWINBOX_MAX_SESSIONS` (default 20)
- **Waiting Queue**: FIFO queue when all slots are in use. Users see their queue position and auto-connect when a slot opens. Queue ticket released on tab close
- **Inactivity Timeout**: sessions with no keyboard/mouse activity terminated after `WEBWINBOX_GRACE_PERIOD` (default 10s) + `WEBWINBOX_SESSION_TIMEOUT` (default 30m, `0` to disable). Countdown overlay after grace period. Per-device `time.AfterFunc` for precise expiry
- **Shared Sessions**: multiple users can view the same device session without consuming additional slots. Session cleaned up 5s after last client disconnects
- **Per-Device Mutex**: serialises concurrent bootstrap for the same device to prevent race conditions
- **Disconnect Overlay**: shows "Disconnected for inactivity" when session is terminated, prevents noVNC reconnect attempts
- **Signal Handler**: graceful SIGTERM/SIGINT shutdown


### [2.73.1] - 2026-04-01

#### Fixed

- **OOB Security**: removed hardcoded default OOB secret — panics on startup if `OOB_SECRET` or `INTERNAL_API_TOKEN` not configured
- **Safe Execution Security**: removed hardcoded default safe execution secret — same panic behavior
- **OOB Token Persistence**: fixed token not being saved to DB when served via `/oob-script` endpoint, causing 401 on first poll
- **OOB Poll Handler**: errors on `UpdateCommandResult` and `ExpireStaleDeliveries` are now logged instead of silently discarded
- **OOB Type Assertion**: fixed potential panic on `sessionUser` type assertion in command creation endpoint
- **OOB Poll Interval**: fixed SQL parameter order in `UpdatePollInterval` (`$1`/`$2` swap)
- **OOB Command Size**: added 4096 byte limit on command text via binding validation
- **Canary Rollout**: added missing `rows.Err()` checks after row iteration in 3 canary query functions
- **Canary Stats**: added `Scan()` error checks in 3 stats aggregation queries (stages, templates, timeline)
- **Cross-Customer Jobs**: super-admin cross-customer jobs now force global templates only (`customer_id = 0`) instead of using first device's customer
- **Backup File Prefix**: backup files on devices now use `optiwize-export-` / `optiwize-backup-` prefix to avoid deleting user files during cleanup
- **Backup Worker Panic Recovery**: added panic recovery in worker goroutines to prevent semaphore slot leaks
- **Backup Scrubber SQL**: replaced `fmt.Sprintf` interval injection with parameterized query (`$1 * interval '1 day'`)
- **Confguard Worker**: added error logging to 9 unchecked `ExecContext` calls (status updates, rollback activation, error setting)
- **Confguard Rollback**: replaced blind goroutine + 3s sleep with channel + 15s timeout for `/system backup load` command
- **Confguard S3 Timeout**: added 30s context timeout on S3 `PutObject` operations
- **Elastic IP Validation**: added `net.ParseCIDR()` validation on IP/subnet URL parameters
- **Elastic IP Region ID**: added numeric validation on `regionID` URL parameter
- **Template Promote/Demote**: replaced manual role string checks with `CheckIfAdmin()` middleware
- **Template SQL Precedence**: fixed `WHERE customer_id = $1 OR customer_id = 0 AND visible = true` operator precedence with explicit parentheses
- **Announcement Migration**: made 142 idempotent with IF EXISTS/UPDATE pattern
- **Device Credentials**: replaced `math/rand` with `crypto/rand` for device username/password generation


### [2.73.0] - 2026-03-27

#### Added

- **Provisioning Job/Task System** — complete replacement of the old Batch/Pipeline system:
  - **Job**: primary execution unit with target devices, scheduling, and a single associated task
  - **Task types**: Single Template, Pipeline (ordered sequence of templates), Raw Code Block (inline MikroTik script)
  - **Scheduling**: Immediate, Scheduled (future date/time), Recurring (daily, weekly, monthly)
  - **Pipeline Templates**: reusable standalone definitions of ordered template sequences with step conditions (`on_success`, `on_any`, `always`). Min 2 steps per pipeline. Lock protection prevents edit/delete while active jobs reference them.
  - **Job metrics**: Completion %, Success %, new `partial` status for mixed-result jobs
  - **Retry**: re-run failed/skipped devices only (`failed`, `skipped`, `failed_and_skipped`)
  - **Dependency chaining**: chain jobs via "Execute after" (`parent_job_id`)
  - **Window end time**: optional execution time limit
  - **Safe Execution**: automatic pre-execution backup, auto-rollback on error, HTTP callback with result, cleanup after success
  - **Job Worker** (new container `job-worker`): Redis Streams-based external worker for provisioning execution. Consumer group with `XAutoClaim` for orphaned messages. Configurable concurrency. Graceful shutdown. Feature flag `JOB_EXECUTION_MODE=internal|external`.
  - **Observability**: Prometheus metrics on port 9091, Grafana dashboard with 13 panels (throughput, latencies p50/p95/p99, error rate, queue depth, success rate)
  - **Canary Releases**: progressive rollout strategy with configurable stages (e.g. 5%→25%→50%→100%), manual advance between stages, auto-pause on failure threshold, optimistic locking, compatible with safe execution
  - **3 new permissions**: `provision:job_manage`, `provision:job_view`, `provision:pipeline_template_manage`
  - **3 canary permissions**: `provision:canary_advance`, `provision:canary_abort`, `provision:canary_rollback`
  - **Device job history**: "Jobs" button on device list to see all jobs involving a specific device

- **S3-Based Backup System** — replacing local filesystem/FTP:
  - Supports path-style (SeaweedFS) and virtual-hosted (Hetzner Object Storage) S3 endpoints
  - Backup files include device name (sanitized slugs) to avoid duplicates
  - Device move across customers preserves backups (S3 prefix rename)
  - **Backup Worker** (new container `backup-worker`): Redis Streams queue, parallel processing, retry logic (max 5), dead-letter queue, Prometheus metrics, Grafana dashboard
  - **Backup Scrubber** (new container `backup-scrubber`): two-phase delete with configurable expiry (`API_BACKOFFICE_BACKUP_EXPIRY_DAYS`, default 7)
  - **Compare Backups**: side-by-side diff of two backup snapshots
  - **View Backup**: read-only viewer for individual backup files
  - Backup result notifications via Redis Streams

- **Configuration Guard (Confguard)** — configuration drift detection:
  - Lock a device config to a known-good checksum
  - Periodic checks (configurable via `CONFGUARD_CHECK_CRON`, default every 30 min)
  - Drift detection with diff comparison, re-lock to accept current config
  - **Confguard Worker** (new container `confguard-worker`): Redis Streams queue, Prometheus metrics
  - **Rollback**: one-click rollback to locked configuration (ramdisk on ROS7, flash on ROS6)
  - **Confguard History**: append-only audit log per device with timeline
  - Download confguard config snapshot, ROS6 support
  - Device follows across customers — confguard state preserved on device move
  - **6 new permissions**: `confguard_list`, `confguard_activate`, `confguard_deactivate`, `confguard_relock`, `confguard_history`, `confguard_rollback`

- **Elastic IP Rework** — admin panel and ACK workflow:
  - **Elastic IP Admin Panel** (`ElasticIpAdmin.vue`): super-admin page with stat cards, bar chart per region, full-text search, group/sort, CSV import, delete with SDWAN binding validation
  - **ACK Workflow**: `pending`→`locked`→`acked`/`cancelled`/`unsatisfiable`, lock/unlock mechanism, ACK from free IPs or via IP generator, semantic status badges, request history
  - **Notifications with reference tracking**: `reference_id` column, in-place updates, region info included
  - **Customer-facing**: cancel pending requests, view request history, improved table layout

- **OOB Fetch Channel** — out-of-band emergency device management when VPN is down:
  - Devices poll the platform via HMAC-authenticated HTTP (`POST /oob/poll` with `X-OOB-Token` header)
  - Sequential command queue with base64-encoded delivery and output capture via `:execute`
  - Real-time telemetry: CPU, memory, uptime, RouterOS version, VPN status, source IP
  - Configurable poll interval (5-3600s), auto-applied on device scheduler
  - Stale delivery expiry (5 min timeout), result reporting with base64-encoded output
  - GUI panel: telemetry dashboard, emergency command editor (Monaco), command queue with re-queue, output viewer modal
  - OOB telemetry feeds into device availability check (cron health integration)
  - **Two variants**: ROS7 (full: telemetry + commands), ROS6 (telemetry only — no `:convert` available for base64)
  - Auto-installed during device onboarding, token backfilled at API startup for existing devices
  - OOB poll script fetched from API at runtime (`/onboarding/:configUrl/oob-script?ros=N`) — avoids ROS6 parse errors
  - Dashboard: command panel and queue hidden on ROS6 devices with info banner
  - **3 new permissions**: `oob_view`, `oob_command`, `oob_config`

- **Template Editor** — Monaco Editor with MikroTik RSC language support:
  - Custom `mikrotik-rsc` language with full syntax highlighting
  - Dark theme (`mikrotik-dark`) tuned for RouterOS scripts
  - Autocomplete for `<<variable>>` placeholders and `$variable` references
  - Variable management dialog (add, edit, remove, nesting support)
  - **RSC Script escape API** (`POST /templates/escape`): stateless utility for MikroTik script escaping

#### Changed

- **Provisioning architecture**: completely redesigned from Batch/Pipeline to Job/Task with new DB tables
- **Removed FTP container** (`ftp`) — replaced by S3 storage
- **Removed PgBouncer container** (`pgbouncer`) — direct Postgres connections
- **Removed `backup_url` column** from devices table
- **Removed `BACKUP_DIRECTORY` env var** — replaced by S3 configuration
- **Subnet request insert** now returns request ID (`RETURNING id`) for reference tracking

#### Fixed

- **Elastic IP Subnet Request**: Fixed 500 error on `GET /customers/:customerID/elasticIp/subnetRequest/:regionID/:subnet` caused by defunct Jira integration

#### Removed

- **Jira Integration**: Removed `createJiraTicket` function and `JIRA_URL`/`JIRA_TOKEN` env vars
- Old provisioning system: `provisioning_batches`, `provisioning_batch_devices`, `provisioning_pipelines`, `provisioning_pipeline_steps`
- Old provisioning permissions: `provision:batch_history_view`, `provision:batch_detail_view`, `provision:batch_cancel`, `provision:pipeline_manage`
- Old frontend pages: ProvisionHistory, ProvisionProgress, PipelineCreate, PipelineHistory, PipelineProgress


### [2.72.0] - 2026-03-12

#### Added
- **Command Palette (Cmd+K / Ctrl+K)**: New global shortcut in Webpanel to quickly search and navigate through dashboard pages.
- **License Status**: New dedicated page (`/licenses/status`) to transparently monitor usage and expiration of your subscription licenses.
- **Update Manager (On-Premise Only)**: New integrated system for on-premise installations that ensures automatic and secure reception of software updates.

#### Changed
- **Customer Search**: Added an 'X' button to quickly clear the customer search in the top navigation bar.

#### Fixed
- **Webwinbox**: Fixed an issue causing different Winbox versions to open for the same session.


### [2.71.0] - 2026-03-03

#### Added
- **API Documentation (OpenAPI + Scalar UI)**: Self-hosted API documentation replacing Postman (now paid). All 207 endpoints documented with full request/response schemas, auth levels, and per-endpoint error codes. Accessible at `/api-docs/v1`.
- **Elastic IP `?bind=true` Parameter**: New optional query parameter on `POST /customers/:customerID/elasticIp/add` to immediately assign the IP to the customer (`customer_id` set) instead of just reserving it.
- **Elastic IP `?force=true` Parameter**: New optional query parameter on `DELETE /customers/:customerID/elasticIp/delete/:ipID` to force removal of IPs with cleared ownership fields.
- **Elastic IP SDWAN Safety Check**: Delete endpoint now validates that the IP is not referenced in `sdwan_ip` before allowing removal. This check cannot be bypassed.

#### Changed
- **Elastic IP Add/Delete Restricted to Super-Admin**: Both `add` and `delete` elastic IP endpoints now require super-admin role. Lower roles receive `401 Unauthorized`.
- **Elastic IP Auto-Selection (`reserveFirstFree`)**: Now filters to `/32` subnets only, prioritizes customer-dedicated IPs over the generic pool, and includes IPs reserved for the requesting customer.


### [2.70.0] - 2026-02-24

#### Added
- **Gateway Status Timeline**: New SVG-based timeline chart showing the OK/KO history of each SD-WAN gateway over a configurable time range (5m, 30m, 1h, 6h, 12h, 24h, 48h, 7d). Color-coded segments (green = OK, red = KO, grey = no data) with vertical time grid, "now" indicator, and legend.
- **Crosshair with KO Cause**: Hovering the timeline shows a crosshair with a timestamp tooltip. On KO segments, a red bubble appears indicating the failure cause (PL = Packet Loss, LAT = Latency).
- **Gateway Preference Badges**: Numbered badges next to each gateway name, color-coded by local preference value (110 = orange, 109 = pink, 108 = cyan, 107 = purple). Preference is also shown in the collapse header (`pref=110`).
- **SD-WAN Meta Info Panel**: A summary bar at the top of the SD-WAN details page showing Customer name, Device ID, SD-WAN Contract ID, Description, and Elastic IPs. Data loaded from the SD-WAN config API.
- **Internationalization**: Full EN/IT translations for all new labels (timeline title, time ranges, legend, meta fields).

#### Changed
- **Automator Access Restriction**: Added Traefik IP whitelist middleware to the n8n service. Unauthorized IPs now receive a 403 Forbidden response, preventing fingerprinting and hiding that the Automator is running behind the domain.


### [2.69.0] - 2026-02-17

#### Added
- **Announcements System**: Send banners and toast notifications to your users directly from the dashboard. Supports priorities, categories, time windows, call-to-action buttons, markdown content, and multilingual text (EN/IT). Users can dismiss or acknowledge announcements individually.
- **Elastic IP Reserved Pool**: Subnets assigned to a customer are now permanently reserved. Releasing a subnet from an SD-WAN contract no longer makes it available to other customers — the original customer can reclaim it at any time.
- **Elastic IP Subnet Conflict Check**: Adding a new IP now validates against duplicates and overlapping subnets, preventing accidental conflicts.
- **WebWinbox Upgrade**: Upgraded to noVNC v1.6.0 and Winbox v4.0.1 with two-way clipboard sync, a waiting screen while sessions load, grab-move viewport navigation, and improved rendering quality.
- **WebSSH Rewrite**: Completely rewritten SSH terminal with xterm.js v6.0.0, better scaling across browsers, cleaner UI, and more reliable database connectivity at startup.
- **Device Name Validation**: Device and SD-WAN gateway names now show a character counter and enforce a maximum length of 100 characters.
- **LTE Modem Firmware Upgrade Template**: New template for upgrading LTE modem firmware.

#### Fixed
- Fixed Elastic IP delete confirmation dialog showing an empty field instead of the subnet
- Fixed Elastic IP audit logs recording "SYSTEM" instead of the actual user when detaching from SD-WAN
- Fixed WebWinbox clipboard sync timing and websockify integration
- Fixed announcements reappearing after login when already acknowledged


### [2.68.0] - 2026-02-09
#### Added
- Custom Command: add support for API format (not CLI format)

#### Fixed
- Onboarding of CPE with ROS > 7.x using provisioner


### [2.67.0] - 2026-01-29
#### Fixed
- the check on 3600s in SDWAN Lite


### [2.66.1] - 2026-01-26

#### Fixed
- Refactor onboarding script commands in device controller to use device-mode commands


### [2.66.0] - 2026-01-23

#### Added
- **Device Mass Import**: Added ability to delete all device mass import records
- **Device Mass Import**: Added ability to reset the status of multiple device mass import records
- **Device Mass Import**: Added ability to upload device mass import records with a custom mapping
- **Device Mass Import**: Added ability to download the list of device mass import records

#### Fixed
- **Device Mass Import**: Fixed issue with device mass import when file extension was not case-sensitive


### [2.65.0] - 2026-01-14

#### Changed
- updated automator module


### [2.64.0] - 2025-12-04

#### Fixed
- "ROUTE - Advanced routing failover (netwatch ping) - RouterOS 7" community template now properly handles cleanup when connection switches
- Fixed authentication middleware to fail immediately if API key is invalid, instead of trying JWT token
- SDWAN lite - Enhanced tunnel monitoring with new CPE-side detection algorithm, optimized API check frequency, MTU validation on tunnel recovery, and WireGuard startup support


### [2.63.0] - 2025-12-03

#### Fixed
- Device info update now retrieves all fields (RouterOS, Model, SerialNumber, PublicIP) when connecting via VPN
- License deletion now properly updates the UI in both admin and customer views
- Fixed NULL handling in license count query when customer has no licenses
- Serial number retrieval now uses `system-id` as fallback when `software-id` is empty (improves device identification reliability)

#### Added
- **API Keys System**: New authentication system with API Keys for programmatic access to the platform. Allows super-admin to create long-lived API keys for scripts, automations, and CI/CD integrations. Supports authentication via `X-API-KEY` header or `Authorization: Bearer ctk_live_xxx`. Includes web interface for complete management (create, list, revoke, delete)
- **Device Mass Import**: System for bulk importing devices via CSV file. Supports customer/tenant, primary and secondary IP, SSH credentials. Tracks each record status (todo, unreachable, onboarded, already_onboarded, error). Accessible only to super-admin
- VPN public IP fallback: when API connection to device fails, the public IP from VPN connection is used as fallback
- 5 second delay before attempting API connection after VPN connect (allows VPN to stabilize)

#### Changed
- Enabled every 6 hours cron job for updating active devices info (RouterOS, Model, Serial, PublicIP)
- Improved logging in licence controller using structured logger


### [2.62.0] - 2025-11-10

#### Added
- audit functionality to elastic IP management
- a new button to view and copy the backup .rsc file


### [2.61.0] - 2025-10-15

#### Added
- Monitoring synchronization endpoint for cleaning up orphaned users
- Automatic monitoring cleanup on user/customer deletion or role changes
- Configurable logging system

#### Fixed
- Customer deletion cascade issues
- Orphaned monitoring users cleanup
- cascade delete for customer removing user policy groups, policy groups, policies


### [2.60.0] - 2025-10-14

#### Added
- Zabbix API authentication support for bearer token authentication (needed for zabbix after v.7)

#### Fixed
- to make the onboarding script working after ros 7.21


### [2.59.0] - 2025-10-08

#### Added

- **Dual OVPN IP Management**: Separate tracking of public and private OVPN IP addresses for devices
- **Enhanced Device IP Display**: Unified "IPs" column showing public IP, public OVPN IP, and private OVPN IP
- **Robust OVPN Scripts**: Improved OpenVPN client scripts with retry mechanisms and error handling
- **Database Connection Pool**: Added database connection pool to the API backoffice to prevent abuse

#### Changed

- **OpenVPN Scripts**: Aligned `ovpn-client-up.sh` and `ovpn-client-down.sh` with consistent structure and error handling and updateIp endpoint
- **Database Connection Pool**: Added database connection pool to the API backoffice to prevent abuse
- **Rate Limiting**: Added rate limiting to the `/devices/updateIp` endpoint to prevent abuse
- **Background Device Info Update**: Added background device info update to the `/devices/updateIp` endpoint to prevent abuse


### [2.58.0] - 2025-10-06

#### Added

- log level configuration for api-backoffice
- async method for check all devices availability
- operation method for api-backoffice (max operations, retention time, cleanup interval)
- wimi internal service for get public ip
- optimized device info retrieval with single connection method


### [2.57.0] - 2025-10-06

#### Changed
- possibility of reusing the onboarding string 
- Refactor "add" button components in ListCustomer, ListTenant and ListUser to simplify loading state handling


### [2.56.0] - 2025-09-19

#### Changed

- dialogue management between core component and monitoring
- refactoring of traefik configuration

#### Added
- backup diff feature

#### Fixed
- marketplace requests of coming soon modules
- backup when ROS has changed the date format for ISO compliance in version 7.10


### [2.55.0] - 2025-09-02

#### Modified

- Winbox version updated to 3.42 to ensure compatibility with ROS 7.20
- SDWAN activation template to remain compatible with ROS 7.20

#### Fixed

- Typo in webpanel


### [2.54.0] - 2025-08-04

#### Added

- **pgbouncer** to the services list in docker-compose as bouncer for the postgres database
- multiline for variables on template provisioning


### [2.53.0] - 2025-07-31

#### Added

- active check of IP availability in SDWAN concentrators (if no IP available, the concentrator is not shown in the list)


### [2.52.0] - 2025-07-25

#### Added

- API endpoint to force logout all active users


### [2.51.0] - 2025-07-22

#### Added

- policy&permission management in the webpanel


### [2.50.2] - 2025-07-18

#### Fixed

- fixed sorting of list pages


### [2.50.1] - 2025-07-17

#### Fixed

- fixed order of SDWAN list
- fixed activation of Content Filtering
- fixed backup notification


### [2.50.0] - 2025-07-14

#### Added

- new direct method (without using the OVPN) to manage devices
- new keepDeviceReachable script and scheduler in onboarding process to keep the device reachable

#### Fixed

- fixed sdwan errors no such item (4) and match in mangle from sdwan-loopback interface (and minor bugfixes)


### [2.49.0] - 2025-07-02

#### Fixed

- Content Filtering: fix the issue of the username in the VPN configuration


### [2.48.0] - 2025-06-24

#### Fixed

- Shield: fix the issue of the location name in the DB

#### Changed

- customer search functionality in TopNavbar


### [2.47.0] - 2025-06-17

#### Fixed

- SDWAN onboarding mechanism optimization
- SDWAN Lite onboarding mechanism optimization

#### Added

- SDWAN details status in SDWAN list


### [2.46.0] - 2025-06-05

#### Changed

- sdwan onboarding mechanism


### [2.45.0] - 2025-05-19

#### Changed

- daily_stats: modify the query to manage the sdwan promo range for cloud and on-premise platforms


### [2.44.0] - 2025-04-22

#### Added

- GRAFANA: take the postgres connection params via env. use envsubst to properly configure the provisioned datasource file
- Possibility to super-admin to modify the community template

#### Fixed

- GRAFANA: lock-db managing
- Stylistic fix in SDWAN Lite page
- FlashStart: fix the call to the API to get the list of customers
- links in the footer

#### Changed

- SDWAN provisioning script to handle the activation of a failed gateway (setting 1420 MTU instead of 940)


### [2.43.0] - 2025-03-27

#### Fixed

- the call to troubleshooting when "Shows the devices of all customers"
- removed references to OptiWize in frontend Marketplace
- call to content filtering API to create a new customer


### [2.42.0] - 2025-03-25

#### Changed

- SetDeviceAsOnboarded to fix time
- GetModuleByID of marketplace
- removed references to cloudtik in favor of orchestrator

### [2.41.0] - 2025-03-10

#### Added

- WEBWINBOX: disables windows decor to avoid unrecoverable minimization/closing of the winbox app

### [2.40.0] - 2025-03-04

#### Added

- introduced the visibility for marketplace modueles and a new permission for SDWAN button in device_list

#### Changed

- FTP increment MaxInstances and randomize prepareDevicesBackupWorkerData

### [2.39.0] - 2025-03-03

#### Added

- a fixed version of automator module

#### Changed

- the migrations_check script

### [2.38.0] - 2025-02-28

#### Added

- vars scope of onboarding commands from global to local
- implemented the force delete of a unreacheable device

#### Changed

- SDWAN2.0 allow mono-gateway selection in SDWAN Lite
- Stylistics changes for SDWAN onboarding page
- upgraded golang to 1.22 and go-routeros to v3 WIP due to ROS7.18 compatibility issues

#### Fixed

- orchestrator-sdwan-check-tunX scripts
- Managing of onboarding and access to Mikrotik with ROS7.18

### [2.37.0] - 2025-02-12

#### Added

- DB migrations for sdwan promo

### [2.36.0] - 2025-02-07

#### Added

- DB migrations check method

### [2.35.0] - 2025-01-29

#### Changed

- improved and expanded and published the new MarketPlace

### [2.34.1] - 2025-01-22

#### Fixed

- radius stalls on reject auth

### [2.34.0] - 2025-01-21

#### Added

- OpenVPN Load Balancer modification with triple container setup

### [2.33.0] - 2025-01-21

#### Changed

- Winbox: update to 3.41

### [2.32.0] - 2025-01-10

#### Added

- src_address in ping and traceroute troubleshooting
- Choose server in bandwidth test troubleshooting

### [2.31.0] - 2024-12-18

#### Changed

- manage of MTU in SDWAN

#### Added

- Disclaimer in SDWAN and SDWAN Lite for device with pref-source

### [2.30.0] - 2024-12-12

#### Added

- add SDWAN Lite feature

### [2.29.4] - 2024-12-03

#### Fixed

- move device to another customer (backup and monitoring managementp)

### [2.29.3] - 2024-11-21

#### Changed

- update system to retrive the Public IP of mikrotik

### [2.29.2] - 2024-11-20

#### Fixed

- fix the issue of customer_id field in device list
- SDWAN2.0: fix the issue of noSDWAN orphan routes

### [2.29.1] - 2024-11-18

#### Fixed

- fix the issue of customer_id field in device list

### [2.29.0] - 2024-11-15

#### Added

- possibility to move device to another customer
- possibility for admin to see the device list of a customers

### [2.28.0] - 2024-11-15

#### Added

- last seen in device list
- check device availability in device list before monitoring activation

#### Fixed 

- provisioning with provisioner (removing all default route present)

#### Changed

- SDWAN2.0: update noSDWAN table generation with concentrator IPs

### [2.27.0] - 2024-10-25

#### Changed

- optimization of OVPN up/down scripts

#### Added

- default route control system in the noSDWAN routing table in SDWAN2.0
- Websockify in local for WebWinbox 

### [2.26.0] - 2024-10-23

#### Changed

- SDWAN improvements

### [2.25.0] - 2024-10-23

#### Changed

- Zabbix API authentication parameters due to the new API version (6.2 to 6.4)

### [2.24.0] - 2024-10-22

#### Changed

- Webpanel css and icon optimization

### [2.23.0] - 2024-10-16

#### Fixed

- Removing devices with content filtering active

### [2.22.1] - 2024-10-04

#### Fixed

- SDWAN activation script

### [2.22.0] - 2024-10-03

#### Changed

- grafana alerting

### [2.21.0] - 2024-09-30

#### Added

- SDWAN2.0 maxMTU discovery for wireguard interface

#### Changed

- SDWAN2.0 strengthening the activation script
- SDWAN2.0 improved frontend with clearer logs and improved gateway interface list

### [2.20.0] - 2024-09-20

#### Added

- Content Filtering ProPlus

#### Changed

- Improve the Content Filtering activation script

### [2.19.0] - 2024-09-03

#### Added

- SDWAN2.0 multiIP management
- SDWAN2.0 simplified CPE-side configuration by setting SDWAN as default on the main routing table

### [2.18.0] - 2024-08-19

#### Added

- tenant name in license list
- manage the swtiching of the feature of Forgot Password

### [2.17.0] - 2024-08-13

#### Added

- forget password feature
- advanced search in device list
- internal alert in grafana dashboard

#### Changed

- backup list with device group name

### [2.16.0] - 2024-07-29

#### Added

- migration tempalte to stats ping and interfaces

#### Changed

- GetSDWANDatas filtering ether interfaces
- DB migration for sdwan template

### [2.16.0] - 2024-07-15

#### Added

- new dashboard with updated statistics and graphs
- new stats menù with licenses and stats

#### Changed

- SDWAN template with intelligent PPPoE server
- WebWinbox template

### [2.15.0] - 2024-06-04

#### Added

- Centralized daily_stats

### [2.14.0] - 2024-06-04

#### Changed

- flashStart Activation/Dectivation

### [2.13.0] - 2024-05-23

#### Added

- Granular Permissions & Policies in the webpanel

### [2.12.0] - 2024-05-23

#### Added

- SDWAN statistics status in dashboard

### [2.11.0] - 2024-05-03

#### Changed

- managing of the error in customer, tenant and user frontend
- AddCustomer using sdwan_default_concentrators

### [2.10.0] - 2024-04-19

#### Added

- Implemented local preference in SDWAN
- Wireguard-conf-consistency check with notification

#### Changed

- Fixed provisioning template

### [2.9.1] - 2024-04-18

#### Added

- endpoint check-device-availability to check if a device is available via API

### [2.9.0] - 2024-04-15

#### Added

- OptiWize VPN server IP in environment variables

#### Changed

- User managing in MikroTik devices adding OptiWize address

### [2.8.6] - 2024-04-10

#### Added

- Added addIp and deleteIp endpoints in Elastic IP managing

### [2.8.5] - 2024-04-09

#### Added

- Added the credential managing in Login.vue to pass the login in URL

### [2.8.4] - 2024-04-08

#### Added

- Licences API endpoint
- management_ip in devices endpoint

#### Changed

- Update ListDevices and GetDeviceByID to receive all the needed parameters

### [2.8.3] - 2024-04-06

#### Fixed

- OVPN up script

### [2.8.2] - 2024-03-26

#### Added

- Pacification system to openvpn client configuration

### [2.8.1] - 2024-03-21

#### Fixed

- Tenant/customer and user managing

#### Added

- Separate IMAGE_TAG for every module
- Added DNS_SERVERS env variable to provisioner

### [2.8.0] - 2024-03-12

#### Added

- OpenVPN management feature and migration from L2TP
- api-backoffice: update templates for correct provisioning with OpenVPN

### [2.7.1] - 2024-02-26

#### Added

- Licenses Content Filtering managing

### [2.7.0] - 2024-02-23

#### Added

- Integration with AI-Based Content Filtering by FlashStart in MarketPlace

### [2.6.10] - 2024-02-22

#### Update

- CustomerName and customer choice at user login
- Manage Shield dashboard on new page (no iframe)

#### Fixed

- Search function in list page

### [2.6.9] - 2024-02-19

#### Update

- Provisioner temaplate and webpanel sidebar

### [2.6.8] - 2024-02-19

#### Fixed

- SDWAN small bugs on template (ICMP, blackhole, check frequency)

### [2.6.7] - 2024-02-16

#### Fixed

- Correct Elastic IP Reservation in Web Frontend and fix ListRegions (there were some dulplicated rows)

### [2.6.6] - 2024-02-09

#### Fixed

- Association of SDWAN concentrator with customer

### [2.6.5] - 2024-02-07

#### Fixed

- Fix in onboarding and ssh-winbox template managing all the ip service cases

### [2.6.4] - 2024-02-01

#### Fixed

- The backup management introducing a new remove control

### [2.6.3] - 2024-02-01

#### Changed

- Update template for l2tp dedicated profile and update cleanup script

### [2.6.2] - 2024-02-01

#### Changed

- Update the l2tp profile for managemet

### [2.6.1] - 2024-01-31

#### Changed

- Update the webwinbox docker for production

### [2.6.0] - 2023-12-27

#### Added

- 2FA feature for login
- ElasticIP feature for SDWAN and other services

### [2.5.0] - 2023-12-01

#### Fixed

- Process of delete SDWAM
- Process of creation new customer and association with SDWAN concentrator

### [2.4.0] - 2023-11-21

#### Changed

- Monitoring: new dashboard with update role for user

### [2.3.0] - 2023-11-15

#### Changed

- Control to modify the SDWAN parameter without changing the concentrator

#### Fixed

- the check frequency in SDWAN

### [2.2.0] - 2023-11-12

#### Added

- New feature of console and webwinbox

### [2.1.0] - 2023-10-24

#### Added

- New feature in device list: RouterOS version and Public IP

#### Changed

- Dialog box for admin password

### [2.0.1] - 2023-10-12

#### Added

- invoice API endpoint

#### Fixed

- small bugs

### [2.0.0] - 2023-09-18

#### Added

- SDWAN 2.0: bonding and failover
- Whitelabel
- Managing of user roles (tenant, customer, user)
- Some templates

#### Fixed

- small bugs

### [1.23.0] - 2023-07-03

#### Added

- template for exclude a destination from SDWAN
- the retention of backup in information box

#### Fixed

- error il backup tooltip
- bug on SDWAN visibility in desktop version
- css for device list

#### Changed

- from error to warning in stage 3 of backup log

### [1.22.0] - 2023-06-26

#### Changed

- iframe shield without border

### [1.21.3] - 2023-06-15

#### Fixed

- Shield iFrame SSO managing

### [1.21.2] - 2023-06-14

#### Fixed

- Dockerfile for webpanel

### [1.21.1] - 2023-06-14

#### Fixed

- remove some console.log in frontend

### [1.21.0] - 2023-06-13

#### Added

- integration with Uania Shield service in MarketPlace

#### Fixed

- minor translation bugs

### [1.20.0] - 2023-05-24

#### Added

- popup to notify the password changes
- multilingual Italian and English management
- A>Z ordered variables when using a template in post-provisioning
- dropdown with template search during post-provisioning

#### Fixed

- a bug in adding variables via button in the template

### [1.19.0] - 2023-05-12

#### Added

- Grafana for stats purpose

### [1.18.0] - 2023-03-22

#### Fixed

- troubleshooting bug e crash api-backoffice

### [1.17.0] - 2023-03-20

#### Added

- check on device name
- disclaimer when remove SDWAN

### [1.16.0] - 2023-03-17

#### Changed

- notifications
- backup feature

### [1.15.0] - 2023-03-17

#### Changed

- Backup: notify the manual backup and removing old backup from mikrotik

#### Added

- login: notify a credential error

### [1.14.2 ]- 2023-03-15

#### Fixed

- CheckCustomer
- visibility of system template for user

### [1.14.1] - 2023-03-13

#### Fixed

- query for template adding c.id=0

### [1.14.0] - 2023-03-10

#### Fixed

- monitoring problem when same name

#### Added

- possibility to get backup immidiatly
- community template

### [1.13.0] - 2023-03-06

#### Added

- traefik
- FQDN instead IP

### [1.12.0] - 2023-02-28

#### Added

- provisioning script ICMP firewall rule

### [1.11.0] - 2023-02-27

#### Fixed

- managing multi SDWAN concentrator

### [1.10.0] - 2023-02-14

#### Fixed

- managing of new user for monitoring

### [1.9.0] - 2023-02-14

#### Changed

- end file at the end of provisioning

#### Added

- is_admin feature
- copy&paste button

### [1.8.0] - 2023-02-10

#### Added

- new logo of cloudtik

### [1.7.0] - 2023-02-10

#### Added

- status of SDWAN in device list
- serial in device list

### [1.6.1] - 2023-02-10

#### Fixed

- daily query for stats

### [1.6.0] - 2023-02-08

#### Added

- nightly cron stats

#### Fixed

- check status device
- template are not required

### [1.5.2] - 2023-02-07

#### Changed

- provisioningScript only if exists

### [1.5.1] - 2023-02-07

#### Changed

- removed return when try to remove provisioningScript

### [1.5.0] - 2023-02-06

#### Added

- search in template page (frontend)
- from and To ROS value (frontend)

#### Fixed

- roblem with injection of template

### [1.4.0] - 2023-01-31

#### Added

- Implement multi SDWAN concentrator

### [1.3.2] - 2023-01-26

#### Fixed

- crontab file

### [1.3.1] - 2023-01-26

#### Fixed

- removing console.log

### [1.3.0] - 2023-01-26

#### Changed

- implemented onboard status device

### [1.2.0] - 2023-01-23

#### Changed

- Remove SDWAN from device list

### [1.1.0] - 2023-01-17

#### Changed

- bandwidth test update
- SDWAN with only one gateway
- SDWAN autocomplete naming

### [1.0.0] - 2023-01-06

#### Changed

- Review Of onboarding process (manual and with provisioner) with idempotent script

#### Fixed

- bug of RESET board during onboarding

### [0.31.0] - 2023-01-04

#### Fixed

- Post-provisioning

### [0.30.0] - 2023-01-02

#### Changed

- IP scan and DHCP leases in troubleshooting

### [0.29.0] - 2023-01-02

#### Added

- IP scan and DHCP leases in troubleshooting

### [0.28.0] - 2022-12-30

#### Added

- healthcheck endpoint

### [0.27.0] - 2022-12-29

#### Changed

- provisioner network refactor

### [0.26.0] - 2022-12-29

#### Added

- login/logout and change email

### [0.25.0] - 2022-12-29

#### Added

- multilanguage feature

### [0.24.0] - 2022-12-21

#### Removed

- Delete of device and provisioner

### [0.23.0] - 2022-12-13

#### Added

- Troubleshooting feature

### [0.22.0] - 2022-11-19

#### Added

- Backup feature

### [0.21.0] - 2022-11-14

#### Added

- UpdateProvisionerIPs to have the ID and IP equal in provisioner

### [0.20.0] - 2022-11-14

#### Added

- manage the checking of version out of standard (without Patching - example 7.6)

### [0.19.0] - 2022-11-11

#### Added

- policy of user cloudtik

### [0.18.0] - 2022-11-10

#### Changed

- stylistics change in onboarding commands for device and provisioner

### [0.17.1] - 2022-11-10

#### Added

- device group delete

### [0.17.0] - 2022-11-09

#### Added

- device group
- admin password
- post-provisioning

### [0.16.1] - 2022-10-19

#### Removed

- Console.log

#### Fixed

- bug in route.js for webpanel

### [0.16.0] - 2022-10-19

#### Added

- possibility to change and delete provisiones and devices

#### Changes

- SDWAN settings

### [0.15.0] - 2022-10-19

#### Added

- favicon to webpanel

#### Fixed

- stylistics correction to webpanel

### [0.14.0] - 2022-10-11

#### Fixed

- timezone date

### [0.13.0] - 2022-10-10

#### Added

- bulk provisioning with notifications

### [0.12.0] - 2022-10-07

#### Added

- monitoring feature

### [0.11.1] - 2022-10-05

#### Fixed

- interfaces name in SDWAN

### [0.11.0] - 2022-10-04

#### Removed

- hostnetwork for container

### [0.10.0] - 2022-09-30

#### Changed

- Dashboard improvements

### [0.9.0] - 2022-09-27

#### Added

- DHCP table to assign IP in SDWAN

#### Changed

- lateral menù in webpanel

### [0.8.0] - 2022-09-20

#### Added

- provisioner neighbour devices list
- release RB in template

### [0.7.0] - 2022-09-16

#### Added

- fake datas in real dashboard

### [0.6.0] - 2022-09-16

#### Added

- CloudTik name and log in frontend

### [0.5.0] - 2022-09-16

#### Added

- SDWAN dashboard integration

### [0.4.0] - 2022-09-16

#### Added

- SDWAN auto discovery interfaces

### [0.3.0] - 2022-09-01

#### Added

- API managing for provisioning of devices
- provision of provisioner

### [0.2.0] - 2022-07-01

#### Added

- released the first draft of the main funtional elements

### [0.1.0] - 2022-01-01

#### Added

- first setup of the git project
