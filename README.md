# Proyecto | Bazar del Runa

Proyecto académico que compara cuatro versiones de la página de inicio de **Bazar del Runa**, una tienda ficticia de artesanía peruana: CSS propio, Bootstrap 5, Tailwind CSS y Materialize.

## Estructura

```text
Grupo4_Proyecto/
├── README.md
├── 1_css_propio/
│   ├── index.html
│   ├── css/
│   │   └── estilo.css
│   ├── fonts/
│   ├── img/
│   └── capturas/
├── 2_bootstrap/
│   └── bootstrap.html
├── 3_tailwind/
│   └── tailwind.html
└── 4_materialize/
    └── materialize.html
```

## Contenido de las versiones

Las cuatro páginas comparten navegación, bienvenida, presentación del negocio, galería de productos, formulario de suscripción y pie de página. Cada una presenta estos elementos con una tecnología distinta:

- **CSS propio:** hoja de estilos externa, tipografía local, fallbacks de color, prefijos de compatibilidad y galería adaptable con Flexbox y Grid.
- **Bootstrap 5:** componentes de navegación, tarjetas, formulario y alerta, además del sistema de rejilla.
- **Tailwind CSS:** estilos mediante clases de utilidad y breakpoints responsivos.
- **Materialize:** rejilla responsive, tarjetas para nueve productos y componentes interactivos, como el menú lateral, los modales y un carrito demostrativo. También incluye formularios demostrativos de ingreso, registro y suscripción.

## ¿Cómo revisar el proyecto?

1. Abre en un navegador el archivo HTML de la versión que deseas revisar:
   - CSS propio: `1_css_propio/index.html`
   - Bootstrap: `2_bootstrap/bootstrap.html`
   - Tailwind CSS: `3_tailwind/tailwind.html`
   - Materialize: `4_materialize/materialize.html`
2. Reduce el ancho de la ventana para observar la adaptación de la galería y la navegación.

> [!Note]
> Las versiones de Bootstrap, Tailwind CSS y Materialize cargan sus frameworks desde CDN y requieren conexión a internet. La versión con CSS propio utiliza recursos locales. Los formularios son demostrativos y no envían información a un servidor.

## Recursos y convenciones

- Las imágenes compartidas por las páginas están en `1_css_propio/img/`.
- La hoja de estilos y las fuentes de la versión propia están en `1_css_propio/css/` y `1_css_propio/fonts/`.
- Las capturas disponibles se guardan en `1_css_propio/capturas/`.
- Se conserva una carpeta independiente por tecnología para facilitar su revisión y comparación.

## Integrantes

| Integrante | Usuario de GitHub |
| ---------- | ----------------- |
| Yeira | MushuIsHere |
| Evelyn | smilyng7 |
| Pilar | Pilxr02 |
| David | - |
| Piero | - |
