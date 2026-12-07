# 3) El protocolo XYE del fancoil

Aviso de partida: esto no es documentación oficial. El **XYE** es un bus propietario de Midea, y lo que hay aquí lo saqué **mirando el tráfico** del bus y probando. Funciona en mi equipo; en otro modelo o versión de firmware los detalles pueden cambiar. Si mapeas más campos, un PR es más que bienvenido.

## Cómo es el bus

- **RS485**, **4800 baudios, 8N1**.
- Es **maestro‑esclavo**: hay un controlador que sondea y las unidades responden. El ESP se mete en ese bus para leer el estado y para mandar órdenes.
- Las tramas son de longitud fija: **16 bytes** las que manda el ESP (consulta u orden) y **32 bytes** la respuesta del fancoil. Empiezan por `AA` y terminan en `55`.
- El firmware pregunta el estado **cada 15 segundos** y manda una orden cada vez que tocas algo en Home Assistant.

## Ver la trama cruda

Para depurar, el firmware expone la respuesta en crudo en un sensor de texto, `Fancoil · XYE raw` (los 30 primeros bytes de los 32). Es una tira de bytes en hexadecimal, algo así:

```
AA C0 80 00 00 00 E0 00 88 01 15 5D D7 D7 FF 00 00 00 00 38 00 04 00 00 00 00 00 18 FF FF
```

Si te pones a mapear campos nuevos, este sensor es tu mejor amigo: cambia una cosa en el fancoil, mira qué byte se mueve, y anótalo.

En ese ejemplo: modo `88` (cool), ventilador `01` (alta), consigna `15` (21 °C) y T1 `5D` (93 → 22,5 °C).

## Lo que usa el firmware

Los bytes se cuentan desde 0. Esto es exactamente lo que hace [`esphome/fancoil.yaml`](../esphome/fancoil.yaml).

### Trama que manda el ESP (16 bytes)

| Byte | Valor | Qué es |
|---|---|---|
| 0 | `AA` | Cabecera |
| 1 | `C0` / `C3` | Comando: `C0` = consulta de estado · `C3` = orden |
| 2–5 | `00 00 80 00` | Fijos en el firmware (direcciones de unidad y de maestro) |
| 6 | modo | Solo en `C3`. Ver tabla de modos |
| 7 | ventilador | Solo en `C3`: `80` auto · `01` alta · `02` media · `03` baja |
| 8 | consigna | Solo en `C3`: temperatura en °C tal cual (16–30). En `fan_only` se manda `FF` |
| 9–12 | `00` | Sin usar |
| 13 | `FF − comando` | `3F` para `C0`, `3C` para `C3` |
| 14 | checksum | `256 − (suma de los bytes 1 a 13)`, quedándose con el byte bajo |
| 15 | `55` | Fin |

La consulta completa es siempre la misma: `AA C0 00 00 80 00 00 00 00 00 00 00 00 3F 81 55`.

### Respuesta del fancoil (32 bytes)

| Byte | Qué es | Cómo se interpreta |
|---|---|---|
| 0 | Cabecera | `AA` (si no empieza así, el firmware descarta la trama) |
| 8 | Modo | Ver tabla de modos |
| 9 | Ventilador | `81` = automático/nocturno; cualquier otro valor = velocidad fija |
| 10 | Consigna | °C tal cual |
| 11 | **Temperatura ambiente (T1)** | **`(byte − 48) / 2`** en °C |
| 12 y 14 | Otras sondas de temperatura | El firmware las guarda, pero aún no las expone |
| 19 | Velocidad real del ventilador | `byte / 8` da el nivel (`vel N`): 6 o más = alta · 3 a 5 = media · menos de 3 = baja |

### Modos

| Byte | Modo |
|---|---|
| `00` | off (apagado) |
| `80` | auto |
| `88` | cool |
| `82` | dry |
| `84` | heat |
| `81` | fan_only |

## Lo que queda por mapear

El resto de bytes de la respuesta (estados, flags, códigos de error, las otras sondas) todavía no están identificados y verificados. El firmware tampoco comprueba el checksum de la respuesta: se fía de la cabecera y de la longitud. Si sacas algún campo mirando el sensor `XYE raw`, abre un issue o un PR y lo incorporamos.

---

⬅️ Antes: [2) Configuración en ESPHome](02-configuracion-esphome.md) · ➡️ Siguiente: [4) Entidades y control](04-entidades-y-control.md)
