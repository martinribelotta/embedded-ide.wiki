# Uso de Embedded-IDE

En esta sección se cubre el uso básico del IDE

Este tutorial esta basado en el paquete instalable que se puede descargar desde [mi dropbox (archivo EXE de 85MB)](https://dl.dropboxusercontent.com/content_link/NTTKh8h0Xe5KlWOSkYoLGwyZzC9nQrYW2bsOAWNqqieT90WgsguUl67j3raIqUgP/file?dl=1)

## Principio de operación

Embedded-IDE se basa enteramente en la utilidad gnu-make y otros programas de linea de comandos como diff, patch, ctags y clang (estos dos ultimos opcionales)

El programa es, en si, un editor multipestañas con un explorador de directorios y una utilidad que escanea el Makefile en el directorio del proyecto y muestra todos los objetivos posibles.

Esto permite escribir proyectos desde un archivo Makefile plano haciendo uso de las utilidades unix mas comunes mientras mantiene un buen nivel de integración en una interfaz minimalista e intuitiva.

## Pantalla principal

![Main Window](https://raw.githubusercontent.com/martinribelotta/embedded-ide/master/docs/images/main-window-0001.png)

