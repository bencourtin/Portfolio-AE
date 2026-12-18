# Portafolio BI · Benjamin Courtin

Sitio estático (HTML + CSS, sin JavaScript ni build) con el portafolio de BI y los cinco casos de Valquén Foods S.A., empresa ficticia con datos sintéticos. Disponible en español (raíz) e inglés (`/en/`), con selector ES / EN en el menú.

## Estructura

| Archivo | Contenido |
|---|---|
| `index.html` | Inicio en 6 capas: inicio, problema, casos, cómo funciona, quién está detrás, conversemos |
| `caso-finanzas.html` | EERR ejecutivo |
| `caso-comercial.html` | Precio, volumen y mezcla |
| `caso-produccion.html` | Balance de masa y rendimiento |
| `caso-logistica.html` | Inventario y OTIF |
| `caso-personas.html` | Dotación, asistencia y remuneraciones |
| `demo.html` | Demo interactiva: período, real vs presupuesto, filtros por línea, especie y canal, y detalle por cliente |
| `en/` | Las mismas páginas en inglés |
| `404.html` | Página de error |
| `favicon.svg`, `og.png` | Ícono y vista previa para redes |
| `.nojekyll` | Evita que GitHub procese el sitio con Jekyll |

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub, por ejemplo `portafolio`.
   - Si lo llamas `<tu-usuario>.github.io`, el sitio queda en la raíz: `https://<tu-usuario>.github.io/`.
2. Sube todo el contenido de esta carpeta a la raíz del repositorio, incluida la carpeta `en/` y el archivo `.nojekyll`.
   - Desde la web: **Add file → Upload files**, arrastra todo y confirma.
   - Desde la terminal:
     ```bash
     git init && git add . && git commit -m "Portafolio BI"
     git branch -M main
     git remote add origin https://github.com/<tu-usuario>/portafolio.git
     git push -u origin main
     ```
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`, **Save**.
4. En uno o dos minutos el sitio queda en `https://<tu-usuario>.github.io/portafolio/` y la versión en inglés en `.../portafolio/en/`.

## Contacto en el sitio

- Correo: bencourtin.m@gmail.com
- LinkedIn: https://www.linkedin.com/in/bcourtin

Opcional: dominio propio. Crea un archivo `CNAME` con el dominio (por ejemplo `benjamincourtin.cl`) y configura el DNS según la guía de GitHub Pages.
