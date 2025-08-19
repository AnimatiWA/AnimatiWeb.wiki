Esta aplicación integra Mercado Pago Checkout Pro para procesar pagos de manera segura, utilizando Angular 17 en el frontend y Django en el backend. El flujo asegura la creación, actualización y visualización de órdenes de compra, con manejo automático de estados mediante webhooks

FLUJO HENERAL 
1. El usuario selecciona productos y procede al pago.
1. El frontend solicita al backend la creación de una preferencia de pago de Mercado Pago.
1. El backend crea la preferencia y responde con el preference_id.
1. El frontend abre el checkout de Mercado Pago usando el preference_id.
1. El usuario realiza el pago en Mercado Pago.
1. Mercado Pago redirige al usuario a la URL de éxito, pendiente o fallo.
1. Mercado Pago notifica al backend mediante un webhook sobre el estado del pago.
1. El backend actualiza el estado del orden según la notificación.
1. El usuario puede ver el estado actualizado de su orden en el tablero.