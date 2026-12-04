# Justificación del sistema embebido

SmartPill es un sistema embebido porque es un dispositivo dedicado a una sola tarea, que interactúa con el mundo físico, debe cumplir horarios exactos y funciona de forma continua con recursos limitados y bajo costo.

## Características del sistema embebido aplicadas al problema

| Característica | Cómo se aplica en SmartPill | Requisito relacionado |
|---|---|---|
| Operación dedicada | Cada microcontrolador hace una sola función: dispensar, tomar evidencia o registrar | RF-01, RF-05, RF-06 |
| Respuesta en tiempo real | El RTC lleva la hora exacta y el servo se activa en el minuto programado | RF-01 |
| Interacción con el mundo físico | Servomotores (actuadores), botones, sensor PIR y lector RFID (sensores) | RF-01, RF-04, RF-06 |
| Recursos limitados | El Arduino UNO tiene 2 KB de RAM y 32 KB de memoria flash, suficientes para la tarea | RNF-03 |
| Bajo consumo | Puede funcionar todo el día con una fuente pequeña | RNF-02 |
| Bajo costo | Componentes comunes y económicos | RNF-03 |
| Confiabilidad y autonomía | Funciona sin computadora ni internet; los horarios se guardan en EEPROM | RNF-01, RNF-04 |
| Conectividad | La ESP32-CAM y el ESP8266 envían evidencias y registros por WiFi | RF-05, RF-06 |

## Comparación con otras alternativas

| Alternativa | Por qué no resuelve el problema |
|---|---|
| Alarma en el celular | Solo recuerda; no entrega la pastilla correcta ni deja evidencia de que se tomó |
| Pastillero semanal común | No avisa, no controla la hora y no informa al cuidador |
| Computadora o Raspberry Pi | Mayor costo y consumo, tarda en arrancar y su sistema operativo es más propenso a fallas; su capacidad está sobrada para la tarea |

## Por qué se usan tres microcontroladores

El sistema se divide en tres subsistemas, cada uno con su propio microcontrolador:

| Placa | Microcontrolador | Función |
|---|---|---|
| Arduino UNO | ATmega328P | Dispensador: lleva la hora, guarda los horarios, mueve los servomotores, muestra la información en la LCD y activa la alarma |
| ESP32-CAM | ESP32 | Evidencia: toma una foto al detectar movimiento y la envía por WiFi a Telegram |
| NodeMCU | ESP8266 | Registro: lee las tarjetas RFID y guarda fecha, hora y medicamento en Google Sheets |

Las razones de esta división son:

- **El dispensado no depende de internet.** La función crítica (entregar la pastilla a tiempo) corre en el Arduino UNO, que no usa WiFi. Si falla la red, el paciente sigue recibiendo su medicamento; solo se pierden temporalmente las fotos o el registro.
- **Cada microcontrolador se usa en lo que hace mejor.** El ATmega328P es simple y confiable para tareas de tiempo real; el ESP32 tiene la potencia y la memoria necesarias para manejar la cámara; el ESP8266 es económico y suficiente para enviar datos por WiFi.
- **Desarrollo y pruebas en paralelo.** Cada subsistema se programa y se prueba por separado antes de integrarlo, lo que facilita encontrar fallas y repartir el trabajo en el equipo.
- **Una falla no detiene todo el sistema.** Si uno de los subsistemas se reinicia o falla, los otros dos siguen funcionando.
