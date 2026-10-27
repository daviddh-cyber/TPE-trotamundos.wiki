# ADR-009: Escalado automático, caché del panel y degradación controlada

- **Estado:** aceptada
- **Fecha:** 2026-10-27
- **Iteración:** [[Iteración 3]], paso 4 (decisión 4.2)

## Contexto y problema
La carga normal es de ~100 peticiones/s, con picos semanales de ~300 (S-8) y disrupciones masivas de hasta ~1.000 (S-9). Una disrupción es justo el momento en que los viajeros más necesitan la aplicación, y además llega una ola de actualizaciones de los proveedores. El panel debe responder con p95 ≤ 800 ms (RE-3), y el sistema debe absorber picos de 10x (ES-1).

## Drivers de la decisión
- ES-1: picos de 10x, con capacidad adicional en ≤ 5 minutos.
- RE-3: panel con p95 ≤ 800 ms.
- Costo: no pagar todo el tiempo la capacidad de un pico excepcional.

## Opciones consideradas
1. Capacidad fija dimensionada para el pico
2. Escalado automático
3. Escalado automático + caché del panel + degradación controlada

## Decisión
**Opción elegida: escalado automático + caché + degradación.** Combina estas tácticas de Bass (caps. 4 y 9):
- *Mantener múltiples copias de los cómputos*: entre 2 y 20 instancias de cada servicio, detrás de un balanceador.
- *Aumentar los recursos*: se suman instancias según la CPU (servicios con API) o los eventos pendientes en Kafka (consumidores).
- *Mantener múltiples copias de los datos*: caché Redis del panel de cada usuario y réplicas de lectura de la base de Viajes.
- *Acotar las colas*: la ola de actualizaciones queda en Kafka y se procesa al ritmo de los consumidores.
- *Degradación controlada*: en un pico se pausan Analítica y la publicación en redes; el panel y las actualizaciones siguen funcionando.

### Consecuencias
- **Positiva:** el sistema absorbe picos de 10x y vuelve a su tamaño normal cuando baja la carga.
- **Positiva:** la caché evita consultar la base en cada apertura del panel (RE-3).
- **Positiva:** la analítica pausada no pierde datos: los eventos quedan en Kafka ([[ADR 004 Apache Kafka como broker de eventos]]).
- **Negativa:** mientras se crean las instancias nuevas, el tiempo de respuesta puede subir (ES-1 lo admite: p95 ≤ 2 s durante el escalado).
- **Negativa:** la caché puede mostrar un dato con hasta 5 minutos de antigüedad si falla su invalidación (dentro del margen de RE-1).

## Pros y contras de las opciones

### Capacidad fija
- **Bueno:** no hay demora para escalar.
- **Malo:** se paga todo el año la capacidad de una disrupción excepcional.

### Escalado automático
- **Bueno:** la capacidad sigue a la demanda.
- **Malo:** sin caché ni degradación, todo el pico llega a la base de datos.

### Escalado + caché + degradación
- **Bueno:** reduce la carga en el pico y protege las funciones críticas.
- **Malo:** más componentes (Redis) y reglas de degradación que mantener.