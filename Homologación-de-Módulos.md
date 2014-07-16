# Homologación de Módulos

Para que un módulo pueda ser considerado homologado por la Otra localización, debe considerarse los siguientes puntos de evaluación.

## Condiciones de los repositorios

Deben estar catalogados con los siguientes tags.

* Homologado. el módulo cumple con todos los requisitos de este documento.
* Migrado. el módulo fue recientemente migrado de otro repositorio y no fue evaluado.
* Draft. el módulo recién está escribiendose. No es funcional o no tiene ningún test automático implementado.
* Alpha. el módulo es funcional pero hay test automáticos que no se están cumpliendo.
* Beta. el módulo es funcional y se cumplen con todos los test automáticos desarrollados.
* Estable. el módulo es funcional, cumple con todos los test automáticos y fue probado en ambiente de producción.
* Abandonado. el módulo no tiene responsable de soporte y mantenimiento.

## Estructura de directorios del repositorio

    [nombre repositorio]
    + addons    [directorio donde se encuentra el addon o los addons relacionados]
    ++ [ directorio con el nombre del addon]
    +++ data    [ directorio con los datos del módulo: vistas, workflow, etc... ]
    +++ wizard  [ directorio con los códigos para wizards ]
    +++ i18n    [ directorio con traducciones (.po) ]
    +++ tests   [ directorio con los tests funcionales ]
    + scripts   [ directorio donde se encuentran scripts que actualizan datos o administran el repositorio ]
    + design    [ información del diseño del módulo ]
    + README.md [Readme en formato Markdown]
    + AUTHORS   [Listado de autores, ver formato más adelante]
    + LICENSE   [Licencia GPL]
    + .gitignore [Filtro de archivos a no tener en cuenta al realizar commit]

El nombre del repositorio debe ser caracteres alfanuméricos del inglés en minúsculas [a-z0-9] y solo pueden contener el símbolo menos [-] para separar palabras. La expresión regular que los valida es:

    ^[a-z][a-z0-9-]*$

Los nombres de los addons tienen la misma estructura que el nombre del repositorio, pero en ves de tener el caracter [-] para separar palabras, se usa el caracter [_]. La expresión regular que los valida es: 

    ^[a-z][a-z0-9_]*$

## Contenido de los archivos fuentes

Los archivos fuente python deben tener como cabecera el siguiente texto:

    # -*- coding: utf-8 -*-
    ##############################################################################
    #
    # Copyright (C) 2014 Otra localización argentina de Odoo.
    # http://odoo-l10n-ar.github.io/
    #
    # This program is free software: you can redistribute it and/or modify
    # it under the terms of the GNU General Public License as published by
    # the Free Software Foundation, either version 3 of the License, or
    # (at your option) any later version.
    #
    # This program is distributed in the hope that it will be useful,
    # but WITHOUT ANY WARRANTY; without even the implied warranty of
    # MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    # GNU General Public License for more details.
    #
    # You should have received a copy of the GNU General Public License
    # along with this program. If not, see <http://www.gnu.org/licenses/>.
    #
    ##############################################################################

y el pie de página tiene que tener:

    # vim:expandtab:smartindent:tabstop=4:softtabstop=4:shiftwidth=4:

Los archivos de fuente .xml tienen que tener en la cabecera:

    <?xml version="1.0" encoding="utf-8"?>
    <!--
     Copyright (C), 2014 Otra localización argentina de Odoo.
     http://odoo-l10n-ar.github.io/

     This program is free software: you can redistribute it and/or modify
     it under the terms of the GNU General Public License as published by
     the Free Software Foundation, either version 3 of the License, or
     (at your option) any later version.
    
     This program is distributed in the hope that it will be useful,
     but WITHOUT ANY WARRANTY; without even the implied warranty of
     MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
     GNU General Public License for more details.
    
     You should have received a copy of the GNU General Public License
     along with this program. If not, see <http://www.gnu.org/licenses/>.
    -->

y como pie de página:

    <!-- vim:expandtab:smartindent:tabstop=4:softtabstop=4:shiftwidth=4
         -->

Para los archivos .yml (YAML) no se definió aún una cabecera y pie de página.

## Formato de la lista de autores

La lista de autores debe tener el siguiente formato:

    # -*- coding: utf-8 -*-
    ##############################################################################
    #
    # Copyright (C) 2014 Otra localización argentina de Odoo.
    # http://odoo-l10n-ar.github.io
    #
    # This program is free software: you can redistribute it and/or modify
    # it under the terms of the GNU General Public License as published by
    # the Free Software Foundation, either version 3 of the License, or
    # (at your option) any later version.
    #
    # This program is distributed in the hope that it will be useful,
    # but WITHOUT ANY WARRANTY; without even the implied warranty of
    # MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    # GNU General Public License for more details.
    #
    # You should have received a copy of the GNU General Public License
    # along with this program. If not, see <http://www.gnu.org/licenses/>.
    #
    ##############################################################################

    [ AUTORES ]

    # vim:expandtab:smartindent:tabstop=4:softtabstop=4:shiftwidth=4:

Los autores van a ser listados en forma alfabética y deben ser todos los que aparezcan en la lista:

    https://github.com/odoo-l10n-ar/[nombre repositorio]/graphs/contributors

O deberían haber, históricamente, haber realizado un commit en el código.
