# 1) Conexiones físicas — Fancoil Kosner (bus Midea XYE)

> ⚠️ **Deja el fancoil sin tensión antes de tocar la placa.** Hay 230 V dentro. Si no te sientes seguro, que lo haga un instalador.

## Lo que vas a montar

Un **ESP32‑S3** habla con un **módulo RS485**, y ese módulo se conecta al **bus de comunicación X/Y/E** de la placa de control del fancoil. Ese bus es el propietario **Midea XYE**.

El bus va a **RS485, 4800 baudios, 8 datos, sin paridad, 1 stop (8N1)**.

## Materiales

- Placa **ESP32‑S3** (en ESPHome: `board: esp32-s3-devkitc-1`).
- **Módulo RS485** TTL↔RS485 con pin de dirección **DE/RE** (tipo MAX485).
- **Alimentador 220 V → 5 V** (o alimentar el ESP por USB).
- **Cables dupont** hembra‑hembra.
- Un tramo de cable para el bus **X/Y/E**.
- Destornillador pequeño.

| Producto | Enlace (limpio, sin seguimiento) |
|---|---|
| Módulo RS485 | https://es.aliexpress.com/item/1005010436682293.html |
| Alimentador 220 V → 5 V | https://es.aliexpress.com/item/1005007088963278.html |

---

# Paso a paso

## Paso 1 · Identifica los pines del módulo RS485

Dos lados:

- **Lado micro (hacia el ESP32):** `VCC`, `GND`, `DI`, `DE`, `RE`, `RO`.
- **Lado bus (hacia el fancoil):** `A` (o `A+` / `D+`) y `B` (o `B−` / `D−`).

Si `DE` y `RE` vienen separados, los vas a **unir** (van juntos al mismo GPIO).

## Paso 2 · Cablea el ESP32 ↔ módulo RS485

Con todo **sin alimentar**, une pin a pin:

| Módulo RS485 | ESP32‑S3 | Para qué sirve |
|---|---|---|
| `VCC` | **5 V** | alimenta el transceptor |
| `GND` | **GND** | masa común |
| `DI` | **GPIO17** (TX) | lo que el ESP transmite |
| `RO` | **GPIO18** (RX) | lo que el ESP recibe |
| `DE` + `RE` (unidos) | **GPIO21** | conmuta enviar/recibir |

Ojo con lo de siempre: **DI a TX, RO a RX** y **DE+RE juntos** a GPIO21.

## Paso 3 · Localiza el bloque correcto en la placa (aquí está el truco)

Con el fancoil **sin tensión**, abre y busca los bloques de comunicación. Hay **tres** y solo uno es el bueno:

- **`X1 · X2`** → "To wired controller comm.bus" (mando cableado). **No es este.**
- **`P · Q · E`** → "TO UPPER UNIT" (unidad superior). **No es este.**
- **`E · X · Y`** → "TO CCM. COMM.BUS". **Este sí.** ✅

📷 **Foto/esquema de la placa:** `imgs/fancoil-esquema-control.jpeg`
*(localiza en el esquema el bloque "TO CCM. COMM.BUS" = E · X · Y)*

## Paso 4 · Conecta A/B/GND del módulo a X/Y/E

| Módulo RS485 | Borne del fancoil |
|---|---|
| `A` (D+) | **X** |
| `B` (D−) | **Y** |
| `GND` | **E** |

Aprieta bien cada borne. Si al final no comunica, lo primero es **invertir X/Y** (ver Paso 7).

## Paso 5 · Alimenta el ESP32

Conecta el ESP a los **5 V**. De momento **no** enciendas el fancoil; comprueba que el ESP arranca y coge WiFi. El flasheo va en la [siguiente guía](02-configuracion-esphome.md).

## Paso 6 · Enciende el fancoil y comprueba

Da tensión al fancoil. Con el firmware cargado (guía 2), en los **logs del dispositivo** deberías ver la **temperatura ambiente** y el estado cambiando. Si es así, comunica bien.

## Paso 7 · Si no comunica

1. **Invierte X/Y** (A↔B). Lo más habitual.
2. Confirma que estás en el bloque **E·X·Y (TO CCM. COMM.BUS)** y no en `X1/X2` ni `P/Q/E`.
3. Revisa que **DI→GPIO17** y **RO→GPIO18** no están cruzados, y `DE`+`RE` unidos en **GPIO21**.
4. Comprueba la velocidad **4800 8N1** en el firmware.
5. Que el módulo tenga **5 V** y la **masa común** con el ESP (`E` compartido).

---

## Diagrama de conexión (resumen)

```mermaid
flowchart LR
  subgraph ESP[ESP32-S3]
    e17[GPIO17 TX]
    e18[GPIO18 RX]
    e21[GPIO21 DE/RE]
    e5[5V]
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
