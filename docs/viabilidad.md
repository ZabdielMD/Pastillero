# Viabilidad de la solución

## Viabilidad técnica

- Todos los componentes son comunes, se consiguen en tiendas de electrónica locales y tienen librerías disponibles para Arduino.
- Existen prototipos similares documentados que demuestran que la solución es técnicamente realizable.
- El equipo cuenta con experiencia en Arduino, ESP32 y uso de multímetro.

## Viabilidad económica

| Componente | Cantidad | Precio unitario (MXN) | Subtotal (MXN) |
|---|---|---|---|
| LCD 16x2 con luz de fondo | 1 | 39.00 | 39.00 |
| Módulo I2C para LCD | 1 | 24.00 | 24.00 |
| Módulo reloj RTC DS3231 | 1 | 79.00 | 79.00 |
| Cable USB mini | 1 | 35.00 | 35.00 |
| Módulo USB/TTL | 1 | 65.00 | 65.00 |
| Sensor PIR | 1 | 37.00 | 37.00 |
| Módulo lector RFID RC522 | 1 | 49.00 | 49.00 |
| Tarjeta RFID 13.56 MHz | 1 | 9.50 | 9.50 |
| Módulo WiFi ESP8266 | 1 | 49.00 | 49.00 |
| ESP32-CAM con cámara OV2640 | 1 | 179.00 | 179.00 |
| Pila de 9 V | 1 | 22.50 | 22.50 |
| **Total** | | | **588.00** |

## Viabilidad operativa

- El paciente solo necesita escuchar la alarma, tomar la pastilla y confirmar con un botón.
- Los horarios se programan con botones y pantalla, sin computadora.
- El cuidador recibe las fotos en Telegram y consulta el registro en Google Sheets desde su celular.

## Tiempo

Ver el cronograma en la [metodología](metodologia.md#cronograma).

## Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Caída de voltaje al mover los servos que reinicia el Arduino | Alta | Alto | Alimentar los servos con una fuente de 5 V separada y unir las tierras |
| La ESP32-CAM se reinicia por los picos de corriente del WiFi | Media | Medio | Fuente de 5 V de al menos 2 A |
| La pastilla se atora en el mecanismo | Media | Alto | Probar con distintos tamaños de pastilla y ajustar el contenedor |
| Pérdida de la hora al cortarse la energía | Baja | Alto | RTC DS3231 con pila de respaldo y horarios guardados en EEPROM |
| El circuito de carga del módulo DS3231 daña una pila no recargable | Media | Bajo | Verificar el tipo de pila; si es CR2032, desactivar el circuito de carga |
| Falla de internet o de Telegram / Google | Media | Bajo | El dispensado no depende del WiFi |
| Se publica por error la contraseña del WiFi o el token del bot | Baja | Alto | Datos sensibles en `secrets.h`, que está en el `.gitignore` |

## Consumo de recursos

### Memoria

> _Por completar:_ copiar los valores que muestra el IDE de Arduino al compilar cada programa.

| Programa | Flash usada | RAM usada |
|---|---|---|
| Dispensador (Arduino UNO) | | |
| Evidencia (ESP32-CAM) | | |
| Registro (ESP8266) | | |

### Corriente

> _Por completar:_ medir con multímetro en serie con la alimentación.

| Subsistema | En reposo (mA) | En operación (mA) |
|---|---|---|
| Dispensador sin servos | | |
| Un servo moviéndose | | |
| ESP32-CAM enviando foto | | |
| ESP8266 + RC522 | | |
