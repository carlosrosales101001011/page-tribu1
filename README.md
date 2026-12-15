# TRIBU1 — Centro de Entrenamiento

Versión del sitio con el logo vectorial integrado en HTML, responsive y sin dependencias en tiempo de ejecución.

## Abrir
Abre index.html directamente en tu navegador. styles.css ya está incluido.

## Editar SCSS
Con Node.js instalado, ejecuta:

    npm install
    npm run build:css

Para recompilar cada vez que cambies styles.scss:

    npm run watch:css

- index.html: estructura y logo SVG integrado.
- styles.scss: estilos fuente y variables de marca.
- styles.css: estilos listos para el navegador.
- script.js: menú móvil y formulario de contacto mediante WhatsApp.
- assets/: fotografías de la portada y la sección del método.

El formulario abre una conversación en WhatsApp; no guarda datos ni reserva citas automáticamente.
