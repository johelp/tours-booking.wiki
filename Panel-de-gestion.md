# Panel de gestión

TourFlow incluye un panel de operación propio, separado por completo de wp-admin — pensado para que quien gestiona el día a día de un negocio de tours no necesite entrar nunca al admin de WordPress.

## Por qué existe

wp-admin está pensado para administrar un sitio, no un negocio de reservas. El panel de gestión reutiliza la misma lógica de cada pantalla (reservas, calendario, disponibilidad) pero con su propio login, su propio layout, y acceso recortado según el rol de quien entra.

## Acceso

- Ruta: `/gestor/`
- Login propio, con cookie separada de la sesión de wp-admin
- Un usuario con el rol **Tour Manager** entra directo acá al iniciar sesión

## Secciones

| Sección | Qué permite |
|---|---|
| Dashboard | Resumen del día: reservas, llegadas, salidas, accesos rápidos |
| Tours | Alta y edición de tours, sin pasar por el editor nativo de WordPress |
| Habitaciones *(Pro Max)* | Alta y edición de habitaciones |
| Reservas | Listado, detalle y acciones (confirmar, cancelar, reprogramar, marcar saldo cobrado) |
| Calendario | Vista mensual de check-ins/check-outs y personas por día |
| Disponibilidad | Reglas de bloqueo/permiso por tour, con vista previa de calendario |
| Modo campo | Escaneo de voucher por QR, para validar una reserva en el punto de encuentro |
| Partners | Alta de partners, links/QR de tracking, comisiones |
| Liquidación | Ledger de comisiones a pagar a proveedores y partners |

## Roles con acceso recortado

Además del Tour Manager (acceso completo al panel), existen roles más angostos para personal de campo o de cobro — pensados para alguien que solo necesita ver quién llega y cuándo, sin ver montos ni gestionar tours:

- Un rol de **solo consulta**: reservas, contacto del cliente, requerimientos especiales
- Un rol que suma la posibilidad de **ver y marcar saldos pendientes como cobrados**, sin ver el detalle completo de pagos

Ninguno de los dos ve precios totales, IDs de transacción ni reembolsos — esa información queda reservada al Tour Manager.

## Diseño responsive

El panel está pensado mobile-first: el menú lateral se comporta como un drawer off-canvas en celular, y las pantallas de uso más frecuente en el día a día (Reservas, Calendario) priorizan la vista en una sola columna antes que la de escritorio.
