# Marcus para Omarchy — documentación

[English](README.md) | Español

> **Este repositorio es solo documentación.** Describe la arquitectura, las decisiones de configuración y las lecciones de un asistente de voz local para [Omarchy](https://omarchy.org) (un escritorio Arch Linux). El código fuente, los prompts, la personalidad, las muestras de voz y cualquier credencial **no** se incluyen.

## Qué es

Marcus es un asistente de voz que corre como daemon de usuario en un escritorio Omarchy. Mantienes una tecla, hablas, y:

1. graba tu voz,
2. la transcribe **en local**,
3. envía el texto a un "cerebro" de lenguaje (Claude),
4. responde en voz alta con una voz de síntesis local o edge,
5. opcionalmente ejecuta un catálogo pequeño y cerrado de acciones de escritorio, bajo una política de seguridad estricta.

Muestra su estado como un pequeño "orbe" en la barra de estado y se puede manejar con pulsar-para-hablar o con una palabra de activación opcional.

## Por qué

- **Voz sin micrófono en la nube.** La captura, la detección de actividad de voz, el reconocimiento y la síntesis corren en la máquina. La única llamada de red obligatoria es al cerebro; las voces en la nube son opcionales.
- **Útil, pero sin imprudencias.** Un asistente de voz que puede tocar el escritorio tiene que ser aburrido con lo irreversible. Cada acción se clasifica en un nivel de riesgo antes de poder ejecutarse.
- **Diseñado para revertirse.** La instalación es un dry-run por defecto, copia cada fichero que reemplaza y tiene un desinstalador equivalente.
- **Observable.** Cada decisión queda en un registro de auditoría solo de adición.

## Arquitectura

```mermaid
flowchart LR
    subgraph Entrada
        KEY[Pulsar para hablar<br/>atajo de Hyprland]
        WAKE[Palabra de activación<br/>opcional, apagada por defecto]
        MIC[Captura de micrófono<br/>buffer en anillo + VAD]
    end

    subgraph Daemon [daemon marcus-voice]
        STT[Pasarela STT<br/>Moonshine · Whisper · Parakeet]
        BRAIN[Cerebro<br/>Claude + catálogo de herramientas]
        POLICY[Política N0–N3<br/>+ segunda validación]
        EXEC[Ejecutor<br/>copias previas, dry-run]
        TTS[TTS<br/>Piper · edge-tts · Kokoro]
        STATE[(status.json<br/>esquema v=1)]
        AUDIT[(audit.jsonl<br/>solo adición)]
    end

    ORB[Orbe en la barra<br/>lee status.json]

    KEY --> MIC
    WAKE --> MIC
    MIC --> STT --> BRAIN --> POLICY
    POLICY -- permitido --> EXEC
    POLICY -- confirmar / bloquear --> TTS
    EXEC --> TTS
    BRAIN --> TTS
    Daemon --> AUDIT
    Daemon --> STATE --> ORB
```

El daemon es un único proceso Python con costuras claras entre etapas. Cada etapa tiene una implementación falsa, así que todo el flujo se puede probar sin micrófono, altavoces ni red.

## Stack

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white)
![Omarchy](https://img.shields.io/badge/escritorio-Omarchy%20%2F%20Hyprland-1793D1)
![Licencia](https://img.shields.io/badge/docs-AGPL--3.0-blue)

| Área | Opciones en uso | Notas |
|---|---|---|
| Captura y VAD | Captura con PipeWire, buffer en anillo, VAD por energía + endpointer | Corre en CPU |
| Voz a texto | Moonshine (por defecto), faster-whisper, whisper.cpp, Parakeet vía sherpa-onnx | Cadena con reserva y reglas de prioridad |
| Palabra de activación | openWakeWord, detector estilo LiveKit, palabra verificada por STT | Desactivada por defecto |
| Cerebro | Claude, con un catálogo cerrado de herramientas | Sin acceso a shell, sin sudo |
| Texto a voz | Piper (local), edge-tts, Kokoro | Streaming por frases e interrupción |
| Estado y auditoría | `status.json` (esquema v1), `audit.jsonl` | Lo leen el orbe y las personas |
| Integración con el escritorio | Atajos de Hyprland, widget de barra, entradas del menú Omarchy | Instalado con un script reversible |

## Funcionalidades

- **Pulsar para hablar** desde un atajo de Hyprland. Mantienes para hablar, sueltas para enviar.
- **Interrupción.** Una tecla de parada cancela el turno actual, incluida la voz en curso.
- **Dos modos de audio.** `normal` acepta pulsar para hablar; `game` cierra el micrófono salvo pulsar para hablar, para que un juego o una llamada tengan prioridad.
- **Orbe de estado.** Muestra los estados inactivo, escuchando, pensando, hablando y error a partir de `status.json`.
- **Palabra de activación opcional**, con su propio atajo para encenderla y apagarla.
- **Alternar panel** para mostrar u ocultar la conversación.
- **Catálogo cerrado de acciones.** Solo pueden ejecutarse acciones predeclaradas; nunca se ofrece shell libre al modelo.

## Política de seguridad

Cada acción que propone el cerebro se clasifica en uno de cuatro niveles antes de poder ejecutarse.

| Nivel | Significado | Comportamiento |
|---|---|---|
| **N0** | Solo lectura (estado, hora, información) | Se ejecuta directamente |
| **N1** | Cambio reversible, por ejemplo una ventana o un ajuste que se puede deshacer | Solo tras pulsar para hablar, y el cambio se copia antes |
| **N2** | Sensible o difícil de deshacer | Exige una frase de confirmación hablada, válida para un solo uso |
| **N3** | Irreversible o fuera de política (borrados, escalada de privilegios, exportación de datos) | **Bloqueado.** Nunca se ejecuta y siempre se registra |

Reglas adicionales que dan forma al diseño:

- **Catálogo, no shell.** El modelo elige entre acciones con nombre y argumentos tipados. Los argumentos se validan antes de que los vea la política.
- **Segunda validación.** La acción se revalida justo antes de ejecutarse, así que una confirmación caducada no se puede reutilizar.
- **Copias antes de escribir.** Cualquier fichero que cambie el ejecutor se copia primero.
- **Modo dry-run.** El instalador y el ejecutor pueden previsualizar qué cambiarían sin escribir nada.
- **Auditar todo.** Las decisiones permitidas, confirmadas, bloqueadas y fallidas quedan en el registro de auditoría solo de adición.

## Decisiones de configuración

Estas son las restricciones alrededor de las que se diseñó el sistema. Se documentan porque explican buena parte de los compromisos.

- **Sin API de voz de pago por defecto.** La voz a texto y el texto a voz corren en local; las voces en la nube son opcionales y seleccionables.
- **Sin generación de texto local.** El modelo que escribe las respuestas es el cerebro, no un LLM local, para dejar libre la memoria de la GPU.
- **Los juegos van primero.** Nada usa la GPU mientras hay un juego en marcha. En ese caso, la voz corre en CPU o en la nube.
- **Los secretos quedan fuera del repositorio.** Las claves de API vienen del entorno o de un fichero con permisos restringidos fuera del árbol del proyecto. Nunca se imprimen ni se escriben en logs.
- **Todo es reversible.** El instalador escribe wrappers y unidades como ficheros planos, copia lo que reemplaza, y el desinstalador lo revierte.

## Tests

- La suite es `pytest`, y los tests son deterministas. No necesitan micrófono, altavoces ni red.
- Los tests que sí necesitan hardware o red están marcados como `live` y se saltan por defecto.
- Cada etapa tiene tests contra backends falsos, además de tests de política (clasificación, segunda validación, confirmación de un solo uso, bloqueo de N3) y del ejecutor (dry-run, copia previa, reversión).
- Última ejecución registrada en el cierre del MVP (2026-12-12): **302 superados, 4 omitidos** en unos 7 segundos, en un entorno virtual de Python 3.12 creado con `uv` a partir de los ficheros de requisitos por área.

Para ejecutarla:

```bash
uv venv .venv
uv pip install -r requirements/core.txt -r requirements/brain.txt -r requirements/stt.txt \
  -r requirements/tts.txt -r requirements/wake.txt -r requirements/ui.txt pytest pytest-asyncio
.venv/bin/pytest
```

## Capturas

Todavía no se publica ninguna captura. El orbe de la barra mide pocos píxeles con el tamaño de barra por defecto, así que una captura del escritorio completo no lo muestra con claridad. Está previsto publicar una captura limpia del orbe en cada estado.

## Lecciones aprendidas

- **Primero las costuras, después las funciones.** Los backends falsos de STT, TTS y palabra de activación permitieron probar casi todo el flujo antes de tocar hardware.
- **Medir antes de conectar.** Una compuerta de palabra de activación que parecía prometedora en simulación tenía un recall del 0 % con modelos de voz reales, así que no se integró. El test que lo demostró es la razón para mantenerla fuera.
- **Un fichero de estado vale más que un socket para una barra.** El orbe lee un JSON pequeño y versionado. Es fácil de depurar y sobrevive a reinicios del daemon.
- **La confirmación debe ser de un solo uso.** Un "sí" reutilizable se convierte en un permiso permanente.
- **Dry-run primero para cambios del sistema.** Instalar en un escritorio en uso es un diff que se lee, no un comando en el que se confía a ciegas.

## Estado

El MVP se cerró el 2026-12-12. El daemon, pulsar para hablar, STT, cerebro, TTS, niveles de política, registro de auditoría e instalador reversible funcionan. La palabra de activación está implementada pero desactivada, porque su evaluación con voz real sigue pendiente. Las preguntas abiertas se siguen en las notas de diseño.

## Origen y configuración en esta máquina

- El desarrollo empezó el 2026-12-12 como varias áreas de trabajo en paralelo (core, audio, STT, TTS, palabra de activación, cerebro, UI, despliegue), cada una con su fichero de requisitos.
- El informe de cierre del MVP y la lista de aceptación son la referencia de lo hecho y lo pendiente.
- Todo lo de este repositorio es documentación escrita por el propietario. No se reproduce código de terceros. El software de terceros se menciona por nombre y conserva su propia licencia.

## Software de terceros

Marcus usa componentes de código abierto (Moonshine, Whisper y faster-whisper, Piper, Kokoro, openWakeWord, sherpa-onnx, entre otros), cada uno con su licencia. Su código no está incluido aquí. La API de Claude es un servicio comercial con sus propias condiciones.

## Licencia

La documentación de este repositorio se publica bajo la [GNU Affero General Public License v3.0](LICENSE). Los componentes de terceros mantienen sus propias licencias.
