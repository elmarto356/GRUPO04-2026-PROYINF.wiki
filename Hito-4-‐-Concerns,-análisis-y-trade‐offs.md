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

# Concern 3: modificabilidad y flexibilidad en las reglas de negocio del credito
Garantizar que el sistema sea altamente adaptable a los constantes cambios en las políticas comerciales del banco (como variaciones en los plazos máximos, topes de endeudamiento o nuevas restricciones de aprobación), permitiendo que se actualicen estas reglas de negocio de forma rápida, aislada y sin riesgo de romper el resto de la aplicación.
## análisis 
El diseño actual de la HU 1 (Sugerencia de condiciones óptimas) tiene acoplada la regla de validación (por ejemplo, el tope del 25% del sueldo líquido) directamente dentro de la función lógica del backend.

Para abordar esto, el diseño y logica debe de ser tal de un esquema desacoplado, donde los parametros y reglas de negocio se almacenen en archivos de configuracion separados, evitando alterar el codigo fuente para cada cambio.
## trade-off
Alta mantenibilidad y velocidad de respuesta ante solicitudes de cambio de politicas. 

Requiere una mayor abstraccion en el diseño del codigo y la implementacion de capas de lectura adicionales, lo que puede incrementar el desarrollo de la API
