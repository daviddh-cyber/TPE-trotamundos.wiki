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

**SE-6. Datos enviados al proveedor del LLM** (Origen: inferido; OB-5)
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


## 6. Árbol de utilidad del asistente
Mismo criterio que en [[Drivers]]: **(Valor de negocio, Riesgo técnico)**, con Alta / Media / Baja.

```mermaid
flowchart LR
    U((Utilidad<br/>del asistente))

    U --> RE[Rendimiento]
    U --> ES[Escalabilidad]
    U --> DI[Disponibilidad]
    U --> SE[Seguridad]
    U --> EV[Evolucionabilidad]
    U --> US[Usabilidad]

    RE --> RE6["RE-6 Respuesta en ≤ 2 s / ≤ 6 s<br/>(A, M)"]
    ES --> ES3["ES-3 Disrupción: 33 mensajes/s<br/>(A, A)"]
    DI --> DI4["DI-4 Proveedor del LLM caído<br/>(A, M)"]
    SE --> SEa[Manipulación del asistente]
    SE --> SEb[Privacidad]
    SEa --> SE4["SE-4 Prompt injection: datos ajenos<br/>(A, A)"]
    SEa --> SE5["SE-5 Instrucciones ocultas en un correo<br/>(A, M)"]
    SEb --> SE6["SE-6 Datos enviados al proveedor<br/>(A, M)"]
    EV --> EV4["EV-4 Cambio de proveedor del LLM<br/>(M, M)"]
    EV --> EV5["EV-5 Nueva capacidad<br/>(M, B)"]
    US --> US4["US-4 Derivación a la agencia<br/>(A, B)"]
    US --> US5["US-5 70 % resuelto sin derivar<br/>(A, M)"]

    classDef aa fill:#cf222e,stroke:#82071e,color:#fff,font-weight:bold;
    classDef am fill:#fff8c5,stroke:#9a6700,color:#000;
    class ES3,SE4 aa;
    class RE6,DI4,SE5,SE6,US5 am;
```

| ID | Valor | Riesgo | Justificación |
|----|-------|--------|---------------|
| RE-6 | A | M | Valor: una respuesta lenta arruina la experiencia de conversar. Riesgo: depende de la latencia del proveedor, que se mitiga mostrando la respuesta a medida que se genera. |
| ES-3 | A | A | Valor: una disrupción es justo cuando más se usa el asistente. Riesgo: los proveedores de LLM limitan cuántas consultas aceptan por minuto, y el costo crece con cada mensaje. |
| DI-4 | A | M | Valor: el asistente depende por completo de un tercero. Riesgo: existen tácticas conocidas (modo degradado, proveedor alternativo). |
| SE-4 | A | A | Valor: exponer datos de otro usuario destruiría la confianza (OB-5). Riesgo: el *prompt injection* no tiene una solución definitiva a nivel del modelo; hay que contenerlo con la arquitectura. |
| SE-5 | A | M | Valor: una acción no autorizada sobre una reserva es grave. Riesgo: se contiene exigiendo la confirmación del usuario (RF-28). |
| SE-6 | A | M | Valor: los datos de viaje son personales. Riesgo: se resuelve filtrando lo que se envía y con condiciones contractuales. |
| EV-4 | M | M | Valor: permite negociar precios o mejorar la calidad. Riesgo: cada modelo responde distinto, aunque el código cambie poco. |
| EV-5 | M | B | Valor: hace crecer el asistente. Riesgo: bajo si las capacidades son "herramientas" independientes. |
| US-4 | A | B | Valor: es lo que pide el enunciado. Riesgo: reutiliza la derivación a la agencia que ya existe (RF-20). |
| US-5 | A | M | Valor: si el asistente deriva casi todo, no aporta (OB-6). Riesgo: depende de la calidad de las respuestas del modelo. |

**Resultado:** 2 escenarios (A, A), 5 escenarios (A, M) y 3 de prioridad menor.

## 7. Drivers de la segunda entrega

### Funcionalidad primaria
Los requerimientos **Must** del asistente: RF-23, RF-24, RF-25, RF-27 y RF-28.

### Escenarios de calidad
| Prioridad | Escenarios |
|-----------|------------|
| **Drivers principales (A, A)** | ES-3, SE-4 |
| **Drivers secundarios (A, M)** | RE-6, DI-4, SE-5, SE-6, US-5 |

### Restricciones
Siguen vigentes R-1 a R-4 ([[Alcance]]). Se agrega:

| ID | Restricción | Origen |
|----|-------------|--------|
| R-5 | El proveedor del LLM no puede guardar los datos enviados ni usarlos para entrenar modelos. | Privacidad (OB-5) y normativa de datos personales |

### Inquietudes arquitectónicas
Siguen vigentes las de la primera entrega; en particular **IA-7** (sumar el chatbot sin rediseñar), que se resuelve en esta entrega. Se agregan:

| ID | Inquietud |
|----|-----------|
| IA-11 | Controlar el costo: el proveedor del LLM cobra por cada consulta, así que el costo crece con el uso. |
| IA-12 | Poder evaluar la calidad de las respuestas del asistente y detectar si empeoran (por ejemplo, al cambiar de modelo). |

### Plan tentativo de iteraciones
| Iteración | Objetivo | Drivers principales |
|-----------|----------|---------------------|
| 5 | Estructura del asistente y funcionalidad primaria | IA-7, RF-23 a RF-28, EV-4, EV-5 (teniendo presente SE-4) |
| 6 | Calidad del asistente | ES-3, SE-4, SE-5, SE-6, DI-4, RE-6, US-5, IA-11, IA-12 (riesgos RI-8 y RI-9) |