# Fancoil Kosner (bus Midea XYE) en Home Assistant (RS485 + ESPHome)

Un **fancoil Kosner** habla por dentro un bus propietario, el **Midea XYE**, sobre RS485. Aquí te cuento cómo lo llevé a Home Assistant en local, sin nube: un ESP32 con módulo RS485 y ESPHome haciendo de puente. Lees el estado (temperatura ambiente, modo, velocidad) y controlas encendido, consigna, modo y ventilador.

Está escrito para quien empieza: desde cablear el bus hasta ver las entidades de clima en Home Assistant.

![ESPHome](https://img.shields.io/badge/ESPHome-2026.x-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-local-41BDF5) ![Licencia](https://img.shields.io/badge/licencia-MIT-green)

---

## ⚠️ Antes de meter mano

- **230 V dentro.** Te conectas al bus de control de un equipo enchufado a la red. Tocarlo puede **cargarte la garantía** y, mal hecho, es peligroso. Bajo tu responsabilidad.
- **XYE es propietario.** El mapa de tramas de este repo lo saqué **por ingeniería inversa**, mirando el bus. No es documentación oficial, y puede cambiar entre modelos o versiones de firmware.
- **Ni Kosner ni Midea están detrás de esto.** Proyecto de aficionado. Las marcas son de sus dueños.
- **Manual.** No incluyo ningún manual. Si añades recortes, con atribución y solo lo justo.

## 🔐 Nada de secretos en el repo

El firmware usa `!secret`; tú te haces tu `secrets.yaml` en local (git lo ignora):

```bash
cp secrets.yaml.example secrets.yaml   # rellena con lo tuyo
```

`secrets.yaml`, `.env` y los `*.key` están en `.gitignore`. Ese fichero no se sube nunca.

---

## Qué necesitas (hardware)

| Pieza | Detalle |
|---|---|
| Placa ESP32‑S3 | DevKitC‑1 o compatible (en ESPHome: `board: esp32-s3-devkitc-1`) |
| Módulo RS485 | TTL↔RS485 tipo MAX485, con pin de dirección **DE/RE** |
| Cable | Al bus **X / Y / E** del fancoil |

El bus del fancoil va a **Midea XYE, 4800 8N1**. En el firmware los pines por defecto son **TX=GPIO17, RX=GPIO18**, y del manual: **X→A, Y→B**. Lo tienes con fotos en la guía de conexiones.

---

## Qué puedes leer y qué puedes controlar

Estas son las entidades que crea el firmware en Home Assistant. Detalle completo en [`docs/04-entidades-y-control.md`](docs/04-entidades-y-control.md).

### Lecturas permitidas (solo lectura)

| Entidad | Tipo | Qué devuelve |
|---|---|---|
| **Temp ambiente (T1)** | sensor (°C) | Temperatura ambiente que mide el propio fancoil. Con histórico en HA (*measurement*) |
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
| [`docs/02-configuracion-esphome.md`](docs/02-configuracion-esphome.md) | Instalar ESPHome, `secrets.yaml`, flashear y adoptar en HA |
| [`docs/03-protocolo-xye.md`](docs/03-protocolo-xye.md) | La estructura de las tramas XYE (bytes de lectura y de comando), reescrita |
| [`docs/04-entidades-y-control.md`](docs/04-entidades-y-control.md) | Entidades en HA y control de encendido/consigna/modo/ventilador |
| [`docs/codigos-averia.md`](docs/codigos-averia.md) | Códigos de avería/aviso de la placa (b3, C41, C51, J, P7…) |
| [`esphome/fancoil.yaml`](esphome/fancoil.yaml) | El firmware ESPHome completo (**saneado**, usa `!secret`) |

---

## En cuatro pasos (si ya te manejas)

1. **Conecta** el ESP32↔RS485 al bus **X/Y/E** del fancoil. → [guía](docs/01-conexiones-fisicas.md)
2. `cp secrets.yaml.example secrets.yaml` y mete tu WiFi y tus claves.
3. Flashea `esphome/fancoil.yaml` con ESPHome. → [guía](docs/02-configuracion-esphome.md)
4. Home Assistant lo descubre solo. Lo adoptas y salen las entidades de clima.

---

## Gracias y aportes

Sale de trastear e ir apuntando. Los PR son bienvenidos. Sin garantías (licencia MIT).
