# Concern 1: Confiabilidad y Exactitud en la extracción automática de datos
Extraer automáticamente debe de ser confiable y lo suficientemente exacta para evitar el uso de corrección manual
## análisis 
El OCR ya está implementado en el backend, y permite extraer datos básicos a partir de imágenes.

Aún se debe de reforzar la compatibilidad de formatos y complementar el proceso con el desarrollo de la HU.3
## trade-off
Mayor velocidad y comodidad para el cliente

Riesgo de lecturas erróneas dado a mala iluminacion, imagen borrosa o datos incompletos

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


