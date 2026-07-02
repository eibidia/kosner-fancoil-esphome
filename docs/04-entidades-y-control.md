# 4) Entidades y control en Home Assistant — Fancoil

Una vez adoptado en Home Assistant, el fancoil te da unas pocas entidades, claras y al grano.

## Lo que lees

| Entidad | Qué es |
|---|---|
| **Temp ambiente (T1)** | La temperatura ambiente que mide el fancoil (°C) |
| **Modo** | El modo en el que está (p. ej. `cool`) |
| **Velocidad** | La velocidad de ventilador actual |
| **XYE (raw)** | La trama cruda del bus, para depurar (ver [3) Protocolo XYE](03-protocolo-xye.md)) |

## Lo que tocas

| Entidad | Qué hace |
|---|---|
| **Encendido** (switch) | Enciende / apaga el fancoil |
| **Consigna** (number) | Temperatura objetivo (rango típico 16–30 °C) |
| **Modo** (select) | Frío / calor / etc. según el equipo |
| **Ventilador** (select) | Velocidad del ventilador (alta / media / automático…) |

La idea es que puedas montarte una tarjeta de clima normal en el panel: encender, poner la consigna y elegir modo y velocidad, igual que con cualquier aire.

> El sensor **Temp ambiente (T1)** es de tipo *measurement*, así que Home Assistant le guarda histórico y puedes graficar la evolución de la temperatura.

---

⬅️ Antes: [3) Protocolo XYE](03-protocolo-xye.md)
