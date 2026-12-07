# TourFlow

**TourFlow** es un plugin de WordPress para gestionar reservas de tours y experiencias turísticas — calendario, pagos, habitaciones, proveedores externos y un panel de gestión propio, sin depender de WooCommerce ni de un SaaS externo.

Corre dentro del WordPress del operador (sitio único o Multisite), guarda sus propios datos en tablas propias, y expone una API REST que puede consumir tanto el propio tema de WordPress como un frontend headless separado.

## Navegación

- **[Arquitectura](Arquitectura)** — estructura del código, namespaces, tablas de base de datos, API REST
- **[Instalación](Instalacion)** — requisitos, pasos de instalación, configuración de pagos
- **[Ediciones](Ediciones)** — qué trae Lite, Pro y Pro Max
- **[Shortcodes](Shortcodes)** — referencia completa de shortcodes públicos
- **[Panel de gestión](Panel-de-gestion)** — el panel propio del operador, separado de wp-admin
- **[Modelos de precio y disponibilidad](Modelos-de-precio-y-disponibilidad)** — cómo se cotiza y se bloquea/permite una fecha
- **[Plugins satélite](Plugins-satelite)** — cómo se extiende TourFlow sin tocar el núcleo
- **[Seguridad](Seguridad)** — cómo se protege el acceso público a una reserva

## Qué resuelve

Vender experiencias turísticas no es lo mismo que vender productos de un catálogo: hace falta un calendario real (fechas, horarios, cupo), políticas de cancelación con reembolso parcial, combinaciones de tour + habitación + extras en un mismo checkout, y a veces un proveedor externo que tiene que aprobar la reserva antes de cobrarla. TourFlow construye todo esto como un plugin autocontenido, con pagos propios (Stripe o Mercado Pago) y sin comisión por reserva a una plataforma de terceros.

## Tres ediciones, un mismo núcleo

| | Lite | Pro | Pro Max |
|---|---|---|---|
| Calendario, reservas, pagos online | ✓ | ✓ | ✓ |
| Panel de gestión propio | ✓ | ✓ | ✓ |
| Proveedores externos y partners | | ✓ | ✓ |
| Habitaciones + carrito combinado | | | ✓ |
| Flujos de búsqueda (Discovery / Explorar) | | | ✓ |

Ver el detalle completo en **[Ediciones](Ediciones)**.
