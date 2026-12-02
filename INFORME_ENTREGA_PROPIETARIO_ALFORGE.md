# ALFORGE 3D STUDIO
## Informe de entrega para el propietario

**Fecha:** 1 de diciembre de 2026  
**Objetivo:** explicar qué contiene la página, cómo se usa y cuáles de las necesidades actuales del emprendimiento cubre.

## Resumen ejecutivo

La página reúne en un solo lugar un catálogo en línea, la recepción y gestión de pedidos, la comunicación con clientes y herramientas básicas de seguimiento comercial. Permite mostrar productos que se fabrican a pedido sin afirmar que están disponibles en stock y facilita que personas fuera del círculo cercano conozcan la oferta mediante un enlace compartible.

La solución es una base para vender y organizar el trabajo, no todavía un sistema integral de producción, logística, cobro o contabilidad. La mayor parte de la operación —confirmar el pedido, acordar el pago y coordinar entrega o retiro— continúa bajo gestión directa de ALFORGE.

## Qué contiene la página y la cuenta

### Para quienes visitan la tienda

- Catálogo con búsqueda y filtros por categoría.
- Tema claro cálido como presentación inicial, con opción para cambiar al tema oscuro y conservar la preferencia.
- Entrada suave del contenido y del logo al abrir la página, con un leve resplandor naranja en el logo; ambos efectos respetan la preferencia de movimiento reducido del dispositivo.
- Favicon del navegador creado con el símbolo vectorial del logo AL FORGE.
- Fichas de producto con nombre, descripción, precio e imagen o modelo 3D cuando se cargan esos recursos.
- Posibilidad de mostrar precios mayoristas y promociones por producto.
- Carrito para reunir productos y enviar una solicitud de pedido.
- Selector de método de entrega: Google Moto o envío a coordinar en Córdoba, Vía Cargo o Andreani para el resto del país, u otra opción escrita por el cliente.
- El cliente informa localidad y código postal al pedir; el costo de envío se cotiza aparte y se muestra antes del pago.
- Después de la cotización, el cliente adjunta el comprobante y la dirección completa desde “Mis pedidos”.
- Consulta por producto y canal de mensajes con ALFORGE.
- Pestaña de foro separada de la tienda, con publicaciones calificadas, imagen opcional, respuestas y reacciones “Me gusta”.
- Ranking visible de los tres productos con más unidades vendidas en pedidos web durante los últimos 90 días.

### Para clientes registrados

- Registro e inicio de sesión.
- Las cuentas nuevas quedan pendientes hasta que el administrador apruebe o rechace el acceso.
- Las cuentas aprobadas pueden solicitar pedidos y consultar sus pedidos y mensajes.
- La pestaña “Mis pedidos” agrupa las solicitudes pendientes de pago, los pedidos en curso y el historial; se abre automáticamente después de enviar un pedido y permite actualizar la lista.
- Notificaciones relacionadas con la actividad de la cuenta y los pedidos.

### Para el administrador

- Crear y mantener productos, imágenes y modelos 3D.
- Definir precios mayoristas y promociones individuales. La promoción comienza al guardarla y vence según la duración configurada; no se programa para una fecha futura ni se aplica como campaña a varios productos.
- Aprobar o rechazar cuentas nuevas.
- Consultar por separado las cuentas aprobadas durante el día y el historial de aprobaciones. El corte diario usa la medianoche de Córdoba; no borra cuentas ni les quita autorización.
- Destacar varias publicaciones del foro; cada una permanece arriba hasta que el administrador quite el destacado.
- Cotizar el envío, revisar los comprobantes y aceptar el pedido para ponerlo “En preparación” solo después de verificar el pago.
- Rechazar pedidos con un motivo y gestionar fechas estimadas, preparación y entrega desde bandejas separadas por estado.
- La bandeja de pedidos se actualiza automáticamente cada 20 segundos y al volver a la pestaña; también se puede actualizar manualmente.
- Consultar gráficos de ventas de productos (subtotal, sin envío) en pedidos aceptados y entregados: últimos siete días y resumen por mes.
- Consultar el top 3 de productos por unidades vendidas en la web y reiniciar la fecha de inicio del seguimiento sin borrar pedidos.
- Atender consultas de clientes desde la bandeja de mensajes.
- Los scripts externos de la tienda usan versiones fijas y verificación SRI para detectar si el contenido descargado no coincide con lo revisado.

### Información y archivos gestionados

La aplicación se conecta a Supabase para guardar perfiles, productos, pedidos, notificaciones, publicaciones y sus respuestas y reacciones, y conversaciones. También utiliza almacenamiento para imágenes de productos, imágenes de conversaciones, fotos del foro y comprobantes históricos.

Este informe no contiene nombres de usuario, contraseñas, claves, alias de pago ni otros datos de acceso. Esos datos deben administrarse por separado y no compartirse en documentos públicos.

## Cómo sería una compra

1. El cliente explora el catálogo y agrega productos al carrito.
2. Para solicitar un pedido, inicia sesión con una cuenta aprobada.
3. El cliente indica su preferencia de entrega. Si elige “Otra opción”, puede describirla.
4. La solicitud queda pendiente de cotización; no equivale a una venta confirmada ni a un pago recibido. El subtotal solo incluye productos.
5. ALFORGE confirma disponibilidad y registra el costo de envío. La página muestra el total final (productos + envío) y notifica al cliente.
6. El cliente entra en la pestaña “Mis pedidos”, coordina el pago con ALFORGE y, tras pagarlo, adjunta el comprobante y la dirección completa en la tarjeta de “Pendientes de pago”.
7. El administrador revisa el comprobante. Solo al verificar el pago puede aceptar el pedido, establecer una fecha estimada y pasarlo a “En preparación”.
8. El cliente consulta el estado y la fecha estimada; el administrador actualiza el pedido hasta marcarlo como entregado.

No hay cobro integrado ni alias de pago configurado: el pago se coordina manualmente. El comprobante se guarda en almacenamiento privado y el domicilio completo se solicita únicamente después de cotizar.

## Necesidades del emprendimiento que la página ayuda a cubrir

| Necesidad observada | Apoyo que ofrece la página | Alcance actual |
| --- | --- | --- |
| Depender de una sola red social para mostrar el trabajo | Catálogo central que se puede compartir desde redes y otros canales | La página no genera por sí sola visitas ni reemplaza la difusión |
| Vender productos personalizados y distintos entre sí | Permite publicar modelos, precios e imágenes y conversar sobre consultas | No tiene un cotizador automático para diseños personalizados |
| Priorizar Córdoba y ampliar entregas | El cliente indica método, localidad y código postal; el administrador registra el costo de envío | La cobertura y tarifa se confirman manualmente; no hay integración con transportistas |
| Administrar promociones | El administrador puede activar una oferta individual por un plazo definido | No tiene calendario de temporadas ni campañas grupales |
| Identificar qué productos generan más interés/ventas web | El ranking prioriza los tres productos con más unidades en pedidos confirmados | No incorpora ventas presenciales ni calcula margen |
| Mantener ordenado el panel de aprobación | Presenta las cuentas aprobadas hoy y conserva las anteriores en un historial con búsqueda | No elimina cuentas ni modifica su autorización; aprobaciones antiguas sin fecha quedan identificadas como fecha desconocida |
| Evitar que la comunidad alargue la página de tienda | El foro va en una pestaña independiente, con destacados, respuestas, reacciones y páginas de 10 publicaciones | Solo cuentas aprobadas pueden publicar, responder y reaccionar; requiere activar las nuevas tablas y permisos |
| Ordenar pedidos mientras crece la demanda | El panel separa pedidos por estado y permite gestionar fechas estimadas | No estima carga de trabajo ni capacidad de las impresoras |

El ranking cuenta unidades incluidas en pedidos aceptados o entregados, durante los últimos 90 días y desde la fecha de inicio del seguimiento. Las ventas presenciales no se suman automáticamente.

## Estado actual de los datos

- La base fue preparada para la aplicación y el propietario informó que la actualizó.
- El propietario indicó como opciones de entrega Google Moto o envío a coordinar en Córdoba, y Vía Cargo o Andreani para el resto del país. No se cargan tarifas; disponibilidad y costo deben confirmarse manualmente.
- El catálogo observado contiene productos de muestra: Filamento PLA Premium, Hotend V6, martillo y porta servilletas navideños. No deben confundirse con el catálogo comercial definitivo.
- Las categorías y algunos textos visibles todavía describen una tienda de insumos de impresión 3D, no el catálogo de productos fabricados por ALFORGE.
- En las pruebas observadas no había pedidos ni ventas web que clasificar; el ranking real se encontraba vacío.
- El propietario informó que actualizó la BD. La última lectura desde la página confirmó que el foro carga sin error y que no hay publicaciones; también respondieron las lecturas públicas de respuestas y del resumen de reacciones. No se hicieron escrituras ni se confirmó si la conexión es staging.
- Las ventas históricas compartidas como referencia —llaveros 100, lagartijas 60, ranitas 40, chops 15 y Tumbitas 5— no se cargaron en el sistema porque no se conocen fechas exactas y se acordó iniciar el seguimiento web desde cero.
- La simulación del ranking se hizo en el navegador con respuestas ficticias; no agregó pedidos ni ventas a la base.

## Qué no resuelve todavía

- **Inventario y producción:** no registra stock, filamento/materiales, horas de impresión, cola de producción ni disponibilidad de cada máquina.
- **Personalización y cotización:** no calcula precios por tamaño, colores, material, diseño o complejidad; el equipo debe cotizar esos trabajos manualmente.
- **Entregas y envíos:** no calcula tarifas, valida cobertura, integra transportistas ni da seguimiento a paquetes. ALFORGE registra manualmente el costo y la página solicita el domicilio completo después de la cotización.
- **Pagos:** no procesa pagos en línea ni confirma automáticamente el cobro. El administrador debe verificar el comprobante antes de poner el pedido en preparación.
- **Rentabilidad:** los reportes muestran importes de pedidos, no costos de material, tiempo, comisiones, impuestos o margen neto.
- **Ventas presenciales:** no existe un registro específico para incorporar automáticamente ferias, eventos o ventas callejeras al ranking.
- **Formalización:** no reemplaza asesoramiento legal, facturación, obligaciones fiscales ni contabilidad.

## Recomendaciones antes de abrirla al público

1. Reemplazar los productos de muestra, sus precios, imágenes y modelos por el catálogo real que ALFORGE quiera publicar.
2. Cambiar las categorías y textos de “insumos” por familias de productos propias del emprendimiento; definir si cada publicación es un producto listo para encargar o un ejemplo personalizable.
3. Indicar con claridad qué datos necesita ALFORGE para cotizar un diseño personalizado, cuáles son los plazos habituales y cómo se coordinan entrega y retiro.
4. Proteger las cuentas del registrador del dominio, DNS, hosting y Supabase con MFA, contraseñas únicas y correo de recuperación protegido. Activar bloqueo de dominio y renovación automática, y limitar los dominios permitidos de autenticación de Supabase a los dominios oficiales.
5. Confirmar que solo las cuentas previstas (incluido el propietario) tengan rol de administrador y probar las políticas RLS con cuentas anónimas, pendientes, aprobadas y administrativas. La clave publicable del navegador puede ser visible; nunca incluir una clave `service_role` en la página.
6. Definir qué métodos de pago se ofrecerán y compartir los datos únicamente por el canal acordado con el cliente.
7. Ejecutar el SQL actualizado en un proyecto Supabase de pruebas separado y probar allí el flujo completo de cotización, envío del comprobante, permisos del almacenamiento privado y verificación administrativa, además del foro.
8. En staging, probar destacados, respuestas y reacciones con cuentas aprobadas y no aprobadas; comprobar el corte de medianoche de Córdoba y que el historial conserve las cuentas anteriores.
9. Hacer una prueba completa de cuenta y pedido en ese entorno, incluyendo el rechazo y la verificación del comprobante; no usar pedidos de prueba en la base real ni en el período real del ranking.
10. Cuando la tienda, el catálogo y las migraciones estén listos, aplicar el SQL en producción, reiniciar el seguimiento desde el panel y publicar `index.html` y `styles.css` juntos mediante HTTP/HTTPS.

## Evolución sugerida

**Primera etapa — catálogo y operación local:** adaptar categorías, contenidos, productos y políticas de pedido para Córdoba; comenzar a registrar pedidos reales y medir el flujo.

**Segunda etapa — decisiones comerciales:** reunir precios y costos variables, horas de producción y demanda por temporada; con esos datos evaluar descuentos, márgenes y capacidad.

**Tercera etapa — expansión:** evaluar envíos, cobertura provincial/nacional, registro de ventas presenciales, control de capacidad y, si conviene, un medio de pago integrado.

La recomendación es validar primero el proceso local y los costos reales. Así, la expansión se apoya en información del negocio y no en supuestos.

## Documento relacionado

El [informe técnico de trabajo](./INFORME_RANKING_VENTAS.md) registra las decisiones de implementación, pruebas realizadas y limitaciones técnicas.
