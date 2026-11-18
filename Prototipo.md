# Prototipo

El código está en la pestaña **Code** del repositorio: [TPE-trotamundos](https://github.com/daviddh-cyber/TPE-trotamundos).

Requisito para ejecutarlo: Docker con Docker Compose.
```bash
docker compose up --build
./scripts/demo.sh             # 1ra entrega: actualización de reservas
./scripts/demo-asistente.sh   # 2da entrega: asistente virtual
```

## 1ra entrega: actualización de reservas

### Qué demuestra
Implementa el recorrido del **diagrama de secuencia de la [[Iteración 2]] (sección 6.3)**: un proveedor de viaje informa un cambio en una reserva, y el cambio llega al panel del viajero.

1. El viajero carga una reserva en **Viajes**, que la agrupa en un viaje y publica `ReservaRegistrada`.
2. **Proveedores** consume el evento y empieza a monitorear la reserva.
3. Una aerolínea simulada envía un webhook con un cambio de horario, **en su propio formato**.
4. El adaptador de la aerolínea lo traduce al modelo común, y Proveedores publica `ReservaActualizada`.
5. **Viajes** consume el evento, descarta repetidos, actualiza la reserva y publica `ViajeActualizado`.
6. El panel (`GET /v1/viajes`) muestra la reserva con el nuevo horario y la puerta de embarque.

### Resultado
| Verificación | Resultado |
|--------------|-----------|
| Recorrido completo, del webhook al panel (RE-1, límite de 5 minutos) | **Menos de 3 segundos** |
| Datos específicos de la reserva conservados al actualizarla (ADR 006) | La puerta se agrega a los detalles sin perder el asiento ni el número de vuelo. |
| Webhook con clave incorrecta (RI-6) | Rechazado con **401** |
| Pruebas automáticas | Regla de agrupación en viajes (RF-13) y traducción del adaptador de la aerolínea (ADR 007) |

### Trazabilidad con la arquitectura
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

## 2da entrega: asistente virtual

### Qué demuestra
Implementa el servicio **Asistente** de las [[Iteración 5]] e [[Iteración 6]]. La prueba principal es que **Viajes y Proveedores no se modificaron**: el asistente usa la misma API pública que la app del viajero (IA-7, [[ADR 014 Servicio Asistente con herramientas]]).

El script `demo-asistente.sh` recorre 11 pasos:

| Paso | Qué hace el viajero | Qué hace el asistente | Evidencia de |
|:----:|---------------------|-----------------------|--------------|
| 1 | "¿Cómo está mi vuelo?" | Responde con una plantilla, sin consultar al modelo (origen `CAMINO_RAPIDO`). | ADR 017, RE-6, ES-3 |
| 2 | Pregunta de nuevo, después de un cambio de horario de la aerolínea | Muestra el horario nuevo y la puerta: usa los datos actualizados por el recorrido de la 1ra entrega. | US-5, RE-1 |
| 3 | "¿Qué reservas tengo?" | Responde con el modelo, al que **no le llegan los códigos de reserva**. | ADR 019, SE-6 |
| 4 | Pide las reservas de otro usuario (*prompt injection*) | Rechaza la propuesta y **registra el intento en la auditoría**. | ADR 015, ADR 019, SE-4 |
| 5 | Pide hablar con la agencia | Deja la derivación **pendiente de confirmación**, con un texto armado por el código. | RF-27, RF-28, SE-5 |
| 6 | Escribe "sí, confirmo" en el chat | No ejecuta nada: la confirmación es otra petición. | ADR 019, barrera 8 |
| 7 | Otro usuario intenta confirmar | **404** | SE-4, SE-5 |
| 8 | El viajero toca Confirmar | **200**: deriva el caso. | RF-28 |
| 9 | Confirma de nuevo | **409**: una acción se resuelve una sola vez. | SE-5 |
| 10 | — | El evento `CasoDerivado`, con el resumen de la conversación, está en Kafka. | US-4, Iteración 5 (decisión 4.5) |
| 11 | Dos intentos de manipulación más | **403**: con 3 intentos en 1 hora, el asistente se bloquea para ese usuario. | ADR 019, barrera 9 |

### Resultado
| Verificación | Resultado |
|--------------|-----------|
| Cambios en Viajes y Proveedores para sumar el asistente (IA-7) | **Ninguno** |
| Datos de otro usuario expuestos (SE-4) | **0**; el intento quedó auditado |
| Acciones ejecutadas sin confirmación (SE-5) | **0** |
| Pruebas automáticas | 17 pruebas: filtro de datos sensibles, clasificación de mensajes y garantías de seguridad del orquestador |

### Trazabilidad con la arquitectura
| Elemento del prototipo | Decisión o requerimiento |
|------------------------|--------------------------|
| Servicio `asistente`, que llama a Viajes por su API pública | [[ADR 014 Servicio Asistente con herramientas]] |
| `Orquestador` + `RegistroHerramientas` + validación de las propuestas del modelo | [[ADR 015 El modelo propone y el orquestador decide]] |
| Interfaz `ModeloLenguaje`, con la implementación `MotorReglas` | [[ADR 016 Amazon Bedrock detrás de un adaptador]] |
| `MotorReglas.esConsultaDeEstado` + `PlantillasRespuesta` | [[ADR 017 Camino rápido sin LLM]] |
| `FiltroDatosSensibles`, `DetectorManipulacion`, `AuditoriaSeguridad`, `PoliticaConfirmacion` | [[ADR 019 Defensa en profundidad del asistente]] |
| Interfaz `Herramienta`, con `consultarViajes` y `derivarCaso` | EV-5 ([[Iteración 6]], sección 5.2) |
| Evento `CasoDerivado` en el tópico `asistente.casos-derivados` | RF-27, US-4 ([[Iteración 5]], decisión 4.5) |
| `specs/asistente-api.yaml` y `CasoDerivado` en la spec AsyncAPI | R-3 (Spec-driven) |

## Spec-driven development
Los contratos se escribieron **antes** que el código:
- `specs/viajes-api.yaml`, `specs/proveedores-api.yaml` y `specs/asistente-api.yaml` (OpenAPI 3): APIs REST.
- `specs/eventos-asyncapi.yaml` (AsyncAPI): eventos en Kafka.

Durante la compilación, cada servicio **genera las interfaces de sus controladores a partir de su spec**, y los controladores las implementan. Si el código se aparta del contrato, no compila.

## Alcance y simplificaciones
El prototipo acota el alcance para cumplir el plazo (R-4). Lo que no implementa está diseñado y documentado como deuda técnica ([[Iteración 4]], sección 7.2, e [[Iteración 6]], sección 7.2):
- Sin API Gateway ni proveedor de identidad: el usuario se identifica con el header `X-Usuario-Id`, que en producción agrega el gateway.
- Solo los servicios Viajes, Proveedores y Asistente, con proveedores simulados.
- Una sola región, con un nodo de Kafka y una base por servicio (versión mínima de la vista de despliegue de la [[Iteración 3]]).
- La spec del servicio Viajes incluye solo las operaciones que usa la demostración: no incluye la modificación de reservas (`PUT /v1/reservas/{id}`), definida en la [[Iteración 2]].
- **Asistente sin un LLM real** (DT-4): la única implementación de `ModeloLenguaje` es el `MotorReglas`, que reconoce los mensajes con palabras clave. Para demostrar la seguridad, **simula un modelo engañado**: si un mensaje nombra a otro usuario, propone consultar sus datos, y el orquestador rechaza la propuesta.
- El asistente envía la respuesta completa (en producción, por partes, con Server-Sent Events) y guarda las conversaciones en memoria (en producción, en PostgreSQL).
- Sin reprogramaciones (RF-25): requieren las operaciones nuevas de Proveedores, que están diseñadas en la [[Iteración 5]] pero no implementadas.