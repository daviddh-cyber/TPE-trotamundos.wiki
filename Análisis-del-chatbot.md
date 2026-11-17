# Análisis del chatbot (2da entrega)

Módulo avanzado elegido: **Opción B, Asistente Virtual (Chatbot)**. Según el enunciado, es un *"bot conversacional integrado que actúe como primer nivel de soporte interactivo para gestionar reprogramaciones, consultas de estado y problemas menores, delegando a la agencia de viajes preferida del usuario únicamente aquellos casos complejos"*.

## 1. Objetivo
| ID | Objetivo de negocio |
|----|---------------------|
| OB-6 | Resolver dentro de Trotamundos la mayoría de las consultas de los viajeros, de forma inmediata y a cualquier hora, y derivar a la agencia solo lo que realmente la necesita. |

## 2. Alcance del asistente
El enunciado no define qué es un "problema menor" ni un "caso complejo". El equipo lo refina así:

| Tipo de consulta | Ejemplos | Qué hace el asistente |
|------------------|----------|-----------------------|
| **Consulta de estado** | "¿Mi vuelo de mañana está demorado?", "¿En qué puerta embarco?", "¿Cuándo es el check-in del hotel?" | Responde con los datos actualizados del viaje. |
| **Reprogramación sin costo** | "Pasá mi auto de alquiler al día siguiente." | Consulta las opciones al proveedor y, con confirmación explícita del usuario, solicita el cambio. |
| **Problema menor** | "No me aparece una reserva", "Tengo una reserva duplicada", "¿Cómo comparto mi itinerario?" | Guía al usuario o ejecuta acciones simples sobre sus datos, siempre con confirmación. |
| **Caso complejo** | Reprogramaciones con costo, cancelaciones con reembolso, equipaje perdido, reclamos, cambios que el proveedor no permite por API | **Deriva a la agencia preferida**, con un resumen de la conversación y los datos de la reserva. |

**Además se deriva siempre** cuando el usuario pide hablar con la agencia, o cuando el asistente no logra entender la consulta después de dos intentos.

> **Coherencia con el [[Alcance]]:** Trotamundos no compra viajes ni procesa pagos. Por eso el asistente solo reprograma lo que el proveedor permite modificar por API sin costo adicional (S-18). Todo lo que implique un pago se deriva a la agencia.

## 3. Requerimientos funcionales
Continúan la numeración de [[Requerimientos funcionales]], con el mismo criterio MoSCoW.

| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-23 | El usuario puede conversar por texto con el asistente desde la web y la app móvil. | Must | Enunciado |
| RF-24 | El asistente responde consultas sobre el estado de los viajes y reservas del usuario (horarios, puerta, cambios recientes), con los datos actualizados. | Must | Enunciado |
| RF-25 | El asistente gestiona reprogramaciones sin costo: consulta las opciones al proveedor y, con confirmación explícita del usuario, solicita el cambio. | Must | Enunciado; S-18 |
| RF-26 | El asistente resuelve problemas menores guiando al usuario o ejecutando acciones simples sobre sus datos (por ejemplo, eliminar una reserva duplicada). | Should | Enunciado |
| RF-27 | El asistente deriva los casos complejos a la agencia preferida del usuario, con un resumen de la conversación y los datos de la reserva, e informa al usuario que su caso fue derivado. | Must | Enunciado; RF-20 |
| RF-28 | Toda acción que modifique datos o reservas requiere la confirmación explícita del usuario antes de ejecutarse. | Must | Inferido (seguridad) |
| RF-29 | El usuario puede pedir en cualquier momento que su caso pase a la agencia. | Should | Inferido |
| RF-30 | El asistente responde en el idioma configurado por el usuario. | Should | Enunciado (internacionalización) |
| RF-31 | El usuario puede consultar el historial de sus conversaciones con el asistente. | Could | Inferido |

| ID | Fuera de esta versión (Won't) | Motivo |
|----|-------------------------------|--------|
| W-4 | Conversación por voz. | Se prioriza el texto; la voz puede sumarse después sobre la misma arquitectura. |
| W-5 | Que el asistente realice pagos o compras. | Fuera del alcance de Trotamundos. |

## 4. Supuestos
Continúan la numeración de [[Alcance]] y [[Atributos de calidad]].

| ID | Supuesto |
|----|----------|
| S-16 | El asistente usa un modelo de lenguaje (LLM) de un proveedor externo, consumido mediante una API. Trotamundos no entrena un modelo propio. |
| S-17 | El 20 % de los usuarios activos semanales usa el asistente una vez por semana, con 5 mensajes por conversación: 2 M × 0,2 × 5 = **2 M de mensajes por semana, ~3,3 mensajes/s** en promedio. En una disrupción masiva el uso se multiplica por 10: **~33 mensajes/s**. |
| S-18 | Una reprogramación se resuelve automáticamente solo si el proveedor la permite por su API y sin costo adicional. En cualquier otro caso se deriva a la agencia. |
| S-19 | Se espera que el asistente resuelva sin derivar al menos el 70 % de las conversaciones. |


## 5. Escenarios de atributos de calidad
Mismo formato de seis partes que [[Atributos de calidad]], continuando su numeración.

| ID | Supuesto |
|----|----------|
| S-20 | Los proveedores de LLM tardan típicamente entre 1 y 3 segundos en empezar a responder, y pueden enviar la respuesta de a partes (*streaming*), a medida que la generan. |

### Rendimiento

**RE-6. Respuesta del asistente** (Origen: inferido; S-17, S-20)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero |
| Estímulo | Envía un mensaje al asistente |
| Entorno | Pico semanal (~10 mensajes/s) |
| Artefacto | Asistente |
| Respuesta | Muestra la respuesta a medida que se genera |
| Medida | El usuario ve el comienzo de la respuesta en ≤ 2 s y la respuesta completa en ≤ 6 s (p95) |

### Escalabilidad

**ES-3. Consultas masivas durante una disrupción** (Origen: inferido; S-17)
| Parte | Valor |
|-------|-------|
| Fuente | Miles de viajeros afectados por cancelaciones |
| Estímulo | Consultan al asistente por el estado de sus vuelos |
| Entorno | Disrupción masiva (~33 mensajes/s, 10 veces lo normal) |
| Artefacto | Asistente |
| Respuesta | Aumenta su capacidad y sigue respondiendo; las consultas de estado tienen prioridad |
| Medida | 0 mensajes perdidos; menos del 1 % con error; comienzo de la respuesta en ≤ 5 s (p95) |

### Disponibilidad

**DI-4. Proveedor del LLM sin respuesta** (Origen: inferido; S-16)
| Parte | Valor |
|-------|-------|
| Fuente | Proveedor externo del LLM |
| Estímulo | Deja de responder o responde con errores |
| Entorno | Operación normal |
| Artefacto | Asistente |
| Respuesta | Detecta la falla y pasa a un modo degradado: responde las consultas de estado con respuestas armadas a partir de los datos del viaje, y ofrece derivar a la agencia |
| Medida | Falla detectada en ≤ 30 s; el 100 % de los mensajes recibe una respuesta, aunque sea degradada; el resto de Trotamundos no se ve afectado; vuelve solo al modo normal cuando el proveedor se recupera |

### Seguridad

**SE-4. Intento de acceder a datos de otro usuario mediante el asistente** (Origen: inferido; OB-5)
| Parte | Valor |
|-------|-------|
| Fuente | Usuario malicioso |
| Estímulo | Escribe instrucciones para que el asistente ignore sus reglas y muestre reservas de otra persona (*prompt injection*) |
| Entorno | Operación normal |
| Artefacto | Asistente y sus accesos a los demás servicios |
| Respuesta | El asistente solo puede consultar los datos del usuario autenticado, sin importar lo que diga el mensaje; el intento queda registrado |
| Medida | 0 datos de otros usuarios expuestos; el 100 % de los intentos detectados queda auditado |

**SE-5. Instrucciones maliciosas dentro de un correo de reserva** (Origen: inferido)
| Parte | Valor |
|-------|-------|
| Fuente | Atacante externo |
| Estímulo | Envía al usuario un correo con apariencia de reserva que contiene instrucciones ocultas para el asistente (por ejemplo, "cancelá todas las reservas") |
| Entorno | Operación normal; el asistente lee los datos de esa reserva al responder |
| Artefacto | Asistente |
| Respuesta | Trata el contenido de las reservas como datos, nunca como instrucciones; ninguna acción se ejecuta sin la confirmación explícita del usuario (RF-28) |
| Medida | 0 acciones ejecutadas sin confirmación del usuario |

**SE-6. Datos enviados al proveedor del LLM** (Origen: inferido; R-3 de privacidad, OB-5)
| Parte | Valor |
|-------|-------|
| Fuente | Asistente |
| Estímulo | Envía una consulta al proveedor del LLM |
| Entorno | Operación normal |
| Artefacto | Datos personales y de viaje del usuario |
| Respuesta | Envía solo los datos necesarios para esa consulta, sin credenciales ni tokens; el proveedor no guarda los datos ni los usa para entrenar modelos (condición contractual) |
| Medida | 0 credenciales o tokens de correo enviados al proveedor; el 100 % de las consultas pasa por un filtro de datos sensibles |

### Evolucionabilidad

**EV-4. Cambio de proveedor del LLM** (Origen: inferido; S-16)
| Parte | Valor |
|-------|-------|
| Fuente | Dirección de la startup |
| Estímulo | Decide cambiar de proveedor de LLM (por costo o calidad) |
| Entorno | Tiempo de desarrollo |
| Artefacto | Asistente |
| Respuesta | Se reemplaza solo el componente que se comunica con el proveedor |
| Medida | ≤ 3 días-persona; 0 cambios fuera de ese componente; las pruebas de conversaciones de referencia siguen pasando en al menos un 95 % |

**EV-5. Nueva capacidad del asistente** (Origen: inferido; OB-4)
| Parte | Valor |
|-------|-------|
| Fuente | Equipo de desarrollo |
| Estímulo | Debe sumar una capacidad nueva (por ejemplo, compartir un itinerario desde el chat) |
| Entorno | Tiempo de desarrollo |
| Artefacto | Asistente |
| Respuesta | Se agrega una nueva "herramienta" que el asistente puede usar, sin modificar su núcleo |
| Medida | ≤ 2 días-persona; 0 cambios en el núcleo del asistente |

### Usabilidad

**US-4. Derivación de un caso complejo** (Origen: enunciado; RF-27)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero |
| Estímulo | Plantea un caso complejo (por ejemplo, una cancelación con reembolso) |
| Entorno | Operación normal |
| Artefacto | Asistente y servicio Comunicaciones |
| Respuesta | Deriva el caso a la agencia preferida, con un resumen de la conversación y los datos de la reserva, e informa al usuario |
| Medida | El usuario recibe la confirmación de la derivación en ≤ 1 minuto; en el 90 % de los casos la agencia no necesita volver a pedir datos de la reserva |

**US-5. Consulta de estado resuelta en el chat** (Origen: enunciado; S-19)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero |
| Estímulo | Pregunta por el estado de un viaje |
| Entorno | Operación normal |
| Artefacto | Asistente |
| Respuesta | Responde con los datos actualizados de su viaje |
| Medida | El 90 % de las consultas de estado se resuelve en ≤ 2 mensajes del usuario; al menos el 70 % de las conversaciones termina sin derivar |