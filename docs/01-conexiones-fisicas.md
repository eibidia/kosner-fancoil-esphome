# 1) Conexiones físicas — Fancoil Kosner (bus Midea XYE)

> ⚠️ **Deja el fancoil sin tensión antes de tocar la placa.** Hay 230 V dentro. Si no te sientes seguro, que lo haga un instalador.

## Lo que vas a montar

Un **ESP32‑S3** habla con un **módulo RS485**, y ese módulo se conecta al **bus de comunicación X/Y/E** de la placa de control del fancoil. Ese bus es el propietario **Midea XYE**.

El bus va a **RS485, 4800 baudios, 8 datos, sin paridad, 1 stop (8N1)**.

> **Consejo:** graba antes el firmware con la placa en la mesa ([guía 2](02-configuracion-esphome.md)) y comprueba que coge WiFi. Así, cuando la lleves al fancoil, lo único nuevo que puede fallar es el bus.

## Materiales

Hay dos formas de montarlo. El firmware y los pines son los mismos en las dos:

- **Opción A · Todo en uno (la que uso yo):** una **Waveshare ESP32‑S3‑RS485‑CAN**. Trae el transceptor RS485 integrado y ya cableado a `GPIO17` (TX), `GPIO18` (RX) y `GPIO21` (DE/RE). Con esta placa **te saltas los pasos 1 y 2**: solo tienes que llevar sus bornes `A`, `B` y `GND` al fancoil.
- **Opción B · Placa + transceptor aparte:** una placa **ESP32‑S3** (DevKitC‑1 o similar) y un **módulo RS485** TTL↔RS485 con pin de dirección **DE/RE**.

> ⚠️ **Si eliges la opción B, ojo con los 5 V.** Los pines del ESP32‑S3 trabajan a 3,3 V y no están pensados para recibir 5 V. Un **MAX485 alimentado a 5 V** puede sacar por `RO` casi 5 V. Lo recomendable es un transceptor de **3,3 V (MAX3485 o SP3485)** alimentado desde el pin `3V3` de la placa. Si ya tienes un MAX485 de 5 V, baja el nivel de `RO` con un divisor de dos resistencias antes de entrar en `GPIO18`. Más detalle en [esta issue del proyecto de la aerotermia](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1).

Para cualquiera de las dos:

- **Alimentador 220 V → 5 V** (o alimentar el ESP por USB).
- **Cables dupont** hembra‑hembra.
- Un tramo de cable para el bus **X/Y/E**.
- Destornillador pequeño.

| Producto | Enlace |
|---|---|
| Módulo RS485 | https://es.aliexpress.com/item/1005010436682293.html |
| Alimentador 220 V → 5 V | https://es.aliexpress.com/item/1005007088963278.html |

---

# Paso a paso

## Paso 1 · Identifica los pines del módulo RS485

*(Pasos 1 y 2: solo para la opción B. Con la Waveshare ya viene hecho; pasa al Paso 3.)*

Dos lados:

- **Lado micro (hacia el ESP32):** `VCC`, `GND`, `DI`, `DE`, `RE`, `RO`.
- **Lado bus (hacia el fancoil):** `A` (o `A+` / `D+`) y `B` (o `B−` / `D−`).

Si `DE` y `RE` vienen separados, los vas a **unir** (van juntos al mismo GPIO).

## Paso 2 · Cablea el ESP32 ↔ módulo RS485

Con todo **sin alimentar**, une pin a pin:

| Módulo RS485 | ESP32‑S3 | Para qué sirve |
|---|---|---|
| `VCC` | **3V3** (MAX3485 / SP3485) o **5 V** (MAX485) | alimenta el transceptor. Con 5 V, adapta el nivel de `RO` (ver aviso de arriba) |
| `GND` | **GND** | masa común |
| `DI` | **GPIO17** (TX) | lo que el ESP transmite |
| `RO` | **GPIO18** (RX) | lo que el ESP recibe |
| `DE` + `RE` (unidos) | **GPIO21** | conmuta enviar/recibir |

Ojo con lo de siempre: **DI a TX, RO a RX** y **DE+RE juntos** a GPIO21.

## Paso 3 · Localiza el bloque correcto en la placa

Con el fancoil **sin tensión**, abre y busca los bloques de comunicación. Hay **tres** y solo uno es el bueno:

- **`X1 · X2`** → "To wired controller comm.bus" (mando cableado). **No es este.**
- **`P · Q · E`** → "TO UPPER UNIT" (unidad superior). **No es este.**
- **`E · X · Y`** → "TO CCM. COMM.BUS". **Este sí.** ✅

Este es el esquema que trae pegado el propio fancoil. Abajo, en el centro, están los tres bloques; el bueno es el conector **`CN2`**, rotulado **E · X · Y** — "TO CCM. COMM.BUS":

![Esquema de la placa de control del fancoil: abajo en el centro, el conector CN2 con los bornes E, X e Y (TO CCM. COMM.BUS)](imgs/fancoil-esquema-control.jpeg)

## Paso 4 · Conecta A/B/GND del módulo a X/Y/E

| Módulo RS485 | Borne del fancoil |
|---|---|
| `A` (D+) | **X** |
| `B` (D−) | **Y** |
| `GND` | **E** |

Aprieta bien cada borne. Si al final no comunica, lo primero es **invertir X/Y** (ver Paso 7).

## Paso 5 · Alimenta el ESP32

Conecta el ESP a los **5 V**. De momento **no** enciendas el fancoil; comprueba que el ESP arranca y coge WiFi (lo verás en los logs de ESPHome y en Home Assistant). Si todavía no le has grabado el firmware, hazlo ahora con la [guía 2](02-configuracion-esphome.md).

## Paso 6 · Enciende el fancoil y comprueba

Da tensión al fancoil. Con el firmware cargado (guía 2), en los **logs del dispositivo** verás cada 15 segundos una línea `QUERY enviada` y, justo después, otra `RX 32: modo … T1 …`. Esa segunda línea es la respuesta del fancoil: si aparece, comunica bien, y en Home Assistant tendrás la **temperatura ambiente** y el estado.

## Paso 7 · Si no comunica

1. **Invierte X/Y** (A↔B). Lo más habitual.
2. Confirma que estás en el bloque **E·X·Y (TO CCM. COMM.BUS)** y no en `X1/X2` ni `P/Q/E`.
3. Revisa que **DI→GPIO17** y **RO→GPIO18** no están cruzados, y `DE`+`RE` unidos en **GPIO21** (opción B).
4. Comprueba la velocidad **4800 8N1** en el firmware.
5. Que el transceptor esté **alimentado** y la **masa común** con el ESP (`E` compartido).
6. Prueba **con y sin la resistencia de terminación de 120 Ω** (en la Waveshare es un jumper). En tramos cortos no suele hacer falta.

Cómo leer el log: si solo sale `QUERY enviada`, el fancoil no contesta (cableado, bloque equivocado o polaridad). Si sale `RX parcial: N`, llegan bytes pero no una trama completa (ruido, masa o polaridad).

---

## Diagrama de conexión (resumen)

```mermaid
flowchart LR
  subgraph ESP[ESP32-S3]
    e17[GPIO17 TX]
    e18[GPIO18 RX]
    e21[GPIO21 DE/RE]
    e5[3V3 o 5V]
    eg[GND]
  end
  subgraph RS[Modulo RS485]
    di[DI]
    ro[RO]
    dere[DE + RE]
    vcc[VCC]
    rg[GND]
    a[A D+]
    b[B D-]
  end
  subgraph M[Placa fancoil: bloque E X Y]
    x[X]
    y[Y]
    e[E]
  end
  e17 --- di
  e18 --- ro
  e21 --- dere
  e5 --- vcc
  eg --- rg
  a --- x
  b --- y
  rg --- e
```

## Buenas prácticas de RS485

- **Par trenzado** para X/Y, cable corto.
- **Terminación de 120 Ω** (jumper del módulo) si el bus es largo o va inestable.

---

➡️ Siguiente: [2) Configuración en ESPHome y Home Assistant](02-configuracion-esphome.md)
