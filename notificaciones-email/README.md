# Emails de Roy Riff — cómo instalarlos

Shopify **no expone las plantillas de notificación por API** (verificado: los
endpoints REST `notification_templates` y `email_templates` devuelven 404). Se pegan
a mano, una vez, y quedan para siempre.

## Instalación (5 minutos)

Para cada archivo:

1. Admin → **Configuración → Notificaciones**
2. Buscá la notificación indicada abajo
3. **Editar código** → seleccioná todo y borralo → pegá el contenido del `.liquid`
4. **Guardar** → **Enviar email de prueba** y miralo en el celular

| Archivo | Notificación en Shopify | Cuándo se dispara |
|---|---|---|
| `01-confirmacion-de-pedido.liquid` | Confirmación del pedido | Automático al comprar |
| `02-factura-del-pedido.liquid` | Factura del pedido | **Manual** — lo mandás vos desde el pedido |
| `03-listo-para-retirar.liquid` | Pedido listo para retirar | Al marcar el retiro como listo |
| `04-confirmacion-de-envio.liquid` | Confirmación de envío | Al cargar el tracking |
| `05-carrito-abandonado.liquid` | Pago abandonado | Automático (configurable) |

## El 02 es el que sostiene el flujo por transferencia

Es el único que se manda a mano y el más importante del sistema. Secuencia:

1. Entra el pedido con **Depósito bancario** → queda pendiente de pago, al precio de lista.
2. **Editás el pedido** aplicando el descuento (17% LOLA · 16% XXXX).
3. Botón **Enviar factura** → sale este email con el **importe final** ya con el
   descuento y los datos de Mercado Pago y Banco Macro.
4. El cliente transfiere ese monto exacto y manda el comprobante por WhatsApp.
5. Marcás el pedido como **pagado** → recién ahí lo toma la conciliación automática.

Sin el paso 2 el cliente ve el precio de lista y transfiere de más. Por eso el email
de confirmación (01) le avisa explícitamente que **no transfiera** hasta recibir este.

## Cómo están hechos

Ver `_base.md`. Resumen: tablas en vez de flex, CSS inline, sin fuentes externas
(los clientes de email no las cargan — se usa `Arial Narrow` como sustituto del
carácter condensado de Barlow), ancho 600px, y los colores de los locks de marca.

## Reutilizar en Hongo y Zohan

El esqueleto sirve igual. Cambiar por marca:

- El `<img>` del logo (subir el logotipo a Archivos y usar esa URL del CDN)
- Los 4 colores: banda negra `#151515`, fondo `#FCF8F5`, acción `#FF460D`, confianza `#344648`
- Los bloques de confianza (garantía, plazos) y el pie (dirección, CUIT, WhatsApp)
- Quitar lo específico de bicis: EPAC, tutorial de armado, test ride

## Pendiente

Notificaciones sin plantilla propia todavía (usan la de Shopify por defecto):
pedido cancelado, reembolso, pago pendiente, contacto del cliente, y las de cuenta
de cliente. Ninguna es crítica para el lanzamiento, pero conviene cubrirlas después.
