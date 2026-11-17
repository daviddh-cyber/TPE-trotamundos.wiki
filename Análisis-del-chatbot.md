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