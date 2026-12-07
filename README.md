# Fancoil Kosner (bus Midea XYE) en Home Assistant (RS485 + ESPHome)

Un **fancoil Kosner** habla por dentro un bus propietario, el **Midea XYE**, sobre RS485. Aquí te cuento cómo lo llevé a Home Assistant en local, sin nube: un ESP32 con módulo RS485 y ESPHome haciendo de puente. Lees el estado (temperatura ambiente, modo, velocidad) y controlas encendido, consigna, modo y ventilador.

Está escrito para quien empieza: desde cablear el bus hasta ver las entidades de clima en Home Assistant.

![ESPHome](https://img.shields.io/badge/ESPHome-2026.x-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-local-41BDF5) ![Licencia](https://img.shields.io/badge/licencia-MIT-green)

Así queda el panel en Home Assistant:

![Panel del fancoil en Home Assistant](docs/imgs/dashboard-ha.png)

El código de estas tarjetas lo tienes en [`docs/04-entidades-y-control.md`](docs/04-entidades-y-control.md).

---

## ⚠️ Antes de meter mano

- **230 V dentro.** Te conectas al bus de control de un equipo enchufado a la red. Tocarlo puede **cargarte la garantía** y, mal hecho, es peligroso. Bajo tu responsabilidad.
- **XYE es propietario.** El mapa de tramas de este repo lo saqué **por ingeniería inversa**, mirando el bus. No es documentación oficial, y puede cambiar entre modelos o versiones de firmware.
- **Ni Kosner ni Midea están detrás de esto.** Proyecto de aficionado. Las marcas son de sus dueños.

---

## Qué necesitas (hardware)

Vale cualquiera de estos dos montajes; el firmware es el mismo y usa los mismos pines (TX `GPIO17`, RX `GPIO18`, DE/RE `GPIO21`):

| Opción | Piezas | Comentario |
|---|---|---|
| **A · Todo en uno** (la que uso yo) | Waveshare ESP32‑S3‑RS485‑CAN | RS485 ya integrado: solo hay que llevar A/B/GND al fancoil. La más sencilla. |
| **B · Placa + transceptor** | ESP32‑S3 DevKitC‑1 o similar + módulo TTL↔RS485 con pin **DE/RE** | Mejor un módulo de **3,3 V** (MAX3485 / SP3485). Con un MAX485 de 5 V hay que adaptar el nivel de `RO` ([por qué](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1)). |

Además, en los dos casos: cable hasta el bus **X / Y / E** del fancoil y **5 V** para la placa (fuente o USB).

El bus del fancoil va a **Midea XYE, 4800 8N1**, y del manual: **X→A, Y→B** (y `E` a GND). El esquema de la placa, en la guía de conexiones.

---

## Qué puedes leer y qué puedes controlar

Estas son las entidades que crea el firmware en Home Assistant (en HA llevan delante «Fancoil», por ejemplo `Fancoil · Temp ambiente T1` o `Fancoil consigna set`). Detalle completo en [`docs/04-entidades-y-control.md`](docs/04-entidades-y-control.md).

### Lecturas permitidas (solo lectura)

| Entidad | Tipo | Qué devuelve |
|---|---|---|
| **Temp ambiente (T1)** | sensor (°C) | Temperatura ambiente que mide el propio fancoil, en pasos de 0,5 °C. Con histórico en HA (*measurement*) |
| **Consigna** | sensor (°C) | La temperatura objetivo que reporta la unidad |
| **Modo** | sensor de texto | `off` / `auto` / `cool` / `dry` / `heat` / `fan_only` |
| **Velocidad** | sensor de texto | Velocidad actual del ventilador (`vel N` o `auto/noct`) |
| **XYE raw** | sensor de texto | La trama cruda del bus, para depurar (ver [protocolo](docs/03-protocolo-xye.md)) |

### Modificaciones permitidas (control)

| Entidad | Tipo | Qué hace | Valores |
|---|---|---|---|
| **Encendido** | switch | Enciende / apaga el fancoil | on / off |
| **Consigna set** | number | Fija la temperatura objetivo | 16–30 °C, pasos de 1 °C |
| **Modo set** | select | Cambia el modo de trabajo | `auto`, `cool`, `dry`, `heat`, `fan_only` |
| **Ventilador set** | select | Cambia la velocidad del ventilador | `auto`, `alta`, `media`, `baja` |

---

## Cómo está organizado esto

| Documento | De qué va |
|---|---|
| [`docs/01-conexiones-fisicas.md`](docs/01-conexiones-fisicas.md) | Bus X/Y/E, pines del ESP32, transceptor, fotos del montaje |
| [`docs/02-configuracion-esphome.md`](docs/02-configuracion-esphome.md) | Instalar ESPHome, `secrets.yaml`, flashear, adoptar en HA y qué hacer si algo falla |
| [`docs/03-protocolo-xye.md`](docs/03-protocolo-xye.md) | La estructura de las tramas XYE (bytes de lectura y de comando) tal como las usa el firmware |
| [`docs/04-entidades-y-control.md`](docs/04-entidades-y-control.md) | Entidades en HA y control de encendido/consigna/modo/ventilador |
| [`docs/codigos-averia.md`](docs/codigos-averia.md) | Códigos de avería/aviso de la placa (b3, C41, C51, J, P7…) |
| [`esphome/fancoil.yaml`](esphome/fancoil.yaml) | El firmware ESPHome completo |
| [`secrets.yaml.example`](secrets.yaml.example) | Plantilla de secretos (WiFi, clave de la API, OTA) |

---

## Puesta en marcha

Si es tu primera vez, sigue las guías en orden: [1) conexiones](docs/01-conexiones-fisicas.md) → [2) firmware y Home Assistant](docs/02-configuracion-esphome.md). La guía 2 lo explica botón a botón, tanto desde el complemento de ESPHome de Home Assistant como desde el ordenador.

Si ya te manejas con ESPHome, son cuatro pasos:

1. **Flashea la placa en la mesa**, por USB (necesitas Python 3.12 o superior):

   ```bash
   git clone https://github.com/eibidia/kosner-fancoil-esphome.git
   cd kosner-fancoil-esphome
   pip install esphome
   cp secrets.yaml.example esphome/secrets.yaml   # y rellénalo: WiFi, api_key, contraseña OTA
   esphome run esphome/fancoil.yaml
   ```

   `secrets.yaml` tiene que estar **en la misma carpeta que el YAML** (`esphome/`). Está en `.gitignore`: no se sube.
2. **Conecta** el RS485 al bloque **E·X·Y («TO CCM. COMM.BUS»)** del fancoil: A → `X`, B → `Y`, GND → `E`. → [guía](docs/01-conexiones-fisicas.md)
3. Home Assistant **lo descubre solo**. Lo adoptas con tu `api_key` y salen las entidades del fancoil.
4. Comprueba en los logs que cada 15 s llega una línea `RX 32: modo … T1 …`. Si solo ves `QUERY enviada`, el bus no comunica: [qué revisar](docs/01-conexiones-fisicas.md#paso-7--si-no-comunica).

### Probado con

- **Equipo:** fancoil Kosner con placa de control Midea (bus XYE). En otro modelo o versión de firmware las tramas pueden cambiar.
- **ESPHome:** 2026.11 (la configuración valida sin errores; el aviso sobre la contraseña de `ota` es informativo).

---

## Gracias y aportes

Sale de trastear e ir apuntando. Los PR son bienvenidos. Sin garantías (licencia MIT).
