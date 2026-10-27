# ADR-010: Despliegue activo-activo en varias regiones, con región principal por usuario

- **Estado:** aceptada
- **Fecha:** 2026-10-27
- **Iteración:** [[Iteración 3]], paso 4 (decisión 4.4)

## Contexto y problema
Trotamundos es de uso global y tolera como máximo 5 minutos de inactividad no planificada por mes (≈ 99,99 %). Debe seguir funcionando aunque se caiga una región completa del proveedor de nube (DI-2), y los usuarios de cualquier país deben tener el mismo tiempo de respuesta (US-3). Además, el API Gateway no debe ser un punto único de falla (RI-2).

## Drivers de la decisión
- DI-2: servicio restablecido en ≤ 2 minutos ante la caída de una región, perdiendo como máximo 1 minuto de datos.
- US-3: p95 ≤ 800 ms en todas las regiones.
- RI-2: eliminar el punto único de falla del gateway.
- Costo y complejidad operativa.

## Opciones consideradas
1. Una región + copias de seguridad (*cold spare*)
2. Activo-pasivo: una región de repuesto (*warm spare*)
3. Activo-activo con región principal por usuario

## Decisión
**Opción elegida: activo-activo con región principal por usuario.** Tres regiones de AWS (São Paulo, Virginia e Irlanda) atienden tráfico a la vez. Route 53 dirige a cada usuario a la región más cercana y, si una región deja de responder, redirige su tráfico a la región que tiene la réplica de sus datos.

Cada usuario escribe solo en su región principal, que se replica en forma asíncrona a una segunda región. Así se evitan los conflictos de escribir el mismo dato en dos regiones a la vez. Aplica la táctica de disponibilidad *redundancia* (Bass, cap. 4) a nivel de región.

### Consecuencias
- **Positiva:** la caída de una región se resuelve en ≤ 2 minutos (detección por chequeo de salud + TTL de DNS de 60 s).
- **Positiva:** cada usuario es atendido desde la región más cercana (US-3).
- **Positiva:** el gateway tiene varias instancias por región, y una región entera puede reemplazar a otra (RI-2 resuelto).
- **Negativa:** la réplica es asíncrona: si una región cae, se pueden perder los últimos segundos de cambios (dentro del límite de 1 minuto de DI-2).
- **Negativa:** es la opción más cara y compleja de operar: tres regiones completas, replicación de bases y de tópicos de Kafka.
- **Prototipo:** no se levanta localmente (R-4); el prototipo representa una sola región.

## Pros y contras de las opciones

### Una región + copias de seguridad
- **Bueno:** la opción más barata.
- **Malo:** restaurar en otra región lleva horas; incumple DI-2.

### Activo-pasivo
- **Bueno:** cumple DI-2 con un costo intermedio.
- **Malo:** los usuarios lejanos a la región activa tienen más latencia (incumple US-3); la región pasiva no se usa la mayor parte del tiempo.

### Activo-activo con región principal por usuario
- **Bueno:** cumple DI-2, US-3 y RI-2 a la vez, sin conflictos de escritura entre regiones.
- **Malo:** máxima complejidad y costo.