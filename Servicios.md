## API de Login

* Endpoint: /api/auth

* Método HTTP: POST

* Parámetros request: Email y contraseña

* Respuesta: mensaje de éxito, id del usuario, rut, nombre, apellido y email

Base de inicio de sesión para los clientes


## API Crear Usuario

* Endpoint: /api/users

* Método HTTP: POST

* Parámetros request: rut, nombre, apellido, email y contraseña

* Respuesta: Mensaje de éxito, y los rut, nombre, apellido, email y contraseña

Base para que un cliente nuevo se registre en la plataforma


## API Solicitud de Crédito (version inicial)

* Endpoint: /api/credit-requests

* Método HTTP: POST

* Parámetros Request: monto, cuotas y id_cliente

* Respuesta: Mensaje de éxito (aun falta por implementar mas logica)

Versión inicial del sistema de creación de solicitud de crédito


## API Simulación de Crédito

* Endpoint: /api/simulations

* Método HTTP: POST

* Parámetros Request: monto y cuotas/meses

* Respuesta: 'Simulación con tasa estándar fija 16.5% anual.' 

Prototipo de simulación con valores estándares, aún en su versión inicial