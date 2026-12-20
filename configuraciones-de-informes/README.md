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

<table>
  <thead>
    <tr>
      <th rowspan="2">Colores</th>
      <th colspan="2">Valores de color</th>
    </tr>
    <tr>
      <th>HEX</th>
      <th>linear-gradient</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>bg_titulo_div</code></td><td>x</td><td>x</td></tr>
    <tr><td><code>bg_progreso</code></td><td>x</td><td>x</td></tr>
    <tr><td><code>bg_rechazado</code></td><td>x</td><td>x</td></tr>
    <tr><td><code>bg_aprobado</code></td><td>x</td><td>x</td></tr>
    <tr><td><code>bg_titulo_tabla</code></td><td>x</td><td>x</td></tr>
    <tr><td><code>bg_botones</code></td><td>x</td><td>x</td></tr>
    <tr><td><code>bg_gradiente</code></td><td>x</td><td>x</td></tr>
    <tr><td><code>bg_informe</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_titulo_div</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>bg_div_seccion</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_subtitulo_div</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_vineta</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_texto</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_progreso</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_rechazado</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_aprobado</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_pie_figura</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_titulo_tabla</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>bordes_titulo_tabla</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>bordes_tabla</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_botones</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>bordes_botones</code></td><td>x</td><td>-</td></tr>
    <tr><td><code>fg_pie_pagina</code></td><td>x</td><td>-</td></tr>
  </tbody>
</table>

Ejemplo de `linear-gradient`:

```css
linear-gradient(45deg, #131316, #52525B, #2B2B30)
```
