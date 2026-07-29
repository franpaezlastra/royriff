# Sistema de emails Roy Riff — base de diseño

Todas las plantillas de este directorio comparten el mismo esqueleto. Si tocás una,
tocá las demás para que no se desalineen.

## Por qué así

Los clientes de email (Gmail, Outlook, Apple Mail) **no cargan fuentes externas ni
soportan flexbox/grid**. Por eso:

- Maquetado con `<table>`, no con divs flotados ni flex.
- Todo el CSS **inline**, nada de `<style>` en el head (Gmail lo recorta).
- Las fuentes de marca (Barlow Semi Condensed, PP Neue Montreal) **no se pueden
  embeber**: se usa la cascada `'Arial Narrow', Arial, Helvetica, sans-serif` para
  títulos, que es lo más cercano al carácter condensado de Barlow y está en todos
  los sistemas.
- El logotipo va como imagen desde el CDN de Shopify (blanco sobre la banda negra).
- Ancho máximo 600px, que es el estándar seguro.

## Tokens de marca aplicados

| Uso | Color |
|---|---|
| Banda de encabezado / pie | `#151515` (negro) |
| Fondo del cuerpo | `#FCF8F5` (blanco cálido) |
| Acción / acentos / links | `#FF460D` (naranja) |
| Destacados y avisos | `#FED900` (amarillo) |
| Bloques de confianza | `#344648` (petróleo) |
| Bordes suaves | `#E4E5E2` |

Reglas de marca respetadas: color plano (sin degradados), bordes duros (radio 0),
títulos en MAYÚSCULA, voz en voseo argentino, y las cuotas siempre visibles.

## Assets

- Logotipo blanco: `https://cdn.shopify.com/s/files/1/0712/4742/9750/files/rr-logo-wordmark-blanco.png`
- Isologo: `https://cdn.shopify.com/s/files/1/0712/4742/9750/files/rr-favicon-isologo.png`

## Cómo instalarlas

Shopify **no expone las plantillas de notificación por API** (lo verifiqué: los
endpoints REST devuelven 404). Se pegan a mano:

1. Admin → **Configuración → Notificaciones**
2. Elegí la notificación (el nombre exacto está en cada archivo)
3. **Editar código** → borrar todo → pegar el contenido del `.liquid`
4. Guardar y usar **Enviar email de prueba**

Cada archivo indica a qué notificación de Shopify corresponde.
