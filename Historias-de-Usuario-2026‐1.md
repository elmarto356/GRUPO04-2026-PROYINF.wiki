## ##  Escala de Story Points
Para la estimación se utilizó una escala basada en Fibonacci (1-8), donde 1 es complejidad mínima y 8 es máxima
‎ ‎ ‎ 
*  1 - 2 pts‎ ‎ ---> ‎ Tareas visuales o cambios de lógica menores
*  3 - 5 pts‎ ‎ ---> ‎ Lógica de cálculo o manejo de archivos
*  ‎ ‎  8 pts ‎ ‎ ‎ ‎ ‎ ---> ‎ Algoritmos complejos o integraciones de backend pesadas

***

## ##   Historias de Usuario

### HU 1: Sugerencia condiciones optimas
* Estimación: 5 Story Points.
* Descripción: Como cliente, quiero que el simulador me sugiera monto y plazo recomendado según mi perfil financiero para obtener una experiencia mas personalizada y realista.
* Vínculo: 
* Criterios de Aceptación: 
1. Dado que el cliente ingresa su sueldo, cuando solicita la sugerencia, entonces el sistema debe destacar un plazo donde la cuota no supere el 25% de su sueldo líquido.
2. Dado que el cliente elige un monto mayor al sugerido, cuando realiza la simulación, entonces el sistema debe mostrar un mensaje de advertencia sobre el aumento del riesgo de aprobación.


### HU 2: Captura digital de documentos
* Estimación: 8 Story Points
* Descripción: Como cliente, quiero escanear o subir mis documentos (cédula de identidad, liquidaciones de sueldo, certificados AFP y contrato de trabajo) para que el sistema extraiga automáticamente mis datos personales y financieros, para evitar errores de tipeo y agilizar el proceso de solicitud.
* Vínculo:
* Criterios de aceptación:

### HU 3: Validación y completado manual de datos faltantes
* Estimación:
* Descripción: Como cliente, quiero que el sistema valide los documentos escaneados y me permita completar manualmente los datos que no pudo capturar, para asegurar que mi solicitud tenga toda la información correcta antes de enviarla.
* Vínculo:
* Criterios de aceptación:

### HU 4: Generacion de carpeta digital
* Estimación: 3 story points
* Descripción: Como cliente, quiero que todos mis documentos se compilen en una sola carpeta digital para agilizar el proceso de solicitud y evitar el re-envío de archivos.
* Vínculo:
* Criterios de aceptación: 
1. Dado que se han subido 3 o más documentos, cuando el cliente revisa su perfil, entonces debe poder visualizar la "carpeta digital" con cada archivo. 
2. 

### HU 5: Notificaciones datos faltantes
* Estimación: 5 story points
* Descripción: Como cliente, quiero recibir alertas sobre qué datos de mis documentos no pudieron ser leídos correctamente para corregirlos manualmente de manera inmediata.
* Vínculo:
* Criterios de aceptación: 
1. Dado que el OCR falló en leer el "RUT" de una liquidación, cuando el cliente llega al paso de confirmación, entonces el sistema debe marcar ese campo en rojo y pedir el ingreso manual. 
2. Dado que todos los datos fueron extraídos con éxito, cuando el sistema termina el proceso, entonces debe mostrar un mensaje de "Validación Exitosa" sin requerir intervención del usuario.

