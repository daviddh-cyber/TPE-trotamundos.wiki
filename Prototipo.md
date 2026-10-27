# Prototipo

El código está en la pestaña **Code** del repositorio: [TPE-trotamundos](https://github.com/daviddh-cyber/TPE-trotamundos).

## Qué demuestra
Implementa el recorrido del **diagrama de secuencia de la [[Iteración 2]] (sección 6.3)**: un proveedor de viaje informa un cambio en una reserva, y el cambio llega al panel del viajero.

1. El viajero carga una reserva en **Viajes**, que la agrupa en un viaje y publica `ReservaRegistrada`.
2. **Proveedores** consume el evento y empieza a monitorear la reserva.
3. Una aerolínea simulada envía un webhook con un cambio de horario, **en su propio formato**.
4. El adaptador de la aerolínea lo traduce al modelo común, y Proveedores publica `ReservaActualizada`.
5. **Viajes** consume el evento, descarta repetidos, actualiza la reserva y publica `ViajeActualizado`.
6. El panel (`GET /v1/viajes`) muestra la reserva con el nuevo horario y la puerta de embarque.

## Resultado
| Verificación | Resultado |
|--------------|-----------|
| Recorrido completo, del webhook al panel (RE-1, límite de 5 minutos) | **Menos de 3 segundos** |
| Datos específicos de la reserva conservados al actualizarla (ADR 006) | La puerta se agrega a los detalles sin perder el asiento ni el número de vuelo. |
| Webhook con clave incorrecta (RI-6) | Rechazado con **401** |
| Pruebas automáticas | Regla de agrupación en viajes (RF-13) y traducción del adaptador de la aerolínea (ADR 007) |

## Trazabilidad con la arquitectura
| Elemento del prototipo | Decisión o requerimiento |
|------------------------|--------------------------|
| Servicios `viajes` y `proveedores`, cada uno con su base PostgreSQL | [[ADR 001 Microservicios de grano grueso]] |
| REST para consultas y eventos en Kafka entre servicios | [[ADR 002 Comunicación híbrida]] |
| Kafka, con clave `proveedor:codigo` para mantener el orden | [[ADR 004 Apache Kafka como broker de eventos]] |
| Java 21 + Spring Boot 3 | [[ADR 005 Java y Spring Boot]] |
| `Reserva` con núcleo común + `detalles` en JSONB | [[ADR 006 Modelo de reservas extensible]] |
| Capas `api`, `servicio`, `dominio`, `datos`; `AdaptadorProveedor` con dos implementaciones | [[ADR 007 Capas y patrón Adaptador]] |
| Specs en `specs/` y controladores que implementan las interfaces generadas desde ellas | R-3 (Spec-driven) |
| `EventoProcesado`: descarte de eventos repetidos | Idempotencia ([[Iteración 2]], sección 5.6) |
| Endpoint de salud `/actuator/health` | DI-1 ([[Iteración 3]], decisión 4.3) |

## Spec-driven development
Los contratos se escribieron **antes** que el código:
- `specs/viajes-api.yaml` y `specs/proveedores-api.yaml` (OpenAPI 3): APIs REST.
- `specs/eventos-asyncapi.yaml` (AsyncAPI): eventos en Kafka.

Durante la compilación, cada servicio **genera las interfaces de sus controladores a partir de su spec**, y los controladores las implementan. Si el código se aparta del contrato, no compila.

## Cómo ejecutarlo
Requisito: Docker con Docker Compose.
```bash
docker compose up --build
./scripts/demo.sh
```

## Alcance y simplificaciones
El prototipo acota el alcance para cumplir el plazo (R-4). Lo que no implementa está diseñado y documentado como deuda técnica ([[Iteración 4]], sección 7.2):
- Sin API Gateway ni proveedor de identidad: el usuario se identifica con el header `X-Usuario-Id`, que en producción agrega el gateway.
- Solo los servicios Viajes y Proveedores, con proveedores simulados.
- Una sola región, con un nodo de Kafka y una base por servicio (versión mínima de la vista de despliegue de la [[Iteración 3]]).
- La spec del servicio Viajes incluye solo las operaciones que usa la demostración: no incluye la modificación de reservas (`PUT /v1/reservas/{id}`), definida en la [[Iteración 2]].