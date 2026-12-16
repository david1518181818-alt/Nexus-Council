# NEXUS COUNCIL 🌌

Prototipo web instalable para Android, con seis perfiles, chat local, memoria compartida en el dispositivo, ronda demostrativa del consejo y funciones de dictado/lectura cuando el navegador las admite.

## Incluye en esta versión
- ESPACE como asistente principal y modo individual.
- ATLAS, ECHO, TITAN, SAGE y NOVA.
- Sexto espacio «EL CORAZÓN», cuyo nombre definitivo queda pendiente de elección del usuario.
- Conversaciones locales separadas por personaje.
- Memoria compartida guardada en el dispositivo.
- Ronda de opiniones demostrativas iniciada manualmente por el usuario.
- Dictado con SpeechRecognition si el navegador lo soporta.
- Lectura de respuestas con SpeechSynthesis si está disponible.
- Diseño adaptable a pantallas Android y caché PWA básica.

## Límites importantes
No está conectada a modelos de IA reales: las respuestas y la ronda son guiones demostrativos, no agentes autónomos. El dictado y la lectura usan capacidades del navegador y no son voces exclusivas de cada personaje. La memoria permanece en este dispositivo y no se sincroniza. No abre otras aplicaciones, no ve la pantalla, no llama ni envía mensajes. Para IA real se necesita un backend seguro; nunca guardar claves API en el código público. El control del teléfono requerirá una aplicación Android nativa, permisos y confirmación antes de acciones.

## Probar
Publica el repositorio con GitHub Pages o sirve los archivos desde un servidor HTTPS. En Android, abre la página en Chrome y usa «Añadir a pantalla de inicio» cuando esté disponible.
