# Seacinforme

Generador de informes de aseguramiento de calidad de software.

Imagen del informe generado por el programa en HTML.

![Informe de calidad](seacinforme.wiki/images/informe_de_calidad.png)

Imagen de inicio del programa Seacinforme.

![Seacinforme Inicio](seacinforme.wiki/images/seacinforme_inicio.png)

Imagen de la sección encabezado.

![Seacinforme Encabezado](seacinforme.wiki/images/encabezado/seccion_encabezado.png)

Imagen de la sección descripción requerimiento.

![Seacinforme Descripción requerimiento](seacinforme.wiki/images/descripcion%20requerimiento/seccion_descripcion.png)

Imagen de la sección figura.

![Seacinforme Figura](seacinforme.wiki/images/figura/seccion_figura.png)

Imagen de la sección incidentes.

![Seacinforme Incidentes](seacinforme.wiki/images/incidentes/seccion_incidentes.png)

Imagen de la sección consideraciones generales.

![Seacinforme Consideraciones generales](seacinforme.wiki/images/consideraciones%20generales/seccion_consideraciones.png)

Imagen de la sección responsables.

![Seacinforme Responsables](seacinforme.wiki/images/responsables/seccion_responsables.png)

Imagen de la sección solicitantes.

![Seacinforme Solicitantes](seacinforme.wiki/images/solicitantes/seccion_solicitantes.png)

Imagen de la sección planificación y evidencia.

![Seacinforme Planificación y evidencia](seacinforme.wiki/images/planificacion%20y%20evidencia/seccion_planificacion_evidencia.png)

Imagen de la sección generar informe.

![Seacinforme Generar informe](seacinforme.wiki/images/generar%20informe/seccion_generar.png)


## Sobre el proyecto

Seacinforme es una aplicación de escritorio gratuita que permite crear y gestionar la estructura de informes para el aseguramiento de calidad del desarrollo de software.

## Enlaces rápidos

- Ayuda/Documentación/Guías: https://github.com/Giulianovfz/seacinforme/wiki
- Descargar Incidentes de prueba: [https://github.com/Giulianovfz/seacinforme/blob/main/indicentes%20de%20prueba.xlsx](https://github.com/Giulianovfz/seacinforme/raw/refs/heads/main/indicentes%20de%20prueba.xlsx)
- Visualizar Datos de pruebas: https://github.com/Giulianovfz/seacinforme/blob/main/datos_de_prueba_seacinforme.md

## Características

- Generación de informes de calidad de software en HTML
- Copia de código HTML al portapapeles para correos
- Vista previa en navegador web
- Interfaz gráfica con Tkinter
- Selección de fecha con calendario desplegable
- Color dinámico en el informe según el estado del requerimiento
- Inserción de una o más figuras con enlace y pie
- Importación de incidentes desde .xlsx usando plantilla exportable
- Asistente de formato para descripción y consideraciones generales
- Base de datos integrada para registro de responsables y solicitantes
- Gestión de enlaces de planificación y evidencia

## Requisitos del sistema

### Ubuntu Linux
- Ubuntu 22.04 o superior

### Windows
- Windows 11 o superior


## Uso
```
╭─────────────────────────────────────────────────────────────────────────────────────────╮
│                                                                                         │
│ 1. Abre la aplicación y configura los datos del informe.                                │
│ 2. Genera el informe en formato **HTML**.                                               │
│ 3. **Copiar código**: Copia el código HTML al portapapeles para pegarlo directamente    │
│    en un correo electrónico.                                                            │
│ 4. **Visualizar**: Abre el informe en tu navegador web para previsualizarlo antes de    │
│    enviarlo.                                                                            │
│                                                                                         │
╰─────────────────────────────────────────────────────────────────────────────────────────╯
```
 ## Estructura del proyecto

### Estructura Windows
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                              ┃
┃    seacinforme-0.1.0/        ┃
┃    ├── README.md             ┃
┃    ├── LICENSE               ┃
┃    ├── LICENSE.es            ┃
┃    ├── ATTRIBUTIONS.md       ┃
┃    ├── ATTRIBUTIONS.es.md    ┃
┃    ├── seacinforme.exe       ┃
┃                              ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

### Estructura Ubuntu
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                   ┃
┃    seacinforme-0.1.0/                             ┃
┃    ├── DEBIAN/                                    ┃
┃    │   ├── control                                ┃
┃    │   ├── postinst                               ┃
┃    │   ├── postrm                                 ┃
┃    │   └── prerm                                  ┃
┃    └── usr/                                       ┃
┃        ├── bin/                                   ┃
┃        │   └── seacinforme-0.1.0                  ┃
┃        └── share/                                 ┃
┃            ├── applications/                      ┃
┃            │   └── seacinforme.desktop            ┃
┃            ├── doc/                               ┃
┃            │   └── seacinforme/                   ┃
┃            │       ├── ATTRIBUTIONS.es.md         ┃
┃            │       ├── ATTRIBUTIONS.md            ┃
┃            │       └── README.md                  ┃
┃            ├── icons/                             ┃
┃            │   └── hicolor/                       ┃
┃            │       └── scalable/                  ┃
┃            │           └── apps/                  ┃
┃            │               └── seacinforme.svg    ┃    
┃            ├── licenses/                          ┃
┃            │   └── seacinforme/                   ┃
┃            │       ├── LICENSE                    ┃
┃            │       └── LICENSE.es                 ┃
┃            └── metainfo/                          ┃
┃                └── seacinforme.app.data.xml       ┃
┃                                                   ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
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

Seacinforme 0.1.0 — Copyright (c) 2026 Giuliano Viacava Fernández