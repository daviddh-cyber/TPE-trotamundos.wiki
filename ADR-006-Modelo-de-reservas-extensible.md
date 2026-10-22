# ADR-006: Modelo de reservas con núcleo común y detalles por tipo

- **Estado:** aceptada
- **Fecha:** 2026-10-22
- **Iteración:** [[Iteración 2]], paso 4 (decisión 4.3)

## Contexto y problema
Trotamundos maneja reservas de distintos tipos (vuelos, hoteles, autos), y a futuro deberá sumar trenes y autobuses (W-1, EV-1). Cada tipo tiene datos propios (número de vuelo, tipo de habitación, modelo de auto), pero el panel necesita tratarlas a todas por igual para ordenarlas y agruparlas en viajes. Hay que decidir cómo modelarlas.

## Drivers de la decisión
- EV-1: agregar un nuevo medio de transporte en ≤ 20 días-persona, sin modificar el núcleo de gestión de viajes.
- RF-13: agrupar reservas de cualquier tipo en viajes.
- R-4: modelo simple de implementar en el prototipo.

## Opciones consideradas
1. Una clase por tipo de reserva (herencia)
2. Núcleo común + detalles por tipo

## Decisión
**Opción elegida: núcleo común + detalles por tipo.** Todas las reservas comparten los datos que usa el panel: tipo, proveedor, código, fechas, origen, destino y estado. Lo específico de cada tipo se guarda en un campo `detalles` (columna JSONB en PostgreSQL), validado con un esquema por tipo. Ver el modelo en la [[Iteración 2]], sección 6.1.

### Consecuencias
- **Positiva:** agregar trenes = un nuevo valor en `TipoReserva`, su esquema de detalles y un adaptador. La agrupación en viajes, la API y la base de datos no cambian (EV-1).
- **Positiva:** el panel trata todas las reservas de la misma forma, sin importar su tipo.
- **Negativa:** los datos de `detalles` no se validan con el sistema de tipos de Java, sino con un esquema. Un error en el esquema se detecta en tiempo de ejecución, no al compilar.
- **Negativa:** consultar por un campo específico de un tipo (por ejemplo, todas las reservas de un número de vuelo) es menos directo.

## Pros y contras de las opciones

### Una clase por tipo (herencia)
- **Bueno:** cada tipo tiene sus campos validados por el compilador.
- **Malo:** cada tipo nuevo exige una clase nueva, cambios en la base de datos y en la API.

### Núcleo común + detalles
- **Bueno:** los tipos nuevos se suman sin tocar el núcleo.
- **Malo:** validación menos estricta de los datos específicos.