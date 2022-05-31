La pantalla escogida corresponde a la TFT ILI9341.

* Interfaz de comunicación: SPI
* Formato de imagen: RAW (565) de 16 bit

La librería a usar se encuentra en este [link](https://github.com/rdagger/micropython-ili9341). Deben borrarse las carpetas sketchup y utils, y los archivos .gitattributes, .gitignore, LICENSE, README.md, pwn_search.py, touch_keyboard.py y urequests2.py. De la carpeta de imágenes se pueden borrar las que se deseen, con el fin de liberar espacio en el microcontrolador.

El IDE usado es Thonny. Deben cargarse todos los archivos de la carpeta descargada anteriormente en la ESP. Para eso, desde Thonny abrir la carpeta, seleccionar todos archivos, click derecho y darle "Upload to :/". En el IDE debe haberse seleccionado la opción Micropython ESP32.

## Pines seleccionados para la prueba con el DevKit de la ESP32:

  Display a ESP32
* VCC a 3.3 V
* GND a GND
* CS a GPIO5
* RESET a GPIO19
* D/C a GPIO4
* SDI a GPIO23
* SCK a GPIO18
* LED a VCC

Pueden probarse todos los demos incluídos en los archivos de la carpeta (archivos .py). En todos, deben cambiarse los números de los pines según los escogidos en las líneas.

```python
spi = SPI(1, baudrate=10000000, sck=Pin(18), mosi=Pin(23))
display = Display(spi, dc=Pin(4), cs=Pin(5), rst=Pin(19))
```

El resto puede ejecutarse normalmente. 

Se probaron varios demos. En todos se evidenció que no se iluminaba toda la pantalla, pues una porción quedaba sin escribirse, y las imágenes se cortaban. Se probó, entonces, un demo simple de escritura de texto:

```python
from time import sleep
from ili9341 import Display, color565
from machine import Pin, SPI
from xglcd_font import XglcdFont


spi = SPI(1, baudrate=10000000, sck=Pin(18), mosi=Pin(23))
display = Display(spi, dc=Pin(4), cs=Pin(5), rst=Pin(19))
broadway = XglcdFont('fonts/Broadway17x15.c', 17, 15)
    
display.clear(color565(204, 53, 94)) # color de fondo en RGB de 24 bits
display.draw_text(55, 90, 'Hola', broadway, color565(255, 255, 255), color565(204, 53, 94))# x, y, texto, fuente, color de letra, color de fondo de letra
display.draw_text(110, 120, 'que', broadway, color565(255, 255, 255), color565(204, 53, 94))
display.draw_text(75, 150, 'mas', broadway, color565(255, 255, 255), color565(204, 53, 94))
    
sleep(20)
display.cleanup()
```

Se comprobó que la información se escribía horizontalmente y no vertical, por lo que aparecía cortado. Se arregló accediendo a la librería, que corresponde al archivo ili4391.py, y cambiando el parámetro de rotación de 0 a 90, en las líneas 91-92:

```python
def __init__(self, spi, cs, dc, rst,
                 width=240, height=320, rotation=90):
```

Esto solucionó el problema. La siguiente imagen evidencia el resultado.


<img src="https://user-images.githubusercontent.com/42346349/164872622-c5fa36a0-f8b5-4465-9cf4-8531b538376d.jpeg" width="300">