# Informe de trabajo: catálogo, promociones y ranking

**Proyecto:** ALFORGE 3D STUDIO  
**Fecha:** 1 de diciembre de 2026  
**Estado:** SQL actualizado por el propietario; la aplicación confirma que la consulta de ranking funciona y actualmente no hay ventas que clasificar.

## Necesidad del emprendimiento

- ALFORGE diseña y fabrica productos personalizados en 3D; la mayoría se produce a pedido. Puede publicar diseños ya creados para que los clientes los encarguen, sin afirmar que están en stock.
- Hoy prioriza Córdoba y zonas cercanas. Coordina entregas en persona, retiros y ventas ocasionales en puntos de circulación. Le interesa ampliar la cobertura; los envíos se evaluarán si son rentables.
- La difusión actual depende de una red social, por lo que la página puede funcionar como catálogo compartible y punto central de contacto.
- Diferenciales identificados en la historia: personalización, diseño propio, producción multicolor, pedidos para empresas y experiencias de venta en eventos.

## Estado de la página observado

- La aplicación ya cuenta con catálogo, cuentas de clientes con aprobación administrativa, pedidos, bandeja de notificaciones, chat por producto, reseñas, promociones por producto y un panel con gráficos de ventas.
- En el formulario actual se puede fijar precio de oferta o porcentaje y duración en días. La oferta empieza al guardarla; no hay programación de inicio futuro ni campaña compartida para varios productos.
- La página todavía usa textos y categorías pensadas para insumos (por ejemplo, “Explorador de Insumos”, filamentos, repuestos y accesorios), que no representan bien la actividad de ALFORGE.
- En el panel observado durante esta revisión había cuatro productos de muestra: Filamento PLA Premium, Hotend V6, martillo y porta servilletas navideños. El martillo está clasificado como Filamentos. No se mostraban pedidos ni ventas. Estos datos no representan necesariamente el catálogo final.
- El checkout antes mostraba el alias `CUBESTORE.3D.MP`. Se retiró porque ALFORGE aún no confirmó sus datos de pago; ahora informa que el método y los datos se coordinarán al revisar el pedido.

## Alcance y límites operativos

- Los nuevos clientes se registran con estado pendiente; el administrador aprueba o rechaza el acceso. Solo las cuentas aprobadas pueden solicitar pedidos.
- Los pedidos se revisan manualmente. El administrador puede aceptarlos con una fecha estimada, rechazarlos con un motivo y actualizar su estado hasta la entrega.
- En el checkout, el cliente puede indicar Google Moto o envío a coordinar en Córdoba, Vía Cargo o Andreani para el resto del país, u otra opción escrita. El método queda guardado en el pedido; ALFORGE confirma disponibilidad y costo manualmente antes de aceptar.
- El sitio no integra cobros ni confirma pagos: el método y los datos se coordinan por contacto. Tampoco calcula tarifas, recoge domicilio de entrega ni agenda retiros.
- El catálogo no administra existencias, materiales disponibles ni capacidad/tiempo de las impresoras. Las fechas de entrega son gestionadas por el administrador, no calculadas automáticamente.
- Las gráficas resumen importes de pedidos aceptados y entregados; no calculan costos, margen neto ni rentabilidad por producto.
- El ranking y las gráficas se alimentan de pedidos web. No incluyen ventas presenciales ni las cantidades históricas compartidas por el cliente.
- La base y el panel sirven para administrar la tienda, pero no reemplazan la formalización legal, facturación ni contabilidad del emprendimiento.

## Contexto registrado

- Los productos publicados actualmente son datos de muestra para probar la tienda.
- El administrador final debe poder iniciar el seguimiento desde cero y observar su evolución.
- Ventas compartidas como referencia de los últimos 3–6 meses: llaveros (100), lagartijas (60), ranitas (40), chops (15) y Tumbitas (5). Son 220 unidades en total si todas las cifras cubren el mismo período.
- Esos valores históricos no se cargan como ventas iniciales: no tienen fechas exactas y el objetivo acordado es comenzar el seguimiento de la página sin cifras sembradas.
- La mayoría de las ventas actuales se coordina en persona. El ranking inicial contará solo pedidos registrados en la web; las ventas presenciales no aparecerán hasta que se decida implementar su registro.

## Datos pendientes del cliente

- Precio de venta y costos variables de los productos, para conocer margen y definir descuentos seguros.
- Tiempo de producción, disponibilidad de materiales, capacidad de impresoras y plazos habituales.
- Costos y condiciones de envío antes de ofrecer cobertura fuera de Córdoba.
- Confirmar el período exacto y si las cantidades comunicadas son unidades, para comparar ventas futuras de forma consistente.

## Comportamiento acordado

1. El ranking considera unidades de productos en pedidos aceptados o entregados.
2. Usa una ventana móvil de 90 días, limitada además por la fecha de inicio del seguimiento.
3. La tienda destaca los tres primeros y los muestra antes que el resto del catálogo. Los empates se ordenan por nombre.
4. El panel de administración muestra el nombre y las unidades vendidas de esos tres productos.
5. El panel incluye **“Reiniciar seguimiento desde ahora”**. Requiere confirmación, no elimina pedidos y excluye del ranking las ventas anteriores a la nueva fecha de inicio.
6. El reinicio está protegido para administradores. La consulta pública devuelve únicamente el agregado de los tres primeros productos, sin información de clientes.

## Cambios realizados

- `index.html`: distintivos de ranking y prioridad en el catálogo, panel con el top 3, acción administrativa para reiniciar el período de seguimiento, tema claro inicial con alternativa oscura y entradas suaves del contenido y el logo al cargar.
- `supabase-setup.sql`: RPC `get_product_sales_ranking`, tabla privada de configuración del inicio, RPC administrativa `reset_product_sales_tracking` y almacenamiento validado del método de entrega elegido en cada pedido nuevo.
- El CDN de Tailwind se reemplazó por CSS compilado localmente en `styles.css`, con configuración y comandos de build en `package.json` y `tailwind.config.js`.
- El checkout ya no solicita comprobantes hasta que se confirme un método de pago; las órdenes se envían sin archivo de pago.

La fecha inicial se establece al ejecutar por primera vez el SQL. Volver a ejecutar el script no la reinicia; el administrador debe usar el botón para comenzar un período nuevo.

## Pasos de puesta en marcha

1. Revisar y ejecutar la versión actualizada de `supabase-setup.sql` en el editor SQL de Supabase.
2. Publicar `index.html` junto con `styles.css` y conservar las rutas relativas de los recursos.
3. Confirmar que el panel muestre el mensaje de que aún no hay ventas si no existen pedidos válidos.
4. Antes de iniciar la operación real, usar **“Reiniciar seguimiento desde ahora”** para excluir cualquier pedido de prueba creado después de instalar el SQL.
5. A partir de ahí, aceptar pedidos reales desde el panel. El ranking se actualizará al cargar el catálogo o actualizar el estado de un pedido.

## Validación y limitaciones

- La sintaxis del JavaScript inline fue validada con Node.js.
- La vista del administrador respondió correctamente a la RPC: el ranking aparece vacío y el panel muestra cero ventas y ningún pedido, lo esperado sin ventas válidas.
- En una prueba anterior al cambio de checkout, se agregó un producto de muestra al carrito y se comprobó que el contador y el total se actualizaban. En esa versión aún se mostraba el alias anterior; no se envió el pedido y se recargó para limpiar el carrito local. Tras retirar el alias, se comprobó que el checkout indica que el método y los datos de pago se coordinarán, sin mostrar alias ni solicitar comprobante.
- Se abrió la confirmación de reinicio del seguimiento y se canceló. No se modificó la fecha de inicio ni se borraron o crearon datos.
- Se simuló la respuesta de la RPC de ranking en el navegador, sin escribir pedidos ni ventas en Supabase. Con valores ficticios de 12, 8 y 4 unidades, el panel ordenó los productos y la tienda los mostró primero con distintivos #1, #2 y #3. Al retirar la interceptación y recargar, el catálogo volvió al orden real sin ventas.
- Se compiló `styles.css` y se verificó que carga correctamente al servir la página por HTTP. Abrir la página directamente como `file://` no permitió al navegador de prueba cargar el CSS local; esto no afecta el despliegue habitual servido por HTTP/HTTPS.
- Se probó el tema claro inicial, el cambio al tema oscuro y el regreso al claro. En la vista móvil utilizada para la prueba no hubo desbordamiento horizontal; el campo para adjuntar una foto y la fila de calificación se ajustan al ancho disponible.
- El selector de entrega y la opción “Otra” están implementados en la interfaz; el SQL amplía la tabla de pedidos y valida la opción. Aún no se ejecutó la migración ni se probó la creación de pedidos en staging, por lo que hay que validar ese flujo antes de publicarlo.
- Se probó el selector en la interfaz local sin enviar pedidos: aparecen las cinco opciones; “Otra” muestra y exige el detalle, y al cambiar a un método estándar el campo se oculta y se limpia. También se verificaron las etiquetas que se mostrarían para métodos estándar, “Otra” y pedidos anteriores. No se llamó a `create_order` ni se crearon o modificaron pedidos.
- La interfaz usa la configuración de Supabase que ya tiene el proyecto, pero no se confirmó que apunte a un entorno de staging. Por eso esta prueba valida la interacción del navegador, no la migración SQL ni la persistencia en una base de pruebas.
- Se verificó la animación de entrada: dura 480 ms con movimiento normal y queda desactivada cuando el navegador indica `prefers-reduced-motion: reduce`.
- El logo tiene una animación de entrada de 560 ms con un pequeño zoom y resplandor naranja tenue; también se desactiva con `prefers-reduced-motion: reduce`.
- No se creó una venta de prueba persistente; por eso todavía falta comprobar el incremento del ranking tras aceptar una venta, la exclusión de pedidos pendientes/rechazados y el reinicio real del período.
- La carga inicial puede mostrar los productos HTML de ejemplo antes de que termine de cargar la lista desde Supabase. Se debe revisar para evitar que esos productos temporales se confundan con el catálogo final.
- El build local de Tailwind genera `styles.css`; se eliminó la dependencia del CDN de Tailwind. El build aún avisa que su base de Browserslist está desactualizada, una advertencia de mantenimiento de dependencias, no del sitio desplegado.
- La implementación no incluye todavía ventas presenciales, rentabilidad, costo de producción ni ranking por ingresos. El volumen vendido no equivale a margen.
