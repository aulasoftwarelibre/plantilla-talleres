# Plantilla de talleres

<div align="center">
    <img width="200" src="/docs/images/logoasl.png" alt="Aula Software Libre de la UCO">
</div>

<div align="center">

![built by developers](https://img.shields.io/badge/built%20by-developers%20%3C%2F%3E-orange.svg?longCache=true&style=for-the-badge) ![made with zensical](https://img.shields.io/badge/made%20with-zensical-green.svg?longCache=true&style=for-the-badge) ![uses git](https://img.shields.io/badge/uses-git-blue.svg?longCache=true&style=for-the-badge)

</div>

## Instalación

Esta plantilla se puede usar para documentar los talleres y actividades del [Aula de Software Libre de la Universidad de Córdoba](https://www.uco.es/aulasoftwarelibre).

Simplemente usa el botón [Use this template](https://github.com/aulasoftwarelibre/plantilla-talleres/generate) en vez de clonar el repositorio desde Github.

Una vez creado el repositorio siga las siguientes instrucciónes para configurar el entorno: 

1. Clonar el repositorio en tu equipo local introduciendo el siguiente comando en la consola:

        git clone https://github.com/tu-nombre-de-usuario/nombre-del-repositorio-creado

1. Accede a la carpeta desde la consola:

        cd nombre-del-repositorio-creado/

1. Instala [mise](https://mise.jdx.dev/getting-started.html), que gestiona las versiones de Python y [uv](https://docs.astral.sh/uv/):

        curl https://mise.run | sh

1. Instala las herramientas:

        mise trust
        mise install

1. Levantamos el "servidor" de [Zensical](https://zensical.org) para ver los cambios en tiempo real:

        mise run serve

Tras esto recibiras una salida por consola con una ip a tu localhost similar esta:

    Serving on http://127.0.0.1:8000/tu-nombre-de-usuario/nombre-del-repositorio-creado/

Simplemente pulsa Crtl y haz click y te redireccionará al curso. Ahora solo tienes que modificar los ficheros .md haciendo uso del lenguaje markdown.

## Uso

Edita el fichero mkdocs.yml. Especialmente las secciones de información al inicio, `user` y `repo` de `pymdownx.magiclink` y navegación al final.

Tareas disponibles:

- `mise run serve`: sirve la documentación en local.
- `mise run build`: genera el sitio en `site/`.
- `mise run deploy`: publica en GitHub Pages. GitHub Actions lo ejecuta en cada push a `main` o `master`.

## Licencia

El material está publicado con licencia [Atribución-NoComercial 4.0 Internacional (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.es)
