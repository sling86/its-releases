# Exchange Online (`exo`)

Exchange Online — distribution groups, shared mailboxes, permissions, mail flow rules, accepted domains.

[Index](./index.md) · [CLI Reference](./cli.md) · [README](../README.md)
Other providers: [rmm](./rmm.md) · [entra](./entra.md) · [dokploy](./dokploy.md) · [bw](./bw.md) · [sp](./sp.md) · [unifi](./unifi.md) · [wrike](./wrike.md) · [az](./az.md) · [intune](./intune.md) · [protect](./protect.md) · [pbi](./pbi.md) · [pa](./pa.md) · [hr](./hr.md) · [attendance](./attendance.md) · [bc](./bc.md) · [ctxc](./ctxc.md) · [docs](./docs.md) · [outlook](./outlook.md) · [teams](./teams.md) · [yodeck](./yodeck.md) · [purview](./purview.md)

## Contents

- [Setup](#setup)
- [groups](#groups)
- [mailboxes](#mailboxes)
- [inbox-rules](#inbox-rules)
- [rules](#rules)
- [transport-rules](#transport-rules)
- [domains](#domains)
- [dkim](#dkim)
- [trace](#trace)
- [autoreply](#autoreply)
- [recipients](#recipients)
- [forwarding](#forwarding)
- [rooms](#rooms)
- [app-access](#app-access)
- [audit](#audit)
- [sharing-policies](#sharing-policies)
- [quarantine](#quarantine)
- [allowblock](#allowblock)
- [outbound-spam](#outbound-spam)
- [remote-domains](#remote-domains)
- [antiphish](#antiphish)
- [submissions](#submissions)

## Setup

```bash
its exo setup           # Interactive wizard
its exo setup --check   # Check configuration status
its exo setup --reset   # Re-run setup (overwrite config)
```

### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `TENANT_ID` | Microsoft Entra tenant ID (same as Entra provider) |
| `EXO_APP_ID` | App-only fallback only: app registration with `Exchange.ManageAsApp` permission |
| `EXO_CERT_THUMBPRINT` | SHA1 thumbprint of the certificate in the Windows cert store |
| `EXO_CERTIFICATE_PATH` | Path to a PEM certificate containing its private key (POSIX) |
| `EXO_ORGANIZATION` | Exchange Online organisation (e.g. `contoso.onmicrosoft.com`) |

Requires **PowerShell 7** (`pwsh`) and the **ExchangeOnlineManagement** module. Runs as **you**: sign in with `its auth login` and the delegated token goes to `Connect-ExchangeOnline -AccessToken` through the child process environment (never argv), so Exchange RBAC follows your own roles. Only `TENANT_ID` and `EXO_ORGANIZATION` are needed. The sign-in app needs the delegated `Exchange.Manage` permission (Office 365 Exchange Online). Run `its exo setup` to check prerequisites and install the module.

**App-only fallback (opt-in).** With no usable sign-in the client stops with an error. Set `ITS_APP_ONLY_FALLBACK=1`, or pass `--auth app` for one call, to use a self-signed certificate on a dedicated Entra app registration with `Exchange.ManageAsApp` permission instead.

On Windows, the certificate lives in the current user's cert store (`Cert:\CurrentUser\My`) and is selected by `EXO_CERT_THUMBPRINT`. That parameter does not exist off Windows, so on Linux and macOS set `EXO_CERTIFICATE_PFX` (plus `EXO_CERTIFICATE_PASSWORD` if the .pfx has one), or `EXO_CERTIFICATE_PATH` for a PEM — adding `EXO_CERTIFICATE_KEY_PATH` when the private key sits in its own file.

### Source Files

| File | Purpose |
|------|---------|
| `src/providers/exo/client.ts` | API client methods |
| `src/providers/exo/types.ts` | TypeScript interfaces |
| `src/providers/exo/commands/` | Command definitions (split by resource) |
| `src/providers/exo/antiphish.ts` | antiphish |
| `src/providers/exo/audit-log.ts` | audit log |
| `src/providers/exo/definition.ts` | definition |
| `src/providers/exo/inbox-rule-scripts.ts` | inbox rule scripts |
| `src/providers/exo/protection.ts` | protection |
| `src/providers/exo/resolve.ts` | resolve |
| `src/providers/exo/room-scripts.ts` | room scripts |
| `src/providers/exo/rooms-assess.ts` | rooms assess |
| `src/providers/exo/submissions.ts` | submissions |
| `src/providers/exo/transport-rule-scripts.ts` | transport rule scripts |
| `src/providers/exo/windows-timezones.ts` | windows timezones |

## Resources

### groups

> Source: `src/providers/exo/commands/groups.ts`

| Command | Description |
|---------|-------------|
| `its exo groups` | List all distribution groups. Surfaces the most common fields; pass --json for raw shape. |
| `its exo groups get <group>` | Get distribution group details. Pass the id (or any natural identifier) as the positional arg. |
| `its exo groups members <group>` | List members of a distribution group. Returns direct members; nested groups aren't expanded. |
| `its exo groups create <name>` | Create a new distribution group. Idempotent on duplicate names — use update/edit to mutate an existing record. |
| `its exo groups delete <group>` | Delete a distribution group. Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record. |
| `its exo groups add-member <group> <member>` | Add a member to a distribution group. Idempotent — already-a-member is a no-op. |
| `its exo groups remove-member <group> <member>` | Remove a member from a distribution group. Reverse of add-member. --confirm required. |

#### `its exo groups`

List all distribution groups. Surfaces the most common fields; pass --json for raw shape.

**Examples:**

```bash
its exo groups

# Re-runs every 10s — handy for dashboards or incident response.
its exo groups --watch
```

#### `its exo groups get <group>`

Get distribution group details. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its exo groups get "All Staff"
```

#### `its exo groups members <group>`

List members of a distribution group. Returns direct members; nested groups aren't expanded.

**Examples:**

```bash
its exo groups members "All Staff"
```

#### `its exo groups create <name>`

Create a new distribution group. Idempotent on duplicate names — use update/edit to mutate an existing record.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--alias` | `` | Email alias (before @domain) | — |
| `--managed-by` | `` | Owner email address | — |
| `--type` | `` | Group type | distribution |

**Examples:**

```bash
its exo groups create "All Finance" --alias all-finance --managed-by jane.smith@example.com --confirm

its exo groups create "Marketing Team" --type distribution --alias marketing --confirm

# Pipe-friendly output — use with jq / scripts.
its exo groups create "Marketing Team" --type distribution --alias marketing --json --confirm
```

#### `its exo groups delete <group>`

Delete a distribution group. Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to perform this destructive deletion | — |

**Examples:**

```bash
its exo groups delete sales@example.com --confirm

its exo groups delete "Old DL" --confirm
```

#### `its exo groups add-member <group> <member>`

Add a member to a distribution group. Idempotent — already-a-member is a no-op.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--bypass-manager-check` | `` | Pass -BypassSecurityGroupManagerCheck. Needed for security groups with no manager (e.g. app access policy scope groups), else Exchange says only a manager can change them. Needs the Exchange admin role | — |

**Examples:**

```bash
its exo groups add-member "All Finance" jane.smith@example.com --confirm

its exo groups add-member "All Staff" jane.smith@example.com --confirm

# Pipe-friendly output — use with jq / scripts.
its exo groups add-member "All Staff" jane.smith@example.com --json --confirm
```

#### `its exo groups remove-member <group> <member>`

Remove a member from a distribution group. Reverse of add-member. --confirm required.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to remove the member | — |
| `--bypass-manager-check` | `` | Pass -BypassSecurityGroupManagerCheck. Needed for security groups with no manager (e.g. app access policy scope groups), else Exchange says only a manager can change them. Needs the Exchange admin role | — |

**Examples:**

```bash
its exo groups remove-member sales@example.com jo@example.com --confirm

its exo groups remove-member "All Staff" jane.smith@example.com
```

---

### mailboxes

> Source: `src/providers/exo/commands/mailboxes.ts`

| Command | Description |
|---------|-------------|
| `its exo mailboxes set-inbox-rule <mailbox> <rule>` | Change one inbox rule (Set-InboxRule, Enable-/Disable-InboxRule). Only the flags you give change. Refuses an ambiguous rule name. Microsoft documents that changing an inbox rule removes the mailbox's client-side Outlook rules (not listed or backed up here). --forward-to REPLACES the rule's current forward list. Forwarding outside the organisation is warned about in the preview and needs --allow-external. Preview without --confirm; reads the rule back after. |
| `its exo mailboxes` | List mailboxes (optionally filtered by type). Surfaces the most common fields; pass --json for raw shape. |
| `its exo mailboxes get <mailbox>` | Get mailbox details (accepts partial name, alias, or email) |
| `its exo mailboxes stats <mailbox>` | Get mailbox size and item statistics. Aggregated statistics — counts, totals, percentiles. |
| `its exo mailboxes message-config <mailbox>` | Compose defaults for a mailbox — font name, size, colour and style, HTML or plain text, and whether a signature is auto-added. What a drafted reply has to match to read as the person's own. |
| `its exo mailboxes create <name> <alias>` | Create a shared mailbox. Idempotent on duplicate names — use update/edit to mutate an existing record. |
| `its exo mailboxes permissions <mailbox>` | List non-inherited permissions on a mailbox. Returns access grants on the resource. |
| `its exo mailboxes add-permission <mailbox> <user>` | Grant mailbox access to a user. Grant a new permission. Idempotent. |
| `its exo mailboxes remove-permission <mailbox> <user>` | Remove mailbox access from a user. Revoke a permission. --confirm required. |
| `its exo mailboxes forwarding <mailbox>` | Show forwarding configuration for a mailbox. Audit pass — find mailboxes with forwarding configured. |
| `its exo mailboxes inbox-rules <mailbox>` | List server-side inbox rules for one mailbox, including forwarding, redirect and delete actions. |
| `its exo mailboxes remove-inbox-rule <mailbox> <rule>` | Delete one exact server-side inbox rule from a mailbox. Refuses ambiguous names and verifies removal. --confirm required; --dry-run looks the rule up and shows it without removing anything. Microsoft documents that Remove-InboxRule also removes client-side Outlook rules on the mailbox; those can't be listed here, so can't be backed up from this output. |
| `its exo mailboxes user-access <user>` | What a user can get into: shared mailboxes they have FullAccess to (scans every shared mailbox — can take up to 5 minutes) and every recipient they can SendAs (quick, filtered server-side). --rights narrows to one. |
| `its exo mailboxes add-alias <mailbox> <address>` | Add ONE secondary SMTP address to a mailbox, keeping every existing address (Set-Mailbox -EmailAddresses @{add=...}). Unlike `entra users update --set proxyAddresses`, nothing else is touched. Cloud-only mailboxes; synced ones are changed on-prem. |
| `its exo mailboxes remove-alias <mailbox> <address>` | Remove ONE secondary SMTP address from a mailbox, keeping the rest. Refuses the primary address. If Exchange says the address is used as WindowsLiveId, it is also the sign-in name: run `its entra users update <id> --set userPrincipalName=<onmicrosoft address>` first, wait about 20 seconds, then remove-alias (the UPN change also makes that address primary). |
| `its exo mailboxes set-primary <mailbox> <address>` | Make an address the PRIMARY SMTP address of a mailbox. The old primary stays as a secondary (or is dropped with --remove-old); every other address is kept. The address is added if the mailbox lacks it, and must be on an accepted domain. Cloud-only mailboxes; synced ones are refused (change them on-prem). Re-reads the mailbox and fails if the change is not there. If the old address is the account's sign-in name (WindowsLiveId), change the UPN first with `its entra users update <id> --set userPrincipalName=<onmicrosoft address>`, wait about 20 seconds, then remove the old alias with remove-alias. --remove-old does nothing when the address is already primary. |
| `its exo mailboxes set-forwarding <mailbox> <target>` | Configure mailbox forwarding. Set a mailbox forward. --confirm required. |
| `its exo mailboxes clear-forwarding <mailbox>` | Remove the mailbox's own forward: clears ForwardingAddress and ForwardingSmtpAddress and sets DeliverToMailboxAndForward false. Shows the current forward without --confirm; reads it back after. (The outbound spam policy exception is `exo forwarding remove-mailbox`.) |
| `its exo mailboxes set-type <mailbox> <type>` | Convert a mailbox between user and shared (Set-Mailbox -Type). Common at offboarding — flip a leaver's mailbox to Shared. |
| `its exo mailboxes set-visibility <mailbox>` | Hide or show a mailbox in the global address list (GAL). Pass exactly one of --hide / --show. |
| `its exo mailboxes delete <mailbox>` | Delete a mailbox. For a UserMailbox this ALSO deletes the Entra user account (Remove-Mailbox removes both), soft-deleted for 30 days. This is not how THF offboards a leaver — that converts to shared and hides from the GAL. The intended use is an orphaned shared, room, or equipment mailbox. Requires --confirm, and a UserMailbox additionally requires --delete-account. |
| `its exo mailboxes archive <mailbox-or-enable> [mailbox]` | Read archive status, quota, size and retention policy. Use archive enable <mailbox> to enable it; --auto-expanding also enables auto-expansion (cannot be turned off). Writes preview without --confirm and read back afterwards. |
| `its exo mailboxes retention-policy <mailbox>` | Show the mailbox's assigned MRM retention policy (also shown by mailboxes archive). |
| `its exo mailboxes set-retention-policy <mailbox> <policy>` | Assign an existing MRM retention policy. Previews without --confirm; reads back after the write. |

#### `its exo mailboxes set-inbox-rule <mailbox> <rule>`

Change one inbox rule (Set-InboxRule, Enable-/Disable-InboxRule). Only the flags you give change. Refuses an ambiguous rule name. Microsoft documents that changing an inbox rule removes the mailbox's client-side Outlook rules (not listed or backed up here). --forward-to REPLACES the rule's current forward list. Forwarding outside the organisation is warned about in the preview and needs --allow-external. Preview without --confirm; reads the rule back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--enabled` | `` | Turn the rule on or off | — |
| `--name` | `` | Rename the rule | — |
| `--move-to` | `` | Move matching mail to this folder (a name in this mailbox, or a full id like user@x.com:\Archive) | — |
| `--forward-to` | `` | Forward matching mail to this address (replaces the current forward list) | — |
| `--stop-processing` | `` | Stop processing later rules when this one matches | — |
| `--allow-external` | `` | Allow --forward-to an address outside the organisation | — |
| `--accept-client-rule-loss` | `` | Required with --confirm: accept that Exchange deletes this mailbox's Outlook-only (client-side) rules | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo mailboxes set-inbox-rule accounts@example.com "Forward invoices" --enabled off --confirm

its exo mailboxes set-inbox-rule accounts@example.com "Invoices" --move-to Archive
```

#### `its exo mailboxes`

List mailboxes (optionally filtered by type). Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--type` | `-t` | Mailbox type filter | — |

**Examples:**

```bash
its exo mailboxes

its exo mailboxes --type SharedMailbox

its exo mailboxes --type RoomMailbox
```

#### `its exo mailboxes get <mailbox>`

Get mailbox details (accepts partial name, alias, or email).

**Examples:**

```bash
its exo mailboxes get jane.smith@example.com
```

#### `its exo mailboxes stats <mailbox>`

Get mailbox size and item statistics. Aggregated statistics — counts, totals, percentiles.

**Examples:**

```bash
its exo mailboxes stats jane.smith@example.com
```

#### `its exo mailboxes message-config <mailbox>`

Compose defaults for a mailbox — font name, size, colour and style, HTML or plain text, and whether a signature is auto-added. What a drafted reply has to match to read as the person's own.

**Examples:**

```bash
its exo mailboxes message-config jane.smith@example.com
```

#### `its exo mailboxes create <name> <alias>`

Create a shared mailbox. Idempotent on duplicate names — use update/edit to mutate an existing record.

**Examples:**

```bash
its exo mailboxes create "IT Helpdesk" helpdesk --confirm

its exo mailboxes create "Support" support --confirm

# Pipe-friendly output — use with jq / scripts.
its exo mailboxes create "Support" support --json --confirm
```

#### `its exo mailboxes permissions <mailbox>`

List non-inherited permissions on a mailbox. Returns access grants on the resource.

**Examples:**

```bash
its exo mailboxes permissions shared@example.com
```

#### `its exo mailboxes add-permission <mailbox> <user>`

Grant mailbox access to a user. Grant a new permission. Idempotent.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--rights` | `-r` | Access rights to grant | FullAccess |

**Examples:**

```bash
its exo mailboxes add-permission helpdesk jane.smith@example.com --rights FullAccess --confirm

its exo mailboxes add-permission shared@example.com jane.smith@example.com --rights FullAccess --confirm

# Pipe-friendly output — use with jq / scripts.
its exo mailboxes add-permission shared@example.com jane.smith@example.com --rights FullAccess --json --confirm
```

#### `its exo mailboxes remove-permission <mailbox> <user>`

Remove mailbox access from a user. Revoke a permission. --confirm required.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--rights` | `-r` | Access rights to revoke | FullAccess |
| `--confirm` | `` | Required to revoke the permission | — |

**Examples:**

```bash
its exo mailboxes remove-permission shared@example.com jo@example.com --confirm

its exo mailboxes remove-permission shared@example.com jane.smith@example.com
```

#### `its exo mailboxes forwarding <mailbox>`

Show forwarding configuration for a mailbox. Audit pass — find mailboxes with forwarding configured.

**Examples:**

```bash
its exo mailboxes forwarding jane.smith@example.com
```

#### `its exo mailboxes inbox-rules <mailbox>`

List server-side inbox rules for one mailbox, including forwarding, redirect and delete actions.

```bash
its exo mailboxes inbox-rules <mailbox>
```

#### `its exo mailboxes remove-inbox-rule <mailbox> <rule>`

Delete one exact server-side inbox rule from a mailbox. Refuses ambiguous names and verifies removal. --confirm required; --dry-run looks the rule up and shows it without removing anything. Microsoft documents that Remove-InboxRule also removes client-side Outlook rules on the mailbox; those can't be listed here, so can't be backed up from this output.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm permanent deletion of the inbox rule. Per Microsoft, this also removes client-side Outlook rules on the mailbox (not listed or backed up here) | — |
| `--dry-run` | `` | Look up and show the rule that would be removed; removes nothing | — |

**Examples:**

```bash
its exo mailboxes remove-inbox-rule accounts@example.com "Forward invoices" --confirm
```

#### `its exo mailboxes user-access <user>`

What a user can get into: shared mailboxes they have FullAccess to (scans every shared mailbox — can take up to 5 minutes) and every recipient they can SendAs (quick, filtered server-side). --rights narrows to one.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--rights` | `` | Which rights to check (default all) | — |

**Examples:**

```bash
# Every shared mailbox jane has rights on
its exo mailboxes user-access jane.smith@example.com
```

#### `its exo mailboxes add-alias <mailbox> <address>`

Add ONE secondary SMTP address to a mailbox, keeping every existing address (Set-Mailbox -EmailAddresses @{add=...}). Unlike `entra users update --set proxyAddresses`, nothing else is touched. Cloud-only mailboxes; synced ones are changed on-prem.

**Examples:**

```bash
its exo mailboxes add-alias jo@example.com jo.bloggs@example.com --confirm
```

#### `its exo mailboxes remove-alias <mailbox> <address>`

Remove ONE secondary SMTP address from a mailbox, keeping the rest. Refuses the primary address. If Exchange says the address is used as WindowsLiveId, it is also the sign-in name: run `its entra users update <id> --set userPrincipalName=<onmicrosoft address>` first, wait about 20 seconds, then remove-alias (the UPN change also makes that address primary).

**Examples:**

```bash
its exo mailboxes remove-alias jo@example.com jo.bloggs@example.com --confirm
```

#### `its exo mailboxes set-primary <mailbox> <address>`

Make an address the PRIMARY SMTP address of a mailbox. The old primary stays as a secondary (or is dropped with --remove-old); every other address is kept. The address is added if the mailbox lacks it, and must be on an accepted domain. Cloud-only mailboxes; synced ones are refused (change them on-prem). Re-reads the mailbox and fails if the change is not there. If the old address is the account's sign-in name (WindowsLiveId), change the UPN first with `its entra users update <id> --set userPrincipalName=<onmicrosoft address>`, wait about 20 seconds, then remove the old alias with remove-alias. --remove-old does nothing when the address is already primary.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--remove-old` | `` | Drop the old primary instead of keeping it as a secondary | — |

**Examples:**

```bash
its exo mailboxes set-primary jo@example.com jo@example.onmicrosoft.com --confirm

its exo mailboxes set-primary jo@example.com jo@example.onmicrosoft.com --remove-old --confirm
```

#### `its exo mailboxes set-forwarding <mailbox> <target>`

Configure mailbox forwarding. Set a mailbox forward. --confirm required.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--keep-copy` | `` | Also deliver to the original mailbox | true |
| `--confirm` | `` | Required to set forwarding (mail-exfiltration risk) | — |

**Examples:**

```bash
its exo mailboxes set-forwarding jo@example.com manager@example.com --confirm

its exo mailboxes set-forwarding jane.smith@example.com external@vendor.com --confirm --keep-copy
```

#### `its exo mailboxes clear-forwarding <mailbox>`

Remove the mailbox's own forward: clears ForwardingAddress and ForwardingSmtpAddress and sets DeliverToMailboxAndForward false. Shows the current forward without --confirm; reads it back after. (The outbound spam policy exception is `exo forwarding remove-mailbox`.).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to clear forwarding | — |

**Examples:**

```bash
its exo mailboxes clear-forwarding jo@example.com

its exo mailboxes clear-forwarding jo@example.com --confirm
```

#### `its exo mailboxes set-type <mailbox> <type>`

Convert a mailbox between user and shared (Set-Mailbox -Type). Common at offboarding — flip a leaver's mailbox to Shared.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to change the mailbox type | — |

**Examples:**

```bash
its exo mailboxes set-type jo@example.com SharedMailbox --confirm
```

#### `its exo mailboxes set-visibility <mailbox>`

Hide or show a mailbox in the global address list (GAL). Pass exactly one of --hide / --show.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--hide` | `` | Hide from the GAL | — |
| `--show` | `` | Show in the GAL | — |

**Examples:**

```bash
its exo mailboxes set-visibility helpdesk --hide --confirm

its exo mailboxes set-visibility helpdesk --show --confirm
```

#### `its exo mailboxes delete <mailbox>`

Delete a mailbox. For a UserMailbox this ALSO deletes the Entra user account (Remove-Mailbox removes both), soft-deleted for 30 days. This is not how THF offboards a leaver — that converts to shared and hides from the GAL. The intended use is an orphaned shared, room, or equipment mailbox. Requires --confirm, and a UserMailbox additionally requires --delete-account.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to perform this destructive deletion | — |
| `--delete-account` | `` | Additionally required for a UserMailbox — acknowledges that the Entra user account goes too | — |

**Examples:**

```bash
its exo mailboxes delete old-project@example.com --confirm
```

#### `its exo mailboxes archive <mailbox-or-enable> [mailbox]`

Read archive status, quota, size and retention policy. Use archive enable <mailbox> to enable it; --auto-expanding also enables auto-expansion (cannot be turned off). Writes preview without --confirm and read back afterwards.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--auto-expanding` | `` | Also enable auto-expansion; cannot be turned off | — |
| `--confirm` | `` | Apply the archive change | — |

**Examples:**

```bash
its exo mailboxes archive jo@example.com

its exo mailboxes archive enable jo@example.com --confirm
```

#### `its exo mailboxes retention-policy <mailbox>`

Show the mailbox's assigned MRM retention policy (also shown by mailboxes archive).

```bash
its exo mailboxes retention-policy <mailbox>
```

#### `its exo mailboxes set-retention-policy <mailbox> <policy>`

Assign an existing MRM retention policy. Previews without --confirm; reads back after the write.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Apply the policy | — |

**Examples:**

```bash
its exo mailboxes set-retention-policy jo@example.com "Default MRM Policy" --confirm
```

---

### inbox-rules

| Command | Description |
|---------|-------------|
| `its exo inbox-rules set <mailbox> <rule>` | Change one inbox rule (Set-InboxRule, Enable-/Disable-InboxRule). Only the flags you give change. Refuses an ambiguous rule name. Microsoft documents that changing an inbox rule removes the mailbox's client-side Outlook rules (not listed or backed up here). --forward-to REPLACES the rule's current forward list. Forwarding outside the organisation is warned about in the preview and needs --allow-external. Preview without --confirm; reads the rule back after. |

#### `its exo inbox-rules set <mailbox> <rule>`

Change one inbox rule (Set-InboxRule, Enable-/Disable-InboxRule). Only the flags you give change. Refuses an ambiguous rule name. Microsoft documents that changing an inbox rule removes the mailbox's client-side Outlook rules (not listed or backed up here). --forward-to REPLACES the rule's current forward list. Forwarding outside the organisation is warned about in the preview and needs --allow-external. Preview without --confirm; reads the rule back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--enabled` | `` | Turn the rule on or off | — |
| `--name` | `` | Rename the rule | — |
| `--move-to` | `` | Move matching mail to this folder (a name in this mailbox, or a full id like user@x.com:\Archive) | — |
| `--forward-to` | `` | Forward matching mail to this address (replaces the current forward list) | — |
| `--stop-processing` | `` | Stop processing later rules when this one matches | — |
| `--allow-external` | `` | Allow --forward-to an address outside the organisation | — |
| `--accept-client-rule-loss` | `` | Required with --confirm: accept that Exchange deletes this mailbox's Outlook-only (client-side) rules | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo inbox-rules set accounts@example.com "Forward invoices" --enabled off --confirm

its exo inbox-rules set accounts@example.com "Invoices" --move-to Archive
```

---

### rules

> Source: `src/providers/exo/commands/rules.ts`

| Command | Description |
|---------|-------------|
| `its exo rules` | List mail flow (transport) rules. Surfaces the most common fields; pass --json for raw shape. |
| `its exo rules get <name>` | Get one transport rule's full condition/action shape (Get-TransportRule). Flags mail-exfiltration verbs (RedirectMessageTo, BlindCopyTo) if present. |
| `its exo rules audit` | Audit every transport rule for mail-exfiltration verbs (RedirectMessageTo, BlindCopyTo, AddToRecipients, CopyTo). A silent redirect/blind-copy to an external address is a classic data-exfiltration tripwire — review every flagged rule. |
| `its exo rules create <name>` | Create a transport rule (New-TransportRule). Needs at least one condition and one action. Created DISABLED and in Audit mode unless you pass --enable / --mode. Preview without --confirm shows the exact cmdlet; reads the rule back after. |
| `its exo rules set-exceptions <rule>` | Add or remove recipient domains in a transport rule's exceptions (ExceptIfRecipientDomainIs). Reads the current list, merges, sends the full list. Refuses to empty it unless --allow-empty. Preview without --confirm; reads the rule back after. |
| `its exo rules disable <name>` | Disable a transport rule (Disable-TransportRule) — remediate a flagged mail-exfiltration rule. Reversible with `rules enable`. Changes org mail flow — use --confirm. |
| `its exo rules enable <name>` | Enable a transport rule (Enable-TransportRule). Reversible with `rules disable`. Changes org mail flow — use --confirm. |

#### `its exo rules`

List mail flow (transport) rules. Surfaces the most common fields; pass --json for raw shape.

**Examples:**

```bash
its exo rules

# Re-runs every 10s — handy for dashboards or incident response.
its exo rules --watch
```

#### `its exo rules get <name>`

Get one transport rule's full condition/action shape (Get-TransportRule). Flags mail-exfiltration verbs (RedirectMessageTo, BlindCopyTo) if present.

**Examples:**

```bash
its exo rules get "External forward block"
```

#### `its exo rules audit`

Audit every transport rule for mail-exfiltration verbs (RedirectMessageTo, BlindCopyTo, AddToRecipients, CopyTo). A silent redirect/blind-copy to an external address is a classic data-exfiltration tripwire — review every flagged rule.

**Examples:**

```bash
its exo rules audit
```

#### `its exo rules create <name>`

Create a transport rule (New-TransportRule). Needs at least one condition and one action. Created DISABLED and in Audit mode unless you pass --enable / --mode. Preview without --confirm shows the exact cmdlet; reads the rule back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--from` | `` | Condition: sender address(es), comma-separated | — |
| `--from-domain` | `` | Condition: sender domain(s), comma-separated | — |
| `--sent-to` | `` | Condition: recipient address(es), comma-separated | — |
| `--subject-contains` | `` | Condition: subject contains any of these words, comma-separated | — |
| `--from-scope` | `` | Condition: sender is inside or outside the organisation | — |
| `--prepend-subject` | `` | Action: text put in front of the subject | — |
| `--redirect-to` | `` | Action: send the message to this address instead | — |
| `--reject` | `` | Action: reject the message with this reason text | — |
| `--set-scl` | `` | Action: spam confidence level (-1 to 9) | — |
| `--add-header` | `` | Action: add a header, as "Name:value" | — |
| `--priority` | `` | Rule order (0-9999, lower runs first) | — |
| `--mode` | `` | Enforce, Audit (default) or AuditAndNotify | — |
| `--enable` | `` | Turn the rule on (default: created disabled) | — |
| `--confirm` | `` | Required to create | — |

**Examples:**

```bash
its exo rules create "Tag external" --from-scope NotInOrganization --prepend-subject "[EXTERNAL] " --confirm

its exo rules create "Block spoof" --from-domain example.com --from-scope NotInOrganization --reject "Spoofed sender" --dry-run
```

#### `its exo rules set-exceptions <rule>`

Add or remove recipient domains in a transport rule's exceptions (ExceptIfRecipientDomainIs). Reads the current list, merges, sends the full list. Refuses to empty it unless --allow-empty. Preview without --confirm; reads the rule back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--add-domain` | `` | Domain(s) to add, comma-separated | — |
| `--remove-domain` | `` | Domain(s) to remove, comma-separated | — |
| `--allow-empty` | `` | Allow the result to be an empty list | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo transport-rules set-exceptions "Block external forward" --add-domain partner.com --confirm
```

#### `its exo rules disable <name>`

Disable a transport rule (Disable-TransportRule) — remediate a flagged mail-exfiltration rule. Reversible with `rules enable`. Changes org mail flow — use --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm disabling the rule | — |

**Examples:**

```bash
its exo rules disable "Evil redirect" --confirm
```

#### `its exo rules enable <name>`

Enable a transport rule (Enable-TransportRule). Reversible with `rules disable`. Changes org mail flow — use --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm enabling the rule | — |

**Examples:**

```bash
its exo rules enable "Block external forward" --confirm
```

---

### transport-rules

> Source: `src/providers/exo/commands/rules.ts`

| Command | Description |
|---------|-------------|
| `its exo transport-rules` | List mail flow (transport) rules. Surfaces the most common fields; pass --json for raw shape. |
| `its exo transport-rules get <name>` | Get one transport rule's full condition/action shape (Get-TransportRule). Flags mail-exfiltration verbs (RedirectMessageTo, BlindCopyTo) if present. |
| `its exo transport-rules create <name>` | Create a transport rule (New-TransportRule). Needs at least one condition and one action. Created DISABLED and in Audit mode unless you pass --enable / --mode. Preview without --confirm shows the exact cmdlet; reads the rule back after. |
| `its exo transport-rules set-exceptions <rule>` | Add or remove recipient domains in a transport rule's exceptions (ExceptIfRecipientDomainIs). Reads the current list, merges, sends the full list. Refuses to empty it unless --allow-empty. Preview without --confirm; reads the rule back after. |
| `its exo transport-rules disable <name>` | Disable a transport rule (Disable-TransportRule) — remediate a flagged mail-exfiltration rule. Reversible with `rules enable`. Changes org mail flow — use --confirm. |
| `its exo transport-rules enable <name>` | Enable a transport rule (Enable-TransportRule). Reversible with `rules disable`. Changes org mail flow — use --confirm. |

#### `its exo transport-rules`

List mail flow (transport) rules. Surfaces the most common fields; pass --json for raw shape.

**Examples:**

```bash
its exo transport-rules
```

#### `its exo transport-rules get <name>`

Get one transport rule's full condition/action shape (Get-TransportRule). Flags mail-exfiltration verbs (RedirectMessageTo, BlindCopyTo) if present.

**Examples:**

```bash
its exo transport-rules get "External forward block"
```

#### `its exo transport-rules create <name>`

Create a transport rule (New-TransportRule). Needs at least one condition and one action. Created DISABLED and in Audit mode unless you pass --enable / --mode. Preview without --confirm shows the exact cmdlet; reads the rule back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--from` | `` | Condition: sender address(es), comma-separated | — |
| `--from-domain` | `` | Condition: sender domain(s), comma-separated | — |
| `--sent-to` | `` | Condition: recipient address(es), comma-separated | — |
| `--subject-contains` | `` | Condition: subject contains any of these words, comma-separated | — |
| `--from-scope` | `` | Condition: sender is inside or outside the organisation | — |
| `--prepend-subject` | `` | Action: text put in front of the subject | — |
| `--redirect-to` | `` | Action: send the message to this address instead | — |
| `--reject` | `` | Action: reject the message with this reason text | — |
| `--set-scl` | `` | Action: spam confidence level (-1 to 9) | — |
| `--add-header` | `` | Action: add a header, as "Name:value" | — |
| `--priority` | `` | Rule order (0-9999, lower runs first) | — |
| `--mode` | `` | Enforce, Audit (default) or AuditAndNotify | — |
| `--enable` | `` | Turn the rule on (default: created disabled) | — |
| `--confirm` | `` | Required to create | — |

**Examples:**

```bash
its exo transport-rules create "Tag external" --from-scope NotInOrganization --prepend-subject "[EXTERNAL] " --confirm

its exo transport-rules create "Block spoof" --from-domain example.com --from-scope NotInOrganization --reject "Spoofed sender" --dry-run
```

#### `its exo transport-rules set-exceptions <rule>`

Add or remove recipient domains in a transport rule's exceptions (ExceptIfRecipientDomainIs). Reads the current list, merges, sends the full list. Refuses to empty it unless --allow-empty. Preview without --confirm; reads the rule back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--add-domain` | `` | Domain(s) to add, comma-separated | — |
| `--remove-domain` | `` | Domain(s) to remove, comma-separated | — |
| `--allow-empty` | `` | Allow the result to be an empty list | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo transport-rules set-exceptions "Block external forward" --add-domain partner.com --confirm
```

#### `its exo transport-rules disable <name>`

Disable a transport rule (Disable-TransportRule) — remediate a flagged mail-exfiltration rule. Reversible with `rules enable`. Changes org mail flow — use --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm disabling the rule | — |

**Examples:**

```bash
its exo transport-rules disable "Evil redirect" --confirm
```

#### `its exo transport-rules enable <name>`

Enable a transport rule (Enable-TransportRule). Reversible with `rules disable`. Changes org mail flow — use --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm enabling the rule | — |

**Examples:**

```bash
its exo transport-rules enable "Block external forward" --confirm
```

---

### domains

> Source: `src/providers/exo/commands/domains.ts`

| Command | Description |
|---------|-------------|
| `its exo domains` | List accepted email domains. Surfaces the most common fields; pass --json for raw shape. |

#### `its exo domains`

List accepted email domains. Surfaces the most common fields; pass --json for raw shape.

**Examples:**

```bash
its exo domains

# Re-runs every 10s — handy for dashboards or incident response.
its exo domains --watch
```

---

### dkim

> Source: `src/providers/exo/commands/dkim.ts`

| Command | Description |
|---------|-------------|
| `its exo dkim` | List DKIM signing config for every domain. Pass --json for raw shape. |
| `its exo dkim get <domain>` | Get DKIM signing config for a domain (Enabled, Status, selector key sizes, RotateOnDate). |
| `its exo dkim rotate <domain>` | Rotate the DKIM signing key for a domain (Rotate-DkimSigningConfig). Mutation — requires --confirm. |
| `its exo dkim enable <domain>` | Enable DKIM signing for a domain (Set-DkimSigningConfig). Mutation — requires --confirm. |
| `its exo dkim disable <domain>` | Disable DKIM signing for a domain (Set-DkimSigningConfig). Mutation — requires --confirm. |

#### `its exo dkim`

List DKIM signing config for every domain. Pass --json for raw shape.

```bash
its exo dkim
```

#### `its exo dkim get <domain>`

Get DKIM signing config for a domain (Enabled, Status, selector key sizes, RotateOnDate).

```bash
its exo dkim get <domain>
```

#### `its exo dkim rotate <domain>`

Rotate the DKIM signing key for a domain (Rotate-DkimSigningConfig). Mutation — requires --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to perform the key rotation | — |
| `--key-size` | `` | Key size in bits | 2048 |

**Examples:**

```bash
its exo dkim rotate example.com --confirm
```

#### `its exo dkim enable <domain>`

Enable DKIM signing for a domain (Set-DkimSigningConfig). Mutation — requires --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to change the signing state | — |

**Examples:**

```bash
its exo dkim enable example.com --confirm
```

#### `its exo dkim disable <domain>`

Disable DKIM signing for a domain (Set-DkimSigningConfig). Mutation — requires --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to change the signing state | — |

**Examples:**

```bash
its exo dkim disable example.com --confirm
```

---

### trace

> Source: `src/providers/exo/commands/trace.ts`

| Command | Description |
|---------|-------------|
| `its exo trace` | Search message trace (last N days). Surfaces the most common fields; pass --json for raw shape. |
| `its exo trace detail <trace-id> <recipient>` | Get hop-by-hop detail for a traced message (Get-MessageTraceDetailV2). Surfaces the FAIL reason from each hop's Data blob; --json keeps the raw Data XML. |
| `its exo trace historical` | Submit a historical message-trace search (Start-HistoricalSearch) for the 11–90 day window that `trace list` (10-day cap) can't reach. Async — returns a JobId; poll with `trace historical-status <jobId>`. |
| `its exo trace historical-status <job-id>` | Poll a historical search job (Get-HistoricalSearch). FileUrl is populated once Status is Done. |

#### `its exo trace`

Search message trace (last N days). Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--sender` | `-s` | Sender email address | — |
| `--recipient` | `-r` | Recipient email address | — |
| `--subject` | `` | Subject contains (case-insensitive) | — |
| `--days` | `-d` | Number of days to search back | 2 |

**Examples:**

```bash
its exo trace --sender jane.smith@example.com --days 1

its exo trace --recipient external@vendor.com --days 7

# Re-runs every 10s — handy for dashboards or incident response.
its exo trace --sender jane.smith@example.com --days 1 --watch
```

#### `its exo trace detail <trace-id> <recipient>`

Get hop-by-hop detail for a traced message (Get-MessageTraceDetailV2). Surfaces the FAIL reason from each hop's Data blob; --json keeps the raw Data XML.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--days` | `-d` | Days back to search (max 10 per query) | 10 |

**Examples:**

```bash
its exo trace detail <msg-id>
```

#### `its exo trace historical`

Submit a historical message-trace search (Start-HistoricalSearch) for the 11–90 day window that `trace list` (10-day cap) can't reach. Async — returns a JobId; poll with `trace historical-status <jobId>`.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--sender` | `-s` | Sender email address | — |
| `--recipient` | `-r` | Recipient email address | — |
| `--days` | `-d` | Days back to search (max 90) | 30 |
| `--notify` | `` | Email address to notify when the CSV is ready (required by EXO) | — |

**Examples:**

```bash
# Asynchronous — results are emailed to --notify when the search completes
its exo trace historical --sender jane.smith@example.com --days 30 --notify jane.smith@example.com --confirm
```

#### `its exo trace historical-status <job-id>`

Poll a historical search job (Get-HistoricalSearch). FileUrl is populated once Status is Done.

```bash
its exo trace historical-status <job-id>
```

---

### autoreply

> Source: `src/providers/exo/commands/autoreply.ts`

| Command | Description |
|---------|-------------|
| `its exo autoreply get <mailbox>` | Check out-of-office / auto-reply status for a mailbox. Pass the id (or any natural identifier) as the positional arg. |
| `its exo autoreply enable <mailbox>` | Enable out-of-office auto-reply. Switch to active state. Idempotent. |
| `its exo autoreply disable <mailbox>` | Disable out-of-office auto-reply. Switch to inactive state. Idempotent. |

#### `its exo autoreply get <mailbox>`

Check out-of-office / auto-reply status for a mailbox. Pass the id (or any natural identifier) as the positional arg.

**Examples:**

```bash
its exo autoreply get jane.smith@example.com
```

#### `its exo autoreply enable <mailbox>`

Enable out-of-office auto-reply. Switch to active state. Idempotent.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--internal` | `` | Internal message (HTML or plain text) | — |
| `--external` | `` | External message (HTML or plain text) | — |
| `--start` | `` | Start time for scheduled OOF (e.g. 2026-03-20T09:00) | — |
| `--end` | `` | End time for scheduled OOF (e.g. 2026-03-25T17:00) | — |

**Examples:**

```bash
its exo autoreply enable jane.smith@example.com --internal "On leave until Monday." --external "Away, please contact helpdesk@example.com." --start 2026-09-01 --end 2026-09-08 --confirm

its exo autoreply enable jane.smith@example.com --internal "Out of office until Monday" --external "On leave — contact support@example.com" --confirm

# Pipe-friendly output — use with jq / scripts.
its exo autoreply enable jane.smith@example.com --internal "Out of office until Monday" --external "On leave — contact support@example.com" --json --confirm
```

#### `its exo autoreply disable <mailbox>`

Disable out-of-office auto-reply. Switch to inactive state. Idempotent.

**Examples:**

```bash
its exo autoreply disable jane.smith@example.com --confirm

# Pipe-friendly output — use with jq / scripts.
its exo autoreply disable jane.smith@example.com --json --confirm
```

---

### recipients

> Source: `src/providers/exo/commands/recipients.ts`

| Command | Description |
|---------|-------------|
| `its exo recipients search <query>` | Search all recipient types (users, groups, contacts, shared mailboxes) |
| `its exo recipients send-as <identity>` | List Send-As permissions on a mailbox or group. Returns SendAs delegates for a mailbox. |
| `its exo recipients add-send-as <identity> <trustee>` | Grant Send-As permission. Idempotent — already-granted delegates are skipped. |
| `its exo recipients remove-send-as <identity> <trustee>` | Revoke Send-As permission. Reverse of add-send-as. |

#### `its exo recipients search <query>`

Search all recipient types (users, groups, contacts, shared mailboxes).

**Examples:**

```bash
its exo recipients search "jane"
```

#### `its exo recipients send-as <identity>`

List Send-As permissions on a mailbox or group. Returns SendAs delegates for a mailbox.

**Examples:**

```bash
its exo recipients send-as shared@example.com
```

#### `its exo recipients add-send-as <identity> <trustee>`

Grant Send-As permission. Idempotent — already-granted delegates are skipped.

**Examples:**

```bash
its exo recipients add-send-as helpdesk jane.smith@example.com --confirm

its exo recipients add-send-as shared@example.com jane.smith@example.com --confirm

# Pipe-friendly output — use with jq / scripts.
its exo recipients add-send-as shared@example.com jane.smith@example.com --json --confirm
```

#### `its exo recipients remove-send-as <identity> <trustee>`

Revoke Send-As permission. Reverse of add-send-as.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to revoke the Send-As permission | — |

**Examples:**

```bash
its exo recipients remove-send-as shared@example.com jo@example.com --confirm

its exo recipients remove-send-as shared@example.com jane.smith@example.com
```

---

### forwarding

> Source: `src/providers/exo/commands/forwarding.ts`

| Command | Description |
|---------|-------------|
| `its exo forwarding check [upn]` | Audit auto-forwarding posture — transport rules + outbound spam policies (+ optional mailbox) |
| `its exo forwarding allow-mailbox <mailbox> <policy>` | Add one mailbox to an existing outbound spam policy rule's direct sender scope. Reversible with `forwarding remove-mailbox`; --confirm required. |
| `its exo forwarding remove-mailbox <mailbox> <policy>` | Remove one mailbox from an outbound spam policy rule's direct sender scope. --confirm required. |

#### `its exo forwarding check [upn]`

Audit auto-forwarding posture — transport rules + outbound spam policies (+ optional mailbox).

**Examples:**

```bash
# Every mailbox with external forwarding configured
its exo forwarding check
```

#### `its exo forwarding allow-mailbox <mailbox> <policy>`

Add one mailbox to an existing outbound spam policy rule's direct sender scope. Reversible with `forwarding remove-mailbox`; --confirm required.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm allowing external auto-forwarding | — |

**Examples:**

```bash
its exo forwarding allow-mailbox accounts@example.com "Allow Accountancy Forwarding" --confirm
```

#### `its exo forwarding remove-mailbox <mailbox> <policy>`

Remove one mailbox from an outbound spam policy rule's direct sender scope. --confirm required.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm removing the forwarding exception | — |

**Examples:**

```bash
its exo forwarding remove-mailbox accounts@example.com "Allow Accountancy Forwarding" --confirm
```

---

### rooms

> Source: `src/providers/exo/commands/rooms.ts`

| Command | Description |
|---------|-------------|
| `its exo rooms` | List every room mailbox in the tenant with its capacity and address. |
| `its exo rooms processing <room>` | Booking policy for a room mailbox (Get-CalendarProcessing) — auto-accept, who may book, duration and booking-window limits. |
| `its exo rooms calendar-permissions <room>` | Calendar-folder permissions for a mailbox (Get-MailboxFolderPermission) — who can see or edit the room's calendar. The folder's localised name is resolved automatically. |
| `its exo rooms events <room>` | What is booked in a room over a window. Same calendar Graph sees, shown room-first — start, end, subject, organiser and whether the room accepted. |
| `its exo rooms set-calendar-permission <room> <user>` | Grant or change CALENDAR-only access to a mailbox. Use this rather than `mailboxes add-permission`, which grants FullAccess to the whole mailbox. Adds the entry or updates an existing one, then reads the result back. |
| `its exo rooms create <name>` | Create a room mailbox (New-Mailbox -Room). Preview without --confirm; reads the room back after. |
| `its exo rooms set-processing <room>` | Change a room's booking policy (Set-CalendarProcessing). Only the flags you give are changed. Preview without --confirm; reads the policy back after. --auto-accept and --allow-conflicts take on\|off (a bare flag means on); auto-accept off sets AutoUpdate. |
| `its exo rooms set-timezone <room> <timezone>` | Set a room's working-hours time zone (Set-MailboxCalendarConfiguration -WorkingHoursTimeZone). Takes a Windows time zone name, not an IANA one. Preview without --confirm; reads it back after. |
| `its exo rooms set-place <room>` | Change a room's place details (Set-Place) — capacity, building, floor, city. Only the flags you give are changed. Preview without --confirm; reads the place back after. |
| `its exo rooms diagnose <room>` | Why a room declined a booking. Reads the booking policy, working hours, calendar permissions and accepted domains in one go, then names the rules that would decline. Free/busy cannot answer this — a room declines on policy, not only on conflicts. |

#### `its exo rooms`

List every room mailbox in the tenant with its capacity and address.

**Examples:**

```bash
its exo rooms list
```

#### `its exo rooms processing <room>`

Booking policy for a room mailbox (Get-CalendarProcessing) — auto-accept, who may book, duration and booking-window limits.

**Examples:**

```bash
its exo rooms processing Chi-2-RD-Meeting-Room@example.com
```

#### `its exo rooms calendar-permissions <room>`

Calendar-folder permissions for a mailbox (Get-MailboxFolderPermission) — who can see or edit the room's calendar. The folder's localised name is resolved automatically.

**Examples:**

```bash
its exo rooms calendar-permissions Chi-2-RD-Meeting-Room@example.com
```

#### `its exo rooms events <room>`

What is booked in a room over a window. Same calendar Graph sees, shown room-first — start, end, subject, organiser and whether the room accepted.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--start` | `` | Window start (default: today) | — |
| `--end` | `` | Window end (default: 7 days after start) | — |

**Examples:**

```bash
its exo rooms events Chi-1-Upstairs-Meeting-Room@example.com

its exo rooms events Chi-1-Upstairs-Meeting-Room@example.com --start 2026-09-24 --end 2026-09-25
```

#### `its exo rooms set-calendar-permission <room> <user>`

Grant or change CALENDAR-only access to a mailbox. Use this rather than `mailboxes add-permission`, which grants FullAccess to the whole mailbox. Adds the entry or updates an existing one, then reads the result back.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--role` | `-r` | Calendar folder role | Reviewer |

**Examples:**

```bash
its exo rooms set-calendar-permission Chi-1-Upstairs-Meeting-Room@example.com jane.smith@example.com --role Editor --confirm

its exo rooms set-calendar-permission Chi-1-Upstairs-Meeting-Room@example.com jane.smith@example.com --role Reviewer --confirm
```

#### `its exo rooms create <name>`

Create a room mailbox (New-Mailbox -Room). Preview without --confirm; reads the room back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--email` | `` | Primary SMTP address for the room | — |
| `--capacity` | `` | Seats (1-10000) | — |
| `--confirm` | `` | Required to create | — |

**Examples:**

```bash
its exo rooms create "Chi-3-Board-Room" --email chi-3-board@example.com --capacity 8 --confirm
```

#### `its exo rooms set-processing <room>`

Change a room's booking policy (Set-CalendarProcessing). Only the flags you give are changed. Preview without --confirm; reads the policy back after. --auto-accept and --allow-conflicts take on|off (a bare flag means on); auto-accept off sets AutoUpdate.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--auto-accept` | `` | on: AutomateProcessing AutoAccept; off: AutoUpdate | — |
| `--allow-conflicts` | `` | Allow double-booking | — |
| `--booking-window` | `` | How many days ahead it can be booked (0-1080) | — |
| `--max-duration` | `` | Longest booking in minutes (1-525600) | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo rooms set-processing Chi-2-RD-Meeting-Room@example.com --auto-accept on --booking-window 90 --max-duration 240 --confirm

its exo rooms set-processing Chi-2-RD-Meeting-Room@example.com --allow-conflicts off --auto-accept off --confirm
```

#### `its exo rooms set-timezone <room> <timezone>`

Set a room's working-hours time zone (Set-MailboxCalendarConfiguration -WorkingHoursTimeZone). Takes a Windows time zone name, not an IANA one. Preview without --confirm; reads it back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo rooms set-timezone Chi-2-RD-Meeting-Room@example.com "GMT Standard Time" --confirm
```

#### `its exo rooms set-place <room>`

Change a room's place details (Set-Place) — capacity, building, floor, city. Only the flags you give are changed. Preview without --confirm; reads the place back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--capacity` | `` | Seats (0-10000) | — |
| `--building` | `` | Building name | — |
| `--floor` | `` | Floor number | — |
| `--city` | `` | City | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo rooms set-place Chi-2-RD-Meeting-Room@example.com --building "Main" --floor 2 --city Springfield --confirm
```

#### `its exo rooms diagnose <room>`

Why a room declined a booking. Reads the booking policy, working hours, calendar permissions and accepted domains in one go, then names the rules that would decline. Free/busy cannot answer this — a room declines on policy, not only on conflicts.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--organiser` | `` | Organiser's address — checks them against BookInPolicy and the accepted domains | — |
| `--start` | `` | Meeting start (e.g. 2026-09-24T14:00) | — |
| `--end` | `` | Meeting end — with --start, checks the duration limit | — |
| `--recurring` | `` | The request is a recurring series | — |

**Examples:**

```bash
its exo rooms diagnose Chi-2-RD-Meeting-Room@example.com

its exo rooms diagnose Chi-2-RD-Meeting-Room@example.com --organiser jane.smith@example.com --start 2026-09-24T14:00 --end 2026-09-24T17:30
```

---

### app-access

> Source: `src/providers/exo/commands/app-access.ts`

| Command | Description |
|---------|-------------|
| `its exo app-access` | Every rule limiting which mailboxes an app can reach — legacy ApplicationAccessPolicies and RBAC-for-Applications role assignments, side by side. |
| `its exo app-access test <appId> <mailbox>` | Can this app reach this mailbox? Asks Exchange through both mechanisms (Test-ApplicationAccessPolicy and Test-ServicePrincipalAuthorization) and says which one decided. |

#### `its exo app-access`

Every rule limiting which mailboxes an app can reach — legacy ApplicationAccessPolicies and RBAC-for-Applications role assignments, side by side.

**Examples:**

```bash
its exo app-access list
```

#### `its exo app-access test <appId> <mailbox>`

Can this app reach this mailbox? Asks Exchange through both mechanisms (Test-ApplicationAccessPolicy and Test-ServicePrincipalAuthorization) and says which one decided.

**Examples:**

```bash
its exo app-access test 00000000-0000-0000-0000-000000000000 tickets@example.com
```

---

### audit

> Source: `src/providers/exo/commands/audit.ts`

| Command | Description |
|---------|-------------|
| `its exo audit search` | Search the Microsoft 365 unified audit log — SharePoint and OneDrive file access and sharing, mailbox actions, admin changes. The only route to 'who shared or downloaded what'; Graph has no equivalent. Give at least one filter. Slow on the service side for wide windows. |

#### `its exo audit search`

Search the Microsoft 365 unified audit log — SharePoint and OneDrive file access and sharing, mailbox actions, admin changes. The only route to 'who shared or downloaded what'; Graph has no equivalent. Give at least one filter. Slow on the service side for wide windows.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--since` | `` | Window start — 7d, 24h, or a date (default 7d) | — |
| `--until` | `` | Window end (default now) | — |
| `--user` | `` | ONE user address. Several at once returns zero rows without an error, so it is refused | — |
| `--text` | `` | Free text in the event body. Misses events where the name is only in the user field — pair with --user | — |
| `--object` | `` | Object id or URL; a trailing * matches everything under it | — |
| `--operation` | `` | Operation name(s), comma-separated (e.g. FileDownloaded,SharingSet) | — |
| `--cap` | `` | Stop after this many records (default 5000, max 50000) | — |

**Examples:**

```bash
its exo audit search --user jane.smith@example.com --since 7d

its exo audit search --object "https://example.sharepoint.com/sites/HR/*" --operation SharingSet,AnonymousLinkCreated --since 30d

its exo audit search --text "Payroll 2026" --since 90d
```

---

### sharing-policies

> Source: `src/providers/exo/commands/sharing.ts`

| Command | Description |
|---------|-------------|
| `its exo sharing-policies` | List sharing policies with the external domains and levels each allows |
| `its exo sharing-policies get <name>` | One sharing policy: its domains and levels, plus every mailbox that uses it (slow — scans all mailboxes) |
| `its exo sharing-policies create <name>` | Create a sharing policy for one external domain. Assign it to a single mailbox with `sharing-policies assign` rather than widening the default policy. |
| `its exo sharing-policies add-domain <name>` | Add one external domain to an existing sharing policy, keeping the domains it already has. On the default policy this affects every mailbox. |
| `its exo sharing-policies assign <name>` | Put one mailbox on a sharing policy (Set-Mailbox -SharingPolicy). The user then shares their calendar from Outlook as normal. |

#### `its exo sharing-policies`

List sharing policies with the external domains and levels each allows.

```bash
its exo sharing-policies
```

#### `its exo sharing-policies get <name>`

One sharing policy: its domains and levels, plus every mailbox that uses it (slow — scans all mailboxes).

```bash
its exo sharing-policies get <name>
```

#### `its exo sharing-policies create <name>`

Create a sharing policy for one external domain. Assign it to a single mailbox with `sharing-policies assign` rather than widening the default policy.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--domain` | `` | External domain, e.g. contoso.com (* = all, Anonymous = publishing) | — |
| `--level` | `` | Comma-separated sharing levels | — |
| `--confirm` | `` | Required — this opens mailbox data to an outside domain | — |

**Examples:**

```bash
its exo sharing-policies create "Jo - contoso" --domain contoso.com --level CalendarSharingFreeBusyDetail --confirm
```

#### `its exo sharing-policies add-domain <name>`

Add one external domain to an existing sharing policy, keeping the domains it already has. On the default policy this affects every mailbox.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--domain` | `` | External domain, e.g. contoso.com (* = all, Anonymous = publishing) | — |
| `--level` | `` | Comma-separated sharing levels | — |
| `--confirm` | `` | Required — this opens mailbox data to an outside domain | — |

**Examples:**

```bash
its exo sharing-policies add-domain "Jo - contoso" --domain fabrikam.com --level CalendarSharingFreeBusySimple --confirm
```

#### `its exo sharing-policies assign <name>`

Put one mailbox on a sharing policy (Set-Mailbox -SharingPolicy). The user then shares their calendar from Outlook as normal.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--mailbox` | `` | Mailbox email, name or alias | — |
| `--confirm` | `` | Required — changes what this mailbox may share outside | — |

**Examples:**

```bash
its exo sharing-policies assign "Jo - contoso" --mailbox jo@example.com --confirm
```

---

### quarantine

> Source: `src/providers/exo/commands/protection.ts`

| Command | Description |
|---------|-------------|
| `its exo quarantine` | List quarantined messages (read-only). Default last 7 days, max 30. |
| `its exo quarantine get <identity>` | One quarantined message in full (read-only). |
| `its exo quarantine release <identity>` | Release a quarantined message to one recipient (--user) or all original recipients (--all). Shows the message without --confirm. Malware and high-confidence phish need --allow-dangerous as well. |

#### `its exo quarantine`

List quarantined messages (read-only). Default last 7 days, max 30.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--days` | `` | How many days back (1-30, default 7) | — |
| `--type` | `` | Quarantine reason: Bulk\|HighConfPhish\|Malware\|Phish\|Spam\|SPOMalware\|TransportRule | — |
| `--recipient` | `` | Only mail to this address | — |
| `--sender` | `` | Only mail from this address | — |

```bash
its exo quarantine
```

#### `its exo quarantine get <identity>`

One quarantined message in full (read-only).

```bash
its exo quarantine get <identity>
```

#### `its exo quarantine release <identity>`

Release a quarantined message to one recipient (--user) or all original recipients (--all). Shows the message without --confirm. Malware and high-confidence phish need --allow-dangerous as well.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--user` | `` | Recipient to release to | — |
| `--all` | `` | Release to every original recipient | — |
| `--allow-dangerous` | `` | Needed for Malware, HighConfPhish, SPOMalware | — |
| `--confirm` | `` | Required to release | — |

**Examples:**

```bash
its exo quarantine release <id> --user jo@example.com --confirm
```

---

### allowblock

> Source: `src/providers/exo/commands/protection.ts`

| Command | Description |
|---------|-------------|
| `its exo allowblock` | Tenant Allow/Block List entries of one type (read-only). |
| `its exo allowblock add <entry>` | Add a Tenant Allow/Block List entry. Expires in 30 days unless --days or --no-expiry. Preview without --confirm. |
| `its exo allowblock remove <id>` | Remove a Tenant Allow/Block List entry by id (from `allowblock list`). Preview without --confirm. |

#### `its exo allowblock`

Tenant Allow/Block List entries of one type (read-only).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--type` | `` | List type: Sender\|Url\|FileHash\|IP | — |

```bash
its exo allowblock
```

#### `its exo allowblock add <entry>`

Add a Tenant Allow/Block List entry. Expires in 30 days unless --days or --no-expiry. Preview without --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--type` | `` | List type: Sender\|Url\|FileHash\|IP | — |
| `--action` | `` | allow or block | — |
| `--days` | `` | Days until it expires (1-90, default 30) | — |
| `--no-expiry` | `` | Never expires (block entries only) | — |
| `--notes` | `` | Free-text note (500 chars) | — |
| `--confirm` | `` | Required to add | — |

**Examples:**

```bash
its exo allowblock add bad@evil.example --type Sender --action block --confirm
```

#### `its exo allowblock remove <id>`

Remove a Tenant Allow/Block List entry by id (from `allowblock list`). Preview without --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--type` | `` | List type: Sender\|Url\|FileHash\|IP | — |
| `--confirm` | `` | Required to remove | — |

**Examples:**

```bash
its exo allowblock remove <id> --type Sender --confirm
```

---

### outbound-spam

> Source: `src/providers/exo/commands/protection.ts`

| Command | Description |
|---------|-------------|
| `its exo outbound-spam` | Outbound spam policies with their sending limits, action and auto-forwarding mode (read-only). |
| `its exo outbound-spam get <policy>` | One outbound spam policy in full (read-only). |
| `its exo outbound-spam create <name>` | Create an outbound spam policy (New-HostedOutboundSpamFilterPolicy) and, with --from, the rule that applies it (New-HostedOutboundSpamFilterRule, same name). Without --from the policy applies to nobody. Refuses a name that already exists. Preview without --confirm; reads both back after. |
| `its exo outbound-spam update <policy>` | Change an outbound spam policy (Set-HostedOutboundSpamFilterPolicy). Only the flags you give are changed. Preview without --confirm; reads the policy back after. |

#### `its exo outbound-spam`

Outbound spam policies with their sending limits, action and auto-forwarding mode (read-only).

**Examples:**

```bash
its exo outbound-spam list
```

#### `its exo outbound-spam get <policy>`

One outbound spam policy in full (read-only).

**Examples:**

```bash
its exo outbound-spam get Default
```

#### `its exo outbound-spam create <name>`

Create an outbound spam policy (New-HostedOutboundSpamFilterPolicy) and, with --from, the rule that applies it (New-HostedOutboundSpamFilterRule, same name). Without --from the policy applies to nobody. Refuses a name that already exists. Preview without --confirm; reads both back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--auto-forwarding` | `` | External auto-forwarding: On\|Off\|Automatic | — |
| `--from` | `` | Sender mailbox address(es) the policy applies to, comma-separated | — |
| `--priority` | `` | Rule order (0-9999, lower runs first); needs --from | — |
| `--confirm` | `` | Required to create | — |

**Examples:**

```bash
its exo outbound-spam create "No forwarding" --auto-forwarding Off --from a@example.com,b@example.com --confirm
```

#### `its exo outbound-spam update <policy>`

Change an outbound spam policy (Set-HostedOutboundSpamFilterPolicy). Only the flags you give are changed. Preview without --confirm; reads the policy back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--recipient-limit-external` | `` | External recipients per hour (0-10000) | — |
| `--recipient-limit-internal` | `` | Internal recipients per hour (0-10000) | — |
| `--daily-limit` | `` | Recipients per day (0-10000) | — |
| `--action` | `` | When a limit is hit: BlockUserForToday\|BlockUser\|Alert | — |
| `--auto-forwarding` | `` | External auto-forwarding: On\|Off\|Automatic | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo outbound-spam update Default --recipient-limit-external 500 --action BlockUser --confirm
```

---

### remote-domains

> Source: `src/providers/exo/commands/protection.ts`

| Command | Description |
|---------|-------------|
| `its exo remote-domains` | Remote domain settings (auto-forward, auto-reply, OOF types). Read-only; use remote-domains set to change one. |
| `its exo remote-domains set <domain>` | Change a remote domain (Set-RemoteDomain). Only the flags you give are changed. Preview without --confirm; reads the domain back after. --auto-forward on lets users forward mail to that domain, so check the outbound spam policy too. |

#### `its exo remote-domains`

Remote domain settings (auto-forward, auto-reply, OOF types). Read-only; use remote-domains set to change one.

```bash
its exo remote-domains
```

#### `its exo remote-domains set <domain>`

Change a remote domain (Set-RemoteDomain). Only the flags you give are changed. Preview without --confirm; reads the domain back after. --auto-forward on lets users forward mail to that domain, so check the outbound spam policy too.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--auto-reply` | `` | Automatic replies: on\|off | — |
| `--auto-forward` | `` | Automatic forwarding: on\|off | — |
| `--delivery-reports` | `` | Delivery reports: on\|off | — |
| `--ooo` | `` | Out-of-office type: None\|External\|ExternalLegacy\|InternalLegacy | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo remote-domains set Default --auto-forward off --confirm
```

---

### antiphish

> Source: `src/providers/exo/commands/antiphish.ts`

| Command | Description |
|---------|-------------|
| `its exo antiphish` | Anti-phishing policies with their impersonation settings and exclusion counts (read-only). |
| `its exo antiphish get <policy>` | One anti-phishing policy in full, including the protected users and domains and both exclusion lists (read-only). |
| `its exo antiphish set-exclusions <policy>` | Add or remove senders and domains that impersonation protection ignores (Set-AntiPhishPolicy -ExcludedSenders / -ExcludedDomains). Those parameters replace the whole list, so this reads the current lists, merges your change and sends the full result. Values are comma-separated. Preview without --confirm; reads the policy back after. |

#### `its exo antiphish`

Anti-phishing policies with their impersonation settings and exclusion counts (read-only).

**Examples:**

```bash
its exo antiphish list
```

#### `its exo antiphish get <policy>`

One anti-phishing policy in full, including the protected users and domains and both exclusion lists (read-only).

**Examples:**

```bash
its exo antiphish get "Office365 AntiPhish Default"
```

#### `its exo antiphish set-exclusions <policy>`

Add or remove senders and domains that impersonation protection ignores (Set-AntiPhishPolicy -ExcludedSenders / -ExcludedDomains). Those parameters replace the whole list, so this reads the current lists, merges your change and sends the full result. Values are comma-separated. Preview without --confirm; reads the policy back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--add-sender` | `` | Sender address(es) to exclude | — |
| `--remove-sender` | `` | Sender address(es) to stop excluding | — |
| `--add-domain` | `` | Domain(s) to exclude | — |
| `--remove-domain` | `` | Domain(s) to stop excluding | — |
| `--confirm` | `` | Required to change | — |

**Examples:**

```bash
its exo antiphish set-exclusions "Office365 AntiPhish Default" --add-sender ceo@partner.com --add-domain partner.com --confirm
```

---

### submissions

> Source: `src/providers/exo/commands/antiphish.ts`

| Command | Description |
|---------|-------------|
| `its exo submissions` | Defender threat submissions (mail reported as phishing, spam, malware or not junk) with their verdicts (read-only). Graph beta; needs ThreatSubmission.ReadWrite. |
| `its exo submissions create` | Report one message to Microsoft Defender (POST /security/threatSubmission/emailThreats, Graph beta). The message is named by its Graph URL; Microsoft stores only metadata. Preview without --confirm; reads the submission back after. |

#### `its exo submissions`

Defender threat submissions (mail reported as phishing, spam, malware or not junk) with their verdicts (read-only). Graph beta; needs ThreatSubmission.ReadWrite.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--top` | `` | How many to fetch (1-500, default 50) | — |

**Examples:**

```bash
its exo submissions list --top 20
```

#### `its exo submissions create`

Report one message to Microsoft Defender (POST /security/threatSubmission/emailThreats, Graph beta). The message is named by its Graph URL; Microsoft stores only metadata. Preview without --confirm; reads the submission back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--message-uri` | `` | Graph URL of the message: https://graph.microsoft.com/v1.0/users/<user>/messages/<id> | — |
| `--recipient` | `` | Mailbox address that received the message | — |
| `--category` | `` | What it is: phishing\|spam\|notJunk\|malware | — |
| `--confirm` | `` | Required to submit | — |

**Examples:**

```bash
its exo submissions create --message-uri https://graph.microsoft.com/v1.0/users/a@example.com/messages/AAMk... --recipient a@example.com --category phishing --confirm
```

---
