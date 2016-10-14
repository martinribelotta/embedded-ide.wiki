# Instalación del driver USB para la placa EDU-CIAA-NXP

Debido a que openocd usa un metodo de acceso especial a la interfaz de programación del FTDI, debe instalarse un driver especial para poder usarla en win32/64.

Para esto, se provee de una utilidad grafica creada por VisualGDB llamada UsbDriverTools.

Esta utilidad, permite cambiar los drivers por defecto del FTDI a los requeridos por openOCD.

## Modo de uso.

1. Conecte la placa EDU-CIAA-NXP a través del conector miniUSB marcado como DEBUG
2. Ejecuta la utilidad que se encuentra en <Directorio de instsalación>\oocd\drivers\UsbDriverTool.exe, donde <Directorio de instalación es usualmente `C:\Program Files` o `C:\Program Files (x86)` en sistemas de 64 bits)
3. En la ventana de la utilidad, seleccionar el dispositivo `USB Serial Converter A` con VID/PID=0403/6010
4. Con el botón derecho, seleccionar la opción ''Install WinUSB'' tal como se muestra en la siguiente imagen:
![WinUSB installer](https://raw.githubusercontent.com/martinribelotta/embedded-ide-builder/master/docs/UsbDriverTools-01.png)
5. Si el driver esta correctamente instalado, la interfaz USB debe mostrarse como en la siguiente figura, junto al mensaje ''USB Serial Converter A (WinUSB)''
![WinUSB instaled](https://raw.githubusercontent.com/martinribelotta/embedded-ide-builder/master/docs/UsbDriverTools-02.png)

