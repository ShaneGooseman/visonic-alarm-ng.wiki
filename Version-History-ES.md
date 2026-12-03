> **Idioma / Language:** [Read in English](https://github.com/ShaneGooseman/visonic-alarm-ng/wiki/Version-History) | **Español**

# Versiones e historial

**Visonic Alarm NG** (`visonic_alarm_ng`) parte de un fork de [davesmeghead/visonic](https://github.com/davesmeghead/visonic) (`0.12.6.0`) y se versiona de forma independiente con SemVer. La versión que muestran Home Assistant y Marketplace (antes HACS) es la declarada en [`manifest.json`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/custom_components/visonic_alarm_ng/manifest.json).

- Historial canónico de cambios: [`CHANGELOG.md`](https://github.com/ShaneGooseman/visonic-alarm-ng/blob/master/CHANGELOG.md)
- Releases: [Releases](https://github.com/ShaneGooseman/visonic-alarm-ng/releases)

## `1.2.12` — 2026-12-04

Release: [`v1.2.12`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.12)

- **Cambio automático a `38400` bps para USR-TCP232 (`core/transport.py`, `core/client.py`):** envía la trama USR *Similar RFC2217 / Sync Baudrate* (`55 AA 55 00 96 00 03 99`) tras `PM_SETBAUD(38400)` cuando `direct_connection` está activo sobre Ethernet sin entidad `select` de ESPHome.
- **Timeout de inactividad `F4` de 45 s (`protocol/visonic.py`):** cierra estados `"downloading"` residuales tras 45 s sin paquetes `0x03`/`0x05`, evitando bloqueos al `90 %` y liberando todos los botones **Download Image**.
- **Umbral de calidad equilibrado (`protocol/visonic.py`):** acepta fotogramas con `>= 85 %` o `2` intentos.

## `1.2.3` — 2026-12-03

Release: [`v1.2.3`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.3)

- **Sensor de progreso de descarga (`sensor.py`):** añade `Image Download Progress` (`%`) con atributos `status`, `image_id`, `total_images`, `bytes_received` y `bytes_total` cuando `direct_connection` está activo.
- **Corrección de reintentos `F4` (`protocol/visonic.py`):** reinicia la transferencia de la misma zona ante reintentos de cabecera `0x03` en lugar de meterla en `image_ignore`.

## `1.2.2` — 2026-12-03

Release: [`v1.2.2`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.2)

- **Disponibilidad del botón (`button.py`):** `Download Image` permanece no disponible hasta que la integración completa el arranque (`SystemStarted` y modo de panel válido).
- **Corrección de `image_ignore` (`protocol/visonic.py`):** `getJPG` elimina la zona solicitada de `image_ignore` para no descartar tramas `F4` en peticiones manuales.

## `1.2.1` — 2026-12-03

Release: [`v1.2.1`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.1)

- **Conexión directa con la alarma (sin proxy):** añadida la opción `direct_connection` en configuración/opciones (`parameters10`, desactivada por defecto) para conexiones directas RS-232/USB o adaptadores transparentes sin `visonic_proxy`.
- **Botón de descarga de imágenes bajo demanda (`button.py`):** cuando `direct_connection` está activo, se crea una entidad botón `Download Image` en cada sensor Camera PIR para solicitar imágenes bajo demanda.

## `1.2.0` — 2026-12-03

Release: [`v1.2.0`](https://github.com/ShaneGooseman/visonic-alarm-ng/releases/tag/v1.2.0)

Primera release de **Visonic Alarm NG**, que consolida todas las mejoras de arquitectura, rendimiento, seguridad y pruebas realizadas desde el fork de `davesmeghead/visonic` (`0.12.6.0`), junto con la compatibilidad exclusiva para Home Assistant `2026.12.0+`.

### Compatibilidad con Home Assistant `2026.12.0+` y marca propia
- **Dominio e identidad propios:** dominio renombrado a `visonic_alarm_ng` (`custom_components/visonic_alarm_ng/`) con iconos y logos dedicados (`brand/`), títulos actualizados en 5 idiomas (`EN`, `ES`, `FR`, `IT`, `NL`) y wiki bilingüe.
- **Compatibilidad HA `2026.12.0+`:** versión mínima fijada en `2026.12.0` (`hacs.json`, Python 3.14+); eliminado el import de `UNDEFINED`/`UndefinedType` en `core/client.py`, migrado `device_info` de `VisonicAlarm` a `DeviceInfo(...)` y alineado `getMyString()` con `getDevicePrefix()` para asociar todas las entidades a su dispositivo sin duplicados.

### Arquitectura y funcionalidades (desde `0.12.6.0`)
- **Arquitectura por capas:** código separado en `core/` (cliente, transporte, coordinador de eventos, registro y esquema) y `protocol/` (protocolo, enums, EPROM y helpers). Los prototipos de línea de comandos pasan a `examples/` en la raíz para no distribuirse en HACS.
- **Entidades nativas por zona:** sensores binarios de diagnóstico (`Tamper`, `Batería`) y sensores de medición (`Temperatura` °C e `Iluminancia` lx) en detectores PowerMaster compatibles.
- **Configuración y reconfiguración:** flujo `reconfigure` en caliente (Ethernet/USB sin eliminar la integración), `OptionsFlow` corrigiendo el uso combinado de `data` y `options`, y descripciones (`data_description`) en ES/EN.
- **Interoperabilidad con `visonic_proxy` (PowerLink 3.1):** soporte optimizado para `ShaneGooseman/visonic_proxy` (socket `5002` / WebSocket `8082`) y omisión de `Send.ALIVE` en modo bridge.

### Rendimiento y fiabilidad
- **Camino de recepción ×3,35 más rápido** (`51 → 171 flujos/s` en `WARNING`, `39 → 92` en `DEBUG`): eliminadas funciones anidadas por byte, tabla de despacho `pmDecodeMessage` constante, logging perezoso, `strlog` con `collections.deque(maxlen=1000)` y limpieza de imports en el arranque.
- **APIs modernas y asincronía completa:** E/S totalmente asíncrona, `Entity`/`Device` Registry, `has_entity_name`, `ConfigEntryError` / `ConfigEntryNotReady`, reconexión con backoff exponencial y re-vinculación de entidades, entidades de alarma por partición idempotentes con `update_before_add=True` y encolado síncrono (`_add_message_to_send_queue`).
- **Correcciones de protocolo y entidades:** resolución real de `entity_id` en `alarm_panel_zoneinfo` y eventos (respetando renombrados), guardas frente a tramas `A3`/`A6` truncadas o con secuencia `0`, estado `available` en la entidad de imagen, importación defensiva de `aioesphomeapi`, retirada del código muerto `cleanup_stale_entities` y eliminación de argumentos por defecto mutables.

### Seguridad, pruebas y CI
- **Seguridad:** validación estricta de rutas en `core/event_log.py` (rechaza escrituras fuera del directorio de configuración de HA) y ofuscación de PIN/DownloadCode en `VisonicListEntry.__str__`.
- **Pruebas y CI:** arneses de tramas doradas del protocolo y secuenciador, pruebas unitarias y de capa HA (`tests/ha/`, `tests/ha_2026_12/`), guarda de dependencias del manifiesto, control de calidad con Ruff y Mypy (`scripts/quality_gate.py`) y workflows de GitHub Actions para HACS, `hassfest`, quality gates y tests.
