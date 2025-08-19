**Descripción**
Esta aplicación integra Mercado Pago Checkout Pro para procesar pagos de manera segura, utilizando Angular 17 en el frontend y Django en el backend. El flujo asegura la creación, actualización y visualización de órdenes de compra, con manejo automático de estados mediante webhooks

**FLUJO GENERAL **
1. El usuario selecciona productos y se van guardando en el Carrito de Compras.
1. Botón Pagar permitira efectivizar la compra.
1. Al presionar Pagar, se solicita al backend la creación de una preferencia de pago de Mercado Pago.
1. El backend crea la preferencia y responde con pedido_id, init_point (url de pago con los datos del pago)
1. El frontend abre el checkout de Mercado Pago usando el pedido_id.
1. El usuario realiza el pago en Mercado Pago.
1. Se redirige al componente procesando el pago, muestra al usuario que el pago esta en proceso y cada 5s manda un polling para verificar que Mercado Pago ya respondio con estado, asi hasta que recicio la respuesta del mercado pago, y termina el pooling
1. Mercado Pago notifica a nuestro backend mediante un webhook sobre el estado del pago con dos parametros message, estado.
1. Cierra el carrito, actualiza el stock, pedidos pasa de pendiente a aprobado
