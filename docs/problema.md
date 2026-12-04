# Definición del problema

## Necesidad observada

En nuestro entorno observamos que hay personas que no llevan un buen control de sus medicamentos o que tienden a olvidar tomarlos. Cuando un tratamiento incluye varias pastillas a distintas horas del día, es común saltarse una dosis, tomarla tarde o no recordar si ya se tomó.

## Problema

Las personas que deben tomar varios medicamentos a horas fijas, especialmente adultos mayores o personas con problemas de memoria, suelen olvidar dosis, tomarlas a destiempo o tomar dos veces la misma. Quien las cuida no siempre puede estar presente para verificarlo y no tiene forma de saber si la dosis realmente se tomó.

## A quién afecta

| Afectado | Cómo le afecta |
|---|---|
| Paciente | Olvidos, dosis dobles o a destiempo que reducen la efectividad del tratamiento o ponen en riesgo su salud |
| Familiar o cuidador | Necesita estar presente o llamar para confirmar cada toma |
| Médico | No tiene datos confiables de si el tratamiento se siguió |

## Delimitación

**Dentro del alcance**
- Un solo paciente, uso en casa.
- Hasta 3 medicamentos distintos (un compartimento por medicamento).
- Pastillas o cápsulas sólidas de tamaño similar.
- Aviso y evidencia a un solo chat de Telegram.

**Fuera del alcance**
- Medicamentos líquidos o inyectables.
- Varios pacientes en el mismo dispositivo.
- Ajuste de dosis o recomendaciones médicas: el sistema solo sigue los horarios que se le programan.

## Requisitos

> Propuesta inicial: los valores deben validarse con el equipo.

### Funcionales

| ID | Requisito | Criterio de medición |
|---|---|---|
| RF-01 | Dispensar automáticamente una dosis a la hora programada | Diferencia ≤ 1 minuto respecto a la hora programada |
| RF-02 | Manejar 3 medicamentos distintos | 3 compartimentos independientes, uno por servomotor |
| RF-03 | Programar los horarios desde el propio dispositivo | Configurable con botones y pantalla, sin computadora |
| RF-04 | Alertar al paciente cuando es hora de su dosis | El buzzer suena hasta que el paciente confirma con un botón |
| RF-05 | Generar evidencia fotográfica cuando la persona se acerca al dispensador | La foto llega a Telegram en ≤ 10 segundos |
| RF-06 | Registrar cada toma | Fecha, hora y medicamento quedan en Google Sheets en cada escaneo RFID |

### No funcionales

| ID | Requisito | Criterio de medición |
|---|---|---|
| RNF-01 | Conservar los horarios si se corta la energía | Horarios guardados en EEPROM y hora mantenida por el RTC con su pila |
| RNF-02 | Operación continua | ≥ 24 horas funcionando sin reinicios |
| RNF-03 | Costo accesible | Costo total ≤ $700 MXN (ver [viabilidad](viabilidad.md)) |
| RNF-04 | Funcionamiento sin internet | El dispensado y la alarma funcionan aunque no haya WiFi |
