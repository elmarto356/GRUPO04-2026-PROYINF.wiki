# Concern 1: Confiabilidad y Exactitud en la extracción automática de datos
La H.U. 2 requiere que el sistema extraiga datos automáticamente desde documentos subidos por el cliente. Para que esta historia entregue valor real, la extracción debe ser suficientemente confiable y exacta, de modo que los datos obtenidos puedan usarse con seguridad y no obliguen al usuario a corregir todo manualmente.
## análisis 
Actualmente, el sistema ya cuenta con un endpoint OCR funcional en backend, expuesto como /api/ocr, que recibe imágenes, valida formatos básicos y utiliza Tesseract en español para extraer texto y luego identificar datos como RUT y monto líquido. Además, el proyecto ya incluye pruebas para un caso válido con imagen .jpg y un caso inválido con archivo .txt, lo que demuestra que la funcionalidad base está operativa.

Sin embargo, el diseño actual todavía aborda este concern solo de manera parcial. Aunque el OCR ya funciona con imágenes, los archivos PDF aún son rechazados con código 422, y la extracción depende de patrones muy específicos del texto reconocido, por lo que puede verse afectada por imágenes borrosas, mala iluminación o documentos con formatos distintos. Por ello, la arquitectura necesita complementarse con validaciones posteriores y con la H.U. 3 de completado manual, para cubrir casos donde la lectura automática no sea suficiente.
## trade-off
Automatizar la extracción mejora la rapidez del proceso y reduce el esfuerzo manual del cliente. A cambio, aumenta el riesgo de lecturas erróneas o incompletas, especialmente cuando el documento no tiene buena calidad o no sigue el formato esperado por el sistema.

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
