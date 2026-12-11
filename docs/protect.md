# UniFi Protect (`protect`)

UniFi Protect CCTV — cameras, NVR status, storage, motion events, snapshots.

[Index](./index.md) · [CLI Reference](./cli.md) · [README](../README.md)
Other providers: [rmm](./rmm.md) · [entra](./entra.md) · [dokploy](./dokploy.md) · [bw](./bw.md) · [sp](./sp.md) · [unifi](./unifi.md) · [wrike](./wrike.md) · [az](./az.md) · [exo](./exo.md) · [intune](./intune.md) · [pbi](./pbi.md) · [pa](./pa.md) · [hr](./hr.md) · [attendance](./attendance.md) · [bc](./bc.md) · [ctxc](./ctxc.md) · [docs](./docs.md) · [outlook](./outlook.md) · [teams](./teams.md) · [yodeck](./yodeck.md) · [purview](./purview.md)

## Contents

- [Setup](#setup)
- [cameras](#cameras)
- [nvr](#nvr)
- [retention](#retention)
- [events](#events)
- [footage](#footage)
- [dashboard](#dashboard)
- [users](#users)
- [liveviews](#liveviews)
- [viewports](#viewports)
- [backups](#backups)

## Setup

```bash
its protect setup           # Interactive wizard
its protect setup --check   # Check configuration status
its protect setup --reset   # Re-run setup (overwrite config)
```

### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `ITS_PROTECT_SITE` | Default named Protect profile; override per command with `--site <name>` |
| `UNIFI_PROTECT_HOST_<SITE>` | Controller for a named profile, e.g. `_HEAD_OFFICE` or `_WAREHOUSE` |
| `UNIFI_PROTECT_USERNAME_<SITE>` | Username for a named profile |
| `UNIFI_PROTECT_PASSWORD_<SITE>` | Password for a named profile |
| `UNIFI_PROTECT_HOST` | Protect controller IP or hostname (e.g. `192.168.60.50`) |
| `UNIFI_PROTECT_USERNAME` | Protect username (falls back to `UNIFI_USERNAME`) |
| `UNIFI_PROTECT_PASSWORD` | Protect password (falls back to `UNIFI_PASSWORD`) |

Named profiles use upper-case suffixed variables: `UNIFI_PROTECT_HOST_<SITE>`, `UNIFI_PROTECT_USERNAME_<SITE>`, and `UNIFI_PROTECT_PASSWORD_<SITE>`. Select one with `--site <name>` or set `ITS_PROTECT_SITE`. Explicit profiles never fall back to unsuffixed credentials.

### Source Files

| File | Purpose |
|------|---------|
| `src/providers/protect/client.ts` | API client methods |
| `src/providers/protect/types.ts` | TypeScript interfaces |
| `src/providers/protect/commands/` | Command definitions (split by resource) |
| `src/providers/protect/definition.ts` | definition |
| `src/providers/protect/query.ts` | query |
| `src/providers/protect/sites.ts` | sites |
| `src/providers/protect/stats.ts` | stats |

## Resources

### cameras

> Source: `src/providers/protect/commands/cameras.ts`

| Command | Description |
|---------|-------------|
| `its protect cameras` | List all Protect cameras with status. Surfaces the most common fields; pass --json for raw shape. |
| `its protect cameras get <id>` | Get camera details. Pass the id (or any natural identifier) as the positional arg. |
| `its protect cameras stats` | Storage, recording and health for EVERY camera from one login and one download: state, recording or paused (and why), uptime, last seen, GB per day (high and low quality) and retention when the controller reports them (many do not: the summary says how many cameras have no figure), firmware update state, wifi signal, and a list of problems. Use this instead of looping `cameras get`, which logs in and downloads everything once per camera and gets rate-limited. --problems shows only cameras that need a look. |
| `its protect cameras offline` | List disconnected/offline cameras — those whose state is not CONNECTED. |
| `its protect cameras snapshot <camera_id>` | Get the full-resolution snapshot URL for a camera (authenticated endpoint). Pass the camera id from `cameras list`. |

#### `its protect cameras`

List all Protect cameras with status. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect cameras

# Re-runs every 10s — handy for dashboards or incident response.
its protect cameras --watch
```

#### `its protect cameras get <id>`

Get camera details. Pass the id (or any natural identifier) as the positional arg.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect cameras get <camera-id>
```

#### `its protect cameras stats`

Storage, recording and health for EVERY camera from one login and one download: state, recording or paused (and why), uptime, last seen, GB per day (high and low quality) and retention when the controller reports them (many do not: the summary says how many cameras have no figure), firmware update state, wifi signal, and a list of problems. Use this instead of looping `cameras get`, which logs in and downloads everything once per camera and gets rate-limited. --problems shows only cameras that need a look.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--problems` | `` | Only cameras with a problem | — |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect cameras stats --problems
```

#### `its protect cameras offline`

List disconnected/offline cameras — those whose state is not CONNECTED.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect cameras offline
```

#### `its protect cameras snapshot <camera_id>`

Get the full-resolution snapshot URL for a camera (authenticated endpoint). Pass the camera id from `cameras list`.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--width` | `` | Snapshot width in px | 1920 |
| `--height` | `` | Snapshot height in px | 1080 |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

```bash
its protect cameras snapshot <camera_id>
```

---

### nvr

> Source: `src/providers/protect/commands/nvr.ts`

| Command | Description |
|---------|-------------|
| `its protect nvr` | Show NVR status, storage, and capacity. Surfaces the most common fields; pass --json for raw shape. |

#### `its protect nvr`

Show NVR status, storage, and capacity. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
# Storage usage, retention, health
its protect nvr

# Re-runs every 10s — handy for dashboards or incident response.
its protect nvr --watch
```

---

### retention

> Source: `src/providers/protect/commands/nvr.ts`

| Command | Description |
|---------|-------------|
| `its protect retention` | Show how long the NVR keeps recordings (one NVR-wide setting; Protect has no per-camera override), plus storage used and free. |
| `its protect retention set` | Set how many days the NVR keeps recordings. Previews without --confirm. Lowering it deletes older footage, so it also needs --allow-shorter. Reads the NVR back to verify. |

#### `its protect retention`

Show how long the NVR keeps recordings (one NVR-wide setting; Protect has no per-camera override), plus storage used and free.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect retention
```

#### `its protect retention set`

Set how many days the NVR keeps recordings. Previews without --confirm. Lowering it deletes older footage, so it also needs --allow-shorter. Reads the NVR back to verify.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--days` | `` | Days to keep recordings (whole number, 1-3650) | — |
| `--confirm` | `` | Apply the change | — |
| `--allow-shorter` | `` | Allow a lower value — footage older than the new limit is deleted | — |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect retention set --days 30 --confirm

its protect retention set --days 14 --confirm --allow-shorter
```

---

### events

> Source: `src/providers/protect/commands/events.ts`

| Command | Description |
|---------|-------------|
| `its protect events` | List Protect events (motion, smart detections). Surfaces the most common fields; pass --json for raw shape. |
| `its protect events thumbnail <event_id>` | Download the historical still for an event. Identifiable imagery — --output is required so the write is always deliberate. |

#### `its protect events`

List Protect events (motion, smart detections). Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--hours` | `` | Hours to look back (ignored when --start is given) | 24 |
| `--start` | `` | Window start — ISO, local 'YYYY-MM-DD HH:mm', or epoch ms | — |
| `--end` | `` | Window end (default: now) | — |
| `--camera` | `` | Camera name or ID — comma-separate for several | — |
| `--types` | `` | Event types, server-side filter | — |
| `--smart` | `` | Smart-detection labels, filtered client-side (the NVR ignores the query param) | — |
| `--all` | `` | Page through the whole window — the fix for silently truncated busy sites | — |
| `--limit` | `` | Maximum events to return (default 30, ignored with --all) | 30 |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect events --hours 1

its protect events --filter camera=<camera-name> --hours 24

# Re-runs every 10s — handy for dashboards or incident response.
its protect events --hours 1 --watch
```

#### `its protect events thumbnail <event_id>`

Download the historical still for an event. Identifiable imagery — --output is required so the write is always deliberate.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--output` | `` | File to write the JPEG to | — |
| `--width` | `` | Thumbnail width in px | 640 |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

```bash
its protect events thumbnail <event_id>
```

---

### footage

> Source: `src/providers/protect/commands/footage.ts`

| Command | Description |
|---------|-------------|
| `its protect footage export <camera>` | Export MP4 footage for one camera over an exact window. Identifiable footage — --output is required so the write is always deliberate. |

#### `its protect footage export <camera>`

Export MP4 footage for one camera over an exact window. Identifiable footage — --output is required so the write is always deliberate.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--start` | `` | Window start — ISO, local 'YYYY-MM-DD HH:mm', or epoch ms | — |
| `--end` | `` | Window end (default: now) | — |
| `--minutes` | `` | Window length from --start when --end is omitted | — |
| `--output` | `` | File to write the MP4 to | — |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

```bash
its protect footage export <camera>
```

---

### dashboard

> Source: `src/providers/protect/commands/dashboard.ts`

| Command | Description |
|---------|-------------|
| `its protect dashboard` | Protect overview — NVR, cameras, storage, recent motion. Surfaces the most common fields; pass --json for raw shape. |

#### `its protect dashboard`

Protect overview — NVR, cameras, storage, recent motion. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect dashboard

# Re-runs every 10s — handy for dashboards or incident response.
its protect dashboard --watch
```

---

### users

> Source: `src/providers/protect/commands/admin.ts`

| Command | Description |
|---------|-------------|
| `its protect users` | List the console's users: role, whether the invite was accepted, last sign-in. Read-only. Names and emails are as Protect holds them. |

#### `its protect users`

List the console's users: role, whether the invite was accepted, last sign-in. Read-only. Names and emails are as Protect holds them.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

```bash
its protect users
```

---

### liveviews

> Source: `src/providers/protect/commands/admin.ts`

| Command | Description |
|---------|-------------|
| `its protect liveviews` | List saved views (liveviews) with the cameras each one shows. |
| `its protect liveviews create` | Create a saved view with one camera per slot. --layout is Protect's layout number (1-26); cameras take ids or names. Previews without --confirm, reads back after. The layout-to-slot-count table is not published, so the read-back checks the layout stuck. |
| `its protect liveviews update` | Rename a saved view and/or swap its cameras (one camera per existing slot). Id or name. Previews without --confirm, reads back after. |

#### `its protect liveviews`

List saved views (liveviews) with the cameras each one shows.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

```bash
its protect liveviews
```

#### `its protect liveviews create`

Create a saved view with one camera per slot. --layout is Protect's layout number (1-26); cameras take ids or names. Previews without --confirm, reads back after. The layout-to-slot-count table is not published, so the read-back checks the layout stuck.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--name` | `` | Name of the new view | — |
| `--layout` | `` | Layout number (1-26) | — |
| `--cameras` | `` | Comma-separated camera ids or names | — |
| `--confirm` | `` | Apply the change | — |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect liveviews create --name "Burn Rooms" --layout 4 --cameras "Burn 1,Burn 2" --confirm
```

#### `its protect liveviews update`

Rename a saved view and/or swap its cameras (one camera per existing slot). Id or name. Previews without --confirm, reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--name` | `` | New name | — |
| `--cameras` | `` | Comma-separated camera ids or names, one per slot | — |
| `--confirm` | `` | Apply the change | — |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect liveviews update "Burn Rooms" --name "Burn Rooms 2" --confirm
```

---

### viewports

> Source: `src/providers/protect/commands/admin.ts`

| Command | Description |
|---------|-------------|
| `its protect viewports` | List Viewports (the TV boxes) with their state and which saved view each is set to. |
| `its protect viewports set` | Point a Viewport (TV box) at a different saved view. Both take an id or a name; an ambiguous name is refused. Previews without --confirm, reads back after. |

#### `its protect viewports`

List Viewports (the TV boxes) with their state and which saved view each is set to.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

```bash
its protect viewports
```

#### `its protect viewports set`

Point a Viewport (TV box) at a different saved view. Both take an id or a name; an ambiguous name is refused. Previews without --confirm, reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--liveview` | `` | Liveview id or name | — |
| `--confirm` | `` | Apply the change | — |
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

**Examples:**

```bash
its protect viewports set "R&D" --liveview "Burn Rooms" --confirm
```

---

### backups

> Source: `src/providers/protect/commands/admin.ts`

| Command | Description |
|---------|-------------|
| `its protect backups` | List the controller's own config backups (newest first) and whether automatic backups are on. This is Protect's backup, not ms-backup's protect-bootstrap.json copy, and not footage. |

#### `its protect backups`

List the controller's own config backups (newest first) and whether automatic backups are on. This is Protect's backup, not ms-backup's protect-bootstrap.json copy, and not footage.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Named Protect profile (UNIFI_PROTECT_*_<SITE>, case-insensitive), or `all` to fan out across every configured site | — |

```bash
its protect backups
```

---
