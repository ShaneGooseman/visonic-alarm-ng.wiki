> **Language / Idioma:** [Read in English](https://github.com/ShaneGooseman/visonic-alarm-ng/wiki/USR-WIFI232-D2) | **Español**

# Uso de USR-WIFI232-D2 / USR-TCP232-T2 / E / E2

Esta guía explica cómo configurar un módulo **USR-TCP232-T2**, **USR-TCP232-E**, **USR-TCP232-E2** (Ethernet cableado) o **USR-WIFI232-D2** (Wi-Fi) como puente serie TTL a TCP transparente entre un panel Visonic PowerMax/PowerMaster y Home Assistant.

### Manuales del fabricante
- [USR-TCP232-E](https://www.manualslib.com/manual/1221543/Usr-Usr-Tcp232-E.html)
- [USR-TCP232-E2](https://www.pusr.com/products/dual-ttl-to-ethernet-modules-usr-tcp232-e2.html)
- [USR-WIFI232-D2](https://www.pusr.com/download/WIFI/USR-WIFI232-D2-V1.0.12_en.pdf)
- [USR-TCP232-T2](https://www.pusr.com/download/M0/USR-TCP232-T2-User-Manual-V1.1.pdf)

## Valores predeterminados de red y acceso

### Modelos cableados (`USR-TCP232-T2`, `E`, `E2`)
- **Dirección IP:** `192.168.0.7`
- **Máscara de subred:** `255.255.255.0`
- **Usuario / Contraseña:** `admin` / `admin`

Conecta el módulo por Ethernet y abre `http://192.168.0.7` en tu navegador. Si tu PC está en otra subred, asigna temporalmente una IP estática como `192.168.0.6`.

### Modelo Wi-Fi (`USR-WIFI232-D2`)
- **SSID predeterminado:** `USR-WIFI232-D2_xxxx`
- **Dirección IP:** `10.10.100.254`
- **Máscara de subred:** `255.255.255.0`
- **Usuario / Contraseña:** `admin` / `admin`

Conéctate a la red Wi-Fi del módulo y abre `http://10.10.100.254`.

## Pasos de configuración
1. Configura el módulo como **TCP Server** en modo **STA (Station)** con **Transparent Transmission Mode** activado.
2. Desactiva los paquetes *heartbeat* (`Enable Uart Heartbeat Packet`, `Enable Net Heartbeat Packet`), ModbusTCP y tramas especiales.
3. Ajusta el puerto serie RS-232 TTL:
   - **Baudios:** `9600` (o `38400` en paneles fijos a `38400`; ver [Configuración de hardware](https://github.com/ShaneGooseman/visonic-alarm-ng/wiki/Hardware-Setup-ES#parámetros-rs-232-y-velocidad-en-baudios))
   - **Bits de datos:** `8`, **Paridad:** `None`, **Bits de parada:** `1`, **Flow Mode:** `NONE`
4. **Cambio automático a `38400` bps en PowerMaster (`USR-TCP232-E2` / módulos USR compatibles):**
   - Activa **`Sync Baudrate(RF2217 Similar)`** en la pestaña `TTL1` del adaptador y deja `Baud Rate` en `9600` como velocidad inicial de arranque.
   - En Home Assistant, configura la integración por **Ethernet** (`host` + `port`, p. ej. `5002`), deja vacía la **Entidad de baudios ESPHome** (`esphome_entity_select`) y activa **Conexión directa con la alarma (sin proxy)** (`direct_connection`). Al entrar en modo PowerLink, la integración envía automáticamente la trama USR de 8 bytes *Similar RFC2217* (`55 AA 55 00 96 00 03 99`) para subir el adaptador a `38400` bps.
5. Asigna una dirección IP fija en tu red local (o reserva DHCP) y elige un puerto TCP **> 1024** (p. ej. `5002`, con `TCP Server MAX Sockets: 1` / `KICK`).
6. En el `USR-WIFI232-D2`, configura el SSID y contraseña de tu red Wi-Fi doméstica.
7. Guarda y reinicia el módulo, realiza opcionalmente la [prueba de bucle (Loopback)](https://github.com/ShaneGooseman/visonic-alarm-ng/wiki/Home-ES#solucion-de-problemas) y añade la integración **Visonic Alarm NG** en Home Assistant seleccionando **Ethernet** con la IP y el puerto TCP del módulo.

![Configuración TTL1 del USR-TCP232-E2](images/usr_tcp232_e2_ttl1.jpg)

---

*Integración y documentación originales por [@davesmeghead](https://github.com/davesmeghead/visonic). Mantenida y actualizada en este fork por [@ShaneGooseman](https://github.com/ShaneGooseman/visonic-alarm-ng).*
