# 4) Entidades y control en Home Assistant — Fancoil

Una vez adoptado en Home Assistant, el fancoil te da unas pocas entidades, claras y al grano.

## Lo que lees

| Entidad (nombre en HA) | Qué es |
|---|---|
| **Fancoil · Temp ambiente T1** | La temperatura ambiente que mide el fancoil (°C, en pasos de 0,5) |
| **Fancoil · Consigna** | La temperatura objetivo que reporta la unidad (°C) |
| **Fancoil · Modo** | El modo en el que está: `off`, `auto`, `cool`, `dry`, `heat` o `fan_only` |
| **Fancoil · Velocidad** | La velocidad de ventilador actual (`vel N` o `auto/noct`) |
| **Fancoil · XYE raw** | La trama cruda del bus, para depurar (ver [3) Protocolo XYE](03-protocolo-xye.md)) |

## Lo que tocas

| Entidad (nombre en HA) | Qué hace |
|---|---|
| **Fancoil encendido** (switch) | Enciende / apaga el fancoil. Al encender vuelve al último modo que tenía |
| **Fancoil consigna set** (number) | Temperatura objetivo, de 16 a 30 °C en pasos de 1 °C |
| **Fancoil modo set** (select) | `auto` · `cool` · `dry` · `heat` · `fan_only` |
| **Fancoil ventilador set** (select) | `auto` · `alta` · `media` · `baja` |

La idea es que puedas montarte una tarjeta de clima normal en el panel: encender, poner la consigna y elegir modo y velocidad, igual que con cualquier aire.

Dos cosas que conviene saber:

- **El cambio tarda unos segundos en reflejarse.** El firmware manda la orden al momento, pero el estado se lee del fancoil cada 15 s; hasta la siguiente lectura la tarjeta puede enseñar el valor anterior.
- **Hasta la primera respuesta del bus** las entidades salen como *Desconocido*. Si se quedan así, el bus no comunica: repasa la [guía 1, paso 7](01-conexiones-fisicas.md#paso-7--si-no-comunica).

> El sensor **Temp ambiente (T1)** es de tipo *measurement*, así que Home Assistant le guarda histórico y puedes graficar la evolución de la temperatura.

## El panel

Así queda con tarjetas *tile* de serie (sin instalar nada extra):

![Panel del fancoil en Home Assistant](imgs/dashboard-ha.png)

El YAML de la sección (edita el panel → añadir sección → tres puntos → *Editar en YAML*):

```yaml
type: grid
cards:
  - type: heading
    heading: Fancoil
    icon: mdi:fan
  - type: tile
    entity: switch.fancoil_encendido
    name: Encendido
    icon: mdi:power
    features:
      - type: toggle
  - type: tile
    entity: number.fancoil_consigna_set
    name: Consigna
    icon: mdi:thermostat
    features:
      - type: numeric-input
        style: buttons
  - type: tile
    entity: select.fancoil_modo_set
    name: Modo
    icon: mdi:tune-variant
    features:
      - type: select-options
  - type: tile
    entity: select.fancoil_ventilador_set
    name: Ventilador
    icon: mdi:fan
    features:
      - type: select-options
```

> **Ojo con los `entity_id`.** Home Assistant suele anteponer el nombre del dispositivo, así que en una instalación nueva lo normal es que te salgan como `switch.fancoil_rs485_fancoil_encendido` en lugar de `switch.fancoil_encendido`. Míralos en **Ajustes → Dispositivos y servicios → ESPHome → Fancoil RS485** y cambia los del ejemplo por los tuyos; si no, las tarjetas salen como «Entidad no encontrada».

---

⬅️ Antes: [3) Protocolo XYE](03-protocolo-xye.md) · 📎 Anexo: [Códigos de la placa de control](codigos-averia.md)
