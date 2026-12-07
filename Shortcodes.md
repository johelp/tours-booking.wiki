# Shortcodes

Todos los shortcodes usan el prefijo `flow_`. Los nombres viejos con prefijo `amir_` siguen funcionando como alias de compatibilidad — no hace falta migrar contenido ya publicado.

## Reserva

```
[flow_booking tour_id="X"]                Widget de reserva clásico para el tour X
[flow_booking tour_id="X" lang="en"]      Mismo widget, en inglés
[flow_tour_dates tour_id="X"]             Pills de fechas disponibles de un tour, clickeables
[flow_booking_variants tour_ids="1,2,3"]  Elegir entre varias variantes de un mismo producto
```

## Catálogo

```
[flow_tour_list]                          Grilla de todos los tours activos
[flow_tour_list lang="en" layout="list"]  Grilla o lista, en el idioma indicado
[flow_room_list]                          Grilla de habitaciones (Pro Max)
[flow_spots_left tour_id="X"]             Chip de urgencia con el cupo real restante
[flow_search_bar]                         Barra de búsqueda que redirige a [flow_explore] (Pro Max)
```

## Flujos combinados (Pro Max)

```
[flow_discovery]                          Flujo con tour o habitación preseleccionado + upsell
[flow_discovery mode="room"]              Mismo flujo, arrancando por habitaciones
[flow_explore]                            Flujo de búsqueda-primero, standalone
```

## Verificación y post-venta

```
[flow_verify_booking]                     Página pública de verificación de una reserva
                                           (requiere ?ref= junto con ?token= o ?email=)
[flow_product addon_id="X"]               Venta suelta de un producto digital, sin reservar un tour
[amir_wishlist]                           Lista de interés para tours todavía en borrador
```

La página con `[flow_verify_booking]` se crea automáticamente al activar el plugin.

## Elementor

Además de los shortcodes, el plugin registra widgets propios de Elementor ("Botón Reservar Tour", "Tarjeta de Tour") y Dynamic Tags (precio desde, duración, edad mínima, foto principal) para usar con Loop Builder.
