# Pruebas

Cada prueba verifica un requisito de la [definición del problema](problema.md). La evidencia (foto, video o captura) se guarda en [`docs/img/`](img).

| Requisito | Procedimiento | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|
| RF-01 | Programar una alarma y medir con un cronómetro cuándo se mueve el servo | Diferencia ≤ 1 minuto | | |
| RF-02 | Programar una alarma distinta para cada compartimento | Cada servo suelta solo su medicamento | | |
| RF-03 | Configurar fecha, hora y alarmas solo con los botones | Configuración completa sin computadora | | |
| RF-04 | Esperar a que llegue la hora de una alarma | El buzzer suena hasta que se presiona el botón | | |
| RF-05 | Acercarse al dispensador y medir cuánto tarda la foto en llegar | Foto en Telegram en ≤ 10 s | | |
| RF-06 | Escanear cada tarjeta RFID | Nueva fila en Google Sheets con fecha, hora y medicamento | | |
| RNF-01 | Programar alarmas, desconectar la energía y volver a conectar | Horarios y hora se conservan | | |
| RNF-02 | Dejar el sistema encendido 24 horas con varias alarmas | Sin reinicios y todas las alarmas se ejecutan | | |
| RNF-04 | Apagar el WiFi y esperar una alarma | El dispensado y la alarma funcionan igual | | |
