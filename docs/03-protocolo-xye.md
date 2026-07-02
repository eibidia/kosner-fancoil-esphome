# 3) El protocolo XYE del fancoil

Aviso de partida: esto no es documentación oficial. El **XYE** es un bus propietario de Midea, y lo que hay aquí lo saqué **mirando el tráfico** del bus y probando. Funciona en mi equipo; en otro modelo o versión de firmware los detalles pueden cambiar. Si mapeas más campos, un PR es más que bienvenido.

## Cómo es el bus

- **RS485**, **4800 baudios, 8N1**.
- Es **maestro‑esclavo**: hay un controlador que sondea y las unidades responden. El ESP se mete en ese bus para leer el estado y para mandar órdenes.
- Las tramas son de longitud fija (unos 32 bytes), empiezan por una cabecera y cierran con un par de bytes de fin.

## Ver la trama cruda

Para depurar (y para que la comunidad siga mapeando bytes), el firmware expone la **trama completa en crudo** en un sensor de texto, `Fancoil · XYE (raw)`. Es una tira de bytes en hexadecimal, algo así:

```
AA C0 80 00 00 00 E0 00 88 01 15 5D D7 D7 FF 00 00 00 00 38 00 04 00 00 00 00 00 18 FF FF
```

Si te pones a mapear campos nuevos, este sensor es tu mejor amigo: cambia una cosa en el fancoil, mira qué byte se mueve, y anótalo.

## Lo que está confirmado

- **Temperatura ambiente (T1).** Sale de un byte de la trama con esta fórmula: **`(byte − 48) / 2`** en °C. (Por eso en el firmware verás una `lambda` haciendo justo eso.)
- **Control.** El encendido/apagado, la consigna, el modo y la velocidad del ventilador se mandan **componiendo una trama de comando** que el ESP escribe en el bus. La consigna va como un byte de temperatura; el modo y el ventilador, como códigos.

## Lo que queda por mapear

No tengo aún un mapa byte a byte completo y verificado de toda la trama. Lo honesto es decirlo: hay campos (algunos estados, contadores, flags) que todavía no están identificados del todo. Si tú los sacas mirando el `xye_raw`, abre un issue o un PR y lo incorporamos.

---

⬅️ Antes: [2) Configuración en ESPHome](02-configuracion-esphome.md) · ➡️ Siguiente: [4) Entidades y control](04-entidades-y-control.md)
