# Teams (`teams`)

Microsoft Teams (Graph) for the logged-in user — list chats, read messages (with edits and reactions), send messages (plain text, Markdown or HTML; URLs become real links; @mentions, quote-replies, files, inline images, Adaptive Cards, importance), edit and delete your own messages, react, check your presence. Channels: list a team's channels, read channel messages and thread replies, post (Markdown or HTML) or reply in a thread, edit your own message. Delegated-only (runs as you via `its auth login`; sending needs ChatMessage.Send, editing/reacting/deleting need Chat.ReadWrite; reading channel messages needs ChannelMessage.Read.All, which must be consented).

[Index](./index.md) · [CLI Reference](./cli.md) · [README](../README.md)
Other providers: [rmm](./rmm.md) · [entra](./entra.md) · [dokploy](./dokploy.md) · [bw](./bw.md) · [sp](./sp.md) · [unifi](./unifi.md) · [wrike](./wrike.md) · [az](./az.md) · [exo](./exo.md) · [intune](./intune.md) · [protect](./protect.md) · [pbi](./pbi.md) · [pa](./pa.md) · [hr](./hr.md) · [attendance](./attendance.md) · [bc](./bc.md) · [ctxc](./ctxc.md) · [docs](./docs.md) · [outlook](./outlook.md) · [yodeck](./yodeck.md) · [purview](./purview.md)

## Contents

- [Setup](#setup)
- [chats](#chats)
- [presence](#presence)
- [meetings](#meetings)
- [teams](#teams)
- [channels](#channels)
- [files](#files)
- [policies](#policies)
- [app-access](#app-access)
- [calls](#calls)

## Setup

```bash
its teams setup           # Interactive wizard
its teams setup --check   # Check configuration status
its teams setup --reset   # Re-run setup (overwrite config)
```

### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `TENANT_ID` | Microsoft Entra tenant ID (shared) |
| `CLIENT_ID` | App registration client ID (shared) |

## Gotchas

- **`calls` is the one app-only command.** Graph call records have no delegated scope, so `its teams calls` uses the app-only identity (`CLIENT_ID`/`CLIENT_SECRET`, or `--auth az`) and needs the application permission `CallRecords.Read.All` with admin consent (declared in `manifest/entra-apps.jsonc`, not applied). The user filter is Graph's server-side `participants_v2/any(...)` combined with the time bound; that combination is not checked live. There is no local fallback, because the list never returns `participants_v2`. Lists stop at 10 pages and say so on stderr. VPN shows as connection type `tunnel`: Graph has no separate VPN flag.
- **Which identity runs the call.** `its sp graph` (raw Graph) uses the default profile, which is the admin account. That account has no Teams licence, so posting to a channel through it fails with `403 Forbidden: Failed to get license information for the user`. This is not an outage. Use `its teams ...` (it runs as your own account, the `me` profile), or pass `--profile me` to a raw `its sp graph` call. `its auth status` shows which profile each provider uses.
- **Permissions.** Reading channel messages and replies needs `ChannelMessage.Read.All`, and edit needs `ChannelMessage.ReadWrite`. On 13 Nov 2026 both were consented tenant-wide on the it-cli app registration (the `CLIENT_ID` app) with `its entra consent add-scope <app> 'ChannelMessage.Read.All ChannelMessage.ReadWrite' --auth az --confirm`. That is a dated note about one tenant, not something every tenant has. After a consent change run `its auth refresh` so the next call picks it up.
- **Deleting.** There is no `channels delete-message`. Graph only lets a signed-in user soft-delete their own channel messages. Trying to delete someone else's reply returns `403 AclCheckFailed`, even for the team owner. A team owner can delete other people's messages only in the Teams app itself, and only when the team setting 'owners can delete messages' is on.
- **General channel reaches everyone.** Posting to a team's General channel notifies the whole team. Always dry-run first, and read the thread back after posting.
- **GIF or image replies look empty.** A reply that is only a GIF or image shows an empty `text`. Use `its sp graph get <reply> --profile me` to see the body HTML.

### Source Files

| File | Purpose |
|------|---------|
| `src/providers/teams/client.ts` | API client methods |
| `src/providers/teams/types.ts` | TypeScript interfaces |
| `src/providers/teams/commands/` | Command definitions (split by resource) |
| `src/providers/teams/calls.ts` | calls |
| `src/providers/teams/chat-create.ts` | chat create |
| `src/providers/teams/definition.ts` | definition |
| `src/providers/teams/format.ts` | format |
| `src/providers/teams/pacing.ts` | pacing |
| `src/providers/teams/policies.ts` | policies |
| `src/providers/teams/transcripts.ts` | transcripts |

## Resources

### chats

> Source: `src/providers/teams/commands/chats.ts`

| Command | Description |
|---------|-------------|
| `its teams chats` | Your Teams chats (1:1, group, meeting), newest message first. Delegated — run `its auth login` first. |
| `its teams chats messages [chat_id]` | Read messages in one of your chats, newest first. Pass a chat ID from `its teams chats`, or --all-chats with --since to search every chat active in that window. |
| `its teams chats images <chat_id>` | Download pasted and attached images from a chat using delegated Graph auth. Pages to the time boundary, checks image signatures and never overwrites an existing file. |
| `its teams chats send <chat_id>` | Send a message to one of your chats, as you. Pass a chat ID from `its teams chats`. Several --message flags go out one by one with a human-like pause (no "typing…" indicator: Graph only offers that to bots). Delegated-only, and needs the ChatMessage.Send scope — after granting it, run `its auth login` again or the cached token still won't carry it. |
| `its teams chats delete-message <chat_id> <message_id>` | Delete one of YOUR messages in a chat (Teams shows 'This message has been deleted'). Without --confirm, shows the message it would delete. A file the message shared stays in your OneDrive — delete that separately to remove access. Needs delegated Chat.ReadWrite. |
| `its teams chats edit-message <chat_id> <message_id>` | Edit one of YOUR messages (Teams then shows it as edited). Shows before and after without --confirm, then reads it back to check. Takes the same --html / --markdown / --mention / --importance as send; a file, card or image already on the message is left alone. Needs delegated Chat.ReadWrite. |
| `its teams chats react <chat_id> <message_id>` | React to a message with an emoji, as you (default 👍). Also takes like, heart, laugh, surprised, sad, angry. Teams keeps ONE reaction per person per message, so a new one replaces yours. Needs Chat.ReadWrite. |
| `its teams chats unreact <chat_id> <message_id>` | Take your reaction off a message. Give the same emoji you reacted with (default 👍). |
| `its teams chats create` | Start a Teams chat as you. One person: a 1:1 (an existing one is returned, no duplicate). Several: a group, with --topic. People by UPN, email or object id. Previews without --confirm. Needs Chat.Create (or Chat.ReadWrite); a first --message also needs ChatMessage.Send. |

#### `its teams chats`

Your Teams chats (1:1, group, meeting), newest message first. Delegated — run `its auth login` first.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--limit` | `` | Max chats to show (0 for every chat) | 25 |
| `--with` | `` | Only chats that include this person (name or email, part match, case-insensitive) | — |

**Examples:**

```bash
its teams chats

its teams chats --limit 0

its teams chats --with mark

its teams chats messages self
```

#### `its teams chats messages [chat_id]`

Read messages in one of your chats, newest first. Pass a chat ID from `its teams chats`, or --all-chats with --since to search every chat active in that window.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--all-chats` | `` | Search every chat whose last message is inside --since (needs --since; up to 50 chats, newest first) | — |
| `--limit` | `` | Max matching messages (0 for all; default 20) | 20 |
| `--since` | `` | Oldest message time (ISO, local date or -7d/-24h) | — |
| `--until` | `` | Newest message time (ISO or local date/time) | — |
| `--from` | `` | Sender display-name substring | — |

**Examples:**

```bash
its teams chats messages 19:abc...@thread.v2

its teams chats messages --all-chats --since -2d --from mark
```

#### `its teams chats images <chat_id>`

Download pasted and attached images from a chat using delegated Graph auth. Pages to the time boundary, checks image signatures and never overwrites an existing file.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--since` | `` | Oldest message time (default -1d) | -1d |
| `--until` | `` | Newest message time | — |
| `--from` | `` | Sender display-name substring | — |
| `--output` | `` | Directory to write images (default current directory) | . |

**Examples:**

```bash
its teams chats images 19:abc...@thread.v2 --since -1d --output ./teams-images --confirm
```

#### `its teams chats send <chat_id>`

Send a message to one of your chats, as you. Pass a chat ID from `its teams chats`. Several --message flags go out one by one with a human-like pause (no "typing…" indicator: Graph only offers that to bots). Delegated-only, and needs the ChatMessage.Send scope — after granting it, run `its auth login` again or the cached token still won't carry it.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--message` | `` | Message text. Give it more than once to send several messages in order, paced like a person typing (see --delay). --mention, --reply-to, --card, --image and --subject apply to the first only | — |
| `--delay` | `` | Seconds to wait between several --message sends (default: a typing time worked out from the next message's length, 2-20 s) | — |
| `--no-delay` | `` | Send several --message messages back to back | — |
| `--message-file` | `` | Read the message from a UTF-8 file (use for long bodies — Windows command-line cap) | — |
| `--html` | `` | Treat the message as HTML, sent as-is. Without it, a multi-line message is converted for you: blank lines make paragraphs, '- ' lines make a bulleted list | — |
| `--mention` | `` | @mention chat members, comma-separated: email, full name or first name. Replaces '@Name' in the message, or goes at the start | — |
| `--reply-to` | `` | Reply with a quote of this message (its id from `chats messages`), like Teams' 'Reply with quote'. Your Notes chat (self) shows the quote as an empty box — Teams limitation | — |
| `--file` | `` | Attach a local file (up to 4 MB): uploaded to your OneDrive 'Microsoft Teams Chat Files' and shared read-only with the chat's members. Needs Files.ReadWrite | — |
| `--markdown` | `` | Treat the message as Markdown: # headings (h1-h3), **bold**, *italic*, ~~strike~~, `code`, ``` code blocks, [links](https://…), - and 1. lists (flat), > quotes, --- rules, \| tables \| | — |
| `--importance` | `` | Mark the message important — Teams shows a banner | — |
| `--subject` | `` | Subject line (Graph accepts it; Teams may not show it in chats) | — |
| `--card` | `` | Send an Adaptive Card from this JSON file. Buttons that open a URL work; Action.Submit does not (no bot to receive it). The message text, if any, goes above the card | — |
| `--image` | `` | Inline image(s) in the message body: a .png/.jpg/.gif path, comma-separated for several (4 MB each) | — |

**Examples:**

```bash
its teams chats send self --markdown --importance high --message-file update.md --confirm

its teams chats send 19:abc...@thread.v2 --card card.json --message 'Approval needed' --confirm

its teams chats send self --file evidence.pdf --message "for the file" --confirm

its teams chats send 19:abc...@thread.v2 --message "on my way" --confirm

its teams chats send 19:abc...@thread.v2 --message "morning" --message "got a sec?" --confirm

its teams chats send 19:abc...@thread.v2 --mention enrique --message-file update.txt --confirm

its teams chats send 19:abc...@thread.v2 --reply-to 1790767448630 --message "agreed" --confirm

its teams chats send 19:abc...@thread.v2 --html --message-file note.html --confirm
```

#### `its teams chats delete-message <chat_id> <message_id>`

Delete one of YOUR messages in a chat (Teams shows 'This message has been deleted'). Without --confirm, shows the message it would delete. A file the message shared stays in your OneDrive — delete that separately to remove access. Needs delegated Chat.ReadWrite.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Delete it | — |

**Examples:**

```bash
its teams chats delete-message self 1775589175306 --confirm
```

#### `its teams chats edit-message <chat_id> <message_id>`

Edit one of YOUR messages (Teams then shows it as edited). Shows before and after without --confirm, then reads it back to check. Takes the same --html / --markdown / --mention / --importance as send; a file, card or image already on the message is left alone. Needs delegated Chat.ReadWrite.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--message` | `` | New message text | — |
| `--message-file` | `` | Read the new text from a UTF-8 file | — |
| `--html` | `` | Treat the text as HTML, sent as-is | — |
| `--markdown` | `` | Treat the text as Markdown (same subset as send) | — |
| `--mention` | `` | @mention chat members, comma-separated (as on send) | — |
| `--importance` | `` | Change importance | — |
| `--confirm` | `` | Apply the edit | — |

**Examples:**

```bash
its teams chats edit-message self 1775589175306 --message "corrected text" --confirm

its teams chats edit-message 19:abc...@thread.v2 1775589175306 --markdown --message-file new.md --confirm
```

#### `its teams chats react <chat_id> <message_id>`

React to a message with an emoji, as you (default 👍). Also takes like, heart, laugh, surprised, sad, angry. Teams keeps ONE reaction per person per message, so a new one replaces yours. Needs Chat.ReadWrite.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--emoji` | `` | Emoji or name (default 👍) | — |

**Examples:**

```bash
its teams chats react self 1775589175306 --emoji 👍 --confirm
```

#### `its teams chats unreact <chat_id> <message_id>`

Take your reaction off a message. Give the same emoji you reacted with (default 👍).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--emoji` | `` | Emoji or name (default 👍) | — |

**Examples:**

```bash
its teams chats unreact self 1775589175306 --emoji 👍 --confirm
```

#### `its teams chats create`

Start a Teams chat as you. One person: a 1:1 (an existing one is returned, no duplicate). Several: a group, with --topic. People by UPN, email or object id. Previews without --confirm. Needs Chat.Create (or Chat.ReadWrite); a first --message also needs ChatMessage.Send.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--with` | `` | Who to chat with: UPN, email or object id, comma-separated | — |
| `--topic` | `` | Group chat name (ignored for a 1:1) | — |
| `--message` | `` | First message to send after the chat exists | — |
| `--message-file` | `` | Read the first message from a UTF-8 file | — |
| `--markdown` | `` | Treat the first message as Markdown (same subset as send) | — |
| `--confirm` | `` | Create it | — |

**Examples:**

```bash
its teams chats create --with sam@example.com

its teams chats create --with sam@example.com,jo@example.com --topic "Rollout" --message "Kick-off" --confirm
```

---

### presence

> Source: `src/providers/teams/commands/chats.ts`

| Command | Description |
|---------|-------------|
| `its teams presence get [user]` | Teams presence (availability + activity): yours, or another person's by UPN or object id (needs delegated Presence.Read.All). |

#### `its teams presence get [user]`

Teams presence (availability + activity): yours, or another person's by UPN or object id (needs delegated Presence.Read.All).

**Examples:**

```bash
its teams presence

its teams presence get jo@example.com
```

---

### meetings

> Source: `src/providers/teams/commands/meetings.ts`

| Command | Description |
|---------|-------------|
| `its teams meetings` | Your Teams online meetings from your calendar (default: the last 7 days). Needs Calendars.Read. Whether a transcript exists is not shown: it takes a call per meeting, use `meetings transcripts`. |
| `its teams meetings transcripts <meeting>` | List the transcripts of one online meeting (id, created). Needs the delegated scopes OnlineMeetings.Read and OnlineMeetingTranscript.Read.All, and you must be the organiser. |
| `its teams meetings transcript <meeting>` | Read a meeting transcript (the newest unless --id): as 'Speaker: line' text or raw WebVTT. Meeting content, so --to-file keeps it off the screen, and --max-chars caps what is printed. Needs OnlineMeetings.Read and OnlineMeetingTranscript.Read.All. |

#### `its teams meetings`

Your Teams online meetings from your calendar (default: the last 7 days). Needs Calendars.Read. Whether a transcript exists is not shown: it takes a call per meeting, use `meetings transcripts`.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--since` | `` | Start of the window, e.g. -7d, -12h or 2026-11-01 (default -7d) | -7d |
| `--until` | `` | End of the window (default: now) | — |

**Examples:**

```bash
its teams meetings

its teams meetings --since -30d
```

#### `its teams meetings transcripts <meeting>`

List the transcripts of one online meeting (id, created). Needs the delegated scopes OnlineMeetings.Read and OnlineMeetingTranscript.Read.All, and you must be the organiser.

**Examples:**

```bash
its teams meetings transcripts 'https://teams.microsoft.com/l/meetup-join/...'
```

#### `its teams meetings transcript <meeting>`

Read a meeting transcript (the newest unless --id): as 'Speaker: line' text or raw WebVTT. Meeting content, so --to-file keeps it off the screen, and --max-chars caps what is printed. Needs OnlineMeetings.Read and OnlineMeetingTranscript.Read.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--id` | `` | Transcript id from `meetings transcripts` (default: the newest) | — |
| `--format` | `` | text = 'Speaker: line'; vtt = raw WebVTT with timings | text |
| `--to-file` | `` | Write the transcript to this file (mode 0600) instead of printing it | — |

**Examples:**

```bash
its teams meetings transcript <eventId> --max-chars 20000

its teams meetings transcript <joinUrl> --format vtt --to-file meeting.vtt
```

---

### teams

> Source: `src/providers/teams/commands/teams.ts`

| Command | Description |
|---------|-------------|
| `its teams teams archive <team>` | Archive a team (by id or exact name): it goes read-only for members, nothing is deleted, and `unarchive` reverses it. --read-only-sharepoint asks Graph to make its SharePoint site read-only for members when archiving. The command waits (up to --timeout) and checks `isArchived`; Graph has no read for the site's read-only state, so that part is reported as unverified. On a team that is already archived the flag cannot be applied, and the command exits 1. Without --confirm it only previews. Needs delegated TeamSettings.ReadWrite.All. |
| `its teams teams unarchive <team>` | Unarchive a team (by id or exact name) so members can post again. Waits (up to --timeout) and reads `isArchived` back. Without --confirm it only previews. Needs delegated TeamSettings.ReadWrite.All. |
| `its teams teams` | Teams you are a member of. Needs delegated Team.ReadBasic.All. |
| `its teams teams create <name>` | Create a team (the standard template). Graph does this in the background, so this waits for it to finish (up to --timeout) and reads the team back. Without --confirm it only shows what it would create. You become the owner unless --owner says otherwise. Needs delegated Team.Create. |
| `its teams teams delete <teamId>` | Delete a team by its id (this deletes the Microsoft 365 group behind it: chats, files and the mailbox go with it). Without --confirm it only shows which team it would delete. Reads back to check it is gone. Entra keeps a deleted group for 30 days, so it can be restored in that time. Needs delegated Group.ReadWrite.All. |

#### `its teams teams archive <team>`

Archive a team (by id or exact name): it goes read-only for members, nothing is deleted, and `unarchive` reverses it. --read-only-sharepoint asks Graph to make its SharePoint site read-only for members when archiving. The command waits (up to --timeout) and checks `isArchived`; Graph has no read for the site's read-only state, so that part is reported as unverified. On a team that is already archived the flag cannot be applied, and the command exits 1. Without --confirm it only previews. Needs delegated TeamSettings.ReadWrite.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--read-only-sharepoint` | `` | Also make the team's SharePoint site read-only for members | — |
| `--timeout` | `` | Seconds to wait for it to land (default 60) | — |
| `--confirm` | `` | Archive it | — |

**Examples:**

```bash
its teams teams archive "Store Ops"

its teams teams archive "Store Ops" --read-only-sharepoint --confirm
```

#### `its teams teams unarchive <team>`

Unarchive a team (by id or exact name) so members can post again. Waits (up to --timeout) and reads `isArchived` back. Without --confirm it only previews. Needs delegated TeamSettings.ReadWrite.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--timeout` | `` | Seconds to wait for it to land (default 60) | — |
| `--confirm` | `` | Unarchive it | — |

**Examples:**

```bash
its teams teams unarchive "Store Ops"

its teams teams unarchive "Store Ops" --confirm
```

#### `its teams teams`

Teams you are a member of. Needs delegated Team.ReadBasic.All.

**Examples:**

```bash
its teams teams list
```

#### `its teams teams create <name>`

Create a team (the standard template). Graph does this in the background, so this waits for it to finish (up to --timeout) and reads the team back. Without --confirm it only shows what it would create. You become the owner unless --owner says otherwise. Needs delegated Team.Create.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--description` | `` | Team description | — |
| `--owner` | `` | Owner's UPN (default: you) | — |
| `--visibility` | `` | private (default) or public | — |
| `--timeout` | `` | Seconds to wait for creation (default 120) | — |
| `--confirm` | `` | Create it | — |

**Examples:**

```bash
its teams teams create "Store Ops" --description "Store ops" --visibility private --dry-run

its teams teams create "Store Ops" --owner tony@example.com --confirm
```

#### `its teams teams delete <teamId>`

Delete a team by its id (this deletes the Microsoft 365 group behind it: chats, files and the mailbox go with it). Without --confirm it only shows which team it would delete. Reads back to check it is gone. Entra keeps a deleted group for 30 days, so it can be restored in that time. Needs delegated Group.ReadWrite.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Delete it | — |

**Examples:**

```bash
its teams teams delete 8d8854a9-1cc2-40d9-b895-ba082fc5ad94 --dry-run

its teams teams delete 8d8854a9-1cc2-40d9-b895-ba082fc5ad94 --confirm
```

---

### channels

> Source: `src/providers/teams/commands/channels.ts`

| Command | Description |
|---------|-------------|
| `its teams channels <team>` | Channels in a team you belong to. Pass the team's id or name. |
| `its teams channels messages <team> <channel>` | Read the newest top-level messages in a channel (replies are separate: `channels replies`). Needs delegated ChannelMessage.Read.All, or Group.Read.All. |
| `its teams channels replies <team> <channel> <message_id>` | Read the replies to one channel message, oldest first. Same permissions as `channels messages`. |
| `its teams channels send <team> <channel>` | Post to a channel as you, or reply in a thread with --reply-to. Markdown or HTML. This goes to everyone in the channel: without --confirm (or with --dry-run) nothing is sent. Needs delegated ChannelMessage.Send (or Group.ReadWrite.All). Only a signed-in user can post; there is no app-only route. |
| `its teams channels edit-message <team> <channel> <message_id>` | Edit one of YOUR channel messages or replies (Teams then shows it as edited). Shows before and after without --confirm, then reads it back to check. For a reply, pass the reply's id and the thread's message id with --reply-to. Takes the same --html / --markdown / --mention / --importance as send. Needs delegated ChannelMessage.ReadWrite (or Group.ReadWrite.All). |

#### `its teams channels <team>`

Channels in a team you belong to. Pass the team's id or name.

**Examples:**

```bash
its teams channels list "IT Department"
```

#### `its teams channels messages <team> <channel>`

Read the newest top-level messages in a channel (replies are separate: `channels replies`). Needs delegated ChannelMessage.Read.All, or Group.Read.All.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--limit` | `` | Max messages (0 for all; default 20) | 20 |

**Examples:**

```bash
its teams channels messages "IT Department" General --limit 10
```

#### `its teams channels replies <team> <channel> <message_id>`

Read the replies to one channel message, oldest first. Same permissions as `channels messages`.

**Examples:**

```bash
its teams channels replies "IT Department" General 1616990032035
```

#### `its teams channels send <team> <channel>`

Post to a channel as you, or reply in a thread with --reply-to. Markdown or HTML. This goes to everyone in the channel: without --confirm (or with --dry-run) nothing is sent. Needs delegated ChannelMessage.Send (or Group.ReadWrite.All). Only a signed-in user can post; there is no app-only route.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--message` | `` | Message text | — |
| `--message-file` | `` | Read the message from a UTF-8 file (long bodies) | — |
| `--html` | `` | Treat the message as HTML, sent as-is | — |
| `--markdown` | `` | Treat the message as Markdown: # headings, **bold**, *italic*, `code`, [links](https://…), lists, > quotes, \| tables \| | — |
| `--subject` | `` | Subject: shown as the bold title of a new channel post | — |
| `--importance` | `` | Mark it important — Teams shows a banner | — |
| `--mention` | `` | @mention team members, comma-separated: email, full name or first name | — |
| `--reply-to` | `` | Reply in the thread of this top-level message id (from `channels messages`) | — |

**Examples:**

```bash
its teams channels send "Test Team" General --markdown --subject "Update" --message-file post.md --confirm

its teams channels send "Test Team" General --reply-to 1616990032035 --message "agreed" --confirm
```

#### `its teams channels edit-message <team> <channel> <message_id>`

Edit one of YOUR channel messages or replies (Teams then shows it as edited). Shows before and after without --confirm, then reads it back to check. For a reply, pass the reply's id and the thread's message id with --reply-to. Takes the same --html / --markdown / --mention / --importance as send. Needs delegated ChannelMessage.ReadWrite (or Group.ReadWrite.All).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--message` | `` | New message text | — |
| `--message-file` | `` | Read the new text from a UTF-8 file | — |
| `--html` | `` | Treat the text as HTML, sent as-is | — |
| `--markdown` | `` | Treat the text as Markdown (same subset as send) | — |
| `--mention` | `` | @mention team members, comma-separated (as on send) | — |
| `--importance` | `` | Change importance | — |
| `--reply-to` | `` | The id is a reply: this is the top-level message it sits under | — |
| `--confirm` | `` | Apply the edit | — |

**Examples:**

```bash
its teams channels edit-message "Test Team" General 1616990032035 --message "corrected" --confirm
```

---

### files

> Source: `src/providers/teams/commands/files.ts`

| Command | Description |
|---------|-------------|
| `its teams files <chat_id> <message_id>` | Files shared in one chat message, with size and name (resolved from the SharePoint/OneDrive link). Use the attachment id with `files download`. |
| `its teams files download <chat_id> <message_id> <attachment_id>` | Download one file shared in a chat message (SharePoint/OneDrive-hosted) to a local path. Never overwrites; file is written mode 600. Delegated, as you. |

#### `its teams files <chat_id> <message_id>`

Files shared in one chat message, with size and name (resolved from the SharePoint/OneDrive link). Use the attachment id with `files download`.

**Examples:**

```bash
its teams files <chatId> <messageId> --json
```

#### `its teams files download <chat_id> <message_id> <attachment_id>`

Download one file shared in a chat message (SharePoint/OneDrive-hosted) to a local path. Never overwrites; file is written mode 600. Delegated, as you.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--to` | `` | Destination file path, or an existing directory | — |
| `--max-mb` | `` | Refuse files larger than this (default 50) | 50 |

**Examples:**

```bash
its teams files download <chatId> <messageId> <attachmentId> --to ./report.xlsx
```

---

### policies

> Source: `src/providers/teams/commands/policies.ts`

| Command | Description |
|---------|-------------|
| `its teams policies meeting` | Teams meeting policies: AllowTranscription, AllowCloudRecording, NewMeetingRecordingExpirationDays, AutoRecording. With --user, the policy that user is on and how it was assigned (direct or by group). Needs the Teams admin certificate app. Read-only. |

#### `its teams policies meeting`

Teams meeting policies: AllowTranscription, AllowCloudRecording, NewMeetingRecordingExpirationDays, AutoRecording. With --user, the policy that user is on and how it was assigned (direct or by group). Needs the Teams admin certificate app. Read-only.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--user` | `` | User principal name: show their effective policy and assignments | — |

**Examples:**

```bash
# Every meeting policy
its teams policies meeting --ai

# Which policy a user is on, and why
its teams policies meeting --user jo@example.com --ai
```

---

### app-access

> Source: `src/providers/teams/commands/policies.ts`

| Command | Description |
|---------|-------------|
| `its teams app-access` | Teams application access policies and the app ids each one allows. App-only Graph calls to /users/{id}/onlineMeetings and transcripts need this policy as well as the app roles. Needs the Teams admin certificate app. Read-only. |
| `its teams app-access create <name>` | Create an application access policy for one or more app ids. It does nothing until you grant it. Refuses if the name exists. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then. |
| `its teams app-access add-app <name>` | Add one app id to an existing policy, keeping the ones it has. Anyone already granted the policy gets the new app too. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then. |
| `its teams app-access grant <name>` | Grant a policy to users, or tenant-wide with --global. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then. |
| `its teams app-access revoke` | Remove a user's (or the global) application access policy assignment. Grant with a null policy; the policy itself stays. |
| `its teams app-access test <upn>` | Is this app covered for this user? Reads the user's application access policy and the policies' app ids. A user policy overrides the global one. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then. Read-only. |

#### `its teams app-access`

Teams application access policies and the app ids each one allows. App-only Graph calls to /users/{id}/onlineMeetings and transcripts need this policy as well as the app roles. Needs the Teams admin certificate app. Read-only.

**Examples:**

```bash
its teams app-access list --ai
```

#### `its teams app-access create <name>`

Create an application access policy for one or more app ids. It does nothing until you grant it. Refuses if the name exists. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--app-ids` | `` | Comma list of app (client) id GUIDs | — |
| `--description` | `` | Free text | — |
| `--confirm` | `` | Required to make the change; without it you get a preview | — |

**Examples:**

```bash
its teams app-access create meetings-reader --app-ids 00000000-0000-0000-0000-000000000000 --description "Transcript reader" --confirm
```

#### `its teams app-access add-app <name>`

Add one app id to an existing policy, keeping the ones it has. Anyone already granted the policy gets the new app too. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--app-id` | `` | App (client) id GUID | — |
| `--confirm` | `` | Required to make the change; without it you get a preview | — |

**Examples:**

```bash
its teams app-access add-app meetings-reader --app-id 00000000-0000-0000-0000-000000000000 --confirm
```

#### `its teams app-access grant <name>`

Grant a policy to users, or tenant-wide with --global. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--user` | `` | Comma list of UPNs | — |
| `--global` | `` | Tenant-wide: every user without their own policy | — |
| `--confirm` | `` | Required to make the change; without it you get a preview | — |

**Examples:**

```bash
its teams app-access grant meetings-reader --user jo@example.com --confirm
```

#### `its teams app-access revoke`

Remove a user's (or the global) application access policy assignment. Grant with a null policy; the policy itself stays.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--user` | `` | Comma list of UPNs | — |
| `--global` | `` | Clear the tenant-wide assignment | — |
| `--confirm` | `` | Required to make the change; without it you get a preview | — |

**Examples:**

```bash
its teams app-access revoke --user jo@example.com --confirm
```

#### `its teams app-access test <upn>`

Is this app covered for this user? Reads the user's application access policy and the policies' app ids. A user policy overrides the global one. Microsoft says a new or changed policy can take up to 30 minutes to apply, so a Graph call may 403 until then. Read-only.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--app-id` | `` | App (client) id GUID | — |

**Examples:**

```bash
its teams app-access test jo@example.com --app-id 00000000-0000-0000-0000-000000000000 --ai
```

---

### calls

> Source: `src/providers/teams/commands/calls.ts`

| Command | Description |
|---------|-------------|
| `its teams calls <user>` | A person's recent Teams calls (default: the last 7 days), from Graph call records. Uses Graph's server-side participant filter, bounded by --since (up to 600 records, then it warns). App-only: needs the application permission CallRecords.Read.All (admin consent). Looking a person up by UPN or email also uses your sign-in; an object id does not. |
| `its teams calls get <callId>` | One call: each side's client, network (wifi or wired, VPN) and devices, plus packet loss, jitter, round trip and audio degradation per stream. App-only: needs the application permission CallRecords.Read.All (admin consent). Looking a person up by UPN or email also uses your sign-in; an object id does not. |
| `its teams calls quality <callId>` | One call's streams, with the poor ones flagged using Microsoft's CQD audio thresholds (average round trip > 500 ms, packet loss > 10%, jitter > 30 ms). Video and screen-share are shown but not judged. App-only: needs the application permission CallRecords.Read.All (admin consent). Looking a person up by UPN or email also uses your sign-in; an object id does not. |

#### `its teams calls <user>`

A person's recent Teams calls (default: the last 7 days), from Graph call records. Uses Graph's server-side participant filter, bounded by --since (up to 600 records, then it warns). App-only: needs the application permission CallRecords.Read.All (admin consent). Looking a person up by UPN or email also uses your sign-in; an object id does not.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--since` | `` | Start of the window, e.g. -7d, -12h or 2026-11-01 (default -7d) | -7d |

**Examples:**

```bash
its teams calls jo@example.com

its teams calls jo@example.com --since -24h
```

#### `its teams calls get <callId>`

One call: each side's client, network (wifi or wired, VPN) and devices, plus packet loss, jitter, round trip and audio degradation per stream. App-only: needs the application permission CallRecords.Read.All (admin consent). Looking a person up by UPN or email also uses your sign-in; an object id does not.

**Examples:**

```bash
its teams calls get 11111111-2222-3333-4444-555555555555
```

#### `its teams calls quality <callId>`

One call's streams, with the poor ones flagged using Microsoft's CQD audio thresholds (average round trip > 500 ms, packet loss > 10%, jitter > 30 ms). Video and screen-share are shown but not judged. App-only: needs the application permission CallRecords.Read.All (admin consent). Looking a person up by UPN or email also uses your sign-in; an object id does not.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--poor` | `` | Show only the streams flagged poor | — |

**Examples:**

```bash
its teams calls quality 11111111-2222-3333-4444-555555555555
```

---
