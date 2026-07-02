# Códigos de la placa de control del fancoil

> Chuleta de los códigos que puede mostrar la placa del fancoil Kosner (protocolo Midea). Las descripciones están **puestas con mis palabras** a partir de lo que trae el esquema del fabricante; para el detalle fino, tira del manual oficial del equipo. El asterisco `*` que ves en la placa significa que ese código tiene **subcódigos** para distintos fallos.

## Averías (fault)

| Código | Qué significa |
|---|---|
| **b3** | Error de bomba de agua / interruptor de nivel de agua |
| **C41** | Fallo de comunicación: placa principal ↔ módulo del ventilador |
| **C51** | Fallo de comunicación: placa principal ↔ mando cableado |
| **C61** | Fallo de comunicación: placa principal ↔ placa de extensión |
| **C7** | Fallo de comunicación con la placa de extensión (subcódigo) |
| **E3** | Error del sensor del mando / panel |
| **J** | Error del ventilador / módulo del ventilador |
| **P7** | Fallo de EEPROM |
| **U1** | Error de ajuste de código (dial / DIP switch) |
| **P0** | Fuera del rango de funcionamiento |

## Avisos (que no son avería)

| Código | Qué significa |
|---|---|
| **d6** | Apagado remoto (remote off) |

## Siglas que aparecen en la placa

| Sigla | Qué es |
|---|---|
| **CS‑SW** | Interruptor de nivel de agua |
| **FM** | Motor del ventilador (DC) |
| **Anion** | Módulo de esterilización por iones |
| **T1** | Temperatura ambiente |
| **T2A / T2B** | Temperatura de tubería |
| **HEAT** | Resistencia eléctrica de apoyo |
| **ON/OFF** | Encendido/apagado remoto |

## Presión estática (DIP `SW8`)

Con el DIP `SW8` de la placa ajustas la presión estática. Las opciones son **12 Pa (por defecto)**, **12 Pa**, **30 Pa** y **50 Pa**, según cómo dejes los interruptores.

Y un apunte de las válvulas: en instalación de **2 tubos** hay una sola válvula (V1) para frío y calor; en **4 tubos**, V1 es la de frío y V2 la de calor.
