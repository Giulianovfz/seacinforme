# Configuraciones de informes

Colección de configuraciones de colores y textos para los informes de Seacinforme.

## Estructura

- `configuraciones-json/`: archivos `.json` que se importan en Seacinforme.
- `imagenes-ejemplos/`: vista previa del informe con cada configuración aplicada.
  Son solo ejemplos visuales; no se importan en la aplicación.

## Cómo usar

1. Mira las imágenes en `imagenes-ejemplos/` y elige el estilo que prefieras.
2. Importa en Seacinforme el archivo `.json` con el mismo nombre desde
   `configuraciones-json/`.

## Campos de color (`colores_informe`)

En cada configuración, `colores_informe` define los colores del informe y
`texto_informe` los textos de secciones, botones, columnas y pie de página.

En la tabla, `x` indica que el campo admite ese formato y `-` que no:

- Campos con `x` en HEX y en linear-gradient: admiten color HEX (`#RRGGBB`) o
  una función CSS `linear-gradient(...)`.
- Campos con `x` en HEX y `-` en linear-gradient: admiten únicamente color HEX.

| Campo | HEX | linear-gradient |
| --- | :---: | :---: |
| `bg_titulo_div` | x | x |
| `bg_progreso` | x | x |
| `bg_rechazado` | x | x |
| `bg_aprobado` | x | x |
| `bg_titulo_tabla` | x | x |
| `bg_botones` | x | x |
| `bg_gradiente` | x | x |
| `bg_informe` | x | - |
| `fg_titulo_div` | x | - |
| `bg_div_seccion` | x | - |
| `fg_subtitulo_div` | x | - |
| `fg_vineta` | x | - |
| `fg_texto` | x | - |
| `fg_progreso` | x | - |
| `fg_rechazado` | x | - |
| `fg_aprobado` | x | - |
| `fg_pie_figura` | x | - |
| `fg_titulo_tabla` | x | - |
| `bordes_titulo_tabla` | x | - |
| `bordes_tabla` | x | - |
| `fg_botones` | x | - |
| `bordes_botones` | x | - |
| `fg_pie_pagina` | x | - |

Ejemplo de `linear-gradient`:

```css
linear-gradient(45deg, #131316, #52525B, #2B2B30)
```
