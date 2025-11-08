# API's Principales

## API de Login

* Endpoint: /api/auth

* Metodo HTTP: POST

* Parametros request: Email y contraseña

* Respuesta: mensaje de exito, id del usuario, rut, nombre, apellido y email

Esta es la base de inicio de sesion para los clientes


## API crear usuario

* Endpoint: /api/users

* Metodo HTTP: POST

* Parametros request: rut, nombre, apellido, email y contraseña

* Respuesta: Mensaje de exito, y los rut, nombre, apellido, email y contraseña

Esta es la base para que un cliente nuevo se registre en la plataforma


## API Solicitud de credito (version inicial)

* Endpoint: /api/credit-requests

* Metodo HTTP: POST

* Parametros Request: monto, cuotas y id_cliente

* Respuesta: Mensaje de exito (aun falta por implementar mas logica)

version inical del sistema de creacion de solicitud de credito

## API Simulación de Crédito

* Endpoint: /api/simulations

* Metodo HTTP: POST

* Parametros Request: monto y cuotas/meses

* Respuesta: 'Simulación con tasa estándar fija 16.5% anual.' (Prototipo de simulación está siendo utilizado con ese valor)