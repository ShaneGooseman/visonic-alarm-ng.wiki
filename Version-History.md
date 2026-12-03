> **Language / Idioma:** **English** | [Leer en Español](https://github.com/ShaneGooseman/visonic-alarm-ng/wiki/Version-History-ES)

# Version History & Releases

**Visonic Alarm NG** (`visonic_alarm_ng`) is forked from [davesmeghead/visonic](https://github.com/davesmeghead/visonic) (`0.12.6.0`) and versioned independently using SemVer. The version displayed by Home Assistant and Marketplace (formerly HACS) is declared in [`manifest.json`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/custom_components/visonic_alarm_ng/manifest.json).

- Canonical change history: [`CHANGELOG.md`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/CHANGELOG.md)
- Releases: [Releases](https://github.com/ShaneGooseman/visonic-alarm-ng/releases)

## `1.2.12` — 2026-12-04

Release: [`v1.2.12`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.12)

- **Automatic `38400` bps switch for USR-TCP232 (`core/transport.py`, `core/client.py`):** Sends the 8-byte USR *Similar RFC2217 / Sync Baudrate* packet (`55 AA 55 00 96 00 03 99`) after `PM_SETBAUD(38400)` when `direct_connection` is enabled over Ethernet without an ESPHome `select` entity.
- **45 s `F4` inactivity timeout (`protocol/visonic.py`):** Clears stale `"downloading"` states after 45 s without `0x03`/`0x05` packets, preventing `90%` stalls and unlocking all **Download Image** buttons.
- **Balanced quality gate (`protocol/visonic.py`):** Accepts frames at `>= 85%` completeness or `2` attempts.

## `1.2.3` — 2026-12-03

Release: [`v1.2.3`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.3)

- **Image download progress sensor (`sensor.py`):** Adds `Image Download Progress` (`%`) with `status`, `image_id`, `total_images`, `bytes_received`, and `bytes_total` attributes when `direct_connection` is enabled.
- **`F4` header retry fix (`protocol/visonic.py`):** Restarts same-zone transfers on retried `0x03` headers instead of banning the zone into `image_ignore`.

## `1.2.2` — 2026-12-03

Release: [`v1.2.2`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.2)

- **Button availability guard (`button.py`):** `Download Image` stays unavailable until the integration has finished starting (`SystemStarted` and valid panel mode).
- **Image ignore fix (`protocol/visonic.py`):** `getJPG` removes the requested zone from `image_ignore` so manual requests do not discard `F4` frames.

## `1.2.1` — 2026-12-03

Release: [`v1.2.1`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.1)

- **Direct panel connection (no proxy):** Added `direct_connection` option in config/options (`parameters10`, disabled by default) for direct RS-232/USB or transparent connections without `visonic_proxy`.
- **On-demand image download button (`button.py`):** When `direct_connection` is enabled, creates a `Download Image` button entity on each Camera PIR sensor to request images on demand.

## `1.2.0` — 2026-12-03

Release: [`v1.2.0`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.0)

Initial release of **Visonic Alarm NG**, consolidating all architectural, performance, security, and testing improvements developed since the fork from `davesmeghead/visonic` (`0.12.6.0`), together with Home Assistant `2026.12.0+` compatibility.

### Home Assistant `2026.12.0+` & Independent Branding
- **Independent domain & brand:** Domain renamed to `visonic_alarm_ng` (`custom_components/visonic_alarm_ng/`) with dedicated icons/logos (`brand/`), updated UI titles across 5 languages (`EN`, `ES`, `FR`, `IT`, `NL`), and a bilingual wiki.
- **HA `2026.12.0+` compatibility:** Minimum HA version set to `2026.12.0` (`hacs.json`, Python 3.14+); removed `UNDEFINED`/`UndefinedType` imports in `core/client.py`, migrated `VisonicAlarm` `device_info` to `DeviceInfo(...)`, and aligned `getMyString()` with `getDevicePrefix()` so zone entities attach cleanly without duplicate devices.

### Architecture & Features (since `0.12.6.0`)
- **Layered architecture:** Split into `core/` (client, transport, event coordinator, registry, schema) and `protocol/` (protocol, enums, EPROM, helpers). Command-line prototypes moved to root `examples/` so they are not shipped via HACS.
- **Native zone entities:** Added diagnostic binary sensors (`Tamper`, `Battery`) and measurement sensors (`Temperature` °C, `Illuminance` lx) on supported PowerMaster detectors.
- **Config & Reconfigure:** Added in-place `reconfigure` flow (Ethernet/USB without removing the integration), fixed `OptionsFlow` by merging `data` and `options`, and added `data_description` UI help text in EN/ES.
- **`visonic_proxy` (PowerLink 3.1) interoperability:** Tailored support for `ShaneGooseman/visonic_proxy` (socket `5002` / WebSocket `8082`) and skipped `Send.ALIVE` in bridge mode.

### Performance & Reliability
- **×3.35 faster receive path** (`51 → 171 streams/s` at `WARNING`, `39 → 92` at `DEBUG`): removed per-byte nested functions, moved `_handle_msgtype` dispatch table to `pmDecodeMessage`, enabled lazy logging, switched `strlog` to `collections.deque(maxlen=1000)`, and removed unused startup imports.
- **Modern async & lifecycle:** Full async I/O, `Entity`/`Device` Registry, `has_entity_name`, `ConfigEntryError` / `ConfigEntryNotReady`, exponential-backoff reconnection with entity rebinding, idempotent per-partition alarm entities with `update_before_add=True`, and synchronous send-queue insertion.
- **Protocol & entity fixes:** Real `entity_id` resolution in `alarm_panel_zoneinfo` and command events (preserving user renames), guards against truncated or zero-sequence `A3`/`A6` frames, `available` state on image entity, defensive `aioesphomeapi` import, removal of unsafe `cleanup_stale_entities` dead code, and removal of mutable default arguments.

### Security, Testing & CI
- **Security:** Hardened event log path handling (`core/event_log.py` refuses writes outside the HA config directory) and PIN/DownloadCode obfuscation in `VisonicListEntry.__str__`.
- **Testing & CI:** Protocol and sequencer golden-frame harnesses, unit tests, HA layer tests (`tests/ha/`, `tests/ha_2026_12/`), manifest dependency guard, pinned Ruff/Mypy ratchet (`scripts/quality_gate.py`), and GitHub Actions for HACS, `hassfest`, quality gates, and tests.
