
***

### Historia de Usuario 1
Como cliente quiero simular mi crédito para ver cuanto dinero debo pagar.
* Estado: Implementado
* Evidencia: Se puedo observar claramente en la interfaz de prueba de la aplicacion y dentro de la base de datos.
* Comentarios: Como método de seguridad, aún no se aplican formas de prevenir la inyección SQL en PHP, vital para este proceso.

***

### Historia de Usuario 2
Como cliente quiero solicitar el crédito con los valores del simulador para comenzar el tramite con los valores que simule.
* Estado: Parcialmente implementado
* Evidencia: En las últimas instancias se estaba trabajando en el back-end para poder guardar los datos de simulación.
* Comentarios: Este proceso a la vez implicaba la conexión de una cuenta con la que se comenzaría el trámite, lo cual quedó pendiente por realizar.

***

### Historia de Usuario 3
Como cliente, quiero crear mi perfil básico con datos personales para poder identificarme en el sistema.
* Estado: Implementado
* Evidencia: Se puede observar tanto como en la base de datos del sistema y como en la interfaz de la aplicación.
* Comentarios: Se podría añadir la opción de ingresar datos personales con escaneo (carnet de identidad o pasaporte)

***

### Historia de Usuario 4
Como usuario, quiero ver un mensaje de error cuando ingreso credenciales inválidas al iniciar sesión, para saber qué salió mal de manera genérica y poder volver a intentarlo sin abandonar la página.
* Estado: Implementado
* Evidencia: El proceso de inicio de sesión es funcional en su totalidad.
* Comentarios: En cuanto a la conexión con la historia de usuario 2, falta realizar el proceso ya mencionado. A su vez, el iniciar sesión implica un cambio en la interfaz del simulador con opciones de ver simulaciones anteriores, pedir el crédito y pagarlo (aún no terminadas - H.U. 5 y 6)

***

### Historia de Usuario 5
Como usuario quiero poder ver mis simulaciones anteriores y ver el detalle para revisar los resultados previos y comparar distintas opciones de crédito.
* Estado: Parcialmente implementado
* Evidencia: Se creó el interfaz para esta H.U. pero quedó pendiente el trabajo de back-end para su funcionamiento óptimo.
* Comentarios: Como últimas pruebas, se logró avanzar en ver las simulaciones de cada cliente, sin embargo, necesita una nueva revisión de calidad.

***

### Historia de Usuario 6
Como cliente quiero poder pagar en línea una cuota de mi crédito de consumo para mantener mi crédito al día de forma rápida y sencilla.
* Estado: Parcialmente implementado
* Evidencia: Se puede observar la deuda de un crédito simulado en el sistema, hace falta dar la opción de pago y los distintos medios para ello.
* Comentarios: Esto, en conjunto a la historia de usuario 5, debe pasar por un nuevo proceso de revisión de calidad para mejorar las prácticas y estandarizarlas.