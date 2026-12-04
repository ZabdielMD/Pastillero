# Metodología de diseño

Se sigue un **modelo incremental por subsistemas**: cada subsistema (dispensador, evidencia y registro) se diseña, programa y prueba por separado, y después se integran y se prueba el sistema completo.

```mermaid
flowchart LR
    A[Requisitos] --> B[Arquitectura] --> C[Componentes] --> D[Programación]
    D --> E[Integración] --> F[Pruebas] --> G[Ajustes] --> H[Documentación]
    G -. si una prueba falla .-> D
```

## Requisitos

- **Actividades:** observar la necesidad, delimitar el alcance y definir requisitos medibles.
- **Resultado:** [Definición del problema](problema.md).

## Arquitectura

- **Actividades:** dividir el sistema en subsistemas y definir cómo se comunican.
- **Resultado:** diagrama de bloques (ver [README](../README.md#arquitectura-general)).

| Subsistema | Microcontrolador | Función |
|---|---|---|
| Dispensador | Arduino UNO | Lleva la hora, guarda horarios, mueve los servos y activa la alarma |
| Evidencia | ESP32-CAM | Toma una foto y la envía a Telegram |
| Registro | ESP8266 (NodeMCU) | Lee tarjetas RFID y registra la toma en Google Sheets |

## Selección de componentes

- **Actividades:** elegir componentes que cumplan los requisitos con el menor costo.
- **Resultado:** [lista de materiales](../hardware/materiales.md) y tabla de conexiones.

### Tabla de conexiones

**Dispensador — Arduino UNO**

| Componente | Pin |
|---|---|
| Servomotor 1 / 2 / 3 | D9 / D10 / D11 |
| Botón "cambiar valor" | D2 |
| Botón "OK" | D3 |
| Botón "modo" | D4 |
| Buzzer | D5 |
| LCD I2C (SDA / SCL), dirección 0x27 | A4 / A5 |
| RTC DS3231 (SDA / SCL), dirección 0x68 | A4 / A5 (compartidos con la LCD) |

**Evidencia — ESP32-CAM**

| Componente | Pin |
|---|---|
| Sensor PIR (salida) | GPIO13 |
| LED flash | GPIO4 |

**Registro — ESP8266 NodeMCU**

| Lector RC522 | Pin |
|---|---|
| RST | D3 |
| SDA (SS) | D4 |
| SCK | D5 |
| MISO | D6 |
| MOSI | D7 |
| 3.3V / GND | 3V3 / GND |

## Programación

- **Actividades:** programar y probar cada subsistema de forma independiente.
- **Resultado:** código en [`firmware/`](../firmware) y [`cloud/`](../cloud).

## Integración

- **Actividades:** montar los subsistemas en un solo prototipo y conectar el Arduino con la ESP32-CAM.
- **Resultado:** prototipo funcionando completo.

## Pruebas

- **Actividades:** verificar cada requisito con una prueba medible.
- **Resultado:** [Pruebas](pruebas.md).

## Ajustes

- **Actividades:** corregir las fallas encontradas en las pruebas y repetirlas.

## Documentación

- **Actividades:** mantener actualizado este repositorio con fotos, diagramas y resultados.

## Mejoras respecto al proyecto original

| Problema en el proyecto original | Mejora propuesta |
|---|---|
| La cámara no se entera de cuándo se suelta una pastilla; solo reacciona al sensor PIR | Una salida del Arduino avisa a la ESP32-CAM (con divisor de voltaje, porque la ESP32 trabaja a 3.3 V) |
| Las alarmas se ejecutan una sola vez y hay que reprogramarlas | Alarmas que se repiten todos los días |
| El menú permite 5 alarmas pero solo se revisan 3 | Limitar el menú a 3 alarmas, una por servomotor |
| Error al apagar la alarma: `EEPROM.write(addrActive, 0)` escribe en una dirección incorrecta | Corregir la dirección de memoria |
| Falta el código del ESP8266 con RFID | Escribirlo desde cero |
| El código usa un RTC DS1302 (librería `virtuabotixRTC`) | Usar el DS3231 comprado, con la librería `RTClib`, conectado por I2C junto con la LCD |
| Los servos y la ESP32-CAM se alimentan con pilas de 9 V | Fuente de 5 V y al menos 2 A, con tierra común |

> _Por completar:_ el equipo decide cuáles de estas mejoras se implementan.

## Cronograma

| Semana | Actividad | Responsable |
|---|---|---|
| _Por completar_ | Requisitos y arquitectura | |
| | Compra de componentes | |
| | Programación del dispensador | |
| | Programación de la cámara | |
| | Programación del RFID | |
| | Integración | |
| | Pruebas y ajustes | |
| | Documentación final | |
