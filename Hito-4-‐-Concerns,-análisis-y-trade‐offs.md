# Concern 1


## análisis 

## trade-off

# Concern 2: Seguridad y Privacidad 
Garantizar la confidencialidad de las imágenes con información sensible y privada del usuario (liquidación de sueldo, cédulas de identidad, etc..) y evitar algún acceso no autorizado, filtración de información o alteración de datos.  
## análisis 
Actualmente los archivos los recibe en el backend para el procesamiento del OCR, ahora debemos de cifrar y depurar estos archivos de los directorios locales.

Debemos asegurarnos de mitigar el riesgo y dar soporte seguro para la HU.2 y HU.4 (captura digital y carpeta digital, respectivamente). Se requiere verificar que el backend destruya los archivos temporales inmediatamente después de que el ocr extraiga los datos. 
## trade-off
Se mitigan mayoritariamente las brechas de datos y logramos alta protección de información.

A su vez, cargamos más el procesamiento debido a las operaciones de cifrado y descifrado, lo que incrementa levemente la latencia en las respuestas de nuestra API.

# Concern 3

## análisis 

## trade-off

