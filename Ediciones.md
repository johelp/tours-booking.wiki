# Ediciones

TourFlow se distribuye en tres ediciones que comparten el mismo núcleo de código — una edición más alta nunca reemplaza lógica de la anterior, solo habilita módulos adicionales.

## Lite

Lo esencial para operar un negocio de tours con reservas online:

- Calendario y disponibilidad por tour, horario y temporada
- Reservas con pago online (Stripe o Mercado Pago)
- Cupones de descuento
- Emails transaccionales (confirmación, recordatorio, cancelación)
- Voucher PDF con QR de verificación
- Panel de gestión propio (`/gestor/`), con lo esencial del día a día

## Pro

Todo lo de Lite, más lo necesario para operar con terceros:

- **Proveedores externos** — tours de terceros que el operador revende con margen propio; la reserva queda pendiente de aprobación del proveedor antes de cobrarse, con ledger de liquidación
- **Partners** — links/QR de tracking con comisión, para afiliados o puntos de venta externos
- Lista de interés para tours todavía en borrador (avisar cuando se publique)
- Cupones y reportes más avanzados

## Pro Max

Todo lo de Pro, más el motor completo para un negocio con alojamiento y catálogo amplio:

- **Habitaciones** — CPT propio, disponibilidad por temporada, reprogramación de check-in/check-out
- **Carrito combinado** — tour + habitación + extras bajo un solo checkout y un solo pago
- **Flujos de búsqueda** — "Discovery" (tour o habitación preseleccionado, con upsell) y "Explorar" (búsqueda-primero, estilo motor de reservas de hospedaje)
- **Extras globales y productos digitales** — servicios o descargables que no pertenecen a ningún tour en particular, ofrecidos en el paso de extras de cualquier flujo
- Módulos activables desde Configuración, para poder apagar partes de Pro Max en una instalación que no los necesita sin perder los datos

## Qué no cambia entre ediciones

El namespace, el esquema de base de datos del núcleo y la API REST base son los mismos en las tres — una edición más alta simplemente agrega tablas y rutas propias (prefijo `flow_*` / `flow/v1`) sin tocar lo que ya existe. Esto hace que actualizar de una edición a otra sea, en términos de datos, no destructivo.
