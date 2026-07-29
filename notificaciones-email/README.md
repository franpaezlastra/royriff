# Emails de Roy Riff — se generan en el motor compartido

Estas plantillas **ya no viven acá**. Se generan junto con las de Hongo y Zohan desde:

    ~/Desktop/Zohan/00-shared/tools/emails-shopify/

```bash
cd ~/Desktop/Zohan/00-shared/tools/emails-shopify
python3 generar.py roy-riff
# salida en salida/roy-riff/
```

Para cambiar textos, cuentas o colores de Roy Riff: `marcas/roy-riff.json`.
Para cambiar la estructura del email (afecta a las 3 marcas): `generar.py`.

Se movió ahí porque tener el esqueleto duplicado por marca garantizaba que se
desincronizaran. Ver el README de esa carpeta para cómo instalarlas en Shopify.
