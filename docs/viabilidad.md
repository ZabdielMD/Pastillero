# Viabilidad de la solución

## Viabilidad técnica

- El proyecto se basa en un prototipo que ya fue construido y probado por sus autores originales.
- Todos los componentes son comunes, tienen librerías disponibles para Arduino y documentación abundante.
- El equipo cuenta con experiencia en Arduino, ESP32 y uso de multímetro.

## Viabilidad económica

> _Por completar:_ precios reales de la tienda donde se compren los componentes.

| Componente | Cantidad | Precio unitario (MXN) | Subtotal (MXN) |
|---|---|---|---|
| Arduino UNO | 1 | | |
| LCD 16x2 con módulo I2C | 1 | | |
| RTC DS1302 | 1 | | |
| Servomotor SG90 (9 g) | 3 | | |
| Push buttons | 3 | | |
| Buzzer | 2 | | |
| ESP32-CAM | 1 | | |
| Convertidor USB-Serial FT232RL | 1 | | |
| Sensor PIR | 1 | | |
| Lector RFID RC522 + tarjetas | 1 | | |
| ESP8266 NodeMCU | 1 | | |
| Fuente de 5 V, 2 A | 1 | | |
| Protoboards y jumpers | — | | |
| Material del contenedor | — | | |
| **Total** | | | |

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
| No existe el código del RFID en el proyecto base | Alta | Medio | Reservar tiempo para escribirlo desde cero |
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
