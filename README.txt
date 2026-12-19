# JARVIS para iPhone — primera versión

## Qué incluye
- Interfaz futurista azul/negro adaptable a iPhone.
- Chat de demostración (respuestas locales, no es todavía un modelo de IA).
- Síntesis de voz en español mediante las voces disponibles en el dispositivo.
- Intento de reconocimiento de voz del navegador, si Safari lo admite.
- Archivos PWA y caché básica para instalación como acceso en pantalla de inicio.

## Importante
Esta versión NO está conectada a OpenJarvis ni a un modelo de IA real. No contiene claves API y no envía tus mensajes a ningún servidor. No pongas claves secretas dentro de `index.html`.

## Cómo publicarla desde iPhone
1. Descomprime `jarvis_iphone.zip` en la app Archivos.
2. Sube la carpeta a un servicio de alojamiento estático que permita publicar sitios HTTPS (por ejemplo, GitHub Pages mediante su flujo web, o un servicio de hosting estático).
3. Publica la carpeta manteniendo juntos `index.html`, `manifest.webmanifest`, `sw.js` e `icon.svg`.
4. Abre la URL HTTPS publicada en Safari.
5. Pulsa Compartir → Añadir a pantalla de inicio → Añadir.

La instalación PWA requiere HTTPS (excepto localhost). El soporte de funciones de voz depende de la versión de iOS/Safari. Si el micrófono no funciona, usa el dictado del teclado del iPhone.

## Cómo conectar IA real más adelante
Arquitectura recomendada:
iPhone (PWA) → servidor HTTPS propio → proveedor/modelo de IA u OpenJarvis.

El servidor debe guardar las claves API y validar las peticiones. No conectes el navegador directamente a un servicio con una clave secreta. OpenJarvis necesita un entorno de ejecución compatible; el iPhone por sí solo no ejecuta su instalador bash.
