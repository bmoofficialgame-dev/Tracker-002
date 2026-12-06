# Fly Facility · PWA

Aplicación web progresiva para registrar y revisar vuelos desde el móvil o el escritorio. La interfaz existente se conserva y se completa con instalación, iconos y una caché offline.

## Funciones

- Seguimiento GPS en vivo y representación del recorrido sobre el mapa integrado.
- Panel de telemetría, historial/resumen del vuelo e informes exportables.
- Interfaz adaptable a teléfono, tableta y escritorio.
- Instalación como aplicación independiente y carga de la carcasa principal sin conexión tras la primera visita.

## Publicar en GitHub Pages

1. Crea un repositorio GitHub y sube **todo el contenido de esta carpeta** (incluido `index.html`, `icons/`, `.nojekyll` y el flujo de trabajo).
2. En GitHub, abre **Settings → Pages** y selecciona **GitHub Actions** como fuente de publicación.
3. Confirma el cambio en la rama predeterminada (`main` o `master`). El flujo `.github/workflows/pages.yml` publicará el sitio automáticamente.
4. Espera a que la acción **Deploy to GitHub Pages** termine y abre la URL mostrada en la configuración de Pages. La configuración PWA usa rutas relativas para admitir URLs del tipo `usuario.github.io/repositorio/`.

## Instalar en Chrome

1. Abre la URL publicada mediante HTTPS con Chrome y espera a que cargue.
2. Usa el botón **Instalar Fly Facility** que Chrome muestra en la barra de direcciones o el menú **⋮ → Instalar aplicación** / **Guardar y compartir → Instalar página como aplicación** (el texto depende del sistema y de la versión de Chrome).
3. Confirma la instalación. La aplicación aparecerá en el lanzador y se abrirá en modo independiente. En iPhone/iPad, abre en Safari y usa **Compartir → Añadir a pantalla de inicio**.

La primera carga debe completarse con conexión para almacenar la aplicación. La ubicación requiere permiso del usuario y un contexto seguro (HTTPS o `localhost`); GitHub Pages proporciona HTTPS. El GPS necesita señal/servicios del dispositivo. Los servicios externos no se almacenan en la caché offline.

## Desarrollo local

Sirve esta carpeta desde un servidor local (`localhost`); abrir `index.html` directamente como `file://` no permite registrar el service worker.

## Licencia

MIT. Consulta [`LICENSE`](LICENSE).
