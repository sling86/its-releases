# UniFi Network (`unifi`)

UniFi Network controller — devices, clients, WLANs, networks, firewall, events, alarms, vouchers.

[Index](./index.md) · [CLI Reference](./cli.md) · [README](../README.md)
Other providers: [rmm](./rmm.md) · [entra](./entra.md) · [dokploy](./dokploy.md) · [bw](./bw.md) · [sp](./sp.md) · [wrike](./wrike.md) · [az](./az.md) · [exo](./exo.md) · [intune](./intune.md) · [protect](./protect.md) · [pbi](./pbi.md) · [pa](./pa.md) · [hr](./hr.md) · [attendance](./attendance.md) · [bc](./bc.md) · [ctxc](./ctxc.md) · [docs](./docs.md) · [outlook](./outlook.md) · [teams](./teams.md) · [yodeck](./yodeck.md) · [purview](./purview.md)

## Contents

- [Setup](#setup)
- [sites](#sites)
- [aps](#aps)
- [devices](#devices)
- [clients](#clients)
- [guests](#guests)
- [networks](#networks)
- [wlans](#wlans)
- [firewall](#firewall)
- [routes](#routes)
- [portforwards](#portforwards)
- [port-forwards](#port-forwards)
- [ports](#ports)
- [events](#events)
- [alarms](#alarms)
- [rogue](#rogue)
- [vouchers](#vouchers)
- [dashboard](#dashboard)
- [port-profiles](#port-profiles)
- [audit](#audit)
- [snmp](#snmp)

## Setup

```bash
its unifi setup           # Interactive wizard
its unifi setup --check   # Check configuration status
its unifi setup --reset   # Re-run setup (overwrite config)
```

### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `UNIFI_HOST` | UniFi controller URL (e.g. `https://unifi.example.com:8443`). Also accepts `UNIFI_URL`. |
| `UNIFI_USERNAME` | UniFi controller username |
| `UNIFI_PASSWORD` | UniFi controller password |
| `UNIFI_TOTP_SECRET` | Optional base32/otpauth TOTP seed for ui.com MFA. Prefer a local service account. |
| `UNIFI_SITE` | Default site code, ID or friendly name (defaults to `default`) |

Site-aware commands accept a site code, object ID or friendly name via `--site`. Fleet lists also accept `--all-sites`. Use `its unifi sites` to see the mapping.

### Source Files

| File | Purpose |
|------|---------|
| `src/providers/unifi/client.ts` | API client methods |
| `src/providers/unifi/types.ts` | TypeScript interfaces |
| `src/providers/unifi/commands/` | Command definitions (split by resource) |
| `src/providers/unifi/audit.ts` | audit |
| `src/providers/unifi/definition.ts` | definition |
| `src/providers/unifi/port-profile-set.ts` | port profile set |
| `src/providers/unifi/port-vlans.ts` | port vlans |
| `src/providers/unifi/radio-set.ts` | radio set |

## Resources

### sites

> Source: `src/providers/unifi/commands/sites.ts`

| Command | Description |
|---------|-------------|
| `its unifi sites` | List all UniFi sites. Surfaces the most common fields; pass --json for raw shape. |
| `its unifi sites health` | Site health — WAN/WLAN/LAN subsystem status. Live health check across the resource's dependencies. |
| `its unifi sites sysinfo` | Controller version, uptime, and IP addresses. Returns the controller version + uptime. |

#### `its unifi sites`

List all UniFi sites. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi sites

# Re-runs every 10s — handy for dashboards or incident response.
its unifi sites --watch
```

#### `its unifi sites health`

Site health — WAN/WLAN/LAN subsystem status. Live health check across the resource's dependencies.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
# WAN/LAN/WLAN status per site
its unifi sites health

# Re-runs every 10s — handy for dashboards or incident response.
its unifi sites health --watch
```

#### `its unifi sites sysinfo`

Controller version, uptime, and IP addresses. Returns the controller version + uptime.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi sites sysinfo
```

---

### aps

> Source: `src/providers/unifi/commands/devices.ts`

| Command | Description |
|---------|-------------|
| `its unifi aps` | AP radio stats across a site: channel, transmit power, utilisation, clients, retries and satisfaction. One row per radio; unavailable stats stay unknown. |
| `its unifi aps set-radio <ap>` | Change one radio on an access point: transmit power, channel and/or width. Reads the AP, changes only that band's radio_table entry and sends the full radio_table back. Preview (current -> new) without --confirm; reads back after. |

#### `its unifi aps`

AP radio stats across a site: channel, transmit power, utilisation, clients, retries and satisfaction. One row per radio; unavailable stats stay unknown.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Read every site | — |

```bash
its unifi aps
```

#### `its unifi aps set-radio <ap>`

Change one radio on an access point: transmit power, channel and/or width. Reads the AP, changes only that band's radio_table entry and sends the full radio_table back. Preview (current -> new) without --confirm; reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--band` | `` | Radio band | — |
| `--power` | `` | Transmit power: auto, low, medium, high or a number of dBm | — |
| `--channel` | `` | Channel number valid for the band, or auto | — |
| `--width` | `` | Channel width in MHz | — |
| `--confirm` | `` | Apply the change | — |
| `--site` | `` | Site code, ID or friendly name | — |

**Examples:**

```bash
its unifi aps set-radio "Office AP" --band 5g --power low --channel 36 --site hq --confirm
```

---

### devices

> Source: `src/providers/unifi/commands/devices.ts`

| Command | Description |
|---------|-------------|
| `its unifi devices` | List all UniFi devices with name, MAC, IP, type, state, uptime, clients |
| `its unifi devices get <mac>` | Get device detail by MAC address or exact device name. Ports include link speed, duplex and error counts; see `devices ports` for the full per-port table. |
| `its unifi devices ports <device>` | Per-port view of a switch: speed, duplex, PoE, STP state, port profile, native VLAN and tagged VLANs (all \| none \| list), error/drop counters and which online clients sit on each port. Flags copper ports up below 1000 Mbit or at half duplex. |
| `its unifi devices restart <mac>` | Restart a device by MAC address. Stop + start in one call. |
| `its unifi devices locate <mac>` | Toggle locate LED on a device. Flash the device's locate LED. |
| `its unifi devices upgrade <mac>` | Trigger firmware upgrade on a device. Trigger a firmware upgrade. |
| `its unifi devices provision <mac>` | Force re-provision a device. Force the device to re-pull its provisioning. |
| `its unifi devices power-cycle` | PoE power cycle a switch port. Cycle PoE on a port. --confirm required. |
| `its unifi devices set-port-profile <switch>` | Set one switch port's port profile. Reads the switch, changes only that port's profile and sends the full port_overrides array back with every other port untouched. Preview (current -> new) without --confirm; reads back after. |
| `its unifi devices leds` | Toggle all site LEDs on or off. Toggle the controller's status LEDs. |
| `its unifi devices poe` | PoE power summary for all switches. Returns the PoE budget + per-port consumption. |

#### `its unifi devices`

List all UniFi devices with name, MAC, IP, type, state, uptime, clients.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--type` | `` | Filter by type | — |
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site and include the site on each row | — |

**Examples:**

```bash
its unifi devices

its unifi devices --site "Office"

# Re-runs every 10s — handy for dashboards or incident response.
its unifi devices --watch
```

#### `its unifi devices get <mac>`

Get device detail by MAC address or exact device name. Ports include link speed, duplex and error counts; see `devices ports` for the full per-port table.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi devices get <mac>
```

#### `its unifi devices ports <device>`

Per-port view of a switch: speed, duplex, PoE, STP state, port profile, native VLAN and tagged VLANs (all | none | list), error/drop counters and which online clients sit on each port. Flags copper ports up below 1000 Mbit or at half duplex.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |
| `--degraded` | `` | Only ports below gigabit, at half duplex, with errors, or silent (up but nothing received) | — |

**Examples:**

```bash
# Every port with speed, duplex, errors and the online clients on it
its unifi devices ports "Office Switch" --site hq

its unifi devices ports 74:ac:b9:12:34:56 --degraded
```

#### `its unifi devices restart <mac>`

Restart a device by MAC address. Stop + start in one call.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm the restart | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi devices restart 78:45:58:aa:bb:cc --confirm

its unifi devices restart <mac> --confirm
```

#### `its unifi devices locate <mac>`

Toggle locate LED on a device. Flash the device's locate LED.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--enable` | `` | Enable locate LED (default true, pass --no-enable to disable) | true |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi devices locate 78:45:58:aa:bb:cc --enable --confirm

its unifi devices locate 78:45:58:aa:bb:cc --confirm

its unifi devices locate <mac> --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi devices locate <mac> --json --confirm
```

#### `its unifi devices upgrade <mac>`

Trigger firmware upgrade on a device. Trigger a firmware upgrade.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm the upgrade | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
# Device reboots into the new firmware — clients on it drop
its unifi devices upgrade 78:45:58:aa:bb:cc --confirm

its unifi devices upgrade <mac> --confirm
```

#### `its unifi devices provision <mac>`

Force re-provision a device. Force the device to re-pull its provisioning.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi devices provision 78:45:58:aa:bb:cc --confirm

its unifi devices provision <mac> --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi devices provision <mac> --json --confirm
```

#### `its unifi devices power-cycle`

PoE power cycle a switch port. Cycle PoE on a port. --confirm required.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--mac` | `` | Switch MAC address | — |
| `--port` | `` | Port index to power cycle | — |
| `--confirm` | `` | Confirm the power cycle | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
# Drops power to whatever is on that port — cameras and phones reboot
its unifi devices power-cycle --mac 78:45:58:aa:bb:cc --port 7 --confirm

its unifi devices power-cycle --mac <mac> --port 5
```

#### `its unifi devices set-port-profile <switch>`

Set one switch port's port profile. Reads the switch, changes only that port's profile and sends the full port_overrides array back with every other port untouched. Preview (current -> new) without --confirm; reads back after.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--port` | `` | Port number | — |
| `--profile` | `` | Port profile name or id (see port-profiles list) | — |
| `--confirm` | `` | Apply the change | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi devices set-port-profile "Office Switch" --port 7 --profile Cameras --site hq --confirm
```

#### `its unifi devices leds`

Toggle all site LEDs on or off. Toggle the controller's status LEDs.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--enable` | `` | Enable LEDs (true/false) | true |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi devices leds --enable --confirm

its unifi devices leds --confirm

its unifi devices leds off --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi devices leds off --json --confirm
```

#### `its unifi devices poe`

PoE power summary for all switches. Returns the PoE budget + per-port consumption.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
# Power budget + per-port draw
its unifi devices poe
```

---

### clients

> Source: `src/providers/unifi/commands/clients.ts`

| Command | Description |
|---------|-------------|
| `its unifi clients` | List online clients. Surfaces the most common fields; pass --json for raw shape. |
| `its unifi clients get <mac>` | Get client detail by MAC address. Pass the id (or any natural identifier) as the positional arg. |
| `its unifi clients search <query>` | Search all known clients by name, hostname, IP, or MAC. Substring match across the most relevant fields; case-insensitive. |
| `its unifi clients locate [query]` | Show the current site, switch/AP and switch port for matching clients. This is network-location evidence, not attendance; --include-offline returns clearly marked last-known locations. |
| `its unifi clients inventory` | List the controller's saved client inventory, including offline devices and last AP/switch by name. Merges rest/user with stat/alluser for hostnames. |
| `its unifi clients set-alias <mac> [alias]` | Set or clear a saved client's alias. Writes to the controller's known-client inventory. |
| `its unifi clients set-note <mac> [note]` | Set or clear a saved client's note. Writes to the controller's known-client inventory. |
| `its unifi clients set-fixed-ip <mac> [ip]` | Give a known client a fixed IP (a DHCP reservation), or --clear it. The network is the one whose subnet holds the IP; refuses an IP another client already has reserved. Reads it back. The client picks it up at its next DHCP renewal (reconnect it to hurry). |
| `its unifi clients block <mac>` | Block a client by MAC address. Blocks a client. Reversible via `unblock`. |
| `its unifi clients unblock <mac>` | Unblock a client by MAC address. Re-allows a previously blocked client. |
| `its unifi clients reconnect <mac>` | Force reconnect a client. Force a client to disassociate + re-auth. |
| `its unifi clients offline` | List recently disconnected clients. Returns recently-disconnected clients. |

#### `its unifi clients`

List online clients. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--filter` | `` | Filter by connection type | all |
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site and include the site on each row | — |

**Examples:**

```bash
its unifi clients

its unifi clients --filter wireless

its unifi clients --filter wired
```

#### `its unifi clients get <mac>`

Get client detail by MAC address. Pass the id (or any natural identifier) as the positional arg.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi clients get <mac>
```

#### `its unifi clients search <query>`

Search all known clients by name, hostname, IP, or MAC. Substring match across the most relevant fields; case-insensitive.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi clients search "jane"
```

#### `its unifi clients locate [query]`

Show the current site, switch/AP and switch port for matching clients. This is network-location evidence, not attendance; --include-offline returns clearly marked last-known locations.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |
| `--include-offline` | `` | Include saved clients at their last-known location | — |

**Examples:**

```bash
its unifi clients locate scanner --all-sites

its unifi clients locate --all-sites --filter type=wired

its unifi clients locate tony --all-sites --include-offline
```

#### `its unifi clients inventory`

List the controller's saved client inventory, including offline devices and last AP/switch by name. Merges rest/user with stat/alluser for hostnames.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

```bash
its unifi clients inventory
```

#### `its unifi clients set-alias <mac> [alias]`

Set or clear a saved client's alias. Writes to the controller's known-client inventory.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--clear` | `` | Clear the alias | — |
| `--confirm` | `` | Confirm the write | — |

**Examples:**

```bash
its unifi clients set-alias aa:bb:cc:dd:ee:ff "Warehouse scanner" --confirm

its unifi clients set-alias aa:bb:cc:dd:ee:ff --clear --confirm
```

#### `its unifi clients set-note <mac> [note]`

Set or clear a saved client's note. Writes to the controller's known-client inventory.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--clear` | `` | Clear the note | — |
| `--confirm` | `` | Confirm the write | — |

**Examples:**

```bash
its unifi clients set-note aa:bb:cc:dd:ee:ff "Owned by Goods In" --confirm

its unifi clients set-note aa:bb:cc:dd:ee:ff --clear --confirm
```

#### `its unifi clients set-fixed-ip <mac> [ip]`

Give a known client a fixed IP (a DHCP reservation), or --clear it. The network is the one whose subnet holds the IP; refuses an IP another client already has reserved. Reads it back. The client picks it up at its next DHCP renewal (reconnect it to hurry).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--clear` | `` | Remove the fixed IP | — |
| `--confirm` | `` | Confirm the write | — |

**Examples:**

```bash
its unifi clients set-fixed-ip aa:bb:cc:dd:ee:ff 10.1.20.50 --site Head Office --confirm

its unifi clients set-fixed-ip aa:bb:cc:dd:ee:ff --clear --confirm
```

#### `its unifi clients block <mac>`

Block a client by MAC address. Blocks a client. Reversible via `unblock`.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm the block | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
# Reversible with `clients unblock`
its unifi clients block a4:83:e7:11:22:33 --confirm

its unifi clients block <mac>
```

#### `its unifi clients unblock <mac>`

Unblock a client by MAC address. Re-allows a previously blocked client.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi clients unblock a4:83:e7:11:22:33 --confirm

its unifi clients unblock <mac> --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi clients unblock <mac> --json --confirm
```

#### `its unifi clients reconnect <mac>`

Force reconnect a client. Force a client to disassociate + re-auth.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
# Forces a re-associate — first thing to try for a stuck wireless client
its unifi clients reconnect a4:83:e7:11:22:33 --confirm

its unifi clients reconnect <mac> --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi clients reconnect <mac> --json --confirm
```

#### `its unifi clients offline`

List recently disconnected clients. Returns recently-disconnected clients.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--hours` | `` | Look-back period in hours (default 24) | 24 |
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
# Recently-disconnected clients
its unifi clients offline
```

---

### guests

> Source: `src/providers/unifi/commands/clients.ts`

| Command | Description |
|---------|-------------|
| `its unifi guests authorise <mac>` | Authorise a guest WiFi client. Permits a guest network device. |
| `its unifi guests unauthorise <mac>` | Revoke guest WiFi authorisation. Revokes a guest authorisation. |

#### `its unifi guests authorise <mac>`

Authorise a guest WiFi client. Permits a guest network device.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--minutes` | `` | Duration in minutes | — |
| `--up` | `` | Upload speed limit (Kbps) | — |
| `--down` | `` | Download speed limit (Kbps) | — |
| `--megabytes` | `` | Data transfer limit (MB) | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi guests authorise a4:83:e7:11:22:33 --minutes 1440 --confirm

its unifi guests authorise a4:83:e7:11:22:33 --minutes 480 --down 5000 --up 1000 --confirm

its unifi guests authorise <mac> --minutes 1440 --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi guests authorise <mac> --minutes 1440 --json --confirm
```

#### `its unifi guests unauthorise <mac>`

Revoke guest WiFi authorisation. Revokes a guest authorisation.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi guests unauthorise a4:83:e7:11:22:33 --confirm

its unifi guests unauthorise <mac> --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi guests unauthorise <mac> --json --confirm
```

---

### networks

> Source: `src/providers/unifi/commands/networks.ts`

| Command | Description |
|---------|-------------|
| `its unifi networks` | List networks and VLANs. Surfaces the most common fields; pass --json for raw shape. |

#### `its unifi networks`

List networks and VLANs. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site and include the site on each row | — |

**Examples:**

```bash
its unifi networks

# Re-runs every 10s — handy for dashboards or incident response.
its unifi networks --watch
```

---

### wlans

> Source: `src/providers/unifi/commands/networks.ts`

| Command | Description |
|---------|-------------|
| `its unifi wlans` | List WiFi SSIDs. Surfaces the most common fields; pass --json for raw shape. |
| `its unifi wlans get <wlan>` | Wi-Fi radio settings for one SSID: minimum data rate per band, 802.11r fast roaming, BSS transition, DTIM, U-APSD. Band steering is per AP, not per WLAN — see `devices get`. |
| `its unifi wlans set <wlan_id>` | Change Wi-Fi radio settings on an SSID. Applying WLAN changes re-provisions the access points and drops Wi-Fi clients briefly. Previews without --confirm. |
| `its unifi wlans toggle <wlan_id>` | Enable or disable a WiFi SSID. Pass exactly one of --enable or --disable. Idempotent; reads the SSID back to confirm. |
| `its unifi wlans password <wlan_id>` | Update WiFi password for an SSID. Rotate a PSK / passphrase. Disconnects every client on the SSID — use --confirm. |

#### `its unifi wlans`

List WiFi SSIDs. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site and include the site on each row | — |

**Examples:**

```bash
its unifi wlans

# Re-runs every 10s — handy for dashboards or incident response.
its unifi wlans --watch
```

#### `its unifi wlans get <wlan>`

Wi-Fi radio settings for one SSID: minimum data rate per band, 802.11r fast roaming, BSS transition, DTIM, U-APSD. Band steering is per AP, not per WLAN — see `devices get`.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi wlans get 6f2a9c14
```

#### `its unifi wlans set <wlan_id>`

Change Wi-Fi radio settings on an SSID. Applying WLAN changes re-provisions the access points and drops Wi-Fi clients briefly. Previews without --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--min-rate-2g` | `` | 2.4 GHz minimum data rate, kbps (1000\|2000\|5500\|6000\|9000\|11000\|12000\|18000\|24000\|36000\|48000\|54000) | — |
| `--min-rate-5g` | `` | 5 GHz minimum data rate, kbps (6000\|9000\|12000\|18000\|24000\|36000\|48000\|54000) | — |
| `--fast-roaming` | `` | 802.11r fast roaming | — |
| `--bss-transition` | `` | BSS transition (802.11v) | — |
| `--dtim-2g` | `` | 2.4 GHz DTIM period, 1-255 | — |
| `--dtim-5g` | `` | 5 GHz DTIM period, 1-255 | — |
| `--site` | `` | Site name override | — |
| `--confirm` | `` | Apply the change | — |

**Examples:**

```bash
# Re-provisions the APs and drops Wi-Fi clients briefly
its unifi wlans set 6f2a9c14 --min-rate-2g 6000 --confirm

its unifi wlans set 6f2a9c14 --fast-roaming on --dry-run
```

#### `its unifi wlans toggle <wlan_id>`

Enable or disable a WiFi SSID. Pass exactly one of --enable or --disable. Idempotent; reads the SSID back to confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--enable` | `` | Enable the SSID | — |
| `--disable` | `` | Disable the SSID | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi wlans toggle 6f2a9c14 --enable --confirm

its unifi wlans toggle 6f2a9c14 --disable --confirm

# Toggles whatever the current enabled state is.
its unifi wlans toggle <wlan-id> --confirm

# Explicit on; --disable forces off.
its unifi wlans toggle <wlan-id> --enable --confirm
```

#### `its unifi wlans password <wlan_id>`

Update WiFi password for an SSID. Rotate a PSK / passphrase. Disconnects every client on the SSID — use --confirm.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--passphrase` | `` | New WiFi passphrase (prefer --passphrase-file) | — |
| `--passphrase-file` | `` | Read the new WiFi passphrase from a file | — |
| `--site` | `` | Site name override | — |
| `--confirm` | `` | Confirm the PSK rotation | — |

**Examples:**

```bash
# Every client on that SSID is disconnected and must rejoin with the new passphrase
its unifi wlans password 6f2a9c14 --passphrase "new-passphrase-here" --confirm

its unifi wlans list

its unifi wlans password <wlan-id> --passphrase "new-password" --confirm
```

---

### firewall

> Source: `src/providers/unifi/commands/networks.ts`

| Command | Description |
|---------|-------------|
| `its unifi firewall` | List firewall rules. Surfaces the most common fields; pass --json for raw shape. |
| `its unifi firewall groups` | List firewall groups. List groups for a resource. |

#### `its unifi firewall`

List firewall rules. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site and include the site on each row | — |

**Examples:**

```bash
its unifi firewall

# Re-runs every 10s — handy for dashboards or incident response.
its unifi firewall --watch
```

#### `its unifi firewall groups`

List firewall groups. List groups for a resource.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site and include the site on each row | — |

**Examples:**

```bash
its unifi firewall groups
```

---

### routes

> Source: `src/providers/unifi/commands/networks.ts`

| Command | Description |
|---------|-------------|
| `its unifi routes` | List static routes. Surfaces the most common fields; pass --json for raw shape. |

#### `its unifi routes`

List static routes. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site and include the site on each row | — |

**Examples:**

```bash
its unifi routes

# Re-runs every 10s — handy for dashboards or incident response.
its unifi routes --watch
```

---

### portforwards

> Source: `src/providers/unifi/commands/portforwards.ts`

| Command | Description |
|---------|-------------|
| `its unifi portforwards` | List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape. |
| `its unifi portforwards toggle <id>` | Enable or disable a WAN port-forward rule — close an internet-exposed forward. Pass --enable or --disable. |

#### `its unifi portforwards`

List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi portforwards

# Same command under the hyphenated resource name.
its unifi port-forwards

# Scope to a specific site.
its unifi portforwards --site t7kq3dcp
```

#### `its unifi portforwards toggle <id>`

Enable or disable a WAN port-forward rule — close an internet-exposed forward. Pass --enable or --disable.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--enable` | `` | Enable the rule | — |
| `--disable` | `` | Disable the rule (close the forward) | — |
| `--site` | `` | Site name override | — |
| `--confirm` | `` | Confirm the change | — |

**Examples:**

```bash
its unifi portforwards toggle <id> --disable --confirm
```

---

### port-forwards

> Source: `src/providers/unifi/commands/portforwards.ts`

| Command | Description |
|---------|-------------|
| `its unifi port-forwards` | List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape. |
| `its unifi port-forwards toggle <id>` | Enable or disable a WAN port-forward rule — close an internet-exposed forward. Pass --enable or --disable. |

#### `its unifi port-forwards`

List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi portforwards

# Same command under the hyphenated resource name.
its unifi port-forwards

# Scope to a specific site.
its unifi portforwards --site t7kq3dcp
```

#### `its unifi port-forwards toggle <id>`

Enable or disable a WAN port-forward rule — close an internet-exposed forward. Pass --enable or --disable.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--enable` | `` | Enable the rule | — |
| `--disable` | `` | Disable the rule (close the forward) | — |
| `--site` | `` | Site name override | — |
| `--confirm` | `` | Confirm the change | — |

**Examples:**

```bash
its unifi portforwards toggle <id> --disable --confirm
```

---

### ports

> Source: `src/providers/unifi/commands/portforwards.ts`

| Command | Description |
|---------|-------------|
| `its unifi ports` | List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape. |

#### `its unifi ports`

List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi portforwards

# Same command under the hyphenated resource name.
its unifi port-forwards

# Scope to a specific site.
its unifi portforwards --site t7kq3dcp

its unifi ports

# Re-runs every 10s — handy for dashboards or incident response.
its unifi ports --watch
```

---

### events

> Source: `src/providers/unifi/commands/events.ts`

| Command | Description |
|---------|-------------|
| `its unifi events` | List recent events. Surfaces the most common fields; pass --json for raw shape. |

#### `its unifi events`

List recent events. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--hours` | `` | Look-back period in hours (default 24) | 24 |
| `--limit` | `` | Maximum number of events (default 50) | 50 |
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi events --hours 1

# Re-runs every 10s — handy for dashboards or incident response.
its unifi events --hours 1 --watch
```

---

### alarms

> Source: `src/providers/unifi/commands/events.ts`

| Command | Description |
|---------|-------------|
| `its unifi alarms` | List alarms with archived status. Surfaces the most common fields; pass --json for raw shape. |
| `its unifi alarms count` | Count active (non-archived) alarms. Returns per-site and total counts with --all-sites. |
| `its unifi alarms archive` | Archive all alarms. Archive (soft-delete) the record. Reversible. |

#### `its unifi alarms`

List alarms with archived status. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi alarms

# Re-runs every 10s — handy for dashboards or incident response.
its unifi alarms --watch
```

#### `its unifi alarms count`

Count active (non-archived) alarms. Returns per-site and total counts with --all-sites.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi alarms count
```

#### `its unifi alarms archive`

Archive all alarms. Archive (soft-delete) the record. Reversible.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm archiving all alarms | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi alarms archive --confirm
```

---

### rogue

> Source: `src/providers/unifi/commands/events.ts`

| Command | Description |
|---------|-------------|
| `its unifi rogue` | List detected rogue access points. Surfaces the most common fields; pass --json for raw shape. |

#### `its unifi rogue`

List detected rogue access points. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--hours` | `` | Look-back period in hours (default 24) | 24 |
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
# Detected rogue access points
its unifi rogue

# Re-runs every 10s — handy for dashboards or incident response.
its unifi rogue --watch
```

---

### vouchers

> Source: `src/providers/unifi/commands/vouchers.ts`

| Command | Description |
|---------|-------------|
| `its unifi vouchers` | List guest WiFi vouchers. Surfaces the most common fields; pass --json for raw shape. |
| `its unifi vouchers create` | Create guest WiFi vouchers. Idempotent on duplicate names — use update/edit to mutate an existing record. |
| `its unifi vouchers revoke <id>` | Revoke/delete a guest voucher. Reverse an assignment. --confirm where required. |

#### `its unifi vouchers`

List guest WiFi vouchers. Surfaces the most common fields; pass --json for raw shape.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

**Examples:**

```bash
its unifi vouchers

# Re-runs every 10s — handy for dashboards or incident response.
its unifi vouchers --watch
```

#### `its unifi vouchers create`

Create guest WiFi vouchers. Idempotent on duplicate names — use update/edit to mutate an existing record.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--minutes` | `` | Voucher duration in minutes | — |
| `--count` | `` | Number of vouchers to create (default 1) | 1 |
| `--quota` | `` | Number of uses per voucher (0 = unlimited, default 0) | 0 |
| `--note` | `` | Note to attach to the vouchers | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi vouchers create --count 10 --minutes 1440 --note "Reception" --confirm

its unifi vouchers create --minutes 1440 --count 5 --confirm

# Pipe-friendly output — use with jq / scripts.
its unifi vouchers create --minutes 1440 --count 5 --json --confirm
```

#### `its unifi vouchers revoke <id>`

Revoke/delete a guest voucher. Reverse an assignment. --confirm where required.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--confirm` | `` | Confirm the revocation | — |
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi vouchers revoke 6f2a9c14 --confirm

its unifi vouchers list

its unifi vouchers revoke <voucher-id> --confirm
```

---

### dashboard

> Source: `src/providers/unifi/commands/dashboard.ts`

| Command | Description |
|---------|-------------|
| `its unifi dashboard` | Comprehensive site overview — health, devices, clients, alarms |

#### `its unifi dashboard`

Comprehensive site overview — health, devices, clients, alarms.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |

**Examples:**

```bash
its unifi dashboard

# Re-runs every 10s — handy for dashboards or incident response.
its unifi dashboard --watch
```

---

### port-profiles

> Source: `src/providers/unifi/commands/port-profiles.ts`

| Command | Description |
|---------|-------------|
| `its unifi port-profiles` | List switch port profiles with what they forward, their native network and tagged VLANs (all \| none \| list). |

#### `its unifi port-profiles`

List switch port profiles with what they forward, their native network and tagged VLANs (all | none | list).

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site name override | — |
| `--all-sites` | `` | List across every site | — |

**Examples:**

```bash
its unifi port-profiles list --site hq
```

---

### audit

> Source: `src/providers/unifi/commands/audit.ts`

| Command | Description |
|---------|-------------|
| `its unifi audit` | Audit RF and firewall/VLAN posture — co-channel overlap, unisolated VLANs, insecure WiFi defaults |

#### `its unifi audit`

Audit RF and firewall/VLAN posture — co-channel overlap, unisolated VLANs, insecure WiFi defaults.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name | — |
| `--all-sites` | `` | Sweep every site | — |

```bash
its unifi audit
```

---

### snmp

> Source: `src/providers/unifi/commands/snmp.ts`

| Command | Description |
|---------|-------------|
| `its unifi snmp` | SNMP setting per site: on/off, versions (v1/v2c/v3) and whether a community is set. The community itself is never shown. Without --site, one row per site. |
| `its unifi snmp set` | Turn SNMP (v1/v2c) on for one site, optionally setting the community. Dry run unless --confirm; reads it back after the write. The community is never printed. |

#### `its unifi snmp`

SNMP setting per site: on/off, versions (v1/v2c/v3) and whether a community is set. The community itself is never shown. Without --site, one row per site.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name (default: all sites) | — |

**Examples:**

```bash
its unifi snmp

its unifi snmp --site "Head Office"
```

#### `its unifi snmp set`

Turn SNMP (v1/v2c) on for one site, optionally setting the community. Dry run unless --confirm; reads it back after the write. The community is never printed.

**Flags:**

| Flag | Alias | Description | Default |
|------|-------|-------------|---------|
| `--site` | `` | Site code, ID or friendly name (required) | — |
| `--enable` | `` | Turn SNMP on | — |
| `--community` | `` | Community string to set | — |
| `--v2c` | `` | Use v1/v2c (the only mode this sets; same as --enable) | — |
| `--confirm` | `` | Confirm the write | — |

**Examples:**

```bash
its unifi snmp set --site "Head Office" --enable --community <community>

its unifi snmp set --site "Head Office" --enable --community <community> --confirm
```

---
