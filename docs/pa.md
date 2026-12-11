# Power Platform (`pa`)

Power Platform admin API — environments, Power Automate cloud flows, Power Apps canvas apps, connections.

[Index](./index.md) · [CLI Reference](./cli.md) · [README](../README.md)
Other providers: [rmm](./rmm.md) · [entra](./entra.md) · [dokploy](./dokploy.md) · [bw](./bw.md) · [sp](./sp.md) · [unifi](./unifi.md) · [wrike](./wrike.md) · [az](./az.md) · [exo](./exo.md) · [intune](./intune.md) · [protect](./protect.md) · [pbi](./pbi.md) · [cf](./cf.md) · [hr](./hr.md) · [attendance](./attendance.md) · [bc](./bc.md) · [ctxc](./ctxc.md) · [docs](./docs.md) · [gh](./gh.md) · [outlook](./outlook.md) · [m365](./m365.md) · [teams](./teams.md) · [yodeck](./yodeck.md) · [purview](./purview.md)

## Contents

- [Setup](#setup)
- [environments](#environments)
- [flows](#flows)
- [apps](#apps)
- [connections](#connections)
- [connrefs](#connrefs)

## Setup

```bash
its pa setup           # Interactive wizard
its pa setup --check   # Check configuration status
its pa setup --reset   # Re-run setup (overwrite config)
```

### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `TENANT_ID` | Microsoft Entra tenant ID (shared with entra) |
| `CLIENT_ID` | App registration client ID (shared with entra) |
| `CLIENT_SECRET` | App registration client secret (shared with entra) |

Reuses the Entra service principal (TENANT_ID/CLIENT_ID/CLIENT_SECRET). Two audiences are used internally — `service.powerapps.com/.default` for BAP endpoints (environments, apps, connections) and `service.flow.microsoft.com/.default` for Power Automate cloud flow endpoints.

**Tenant setup required** (one-off, tenant admin or Power Platform admin role):

```powershell
Install-Module Microsoft.PowerApps.Administration.PowerShell -Scope CurrentUser
Add-PowerAppsAccount
New-PowerAppManagementApp -ApplicationId <CLIENT_ID>
```

Without this every `/scopes/admin/*` call returns 401/403. Default per-user environments are usually invisible even to registered admin SPs — `flows list` and `apps list` silently skip environments where access is denied so the aggregated view still works.

Known limitation: some legacy/personal Power Automate flows are unfindable via the admin API even with Power Platform Admin role assigned (memory: ctxc lesson #348).

### Source Files

| File | Purpose |
|------|---------|
| `src/providers/pa/client.ts` | API client methods |
| `src/providers/pa/types.ts` | TypeScript interfaces |
| `src/providers/pa/commands/` | Command definitions (split by resource) |
| `src/providers/pa/definition.ts` | definition |

## Resources

### environments

> Source: `src/providers/pa/commands/environments.ts`

| Command | Description |
|---------|-------------|
| `its pa environments` | List Power Platform environments (admin). Surfaces the most common fields; pass --json for raw shape. |
| `its pa environments get <environment_id>` | Show details for one environment. Pass the id (or any natural identifier) as the positional arg. |

#### `its pa environments`

List Power Platform environments (admin). Surfaces the most common fields; pass --json for raw shape.

**Examples:**

```bash
its pa environments

# Re-runs every 10s — handy for dashboards or incident response.
its pa environments --watch
```

#### `its pa environments get <environment_id>`

Show details for one environment. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its pa environments get <env-id>
```

---

### flows

> Source: `src/providers/pa/commands/flows.ts`

| Command | Description |
|---------|-------------|
| `its pa flows` | List Power Automate cloud flows. Defaults to all environments — use --environment <id> to scope |
| `its pa flows get <flow_id>` | Show flow details (definition, triggers, actions). Pass the id (or any natural identifier) as the positional arg. |
| `its pa flows permissions <flow_id>` | List a flow's owners/co-owners (ACL entries). Each entry's `aclId` is the id used to remove it — not the principal's object id. |
| `its pa flows export <flow_id>` | Save a flow's full definition (read-only) as JSON, as a backup before delete. Written with mode 0600 (a definition can hold inline secrets). Refuses to overwrite a file unless --force. |
| `its pa flows stop <flow_id>` | Turn a flow off (admin). Microsoft's stop call re-saves the flow, so it fails (401) when the flow's connections are dead, e.g. a leaver's disabled account; there is no admin call that stops it without the re-save. Move the flow to a live connection first (`its pa connections list --owner <upn>`, `its pa connrefs set`), or delete it (`its pa flows export` keeps a backup). |
| `its pa flows start <flow_id>` | Turn a flow on (admin). Start the resource. Idempotent. |
| `its pa flows delete <flow_id>` | Delete a flow (admin). Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record. |
| `its pa flows set-owner <flow_id>` | Change ownership / permissions on a cloud flow (admin). --owner <upn\|guid> upserts a principal (default role CanEdit = full co-owner); --remove <upn\|guid> revokes one. Idempotent. Used to reclaim flows from disabled accounts during licence reclaim (ctxc 858). |
| `its pa flows runs <flow_id>` | List recent runs for a flow. Returns historical run records. |

#### `its pa flows`

List Power Automate cloud flows. Defaults to all environments — use --environment <id> to scope.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Limit to a single environment (id from `its pa environments`) | — |
| `--state` | `` | Filter by state | — |

**Examples:**

```bash
its pa flows --environment <env-id>

its pa flows --environment <env-id> --state Suspended

# Re-runs every 10s — handy for dashboards or incident response.
its pa flows --environment <env-id> --watch
```

#### `its pa flows get <flow_id>`

Show flow details (definition, triggers, actions). Pass the id (or any natural identifier) as the positional arg.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |

**Examples:**

```bash
its pa flows get <flow-id> --environment <env-id>
```

#### `its pa flows permissions <flow_id>`

List a flow's owners/co-owners (ACL entries). Each entry's `aclId` is the id used to remove it — not the principal's object id.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |

```bash
its pa flows permissions <flow_id>
```

#### `its pa flows export <flow_id>`

Save a flow's full definition (read-only) as JSON, as a backup before delete. Written with mode 0600 (a definition can hold inline secrets). Refuses to overwrite a file unless --force.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |
| `--out` | `` | File to write (required) | — |
| `--force` | `` | Overwrite an existing file | — |

**Examples:**

```bash
its pa flows export 8f1c2d3e-... --environment Default-1a2b3c4d --out weekly-calls.json
```

#### `its pa flows stop <flow_id>`

Turn a flow off (admin). Microsoft's stop call re-saves the flow, so it fails (401) when the flow's connections are dead, e.g. a leaver's disabled account; there is no admin call that stops it without the re-save. Move the flow to a live connection first (`its pa connections list --owner <upn>`, `its pa connrefs set`), or delete it (`its pa flows export` keeps a backup).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |

**Examples:**

```bash
its pa flows stop 8f1c2d3e-... --environment Default-1a2b3c4d --confirm

its pa flows stop <flow-id> --environment <env-id> --confirm
```

#### `its pa flows start <flow_id>`

Turn a flow on (admin). Start the resource. Idempotent.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |

**Examples:**

```bash
its pa flows start 8f1c2d3e-... --environment Default-1a2b3c4d --confirm

its pa flows start <flow-id> --environment <env-id> --confirm

# Pipe-friendly output — use with jq / scripts.
its pa flows start <flow-id> --environment <env-id> --json --confirm
```

#### `its pa flows delete <flow_id>`

Delete a flow (admin). Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |
| `--confirm` | `` | Confirm deletion | — |

**Examples:**

```bash
its pa flows delete 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --environment Default-1a2b3c4d --confirm

its pa flows list --environment Default-1a2b3c4d

its pa flows delete <flow-id> --environment <env-id> --confirm
```

#### `its pa flows set-owner <flow_id>`

Change ownership / permissions on a cloud flow (admin). --owner <upn|guid> upserts a principal (default role CanEdit = full co-owner); --remove <upn|guid> revokes one. Idempotent. Used to reclaim flows from disabled accounts during licence reclaim (ctxc 858).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |
| `--owner` | `` | Principal to grant the role to (UPN or AAD object id). Mutually exclusive with --remove. | — |
| `--remove` | `` | Principal to revoke (UPN or AAD object id). Mutually exclusive with --owner. | — |
| `--role` | `` | Permission tier when granting | CanEdit |
| `--confirm` | `` | Required to execute the mutation | — |

**Examples:**

```bash
its pa flows set-owner 8f1c2d3e-... --environment Default-1a2b3c4d --owner jane.smith@example.com --role CanEdit --confirm

its pa flows set-owner 8f1c2d3e-... --environment Default-1a2b3c4d --remove jane.smith@example.com --confirm
```

#### `its pa flows runs <flow_id>`

List recent runs for a flow. Returns historical run records.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |
| `--top` | `` | Max runs to fetch (default 50) | 50 |

**Examples:**

```bash
its pa flows runs <flow-id> --environment <env-id>
```

---

### apps

> Source: `src/providers/pa/commands/apps.ts`

| Command | Description |
|---------|-------------|
| `its pa apps` | List Power Apps canvas apps. Defaults to all envs — scope with --environment <id> |
| `its pa apps get <app>` | Get one Power App by id (the id column from `apps list`) or display name. Without --environment every environment is searched, which costs one call per environment — pass it when you know it. |

#### `its pa apps`

List Power Apps canvas apps. Defaults to all envs — scope with --environment <id>.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Limit to a single environment | — |

**Examples:**

```bash
its pa apps --environment <env-id>

# Re-runs every 10s — handy for dashboards or incident response.
its pa apps --environment <env-id> --watch
```

#### `its pa apps get <app>`

Get one Power App by id (the id column from `apps list`) or display name. Without --environment every environment is searched, which costs one call per environment — pass it when you know it.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment to look in (skips the cross-env search) | — |

**Examples:**

```bash
its pa apps get 3f1b2c40-... --environment Default-abc123

its pa apps get "Stock Take"
```

---

### connections

> Source: `src/providers/pa/commands/connections.ts`

| Command | Description |
|---------|-------------|
| `its pa connections` | List connections (read-only): connector, display name, created by, status (Connected/Error). Defaults to every environment you can see; --owner <upn> shows one person's connections, e.g. a leaver's dead ones. |

#### `its pa connections`

List connections (read-only): connector, display name, created by, status (Connected/Error). Defaults to every environment you can see; --owner <upn> shows one person's connections, e.g. a leaver's dead ones.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Limit to one environment (default: all) | — |
| `--owner` | `` | Only connections created by this UPN or email | — |
| `--status` | `` | Only connections with this status | — |

**Examples:**

```bash
its pa connections list --owner jane.smith@example.com

its pa connections list --environment Default-1a2b3c4d --status Error

its pa connections --environment <env-id>

# Re-runs every 10s — handy for dashboards or incident response.
its pa connections --environment <env-id> --watch
```

---

### connrefs

> Source: `src/providers/pa/commands/connections.ts`

| Command | Description |
|---------|-------------|
| `its pa connrefs` | List connection references (Dataverse) in an environment (read-only): the connection each solution-aware flow points at. Needs a Dataverse database and the caller to have a Dataverse user there. |
| `its pa connrefs set <reference_id>` | Point a connection reference at a different, existing connection (Dataverse). Use it to move a solution-aware flow off a leaver's connection. Find the new connection id with `its pa connections list`. Needs --confirm; without it you get a preview. It cannot create a connection: a user's first connection needs their own interactive consent in the portal. |

#### `its pa connrefs`

List connection references (Dataverse) in an environment (read-only): the connection each solution-aware flow points at. Needs a Dataverse database and the caller to have a Dataverse user there.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |

```bash
its pa connrefs
```

#### `its pa connrefs set <reference_id>`

Point a connection reference at a different, existing connection (Dataverse). Use it to move a solution-aware flow off a leaver's connection. Find the new connection id with `its pa connections list`. Needs --confirm; without it you get a preview. It cannot create a connection: a user's first connection needs their own interactive consent in the portal.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--environment` | `-e` | Environment id (required) | — |
| `--connection` | `` | Id of the connection to use (required) | — |
| `--confirm` | `` | Required to make the change | — |

**Examples:**

```bash
its pa connrefs set 3b1c... --environment Default-1a2b3c4d --connection shared-office365-... --confirm
```

---
