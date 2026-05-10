## Escala de Story Points
Para la estimación se utilizó una escala basada en Fibonacci (1-8), donde 1 es complejidad mínima y 8 es máxima
‎ ‎ ‎ 
*  1 - 2 pts‎ ‎ ---> ‎ Tareas visuales o cambios de lógica menores
*  3 - 5 pts‎ ‎ ---> ‎ Lógica de cálculo o manejo de archivos
*  ‎ ‎  8 pts ‎ ‎ ‎ ‎ ‎ ---> ‎ Algoritmos complejos o integraciones de backend pesadas

***

[Link de Acceso a tablero](https://tablero-digital.dcc.uchile.cl/invite/board/202/4581ae4e0bcba5b7)### 

## Historias de Usuario

### HU 1: Sugerencia condiciones optimas
* Estimación: 5 Story Points.
* Descripción: Como cliente, quiero que el simulador me sugiera monto y plazo recomendado según mi perfil financiero para obtener una experiencia mas personalizada y realista.
* Criterios de Aceptación: 
1. Dado que el cliente ingresa su sueldo, cuando solicita la sugerencia, entonces el sistema debe destacar un plazo donde la cuota no supere el 25% de su sueldo líquido.
2. Dado que el cliente elige un monto mayor al sugerido, cuando realiza la simulación, entonces el sistema debe mostrar un mensaje de advertencia sobre el aumento del riesgo de aprobación.
* Vínculo:  P-06 (Sugerencias personalizadas), P-09 (Oferta personalizada). Se sugiere monto y plazo recomendado, lo que se relaciona con sugerencias personalizadas y genera una oferta personalizada. 

### HU 2: Captura digital de documentos
* Estimación: 8 Story Points
* Descripción: Como cliente, quiero escanear o subir mis documentos (cédula de identidad, liquidaciones de sueldo, certificados AFP y contrato de trabajo) para que el sistema extraiga automáticamente mis datos personales y financieros, para evitar errores de tipeo y agilizar el proceso de solicitud.
* Criterios de aceptación:
1. Dado que el cliente sube una imagen clara de su liquidación de sueldo, cuando el proceso de carga finaliza, entonces los campos de "RUT" y "Monto Líquido" deben completarse automáticamente en el formulario.
2. Dado que el archivo subido no es un formato permitido (ej: .txt), cuando el cliente intenta cargarlo, entonces el sistema debe bloquear la subida y mostrar un error indicando formatos válidos (.pdf, .jpg, .png).
* Vínculo: P-02 (Integración de captura de datos digitales), P-05 (Captura digital de los documentos).

Estado: En desarrollo, pruebas iniciales realizadas

**Evidencia:** 
- Captura de pantalla: `ScreenshotTest.png`
- Pruebas unitarias: `tests/test_ocr.py`
- Tests: 
  - `test_imagen_valida`
  - `test_formato_invalido`


### HU 3: Validación y completado manual de datos faltantes
* Estimación: 3 story points
* Descripción: Como cliente, quiero que el sistema me permita editar manualmente los campos autocompletados para asegurar que mi solicitud tenga información 100% correcta.
* Criterios de aceptación:
1. Dado que el sistema extrajo un RUT incorrecto de la cédula, cuando el cliente hace clic en el campo respectivo, entonces el sistema debe permitir borrar el texto y escribir el RUT correcto manualmente.
2. Dado que el cliente terminó de editar los datos, cuando presiona "Confirmar datos", entonces el sistema debe guardar los valores ingresados manualmente sobre los que detectó el OCR.
* Vínculo:  P-04 (Ingreso manual de antecedentes), P-05 (Captura digital de los documentos). Se relaciona con el ingreso manual de antecedentes como complemento a la captura digital.

### HU 4: Generacion de carpeta digital
* Estimación: 3 story points
* Descripción: Como cliente, quiero que todos mis documentos se compilen en una sola carpeta digital para agilizar el proceso de solicitud y evitar el re-envío de archivos.
* Criterios de aceptación: 
1. Dado que se han subido 3 o más documentos, cuando el cliente revisa su perfil, entonces debe poder visualizar la "carpeta digital" con cada archivo. 
2. Dado que la carpeta está completa, cuando el ejecutivo encargado de cuentas la abre desde su panel, entonces el sistema debe permitirle descargar todos los documentos comprimidos en un solo archivo
* Vínculo: P-01 (Automatización de Evaluación: Solicitud de Crédito), P-02 (Integración de captura de datos digitales). Compilar documentos en una carpeta digital, automatizando parte de la evaluación de la solicitud e integrando los datos capturados.

### HU 5: Notificaciones datos faltantes
* Estimación: 5 story points
* Descripción: Como cliente, quiero recibir alertas sobre qué datos de mis documentos no pudieron ser leídos correctamente para identificar el error de manera inmediata.
* Criterios de aceptación: 
1. Dado que el sistema no pudo procesar la "Fecha de Vencimiento" del carnet por falta de nitidez, cuando termina el escaneo, entonces el sistema debe mostrar un icono de advertencia al lado del campo vacío.
2. Dado que todos los datos fueron extraídos con éxito, cuando el sistema termina el proceso, entonces debe mostrar un mensaje de "Validación Exitosa".
* Vínculo: P-02 (Integración de captura de datos digitales), P-08 (Probabilidades de aceptación). Notifica errores de captura, lo que se relaciona con la integración de datos digitales y con las probabilidades (alertas sobre riesgo de no aprobación por datos faltantes).
