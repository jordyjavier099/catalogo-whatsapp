# Catálogo de WhatsApp

Catálogo de productos en un solo archivo HTML, sin servidor y sin dependencias externas. Cada persona puede crear el catálogo de su negocio, recibir pedidos por WhatsApp y compartirlo con sus clientes.

**Usar en línea:** https://jordyjavier099.github.io/catalogo-whatsapp/

## Cómo se usa

1. Abra el enlace y entre a la pestaña **Administrar**.
2. Complete los datos de su negocio: nombre, horario, ciudad y su WhatsApp con código de país (para Ecuador: `593` seguido de los 9 dígitos sin el `0` inicial).
3. Agregue sus productos con foto, precio, categoría y presentación. Puede marcarlos como agotados cuando lo necesite.
4. Opcional: ponga una clave local para proteger el panel en su navegador.
5. Pulse **Descargar HTML público (para clientes)**. Ese archivo lleva sus productos reales y no muestra la pestaña Administrar.
6. Comparta ese archivo o publíquelo en un enlace fijo (por ejemplo GitHub Pages) y envíe el enlace a sus clientes.

Sus clientes arman el pedido en el catálogo y lo envían directo a su WhatsApp con el total calculado.

## Notas

- Todo se guarda en el navegador de cada persona (`localStorage`); no hay servidor ni cuentas.
- Si cambia productos o precios, vuelva a descargar el HTML público y reemplácelo donde lo haya publicado. El enlace no cambia.
- Use **Exportar JSON** como respaldo de su catálogo e **Importar JSON** para recuperarlo en otro navegador.
- Funciona sin internet una vez cargado, en modo claro y oscuro, y la búsqueda no distingue tildes.
