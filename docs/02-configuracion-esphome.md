# 2) Configuración en ESPHome y Home Assistant — Fancoil

Cableado hecho. Ahora el firmware y que Home Assistant lo reconozca.

## Paso 0 — instalar ESPHome

Con Home Assistant OS o Supervised, lo más cómodo es el **add‑on de ESPHome Device Builder** (Ajustes → Complementos → tienda → ESPHome). Si prefieres, también va por consola (`pip install esphome`).

## Paso 1 — tu `secrets.yaml`

```bash
cp secrets.yaml.example secrets.yaml
```

Rellena tu WiFi, la clave de la API y la contraseña OTA. La clave de la API la sacas con:

```bash
openssl rand -base64 32
```

`secrets.yaml` no se sube (está en `.gitignore`).

## Paso 2 — mete la configuración

Coloca [`esphome/fancoil.yaml`](../esphome/fancoil.yaml) junto a `secrets.yaml`. Repasa antes:

- Nombre del dispositivo e IP fija (o quita `manual_ip:` y usa DHCP).
- Que los pines del `uart` (TX GPIO17, RX GPIO18) y el `flow_control_pin: GPIO21` cuadran con tu montaje.
- Que el bus está a **4800 8N1** (es lo propio del XYE; no lo cambies salvo que sepas lo que haces).

## Paso 3 — primer flasheo por USB

La placa nueva se graba **la primera vez por cable USB** (aún no tiene WiFi ni OTA). Conéctala, *Install → Plug into this computer / your Home Assistant server*, y a esperar. Después, todo por OTA.

> ¿No sale el puerto serie? Suele ser el cable: si es de solo carga, no enumera. Cambia de cable.

## Paso 4 — adoptarla en Home Assistant

Al conectarse al WiFi, HA la **descubre sola**. La adoptas, pegas la clave de cifrado si la pide, y aparecen las entidades de clima del fancoil (temperatura ambiente, consigna, modo, ventilador…).

## Comprobar que va

- En **Ajustes → Dispositivos** debe salir con sus entidades activas.
- En los logs del dispositivo, si el XYE comunica bien verás la temperatura ambiente y el estado cambiando. Si no, repasa X/Y (y **pruébalos invertidos**) y que estás en el bloque **"TO CCM. COMM.BUS" (E·X·Y)**, no en otro.

---

⬅️ Antes: [1) Conexiones físicas](01-conexiones-fisicas.md) · ➡️ Siguiente: [3) Protocolo XYE](03-protocolo-xye.md)
