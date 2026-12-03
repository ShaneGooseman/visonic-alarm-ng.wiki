> **Idioma / Language:** [Read in English](https://github.com/ShaneGooseman/visonic-alarm-ng/wiki/Version-History) | **Español**

# Versiones e historial

Este fork se versiona de forma independiente del proyecto original. La versión que muestran Home Assistant y Marketplace (antes HACS) es la declarada en [`manifest.json`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/custom_components/visonic_alarm_ng/manifest.json) (`"version"`), y cada release se publica como tag de Git más una [release de GitHub](https://github.com/ShaneGooseman/visonic-alarm-ng/releases).

- Historial canónico de cambios: [`CHANGELOG.md`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/CHANGELOG.md)
- Todas las releases: [Releases](https://github.com/ShaneGooseman/visonic-alarm-ng/releases)

## `1.2.0` — 2026-12-03

Release: [`v1.2.0`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.0)

**Versión mínima de Home Assistant fijada en `2026.12.0`.** A partir de esta release la integración solo es compatible con Home Assistant `2026.12.0` o superior (Python 3.14+).

### Cambiado / Compatibilidad
- **`core/client.py`:** Eliminado el import de `UNDEFINED` y `UndefinedType` desde `homeassistant.helpers.entity` (retirado en HA 2026.12.0); `suggested_area` se pasa a `device_registry.async_get_or_create` únicamente cuando tiene valor.
- **`alarm_control_panel.py`:** `self._attr_device_info` pasa a construirse con `DeviceInfo(...)` en lugar de un `dict` plano, alineado con el modelo `dataclass` de `DeviceInfo` en HA 2026.11/2026.12.
- **`hacs.json` y CI:** Versión mínima fijada en `2026.12.0` y `.github/workflows/ha-tests.yaml` actualizado para ejecutar `tests/ha_2026_12` directamente contra `homeassistant==2026.12.0` (Python 3.14).
- **Documentación:** Eliminada la copia local `docs/wiki/`; la documentación se mantiene directamente en la Wiki de GitHub.
