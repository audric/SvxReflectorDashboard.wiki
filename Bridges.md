# Bridges

![Bridges](images/admin-bridges.png)

Bridges connect your local SVXReflector to external networks. Each bridge runs as a separate Docker container managed from the admin UI. Six bridge types are supported: Reflector, EchoLink, XLX (D-STAR), DMR, YSF (Yaesu System Fusion), and AllStar. Available types can be limited via the `BRIDGE_TYPES` environment variable (see [[Configuration]]).

## Bridge types

### Reflector bridge

Connects two SVXReflector instances by running two `ReflectorV2` logics linked together. Each bridge has configurable talkgroup mappings that define which local TG maps to which remote TG.

Generated files:
- `svxlink.conf` — main SVXLink configuration with both logic sections and link definitions
- `node_info.json` — node metadata (class, location, sysop) sent to the reflector

### EchoLink bridge

Connects a local SVXReflector to the EchoLink network. Runs a `SimplexLogic` hosting the EchoLink module, linked to a `ReflectorV2` logic that connects to the local reflector.

Generated files:
- `svxlink.conf` — main configuration with SimplexLogic, ReflectorLogic, null audio devices, and link
- `ModuleEchoLink.conf` — EchoLink module settings (callsign, password, proxy, access control, description)
- `node_info.json` — node metadata

### XLX bridge (D-STAR)

Connects a local SVXReflector talkgroup to an XLX/XLXD reflector module via the DCS protocol. Audio is transcoded in real time between OPUS (SVXReflector) and AMBE 2400x1200 (D-STAR) using a software vocoder (DroidStar MBEVocoder).

The XLX bridge runs as a standalone Go binary (`xlx-bridge-<id>`) — not an SVXLink process. It is configured via environment variables (no `svxlink.conf`).

**Audio path:**
```
SVXReflector (OPUS/UDP) <-> xlx_bridge (PCM 8kHz) <-> XLX (AMBE/DCS)
```

**Configuration fields:**

| Field | Purpose |
|---|---|
| Field | Purpose |
|---|---|
| `XLX HOST` | Hostname or IP of the XLX reflector |
| `XLX PORT` | DCS port (default 30051) |
| `MODULE` | XLX module to link (A-Z) |
| `MY CALL` | Source callsign for D-STAR voice frames (up to 8 chars) |
| `MY CALL suffix` | 4-char suffix shown after `/` on D-STAR (default `AMBE`). E.g. `F1ABC/AMBE` |
| `DCS CALLSIGN` | 7-char callsign + 1-char suffix letter for DCS connection. The suffix letter identifies this client on the XLX — each bridge must use a unique suffix (e.g. `SVX585` + `A`, `SVX585` + `E`) |
| `NODE_LOCATION` | Geographic location shown on the dashboard |
| `SYSOP` | Sysop callsign |
| `Local HOST/PORT/CALLSIGN/AUTH_KEY/TG` | SVXReflector connection settings. The callsign must be registered in the reflector's `[USERS]` section |

Generated files:
- `xlx_bridge.env` — environment variable snapshot (for backups)

**Multiple XLX bridges:** You can run multiple XLX bridges simultaneously (e.g. one per module). Each bridge must have:
- A unique DCS callsign suffix letter (the last character identifies the client on the XLX)
- A unique local callsign registered in the reflector's `[USERS]` section
- Different local TGs or XLX modules (to avoid routing the same audio in loops)

**Dashboard integration:** XLX bridges appear on the main dashboard with a globe icon and `nodeClass: xlx`. The dashboard shows the connected XLX host and module in the bridge card. A dedicated XLX filter button is available.

**Features:**
- Auto-reconnect with exponential backoff (2s to 60s) on either side dropping
- Sends DCS disconnect before connecting to clean up stale sessions
- DCS keepalive every 20 seconds
- Echo prevention (won't relay its own audio back)
- Last-frame detection for clean TX start/stop

### DMR bridge

Connects a local SVXReflector talkgroup to a DMR master server (BrandMeister, TGIF, etc.) via the MMDVM Homebrew protocol. Audio is transcoded between OPUS and AMBE+2 2450x1150 using a software vocoder (DroidStar MBEVocoder).

The DMR bridge runs as a standalone Go binary (`dmr-bridge-<id>`). Container image: `ghcr.io/audric/svxreflectordashboard-dmr-bridge`.

**Configuration fields:** DMR host, port, DMR ID, password, talkgroup, timeslot (1/2), color code, callsign, plus local SVXReflector connection settings.

### YSF bridge (Yaesu System Fusion)

Connects a local SVXReflector talkgroup to a YSF reflector via the YSFP/YSFD protocol (VD Mode 2). Audio is transcoded between OPUS and AMBE+2 2450x1150.

The YSF bridge runs as a standalone Go binary (`ysf-bridge-<id>`). Container image: `ghcr.io/audric/svxreflectordashboard-ysf-bridge`.

**Configuration fields:** YSF host, port, callsign, description, plus local SVXReflector connection settings.

### AllStar bridge

Connects a local SVXReflector talkgroup to an AllStarLink node via IAX2 protocol. No vocoder needed — AllStar uses G.711 ulaw (simple PCM compression).

The AllStar bridge runs as a standalone Go binary (`allstar-bridge-<id>`). Container image: `ghcr.io/audric/svxreflectordashboard-allstar-bridge`.

**Configuration fields:** AllStar node number, password, server hostname, port, plus local SVXReflector connection settings.

## Config auto-generation

Every time a bridge is saved (`after_save`), the app:

1. Creates the config directory at `bridge/<id>/`
2. Takes a snapshot backup of existing config files (see [Backups](#backups))
3. Generates config files depending on bridge type:
   - **Reflector**: `svxlink.conf` + `node_info.json`
   - **EchoLink**: `svxlink.conf` + `ModuleEchoLink.conf` + `node_info.json`
   - **XLX**: `xlx_bridge.env` (environment variable snapshot)
4. For reflector/EchoLink bridges with a custom CA bundle or local reflector CA, writes `ca-bundle.crt`

The local reflector's CA bundle is fetched automatically from the running `svxreflector` container via the Docker socket.

## node_info.json

Each bridge sends node metadata to the reflector on connect. For reflector/EchoLink bridges, this is written to a `node_info.json` file. For XLX bridges, it is sent directly via the SVXReflector protocol.

| Field | Value |
|---|---|
| `nodeClass` | `"echolink"`, `"bridge"`, or `"xlx"` depending on type |
| `nodeLocation` | Custom location string, defaults to bridge name |
| `hidden` | Always `false` |
| `sysop` | Sysop name (optional) |
| `remoteHost` | Remote host (XLX bridges: the XLX hostname) |
| `links` | TG mapping info (XLX bridges: local TG and XLX module) |

## Talkgroup mappings (reflector bridges)

Reflector bridges support multiple TG mappings. Each mapping defines:

| Field | Purpose |
|---|---|
| `local_tg` | Talkgroup number on the local reflector |
| `remote_tg` | Talkgroup number on the remote reflector |
| `timeout` | Link timeout in seconds (0 = no timeout) |

Each mapping generates a `[LinkN]` section in `svxlink.conf` with `CONNECT_LOGICS` wiring the two logics together.

## Backups

Config files are backed up as **snapshots** before each save. Snapshots are stored in `bridge/<id>/backups/<YYYYMMDD_HHMMSS>/` and contain copies of all existing config files at that point in time.

- Maximum **10 snapshots** per bridge (oldest pruned automatically)
- Legacy `.bak` files are auto-migrated into the snapshot format on first save
- Snapshots can be viewed from the bridge edit page via the "Configuration Backups" button

## Archive on delete

When a bridge is destroyed, its entire config directory is moved to `bridge/_archive/<id>_<name>_<timestamp>/` instead of being deleted. Archives are retained for **30 days** and then purged automatically.

Purge runs:
- On application boot (via initializer)
- On every bridge save
- On every bridge delete

## PKI and certificates

Reflector bridges can include certificate subject fields (country, org, OU, locality, state, given name, surname, email) that SVXLink uses for TLS client certificate generation.

If the local reflector has a CA bundle (`ca-bundle.crt`), the bridge fetches it automatically and writes a combined CA bundle file. Bridges can also specify a custom `remote_ca_bundle` for the remote reflector's CA.

## File layout

```
bridge/
  <id>/
    svxlink.conf            # Main SVXLink config (reflector/echolink bridges)
    ModuleEchoLink.conf     # EchoLink module config (EchoLink bridges only)
    node_info.json          # Node metadata (reflector/echolink bridges)
    xlx_bridge.env          # Environment variable snapshot (XLX bridges only)
    ca-bundle.crt           # Combined CA bundle (if applicable)
    backups/
      20260307_143022/      # Snapshot directories
        svxlink.conf
        node_info.json
      20260307_150510/
        ...
  _archive/                 # Deleted bridge configs (30-day retention)
    3_my-bridge_20260301_120000/
      svxlink.conf
      ...
```

## Scaling

See [Scaling](Scaling) for resource usage and limits when running many bridges.
