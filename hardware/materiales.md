# Lista de materiales

La columna **Origen** indica si el componente se compró para el proyecto o si ya lo tenía el equipo. Los precios están en [viabilidad](../docs/viabilidad.md#viabilidad-económica).

## Dispensador

| Componente | Cantidad | Origen |
|---|---|---|
| Arduino UNO + cable USB A/B | 1 | Ya se tenía |
| LCD 16x2 con luz de fondo | 1 | Comprado |
| Módulo I2C para LCD | 1 | Comprado |
| Módulo reloj RTC DS3231 | 1 | Comprado |
| Servomotor SG90 (9 g) | 3 | Ya se tenía |
| Push buttons | 3 | Ya se tenía |
| Buzzer | 1 | Ya se tenía |
| Pila de 9 V | 1 | Comprado |
| Protoboard y jumpers | — | Ya se tenía |

> En el proyecto original se usaba un RTC DS1302. Nosotros usamos un **DS3231**, que es más preciso y se conecta por I2C a los mismos pines que la LCD.

## Evidencia

| Componente | Cantidad | Origen |
|---|---|---|
| ESP32-CAM con cámara OV2640 | 1 | Comprado |
| Módulo USB/TTL (para programar la ESP32-CAM) | 1 | Comprado |
| Cable USB mini | 1 | Comprado |
| Sensor de movimiento PIR | 1 | Comprado |
| Protoboard y jumpers | — | Ya se tenía |

## Registro

| Componente | Cantidad | Origen |
|---|---|---|
| Módulo WiFi (por confirmar: NodeMCU ESP8266) | 1 | Comprado |
| Módulo lector RFID RC522 | 1 | Comprado |
| Tarjeta RFID 13.56 MHz | 1 | Comprado |
| Buzzer | 1 | Ya se tenía |
| Protoboard y jumpers | — | Ya se tenía |

> Se necesita una tarjeta RFID por medicamento (3 en total). Falta confirmar cuántas tarjetas o llaveros incluía el lector RC522.

## Pendiente de conseguir

| Componente | Cantidad | Motivo |
|---|---|---|
| Fuente de 5 V, al menos 2 A | 1 | Alimentar servos y ESP32-CAM sin reinicios |
| Tarjetas RFID adicionales | Según se necesite | Completar una por medicamento |
| Material para el contenedor | — | Estructura del dispensador |

## Software

- Arduino IDE
- Telegram (bot creado con @BotFather)
- Google Sheets + Apps Script

Los diagramas de conexión van en [`diagramas/`](diagramas).
