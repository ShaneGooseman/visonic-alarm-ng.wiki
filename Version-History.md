> **Language / Idioma:** **English** | [Leer en Español](https://github.com/ShaneGooseman/visonic-alarm-ng/wiki/Version-History-ES)

# Version History & Releases

This fork is versioned independently from the upstream project. The version that Home Assistant and Marketplace (formerly HACS) display is the one declared in [`manifest.json`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/custom_components/visonic_alarm_ng/manifest.json) (`"version"`), and every release is published as a Git tag plus a [GitHub release](https://github.com/ShaneGooseman/visonic-alarm-ng/releases).

- Canonical change history: [`CHANGELOG.md`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/CHANGELOG.md)
- All releases: [Releases](https://github.com/ShaneGooseman/visonic-alarm-ng/releases)

## `1.2.0` — 2026-12-03

Release: [`v1.2.0`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.0)

**Minimum Home Assistant version bumped to `2026.12.0`.** From this release onward, the integration only supports Home Assistant `2026.12.0` and newer (Python 3.14+).

### Changed / Compatibility
- **`core/client.py`:** Removed the `UNDEFINED` and `UndefinedType` import from `homeassistant.helpers.entity` (removed in HA 2026.12.0); `suggested_area` is now passed to `device_registry.async_get_or_create` only when set.
- **`alarm_control_panel.py`:** `self._attr_device_info` now uses `DeviceInfo(...)` instead of a plain `dict`, matching the `DeviceInfo` dataclass model in HA 2026.11/2026.12.
- **`hacs.json` & CI:** Minimum HA version set to `2026.12.0` and `.github/workflows/ha-tests.yaml` updated to run `tests/ha_2026_12` directly against `homeassistant==2026.12.0` (Python 3.14).
- **Documentation:** Removed the local `docs/wiki/` mirror; documentation is maintained directly in the GitHub Wiki.
