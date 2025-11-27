# Blog Técnico - Tablas Hash

Repositorio de ejemplo para un Blog Técnico sobre Tablas Hash. Contiene una página estática (HTML/CSS/JS) con tres artículos iniciales que cubren los requisitos de la actividad.

Estructura del proyecto:

- `index.html` - Página principal del blog con enlaces a los artículos.
- `style.css` - Estilos del sitio.
- `script.js` - Interactividad ligera (animaciones y navegación).
- `articles/` - Carpeta con los tres artículos:
  - `post1-introduccion.html`
  - `post2-colisiones.html`
  - `post3-operaciones.html`

Cómo ver el sitio localmente

Opción A — Usar Python (si está instalado):

```powershell
# Desde la raíz del proyecto
python -m http.server 8000
# Luego abrir en el navegador: http://localhost:8000
```

Opción B — Usar Node (si tienes npm):

```powershell
# Instalar http-server si no está instalado
npm install -g http-server
# Servir el sitio
http-server -p 8000
# Abrir: http://localhost:8000
```

Opción C — Abrir `index.html` directamente en el navegador (limitado: rutas relativas y algunas APIs pueden comportarse distinto).

Siguientes pasos sugeridos

- Añadir más entradas (ej.: funciones hash avanzadas, pruebas de rendimiento, aplicaciones reales).
- Agregar imágenes o diagramas más complejos y optimizados.
- Desplegar en GitHub Pages si quieres publicar el blog públicamente.

Si quieres, puedo:
- Crear un archivo `index.html` alternativo con más navegación o un sidebar.
- Agregar scripts de ejemplo en JavaScript que implementen una tabla hash simple para probar.
- Preparar el despliegue a GitHub Pages y hacer el `git` commit + push por ti.

---

Autor: Estudiante de Estructuras de Datos
