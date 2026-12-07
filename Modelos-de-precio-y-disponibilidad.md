# Modelos de precio y disponibilidad

## Modelos de precio

### Per-cápita

Precio por tipo de persona (adulto / niño / bebé). La capacidad del horario se controla sumando `adultos + niños + bebés` reservados contra el cupo máximo.

### Grupo

Precio fijo por rango de personas (por ejemplo: 1-2 personas → $X, 3 → $Y, 4 → $Z). Una reserva de este tipo bloquea el horario completo — es un tour privado, no se mezcla con otra reserva en el mismo horario.

### Opciones con nombre (precio fijo)

Variantes de precio fijo con nombre dentro de un mismo tour (por ejemplo, "Opción 1" / "Opción 2", cada una con su propio precio total) — útil para catálogos vendidos por pieza en vez de por persona, sin tener que modelar cada variante como un tour separado. Cada opción puede tener, además, un cupo propio independiente del cupo general del tour.

### A cotizar ("armá tu tour")

Tours sin precio fijo, donde el cliente describe lo que necesita y el operador cotiza manualmente antes de mandar el link de pago. No pasan por el motor de precios ni bloquean cupo hasta que se cotizan.

## Motor de disponibilidad

Las fechas se controlan con reglas de **bloqueo** o **permiso**, cada una con una prioridad — la regla de mayor prioridad que aplica a una fecha determina el resultado.

```
Ejemplo: un tour bloqueado los miércoles, excepto en junio

Regla 1: bloquear, miércoles, prioridad 10, sin rango de fechas
  → bloquea todos los miércoles, siempre

Regla 2: permitir, miércoles, prioridad 20, del 1 al 30 de junio
  → permite los miércoles de junio

Resultado: en junio gana la regla de prioridad 20 → se permite
           fuera de junio solo aplica la regla 1 → se bloquea
```

Esto permite modelar casi cualquier calendario real (temporada alta/baja, días cerrados, excepciones puntuales) sin necesitar una regla por cada día del año.

## Cupo por salida (Pro Max)

Además del cupo por horario, una "salida" (un tour en una fecha, sumando todos sus horarios) puede tener un **cupo máximo compartido** entre horarios, y un **mínimo** que solo dispara un aviso al operador — nunca bloquea ni cancela nada por sí solo.

## Política de cancelación

Por defecto, el reembolso se calcula según cuánto falta para el tour:

| Antelación | Cargo | Reembolso |
|---|---|---|
| 7+ días | 0% | 100% |
| 3-6 días | 50% | 50% |
| 0-2 días | 100% | 0% |

Cada tour puede además tener su propia política configurada (en días o en horas exactas hasta el horario reservado) en lugar de la regla estándar. La política vigente al momento de la reserva queda guardada junto con ella — cambiar la política del tour después no afecta reservas ya hechas.
