# Informe de trabajo: tienda, ranking y comunidad

**Proyecto:** ALFORGE 3D STUDIO  
**Fecha:** 1 de diciembre de 2026  
**Estado:** el propietario informó que actualizó la BD. Las lecturas del foro y de sus tablas públicas ya responden sin error y no hay publicaciones; no se confirmó si la conexión corresponde a staging.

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
- El checkout antes mostraba el alias `CUBESTORE.3D.MP`. Se retiró porque ALFORGE aún no confirmó sus datos de pago; los pagos siguen coordinándose manualmente.

## Alcance y límites operativos

- Los nuevos clientes se registran con estado pendiente; el administrador aprueba o rechaza el acceso. Solo las cuentas aprobadas pueden solicitar pedidos.
- El pedido nuevo queda esperando cotización. El administrador registra el costo de envío; el cliente luego carga el comprobante y domicilio, y solo tras verificar el pago el administrador lo pone “En preparación”.
- La bandeja administrativa de pedidos se actualiza automáticamente cada 20 segundos y al volver a la pestaña; también tiene un botón para actualizarla manualmente.
- En el checkout, el cliente indica método, localidad y código postal. ALFORGE confirma disponibilidad y registra manualmente el costo antes de solicitar el pago.
- El subtotal del pedido conserva solo el importe de los productos; el total final mostrado al cliente suma el envío. El ranking y los gráficos de ventas no cuentan el envío como venta de productos.
- El sitio no integra cobros: el cliente coordina el pago con ALFORGE y adjunta el comprobante. El administrador verifica manualmente el pago antes de pasar el pedido a preparación. El domicilio completo se solicita junto con el comprobante.
- El catálogo no administra existencias, materiales disponibles ni capacidad/tiempo de las impresoras. Las fechas de entrega son gestionadas por el administrador, no calculadas automáticamente.
- Las gráficas resumen subtotales de productos en pedidos aceptados y entregados; el envío queda separado y no calcula costos, margen neto ni rentabilidad por producto.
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

- `index.html`: distintivos de ranking y prioridad en el catálogo, panel con el top 3, acción administrativa para reiniciar el período de seguimiento, actualización automática/manual de pedidos, tema claro inicial con alternativa oscura y entradas suaves del contenido y el logo al cargar.
- `supabase-setup.sql`: RPC `get_product_sales_ranking`, tabla privada de configuración del inicio, RPC administrativa `reset_product_sales_tracking`, método y destino de entrega, cotización del envío, envío privado del comprobante y validación administrativa del pago.
- El CDN de Tailwind se reemplazó por CSS compilado localmente en `styles.css`, con configuración y comandos de build en `package.json` y `tailwind.config.js`.
- El checkout crea pedidos sin comprobante; el comprobante se carga después de recibir la cotización, usando una operación que verifica que el pedido y el archivo pertenezcan al cliente.
- `index.html`: dependencias de `model-viewer` y Supabase fijadas a versiones exactas, con integridad SRI SHA-384 y carga CORS anónima para rechazar contenido cuyo hash no coincida.
- `index.html` y `favicon.svg`: favicon local basado en el símbolo vectorial AL FORGE, sin depender de un recurso remoto.
- `index.html` y `supabase-setup.sql`: separación de tienda y foro; publicaciones destacables por el administrador, respuestas, reacciones únicas por cuenta aprobada y carga de publicaciones en bloques de 10.
- `index.html` y `supabase-setup.sql`: la lista administrativa separa las aprobaciones del día (zona horaria de Córdoba) del historial consultable. Los perfiles no se borran ni pierden autorización; perfiles ya aprobados sin fecha registrada se conservan en el historial.
- El resumen público de reacciones devuelve cantidades y el estado de la reacción propia, sin exponer los identificadores de todas las cuentas que reaccionaron.
- `index.html`: se añadió una pestaña “Mis pedidos” para cuentas aprobadas, con grupos para pendientes de pago, pedidos en curso e historial, actualización manual y navegación automática tras enviar una solicitud. Al cerrar sesión, vuelve a “Tienda” y oculta el acceso privado.

La fecha inicial se establece al ejecutar por primera vez el SQL. Volver a ejecutar el script no la reinicia; el administrador debe usar el botón para comenzar un período nuevo.

## Ampliación del foro y aprobaciones

- Los comentarios destacados aparecen antes que los demás y permanecen destacados hasta que el administrador los quite. Se pueden destacar varios a la vez.
- Las cuentas aprobadas pueden responder y dejar o quitar un “Me gusta” por publicación. La base impide duplicar reacciones de una misma cuenta sobre la misma publicación.
- El foro se muestra en una pestaña aparte y pagina las publicaciones de 10 en 10. Los comentarios, respuestas y reacciones se conservan al cambiar de pestaña.
- La lista de “Aceptados hoy” se recalcula a las 00:00 de `America/Argentina/Cordoba`; el historial permite buscar aprobaciones anteriores. No se eliminan cuentas ni se modifica su autorización.
- Las cuentas aprobadas antes de registrar `approved_at` no tienen una fecha de aprobación verificable y se muestran en el historial con esa aclaración.
- El SQL actualizado fue aplicado por el propietario según informó. Una lectura de la página local confirmó que ya no falta `reviews.is_pinned`; no se verificó el entorno de la conexión ni se hicieron escrituras.

## Pasos de puesta en marcha

1. Confirmar el proyecto Supabase y ejecutar la versión actualizada de `supabase-setup.sql` en un entorno de staging separado.
2. Validar allí el flujo de pedidos, la migración del foro, las aprobaciones y los permisos descritos en este informe.
3. Solo después de validar staging, aplicar el SQL en producción y publicar `index.html` junto con `styles.css`, conservando las rutas relativas de los recursos.
4. Confirmar que el panel muestre el mensaje de que aún no hay ventas si no existen pedidos válidos.
5. Antes de iniciar la operación real, usar **“Reiniciar seguimiento desde ahora”** para excluir cualquier pedido de prueba creado después de instalar el SQL.
6. A partir de ahí, aceptar pedidos reales desde el panel. El ranking se actualizará al cargar el catálogo o actualizar el estado de un pedido.

## Validación y limitaciones

- La sintaxis del JavaScript inline fue validada con Node.js.
- Tras implementar el flujo de cotización y comprobante, la sintaxis volvió a validarse con Node.js y `npm run build:css` terminó correctamente; Tailwind mantiene una advertencia no bloqueante de Browserslist desactualizado.
- Con datos ficticios en el navegador se comprobaron las seis bandejas administrativas y los botones de cotización/verificación. Se simuló la carga de una imagen y la respuesta de la RPC: el pedido pasó de “Pendiente de pago” a “Comprobante en verificación”, se mostró el total final y la dirección se mantuvo fuera de la tarjeta del cliente. No se creó ni modificó ningún registro real.
- La vista del administrador respondió correctamente a la RPC: el ranking aparece vacío y el panel muestra cero ventas y ningún pedido, lo esperado sin ventas válidas.
- En una prueba anterior al cambio de checkout, se agregó un producto de muestra al carrito y se comprobó que el contador y el total se actualizaban. En esa versión aún se mostraba el alias anterior; no se envió el pedido y se recargó para limpiar el carrito local. Tras retirar el alias, se comprobó que el checkout indica que el método y los datos de pago se coordinarán, sin mostrar alias ni solicitar comprobante.
- Se abrió la confirmación de reinicio del seguimiento y se canceló. No se modificó la fecha de inicio ni se borraron o crearon datos.
- Se simuló la respuesta de la RPC de ranking en el navegador, sin escribir pedidos ni ventas en Supabase. Con valores ficticios de 12, 8 y 4 unidades, el panel ordenó los productos y la tienda los mostró primero con distintivos #1, #2 y #3. Al retirar la interceptación y recargar, el catálogo volvió al orden real sin ventas.
- Se compiló `styles.css` y se verificó que carga correctamente al servir la página por HTTP. Abrir la página directamente como `file://` no permitió al navegador de prueba cargar el CSS local; esto no afecta el despliegue habitual servido por HTTP/HTTPS.
- Se probó el tema claro inicial, el cambio al tema oscuro y el regreso al claro. En la vista móvil utilizada para la prueba no hubo desbordamiento horizontal; el campo para adjuntar una foto y la fila de calificación se ajustan al ancho disponible.
- El flujo local ahora incluye cotización manual del envío, cálculo del total final, carga privada del comprobante y domicilio, y verificación administrativa antes de “En preparación”. El propietario informó que actualizó la BD; una consulta de lectura confirmó las columnas nuevas y el RPC de ranking respondió sin error, vacío. Los RPC de pedidos son reconocidos por la API y denegados al rol anónimo, como corresponde.
- Se probó el selector en la interfaz local sin enviar pedidos: aparecen las cinco opciones; “Otra” muestra y exige el detalle, y al cambiar a un método estándar el campo se oculta y se limpia. También se verificaron las etiquetas que se mostrarían para métodos estándar, “Otra” y pedidos anteriores. No se llamó a `create_order` ni se crearon o modificaron pedidos.
- La interfaz usa la configuración de Supabase del proyecto, pero no se confirmó que sea staging. No se probó el flujo con sesión autenticada ni se hicieron escrituras o cargas de archivos. Validar la cotización, el comprobante y la verificación en staging antes de publicar.
- En una prueba anterior se simuló un pedido pendiente en la bandeja entonces llamada “Pedidos por revisar”; ese flujo previo permitía aceptarlo directamente. La implementación actual exige cotización, comprobante y verificación, pero aún requiere validación integral en staging. El panel se actualiza cada 20 segundos, al volver a la pestaña y desde “Actualizar pedidos”.
- Se verificó la animación de entrada: dura 480 ms con movimiento normal y queda desactivada cuando el navegador indica `prefers-reduced-motion: reduce`.
- El logo tiene una animación de entrada de 560 ms con un pequeño zoom y resplandor naranja tenue; también se desactiva con `prefers-reduced-motion: reduce`.
- La sintaxis del JavaScript inline volvió a validarse con Node.js. Las pestañas cambian correctamente. Antes de que el propietario actualizara la BD, faltaba `reviews.is_pinned`; después, el foro cargó correctamente y mostró que aún no hay publicaciones.
- Se hicieron lecturas sin escritura: el RPC de resumen de reacciones respondió correctamente con una lista vacía y la lectura pública de respuestas tampoco devolvió error.
- Los dos scripts externos se fijaron a versiones exactas y sus hashes SHA-384 se calcularon sobre los recursos descargados. Tras el cambio, el navegador cargó la aplicación sin errores de integridad. El error anterior del foro por `reviews.is_pinned` desapareció después de que el propietario actualizara la BD.
- El navegador cargó `favicon.svg` desde la ruta local y comprobó que la imagen vectorial se puede decodificar.
- El pinning y SRI reducen el riesgo de que un CDN cambie silenciosamente el script, pero no protegen contra comprometer el paquete fijado, el dominio, DNS, hosting ni las cuentas administrativas. La política CSP y los controles de registrador/DNS/hosting requieren una revisión adicional.
- Se probaron en el navegador, con datos ficticios y sin escrituras, las tarjetas del foro: dos publicaciones, orden destacado primero, contador y estado del “Me gusta”, respuesta visible y formulario para cuenta aprobada. También se simuló la lista administrativa: una aprobación actual aparece en “Aceptados hoy”, otra anterior queda en el historial y la búsqueda la encuentra.
- Se verificó con Node.js que el corte de fecha convierte a la zona horaria de Córdoba y calcula la siguiente medianoche local; la actualización visual se programa para ese momento sin borrar perfiles ni cambiar sus permisos.
- La pestaña “Mis pedidos” se probó en el navegador con pedidos ficticios en cuatro estados: se mostraron cuatro tarjetas dentro de los tres grupos; también se comprobó que al simular el cierre de sesión vuelve a “Tienda” y oculta la pestaña privada. No se consultaron ni modificaron pedidos reales.
- No se confirmó que la BD actualizada sea staging ni se probaron escrituras con una cuenta aprobada. Antes de publicar, validar en staging la creación y retirada de destacados, respuestas, reacciones, permisos de cuentas no aprobadas y el cambio de día de Córdoba.
- No se creó una venta de prueba persistente; por eso todavía falta comprobar el incremento del ranking tras aceptar una venta, la exclusión de pedidos pendientes/rechazados y el reinicio real del período.
- La carga inicial puede mostrar los productos HTML de ejemplo antes de que termine de cargar la lista desde Supabase. Se debe revisar para evitar que esos productos temporales se confundan con el catálogo final.
- El build local de Tailwind genera `styles.css`; se eliminó la dependencia del CDN de Tailwind. El build aún avisa que su base de Browserslist está desactualizada, una advertencia de mantenimiento de dependencias, no del sitio desplegado.
- La implementación no incluye todavía ventas presenciales, rentabilidad, costo de producción ni ranking por ingresos. El volumen vendido no equivale a margen.
