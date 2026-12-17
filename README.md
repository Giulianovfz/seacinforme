# Seacinforme

Generador de informes de aseguramiento de calidad de software.

## Sobre el proyecto

Seacinforme es una aplicación de escritorio gratuita que permite crear y gestionar la estructura de informes para el aseguramiento de calidad del desarrollo de software.

## Enlaces rápidos

- Ayuda/Documentación/Guías: https://github.com/Giulianovfz/seacinforme/wiki
- Descargar Incidentes de prueba: [https://github.com/Giulianovfz/seacinforme/blob/main/indicentes%20de%20prueba.xlsx](https://github.com/Giulianovfz/seacinforme/raw/refs/heads/main/indicentes%20de%20prueba.xlsx)
- Visualizar Datos de pruebas: https://github.com/Giulianovfz/seacinforme/blob/main/datos_de_prueba_seacinforme.md
- Descargar configuraciones de informes: [https://github.com/Giulianovfz/seacinforme/blob/main/configuraciones-de-informes](https://github.com/Giulianovfz/seacinforme/raw/refs/heads/main/configuraciones-de-informes)

## Videos de youtube fundamentación, explicación y creación de un informe con seacinforme

[![Crear informes de calidad con seacinforme](images/v0.2.0/crear_informe_con_seacinforme.jpg)](https://www.youtube.com/watch?v=xcP8mgoRm9c)


## Imagenes del informe y el programa Seacinforme

Ejemplos de imagenes del informe generado por el programa en HTML.

Ejemplo 1

![Informe de calidad versión 1](images/v0.2.0/informe_de_calidad_completo_v1.png)

Ejemplo 2

![Informe de calidad versión 2](images/v0.2.0/informe_de_calidad_completo_v2.png)

Imagen de inicio del programa Seacinforme.

![Seacinforme Inicio](images/v0.2.0/seacinforme_inicio.png)

Imagen de la sección encabezado.

![Seacinforme Encabezado](images/v0.2.0/seccion_encabezado.png)

Imagen de la sección descripción requerimiento.

![Seacinforme Descripción requerimiento](images/v0.2.0/seccion_descripcion.png)

Imagen de la sección figura.

![Seacinforme Figura](images/v0.2.0/seccion_figura.png)

Imagen de la sección incidentes.

![Seacinforme Incidentes](images/v0.2.0/seccion_incidentes.png)

Imagen de la sección consideraciones generales.

![Seacinforme Consideraciones generales](images/v0.2.0/seccion_consideraciones.png)

Imagen de la sección responsables.

![Seacinforme Responsables](images/v0.2.0/seccion_responsables.png)

Imagen de la sección solicitantes.

![Seacinforme Solicitantes](images/v0.2.0/seccion_solicitantes.png)

Imagen de la sección planificación y evidencia.

![Seacinforme Planificación y evidencia](images/v0.2.0/seccion_planificacion_evidencia.png)

Imagen de la sección generar informe.

![Seacinforme Generar informe](images/v0.2.0/seccion_generar.png)


## Características

1. Seacinforme
   1. Sobre el proyecto
   2. Enlaces rápidos
   3. Videos de youtube fundamentación, explicación y creación de un informe con seacinforme
   4. Imagenes del informe y el programa Seacinforme
   5. Características
   6. Requisitos del sistema
      1. Ubuntu Linux
      2. Windows
   7. Uso
   8. Estructura del proyecto
      1. Estructura Windows
      2. Estructura Ubuntu
   9. Licencia
   10. Atribuciones
       1. Bibliotecas principales
       2. Dependencias de empaquetado y construcción
       3. Dependencias de manejo de datos y documentos
       4. Dependencias de plataforma
       5. Componentes de tkinterweb
   11. Contacto

## Requisitos del sistema

### Ubuntu Linux
- Ubuntu 22.04 o superior

### Windows
- Windows 11 o superior


## Uso
```
╭────────────────────────────────────────────────────────────────────────────────────────╮
│                                                                                        │
│ 1. Abre la aplicación y configura los datos del informe.                               │
│ 2. Genera el informe en formato **HTML**.                                              │
│ 3. **Copiar código**: Copia el código HTML al portapapeles para pegarlo directamente   │
│    en un correo electrónico.                                                           │
│ 4. **Visualizar**: Abre el informe en tu navegador web para previsualizarlo antes de   │
│    enviarlo.                                                                           │
│                                                                                        │
╰────────────────────────────────────────────────────────────────────────────────────────╯
```
 ## Estructura del proyecto

### Estructura Windows
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                           ┃
┃  seacinforme-0.2.0/       ┃
┃  ├── README.md            ┃
┃  ├── LICENSE              ┃
┃  ├── LICENSE.es           ┃
┃  ├── ATTRIBUTIONS.md      ┃
┃  ├── ATTRIBUTIONS.es.md   ┃
┃  ├── seacinforme.exe      ┃
┃                           ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

### Estructura Ubuntu
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                ┃
┃  seacinforme-0.2.0/                            ┃
┃  ├── DEBIAN/                                   ┃
┃  │   ├── control                               ┃
┃  │   ├── postinst                              ┃
┃  │   ├── postrm                                ┃
┃  │   └── prerm                                 ┃
┃  └── usr/                                      ┃
┃      ├── bin/                                  ┃
┃      │   └── seacinforme-0.2.0                 ┃
┃      └── share/                                ┃
┃          ├── applications/                     ┃
┃          │   └── seacinforme.desktop           ┃
┃          ├── doc/                              ┃
┃          │   └── seacinforme/                  ┃
┃          │       ├── ATTRIBUTIONS.es.md        ┃
┃          │       ├── ATTRIBUTIONS.md           ┃
┃          │       └── README.md                 ┃
┃          ├── icons/                            ┃
┃          │   └── hicolor/                      ┃
┃          │       └── scalable/                 ┃
┃          │           └── apps/                 ┃
┃          │               └── seacinforme.svg   ┃    
┃          ├── licenses/                         ┃
┃          │   └── seacinforme/                  ┃
┃          │       ├── LICENSE                   ┃
┃          │       └── LICENSE.es                ┃
┃          └── metainfo/                         ┃
┃              └── seacinforme.app.data.xml      ┃
┃                                                ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

## Licencia

Este software es gratuito para uso personal y no comercial. El código fuente es propietario y cerrado. Consulta el archivo `LICENSE` para más detalles.

## Atribuciones

Este proyecto utiliza las siguientes bibliotecas de terceros. Consulta `ATTRIBUTIONS.md` para los detalles completos de cada licencia.

### Bibliotecas principales

- **Tkinter** — Licencia PSF (Biblioteca estándar de Python)
- **SQLite3** — Dominio Público / PSF (Biblioteca estándar de Python)
- **Jinja2** — BSD-3-Clause
- **Openpyxl** — MIT
- **tkinterweb** — MIT

### Dependencias de empaquetado y construcción

- **PyInstaller** — GPL-2.0-or-later (con excepción especial para empaquetado)
- **pyinstaller-hooks-contrib** — GPL-2.0-or-later / Apache-2.0
- **altgraph** — zlib
- **setuptools** — MIT / Apache-2.0
- **wheel** — MIT

### Dependencias de manejo de datos y documentos

- **MarkupSafe** — BSD-3-Clause
- **Markdown** — BSD-3-Clause
- **et_xmlfile** — Apache-2.0
- **packaging** — Apache-2.0 / BSD-2

### Dependencias de plataforma

- **pycairo** — LGPL-2.0 / MPL-1.1 (solo Linux)
- **PyGObject** — LGPL-2.1-or-later (solo Linux)
- **pefile** — MIT (solo Windows)
- **pywin32-ctypes** — Apache-2.0 (solo Windows)

### Componentes de tkinterweb

- **tkinterweb-tkhtml** — LGPL-2.1 / MIT
- **tkinterweb-tkhtml-extras** — MIT

## Contacto

- **Autor:** Giuliano Viacava Fernández
- **GitHub:** [giulianovfz](https://github.com/giulianovfz)

---

seacinforme-0.2.0 — Copyright (c) 2026 Giuliano Viacava Fernández