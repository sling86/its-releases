# Intune (`intune`)

Microsoft Intune device management — managed devices, apps, platform scripts, remediations, compliance policies, ESP, Autopilot.

[Index](./index.md) · [CLI Reference](./cli.md) · [README](../README.md)
Other providers: [rmm](./rmm.md) · [entra](./entra.md) · [dokploy](./dokploy.md) · [bw](./bw.md) · [sp](./sp.md) · [unifi](./unifi.md) · [wrike](./wrike.md) · [az](./az.md) · [exo](./exo.md) · [protect](./protect.md) · [pbi](./pbi.md) · [pa](./pa.md) · [hr](./hr.md) · [attendance](./attendance.md) · [bc](./bc.md) · [ctxc](./ctxc.md) · [docs](./docs.md) · [outlook](./outlook.md) · [teams](./teams.md) · [yodeck](./yodeck.md) · [purview](./purview.md)

## Contents

- [Setup](#setup)
- [devices](#devices)
- [compliance](#compliance)
- [apps](#apps)
- [win32-apps](#win32-apps)
- [scripts](#scripts)
- [remediations](#remediations)
- [policies](#policies)
- [esp](#esp)
- [autopilot](#autopilot)
- [group](#group)
- [assignments](#assignments)
- [settings](#settings)
- [intents](#intents)
- [updates](#updates)
- [appconfig](#appconfig)
- [appprotection](#appprotection)
- [doctor](#doctor)
- [audit](#audit)
- [android](#android)
- [app-configs](#app-configs)
- [enrolment](#enrolment)
- [update-rings](#update-rings)
- [filters](#filters)
- [profiles](#profiles)
- [edge](#edge)
- [cloudpcs](#cloudpcs)
- [graph](#graph)

## Setup

```bash
its intune setup           # Interactive wizard
its intune setup --check   # Check configuration status
its intune setup --reset   # Re-run setup (overwrite config)
```

### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `INTUNE_CLIENT_ID` | Dedicated Intune app registration client ID — optional, falls back to CLIENT_ID. Use one holding ONLY the DeviceManagement roles: a token from the shared ~40-permission app stops carrying them and every call 403s. |
| `INTUNE_CLIENT_SECRET` | Dedicated Intune app registration secret — optional, falls back to CLIENT_SECRET |
| `INTUNE_TENANT_ID` | Tenant for the dedicated Intune app — optional, falls back to TENANT_ID |
| `TENANT_ID` | Microsoft Entra tenant ID (same as Entra provider) |
| `CLIENT_ID` | App registration client ID (same as Entra) |
| `CLIENT_SECRET` | App registration client secret (same as Entra) |

Intune reuses the same Graph API credentials as the Entra provider — no additional secrets needed. The app registration needs these **additional API permissions**: `DeviceManagementManagedDevices.Read.All`, `DeviceManagementApps.Read.All`, `DeviceManagementConfiguration.Read.All`, `DeviceManagementServiceConfig.Read.All`.

### Source Files

| File | Purpose |
|------|---------|
| `src/providers/intune/client.ts` | API client methods |
| `src/providers/intune/types.ts` | TypeScript interfaces |
| `src/providers/intune/commands/` | Command definitions (split by resource) |
| `src/providers/intune/assignments.ts` | assignments |
| `src/providers/intune/definition.ts` | definition |
| `src/providers/intune/resolve.ts` | resolve |
| `src/providers/intune/win32-manage.ts` | win32 manage |
| `src/providers/intune/win32-upload.ts` | win32 upload |

## Resources

### devices

> Source: `src/providers/intune/commands/devices.ts`

| Command | Description |
|---------|-------------|
| `its intune devices` | List Intune-managed devices, including Wi-Fi MAC addresses. Graph requires an individual devices get for Ethernet MAC addresses; list cannot return them even with $select. Pass --json for all returned fields. |
| `its intune devices get <device>` | Get managed device details, including Ethernet and Wi-Fi MAC addresses where reported by Intune. Pass the id (or any natural identifier) as the positional arg. |
| `its intune devices search <query>` | Search devices by name, user, or serial number. Substring match across the most relevant fields; case-insensitive. |
| `its intune devices sync <id>` | Trigger a device sync. Force the device to sync with Intune. |
| `its intune devices primary-user <device>` | Show a device's primary user. Resolve the device by id or name. |
| `its intune devices set-primary-user <device> <user>` | Reassign a device's primary user (requires --confirm) — the device handover step. Without --confirm it previews the change, naming the current primary user it would replace. |
| `its intune devices noncompliant` | List devices failing compliance. Returns devices failing compliance checks. |
| `its intune devices recovery-keys [device]` | List escrowed BitLocker recovery keys — metadata only, never key material. Pass a device to see just its keys; omit it for the tenant-wide escrow list. Reading a key's value needs the delegated-only BitlockerKey.Read.All, which this app-only provider does not hold: use the Entra portal or Company Portal for the key itself. |
| `its intune devices rotate-bitlocker <device>` | Rotate a device's BitLocker recovery key (requires --confirm). The device rotates at its next check-in and escrows the new key; anyone holding the printed or copied old key loses access at that point. Needs DeviceManagementManagedDevices.PrivilegedOperations.All. |
| `its intune devices delete <device>` | Delete a device's record from Intune. Takes an EXACT device name, serial or id. Without --confirm, previews the name, serial, user and last sync and changes nothing; with it, deletes and reads back (a 404 proves it went). Does not wipe the device. |
| `its intune devices wipe <device>` | Factory-reset a device. Everything on it is erased and it has to be re-enrolled — cannot be undone. Takes an EXACT device name, serial or id (never a user or partial name), and --confirm must repeat the device name. Without it, shows the target and does nothing. |
| `its intune devices retire <device>` | Retire a device: company data, apps and management removed, personal data left. The device leaves Intune and must re-enrol to come back. EXACT device name, serial or id only, and --confirm must repeat the device name. |
| `its intune devices rename <device> <new_name>` | Rename a managed device (Intune setDeviceName). Exact device name, serial or id only. Windows names are checked (1-15 chars, letters/digits/hyphens); the new name lands at the device's next check-in and needs a restart on Windows. |

#### `its intune devices`

List Intune-managed devices, including Wi-Fi MAC addresses. Graph requires an individual devices get for Ethernet MAC addresses; list cannot return them even with $select. Pass --json for all returned fields.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Maximum results (default all, paginates automatically) | 10000 |
| `--all` | `` | Fetch all results (overrides --top) | — |

**Examples:**

```bash
its intune devices

its intune devices --top 50

its intune devices --filter compliance=noncompliant
```

#### `its intune devices get <device>`

Get managed device details, including Ethernet and Wi-Fi MAC addresses where reported by Intune. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its intune devices get <serial>
```

#### `its intune devices search <query>`

Search devices by name, user, or serial number. Substring match across the most relevant fields; case-insensitive.

**Examples:**

```bash
its intune devices search "jane"
```

#### `its intune devices sync <id>`

Trigger a device sync. Force the device to sync with Intune.

**Examples:**

```bash
# Queues a check-in — the device applies pending policy on next contact
its intune devices sync 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --confirm

its intune devices sync <device-id> --confirm

# Pipe-friendly output — use with jq / scripts.
its intune devices sync <device-id> --json --confirm
```

#### `its intune devices primary-user <device>`

Show a device's primary user. Resolve the device by id or name.

**Examples:**

```bash
its intune devices primary-user THF-UD-MP27XZ31
```

#### `its intune devices set-primary-user <device> <user>`

Reassign a device's primary user (requires --confirm) — the device handover step. Without --confirm it previews the change, naming the current primary user it would replace.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Apply the reassignment | — |

**Examples:**

```bash
its intune devices set-primary-user THF-UD-MP27XZ31 jane.smith@example.com

its intune devices set-primary-user THF-UD-MP27XZ31 jane.smith@example.com --confirm
```

#### `its intune devices noncompliant`

List devices failing compliance. Returns devices failing compliance checks.

**Examples:**

```bash
its intune devices noncompliant
```

#### `its intune devices recovery-keys [device]`

List escrowed BitLocker recovery keys — metadata only, never key material. Pass a device to see just its keys; omit it for the tenant-wide escrow list. Reading a key's value needs the delegated-only BitlockerKey.Read.All, which this app-only provider does not hold: use the Entra portal or Company Portal for the key itself.

**Examples:**

```bash
its intune devices recovery-keys THF-UD-MP27XZ31

its intune devices recovery-keys
```

#### `its intune devices rotate-bitlocker <device>`

Rotate a device's BitLocker recovery key (requires --confirm). The device rotates at its next check-in and escrows the new key; anyone holding the printed or copied old key loses access at that point. Needs DeviceManagementManagedDevices.PrivilegedOperations.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Apply the rotation | — |
| `--wait` | `` | Poll the device's action results until the rotation is done or failed | — |
| `--timeout` | `` | With --wait: seconds to wait (default 600) | 600 |

**Examples:**

```bash
its intune devices rotate-bitlocker THF-UD-MP27XZ31

its intune devices rotate-bitlocker THF-UD-MP27XZ31 --confirm

its intune devices rotate-bitlocker THF-UD-MP27XZ31 --confirm --wait --timeout 900
```

#### `its intune devices delete <device>`

Delete a device's record from Intune. Takes an EXACT device name, serial or id. Without --confirm, previews the name, serial, user and last sync and changes nothing; with it, deletes and reads back (a 404 proves it went). Does not wipe the device.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Carry out the delete (without it, only a preview) | — |

**Examples:**

```bash
its intune devices delete THF-UD-MP27XZ31

its intune devices delete THF-UD-MP27XZ31 --confirm
```

#### `its intune devices wipe <device>`

Factory-reset a device. Everything on it is erased and it has to be re-enrolled — cannot be undone. Takes an EXACT device name, serial or id (never a user or partial name), and --confirm must repeat the device name. Without it, shows the target and does nothing.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | The device's name, repeated, to carry out the wipe | — |
| `--keep-user-data` | `` | Windows: reset but keep user files | — |
| `--keep-enrollment` | `` | Keep enrolment state and Entra account | — |
| `--protected` | `` | Windows: protected wipe — cannot be bypassed by a power cycle, but can leave the device unbootable if interrupted | — |

**Examples:**

```bash
its intune devices wipe THF-UD-MP27XZ31

its intune devices wipe THF-UD-MP27XZ31 --confirm "THF-UD-MP27XZ31"
```

#### `its intune devices retire <device>`

Retire a device: company data, apps and management removed, personal data left. The device leaves Intune and must re-enrol to come back. EXACT device name, serial or id only, and --confirm must repeat the device name.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | The device's name, repeated, to carry out the retire | — |

**Examples:**

```bash
its intune devices retire LEAVER-IPHONE

its intune devices retire LEAVER-IPHONE --confirm "LEAVER-IPHONE"
```

#### `its intune devices rename <device> <new_name>`

Rename a managed device (Intune setDeviceName). Exact device name, serial or id only. Windows names are checked (1-15 chars, letters/digits/hyphens); the new name lands at the device's next check-in and needs a restart on Windows.

**Examples:**

```bash
its intune devices rename DESKTOP-8H2K1 CCD-LAP-042 --confirm
```

---

### compliance

> Source: `src/providers/intune/commands/compliance.ts`

| Command | Description |
|---------|-------------|
| `its intune compliance why <device>` | Explain why a device is non-compliant — lists every failing compliance setting (policy, setting, state, error). Resolve the device by id or name. |

#### `its intune compliance why <device>`

Explain why a device is non-compliant — lists every failing compliance setting (policy, setting, state, error). Resolve the device by id or name.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--all` | `` | Show every reported setting, not just the failing ones | — |

**Examples:**

```bash
its intune compliance why LAPTOP-042

its intune compliance why 12345678-90ab-cdef-1234-567890abcdef

its intune compliance why LAPTOP-042 --all
```

---

### apps

> Source: `src/providers/intune/commands/apps.ts`

| Command | Description |
|---------|-------------|
| `its intune apps` | List managed apps. Surfaces the most common fields; pass --json for raw shape. |
| `its intune apps get <id>` | Get app details and assignments. Pass the id (or any natural identifier) as the positional arg. |
| `its intune apps required` | List apps with required assignments (blocks ESP). Returns apps required by Intune policy. |
| `its intune apps assign <app>` | Add ONE group assignment to an Intune app (--intent required\|available\|uninstall, --exclude for an exclusion). Additive: existing assignments are kept. Refuses a group the app already targets. |

#### `its intune apps`

List managed apps. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50, paginates automatically) | 50 |
| `--all` | `` | Fetch all results (overrides --top) | — |
| `--with-assignments` | `` | Include assignment target group IDs inline (one extra column) | — |

**Examples:**

```bash
its intune apps

# Re-runs every 10s — handy for dashboards or incident response.
its intune apps --watch
```

#### `its intune apps get <id>`

Get app details and assignments. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its intune apps get <app-id>
```

#### `its intune apps required`

List apps with required assignments (blocks ESP). Returns apps required by Intune policy.

**Examples:**

```bash
# Assignments with intent=required
its intune apps required
```

#### `its intune apps assign <app>`

Add ONE group assignment to an Intune app (--intent required|available|uninstall, --exclude for an exclusion). Additive: existing assignments are kept. Refuses a group the app already targets.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--group` | `` | Group id or exact name | — |
| `--intent` | `` | Assignment intent | — |
| `--exclude` | `` | Exclude the group instead | — |

**Examples:**

```bash
its intune apps assign "Company Portal" --group "All Shop Tablets" --intent required --confirm
```

---

### win32-apps

> Source: `src/providers/intune/commands/apps.ts`

| Command | Description |
|---------|-------------|
| `its intune win32-apps` | List Win32 (.intunewin) apps with version and install command. For detection and requirement rules and return codes, run `apps get <id>`. |
| `its intune win32-apps upload <file>` | Upload a packaged .intunewin as a new Win32 app. Detection: --detect-msi <product code>, --detect-file <full path> (file exists) and/or --detect-registry <hive\key\|value\|operator\|comparison>; at least one. --install-as user\|system sets who runs the installer (default system); restart is suppressed. Previews the package without --confirm (no Graph calls). Does not assign the app. If it fails part-way, the app exists with no content and the error gives its id. Reads the app back and reports verified. |
| `its intune win32-apps update-package <app> <file>` | Replace the package on an existing Win32 app: new content version, upload, commit, then point the app at it. Install/uninstall commands, detection and assignments are left alone unless you pass --install-cmd / --uninstall-cmd. <app> is the id or exact name. Previews without --confirm (no uploads). If the upload fails the app stays on its old version. Reads back and reports verified. |
| `its intune win32-apps set-requirements <app>` | Change requirement fields on a Win32 app. Reads the app first and sends only the fields you give (--min-os release like 1607 or 21H2; --arch x64, x86, arm64 or a comma list; --min-disk-mb; --min-memory-mb). Shows before and after; without --confirm it only previews. Reads back and reports verified. |
| `its intune win32-apps status <app>` | Per-device install status for a Win32 app: device, user, state, detail, error code. --failed shows failures only. Uses the Intune reports API (the app's deviceStatuses collection is deprecated). |

#### `its intune win32-apps`

List Win32 (.intunewin) apps with version and install command. For detection and requirement rules and return codes, run `apps get <id>`.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 100) | 100 |

```bash
its intune win32-apps
```

#### `its intune win32-apps upload <file>`

Upload a packaged .intunewin as a new Win32 app. Detection: --detect-msi <product code>, --detect-file <full path> (file exists) and/or --detect-registry <hive\key|value|operator|comparison>; at least one. --install-as user|system sets who runs the installer (default system); restart is suppressed. Previews the package without --confirm (no Graph calls). Does not assign the app. If it fails part-way, the app exists with no content and the error gives its id. Reads the app back and reports verified.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--name` | `` | App display name | — |
| `--install-cmd` | `` | Install command line | — |
| `--uninstall-cmd` | `` | Uninstall command line | — |
| `--publisher` | `` | Publisher (default: Unknown) | — |
| `--description` | `` | Description (default: the name) | — |
| `--detect-msi` | `` | Detect by MSI product code, e.g. {GUID} | — |
| `--detect-file` | `` | Detect by file existing, full Windows path | — |
| `--detect-registry` | `` | Detect by registry value: '<HKCU\|HKLM>\<key>\|<value>\|<operator>\|<comparison>' (operator: equal, notEqual, greaterThan, ...); '<hive>\<key>\|<value>' alone tests it exists | — |
| `--install-as` | `` | Run the installer as (default system; per-user HKCU packs need user) | system |
| `--arch` | `` | Architectures (default x64) | — |
| `--min-windows` | `` | Minimum Windows release (default 1607) | — |
| `--confirm` | `` | Create the app and upload | — |

**Examples:**

```bash
its intune win32-apps upload ./7zip.intunewin --name "7-Zip" --install-cmd "msiexec /i 7z.msi /qn" --uninstall-cmd "msiexec /x {23170F69-40C1-2702-2501-000001000000} /qn" --detect-msi "{23170F69-40C1-2702-2501-000001000000}" --dry-run

its intune win32-apps upload ./app.intunewin --name "App" --install-cmd "setup.exe /s" --uninstall-cmd "uninstall.exe /s" --detect-file "C:\Program Files\App\app.exe" --confirm
```

#### `its intune win32-apps update-package <app> <file>`

Replace the package on an existing Win32 app: new content version, upload, commit, then point the app at it. Install/uninstall commands, detection and assignments are left alone unless you pass --install-cmd / --uninstall-cmd. <app> is the id or exact name. Previews without --confirm (no uploads). If the upload fails the app stays on its old version. Reads back and reports verified.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--version` | `` | New displayVersion | — |
| `--install-cmd` | `` | New install command line | — |
| `--uninstall-cmd` | `` | New uninstall command line | — |
| `--confirm` | `` | Upload and switch the app to the new package | — |

**Examples:**

```bash
its intune win32-apps update-package CrowdStrike ./falcon.intunewin --version 7.18 --dry-run
```

#### `its intune win32-apps set-requirements <app>`

Change requirement fields on a Win32 app. Reads the app first and sends only the fields you give (--min-os release like 1607 or 21H2; --arch x64, x86, arm64 or a comma list; --min-disk-mb; --min-memory-mb). Shows before and after; without --confirm it only previews. Reads back and reports verified.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--min-os` | `` | Minimum Windows release, e.g. 1607, 21H2 | — |
| `--arch` | `` | Architectures: x64, x86, arm64 or a comma list | — |
| `--min-disk-mb` | `` | Minimum free disk space (MB) | — |
| `--min-memory-mb` | `` | Minimum memory (MB) | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune win32-apps set-requirements CrowdStrike --min-os 21H2 --arch x64,arm64 --confirm
```

#### `its intune win32-apps status <app>`

Per-device install status for a Win32 app: device, user, state, detail, error code. --failed shows failures only. Uses the Intune reports API (the app's deviceStatuses collection is deprecated).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--failed` | `` | Only devices where the install failed | — |

```bash
its intune win32-apps status <app>
```

---

### scripts

> Source: `src/providers/intune/commands/scripts.ts`

| Command | Description |
|---------|-------------|
| `its intune scripts` | List platform scripts. Surfaces the most common fields; pass --json for raw shape. |
| `its intune scripts get <id>` | Get platform script details and content. Pass the id (or any natural identifier) as the positional arg. |
| `its intune scripts status <id>` | Get script run status per device. Returns current state plus any pending operations. |

#### `its intune scripts`

List platform scripts. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50, paginates automatically) | 50 |
| `--all` | `` | Fetch all results (overrides --top) | — |

**Examples:**

```bash
its intune scripts

# Re-runs every 10s — handy for dashboards or incident response.
its intune scripts --watch
```

#### `its intune scripts get <id>`

Get platform script details and content. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its intune scripts get <script-id>
```

#### `its intune scripts status <id>`

Get script run status per device. Returns current state plus any pending operations.

**Examples:**

```bash
# Per-device success/fail
its intune scripts status <script-id>

# Re-runs every 10s — handy for dashboards or incident response.
its intune scripts status <script-id> --watch
```

---

### remediations

> Source: `src/providers/intune/commands/remediations.ts`

| Command | Description |
|---------|-------------|
| `its intune remediations` | List proactive remediation scripts. Surfaces the most common fields; pass --json for raw shape. |
| `its intune remediations get <id>` | Get remediation script details. Pass the id (or any natural identifier) as the positional arg. |
| `its intune remediations status <id>` | Get remediation run status per device. Returns current state plus any pending operations. |

#### `its intune remediations`

List proactive remediation scripts. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50, paginates automatically) | 50 |
| `--all` | `` | Fetch all results (overrides --top) | — |

**Examples:**

```bash
its intune remediations

# Re-runs every 10s — handy for dashboards or incident response.
its intune remediations --watch
```

#### `its intune remediations get <id>`

Get remediation script details. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its intune remediations get <id>
```

#### `its intune remediations status <id>`

Get remediation run status per device. Returns current state plus any pending operations.

**Examples:**

```bash
its intune remediations status <id>

# Re-runs every 10s — handy for dashboards or incident response.
its intune remediations status <id> --watch
```

---

### policies

> Source: `src/providers/intune/commands/policies.ts`

| Command | Description |
|---------|-------------|
| `its intune policies` | List device compliance policies. Surfaces the most common fields; pass --json for raw shape. |
| `its intune policies get <id>` | Get compliance policy details. Pass the id (or any natural identifier) as the positional arg. |
| `its intune policies configs` | List device configuration profiles. Configuration profiles applied to the device. |

#### `its intune policies`

List device compliance policies. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50, paginates automatically) | 50 |
| `--all` | `` | Fetch all results (overrides --top) | — |
| `--with-assignments` | `` | Include assignment target group IDs inline (one extra column) | — |

**Examples:**

```bash
its intune policies

# Re-runs every 10s — handy for dashboards or incident response.
its intune policies --watch
```

#### `its intune policies get <id>`

Get compliance policy details. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its intune policies get <policy-id>
```

#### `its intune policies configs`

List device configuration profiles. Configuration profiles applied to the device.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50, paginates automatically) | 50 |
| `--all` | `` | Fetch all results (overrides --top) | — |
| `--with-assignments` | `` | Include assignment target group IDs inline (one extra column) | — |

**Examples:**

```bash
its intune policies configs
```

---

### esp

> Source: `src/providers/intune/commands/esp.ts`

| Command | Description |
|---------|-------------|
| `its intune esp` | List Enrollment Status Page profiles. Surfaces the most common fields; pass --json for raw shape. |
| `its intune esp get <id>` | Get ESP profile details and tracked apps. Pass the id (or any natural identifier) as the positional arg. |
| `its intune esp update [id]` | Update ESP profile settings (timeout, tracked apps). PATCH semantics — only the supplied fields change. |

#### `its intune esp`

List Enrollment Status Page profiles. Surfaces the most common fields; pass --json for raw shape.

**Examples:**

```bash
# Enrolment Status Page profiles
its intune esp

# Re-runs every 10s — handy for dashboards or incident response.
its intune esp --watch
```

#### `its intune esp get <id>`

Get ESP profile details and tracked apps. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its intune esp get <profile-id>
```

#### `its intune esp update [id]`

Update ESP profile settings (timeout, tracked apps). PATCH semantics — only the supplied fields change.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--timeout` | `` | Timeout in minutes | — |
| `--track-app` | `` | Add app ID to tracked apps | — |
| `--untrack-app` | `` | Remove app ID from tracked apps | — |
| `--show-progress` | `` | Show installation progress (true/false) | — |
| `--allow-use-on-failure` | `` | Allow device use on failure (true/false) | — |

**Examples:**

```bash
# Heavy tracked apps routinely exceed the default window and time the ESP out
its intune esp update 8f1c2d3e-... --timeout 3600 --confirm

its intune esp update 8f1c2d3e-... --track-app 9a8b7c6d-... --confirm

its intune esp update <profile-id> --timeout 120 --confirm

# Pipe-friendly output — use with jq / scripts.
its intune esp update <profile-id> --timeout 120 --json --confirm
```

---

### autopilot

> Source: `src/providers/intune/commands/autopilot.ts`

| Command | Description |
|---------|-------------|
| `its intune autopilot` | List Autopilot deployment profiles. Surfaces the most common fields; pass --json for raw shape. |
| `its intune autopilot devices` | List Autopilot-registered devices. Returns devices for the resource. |
| `its intune autopilot sync` | Trigger the Autopilot device sync (the portal's Sync button). Intune allows one manual sync per 10 minutes. Pass --status to read the last sync without triggering one, or --wait to poll until it completes or fails. |
| `its intune autopilot tag <serial> [tag]` | Set group tag on an Autopilot device. Set or clear a tag value. |
| `its intune autopilot import` | Register devices with Autopilot from a hardware-hash CSV (Get-WindowsAutopilotInfo -OutputFile). --group-tag sets or overrides the tag. Waits for Autopilot to accept or reject each one (up to --wait seconds, default 180) and reports per device. |
| `its intune autopilot deregister <serial>` | Remove a device's Autopilot registration by EXACT serial number (e.g. before selling or returning it). --confirm must repeat the serial. Intune refuses while the device is still enrolled — retire/delete it first. |

#### `its intune autopilot`

List Autopilot deployment profiles. Surfaces the most common fields; pass --json for raw shape.

**Examples:**

```bash
its intune autopilot

# Re-runs every 10s — handy for dashboards or incident response.
its intune autopilot --watch
```

#### `its intune autopilot devices`

List Autopilot-registered devices. Returns devices for the resource.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Maximum results (default all, paginates automatically) | 10000 |
| `--all` | `` | Fetch all results (overrides --top) | — |

**Examples:**

```bash
its intune autopilot devices
```

#### `its intune autopilot sync`

Trigger the Autopilot device sync (the portal's Sync button). Intune allows one manual sync per 10 minutes. Pass --status to read the last sync without triggering one, or --wait to poll until it completes or fails.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--status` | `` | Report the last sync without triggering a new one | — |
| `--wait` | `` | Poll until the sync completes or fails (also waits on one already running) | — |
| `--timeout` | `` | With --wait: seconds to wait (default 600) | 600 |

**Examples:**

```bash
# Pull newly registered serials from the Device Data Sync service
its intune autopilot sync --confirm

# Report the last sync without triggering one
its intune autopilot sync --status --confirm

# Trigger, then poll until the sync completes or fails
its intune autopilot sync --wait --timeout 900 --confirm
```

#### `its intune autopilot tag <serial> [tag]`

Set group tag on an Autopilot device. Set or clear a tag value.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--clear` | `` | Remove the group tag | — |

**Examples:**

```bash
its intune autopilot tag ABC1234 "Finance-Laptops" --confirm

its intune autopilot tag ABC1234 --clear --confirm

its intune autopilot tag <serial> "Office-Standard" --confirm

# Pipe-friendly output — use with jq / scripts.
its intune autopilot tag <serial> "Office-Standard" --json --confirm
```

#### `its intune autopilot import`

Register devices with Autopilot from a hardware-hash CSV (Get-WindowsAutopilotInfo -OutputFile). --group-tag sets or overrides the tag. Waits for Autopilot to accept or reject each one (up to --wait seconds, default 180) and reports per device.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--csv` | `` | The hardware-hash CSV | — |
| `--group-tag` | `` | Group tag for every device (overrides the CSV column) | — |
| `--wait` | `` | Seconds to wait for the import to settle (0 = don't wait) | — |

**Examples:**

```bash
# The CSV from Get-WindowsAutopilotInfo -OutputFile
its intune autopilot import --csv AutopilotHWID.csv --group-tag Office --confirm
```

#### `its intune autopilot deregister <serial>`

Remove a device's Autopilot registration by EXACT serial number (e.g. before selling or returning it). --confirm must repeat the serial. Intune refuses while the device is still enrolled — retire/delete it first.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Repeat the serial number to proceed | — |

**Examples:**

```bash
its intune autopilot deregister 5CG1234XYZ --confirm 5CG1234XYZ
```

---

### group

> Source: `src/providers/intune/commands/lookup.ts`

| Command | Description |
|---------|-------------|
| `its intune group find <groupId>` | Reverse lookup — list every Intune resource assigned to a group |

#### `its intune group find <groupId>`

Reverse lookup — list every Intune resource assigned to a group.

**Examples:**

```bash
its intune group find "All Devices"
```

---

### assignments

> Source: `src/providers/intune/commands/assignments.ts`

| Command | Description |
|---------|-------------|
| `its intune assignments audit` | Audit Intune assignments — per-target matrix (which configs/compliance/apps hit each group) plus orphan resources with no assignment. Group GUIDs are resolved to display names. |

#### `its intune assignments audit`

Audit Intune assignments — per-target matrix (which configs/compliance/apps hit each group) plus orphan resources with no assignment. Group GUIDs are resolved to display names.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of each resource type to fetch (default 1000; a warning says if the list was cut short) | 1000 |
| `--all` | `` | Fetch up to 1000 of each resource type (overrides --top) | — |

**Examples:**

```bash
its intune assignments audit

its intune assignments audit --all
```

---

### settings

| Command | Description |
|---------|-------------|
| `its intune settings` | List Settings Catalog policies (the modern Intune configuration surface) |
| `its intune settings get <id>` | Get a Settings Catalog policy with assignments expanded |

#### `its intune settings`

List Settings Catalog policies (the modern Intune configuration surface).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50) | 50 |
| `--all` | `` | Fetch all results (overrides --top, paginates up to 1000) | — |
| `--with-assignments` | `` | Expand assignment target group IDs inline | — |

**Examples:**

```bash
# Modern Intune configuration policies
its intune settings

# Re-runs every 10s — handy for dashboards or incident response.
its intune settings --watch
```

#### `its intune settings get <id>`

Get a Settings Catalog policy with assignments expanded.

**Examples:**

```bash
its intune settings get <policy-id>
```

---

### intents

> Source: `src/providers/intune/commands/lookup.ts`

| Command | Description |
|---------|-------------|
| `its intune intents` | List Endpoint Security policy intents (firewall, ASR, BitLocker, etc.) |
| `its intune intents get <id>` | Get an Endpoint Security intent with assignments expanded |

#### `its intune intents`

List Endpoint Security policy intents (firewall, ASR, BitLocker, etc.).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50) | 50 |
| `--all` | `` | Fetch all results (overrides --top, paginates up to 1000) | — |
| `--with-assignments` | `` | Expand assignment target group IDs inline | — |

**Examples:**

```bash
# Firewall, ASR, BitLocker policies
its intune intents

# Re-runs every 10s — handy for dashboards or incident response.
its intune intents --watch
```

#### `its intune intents get <id>`

Get an Endpoint Security intent with assignments expanded.

**Examples:**

```bash
its intune intents get <intent-id>
```

---

### updates

> Source: `src/providers/intune/commands/coverage.ts`

| Command | Description |
|---------|-------------|
| `its intune updates` | List Windows Update profiles. --type feature\|quality\|driver (default feature) |
| `its intune updates get <id>` | Get a Windows Update profile by id (auto-detects type — pass --type to disambiguate) |

#### `its intune updates`

List Windows Update profiles. --type feature|quality|driver (default feature).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--type` | `` | Profile category | feature |
| `--top` | `` | Number of results (default 50) | 50 |
| `--all` | `` | Fetch all results (overrides --top, paginates up to 1000) | — |
| `--with-assignments` | `` | Expand assignment target group IDs inline | — |

**Examples:**

```bash
its intune updates

# Re-runs every 10s — handy for dashboards or incident response.
its intune updates --watch
```

#### `its intune updates get <id>`

Get a Windows Update profile by id (auto-detects type — pass --type to disambiguate).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--type` | `` | Profile category | — |

**Examples:**

```bash
its intune updates get <ring-id>
```

---

### appconfig

| Command | Description |
|---------|-------------|
| `its intune appconfig` | List mobile app configuration policies (per-app key/value config) |
| `its intune appconfig get <id>` | Get an app configuration policy with assignments expanded |

#### `its intune appconfig`

List mobile app configuration policies (per-app key/value config).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | Number of results (default 50) | 50 |
| `--all` | `` | Fetch all results (overrides --top, paginates up to 1000) | — |
| `--with-assignments` | `` | Expand assignment target group IDs inline | — |

**Examples:**

```bash
its intune appconfig

# Re-runs every 10s — handy for dashboards or incident response.
its intune appconfig --watch
```

#### `its intune appconfig get <id>`

Get an app configuration policy with assignments expanded.

**Examples:**

```bash
its intune appconfig get <policy-id>
```

---

### appprotection

> Source: `src/providers/intune/commands/coverage.ts`

| Command | Description |
|---------|-------------|
| `its intune appprotection` | List App Protection (MAM) policies. --platform ios\|android (default ios) |
| `its intune appprotection get <id>` | Get an App Protection policy by id. Pass the id (or any natural identifier) as the positional arg. |

#### `its intune appprotection`

List App Protection (MAM) policies. --platform ios|android (default ios).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--platform` | `` | Mobile OS | ios |
| `--top` | `` | Number of results (default 50) | 50 |
| `--all` | `` | Fetch all results (overrides --top, paginates up to 1000) | — |
| `--with-assignments` | `` | Expand assignment target group IDs inline | — |

**Examples:**

```bash
its intune appprotection --platform ios

its intune appprotection --platform android

# Re-runs every 10s — handy for dashboards or incident response.
its intune appprotection --platform ios --watch
```

#### `its intune appprotection get <id>`

Get an App Protection policy by id. Pass the id (or any natural identifier) as the positional arg.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--platform` | `` | Mobile OS | ios |

**Examples:**

```bash
its intune appprotection get <policy-id>
```

---

### doctor

> Source: `src/providers/intune/commands/doctor.ts`

| Command | Description |
|---------|-------------|
| `its intune doctor` | Intune health snapshot — non-compliant devices, sync staleness, unencrypted endpoints, autopilot pending count |

#### `its intune doctor`

Intune health snapshot — non-compliant devices, sync staleness, unencrypted endpoints, autopilot pending count.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--stale-hours` | `` | Threshold for device sync staleness (default 48) | 48 |
| `--top` | `` | Maximum devices to scan (default 999) | 999 |

**Examples:**

```bash
its intune doctor

# Re-runs every 10s — handy for dashboards or incident response.
its intune doctor --watch
```

---

### audit

> Source: `src/providers/intune/commands/audit.ts`

| Command | Description |
|---------|-------------|
| `its intune audit` | Intune audit events — who did what, to which device, when. Covers wipes, retires, BitLocker key rotations, primary-user changes, policy and app edits. Newest first. BitLocker key READS are in the Entra directory audit, not here. |

#### `its intune audit`

Intune audit events — who did what, to which device, when. Covers wipes, retires, BitLocker key rotations, primary-user changes, policy and app edits. Newest first. BitLocker key READS are in the Entra directory audit, not here.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--since` | `` | How far back — 24h, 7d, 30d, or a date (default 7d) | — |
| `--actor` | `` | Match the person or app that did it | — |
| `--activity` | `` | Match the activity (e.g. wipe, bitlocker, delete) | — |
| `--category` | `` | Match the category (e.g. Device, Compliance, Application) | — |
| `--device` | `` | Match the affected resource's name or id | — |

**Examples:**

```bash
its intune audit

its intune audit --since 30d --activity wipe

its intune audit --since 14d --actor jane.smith@example.com
```

---

### android

> Source: `src/providers/intune/commands/manage.ts`

| Command | Description |
|---------|-------------|
| `its intune android` | Android Enterprise enrolment profiles (fully managed / dedicated / COPE) with token expiry and enrolled-device count. |
| `its intune android qr <profile>` | Save an Android Enterprise enrolment profile's QR code as a PNG (--out). The QR carries the enrolment token — anyone holding it can enrol a device, so treat the file like a password. --renew-days N mints a fresh token first (needed when it has expired). |

#### `its intune android`

Android Enterprise enrolment profiles (fully managed / dedicated / COPE) with token expiry and enrolled-device count.

```bash
its intune android
```

#### `its intune android qr <profile>`

Save an Android Enterprise enrolment profile's QR code as a PNG (--out). The QR carries the enrolment token — anyone holding it can enrol a device, so treat the file like a password. --renew-days N mints a fresh token first (needed when it has expired).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--out` | `` | PNG file to write (default <profile>.png) | — |
| `--renew-days` | `` | Mint a new token valid this many days (1-90) first | — |

**Examples:**

```bash
its intune android qr "Shop Floor Tablets" --out qr.png

its intune android qr "Shop Floor Tablets" --renew-days 90 --out qr.png
```

---

### app-configs

> Source: `src/providers/intune/commands/manage.ts`

| Command | Description |
|---------|-------------|
| `its intune app-configs` | Managed-device app configuration policies (e.g. Android managed Google Play app config). |
| `its intune app-configs create` | Create an app configuration policy from a JSON body (--file) — the Graph mobileAppConfiguration shape, which differs per platform, so it is passed through as-is. Needs @odata.type, displayName and targetedMobileApps. |
| `its intune app-configs assign <config_id>` | Add ONE group to an app configuration policy (--exclude to exclude it). Additive — existing assignments are kept. |

#### `its intune app-configs`

Managed-device app configuration policies (e.g. Android managed Google Play app config).

```bash
its intune app-configs
```

#### `its intune app-configs create`

Create an app configuration policy from a JSON body (--file) — the Graph mobileAppConfiguration shape, which differs per platform, so it is passed through as-is. Needs @odata.type, displayName and targetedMobileApps.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--file` | `` | JSON body | — |

**Examples:**

```bash
# Tip: copy an existing one with `its intune graph get /deviceAppManagement/mobileAppConfigurations/<id> --beta --json`, drop the id, edit
its intune app-configs create --file chrome-kiosk.json --confirm
```

#### `its intune app-configs assign <config_id>`

Add ONE group to an app configuration policy (--exclude to exclude it). Additive — existing assignments are kept.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--group` | `` | Group id or exact name | — |
| `--exclude` | `` | Exclude the group instead | — |

**Examples:**

```bash
its intune app-configs assign 3f5944e1-9e4a-4b02-9929-ca0bb290fdb4 --group "Facilities Tablets" --confirm
```

---

### enrolment

> Source: `src/providers/intune/commands/enrolment.ts`

| Command | Description |
|---------|-------------|
| `its intune enrolment restrictions` | Device enrolment restrictions per platform: whether the platform is blocked, personal devices blocked, and OS version limits. |
| `its intune enrolment set-restriction <config>` | Change one platform's enrolment restriction: --block-platform true\|false, --block-personal true\|false. Previews before→after without --confirm. If it 403s while you are signed in, your role lacks it — add --auth app. |
| `its intune enrolment create-restriction` | Create an enrolment restriction. --type platform (one platform: --platform, --block-platform, --block-personal) or --type limit (--limit 1-15 devices per user). New ones start unassigned; use assign-restriction. Priority is set with --priority (setPriority call after create; otherwise Intune puts it last). Previews without --confirm; reads back after. |
| `its intune enrolment assign-restriction <config>` | Assign an enrolment restriction to one or more groups (--group, repeatable or comma-separated), or take groups off with --remove. Graph's assign call replaces the whole list, so this reads the current assignments, merges your change and sends the full list. Previews the final list without --confirm; reads back after. --priority also sets priority. |

#### `its intune enrolment restrictions`

Device enrolment restrictions per platform: whether the platform is blocked, personal devices blocked, and OS version limits.

```bash
its intune enrolment restrictions
```

#### `its intune enrolment set-restriction <config>`

Change one platform's enrolment restriction: --block-platform true|false, --block-personal true|false. Previews before→after without --confirm. If it 403s while you are signed in, your role lacks it — add --auth app.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--platform` | `` | Platform | — |
| `--block-platform` | `` | Block the whole platform | — |
| `--block-personal` | `` | Block personally-owned devices | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune enrolment set-restriction "All users and all devices" --platform androidForWork --block-personal true --confirm
```

#### `its intune enrolment create-restriction`

Create an enrolment restriction. --type platform (one platform: --platform, --block-platform, --block-personal) or --type limit (--limit 1-15 devices per user). New ones start unassigned; use assign-restriction. Priority is set with --priority (setPriority call after create; otherwise Intune puts it last). Previews without --confirm; reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--name` | `` | Display name | — |
| `--description` | `` | Description | — |
| `--type` | `` | Restriction type | — |
| `--platform` | `` | Platform (type platform) | — |
| `--block-platform` | `` | Block the whole platform (default false) | — |
| `--block-personal` | `` | Block personally-owned devices (default false) | — |
| `--limit` | `` | Devices per user, 1-15 (type limit) | — |
| `--priority` | `` | Priority, 1 is highest | — |
| `--confirm` | `` | Create it | — |

**Examples:**

```bash
its intune enrolment create-restriction --name "Block personal iOS" --type platform --platform ios --block-personal true --confirm

its intune enrolment create-restriction --name "5 devices" --type limit --limit 5 --confirm
```

#### `its intune enrolment assign-restriction <config>`

Assign an enrolment restriction to one or more groups (--group, repeatable or comma-separated), or take groups off with --remove. Graph's assign call replaces the whole list, so this reads the current assignments, merges your change and sends the full list. Previews the final list without --confirm; reads back after. --priority also sets priority.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--group` | `` | Group id or exact name (repeat or comma-separate) | — |
| `--remove` | `` | Remove the group(s) instead of adding | — |
| `--priority` | `` | Also set priority, 1 is highest | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune enrolment assign-restriction "Block personal iOS" --group "All Staff" --confirm

its intune enrolment assign-restriction "Block personal iOS" --group "All Staff" --remove --confirm
```

---

### update-rings

> Source: `src/providers/intune/commands/update-rings.ts`

| Command | Description |
|---------|-------------|
| `its intune update-rings` | Windows Update rings (Update for Business profiles) with their deferrals and deadlines. |
| `its intune update-rings get <ring>` | One update ring with its assignments. Pass the id or the exact name. |
| `its intune update-rings create <name>` | Create a Windows Update ring. --quality-deferral (0-30) and --feature-deferral (0-365) are required; --deadline-quality, --deadline-feature (0-30) and --grace (0-7) are optional. Previews without --confirm, then reads the ring back and reports verified. Assign it with `update-rings assign`. |
| `its intune update-rings update <ring>` | Change day settings on an update ring (same flags as create; only the ones you pass change). Previews before→after without --confirm, then reads back and reports verified. |
| `its intune update-rings assign <ring>` | Add ONE group to an update ring (--exclude to exclude it). Additive: existing assignments are kept. Refuses a group the ring already targets. Previews without --confirm, then reads back and reports verified. |
| `its intune update-rings device <device>` | Read-only: which Windows Update ring(s) and feature/quality update profiles apply to one PC, with state and a one-line why. Says what it couldn't determine. |

#### `its intune update-rings`

Windows Update rings (Update for Business profiles) with their deferrals and deadlines.

```bash
its intune update-rings
```

#### `its intune update-rings get <ring>`

One update ring with its assignments. Pass the id or the exact name.

```bash
its intune update-rings get <ring>
```

#### `its intune update-rings create <name>`

Create a Windows Update ring. --quality-deferral (0-30) and --feature-deferral (0-365) are required; --deadline-quality, --deadline-feature (0-30) and --grace (0-7) are optional. Previews without --confirm, then reads the ring back and reports verified. Assign it with `update-rings assign`.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--quality-deferral` | `` | Defer quality updates by N days (0-30) | — |
| `--feature-deferral` | `` | Defer feature updates by N days (0-365) | — |
| `--deadline-quality` | `` | Quality update deadline in days (0-30) | — |
| `--deadline-feature` | `` | Feature update deadline in days (0-30) | — |
| `--grace` | `` | Grace period after the deadline before a forced restart, in days (0-7) | — |
| `--confirm` | `` | Create the ring | — |

**Examples:**

```bash
its intune update-rings create "Pilot ring" --quality-deferral 7 --feature-deferral 30 --deadline-quality 3 --grace 2 --confirm
```

#### `its intune update-rings update <ring>`

Change day settings on an update ring (same flags as create; only the ones you pass change). Previews before→after without --confirm, then reads back and reports verified.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--quality-deferral` | `` | Defer quality updates by N days (0-30) | — |
| `--feature-deferral` | `` | Defer feature updates by N days (0-365) | — |
| `--deadline-quality` | `` | Quality update deadline in days (0-30) | — |
| `--deadline-feature` | `` | Feature update deadline in days (0-30) | — |
| `--grace` | `` | Grace period after the deadline before a forced restart, in days (0-7) | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune update-rings update "Pilot ring" --feature-deferral 60 --confirm
```

#### `its intune update-rings assign <ring>`

Add ONE group to an update ring (--exclude to exclude it). Additive: existing assignments are kept. Refuses a group the ring already targets. Previews without --confirm, then reads back and reports verified.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--group` | `` | Group id or exact name | — |
| `--exclude` | `` | Exclude the group instead | — |
| `--confirm` | `` | Apply the assignment | — |

**Examples:**

```bash
its intune update-rings assign "Pilot ring" --group "Pilot PCs" --confirm

its intune update-rings assign "Pilot ring" --group "Finance PCs" --exclude --confirm
```

#### `its intune update-rings device <device>`

Read-only: which Windows Update ring(s) and feature/quality update profiles apply to one PC, with state and a one-line why. Says what it couldn't determine.

**Examples:**

```bash
its intune update-rings device PC-0123
```

---

### filters

> Source: `src/providers/intune/commands/filters.ts`

| Command | Description |
|---------|-------------|
| `its intune filters` | List Intune assignment filters (the include/exclude rules used on app and policy assignments): name, platform, rule. Beta Graph endpoint. Read-only. |
| `its intune filters get <filter>` | Show one assignment filter by id or exact name, including its rule. Read-only. |
| `its intune filters update <filter>` | Change an assignment filter's --rule, --name or --description. A new rule is checked with Graph's validateFilter first and refused if invalid. Previews before→after without --confirm; reads back after. Which apps and policies use the filter is not shown (no cheap way to get it): check the Intune portal's filter report before widening or narrowing a rule. |

#### `its intune filters`

List Intune assignment filters (the include/exclude rules used on app and policy assignments): name, platform, rule. Beta Graph endpoint. Read-only.

**Examples:**

```bash
its intune filters list
```

#### `its intune filters get <filter>`

Show one assignment filter by id or exact name, including its rule. Read-only.

**Examples:**

```bash
its intune filters get "Windows - Autopilot"
```

#### `its intune filters update <filter>`

Change an assignment filter's --rule, --name or --description. A new rule is checked with Graph's validateFilter first and refused if invalid. Previews before→after without --confirm; reads back after. Which apps and policies use the filter is not shown (no cheap way to get it): check the Intune portal's filter report before widening or narrowing a rule.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--rule` | `` | New rule expression | — |
| `--name` | `` | New display name | — |
| `--description` | `` | New description | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune filters update "Windows - Autopilot" --rule '(device.model -startsWith "Latitude")' --confirm
```

---

### profiles

> Source: `src/providers/intune/commands/profiles.ts`

| Command | Description |
|---------|-------------|
| `its intune profiles assign <profile>` | Assign a configuration profile (device configuration or settings catalog policy) to groups: --group to include, --exclude-group to exclude (both repeatable or comma-separated). --remove takes the named groups off instead. Graph's assign call replaces the whole list, so this reads the current assignments, merges and sends the full list. Previews the result without --confirm; reads back after. |

#### `its intune profiles assign <profile>`

Assign a configuration profile (device configuration or settings catalog policy) to groups: --group to include, --exclude-group to exclude (both repeatable or comma-separated). --remove takes the named groups off instead. Graph's assign call replaces the whole list, so this reads the current assignments, merges and sends the full list. Previews the result without --confirm; reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--group` | `` | Group id or exact name to include | — |
| `--exclude-group` | `` | Group id or exact name to exclude | — |
| `--remove` | `` | Remove the named group(s) instead of adding | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune profiles assign "Edge policy" --group "All Staff" --confirm

its intune profiles assign "Edge policy" --exclude-group "Kiosks" --confirm

its intune profiles assign "Edge policy" --group "All Staff" --remove --confirm
```

---

### edge

> Source: `src/providers/intune/commands/edge.ts`

| Command | Description |
|---------|-------------|
| `its intune edge block-urls` | Show the Edge URL block list. With --policy, that settings catalog policy; without it, every policy that has an Edge URLBlocklist setting. |
| `its intune edge add-block-url <url>` | Add URL patterns to the Edge URLBlocklist in a settings catalog policy. Reads the current list, merges, sends the whole setting back. --create makes the policy (Windows, unassigned) when no policy has that name. Previews without --confirm; reads back after. |
| `its intune edge remove-block-url <url>` | Take URL patterns off the Edge URLBlocklist in a settings catalog policy. Reads the current list, drops the exact matches, sends the whole setting back. Previews without --confirm; reads back after. |

#### `its intune edge block-urls`

Show the Edge URL block list. With --policy, that settings catalog policy; without it, every policy that has an Edge URLBlocklist setting.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--policy` | `` | Settings catalog policy id or exact name | — |

**Examples:**

```bash
its intune edge block-urls

its intune edge block-urls --policy "Edge block list"
```

#### `its intune edge add-block-url <url>`

Add URL patterns to the Edge URLBlocklist in a settings catalog policy. Reads the current list, merges, sends the whole setting back. --create makes the policy (Windows, unassigned) when no policy has that name. Previews without --confirm; reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--policy` | `` | Settings catalog policy id or exact name | — |
| `--create` | `` | Create the policy if it does not exist | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune edge add-block-url example.com "*.bad.net" --policy "Edge block list" --confirm
```

#### `its intune edge remove-block-url <url>`

Take URL patterns off the Edge URLBlocklist in a settings catalog policy. Reads the current list, drops the exact matches, sends the whole setting back. Previews without --confirm; reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--policy` | `` | Settings catalog policy id or exact name | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune edge remove-block-url example.com "*.bad.net" --policy "Edge block list" --confirm
```

---

### cloudpcs

> Source: `src/providers/intune/commands/cloudpcs.ts`

| Command | Description |
|---------|-------------|
| `its intune cloudpcs` | List Windows 365 Cloud PCs: name, user, status, provisioning policy, service plan, last login (when Graph returns it). Needs CloudPC.Read.All. Read-only. |
| `its intune cloudpcs get <pc>` | Show one Cloud PC by id, exact name or exact user principal name. Read-only. |
| `its intune cloudpcs policies` | List Windows 365 provisioning policies (what new and reprovisioned Cloud PCs are built from). Needs CloudPC.Read.All. Read-only. |
| `its intune cloudpcs restart <pc>` | Restart (reboot) a Cloud PC. Whoever is signed in loses unsaved work. Exact name or id only. Previews without --confirm. Needs CloudPC.ReadWrite.All. |
| `its intune cloudpcs reprovision <pc>` | REPROVISION a Cloud PC: WIPES it and rebuilds it from its provisioning policy. Everything on it is lost and the user is disconnected. its cannot tell whether you are signed in to that PC, so it needs --confirm AND --confirm-name <the PC's name>. Exact name or id only. Needs CloudPC.ReadWrite.All. |

#### `its intune cloudpcs`

List Windows 365 Cloud PCs: name, user, status, provisioning policy, service plan, last login (when Graph returns it). Needs CloudPC.Read.All. Read-only.

**Examples:**

```bash
its intune cloudpcs list
```

#### `its intune cloudpcs get <pc>`

Show one Cloud PC by id, exact name or exact user principal name. Read-only.

**Examples:**

```bash
its intune cloudpcs get CPC-tony
```

#### `its intune cloudpcs policies`

List Windows 365 provisioning policies (what new and reprovisioned Cloud PCs are built from). Needs CloudPC.Read.All. Read-only.

**Examples:**

```bash
its intune cloudpcs policies
```

#### `its intune cloudpcs restart <pc>`

Restart (reboot) a Cloud PC. Whoever is signed in loses unsaved work. Exact name or id only. Previews without --confirm. Needs CloudPC.ReadWrite.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
its intune cloudpcs restart CPC-tony --confirm
```

#### `its intune cloudpcs reprovision <pc>`

REPROVISION a Cloud PC: WIPES it and rebuilds it from its provisioning policy. Everything on it is lost and the user is disconnected. its cannot tell whether you are signed in to that PC, so it needs --confirm AND --confirm-name <the PC's name>. Exact name or id only. Needs CloudPC.ReadWrite.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Apply the change | — |
| `--confirm-name` | `` | The Cloud PC's name, typed again | — |

**Examples:**

```bash
its intune cloudpcs reprovision CPC-tony --confirm --confirm-name CPC-tony
```

---

### graph

| Command | Description |
|---------|-------------|
| `its intune graph get <path>` | Raw Graph GET — pass any /v1.0 or /beta path (use --beta for beta) |
| `its intune graph post <path>` | Raw Graph POST — pass any /v1.0 or /beta path (use --beta for beta) |
| `its intune graph patch <path>` | Raw Graph PATCH — pass any /v1.0 or /beta path (use --beta for beta) |
| `its intune graph put <path>` | Raw Graph PUT — pass any /v1.0 or /beta path (use --beta for beta) |
| `its intune graph delete <path>` | Raw Graph DELETE — pass any /v1.0 or /beta path (use --beta for beta) |

#### `its intune graph get <path>`

Raw Graph GET — pass any /v1.0 or /beta path (use --beta for beta).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--beta` | `` | Use /beta instead of /v1.0 | — |
| `--header` | `` | Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal) | — |
| `--all` | `` | Follow @odata.nextLink and merge every page's value (stops at 50 pages) | — |
| `--raw` | `` | Return the response body as raw bytes (no JSON decode). Required for binary endpoints like /content. Currently honoured by the `sp` provider. | — |
| `--out` | `` | Write the response to this file path instead of stdout. Implies --raw. | — |

**Examples:**

```bash
its intune graph get /users

its intune graph get /administrativeUnits --beta

its intune graph get /users --header ConsistencyLevel=eventual

its intune graph get "/deviceManagement/managedDevices?$top=5"
```

#### `its intune graph post <path>`

Raw Graph POST — pass any /v1.0 or /beta path (use --beta for beta).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--body` | `` | Request body — inline JSON string or @file.json to read from disk | — |
| `--beta` | `` | Use /beta instead of /v1.0 | — |
| `--header` | `` | Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal) | — |

**Examples:**

```bash
its intune graph post /users --body '{"displayName":"Jane Smith"}' --confirm

its intune graph post /administrativeUnits --beta --confirm

its intune graph post /users --header ConsistencyLevel=eventual --confirm

its intune graph post "/deviceManagement/managedDevices/<id>/syncDevice" --confirm

# Pipe-friendly output — use with jq / scripts.
its intune graph post "/deviceManagement/managedDevices/<id>/syncDevice" --json --confirm
```

#### `its intune graph patch <path>`

Raw Graph PATCH — pass any /v1.0 or /beta path (use --beta for beta).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--body` | `` | Request body — inline JSON string or @file.json to read from disk | — |
| `--beta` | `` | Use /beta instead of /v1.0 | — |
| `--header` | `` | Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal) | — |

**Examples:**

```bash
its intune graph patch /users --body '{"displayName":"Jane Smith"}' --confirm

its intune graph patch /administrativeUnits --beta --confirm

its intune graph patch /users --header ConsistencyLevel=eventual --confirm

its intune graph patch "/deviceManagement/deviceCompliancePolicies/<id>" --body @./patch.json --confirm

# Pipe-friendly output — use with jq / scripts.
its intune graph patch "/deviceManagement/deviceCompliancePolicies/<id>" --body @./patch.json --json --confirm
```

#### `its intune graph put <path>`

Raw Graph PUT — pass any /v1.0 or /beta path (use --beta for beta).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--body` | `` | Request body — inline JSON string or @file.json to read from disk | — |
| `--beta` | `` | Use /beta instead of /v1.0 | — |
| `--header` | `` | Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal) | — |

**Examples:**

```bash
its intune graph put /users --body '{"displayName":"Jane Smith"}' --confirm

its intune graph put /administrativeUnits --beta --confirm

its intune graph put /users --header ConsistencyLevel=eventual --confirm

its intune graph put "/deviceManagement/managedDevices/<id>" --body @./body.json --confirm

# Pipe-friendly output — use with jq / scripts.
its intune graph put "/deviceManagement/managedDevices/<id>" --body @./body.json --json --confirm
```

#### `its intune graph delete <path>`

Raw Graph DELETE — pass any /v1.0 or /beta path (use --beta for beta).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--beta` | `` | Use /beta instead of /v1.0 | — |
| `--header` | `` | Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal) | — |

**Examples:**

```bash
# Needs --confirm; the path is sent exactly as given
its intune graph delete /groups/8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --confirm

its intune graph delete /administrativeUnits --beta --confirm

its intune graph delete /users --header ConsistencyLevel=eventual --confirm

its intune graph delete "/deviceManagement/managedDevices/<id>" --confirm
```

---
