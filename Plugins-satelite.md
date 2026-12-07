# Plugins satélite

TourFlow extiende funcionalidad opcional o específica de un negocio a través de **plugins satélite** — plugins de WordPress separados, instalados junto al núcleo, que se enganchan a puntos de extensión ya existentes (`apply_filters()`, `do_action()`) en vez de modificar el código del núcleo.

## Por qué este patrón

El núcleo recibe actualizaciones frecuentes y corre en varios sitios a la vez. Meter una integración puntual (una pasarela de pago local, un formato de email de una marca particular) directo en el núcleo arriesga romper algo para todos los demás sitios en la próxima actualización. Un plugin satélite aísla ese riesgo: se actualiza, se prueba y se desactiva de forma completamente independiente.

## Tipos de satélite ya construidos

### Pasarelas de pago

Implementan la interfaz `PaymentGatewayInterface` del núcleo y se registran vía un filtro — el controlador de pagos del núcleo no necesita saber qué pasarelas existen. Permite sumar una pasarela regional (por ejemplo, para un país donde Stripe o Mercado Pago no son la opción natural) sin tocar el flujo de checkout.

### Notificaciones

Se enganchan a los hooks de ciclo de vida de una reserva (`nueva reserva confirmada`, `cancelación`, `solicitud pendiente`) para disparar un canal propio — por ejemplo, notificaciones push vía Web Push nativo, sin depender de un servicio de terceros.

### Automatización saliente

Despachan webhooks firmados hacia herramientas de automatización externas (Zapier, Make, n8n) en los mismos eventos de ciclo de vida, con reintentos y verificación de firma — para que un negocio conecte TourFlow a su propio flujo de trabajo sin que el núcleo necesite saber nada sobre esa herramienta en particular.

### Personalización de contenido

Permiten reemplazar la plantilla HTML completa de los emails transaccionales y del voucher PDF, en vez de solo los textos — vía un filtro aditivo que el núcleo expone sin acoplarse a ningún diseño en particular.

### Conectores de solo lectura

Exponen el catálogo (tours, habitaciones, disponibilidad) a un consumidor externo — por ejemplo, un asistente conversacional — reusando las mismas rutas REST públicas que ya expone el núcleo, sin lógica de negocio duplicada. Este tipo de satélite nunca crea una reserva directamente: devuelve el link real al flujo de pago para que el cliente la complete en el sitio.

## El patrón, en una frase

Un plugin satélite nunca reescribe lógica del núcleo — solo escucha sus hooks o llama a su API pública. Si el núcleo no expone todavía el punto de extensión necesario, se agrega un filtro o una acción nueva, aditiva, y recién entonces se construye el satélite sobre eso.
