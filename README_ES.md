# J.A.R.V.I.S. Android 2.1 — interfaz integrada

Este proyecto integra la interfaz HTML J.A.R.V.I.S. 2.0 dentro de una aplicación Android mediante un WebView interno (no abre Chrome como aplicación separada).

## Incluye
- Interfaz visual futurista integrada como `app/src/main/assets/index.html`.
- Reconocimiento de voz nativo de Android mediante `SpeechRecognizer`.
- Respuesta hablada mediante `TextToSpeech` en español de México.
- Conversación local y almacenamiento local del navegador integrado.

## Limitaciones
Esta versión todavía no conecta un modelo de IA remoto ni un modelo local, no escucha permanentemente y no controla otras aplicaciones. El reconocimiento de voz de Android puede requerir el servicio de reconocimiento instalado/configurado en el teléfono y conexión de red, según el dispositivo.

## Compilación
Requiere JDK 17 y Gradle 8.9; ejecutar `gradle assembleDebug`.
