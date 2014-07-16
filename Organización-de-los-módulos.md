El siguiente documento describe cual debería ser la estructura de los repositorios para soportar los módulos.

    [nombre repositorio]
    + addons    [directorio donde se encuentra el addon o los addons relacionados]
    ++ [nombre addon]
    + scripts   [directorio donde se encuentran scripts que actualizan datos o administran el repositorio]
    + README.md [Readme en formato Markdown]
    + AUTHORS   [Listado de autores, ver formato más adelante]
    + LICENSE   [Licencia GPL]

El nombre del repositorio debe ser caracteres alfanuméricos del inglés en minúsculas [a-z0-9] y solo pueden contener el símbolo menos [-] para separar palabras. La expresión regular que los valida es:

    ^[a-z][a-z0-9-]*$

Los nombres de los addons tienen la misma estructura que el nombre del repositorio, pero en ves de tener el caracter [-] para separar palabras, se usa el caracter [_]. La expresión regular que los valida es: 

    ^[a-z][a-z0-9_]*$

