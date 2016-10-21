# Configuración

Podemos ajustar los parámetros de configuración del programa desde la barra de herramientas usando la opción "Configure"

![](https://raw.githubusercontent.com/martinribelotta/embedded-ide-builder/master/docs/Config-toolbar.png) 

Ante lo cual aparecerá el siguiente cuadro de diálogos:

![](https://raw.githubusercontent.com/martinribelotta/embedded-ide-builder/master/docs/Config1.png)

En la primer solapa ''Editor'' podemos ajustar las opciones del editor de código ya sea el tipo de letra, el esquema del resaltado de sintaxis o el tabulado.

En la segunda solapa tenemos los ajustes finos del IDE:

![](https://raw.githubusercontent.com/martinribelotta/embedded-ide-builder/master/docs/Config2.png)

Donde podemos encontrar las siguientes opciones:

 - **Default project path**: Es el directorio donde se crearan por defecto los proyectos al hacer "New Project''. Por defecto, este se encuentra en `C:\User\<nombre del usuario>\.embedded-ide\projects` en windows mientras que en linux están en `$HOME/.embedded-ide/projects`
 - **Project template path**: Directorio donde se guardan los templates de proyectos.
 - **Remote template URL**: Sitio desde donde se obtiene la lista de templates.
 - **Additional PATHs**: Directorios de busqueda de binarios adicionales. Esta opción permite agregar rutas adicionales sin modificar la configuración global del sistema. Es util para agregar compiladores y/o herramientas instaladas externamente.

## Templates

