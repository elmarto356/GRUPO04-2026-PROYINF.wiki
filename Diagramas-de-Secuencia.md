Historias de usuario

H.U. 1

1. Titulo: 

Descripción: Como cliente quiero simular mi crédito para ver cuanto dinero debo pagar 

Criterios de aceptación 1: Dado el usuario simulando su crédito, cuando ingresa monto de interés y cuotas de interés, entonces el sistema debe calcular y entregar el valor referente al input del usuario 

Criterios de aceptación 2: Dado el usuario probando los valores en el simulador, cuando ingresa los valores de su interés, entonces el sistema debe validar si estos valores están dentro de los valores posibles y esperables (el cliente no debería poder pedir un crédito de 100 millones a 200 mil cuotas) 

Esta historia de usuario es clave debido a que el "enganche" principal para que el cliente solicite el crédito, dejando en poder del cliente la posibilidad elegir el monto que desea y con la cuotas que desea (dentro del rango valido) y analizar cual es la opción mas conveniente para su caso

<img width="729" height="326" alt="image" src="https://github.com/user-attachments/assets/758ffe6f-0035-48df-9555-09e35e136d5a" />

H.U. 2

2. Titulo: 

Descripción: Como cliente quiero solicitar el crédito con los valores del simulador para comenzar el tramite con los valores que simule 

Criterios de aceptación 1: Dado el usuario probando los valores en el simulador, cuando solicita su crédito mediante un botón, entonces el sistema procede a comenzar el flujo de solicitud de crédito con los valores del simulador 

Criterios de aceptación 2: Dado el usuario ya preparado para iniciar el tramite, cuando comienza el tramite, entonces el sistema debe preguntarle confirmación al usuario los montos finales para seguir con el tramite 

Esta historia es clave debido a que el usuario no va a tener que perder tiempo en otra pestaña, podrá comenzar con su solicitud de crédito directamente con un botón, verificando que los montos son los que el desea

<img width="969" height="371" alt="image" src="https://github.com/user-attachments/assets/a518f3f3-49b0-471b-aaf6-e46f6ba83c50" />

H.U. 3

3. Titulo:

Descripción: Como cliente, quiero crear mi perfil básico con datos personales para poder identificarme en el sistema 

Criterio de Aceptación 1: Dado un cliente nuevo, cuando completa todos los campos obligatorios (nombre, apellido, email, teléfono) con datos válidos se le creara el perfil con un ID único y en pantalla se mostrara un mensaje de creación exitosa 

Criterio de Aceptación 2: Dado un cliente en la página de registro de perfil, cuando intenta crear el perfil dejando campos obligatorios vacíos o con formato inválido (ej: email sin @) Entonces el sistema muestra mensajes de error en el campo problemático y no permite la creación del perfil 

Esta historia es clave ya que permite validar la calidad de los registros de los clientes

<img width="857" height="548" alt="image" src="https://github.com/user-attachments/assets/10574b56-04ca-41cb-aa60-fef8f4eed69c" />


