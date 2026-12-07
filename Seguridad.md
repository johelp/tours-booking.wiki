# Seguridad

## Acceso público a una reserva

Las reservas se identifican con una referencia **secuencial** (`TF-2026-00001`, `-00002`, …) — nunca es suficiente por sí sola para autorizar el acceso a los datos de un cliente, porque es adivinable. Todo endpoint público que devuelve datos de una reserva (verificación, cancelación, descarga del voucher) exige una de estas dos credenciales:

- **`access_token`** — valor aleatorio generado por reserva, incluido en los links de email, en el QR del voucher y en el link de descarga del PDF. Es la credencial fuerte y la que se usa siempre que es posible.
- **email del cliente** — alternativa más débil, se mantiene por compatibilidad en flujos donde el token todavía no llega.

## Rate limiting

Los endpoints públicos aplican throttling por IP para frenar intentos de fuerza bruta contra referencias de reserva consecutivas.

## Pagos

- Los webhooks de las pasarelas de pago están firmados y se verifican antes de procesar cualquier evento.
- Confirmar una reserva vía API siempre se verifica contra el estado real del pago en la pasarela — nunca se confía en que el cliente avise "ya pagué" sin esa verificación.
- Las operaciones que afectan dinero (confirmar, cancelar con reembolso, registrar un cobro) son atómicas a nivel de base de datos, para evitar condiciones de carrera (dos requests simultáneos duplicando un cobro o un reembolso).

## Acceso administrativo

- Toda pantalla de administración exige nonce de WordPress y la capability correspondiente (`current_user_can()`) — nunca depende solo de que el ítem de menú esté oculto.
- El panel de gestión propio (`/gestor/`) usa una cookie de sesión separada de wp-admin, con su propia verificación de rol en cada request.

## Buenas prácticas generales del código

- Todas las consultas a la base de datos usan `$wpdb->prepare()`.
- PHP 8.1 como mínimo real (no aspiracional), por una dependencia directa de la generación de PDF/QR.
- El esquema de base de datos se versiona junto con el código (`AMIR_DB_VERSION`) — cualquier cambio de esquema se aplica tanto a instalaciones nuevas como a instalaciones existentes vía una migración explícita, nunca asumiendo que ya se recreó la tabla desde cero.
