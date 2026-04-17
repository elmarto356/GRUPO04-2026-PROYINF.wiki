<img width="auto" height="auto" alt="diagrama de contexto v2" src="https://github.com/user-attachments/assets/7d290e18-f240-4ace-b9ca-af0320abc767" />

## NOTAS

El cambio en el Diagrama de Contexto se debe a que el sistema dejó de ser un simple 'recibidor de formularios' para automatizar mucho más el flujo. Se agrega la lectura automática de documentos, agilizando el proceso de ingreso de datos personales y se hace un énfasis en revisar el historial financiero del cliente para armar una oferta a su medida antes de querer simular.

***

1. Simulación clásica / recomendada*
Se refiere a los dos tipos de resultados que el sistema le devuelve al usuario, dependiendo de la modalidad elegida:

- Clásica: El sistema entrega una tabla con opciones básicas de plazo y cuota, calculadas en base al monto que el cliente pidió manualmente.

- Recomendada (Nueva): El sistema entrega una oferta personalizada. Al combinar los datos manuales del cliente (como sueldo) con su historial financiero externo, el sistema le sugiere el monto óptimo a pedir, el plazo ideal y le informa su probabilidad de aprobación antes de enviar la solicitud formal.

2. Solicita validación de identidad y de la firma digital*

    Aunque el sistema ahora contará con "Captura Digital" para escanear y leer la Cédula de Identidad, no reemplaza la firma. Una vez aprobado el crédito, el sistema debe conectarse a esta entidad oficial (por ejemplo, mediante ClaveÚnica o biometría) para validar legalmente que el usuario es quien dice ser.

