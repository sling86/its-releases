# its CLI — Documentation Index

> Auto-generated from command definitions. Do not edit — run `bun run docs` to regenerate.

Start here to find any command, resource, or source file in the `its` CLI.

## Navigation

| Document | Description |
|----------|-------------|
| [README](../README.md) | Quick start, examples, setup |
| [cli.md](./cli.md) | CLI reference — usage, options, output modes |
| [global.md](./global.md) | Global commands — 25 commands that take no provider |
| [rmm.md](./rmm.md) | Tactical RMM — 95 commands across 22 resources |
| [entra.md](./entra.md) | Entra ID — 155 commands across 27 resources |
| [dokploy.md](./dokploy.md) | Dokploy — 126 commands across 25 resources |
| [bw.md](./bw.md) | Bitwarden — 72 commands across 17 resources |
| [sp.md](./sp.md) | SharePoint — 69 commands across 14 resources |
| [unifi.md](./unifi.md) | UniFi Network — 57 commands across 20 resources |
| [wrike.md](./wrike.md) | Wrike — 66 commands across 17 resources |
| [az.md](./az.md) | Azure CLI — 30 commands across 14 resources |
| [exo.md](./exo.md) | Exchange Online — 100 commands across 21 resources |
| [intune.md](./intune.md) | Intune — 87 commands across 27 resources |
| [protect.md](./protect.md) | UniFi Protect — 19 commands across 10 resources |
| [pbi.md](./pbi.md) | Power BI — 33 commands across 11 resources |
| [pa.md](./pa.md) | Power Platform — 16 commands across 5 resources |
| [hr.md](./hr.md) | PeopleHR — 22 commands across 11 resources |
| [attendance.md](./attendance.md) | Factory attendance — 5 commands across 5 resources |
| [bc.md](./bc.md) | Business Central — 41 commands across 11 resources |
| [ctxc.md](./ctxc.md) | ctxc memories — 5 commands across 1 resources |
| [docs.md](./docs.md) | Docs UI — 5 commands across 5 resources |
| [outlook.md](./outlook.md) | Outlook — 53 commands across 12 resources |
| [teams.md](./teams.md) | Teams — 35 commands across 9 resources |
| [yodeck.md](./yodeck.md) | Yodeck — 3 commands across 2 resources |
| [purview.md](./purview.md) | Purview — 2 commands across 2 resources |

**22 providers** · **288 resources** · **1096 commands**

### [Tactical RMM](./rmm.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [agents](./rmm.md#agents) | list, stale, search, get, ping, reboot, update, remove, prune, run, history, notes, pending, wake, edit, refresh, eventlog | `src/providers/rmm/commands/agents.ts` |
| [dashboard](./rmm.md#dashboard) | list | `src/providers/rmm/commands/dashboard.ts` |
| [clients](./rmm.md#clients) | list, create, delete | `src/providers/rmm/commands/dashboard.ts` |
| [sites](./rmm.md#sites) | list, create, delete | `src/providers/rmm/commands/dashboard.ts` |
| [processes](./rmm.md#processes) | list, top, kill | `src/providers/rmm/commands/processes.ts` |
| [services](./rmm.md#services) | list, get, control, enable, disable | `src/providers/rmm/commands/services.ts` |
| [updates](./rmm.md#updates) | report, list, scan, install, approve, defer | `src/providers/rmm/commands/updates.ts` |
| [software](./rmm.md#software) | list, search, uninstall | `src/providers/rmm/commands/software.ts` |
| [alerts](./rmm.md#alerts) | list, get, resolve, snooze, unsnooze | `src/providers/rmm/commands/alerts.ts` |
| [scripts](./rmm.md#scripts) | list, get, run, upload-local, delete, upsert | `src/providers/rmm/commands/scripts.ts` |
| [checks](./rmm.md#checks) | list, failing, results, run, create, edit, delete | `src/providers/rmm/commands/checks.ts` |
| [tasks](./rmm.md#tasks) | list, create, edit, delete | `src/providers/rmm/commands/tasks.ts` |
| [policies](./rmm.md#policies) | list, get, checks, add-check, patch-policy | `src/providers/rmm/commands/policies.ts` |
| [diagnostics](./rmm.md#diagnostics) | list | `src/providers/rmm/commands/diagnostics.ts` |
| [doctor](./rmm.md#doctor) | list | `src/providers/rmm/commands/doctor.ts` |
| [custom-fields](./rmm.md#custom-fields) | list, set | `src/providers/rmm/commands/custom-fields.ts` |
| [accounts](./rmm.md#accounts) | roles, users, apikeys, provision | `src/providers/rmm/commands/accounts.ts` |
| [terminal](./rmm.md#terminal) | list, login, status, logout | `src/providers/rmm/commands/terminal.ts` |
| [printers](./rmm.md#printers) | set-default, set-driver, set-port, list, clear-queue, drivers, remove-driver, add, remove | `src/providers/rmm/commands/printers.ts` |
| [dell](./rmm.md#dell) | updates | `src/providers/rmm/commands/printers.ts` |
| [firewall](./rmm.md#firewall) | list, add, remove | `src/providers/rmm/commands/firewall.ts` |
| [bitlocker](./rmm.md#bitlocker) | suspend, resume | `src/providers/rmm/commands/bitlocker.ts` |

### [Entra ID](./entra.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [health](./entra.md#health) | overview, issues | `src/providers/entra/commands/health.ts` |
| [messages](./entra.md#messages) | list | `src/providers/entra/commands/health.ts` |
| [users](./entra.md#users) | list, update, photo, set-photo, search, get, groups, chain, licences, invite, create, enable, bootstrap-admin, stale, disable, revoke-sessions, set-password, delete, transfer, reinstate | `src/providers/entra/commands/users.ts` |
| [groups](./entra.md#groups) | list, search, get, members, create, owners, add-owner, remove-owner, add-member, remove-member, edit-rule, make-dynamic, audit-rules | `src/providers/entra/commands/groups.ts` |
| [licences](./entra.md#licences) | list, assign, remove, user, users, unlicensed, audit, waste | `src/providers/entra/commands/licences.ts` |
| [roles](./entra.md#roles) | list, members, assign, remove, assignments | `src/providers/entra/commands/roles.ts` |
| [signin](./entra.md#signin) | list, summary, explain, suspicious | `src/providers/entra/commands/signin.ts` |
| [tap](./entra.md#tap) | create, list, revoke | `src/providers/entra/commands/tap.ts` |
| [ca](./entra.md#ca) | list, enabled, get, patch, exclude-guests, create, delete, exclude-user, unexclude-user, why-blocked, report-only, named-locations, create-named-location, update-named-location | `src/providers/entra/commands/ca.ts` |
| [authmethods](./entra.md#authmethods) | require-reregister, user, remove, mfa-state, set-mfa-state, sspr, report, policy, get, enable, disable, patch, migration, campaign | `src/providers/entra/commands/auth-methods.ts` |
| [sspr](./entra.md#sspr) | list | `src/providers/entra/commands/auth-policy.ts` |
| [consent](./entra.md#consent) | list, add-scope, remove-scope, app-roles, app-role-grant, app-role-revoke | `src/providers/entra/commands/consent.ts` |
| [xtenant](./entra.md#xtenant) | default, trust-mfa, trust-device, partners, partner-add, partner-set | `src/providers/entra/commands/xtenant.ts` |
| [audit](./entra.md#audit) | list | `src/providers/entra/commands/audit.ts` |
| [security](./entra.md#security) | risky, mfa, admin-mfa | `src/providers/entra/commands/security.ts` |
| [directory](./entra.md#directory) | org, domains, deleted, tree, summary, app-usage | `src/providers/entra/commands/directory.ts` |
| [devices](./entra.md#devices) | join-policy, join-policy-set, list, search, get, delete | `src/providers/entra/commands/devices.ts` |
| [onboarding](./entra.md#onboarding) | summary, copy-groups, convert-mailbox | `src/providers/entra/commands/onboarding.ts` |
| [offboarding](./entra.md#offboarding) | summary, run | `src/providers/entra/commands/onboarding.ts` |
| [break-glass](./entra.md#break-glass) | audit | `src/providers/entra/commands/break-glass.ts` |
| [whoami](./entra.md#whoami) | show | `src/providers/entra/commands/whoami.ts` |
| [doctor](./entra.md#doctor) | list | `src/providers/entra/commands/doctor.ts` |
| [apps](./entra.md#apps) | register, add-cert, remove-cert, remove-password, remove-permission, add-password, secrets, rotate, plan, apply, permissions, export, audit, usage, assignments, assign, unassign | `src/providers/entra/commands/apps.ts` |
| [admin-bootstrap](./entra.md#admin-bootstrap) | run | `src/providers/entra/commands/admin-bootstrap.ts` |
| [pim](./entra.md#pim) | list, activate, deactivate, assign, unassign, eligible, settings, set | `src/providers/entra/commands/pim.ts` |
| [sync](./entra.md#sync) | status, logs, provision | `src/providers/entra/commands/sync.ts` |
| [graph](./entra.md#graph) | get, post, patch, put, delete | — |

### [Dokploy](./dokploy.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [projects](./dokploy.md#projects) | list, get, create, delete | `src/providers/dokploy/commands/projects.ts` |
| [apps](./dokploy.md#apps) | list, get, create, delete, deploy, stop, start, restart, set-auto-deploy, set-registry, set-limits, set-source, set-build, rebuild, wait-deploy, redeploy, logs, monitoring, traefik, status, clone, shell, migrate, env-runtime, apply-env, health, env-drift, doctor, bootstrap, cert-status, deploy-url | `src/providers/dokploy/commands/apps.ts` |
| [databases](./dokploy.md#databases) | list, url, get, sql, create, deploy, stop, update, delete | `src/providers/dokploy/commands/databases.ts` |
| [deployments](./dokploy.md#deployments) | list, logs, queue, kill | `src/providers/dokploy/commands/deployments.ts` |
| [domains](./dokploy.md#domains) | list, create, check, delete | `src/providers/dokploy/commands/domains.ts` |
| [env](./dokploy.md#env) | list, push, set, unset, pull, copy, reveal | `src/providers/dokploy/commands/env.ts` |
| [environments](./dokploy.md#environments) | list, env, push, pull, set | `src/providers/dokploy/commands/environments.ts` |
| [registries](./dokploy.md#registries) | list | `src/providers/dokploy/commands/infrastructure.ts` |
| [destinations](./dokploy.md#destinations) | list | `src/providers/dokploy/commands/infrastructure.ts` |
| [notifications](./dokploy.md#notifications) | list | `src/providers/dokploy/commands/infrastructure.ts` |
| [dashboard](./dokploy.md#dashboard) | list | `src/providers/dokploy/commands/dashboard.ts` |
| [mounts](./dokploy.md#mounts) | list, add, update, remove | `src/providers/dokploy/commands/mounts.ts` |
| [webhook](./dokploy.md#webhook) | check, setup, list | `src/providers/dokploy/commands/webhook.ts` |
| [nodes](./dokploy.md#nodes) | list, info, apps, stats | `src/providers/dokploy/commands/nodes.ts` |
| [cluster](./dokploy.md#cluster) | join-token | `src/providers/dokploy/commands/nodes.ts` |
| [containers](./dokploy.md#containers) | list, config, start, stop, restart, kill, remove | `src/providers/dokploy/commands/containers.ts` |
| [maintenance](./dokploy.md#maintenance) | disk, web, traefik, clean, time | `src/providers/dokploy/commands/maintenance.ts` |
| [traefik](./dokploy.md#traefik) | logs, acme | `src/providers/dokploy/commands/maintenance.ts` |
| [github](./dokploy.md#github) | providers, repos, branches | `src/providers/dokploy/commands/github.ts` |
| [users](./dokploy.md#users) | list, me, invite, remove | `src/providers/dokploy/commands/users.ts` |
| [orgs](./dokploy.md#orgs) | list, active | `src/providers/dokploy/commands/users.ts` |
| [compose](./dokploy.md#compose) | get, services, config, deploy, stop, redeploy, delete, create | `src/providers/dokploy/commands/compose.ts` |
| [backup](./dokploy.md#backup) | create, get, update, files, restore, run, delete | `src/providers/dokploy/commands/backup.ts` |
| [schedule](./dokploy.md#schedule) | list, get, run, delete, create | `src/providers/dokploy/commands/schedule.ts` |
| [git](./dokploy.md#git) | list, setup, delete | `src/providers/dokploy/commands/git.ts` |

### [Bitwarden](./bw.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [items](./bw.md#items) | list, search, find-login, get, shape, passkeys, remove-passkey, attachments, attach, download, detach, totp, trash, recent, favourites, create, update, share, move, delete, restore, purge, export, import | `src/providers/bw/commands.ts` |
| [folders](./bw.md#folders) | list, get, summary, create, delete | `src/providers/bw/commands.ts` |
| [organisations](./bw.md#organisations) | list, members, confirm, invite, revoke | `src/providers/bw/commands.ts` |
| [collections](./bw.md#collections) | list, create, update, delete | `src/providers/bw/commands.ts` |
| [password](./bw.md#password) | list | `src/providers/bw/commands.ts` |
| [profile](./bw.md#profile) | list | `src/providers/bw/commands.ts` |
| [dashboard](./bw.md#dashboard) | list | `src/providers/bw/commands.ts` |
| [pin](./bw.md#pin) | reset | `src/providers/bw/commands.ts` |
| [session](./bw.md#session) | unlock, lock, list, serve | `src/providers/bw/commands.ts` |
| [vaults](./bw.md#vaults) | list, create, delete | `src/providers/bw/commands.ts` |
| [audit](./bw.md#audit) | list, weak, reused, exposed, duplicates, unfiled, cleanup, vault-report | `src/providers/bw/commands.ts` |
| [generate](./bw.md#generate) | password, passphrase | `src/providers/bw/commands.ts` |
| [sends](./bw.md#sends) | list, get, create, update, delete, remove-password, receive | `src/providers/bw/commands.ts` |
| [sync](./bw.md#sync) | list | `src/providers/bw/commands.ts` |
| [compat](./bw.md#compat) | status, install, uninstall | `src/providers/bw/commands.ts` |
| [doctor](./bw.md#doctor) | list | `src/providers/bw/commands.ts` |
| [search](./bw.md#search) | list | `src/providers/bw/commands.ts` |

### [SharePoint](./sp.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [sites](./sp.md#sites) | list, get, search, root, subsites, structure, storage | `src/providers/sp/commands/sites.ts` |
| [drives](./sp.md#drives) | list, root, folder, get, recent | `src/providers/sp/commands/drives.ts` |
| [lists](./sp.md#lists) | list, get, columns, items, create-item, update-item, delete-item | `src/providers/sp/commands/lists.ts` |
| [libraries](./sp.md#libraries) | settings, set | `src/providers/sp/commands/libraries.ts` |
| [files](./sp.md#files) | checked-out, check-in, download, upload, folder, delete, share, copy, move, checkout, checkin, versions, restore | `src/providers/sp/commands/files.ts` |
| [search](./sp.md#search) | list | `src/providers/sp/commands/search.ts` |
| [permissions](./sp.md#permissions) | find-group, roles, list, item, share, links, grant-app, remove, grant, revoke, inheritance, set-level, break-inheritance, restore-inheritance | `src/providers/sp/commands/permissions.ts` |
| [links](./sp.md#links) | activity | `src/providers/sp/commands/links.ts` |
| [groups](./sp.md#groups) | list, members, add-member, remove-member | `src/providers/sp/commands/groups.ts` |
| [recycle-bin](./sp.md#recycle-bin) | list | `src/providers/sp/commands/recycle-bin.ts` |
| [onenote](./sp.md#onenote) | notebooks, sections, pages, page | `src/providers/sp/commands/onenote.ts` |
| [pages](./sp.md#pages) | list, get, create, publish | `src/providers/sp/commands/pages.ts` |
| [dashboard](./sp.md#dashboard) | list | `src/providers/sp/commands/dashboard.ts` |
| [graph](./sp.md#graph) | get, post, patch, put, delete | — |

### [UniFi Network](./unifi.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [sites](./unifi.md#sites) | list, health, sysinfo | `src/providers/unifi/commands/sites.ts` |
| [aps](./unifi.md#aps) | list, set-radio | `src/providers/unifi/commands/devices.ts` |
| [devices](./unifi.md#devices) | list, get, ports, restart, locate, upgrade, provision, power-cycle, set-port-profile, leds, poe | `src/providers/unifi/commands/devices.ts` |
| [clients](./unifi.md#clients) | list, get, search, locate, inventory, set-alias, set-note, set-fixed-ip, block, unblock, reconnect, offline | `src/providers/unifi/commands/clients.ts` |
| [guests](./unifi.md#guests) | authorise, unauthorise | `src/providers/unifi/commands/clients.ts` |
| [networks](./unifi.md#networks) | list | `src/providers/unifi/commands/networks.ts` |
| [wlans](./unifi.md#wlans) | list, get, set, toggle, password | `src/providers/unifi/commands/networks.ts` |
| [firewall](./unifi.md#firewall) | list, groups | `src/providers/unifi/commands/networks.ts` |
| [routes](./unifi.md#routes) | list | `src/providers/unifi/commands/networks.ts` |
| [portforwards](./unifi.md#portforwards) | list, toggle | `src/providers/unifi/commands/portforwards.ts` |
| [port-forwards](./unifi.md#port-forwards) | list, toggle | `src/providers/unifi/commands/portforwards.ts` |
| [ports](./unifi.md#ports) | list | `src/providers/unifi/commands/portforwards.ts` |
| [events](./unifi.md#events) | list | `src/providers/unifi/commands/events.ts` |
| [alarms](./unifi.md#alarms) | list, count, archive | `src/providers/unifi/commands/events.ts` |
| [rogue](./unifi.md#rogue) | list | `src/providers/unifi/commands/events.ts` |
| [vouchers](./unifi.md#vouchers) | list, create, revoke | `src/providers/unifi/commands/vouchers.ts` |
| [dashboard](./unifi.md#dashboard) | list | `src/providers/unifi/commands/dashboard.ts` |
| [port-profiles](./unifi.md#port-profiles) | list | `src/providers/unifi/commands/port-profiles.ts` |
| [audit](./unifi.md#audit) | list | `src/providers/unifi/commands/audit.ts` |
| [snmp](./unifi.md#snmp) | list, set | `src/providers/unifi/commands/snmp.ts` |

### [Wrike](./wrike.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [tickets](./wrike.md#tickets) | list, stats, active, mine, get, audit, search, create, set-custom-field, set-due, assign, unassign, update-title, update-importance, update-status, update-description, add-comment, update-comment, delete-comment, narrative, attachments, download, attach | `src/providers/wrike/commands/tickets.ts` |
| [tasks](./wrike.md#tasks) | list, search, get, create, set-due, update-title, update-importance, update-status, update-description, add-comment, attach, delete | `src/providers/wrike/commands/tasks.ts` |
| [projects](./wrike.md#projects) | list, search, tasks | `src/providers/wrike/commands/tasks.ts` |
| [contacts](./wrike.md#contacts) | list, search, find, get | `src/providers/wrike/commands/contacts.ts` |
| [groups](./wrike.md#groups) | list, members, for, add-member, remove-member | `src/providers/wrike/commands/groups.ts` |
| [audit](./wrike.md#audit) | log | `src/providers/wrike/commands/audit.ts` |
| [access](./wrike.md#access) | drift, last-seen, admins | `src/providers/wrike/commands/access.ts` |
| [forms](./wrike.md#forms) | list, get | `src/providers/wrike/commands/forms.ts` |
| [spaces](./wrike.md#spaces) | list | `src/providers/wrike/commands/spaces.ts` |
| [folders](./wrike.md#folders) | list | `src/providers/wrike/commands/spaces.ts` |
| [workflows](./wrike.md#workflows) | list | `src/providers/wrike/commands/workflows.ts` |
| [custom-fields](./wrike.md#custom-fields) | list | `src/providers/wrike/commands/workflows.ts` |
| [item-types](./wrike.md#item-types) | list | `src/providers/wrike/commands/workflows.ts` |
| [onboarding](./wrike.md#onboarding) | get | `src/providers/wrike/commands/onboarding.ts` |
| [leavers](./wrike.md#leavers) | list, complete, get | `src/providers/wrike/commands/leavers.ts` |
| [dashboard](./wrike.md#dashboard) | list | `src/providers/wrike/commands/dashboard.ts` |
| [auth](./wrike.md#auth) | login, logout, status | `src/providers/wrike/commands/auth.ts` |

### [Azure CLI](./az.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [account](./az.md#account) | list, get, set | `src/providers/az/commands/account.ts` |
| [groups](./az.md#groups) | list | `src/providers/az/commands/resources.ts` |
| [resources](./az.md#resources) | list, get | `src/providers/az/commands/resources.ts` |
| [vm](./az.md#vm) | list, get, start, stop, restart, deallocate | `src/providers/az/commands/vm.ts` |
| [storage](./az.md#storage) | list | `src/providers/az/commands/storage.ts` |
| [keyvault](./az.md#keyvault) | list, secrets | `src/providers/az/commands/keyvault.ts` |
| [nsg](./az.md#nsg) | list, get | `src/providers/az/commands/network.ts` |
| [vnet](./az.md#vnet) | list, get | `src/providers/az/commands/network.ts` |
| [webapp](./az.md#webapp) | list, get, restart | `src/providers/az/commands/webapp.ts` |
| [cost](./az.md#cost) | summary | `src/providers/az/commands/cost.ts` |
| [advisor](./az.md#advisor) | list | `src/providers/az/commands/advisor.ts` |
| [role-assignments](./az.md#role-assignments) | list, create, delete | `src/providers/az/commands/roles.ts` |
| [role-definitions](./az.md#role-definitions) | list | `src/providers/az/commands/roles.ts` |
| [appinsights](./az.md#appinsights) | list, query | `src/providers/az/commands/appinsights.ts` |

### [Exchange Online](./exo.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [groups](./exo.md#groups) | list, get, members, create, delete, add-member, remove-member | `src/providers/exo/commands/groups.ts` |
| [mailboxes](./exo.md#mailboxes) | set-inbox-rule, list, get, stats, message-config, create, permissions, add-permission, remove-permission, forwarding, inbox-rules, remove-inbox-rule, user-access, add-alias, remove-alias, set-primary, set-forwarding, clear-forwarding, set-type, set-visibility, delete, archive, retention-policy, set-retention-policy | `src/providers/exo/commands/mailboxes.ts` |
| [inbox-rules](./exo.md#inbox-rules) | set | — |
| [rules](./exo.md#rules) | list, get, audit, create, set-exceptions, disable, enable | `src/providers/exo/commands/rules.ts` |
| [transport-rules](./exo.md#transport-rules) | list, get, create, set-exceptions, disable, enable | `src/providers/exo/commands/rules.ts` |
| [domains](./exo.md#domains) | list | `src/providers/exo/commands/domains.ts` |
| [dkim](./exo.md#dkim) | list, get, rotate, enable, disable | `src/providers/exo/commands/dkim.ts` |
| [trace](./exo.md#trace) | list, detail, historical, historical-status | `src/providers/exo/commands/trace.ts` |
| [autoreply](./exo.md#autoreply) | get, enable, disable | `src/providers/exo/commands/autoreply.ts` |
| [recipients](./exo.md#recipients) | search, send-as, add-send-as, remove-send-as | `src/providers/exo/commands/recipients.ts` |
| [forwarding](./exo.md#forwarding) | check, allow-mailbox, remove-mailbox | `src/providers/exo/commands/forwarding.ts` |
| [rooms](./exo.md#rooms) | list, processing, calendar-permissions, events, set-calendar-permission, create, set-processing, set-timezone, set-place, diagnose | `src/providers/exo/commands/rooms.ts` |
| [app-access](./exo.md#app-access) | list, test | `src/providers/exo/commands/app-access.ts` |
| [audit](./exo.md#audit) | search | `src/providers/exo/commands/audit.ts` |
| [sharing-policies](./exo.md#sharing-policies) | list, get, create, add-domain, assign | `src/providers/exo/commands/sharing.ts` |
| [quarantine](./exo.md#quarantine) | list, get, release | `src/providers/exo/commands/protection.ts` |
| [allowblock](./exo.md#allowblock) | list, add, remove | `src/providers/exo/commands/protection.ts` |
| [outbound-spam](./exo.md#outbound-spam) | list, get, create, update | `src/providers/exo/commands/protection.ts` |
| [remote-domains](./exo.md#remote-domains) | list, set | `src/providers/exo/commands/protection.ts` |
| [antiphish](./exo.md#antiphish) | list, get, set-exclusions | `src/providers/exo/commands/antiphish.ts` |
| [submissions](./exo.md#submissions) | list, create | `src/providers/exo/commands/antiphish.ts` |

### [Intune](./intune.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [devices](./intune.md#devices) | list, get, search, sync, primary-user, set-primary-user, noncompliant, recovery-keys, rotate-bitlocker, delete, wipe, retire, rename | `src/providers/intune/commands/devices.ts` |
| [compliance](./intune.md#compliance) | why | `src/providers/intune/commands/compliance.ts` |
| [apps](./intune.md#apps) | list, get, required, assign | `src/providers/intune/commands/apps.ts` |
| [win32-apps](./intune.md#win32-apps) | list, upload, update-package, set-requirements, status | `src/providers/intune/commands/apps.ts` |
| [scripts](./intune.md#scripts) | list, get, status | `src/providers/intune/commands/scripts.ts` |
| [remediations](./intune.md#remediations) | list, get, status | `src/providers/intune/commands/remediations.ts` |
| [policies](./intune.md#policies) | list, get, configs | `src/providers/intune/commands/policies.ts` |
| [esp](./intune.md#esp) | list, get, update | `src/providers/intune/commands/esp.ts` |
| [autopilot](./intune.md#autopilot) | list, devices, sync, tag, import, deregister | `src/providers/intune/commands/autopilot.ts` |
| [group](./intune.md#group) | find | `src/providers/intune/commands/lookup.ts` |
| [assignments](./intune.md#assignments) | audit | `src/providers/intune/commands/assignments.ts` |
| [settings](./intune.md#settings) | list, get | — |
| [intents](./intune.md#intents) | list, get | `src/providers/intune/commands/lookup.ts` |
| [updates](./intune.md#updates) | list, get | `src/providers/intune/commands/coverage.ts` |
| [appconfig](./intune.md#appconfig) | list, get | — |
| [appprotection](./intune.md#appprotection) | list, get | `src/providers/intune/commands/coverage.ts` |
| [doctor](./intune.md#doctor) | list | `src/providers/intune/commands/doctor.ts` |
| [audit](./intune.md#audit) | list | `src/providers/intune/commands/audit.ts` |
| [android](./intune.md#android) | list, qr | `src/providers/intune/commands/manage.ts` |
| [app-configs](./intune.md#app-configs) | list, create, assign | `src/providers/intune/commands/manage.ts` |
| [enrolment](./intune.md#enrolment) | restrictions, set-restriction, create-restriction, assign-restriction | `src/providers/intune/commands/enrolment.ts` |
| [update-rings](./intune.md#update-rings) | list, get, create, update, assign, device | `src/providers/intune/commands/update-rings.ts` |
| [filters](./intune.md#filters) | list, get, update | `src/providers/intune/commands/filters.ts` |
| [profiles](./intune.md#profiles) | assign | `src/providers/intune/commands/profiles.ts` |
| [edge](./intune.md#edge) | block-urls, add-block-url, remove-block-url | `src/providers/intune/commands/edge.ts` |
| [cloudpcs](./intune.md#cloudpcs) | list, get, policies, restart, reprovision | `src/providers/intune/commands/cloudpcs.ts` |
| [graph](./intune.md#graph) | get, post, patch, put, delete | — |

### [UniFi Protect](./protect.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [cameras](./protect.md#cameras) | list, get, stats, offline, snapshot | `src/providers/protect/commands/cameras.ts` |
| [nvr](./protect.md#nvr) | list | `src/providers/protect/commands/nvr.ts` |
| [retention](./protect.md#retention) | list, set | `src/providers/protect/commands/nvr.ts` |
| [events](./protect.md#events) | list, thumbnail | `src/providers/protect/commands/events.ts` |
| [footage](./protect.md#footage) | export | `src/providers/protect/commands/footage.ts` |
| [dashboard](./protect.md#dashboard) | list | `src/providers/protect/commands/dashboard.ts` |
| [users](./protect.md#users) | list | `src/providers/protect/commands/admin.ts` |
| [liveviews](./protect.md#liveviews) | list, create, update | `src/providers/protect/commands/admin.ts` |
| [viewports](./protect.md#viewports) | list, set | `src/providers/protect/commands/admin.ts` |
| [backups](./protect.md#backups) | list | `src/providers/protect/commands/admin.ts` |

### [Power BI](./pbi.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [workspaces](./pbi.md#workspaces) | list, members, add-user, update-user, remove-user | `src/providers/pbi/commands/workspaces.ts` |
| [reports](./pbi.md#reports) | list, search, url | `src/providers/pbi/commands/reports.ts` |
| [apps](./pbi.md#apps) | list, users | `src/providers/pbi/commands/apps.ts` |
| [access](./pbi.md#access) | list | `src/providers/pbi/commands/access.ts` |
| [licences](./pbi.md#licences) | list | `src/providers/pbi/commands/licences.ts` |
| [activity](./pbi.md#activity) | list | `src/providers/pbi/commands/activity.ts` |
| [scan](./pbi.md#scan) | workspaces, run | `src/providers/pbi/commands/scan.ts` |
| [api](./pbi.md#api) | get | `src/providers/pbi/commands/scan.ts` |
| [my](./pbi.md#my) | login, logout, whoami, workspaces, reports, datasets, add-workspace-user, update-workspace-user, remove-workspace-user, refresh, refresh-schedule, refreshes, datasources, refresh-status | `src/providers/pbi/commands/my.ts` |
| [gateways](./pbi.md#gateways) | list, datasources | `src/providers/pbi/commands/gateways.ts` |
| [datasets](./pbi.md#datasets) | datasources | `src/providers/pbi/commands/gateways.ts` |

### [Power Platform](./pa.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [environments](./pa.md#environments) | list, get | `src/providers/pa/commands/environments.ts` |
| [flows](./pa.md#flows) | list, get, permissions, export, stop, start, delete, set-owner, runs | `src/providers/pa/commands/flows.ts` |
| [apps](./pa.md#apps) | list, get | `src/providers/pa/commands/apps.ts` |
| [connections](./pa.md#connections) | list | `src/providers/pa/commands/connections.ts` |
| [connrefs](./pa.md#connrefs) | list, set | `src/providers/pa/commands/connections.ts` |

### [PeopleHR](./hr.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [drift](./hr.md#drift) | detect, apply | `src/providers/hr/commands.ts` |
| [absences](./hr.md#absences) | get, summary, team | `src/providers/hr/commands.ts` |
| [org](./hr.md#org) | chain, reports, leadership | `src/providers/hr/commands.ts` |
| [timesheets](./hr.md#timesheets) | get | `src/providers/hr/commands.ts` |
| [lates](./hr.md#lates) | get | `src/providers/hr/commands.ts` |
| [holidays](./hr.md#holidays) | get, balance, team | `src/providers/hr/commands.ts` |
| [otherleave](./hr.md#otherleave) | get | `src/providers/hr/commands.ts` |
| [query](./hr.md#query) | list | `src/providers/hr/commands.ts` |
| [employees](./hr.md#employees) | list, search, get | `src/providers/hr/commands.ts` |
| [starters](./hr.md#starters) | list, recent | `src/providers/hr/commands.ts` |
| [leavers](./hr.md#leavers) | list, recent | `src/providers/hr/commands.ts` |

### [Factory attendance](./attendance.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [terminals](./attendance.md#terminals) | list | `src/providers/attendance/commands.ts` |
| [events](./attendance.md#events) | list | `src/providers/attendance/commands.ts` |
| [summary](./attendance.md#summary) | list | `src/providers/attendance/commands.ts` |
| [exceptions](./attendance.md#exceptions) | list | `src/providers/attendance/commands.ts` |
| [headcount](./attendance.md#headcount) | list | `src/providers/attendance/commands.ts` |

### [Business Central](./bc.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [companies](./bc.md#companies) | list, get | `src/providers/bc/commands.ts` |
| [environments](./bc.md#environments) | list, copy, delete, operations | `src/providers/bc/commands.ts` |
| [entities](./bc.md#entities) | list | `src/providers/bc/commands.ts` |
| [extensions](./bc.md#extensions) | list, get | `src/providers/bc/commands.ts` |
| [query](./bc.md#query) | get | `src/providers/bc/commands.ts` |
| [record](./bc.md#record) | get, create, update, delete, call | `src/providers/bc/commands.ts` |
| [users](./bc.md#users) | list, get, permission-sets, create, update, add-permission, remove-permission, user-setup, warehouse-employees | `src/providers/bc/commands.ts` |
| [apps](./bc.md#apps) | list, updates, upload, scheduled, operations, install, uninstall, update | `src/providers/bc/commands.ts` |
| [health](./bc.md#health) | get | `src/providers/bc/commands.ts` |
| [warehouse](./bc.md#warehouse) | bins, bin-contents, picks, entries, reservations | `src/providers/bc/commands.ts` |
| [jobqueue](./bc.md#jobqueue) | list, errors, restart | `src/providers/bc/commands.ts` |

### [ctxc memories](./ctxc.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [memories](./ctxc.md#memories) | search, recall, get, list, stats | `src/providers/ctxc/commands.ts` |

### [Docs UI](./docs.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [build](./docs.md#build) | list | `src/providers/docs/commands.ts` |
| [serve](./docs.md#serve) | list | `src/providers/docs/commands.ts` |
| [open](./docs.md#open) | list | `src/providers/docs/commands.ts` |
| [search](./docs.md#search) | list | `src/providers/docs/commands.ts` |
| [show](./docs.md#show) | list | `src/providers/docs/commands.ts` |

### [Outlook](./outlook.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [mail](./outlook.md#mail) | list, get, export, headers, search, thread, move, copy, read, unread, flag, categorise, delete, restore, draft, send | `src/providers/outlook/commands/mail.ts` |
| [drafts](./outlook.md#drafts) | create, reply, forward, update, send, list, delete | `src/providers/outlook/commands/drafts.ts` |
| [folders](./outlook.md#folders) | list, get, create, rename, delete | `src/providers/outlook/commands/folders.ts` |
| [attachments](./outlook.md#attachments) | list, extract, get, add, delete | `src/providers/outlook/commands/attachments.ts` |
| [events](./outlook.md#events) | list, get, create, update, delete, respond, availability | `src/providers/outlook/commands/events.ts` |
| [settings](./outlook.md#settings) | get | `src/providers/outlook/commands/settings.ts` |
| [autoreply](./outlook.md#autoreply) | get, set | `src/providers/outlook/commands/settings.ts` |
| [categories](./outlook.md#categories) | list, create, recolour, delete | `src/providers/outlook/commands/settings.ts` |
| [rules](./outlook.md#rules) | list, create, delete | `src/providers/outlook/commands/rules.ts` |
| [contacts](./outlook.md#contacts) | search | `src/providers/outlook/commands/contacts.ts` |
| [triage](./outlook.md#triage) | list | `src/providers/outlook/commands/triage.ts` |
| [signature](./outlook.md#signature) | test | `src/providers/outlook/commands/signature.ts` |

### [Teams](./teams.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [chats](./teams.md#chats) | list, messages, images, send, delete-message, edit-message, react, unreact, create | `src/providers/teams/commands/chats.ts` |
| [presence](./teams.md#presence) | get | `src/providers/teams/commands/chats.ts` |
| [meetings](./teams.md#meetings) | list, transcripts, transcript | `src/providers/teams/commands/meetings.ts` |
| [teams](./teams.md#teams) | archive, unarchive, list, create, delete | `src/providers/teams/commands/teams.ts` |
| [channels](./teams.md#channels) | list, messages, replies, send, edit-message | `src/providers/teams/commands/channels.ts` |
| [files](./teams.md#files) | list, download | `src/providers/teams/commands/files.ts` |
| [policies](./teams.md#policies) | meeting | `src/providers/teams/commands/policies.ts` |
| [app-access](./teams.md#app-access) | list, create, add-app, grant, revoke, test | `src/providers/teams/commands/policies.ts` |
| [calls](./teams.md#calls) | list, get, quality | `src/providers/teams/commands/calls.ts` |

### [Yodeck](./yodeck.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [players](./yodeck.md#players) | list, get | — |
| [doctor](./yodeck.md#doctor) | list | — |

### [Purview](./purview.md)

| Resource | Actions | Source |
|----------|---------|--------|
| [retention](./purview.md#retention) | list | — |
| [labels](./purview.md#labels) | list | — |

## Key Source Files

| File | Purpose |
|------|---------|
| `src/index.ts` | Entry point, provider registration |
| `src/cli.ts` | Argument parser, action whitelist |
| `src/core/types.ts` | `CommandDef`, `ParsedArgs`, `OutputConfig` |
| `src/core/http.ts` | HTTP client with retry/backoff |
| `src/core/auth.ts` | Graph API token caching |
| `src/core/output.ts` | Result formatting (human/AI/JSON) |
| `src/core/cache.ts` | Response caching |
| `src/core/errors.ts` | Error types |
| `src/core/secrets.ts` | PIN-encrypted secret store |
| `src/core/setup/` | Interactive setup wizard system |
| `src/providers/base.ts` | `BaseProvider` contract |
| `src/providers/registry.ts` | Provider factory registry |
| `src/providers/rmm/client.ts` | Tactical RMM API client |
| `src/providers/entra/client.ts` | Entra ID API client |
| `src/providers/dokploy/client.ts` | Dokploy API client |
| `src/providers/bw/client.ts` | Bitwarden API client |
| `src/providers/sp/client.ts` | SharePoint API client |
| `src/providers/unifi/client.ts` | UniFi Network API client |
| `src/providers/wrike/client.ts` | Wrike API client |
| `src/providers/az/client.ts` | Azure CLI API client |
| `src/providers/exo/client.ts` | Exchange Online API client |
| `src/providers/intune/client.ts` | Intune API client |
| `src/providers/protect/client.ts` | UniFi Protect API client |
| `src/providers/pbi/client.ts` | Power BI API client |
| `src/providers/pa/client.ts` | Power Platform API client |
| `src/providers/hr/client.ts` | PeopleHR API client |
| `src/providers/attendance/client.ts` | Factory attendance API client |
| `src/providers/bc/client.ts` | Business Central API client |
| `src/providers/ctxc/client.ts` | ctxc memories API client |
| `src/providers/docs/client.ts` | Docs UI API client |
| `src/providers/outlook/client.ts` | Outlook API client |
| `src/providers/teams/client.ts` | Teams API client |
| `src/providers/yodeck/client.ts` | Yodeck API client |
| `src/providers/purview/client.ts` | Purview API client |

## Command Tree

```
its
├── rmm
│   ├── agents
│   │   ├── (list)
│   │   ├── stale
│   │   ├── search <query>
│   │   ├── get <agent>
│   │   ├── ping <agent>
│   │   ├── reboot <agent>
│   │   ├── update <agent>
│   │   ├── remove <agent>
│   │   ├── prune
│   │   ├── run <agent>
│   │   ├── history <agent>
│   │   ├── notes <agent>
│   │   ├── pending <agent>
│   │   ├── wake <agent>
│   │   ├── edit <agent>
│   │   ├── refresh <agent>
│   │   └── eventlog <agent>
│   ├── dashboard (list)
│   ├── clients
│   │   ├── (list)
│   │   ├── create
│   │   └── delete <client>
│   ├── sites
│   │   ├── (list)
│   │   ├── create
│   │   └── delete <site_id>
│   ├── processes
│   │   ├── (list) <agent>
│   │   ├── top <agent>
│   │   └── kill <agent>
│   ├── services
│   │   ├── (list) <agent>
│   │   ├── get <agent>
│   │   ├── control <agent>
│   │   ├── enable <agent>
│   │   └── disable <agent>
│   ├── updates
│   │   ├── report
│   │   ├── (list) <agent>
│   │   ├── scan [agent]
│   │   ├── install [agent]
│   │   ├── approve <agent>
│   │   └── defer <agent>
│   ├── software
│   │   ├── (list) <agent>
│   │   ├── search <query>
│   │   └── uninstall <agent> <name>
│   ├── alerts
│   │   ├── (list)
│   │   ├── get <alert_id>
│   │   ├── resolve <alert_id>
│   │   ├── snooze <alert_id>
│   │   └── unsnooze <alert_id>
│   ├── scripts
│   │   ├── (list)
│   │   ├── get <script_id>
│   │   ├── run [agent]
│   │   ├── upload-local <agent> <path>
│   │   ├── delete <script_id>
│   │   └── upsert <name> <path>
│   ├── checks
│   │   ├── (list) <agent>
│   │   ├── failing
│   │   ├── results <agent>
│   │   ├── run <agent>
│   │   ├── create <agent>
│   │   ├── edit [agent]
│   │   └── delete [agent_id]
│   ├── tasks
│   │   ├── (list) [agent]
│   │   ├── create [agent]
│   │   ├── edit
│   │   └── delete
│   ├── policies
│   │   ├── (list)
│   │   ├── get <policy_id>
│   │   ├── checks <policy_id>
│   │   ├── add-check <policy_id>
│   │   └── patch-policy <policy_id>
│   ├── diagnostics (list) <agent>
│   ├── doctor (list)
│   ├── custom-fields
│   │   ├── (list)
│   │   └── set <agent> <field> <value>
│   ├── accounts
│   │   ├── roles
│   │   ├── users
│   │   ├── apikeys
│   │   └── provision <name>
│   ├── terminal
│   │   ├── (list) <agent>
│   │   ├── login
│   │   ├── status
│   │   └── logout
│   ├── printers
│   │   ├── set-default <agent> <printer>
│   │   ├── set-driver <agent> <printer> <driver>
│   │   ├── set-port <agent> <printer> <port>
│   │   ├── (list) <agent>
│   │   ├── clear-queue <agent>
│   │   ├── drivers <agent>
│   │   ├── remove-driver <agent> <driver>
│   │   ├── add <agent>
│   │   └── remove <agent> <name>
│   ├── dell updates <agent>
│   ├── firewall
│   │   ├── (list) <agent>
│   │   ├── add <agent>
│   │   └── remove <agent> <name>
│   └── bitlocker
│       ├── suspend <agent>
│       └── resume <agent>
├── entra
│   ├── health
│   │   ├── overview
│   │   └── issues
│   ├── messages (list)
│   ├── users
│   │   ├── (list)
│   │   ├── update <id>
│   │   ├── photo <user>
│   │   ├── set-photo <user>
│   │   ├── search <query>
│   │   ├── get <id>
│   │   ├── groups <id>
│   │   ├── chain <id>
│   │   ├── licences <id>
│   │   ├── invite
│   │   ├── create
│   │   ├── enable <id>
│   │   ├── bootstrap-admin <id>
│   │   ├── stale
│   │   ├── disable <id>
│   │   ├── revoke-sessions <id>
│   │   ├── set-password <id>
│   │   ├── delete <id>
│   │   ├── transfer <id>
│   │   └── reinstate <id>
│   ├── groups
│   │   ├── (list)
│   │   ├── search <query>
│   │   ├── get <group_id>
│   │   ├── members <group_id>
│   │   ├── create
│   │   ├── owners <group_id>
│   │   ├── add-owner <group_id>
│   │   ├── remove-owner <group_id>
│   │   ├── add-member <group_id>
│   │   ├── remove-member <group_id>
│   │   ├── edit-rule <group_id>
│   │   ├── make-dynamic <group_id>
│   │   └── audit-rules [group_id]
│   ├── licences
│   │   ├── (list)
│   │   ├── assign <user_id>
│   │   ├── remove <user_id>
│   │   ├── user <user_id>
│   │   ├── users <sku>
│   │   ├── unlicensed
│   │   ├── audit
│   │   └── waste
│   ├── roles
│   │   ├── (list)
│   │   ├── members <role>
│   │   ├── assign <user>
│   │   ├── remove <user>
│   │   └── assignments
│   ├── signin
│   │   ├── (list)
│   │   ├── summary <user_id>
│   │   ├── explain <id>
│   │   └── suspicious
│   ├── tap
│   │   ├── create <user_id>
│   │   ├── (list) <user_id>
│   │   └── revoke <user_id> <method_id>
│   ├── ca
│   │   ├── (list)
│   │   ├── enabled
│   │   ├── get <id_or_name>
│   │   ├── patch <id_or_name>
│   │   ├── exclude-guests <id_or_name>
│   │   ├── create
│   │   ├── delete <id_or_name>
│   │   ├── exclude-user <id_or_name> <user>
│   │   ├── unexclude-user <id_or_name> <user>
│   │   ├── why-blocked <user>
│   │   ├── report-only [policy]
│   │   ├── named-locations
│   │   ├── create-named-location <name>
│   │   └── update-named-location <location>
│   ├── authmethods
│   │   ├── require-reregister <user_id>
│   │   ├── user <user_id>
│   │   ├── remove <user_id>
│   │   ├── mfa-state <user_id>
│   │   ├── set-mfa-state <user_id>
│   │   ├── sspr <user_id>
│   │   ├── report
│   │   ├── policy
│   │   ├── get <method>
│   │   ├── enable <method>
│   │   ├── disable <method>
│   │   ├── patch <method>
│   │   ├── migration
│   │   └── campaign
│   ├── sspr (list)
│   ├── consent
│   │   ├── (list) <client_app_id>
│   │   ├── add-scope <client_app_id> <scopes>
│   │   ├── remove-scope <client_app_id> <scopes>
│   │   ├── app-roles <client_app_id>
│   │   ├── app-role-grant <client_app_id> <role>
│   │   └── app-role-revoke <client_app_id> <assignment_id>
│   ├── xtenant
│   │   ├── default
│   │   ├── trust-mfa <on_off>
│   │   ├── trust-device <on_off>
│   │   ├── partners
│   │   ├── partner-add <tenant_id>
│   │   └── partner-set <tenant_id>
│   ├── audit (list)
│   ├── security
│   │   ├── risky
│   │   ├── mfa <user_id>
│   │   └── admin-mfa
│   ├── directory
│   │   ├── org
│   │   ├── domains
│   │   ├── deleted
│   │   ├── tree <user_id>
│   │   ├── summary
│   │   └── app-usage
│   ├── devices
│   │   ├── join-policy
│   │   ├── join-policy-set
│   │   ├── (list)
│   │   ├── search <query>
│   │   ├── get <device>
│   │   └── delete <device>
│   ├── onboarding
│   │   ├── summary <user_id>
│   │   ├── copy-groups
│   │   └── convert-mailbox <user_id>
│   ├── offboarding
│   │   ├── summary <user_id>
│   │   └── run <user_id>
│   ├── break-glass audit
│   ├── whoami show
│   ├── doctor (list)
│   ├── apps
│   │   ├── register <name>
│   │   ├── add-cert <app>
│   │   ├── remove-cert <app> <cert>
│   │   ├── remove-password <app> <key_id>
│   │   ├── remove-permission <app> <permissions>
│   │   ├── add-password <app>
│   │   ├── secrets
│   │   ├── rotate <app>
│   │   ├── plan
│   │   ├── apply
│   │   ├── permissions <app>
│   │   ├── export <appIds>
│   │   ├── audit
│   │   ├── usage
│   │   ├── assignments <app>
│   │   ├── assign <app>
│   │   └── unassign <app>
│   ├── admin-bootstrap run <user_id>
│   ├── pim
│   │   ├── (list)
│   │   ├── activate <role>
│   │   ├── deactivate <role>
│   │   ├── assign <user>
│   │   ├── unassign <user>
│   │   ├── eligible [user]
│   │   ├── settings <role>
│   │   └── set <role>
│   ├── sync
│   │   ├── status <app>
│   │   ├── logs <app>
│   │   └── provision <app>
│   └── graph
│       ├── get <path>
│       ├── post <path>
│       ├── patch <path>
│       ├── put <path>
│       └── delete <path>
├── dokploy
│   ├── projects
│   │   ├── (list)
│   │   ├── get <projectId>
│   │   ├── create
│   │   └── delete <projectId>
│   ├── apps
│   │   ├── (list)
│   │   ├── get <applicationId>
│   │   ├── create
│   │   ├── delete <applicationId>
│   │   ├── deploy <app>
│   │   ├── stop <applicationId>
│   │   ├── start <applicationId>
│   │   ├── restart <applicationId>
│   │   ├── set-auto-deploy <app> <state>
│   │   ├── set-registry <app> <registryId>
│   │   ├── set-limits <app>
│   │   ├── set-source <app>
│   │   ├── set-build <app>
│   │   ├── rebuild <app>
│   │   ├── wait-deploy <app>
│   │   ├── redeploy <applicationId>
│   │   ├── logs <app>
│   │   ├── monitoring <app>
│   │   ├── traefik <app>
│   │   ├── status <app>
│   │   ├── clone <source> <newName>
│   │   ├── shell <app> [cmd]
│   │   ├── migrate <app>
│   │   ├── env-runtime <app>
│   │   ├── apply-env <app>
│   │   ├── health
│   │   ├── env-drift
│   │   ├── doctor <app>
│   │   ├── bootstrap <name>
│   │   ├── cert-status <app>
│   │   └── deploy-url <app>
│   ├── databases
│   │   ├── (list)
│   │   ├── url <id>
│   │   ├── get
│   │   ├── sql <database> [query]
│   │   ├── create
│   │   ├── deploy <databaseId>
│   │   ├── stop <databaseId>
│   │   ├── update <database>
│   │   └── delete <databaseId>
│   ├── deployments
│   │   ├── (list) <applicationId>
│   │   ├── logs <deploymentId>
│   │   ├── queue
│   │   └── kill <deploymentId>
│   ├── domains
│   │   ├── (list) <applicationId>
│   │   ├── create <applicationId>
│   │   ├── check [host]
│   │   └── delete <domainId>
│   ├── env
│   │   ├── (list) <applicationId>
│   │   ├── push <applicationId>
│   │   ├── set <applicationId> <pairs>
│   │   ├── unset <applicationId> <keys>
│   │   ├── pull <applicationId>
│   │   ├── copy <srcApp> <dstApp>
│   │   └── reveal <applicationId> <key>
│   ├── environments
│   │   ├── (list) <projectId>
│   │   ├── env <environmentId>
│   │   ├── push <environmentId>
│   │   ├── pull <environmentId>
│   │   └── set <environmentId> <pairs>
│   ├── registries (list)
│   ├── destinations (list)
│   ├── notifications (list)
│   ├── dashboard (list)
│   ├── mounts
│   │   ├── (list) <app>
│   │   ├── add <app>
│   │   ├── update <mountId>
│   │   └── remove <mountId>
│   ├── webhook
│   │   ├── check <app>
│   │   ├── setup <app>
│   │   └── (list) <app>
│   ├── nodes
│   │   ├── (list)
│   │   ├── info <nodeId>
│   │   ├── apps
│   │   └── stats
│   ├── cluster join-token
│   ├── containers
│   │   ├── (list)
│   │   ├── config <containerId>
│   │   ├── start <containerId>
│   │   ├── stop <containerId>
│   │   ├── restart <containerId>
│   │   ├── kill <containerId>
│   │   └── remove <containerId>
│   ├── maintenance
│   │   ├── disk
│   │   ├── web
│   │   ├── traefik
│   │   ├── clean
│   │   └── time
│   ├── traefik
│   │   ├── logs
│   │   └── acme
│   ├── github
│   │   ├── providers
│   │   ├── repos <githubId>
│   │   └── branches <owner> <repo>
│   ├── users
│   │   ├── (list)
│   │   ├── me
│   │   ├── invite
│   │   └── remove <userId>
│   ├── orgs
│   │   ├── (list)
│   │   └── active
│   ├── compose
│   │   ├── get <composeId>
│   │   ├── services <composeId>
│   │   ├── config <composeId>
│   │   ├── deploy <composeId>
│   │   ├── stop <composeId>
│   │   ├── redeploy <composeId>
│   │   ├── delete <composeId>
│   │   └── create <name> <projectId>
│   ├── backup
│   │   ├── create
│   │   ├── get <backupId>
│   │   ├── update <backupId>
│   │   ├── files <destinationId>
│   │   ├── restore
│   │   ├── run <backupId>
│   │   └── delete <backupId>
│   ├── schedule
│   │   ├── (list) <id>
│   │   ├── get <scheduleId>
│   │   ├── run <scheduleId>
│   │   ├── delete <scheduleId>
│   │   └── create <id> <name> <cron> <command>
│   └── git
│       ├── (list)
│       ├── setup
│       └── delete <id>
├── bw
│   ├── items
│   │   ├── (list)
│   │   ├── search <query>
│   │   ├── find-login [query]
│   │   ├── get <id>
│   │   ├── shape <item>
│   │   ├── passkeys <item>
│   │   ├── remove-passkey <item>
│   │   ├── attachments <id>
│   │   ├── attach <id> <file>
│   │   ├── download <id> <attachment>
│   │   ├── detach <id> <attachment>
│   │   ├── totp <query>
│   │   ├── trash
│   │   ├── recent
│   │   ├── favourites
│   │   ├── create <name>
│   │   ├── update <id>
│   │   ├── share <id>
│   │   ├── move <id> [folder]
│   │   ├── delete <id>
│   │   ├── restore <id>
│   │   ├── purge <id>
│   │   ├── export
│   │   └── import <file>
│   ├── folders
│   │   ├── (list)
│   │   ├── get <name>
│   │   ├── summary
│   │   ├── create <name>
│   │   └── delete <name>
│   ├── organisations
│   │   ├── (list)
│   │   ├── members <organisation>
│   │   ├── confirm <organisation> <member>
│   │   ├── invite <organisation> <email>
│   │   └── revoke <organisation> <member>
│   ├── collections
│   │   ├── (list)
│   │   ├── create <organisation> <name>
│   │   ├── update <organisation> <collection>
│   │   └── delete <organisation> <collection>
│   ├── password (list) <query>
│   ├── profile (list)
│   ├── dashboard (list)
│   ├── pin reset
│   ├── session
│   │   ├── unlock
│   │   ├── lock
│   │   ├── (list)
│   │   └── serve
│   ├── vaults
│   │   ├── (list)
│   │   ├── create <name>
│   │   └── delete <name>
│   ├── audit
│   │   ├── (list)
│   │   ├── weak
│   │   ├── reused
│   │   ├── exposed
│   │   ├── duplicates
│   │   ├── unfiled
│   │   ├── cleanup
│   │   └── vault-report
│   ├── generate
│   │   ├── password
│   │   └── passphrase
│   ├── sends
│   │   ├── (list)
│   │   ├── get <id>
│   │   ├── create [name]
│   │   ├── update <id>
│   │   ├── delete <id>
│   │   ├── remove-password <id>
│   │   └── receive <url>
│   ├── sync (list)
│   ├── compat
│   │   ├── status
│   │   ├── install
│   │   └── uninstall
│   ├── doctor (list)
│   └── search (list) <query>
├── sp
│   ├── sites
│   │   ├── (list)
│   │   ├── get <siteId>
│   │   ├── search <query>
│   │   ├── root
│   │   ├── subsites <siteId>
│   │   ├── structure <siteId>
│   │   └── storage [siteId]
│   ├── drives
│   │   ├── (list) <siteId>
│   │   ├── root <siteId>
│   │   ├── folder <siteId>
│   │   ├── get <siteId>
│   │   └── recent <siteId>
│   ├── lists
│   │   ├── (list) <siteId>
│   │   ├── get <siteId>
│   │   ├── columns <siteId>
│   │   ├── items <siteId>
│   │   ├── create-item <siteId>
│   │   ├── update-item <siteId>
│   │   └── delete-item <siteId>
│   ├── libraries
│   │   ├── settings <site> <library>
│   │   └── set <site> <library>
│   ├── files
│   │   ├── checked-out <site> <library>
│   │   ├── check-in <site> <library> [path]
│   │   ├── download
│   │   ├── upload <siteId>
│   │   ├── folder <siteId>
│   │   ├── delete <siteId>
│   │   ├── share <siteId>
│   │   ├── copy <siteId>
│   │   ├── move <siteId>
│   │   ├── checkout <siteId>
│   │   ├── checkin <siteId>
│   │   ├── versions <siteId>
│   │   └── restore <siteId>
│   ├── search (list) <query>
│   ├── permissions
│   │   ├── find-group <groupId>
│   │   ├── roles [site]
│   │   ├── (list) <siteId>
│   │   ├── item <siteId>
│   │   ├── share <siteId>
│   │   ├── links <siteId>
│   │   ├── grant-app <siteId>
│   │   ├── remove <siteId>
│   │   ├── grant <site> <item>
│   │   ├── revoke <site> <item>
│   │   ├── inheritance <site> <target>
│   │   ├── set-level <site>
│   │   ├── break-inheritance <site> <target>
│   │   └── restore-inheritance <site> <target>
│   ├── links activity <siteId> [path]
│   ├── groups
│   │   ├── (list) <site>
│   │   ├── members <site> <group>
│   │   ├── add-member <site> <group> <principal>
│   │   └── remove-member <site> <group> <principal>
│   ├── recycle-bin (list) <site>
│   ├── onenote
│   │   ├── notebooks
│   │   ├── sections <notebook_id>
│   │   ├── pages <section_id>
│   │   └── page <page_id>
│   ├── pages
│   │   ├── (list) <siteId>
│   │   ├── get <siteId>
│   │   ├── create <site>
│   │   └── publish <site> <page>
│   ├── dashboard (list)
│   └── graph
│       ├── get <path>
│       ├── post <path>
│       ├── patch <path>
│       ├── put <path>
│       └── delete <path>
├── unifi
│   ├── sites
│   │   ├── (list)
│   │   ├── health
│   │   └── sysinfo
│   ├── aps
│   │   ├── (list)
│   │   └── set-radio <ap>
│   ├── devices
│   │   ├── (list)
│   │   ├── get <mac>
│   │   ├── ports <device>
│   │   ├── restart <mac>
│   │   ├── locate <mac>
│   │   ├── upgrade <mac>
│   │   ├── provision <mac>
│   │   ├── power-cycle
│   │   ├── set-port-profile <switch>
│   │   ├── leds
│   │   └── poe
│   ├── clients
│   │   ├── (list)
│   │   ├── get <mac>
│   │   ├── search <query>
│   │   ├── locate [query]
│   │   ├── inventory
│   │   ├── set-alias <mac> [alias]
│   │   ├── set-note <mac> [note]
│   │   ├── set-fixed-ip <mac> [ip]
│   │   ├── block <mac>
│   │   ├── unblock <mac>
│   │   ├── reconnect <mac>
│   │   └── offline
│   ├── guests
│   │   ├── authorise <mac>
│   │   └── unauthorise <mac>
│   ├── networks (list)
│   ├── wlans
│   │   ├── (list)
│   │   ├── get <wlan>
│   │   ├── set <wlan_id>
│   │   ├── toggle <wlan_id>
│   │   └── password <wlan_id>
│   ├── firewall
│   │   ├── (list)
│   │   └── groups
│   ├── routes (list)
│   ├── portforwards
│   │   ├── (list)
│   │   └── toggle <id>
│   ├── port-forwards
│   │   ├── (list)
│   │   └── toggle <id>
│   ├── ports (list)
│   ├── events (list)
│   ├── alarms
│   │   ├── (list)
│   │   ├── count
│   │   └── archive
│   ├── rogue (list)
│   ├── vouchers
│   │   ├── (list)
│   │   ├── create
│   │   └── revoke <id>
│   ├── dashboard (list)
│   ├── port-profiles (list)
│   ├── audit (list)
│   └── snmp
│       ├── (list)
│       └── set
├── wrike
│   ├── tickets
│   │   ├── (list)
│   │   ├── stats
│   │   ├── active
│   │   ├── mine
│   │   ├── get <idOrPermalink>
│   │   ├── audit <idOrPermalink>
│   │   ├── search <query>
│   │   ├── create
│   │   ├── set-custom-field <taskId> <field> <value>
│   │   ├── set-due <taskId> <dueDate>
│   │   ├── assign <taskId> <userId>
│   │   ├── unassign <taskId> <userId>
│   │   ├── update-title <taskId> <title>
│   │   ├── update-importance <taskId> <importance>
│   │   ├── update-status <taskId> <status>
│   │   ├── update-description <taskId> [text]
│   │   ├── add-comment <taskId> [text]
│   │   ├── update-comment <commentId> [text]
│   │   ├── delete-comment <commentId>
│   │   ├── narrative [taskId]
│   │   ├── attachments <taskId>
│   │   ├── download <taskId> [attachmentId]
│   │   └── attach <taskId> <filePath>
│   ├── tasks
│   │   ├── (list) <folder>
│   │   ├── search <query>
│   │   ├── get <idOrPermalink>
│   │   ├── create <folder>
│   │   ├── set-due <taskId> <dueDate>
│   │   ├── update-title <taskId> <title>
│   │   ├── update-importance <taskId> <importance>
│   │   ├── update-status <taskId> <status>
│   │   ├── update-description <taskId> [text]
│   │   ├── add-comment <taskId> [text]
│   │   ├── attach <taskId> <filePath>
│   │   └── delete <taskId>
│   ├── projects
│   │   ├── (list)
│   │   ├── search <query>
│   │   └── tasks <project>
│   ├── contacts
│   │   ├── (list)
│   │   ├── search <query>
│   │   ├── find [query]
│   │   └── get <user_id>
│   ├── groups
│   │   ├── (list)
│   │   ├── members <group>
│   │   ├── for <contact>
│   │   ├── add-member <group> <contact>
│   │   └── remove-member <group> <contact>
│   ├── audit log
│   ├── access
│   │   ├── drift
│   │   ├── last-seen
│   │   └── admins
│   ├── forms
│   │   ├── (list)
│   │   └── get <form>
│   ├── spaces (list)
│   ├── folders (list) <space>
│   ├── workflows (list)
│   ├── custom-fields (list)
│   ├── item-types (list)
│   ├── onboarding get <permalink>
│   ├── leavers
│   │   ├── (list)
│   │   ├── complete <idOrPermalink>
│   │   └── get <idOrPermalink>
│   ├── dashboard (list)
│   └── auth
│       ├── login
│       ├── logout
│       └── status
├── az
│   ├── account
│   │   ├── (list)
│   │   ├── get
│   │   └── set <subscription>
│   ├── groups (list)
│   ├── resources
│   │   ├── (list)
│   │   └── get <id>
│   ├── vm
│   │   ├── (list)
│   │   ├── get <name>
│   │   ├── start <name>
│   │   ├── stop <name>
│   │   ├── restart <name>
│   │   └── deallocate <name>
│   ├── storage (list)
│   ├── keyvault
│   │   ├── (list)
│   │   └── secrets <vault>
│   ├── nsg
│   │   ├── (list)
│   │   └── get <name>
│   ├── vnet
│   │   ├── (list)
│   │   └── get <name>
│   ├── webapp
│   │   ├── (list)
│   │   ├── get <name>
│   │   └── restart <name>
│   ├── cost summary
│   ├── advisor (list)
│   ├── role-assignments
│   │   ├── (list)
│   │   ├── create
│   │   └── delete <assignment_id>
│   ├── role-definitions (list)
│   └── appinsights
│       ├── (list)
│       └── query <component> <kql>
├── exo
│   ├── groups
│   │   ├── (list)
│   │   ├── get <group>
│   │   ├── members <group>
│   │   ├── create <name>
│   │   ├── delete <group>
│   │   ├── add-member <group> <member>
│   │   └── remove-member <group> <member>
│   ├── mailboxes
│   │   ├── set-inbox-rule <mailbox> <rule>
│   │   ├── (list)
│   │   ├── get <mailbox>
│   │   ├── stats <mailbox>
│   │   ├── message-config <mailbox>
│   │   ├── create <name> <alias>
│   │   ├── permissions <mailbox>
│   │   ├── add-permission <mailbox> <user>
│   │   ├── remove-permission <mailbox> <user>
│   │   ├── forwarding <mailbox>
│   │   ├── inbox-rules <mailbox>
│   │   ├── remove-inbox-rule <mailbox> <rule>
│   │   ├── user-access <user>
│   │   ├── add-alias <mailbox> <address>
│   │   ├── remove-alias <mailbox> <address>
│   │   ├── set-primary <mailbox> <address>
│   │   ├── set-forwarding <mailbox> <target>
│   │   ├── clear-forwarding <mailbox>
│   │   ├── set-type <mailbox> <type>
│   │   ├── set-visibility <mailbox>
│   │   ├── delete <mailbox>
│   │   ├── archive <mailbox-or-enable> [mailbox]
│   │   ├── retention-policy <mailbox>
│   │   └── set-retention-policy <mailbox> <policy>
│   ├── inbox-rules set <mailbox> <rule>
│   ├── rules
│   │   ├── (list)
│   │   ├── get <name>
│   │   ├── audit
│   │   ├── create <name>
│   │   ├── set-exceptions <rule>
│   │   ├── disable <name>
│   │   └── enable <name>
│   ├── transport-rules
│   │   ├── (list)
│   │   ├── get <name>
│   │   ├── create <name>
│   │   ├── set-exceptions <rule>
│   │   ├── disable <name>
│   │   └── enable <name>
│   ├── domains (list)
│   ├── dkim
│   │   ├── (list)
│   │   ├── get <domain>
│   │   ├── rotate <domain>
│   │   ├── enable <domain>
│   │   └── disable <domain>
│   ├── trace
│   │   ├── (list)
│   │   ├── detail <trace-id> <recipient>
│   │   ├── historical
│   │   └── historical-status <job-id>
│   ├── autoreply
│   │   ├── get <mailbox>
│   │   ├── enable <mailbox>
│   │   └── disable <mailbox>
│   ├── recipients
│   │   ├── search <query>
│   │   ├── send-as <identity>
│   │   ├── add-send-as <identity> <trustee>
│   │   └── remove-send-as <identity> <trustee>
│   ├── forwarding
│   │   ├── check [upn]
│   │   ├── allow-mailbox <mailbox> <policy>
│   │   └── remove-mailbox <mailbox> <policy>
│   ├── rooms
│   │   ├── (list)
│   │   ├── processing <room>
│   │   ├── calendar-permissions <room>
│   │   ├── events <room>
│   │   ├── set-calendar-permission <room> <user>
│   │   ├── create <name>
│   │   ├── set-processing <room>
│   │   ├── set-timezone <room> <timezone>
│   │   ├── set-place <room>
│   │   └── diagnose <room>
│   ├── app-access
│   │   ├── (list)
│   │   └── test <appId> <mailbox>
│   ├── audit search
│   ├── sharing-policies
│   │   ├── (list)
│   │   ├── get <name>
│   │   ├── create <name>
│   │   ├── add-domain <name>
│   │   └── assign <name>
│   ├── quarantine
│   │   ├── (list)
│   │   ├── get <identity>
│   │   └── release <identity>
│   ├── allowblock
│   │   ├── (list)
│   │   ├── add <entry>
│   │   └── remove <id>
│   ├── outbound-spam
│   │   ├── (list)
│   │   ├── get <policy>
│   │   ├── create <name>
│   │   └── update <policy>
│   ├── remote-domains
│   │   ├── (list)
│   │   └── set <domain>
│   ├── antiphish
│   │   ├── (list)
│   │   ├── get <policy>
│   │   └── set-exclusions <policy>
│   └── submissions
│       ├── (list)
│       └── create
├── intune
│   ├── devices
│   │   ├── (list)
│   │   ├── get <device>
│   │   ├── search <query>
│   │   ├── sync <id>
│   │   ├── primary-user <device>
│   │   ├── set-primary-user <device> <user>
│   │   ├── noncompliant
│   │   ├── recovery-keys [device]
│   │   ├── rotate-bitlocker <device>
│   │   ├── delete <device>
│   │   ├── wipe <device>
│   │   ├── retire <device>
│   │   └── rename <device> <new_name>
│   ├── compliance why <device>
│   ├── apps
│   │   ├── (list)
│   │   ├── get <id>
│   │   ├── required
│   │   └── assign <app>
│   ├── win32-apps
│   │   ├── (list)
│   │   ├── upload <file>
│   │   ├── update-package <app> <file>
│   │   ├── set-requirements <app>
│   │   └── status <app>
│   ├── scripts
│   │   ├── (list)
│   │   ├── get <id>
│   │   └── status <id>
│   ├── remediations
│   │   ├── (list)
│   │   ├── get <id>
│   │   └── status <id>
│   ├── policies
│   │   ├── (list)
│   │   ├── get <id>
│   │   └── configs
│   ├── esp
│   │   ├── (list)
│   │   ├── get <id>
│   │   └── update [id]
│   ├── autopilot
│   │   ├── (list)
│   │   ├── devices
│   │   ├── sync
│   │   ├── tag <serial> [tag]
│   │   ├── import
│   │   └── deregister <serial>
│   ├── group find <groupId>
│   ├── assignments audit
│   ├── settings
│   │   ├── (list)
│   │   └── get <id>
│   ├── intents
│   │   ├── (list)
│   │   └── get <id>
│   ├── updates
│   │   ├── (list)
│   │   └── get <id>
│   ├── appconfig
│   │   ├── (list)
│   │   └── get <id>
│   ├── appprotection
│   │   ├── (list)
│   │   └── get <id>
│   ├── doctor (list)
│   ├── audit (list)
│   ├── android
│   │   ├── (list)
│   │   └── qr <profile>
│   ├── app-configs
│   │   ├── (list)
│   │   ├── create
│   │   └── assign <config_id>
│   ├── enrolment
│   │   ├── restrictions
│   │   ├── set-restriction <config>
│   │   ├── create-restriction
│   │   └── assign-restriction <config>
│   ├── update-rings
│   │   ├── (list)
│   │   ├── get <ring>
│   │   ├── create <name>
│   │   ├── update <ring>
│   │   ├── assign <ring>
│   │   └── device <device>
│   ├── filters
│   │   ├── (list)
│   │   ├── get <filter>
│   │   └── update <filter>
│   ├── profiles assign <profile>
│   ├── edge
│   │   ├── block-urls
│   │   ├── add-block-url <url>
│   │   └── remove-block-url <url>
│   ├── cloudpcs
│   │   ├── (list)
│   │   ├── get <pc>
│   │   ├── policies
│   │   ├── restart <pc>
│   │   └── reprovision <pc>
│   └── graph
│       ├── get <path>
│       ├── post <path>
│       ├── patch <path>
│       ├── put <path>
│       └── delete <path>
├── protect
│   ├── cameras
│   │   ├── (list)
│   │   ├── get <id>
│   │   ├── stats
│   │   ├── offline
│   │   └── snapshot <camera_id>
│   ├── nvr (list)
│   ├── retention
│   │   ├── (list)
│   │   └── set
│   ├── events
│   │   ├── (list)
│   │   └── thumbnail <event_id>
│   ├── footage export <camera>
│   ├── dashboard (list)
│   ├── users (list)
│   ├── liveviews
│   │   ├── (list)
│   │   ├── create
│   │   └── update
│   ├── viewports
│   │   ├── (list)
│   │   └── set
│   └── backups (list)
├── pbi
│   ├── workspaces
│   │   ├── (list)
│   │   ├── members <workspace_id>
│   │   ├── add-user <workspace_id>
│   │   ├── update-user <workspace_id>
│   │   └── remove-user <workspace_id>
│   ├── reports
│   │   ├── (list)
│   │   ├── search <query>
│   │   └── url <report_id>
│   ├── apps
│   │   ├── (list)
│   │   └── users <app_id>
│   ├── access (list)
│   ├── licences (list)
│   ├── activity (list)
│   ├── scan
│   │   ├── workspaces
│   │   └── run
│   ├── api get <path>
│   ├── my
│   │   ├── login
│   │   ├── logout
│   │   ├── whoami
│   │   ├── workspaces
│   │   ├── reports
│   │   ├── datasets
│   │   ├── add-workspace-user <workspace_id>
│   │   ├── update-workspace-user <workspace_id>
│   │   ├── remove-workspace-user <workspace_id>
│   │   ├── refresh <dataset_id>
│   │   ├── refresh-schedule <dataset_id>
│   │   ├── refreshes <dataset_id>
│   │   ├── datasources <dataset_id>
│   │   └── refresh-status
│   ├── gateways
│   │   ├── (list)
│   │   └── datasources <gateway>
│   └── datasets datasources <workspace> <dataset>
├── pa
│   ├── environments
│   │   ├── (list)
│   │   └── get <environment_id>
│   ├── flows
│   │   ├── (list)
│   │   ├── get <flow_id>
│   │   ├── permissions <flow_id>
│   │   ├── export <flow_id>
│   │   ├── stop <flow_id>
│   │   ├── start <flow_id>
│   │   ├── delete <flow_id>
│   │   ├── set-owner <flow_id>
│   │   └── runs <flow_id>
│   ├── apps
│   │   ├── (list)
│   │   └── get <app>
│   ├── connections (list)
│   └── connrefs
│       ├── (list)
│       └── set <reference_id>
├── hr
│   ├── drift
│   │   ├── detect
│   │   └── apply
│   ├── absences
│   │   ├── get <employee>
│   │   ├── summary <employee>
│   │   └── team
│   ├── org
│   │   ├── chain <employee>
│   │   ├── reports <employee>
│   │   └── leadership
│   ├── timesheets get <employee>
│   ├── lates get <employee>
│   ├── holidays
│   │   ├── get <employee>
│   │   ├── balance <employee>
│   │   └── team [manager]
│   ├── otherleave get <employee>
│   ├── query (list) <name>
│   ├── employees
│   │   ├── (list)
│   │   ├── search <query>
│   │   └── get <email>
│   ├── starters
│   │   ├── (list)
│   │   └── recent
│   └── leavers
│       ├── (list)
│       └── recent
├── attendance
│   ├── terminals (list)
│   ├── events (list)
│   ├── summary (list)
│   ├── exceptions (list)
│   └── headcount (list)
├── bc
│   ├── companies
│   │   ├── (list)
│   │   └── get <nameOrId>
│   ├── environments
│   │   ├── (list)
│   │   ├── copy <source>
│   │   ├── delete <name>
│   │   └── operations <name>
│   ├── entities (list)
│   ├── extensions
│   │   ├── (list)
│   │   └── get <name>
│   ├── query get <entity>
│   ├── record
│   │   ├── get <entity> <id>
│   │   ├── create <entity>
│   │   ├── update <entity> <id>
│   │   ├── delete <entity> <id>
│   │   └── call <entity> <id> <action>
│   ├── users
│   │   ├── (list)
│   │   ├── get <user>
│   │   ├── permission-sets
│   │   ├── create
│   │   ├── update <user>
│   │   ├── add-permission <user>
│   │   ├── remove-permission <user>
│   │   ├── user-setup [user]
│   │   └── warehouse-employees [user]
│   ├── apps
│   │   ├── (list)
│   │   ├── updates
│   │   ├── upload <file>
│   │   ├── scheduled
│   │   ├── operations <appId>
│   │   ├── install <appId>
│   │   ├── uninstall <appId>
│   │   └── update <appId>
│   ├── health get
│   ├── warehouse
│   │   ├── bins
│   │   ├── bin-contents
│   │   ├── picks
│   │   ├── entries
│   │   └── reservations
│   └── jobqueue
│       ├── (list)
│       ├── errors
│       └── restart <id>
├── ctxc
│   └── memories
│       ├── search <query>
│       ├── recall
│       ├── get <id>
│       ├── (list)
│       └── stats
├── docs
│   ├── build (list)
│   ├── serve (list)
│   ├── open (list) <topic>
│   ├── search (list) <query>
│   └── show (list) <topic>
├── outlook
│   ├── mail
│   │   ├── (list)
│   │   ├── get <message_id>
│   │   ├── export <message_id>
│   │   ├── headers <message_id>
│   │   ├── search <query>
│   │   ├── thread <conversation_id>
│   │   ├── move <message_id> <folder_id>
│   │   ├── copy <message_id> <folder_id>
│   │   ├── read <message_id>
│   │   ├── unread <message_id>
│   │   ├── flag <message_id>
│   │   ├── categorise <message_id> <categories>
│   │   ├── delete [message_id]
│   │   ├── restore [message_id]
│   │   ├── draft
│   │   └── send
│   ├── drafts
│   │   ├── create
│   │   ├── reply <message_id>
│   │   ├── forward <message_id>
│   │   ├── update <draft_id>
│   │   ├── send <draft_id>
│   │   ├── (list)
│   │   └── delete <id>
│   ├── folders
│   │   ├── (list)
│   │   ├── get <folder_id>
│   │   ├── create <name>
│   │   ├── rename <folder> <newName>
│   │   └── delete <folder>
│   ├── attachments
│   │   ├── (list) <message_id>
│   │   ├── extract <message_id> [attachment_id]
│   │   ├── get <message_id> [attachment_id]
│   │   ├── add <message_id>
│   │   └── delete <message_id> [attachment_id]
│   ├── events
│   │   ├── (list)
│   │   ├── get <event_id>
│   │   ├── create
│   │   ├── update <event_id>
│   │   ├── delete <event_id>
│   │   ├── respond <event_id> <response>
│   │   └── availability <schedules>
│   ├── settings get
│   ├── autoreply
│   │   ├── get
│   │   └── set
│   ├── categories
│   │   ├── (list)
│   │   ├── create <name>
│   │   ├── recolour <category>
│   │   └── delete <category>
│   ├── rules
│   │   ├── (list)
│   │   ├── create
│   │   └── delete <rule_id>
│   ├── contacts search <query>
│   ├── triage (list)
│   └── signature test
├── teams
│   ├── chats
│   │   ├── (list)
│   │   ├── messages [chat_id]
│   │   ├── images <chat_id>
│   │   ├── send <chat_id>
│   │   ├── delete-message <chat_id> <message_id>
│   │   ├── edit-message <chat_id> <message_id>
│   │   ├── react <chat_id> <message_id>
│   │   ├── unreact <chat_id> <message_id>
│   │   └── create
│   ├── presence get [user]
│   ├── meetings
│   │   ├── (list)
│   │   ├── transcripts <meeting>
│   │   └── transcript <meeting>
│   ├── teams
│   │   ├── archive <team>
│   │   ├── unarchive <team>
│   │   ├── (list)
│   │   ├── create <name>
│   │   └── delete <teamId>
│   ├── channels
│   │   ├── (list) <team>
│   │   ├── messages <team> <channel>
│   │   ├── replies <team> <channel> <message_id>
│   │   ├── send <team> <channel>
│   │   └── edit-message <team> <channel> <message_id>
│   ├── files
│   │   ├── (list) <chat_id> <message_id>
│   │   └── download <chat_id> <message_id> <attachment_id>
│   ├── policies meeting
│   ├── app-access
│   │   ├── (list)
│   │   ├── create <name>
│   │   ├── add-app <name>
│   │   ├── grant <name>
│   │   ├── revoke
│   │   └── test <upn>
│   └── calls
│       ├── (list) <user>
│       ├── get <callId>
│       └── quality <callId>
├── yodeck
│   ├── players
│   │   ├── (list)
│   │   └── get <id>
│   └── doctor (list)
└── purview
    ├── retention (list)
    └── labels (list)
```

## Source Tree

```
src/
├── core/
│   ├── setup/
│   │   ├── checker.ts
│   │   ├── env-writer.ts
│   │   ├── prompt.ts
│   │   ├── types.ts
│   │   └── wizard.ts
│   ├── agent-help.ts
│   ├── args.ts
│   ├── atomic-write.ts
│   ├── audit.ts
│   ├── auth-map.ts
│   ├── auth-scopes.ts
│   ├── auth.ts
│   ├── az-broker.ts
│   ├── backup-report.ts
│   ├── cache.ts
│   ├── client-assertion.ts
│   ├── clipboard.ts
│   ├── command-metadata.ts
│   ├── completions.ts
│   ├── confirm-gate.ts
│   ├── daily-art.ts
│   ├── delegated-auth.ts
│   ├── env-file.ts
│   ├── errors.ts
│   ├── filter.ts
│   ├── global-commands.ts
│   ├── graph-passthrough.ts
│   ├── help-json.ts
│   ├── help.ts
│   ├── http.ts
│   ├── keychain.ts
│   ├── logger.ts
│   ├── long-args.ts
│   ├── office-text.ts
│   ├── output.ts
│   ├── pin-env.ts
│   ├── pipeline.ts
│   ├── planner.ts
│   ├── poll.ts
│   ├── ps-quote.ts
│   ├── secret-sink.ts
│   ├── secrets-audit.ts
│   ├── secrets-command.ts
│   ├── secrets.ts
│   ├── session.ts
│   ├── shell-dry-run.ts
│   ├── skill-reference.ts
│   ├── time.ts
│   ├── totp.ts
│   ├── trusted-certs.ts
│   ├── types.ts
│   ├── typesafe.ts
│   └── updates.ts
├── global/
│   ├── backups.ts
│   ├── error-text.ts
│   ├── handlers.ts
│   └── watch.ts
├── help-ui/
│   ├── web/
│   │   ├── fonts/
│   │   │   ├── InterVariable.woff2
│   │   │   └── JetBrainsMono.woff2
│   │   ├── lib/
│   │   │   ├── cmd-parse.ts
│   │   │   ├── CommandCard.svelte
│   │   │   ├── ExampleForm.svelte
│   │   │   ├── JsonTree.svelte
│   │   │   ├── Palette.svelte
│   │   │   ├── Recent.svelte
│   │   │   ├── ResultPanel.svelte
│   │   │   ├── run-client.ts
│   │   │   ├── scratch.ts
│   │   │   ├── ScratchPanel.svelte
│   │   │   ├── signature.ts
│   │   │   ├── state.svelte.ts
│   │   │   ├── TerminalDock.svelte
│   │   │   ├── TerminalPane.svelte
│   │   │   ├── ThemePicker.svelte
│   │   │   ├── Tree.svelte
│   │   │   └── types.ts
│   │   ├── styles/
│   │   │   ├── app.css
│   │   │   └── theme.css
│   │   ├── App.svelte
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── tsconfig.json
│   ├── examples.ts
│   ├── interactive-detect.ts
│   ├── registry-snapshot.ts
│   ├── run-result.ts
│   ├── search-engine.ts
│   ├── server.ts
│   ├── topic-renderer.ts
│   └── ws-bridge.ts
├── providers/
│   ├── attendance/
│   │   ├── client.ts
│   │   ├── commands.ts
│   │   ├── definition.ts
│   │   ├── headcount.ts
│   │   ├── types.ts
│   │   └── zkteco.ts
│   ├── az/
│   │   ├── commands/
│   │   │   ├── account.ts
│   │   │   ├── advisor.ts
│   │   │   ├── appinsights.ts
│   │   │   ├── cost.ts
│   │   │   ├── index.ts
│   │   │   ├── keyvault.ts
│   │   │   ├── network.ts
│   │   │   ├── resources.ts
│   │   │   ├── roles.ts
│   │   │   ├── storage.ts
│   │   │   ├── vm.ts
│   │   │   └── webapp.ts
│   │   ├── appinsights.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── rbac.ts
│   │   └── types.ts
│   ├── bc/
│   │   ├── client.ts
│   │   ├── commands.ts
│   │   ├── definition.ts
│   │   ├── jobqueue.ts
│   │   ├── read-commands.ts
│   │   ├── reads.ts
│   │   ├── types.ts
│   │   └── write-guards.ts
│   ├── bw/
│   │   ├── audit.ts
│   │   ├── client.ts
│   │   ├── commands-tools.ts
│   │   ├── commands.ts
│   │   ├── compat-ops.ts
│   │   ├── compat.ts
│   │   ├── crypto.ts
│   │   ├── definition.ts
│   │   ├── doctor.ts
│   │   ├── export.ts
│   │   ├── generate.ts
│   │   ├── serve.ts
│   │   ├── ssh.ts
│   │   ├── types.ts
│   │   └── wordlist.ts
│   ├── ctxc/
│   │   ├── client.ts
│   │   ├── commands.ts
│   │   └── definition.ts
│   ├── docs/
│   │   ├── build-helpers.ts
│   │   ├── client.ts
│   │   ├── commands.ts
│   │   └── definition.ts
│   ├── dokploy/
│   │   ├── commands/
│   │   │   ├── apps.ts
│   │   │   ├── backup.ts
│   │   │   ├── compose.ts
│   │   │   ├── containers.ts
│   │   │   ├── dashboard.ts
│   │   │   ├── databases.ts
│   │   │   ├── deploy-url.ts
│   │   │   ├── deployments.ts
│   │   │   ├── domains.ts
│   │   │   ├── env.ts
│   │   │   ├── environments.ts
│   │   │   ├── git.ts
│   │   │   ├── github.ts
│   │   │   ├── index.ts
│   │   │   ├── infrastructure.ts
│   │   │   ├── maintenance.ts
│   │   │   ├── mounts.ts
│   │   │   ├── nodes.ts
│   │   │   ├── projects.ts
│   │   │   ├── schedule.ts
│   │   │   ├── users.ts
│   │   │   └── webhook.ts
│   │   ├── app-settings.ts
│   │   ├── client.ts
│   │   ├── created-id.ts
│   │   ├── db-sql.ts
│   │   ├── definition.ts
│   │   ├── deploy-logs.ts
│   │   ├── deploy-wait.ts
│   │   ├── github-resolve.ts
│   │   ├── resolve.ts
│   │   ├── runtime.ts
│   │   ├── soft.ts
│   │   ├── ssh.ts
│   │   └── types.ts
│   ├── entra/
│   │   ├── commands/
│   │   │   ├── admin-bootstrap.ts
│   │   │   ├── apps-assign.ts
│   │   │   ├── apps-audit.ts
│   │   │   ├── apps-manifest.ts
│   │   │   ├── apps-usage.ts
│   │   │   ├── apps.ts
│   │   │   ├── audit.ts
│   │   │   ├── auth-methods.ts
│   │   │   ├── auth-policy.ts
│   │   │   ├── break-glass.ts
│   │   │   ├── ca.ts
│   │   │   ├── consent.ts
│   │   │   ├── devices.ts
│   │   │   ├── directory.ts
│   │   │   ├── doctor.ts
│   │   │   ├── groups.ts
│   │   │   ├── health.ts
│   │   │   ├── index.ts
│   │   │   ├── licences.ts
│   │   │   ├── onboarding.ts
│   │   │   ├── pim.ts
│   │   │   ├── roles.ts
│   │   │   ├── security.ts
│   │   │   ├── signin.ts
│   │   │   ├── sync.ts
│   │   │   ├── tap.ts
│   │   │   ├── users.ts
│   │   │   ├── whoami.ts
│   │   │   └── xtenant.ts
│   │   ├── apps-audit.ts
│   │   ├── apps-hardening.ts
│   │   ├── apps-manifest.ts
│   │   ├── apps-usage.ts
│   │   ├── auth-methods-report.ts
│   │   ├── auth-methods.ts
│   │   ├── auth-policy.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── health-client.ts
│   │   ├── health-types.ts
│   │   ├── licence-assignments.ts
│   │   ├── named-location.ts
│   │   ├── odata.ts
│   │   ├── pim-admin.ts
│   │   ├── pim-policy.ts
│   │   ├── pim.ts
│   │   ├── reregister.ts
│   │   ├── resolve.ts
│   │   ├── sku-names.ts
│   │   ├── sync-health.ts
│   │   └── types.ts
│   ├── exo/
│   │   ├── commands/
│   │   │   ├── antiphish.ts
│   │   │   ├── app-access.ts
│   │   │   ├── audit.ts
│   │   │   ├── autoreply.ts
│   │   │   ├── dkim.ts
│   │   │   ├── domains.ts
│   │   │   ├── forwarding.ts
│   │   │   ├── groups.ts
│   │   │   ├── index.ts
│   │   │   ├── mailboxes.ts
│   │   │   ├── protection.ts
│   │   │   ├── recipients.ts
│   │   │   ├── rooms.ts
│   │   │   ├── rules.ts
│   │   │   ├── sharing.ts
│   │   │   └── trace.ts
│   │   ├── antiphish.ts
│   │   ├── audit-log.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── inbox-rule-scripts.ts
│   │   ├── protection.ts
│   │   ├── resolve.ts
│   │   ├── room-scripts.ts
│   │   ├── rooms-assess.ts
│   │   ├── submissions.ts
│   │   ├── transport-rule-scripts.ts
│   │   ├── types.ts
│   │   └── windows-timezones.ts
│   ├── hr/
│   │   ├── absence.ts
│   │   ├── client.ts
│   │   ├── commands.ts
│   │   ├── definition.ts
│   │   ├── drift.ts
│   │   ├── leave.ts
│   │   ├── org.ts
│   │   ├── query.ts
│   │   ├── resolve.ts
│   │   ├── sync.ts
│   │   ├── timesheet.ts
│   │   └── types.ts
│   ├── intune/
│   │   ├── commands/
│   │   │   ├── apps.ts
│   │   │   ├── assignments.ts
│   │   │   ├── audit.ts
│   │   │   ├── autopilot.ts
│   │   │   ├── cloudpcs.ts
│   │   │   ├── compliance.ts
│   │   │   ├── coverage.ts
│   │   │   ├── devices.ts
│   │   │   ├── doctor.ts
│   │   │   ├── edge.ts
│   │   │   ├── enrolment.ts
│   │   │   ├── esp.ts
│   │   │   ├── filters.ts
│   │   │   ├── index.ts
│   │   │   ├── lifecycle.ts
│   │   │   ├── lookup.ts
│   │   │   ├── manage.ts
│   │   │   ├── policies.ts
│   │   │   ├── profiles.ts
│   │   │   ├── remediations.ts
│   │   │   ├── scripts.ts
│   │   │   ├── update-rings-device.ts
│   │   │   └── update-rings.ts
│   │   ├── assignments.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── resolve.ts
│   │   ├── types.ts
│   │   ├── win32-manage.ts
│   │   └── win32-upload.ts
│   ├── outlook/
│   │   ├── commands/
│   │   │   ├── attachments.ts
│   │   │   ├── contacts.ts
│   │   │   ├── drafts.ts
│   │   │   ├── events.ts
│   │   │   ├── folders.ts
│   │   │   ├── index.ts
│   │   │   ├── mail.ts
│   │   │   ├── rules.ts
│   │   │   ├── settings.ts
│   │   │   ├── signature.ts
│   │   │   └── triage.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── deleted-journal.ts
│   │   ├── helpers.ts
│   │   ├── quote.ts
│   │   ├── signature.ts
│   │   └── types.ts
│   ├── pa/
│   │   ├── commands/
│   │   │   ├── apps.ts
│   │   │   ├── connections.ts
│   │   │   ├── environments.ts
│   │   │   ├── flows.ts
│   │   │   └── index.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   └── types.ts
│   ├── pbi/
│   │   ├── commands/
│   │   │   ├── access.ts
│   │   │   ├── activity.ts
│   │   │   ├── apps.ts
│   │   │   ├── gateways.ts
│   │   │   ├── index.ts
│   │   │   ├── licences.ts
│   │   │   ├── my-read.ts
│   │   │   ├── my.ts
│   │   │   ├── reports.ts
│   │   │   ├── scan.ts
│   │   │   └── workspaces.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── my-auth.ts
│   │   ├── my-client.ts
│   │   ├── refresh.ts
│   │   ├── scan.ts
│   │   └── types.ts
│   ├── protect/
│   │   ├── commands/
│   │   │   ├── admin.ts
│   │   │   ├── cameras.ts
│   │   │   ├── dashboard.ts
│   │   │   ├── events.ts
│   │   │   ├── footage.ts
│   │   │   ├── index.ts
│   │   │   ├── nvr.ts
│   │   │   └── views.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── query.ts
│   │   ├── sites.ts
│   │   ├── stats.ts
│   │   └── types.ts
│   ├── purview/
│   │   ├── commands/
│   │   │   └── index.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   └── parse.ts
│   ├── rmm/
│   │   ├── commands/
│   │   │   ├── accounts.ts
│   │   │   ├── agents.ts
│   │   │   ├── alerts.ts
│   │   │   ├── bitlocker.ts
│   │   │   ├── checks.ts
│   │   │   ├── custom-fields.ts
│   │   │   ├── dashboard.ts
│   │   │   ├── diagnostics.ts
│   │   │   ├── doctor.ts
│   │   │   ├── firewall.ts
│   │   │   ├── index.ts
│   │   │   ├── policies.ts
│   │   │   ├── printers.ts
│   │   │   ├── processes.ts
│   │   │   ├── scripts.ts
│   │   │   ├── services.ts
│   │   │   ├── software.ts
│   │   │   ├── tasks.ts
│   │   │   ├── terminal.ts
│   │   │   └── updates.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── inventory.ts
│   │   ├── readback.ts
│   │   ├── resolve.ts
│   │   ├── terminal-auth.ts
│   │   ├── terminal.ts
│   │   ├── types.ts
│   │   └── wrap-ps.ts
│   ├── sp/
│   │   ├── commands/
│   │   │   ├── dashboard.ts
│   │   │   ├── drives.ts
│   │   │   ├── files.ts
│   │   │   ├── groups.ts
│   │   │   ├── index.ts
│   │   │   ├── libraries.ts
│   │   │   ├── links.ts
│   │   │   ├── lists.ts
│   │   │   ├── onenote.ts
│   │   │   ├── pages.ts
│   │   │   ├── permissions.ts
│   │   │   ├── recycle-bin.ts
│   │   │   ├── search.ts
│   │   │   └── sites.ts
│   │   ├── client.ts
│   │   ├── copy.ts
│   │   ├── definition.ts
│   │   ├── find-group.ts
│   │   ├── inheritance.ts
│   │   ├── item-grant.ts
│   │   ├── library-settings.ts
│   │   ├── link-activity.ts
│   │   ├── pages.ts
│   │   ├── role-level.ts
│   │   ├── share-scope.ts
│   │   └── types.ts
│   ├── teams/
│   │   ├── commands/
│   │   │   ├── calls.ts
│   │   │   ├── channels.ts
│   │   │   ├── chat-create.ts
│   │   │   ├── chats.ts
│   │   │   ├── files.ts
│   │   │   ├── index.ts
│   │   │   ├── meetings.ts
│   │   │   ├── policies.ts
│   │   │   └── teams.ts
│   │   ├── calls.ts
│   │   ├── chat-create.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── format.ts
│   │   ├── pacing.ts
│   │   ├── policies.ts
│   │   ├── transcripts.ts
│   │   └── types.ts
│   ├── unifi/
│   │   ├── commands/
│   │   │   ├── _shared.ts
│   │   │   ├── audit.ts
│   │   │   ├── clients.ts
│   │   │   ├── dashboard.ts
│   │   │   ├── devices.ts
│   │   │   ├── events.ts
│   │   │   ├── index.ts
│   │   │   ├── networks.ts
│   │   │   ├── port-profiles.ts
│   │   │   ├── portforwards.ts
│   │   │   ├── sites.ts
│   │   │   ├── snmp.ts
│   │   │   └── vouchers.ts
│   │   ├── audit.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   ├── port-profile-set.ts
│   │   ├── port-vlans.ts
│   │   ├── radio-set.ts
│   │   └── types.ts
│   ├── wrike/
│   │   ├── commands/
│   │   │   ├── access.ts
│   │   │   ├── audit.ts
│   │   │   ├── auth.ts
│   │   │   ├── comment-body.ts
│   │   │   ├── contacts.ts
│   │   │   ├── dashboard.ts
│   │   │   ├── forms.ts
│   │   │   ├── groups.ts
│   │   │   ├── index.ts
│   │   │   ├── leavers.ts
│   │   │   ├── onboarding.ts
│   │   │   ├── spaces.ts
│   │   │   ├── tasks.ts
│   │   │   ├── tickets.ts
│   │   │   └── workflows.ts
│   │   ├── access-audit.ts
│   │   ├── auth.ts
│   │   ├── client.ts
│   │   ├── custom-fields.ts
│   │   ├── definition.ts
│   │   ├── identity.ts
│   │   ├── statuses.ts
│   │   └── types.ts
│   ├── yodeck/
│   │   ├── commands/
│   │   │   └── index.ts
│   │   ├── client.ts
│   │   ├── definition.ts
│   │   └── types.ts
│   ├── actions.ts
│   ├── base.ts
│   ├── definitions.ts
│   ├── doctor-source.ts
│   └── registry.ts
├── bootstrap.ts
├── cli.ts
├── config.ts
├── index.ts
├── markdown.d.ts
├── tui-history.ts
└── tui.ts
```
