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

> _Por completar:_ explicar la decisión del equipo. Ejemplo: separar en subsistemas permite que el dispensado no dependa del WiFi (si falla internet, el paciente sigue recibiendo su pastilla) y que cada integrante desarrolle y pruebe su parte por separado.
