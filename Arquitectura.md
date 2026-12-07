# Arquitectura

## Namespaces

El código convive en dos namespaces:

- **`AmirBooking\`** — el núcleo original (tours, reservas, disponibilidad, precios, emails, panel de admin clásico). Prefijo de tablas `wp_amir_*`, prefijo de rutas REST `amir/v1`.
- **`TourFlow\`** — todo lo construido pensando en habitaciones, carrito combinado y el panel de gestión propio. Prefijo de tablas `flow_*`, prefijo de rutas REST `flow/v1`. Exclusivo de la edición Pro Max.

Esta separación existe porque el producto nació como un sistema de reservas de tours puro (`AmirBooking\`) y creció hacia un motor de reservas más amplio (habitaciones, extras, flujos de búsqueda) sin reescribir lo que ya funcionaba.

## Estructura de carpetas (resumen)

```
amir-booking.php                 # Entry point, constantes, autoloader
composer.json                    # Dependencias PHP (TCPDF/Dompdf, endroid/qr-code)

includes/
├── core/            # Motor de reservas, disponibilidad, precios, instalador de DB
├── cpt/              # Custom Post Type "tour" + sync a tablas propias
├── rooms/            # Habitaciones (Pro Max): CPT, disponibilidad, reservas
├── cart/             # Carrito multi-ítem (tour + habitación + extras), un solo checkout
├── api/              # Controladores REST
├── admin/            # Pantallas de wp-admin (Dashboard, Reservas, Calendario, etc.)
├── panel/            # Panel de gestión propio (/gestor/), fuera de wp-admin
├── emails/           # Despachador de emails + plantillas
├── payments/         # Interfaz de pasarela de pago + implementaciones (Stripe, Mercado Pago)
└── partners/         # Tracking de partners, comisiones

assets/
├── css/, js/         # Estilos y scripts — el widget de reserva se compila desde react-src/

react-src/            # Fuente React (Vite) del widget de reserva público
templates/            # Templates de WordPress para la ficha y el listado de tours
```

## Tablas de base de datos (núcleo)

| Tabla | Qué guarda |
|---|---|
| `wp_amir_tours` | Tours, con su info bilingüe |
| `wp_amir_tour_schedules` | Horarios de cada tour |
| `wp_amir_prices` | Precios por tipo de persona o por rango de grupo |
| `wp_amir_availability_rules` | Reglas de bloqueo/permiso con prioridad, por fecha y día de semana |
| `wp_amir_bookings` | Reservas — estado, datos del cliente, token de acceso público |
| `wp_amir_partners` | Partners con su token de tracking |
| `wp_amir_notifications` | Notificaciones internas para el operador |

En Multisite, cada sitio de la red tiene su propio juego de tablas (`wp_N_amir_*`). Pro Max suma tablas propias bajo el prefijo `flow_*` (habitaciones, disponibilidad de habitaciones, etc.).

## API REST (núcleo)

```
GET  /wp-json/amir/v1/tours                           Listado de tours activos
GET  /wp-json/amir/v1/tours/{id}                       Detalle de un tour

GET  /wp-json/amir/v1/availability/month?tour_id=&year=&month=
GET  /wp-json/amir/v1/availability/day?tour_id=&date=

POST /wp-json/amir/v1/bookings/quote                   Cotizar un precio
POST /wp-json/amir/v1/bookings                          Crear una reserva
GET  /wp-json/amir/v1/bookings/{ref}?token=|email=      Consultar una reserva
POST /wp-json/amir/v1/bookings/{ref}/cancel             Cancelar una reserva
GET  /wp-json/amir/v1/bookings/{ref}/pdf?token=|email=  Descargar el voucher PDF
POST /wp-json/amir/v1/bookings/stripe-webhook           Webhook de Stripe (firmado)
```

Pro Max suma su propio set bajo `flow/v1` para habitaciones, carrito y los flujos de búsqueda (Discovery/Explorar).

## El widget de reserva (frontend)

El widget que ve el cliente final (`react-src/`) es una aplicación React (Vite) que se compila a `assets/js/booking-widget.js` / `assets/css/booking-widget.css`. No se edita el archivo compilado directamente — se edita la fuente en `react-src/src/` y se corre `npm run build`.

## Un sistema, varios frontends posibles

Como toda la lógica vive detrás de la API REST, el mismo backend de TourFlow puede servir:

- El tema de WordPress donde vive el plugin (shortcodes, templates propios)
- Un frontend headless separado (Next.js, Astro, etc.) que solo consume la API
- Integraciones de solo lectura (bots, asistentes) vía un plugin satélite dedicado

Ver **[Plugins satélite](Plugins-satelite)** para el patrón de extensión sin tocar el núcleo.
