# SmartPill — Dispensador de pastillas inteligente

> Proyecto de la materia **Embedded Systems 2026** — ESCOM, IPN.

SmartPill es un dispensador automático que entrega el medicamento correcto a la hora programada, avisa al paciente con una alarma y deja evidencia (foto y registro) de cada toma para que un familiar o cuidador pueda dar seguimiento a distancia.

## Documentación

| Documento | Contenido |
|---|---|
| [Definición del problema](docs/problema.md) | Necesidad, afectados, delimitación y requisitos medibles |
| [Justificación del sistema embebido](docs/justificacion.md) | Por qué la solución requiere un sistema embebido |
| [Metodología de diseño](docs/metodologia.md) | Etapas de diseño, arquitectura, conexiones y cronograma |
| [Viabilidad](docs/viabilidad.md) | Viabilidad técnica, económica y operativa, riesgos y consumo de recursos |
| [Pruebas](docs/pruebas.md) | Pruebas que verifican cada requisito |
| [Materiales](hardware/materiales.md) | Lista de componentes |

## Arquitectura general

```mermaid
flowchart LR
    subgraph D[Dispensador - Arduino UNO]
        RTC[RTC DS1302] --> UNO((Arduino UNO))
        BTN[Botones] --> UNO
        UNO --> SRV[3 servomotores]
        UNO --> LCD[LCD 16x2 I2C]
        UNO --> BZ[Buzzer]
    end
    subgraph C[Evidencia - ESP32-CAM]
        PIR[Sensor PIR] --> CAM((ESP32-CAM))
    end
    subgraph R[Registro - ESP8266]
        RFID[Lector RC522] --> ESP((ESP8266))
    end
    CAM -- WiFi --> TG[Bot de Telegram]
    ESP -- WiFi --> GS[Google Sheets]
    UNO -. señal de dispensado .-> CAM
```

> La línea punteada es una mejora propuesta respecto al proyecto original: que el Arduino avise a la ESP32-CAM cuando suelta una pastilla.

## Estructura del repositorio

```
smartpill/
├── README.md
├── docs/            Documentación del proyecto
│   └── img/         Fotos y capturas
├── hardware/        Diagramas de conexión y lista de materiales
├── firmware/        Código de cada microcontrolador
│   ├── dispensador_uno/
│   ├── camara_esp32cam/
│   └── rfid_esp8266/
└── cloud/           Script de Google Apps Script
```

## Cómo empezar

1. Clonar el repositorio.
2. En `firmware/camara_esp32cam/` y `firmware/rfid_esp8266/`, copiar `secrets.example.h` como `secrets.h` y escribir ahí la red WiFi y los tokens.
3. `secrets.h` está en el `.gitignore`: **nunca se sube al repositorio**.

## Equipo

| Integrante | Rol |
|---|---|
| Zabdiel Monjaraz Domínguez | Repositorio y documentación |
| _Por completar_ | _Por completar_ |
| _Por completar_ | _Por completar_ |

## Créditos

Este proyecto se basa en [SmartPill - Dispensador de pastillas inteligente](https://github.com/DanielChaparro82/SmartPill-Dispensador-de-pastillas-inteligente), de Eduardo Daniel Chaparro Salazar, Ali Yasmin Zagal Hernández y Pedro Luis Romero Gómez. Las mejoras que hicimos sobre la versión original se describen en la [metodología](docs/metodologia.md).
