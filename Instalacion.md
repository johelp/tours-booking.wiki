# Instalación

## Requisitos del servidor

| Requisito | Mínimo | Recomendado |
|---|---|---|
| PHP | 8.1 | 8.2+ |
| WordPress | 6.0 | 6.4+ |
| MySQL | 5.7 | 8.0+ |
| Composer | 2.x | 2.x |

PHP 8.1 es un mínimo real, no aspiracional — la generación del QR del voucher depende de una librería que lo exige.

## Instalación del plugin

1. Generar `vendor/` localmente antes de empaquetar (no viaja en el repositorio de git):
   ```bash
   composer install --no-dev --optimize-autoloader
   ```
2. Compilar el widget de reserva, si se tocó algo de `react-src/`:
   ```bash
   cd react-src && npm install && npm run build
   ```
3. Subir la carpeta del plugin a `wp-content/plugins/` del sitio.
4. **WordPress Admin → Plugins → Activar.**

Al activarse se crean automáticamente:
- Las tablas propias en la base de datos
- El rol **Tour Manager**
- Los cron jobs de tareas diarias y horarias (recordatorios, reseñas, vencimiento de reservas pendientes)

> Al actualizar una instalación existente (subiendo un ZIP nuevo), usar siempre **"Reemplazar el actual con el subido"** — nunca desinstalar el plugin viejo antes de subir el nuevo, porque eso borra la configuración guardada (incluidas las claves de pago).

## Configurar la pasarela de pago

### Stripe

1. **TourFlow → Configuración**, pegar las claves (test y live).
2. En el dashboard de Stripe, configurar un webhook apuntando a:
   ```
   https://tudominio.com/wp-json/amir/v1/bookings/stripe-webhook
   ```
   escuchando `payment_intent.succeeded`, `payment_intent.payment_failed` y `charge.refunded`.
3. Copiar el **Webhook Secret** (`whsec_…`) a la configuración del plugin.

### Mercado Pago

Mismo lugar (**TourFlow → Configuración**), eligiendo Mercado Pago como pasarela activa — útil quien cobra en una moneda donde Stripe no liquida bien.

## Crear el primer tour

1. **TourFlow → Tours → Nuevo tour.**
2. Completar título, imagen principal, galería, horarios, precios, punto de encuentro y días operativos.
3. Publicar.

El tour queda disponible en `/tour/nombre-del-tour/` (ficha) y `/tours/` (listado), y se puede embeber en cualquier página con `[flow_booking tour_id="X"]` — ver **[Shortcodes](Shortcodes)**.

## Crear un usuario operador

Un usuario con el rol **Tour Manager** entra directo al panel de gestión propio (`/gestor/`) en vez de a wp-admin — ver **[Panel de gestión](Panel-de-gestion)**.

## Despliegue en hosting compartido (cPanel y similares)

La mayoría de los hostings compartidos no dan acceso a Composer por SSH. El flujo correcto es generar `vendor/` en una máquina local y **sí incluirlo** dentro del ZIP que se sube — el `.gitignore` del repositorio solo aplica al control de versiones, no al artefacto final de despliegue.

Es recomendable además deshabilitar el pseudo-cron de WordPress y usar un cron real del hosting apuntando a `wp-cron.php`, para que las tareas programadas (recordatorios, vencimiento de reservas) corran de forma confiable.
