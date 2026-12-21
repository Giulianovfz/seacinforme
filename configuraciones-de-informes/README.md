# Configuraciones de informes

Colección de configuraciones de colores y textos para los informes de Seacinforme.

## Estructura

- `configuraciones-json/`: archivos `.json` que se importan en Seacinforme.
- `imagenes-ejemplos/`: vista previa del informe con cada configuración aplicada.
  Son solo ejemplos visuales; no se importan en la aplicación.
- `esquema-textos-informe.png`: diagrama en blanco y negro que señala con flechas
  las claves de `texto_informe` sobre el esqueleto limpio del informe.
- `esquema-colores-informe.png`: diagrama en blanco y negro que señala con flechas
  las claves de `colores_informe` agrupadas por zona.
- `esquema-completo-informe.png`: mapa general con el esqueleto del informe al
  centro, todas las claves de `colores_informe` a la izquierda y todas las de
  `texto_informe` a la derecha.

## Cómo usar

1. Mira las imágenes en `imagenes-ejemplos/` y elige el estilo que prefieras.
2. Importa en Seacinforme el archivo `.json` con el mismo nombre desde
   `configuraciones-json/`.

Para identificar visualmente a qué parte del informe corresponde cada clave,
consulta los diagramas:

- [esquema-textos-informe.png](esquema-textos-informe.png)
- [esquema-colores-informe.png](esquema-colores-informe.png)
- [esquema-completo-informe.png](esquema-completo-informe.png)

### Mapa completo del informe

![Mapa completo de claves del informe](esquema-completo-informe.png)

## Campos de color (`colores_informe`)

En cada configuración, `colores_informe` define los colores del informe y
`texto_informe` los textos de secciones, botones, columnas y pie de página.

En la tabla, `✅` indica que el campo admite ese formato y `❌` que no:

- Campos con `✅` en HEX y en linear-gradient: admiten color HEX (`#RRGGBB`) o
  una función CSS `linear-gradient(...)`.
- Campos con `✅` en HEX y `❌` en linear-gradient: admiten únicamente color HEX.

| Campo                 | HEX | linear-gradient |
| --------------------- | :-: | :-------------: |
| `bg_titulo_div`       | ✅  |       ✅        |
| `bg_progreso`         | ✅  |       ✅        |
| `bg_rechazado`        | ✅  |       ✅        |
| `bg_aprobado`         | ✅  |       ✅        |
| `bg_titulo_tabla`     | ✅  |       ✅        |
| `bg_botones`          | ✅  |       ✅        |
| `bg_gradiente`        | ✅  |       ✅        |
| `bg_informe`          | ✅  |       ❌        |
| `fg_titulo_div`       | ✅  |       ❌        |
| `bg_div_seccion`      | ✅  |       ❌        |
| `fg_subtitulo_div`    | ✅  |       ❌        |
| `fg_vineta`           | ✅  |       ❌        |
| `fg_texto`            | ✅  |       ❌        |
| `fg_progreso`         | ✅  |       ❌        |
| `fg_rechazado`        | ✅  |       ❌        |
| `fg_aprobado`         | ✅  |       ❌        |
| `fg_pie_figura`       | ✅  |       ❌        |
| `fg_titulo_tabla`     | ✅  |       ❌        |
| `bordes_titulo_tabla` | ✅  |       ❌        |
| `bordes_tabla`        | ✅  |       ❌        |
| `fg_botones`          | ✅  |       ❌        |
| `bordes_botones`      | ✅  |       ❌        |
| `fg_pie_pagina`       | ✅  |       ❌        |

Ejemplo de `linear-gradient`:

```css
linear-gradient(45deg, #131316, #52525B, #2B2B30)
```
