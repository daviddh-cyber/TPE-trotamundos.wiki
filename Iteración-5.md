# Iteración 5: Estructura del asistente virtual

Primera iteración de la **segunda ronda de diseño**, que incorpora el módulo avanzado elegido: el asistente virtual (chatbot). Ver el análisis en [[Análisis del chatbot]].

## Paso 1: Revisar las entradas

| Categoría | Detalle |
|-----------|---------|
| Propósito del diseño | Extender un sistema ya diseñado (primera ronda: [[Iteración 1]] a [[Iteración 4]]) con un módulo nuevo, sin rediseñar lo existente (IA-7). |
| Funcionalidad primaria | RF-23, RF-24, RF-25, RF-27, RF-28 (requerimientos Must del asistente) |
| Escenarios de calidad (drivers) | Principales (A, A): ES-3, SE-4. Secundarios (A, M): RE-6, DI-4, SE-5, SE-6, US-5 |
| Restricciones | R-1 a R-4 (primera ronda) y R-5 (el proveedor del LLM no guarda ni usa los datos para entrenar) |
| Inquietudes arquitectónicas | IA-7 (pendiente de la primera ronda), IA-11 (costo del LLM), IA-12 (calidad de las respuestas) |

### Design Kanban inicial de la segunda ronda
| Not yet addressed | Partially addressed | Completely addressed |
|-------------------|---------------------|----------------------|
| RF-23, RF-24, RF-25, RF-27, RF-28<br>ES-3, SE-4, RE-6, DI-4, SE-5, SE-6, US-5<br>R-5<br>IA-11, IA-12 | IA-7 | — |

> Los drivers de la primera ronda mantienen el estado del final de la [[Iteración 4]]. IA-7 arranca en *Partially* porque la primera ronda ya previó cómo sumar el asistente: un servicio nuevo que consume los eventos existentes.

## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** definir la estructura del asistente virtual y cómo se integra con los servicios existentes para resolver su funcionalidad primaria.

### Drivers que se atacan
| Driver | Por qué en esta iteración |
|--------|---------------------------|
| IA-7 | Es la promesa de la primera ronda: sumar el asistente sin rediseñar. |
| RF-23, RF-24, RF-25, RF-27, RF-28 | Funcionalidad primaria del asistente: conversar, consultar el estado, reprogramar, derivar a la agencia y confirmar las acciones. |

### Drivers que se tienen presentes
| Driver | Qué exige de la estructura |
|--------|----------------------------|
| SE-4, SE-5 | Que el asistente no pueda acceder a datos ajenos ni ejecutar acciones sin confirmación, **sin importar lo que el modelo "decida"**. |
| R-5, SE-6 | Que la comunicación con el proveedor del LLM pase por un único punto controlado. |
| EV-4, EV-5 | Que se pueda cambiar de proveedor del LLM y sumar capacidades sin tocar el núcleo. |
| IA-11 | Que no toda consulta requiera llamar al LLM. |


## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| Trotamundos completo | Descomposición | Se agrega un elemento nuevo, el asistente, a la estructura de la [[Iteración 1]]. |
| Servicio **Proveedores** | Mejora | Debe poder consultar opciones de reprogramación y solicitar cambios a los proveedores que lo permitan (RF-25). |
| Servicio **Comunicaciones** | Mejora | Ya deriva casos a la agencia (RF-20); ahora debe recibir también los casos que deriva el asistente (RF-27). |
| **API Gateway** | Mejora | Debe enrutar las conversaciones hacia el asistente. |

## Paso 4: Elegir los conceptos de diseño

Escala: **++** favorece mucho · **+** favorece · **0** neutro · **−** perjudica · **−−** perjudica mucho.

### Decisión 4.1: Ubicación del asistente

| Driver | A. Dentro de un servicio existente (por ejemplo, Comunicaciones) | B. Nuevo microservicio Asistente |
|--------|:---:|:---:|
| IA-7 (sumar sin rediseñar) | − | ++ |
| ES-3 (picos de consultas al asistente) | − | ++ |
| DI-4 (falla del proveedor del LLM) | − | ++ |
| R-5, SE-6 (un único punto de contacto con el LLM) | + | ++ |

**Decisión: B. Nuevo microservicio Asistente**, siguiendo el estilo de [[ADR 001 Microservicios de grano grueso]]. Escala por separado durante una disrupción (ES-3), y si falla el proveedor del LLM, el resto de Trotamundos no se entera (DI-4).

### Decisión 4.2: Cómo obtiene datos y ejecuta acciones el asistente

| Driver | A. Lee directamente las bases de los otros servicios | B. Copia propia de los datos, alimentada por eventos | C. "Herramientas" que llaman a las APIs existentes con el token del usuario |
|--------|:---:|:---:|:---:|
| SE-4 (no acceder a datos ajenos) | −− | − | ++ |
| RF-24 (datos actualizados) | + | + | ++ |
| RE-6 (tiempo de respuesta) | + | ++ | + |
| Coherencia con [[ADR 001 Microservicios de grano grueso]] (una base por servicio) | −− | + | ++ |

- **A. Leer las bases ajenas:** rompe la regla de una base por servicio, y el asistente tendría acceso a los datos de todos los usuarios.
- **B. Copia propia:** rápida, pero el asistente guardaría datos de todos los usuarios, y un error en su filtrado los expondría.
- **C. Herramientas:** el asistente tiene un conjunto fijo de operaciones (por ejemplo, `consultarViajes`, `solicitarReprogramacion`, `derivarCaso`), y cada una llama a la API del servicio correspondiente **con el token del usuario que está conversando**.

**Decisión: C. Herramientas con el token del usuario.** La seguridad no depende del asistente: Viajes, Proveedores y Comunicaciones aplican las mismas reglas de autorización que con cualquier otro cliente ([[Iteración 4]]). Aunque un mensaje malicioso convenza al modelo de pedir datos de otra persona, **el servicio responde con un error, porque el token no lo autoriza** (SE-4). Aplica la táctica *autorizar actores* (Bass, cap. 11).

### Decisión 4.3: Quién decide qué hace el asistente

| Driver | A. El modelo responde libremente, con todos los datos del usuario en la consulta | B. El modelo propone, el código decide y ejecuta |
|--------|:---:|:---:|
| SE-4, SE-5 (manipulación del asistente) | −− | ++ |
| SE-6 (datos enviados al proveedor) | −− | ++ |
| IA-11 (costo por consulta) | − | + |
| EV-5 (nuevas capacidades) | + | ++ |
| US-5 (resolver consultas en el chat) | + | ++ |

- **A. Respuesta libre:** se le envían al modelo todos los viajes del usuario y responde lo que considere. Es simple, pero envía datos de más (SE-6), cuesta más por consulta (IA-11) y no hay forma de controlar qué hace.
- **B. El modelo propone, el código decide:** el modelo solo **interpreta** el mensaje y **propone** qué herramienta usar (técnica de *function calling*). Un componente del asistente, el **orquestador**, escrito en código, valida la propuesta y ejecuta la herramienta.

**Decisión: B. El modelo propone, el orquestador decide.** El orquestador aplica reglas que el modelo no puede saltear:
1. **Solo existen las herramientas registradas.** El modelo no puede inventar operaciones.
2. **Las herramientas que modifican algo** (reprogramar, eliminar un duplicado, derivar) **no se ejecutan directamente**: el orquestador le muestra al usuario qué se va a hacer y espera su confirmación explícita (RF-28). Esto resuelve SE-5: aunque un correo malicioso convenza al modelo de "cancelar todo", nada ocurre sin que el usuario lo confirme.
3. **Al modelo solo se le envían los datos que devuelve la herramienta usada**, no todo el perfil del usuario (SE-6).

> **Idea central del diseño:** el modelo de lenguaje se trata como un componente **no confiable**, igual que la entrada de un usuario. Las reglas de seguridad viven en el código y en los servicios, nunca en las instrucciones al modelo.


### Decisión 4.4: Comunicación con el proveedor del LLM (EV-4, R-5, SE-6, IA-11)

| Driver | A. Llamar directamente a la librería del proveedor desde el orquestador | B. Interfaz propia + un adaptador por proveedor |
|--------|:---:|:---:|
| EV-4 (cambiar de proveedor en ≤ 3 días-persona) | −− | ++ |
| SE-6, R-5 (controlar qué datos salen) | − | ++ |
| IA-11 (medir el costo) | − | ++ |
| DI-4 (alternativa si el proveedor falla) | − | ++ |

**Decisión: B. Interfaz `ModeloLenguaje` + adaptadores**, aplicando el mismo patrón de [[ADR 007 Capas y patrón Adaptador]]. Como toda comunicación con el LLM pasa por este único punto:
- **Cambiar de proveedor** es agregar un adaptador (EV-4).
- **Un filtro de datos sensibles** revisa cada consulta antes de enviarla, y bloquea correos electrónicos, tokens y credenciales (SE-6).
- **Se mide el uso y el costo** de cada consulta (IA-11).
- **Existe una implementación por reglas** (`MotorReglas`), que no usa ningún LLM: reconoce las consultas más comunes ("estado de mi viaje", "quiero hablar con la agencia") con palabras clave. Sirve como modo degradado si el proveedor falla (DI-4) y es la que usa el prototipo (R-4).

### Decisión 4.5: Derivación a la agencia (RF-27, US-4)

| Driver | A. El asistente se comunica directamente con la agencia | B. El asistente publica un evento que procesa Comunicaciones |
|--------|:---:|:---:|
| IA-7 (reutilizar lo existente) | − | ++ |
| US-4 (confirmación al usuario en ≤ 1 minuto) | + | + |
| Disponibilidad (agencia sin respuesta) | − | ++ |

**Decisión: B. Evento `CasoDerivado`.** El asistente publica el evento con el resumen de la conversación y los datos de la reserva, y **Comunicaciones**, que ya deriva casos a la agencia (RF-20), lo envía por el canal de la agencia (S-5). Si la agencia no responde, el evento espera en Kafka y se reintenta, sin perder el caso. Es coherente con [[ADR 002 Comunicación híbrida]].

### Decisión 4.6: Reprogramación de reservas (RF-25)

| Driver | A. El asistente llama directamente a las APIs de los proveedores | B. Nueva capacidad opcional de los adaptadores de Proveedores |
|--------|:---:|:---:|
| IA-7, IN-1 (reutilizar los adaptadores) | −− | ++ |
| S-18 (solo proveedores que lo permiten sin costo) | − | ++ |
| RE-1 (la reserva actualizada llega al panel) | − | ++ |

**Decisión: B. Capacidad opcional `ReprogramacionSoportada`** en los adaptadores de Proveedores. Cada adaptador indica si su proveedor permite reprogramar por API:
- **Si lo permite:** Proveedores expone las opciones (por ejemplo, otros horarios sin costo) y, con la confirmación del usuario, solicita el cambio.
- **Si no lo permite, o hay costo:** la herramienta responde que no es posible, y el orquestador deriva el caso a la agencia (S-18).

Cuando el proveedor confirma el cambio, lo informa por el **mismo webhook de siempre**, y la reserva se actualiza por el circuito de la [[Iteración 2]] (diagrama de secuencia 6.3). **No hace falta ningún camino nuevo** para que el cambio llegue al panel.


## Paso 5: Instanciar los elementos y asignar responsabilidades

### 5.1 Servicio Asistente
| Capa | Elemento | Responsabilidad |
|------|----------|-----------------|
| API | `ConversacionesController` | Recibe los mensajes del usuario y envía la respuesta a medida que se genera (RF-23, RE-6). |
| Servicios | `Orquestador` | Envía el mensaje al modelo, valida las herramientas que propone, las ejecuta y arma la respuesta (decisión 4.3). |
| Servicios | `PoliticaConfirmacion` | Retiene las acciones que modifican algo hasta que el usuario las confirma (RF-28, SE-5). |
| Servicios | `RegistroHerramientas` | Lista cerrada de herramientas disponibles; sumar una capacidad es registrar una herramienta nueva (EV-5). |
| Integración | `ModeloLenguaje` (interfaz) + `AdaptadorBedrock` y `MotorReglas` | Comunicación con el LLM (decisión 4.4). |
| Integración | `FiltroDatosSensibles` | Revisa cada consulta antes de enviarla al LLM (SE-6). |
| Dominio | `Conversacion`, `Mensaje`, `AccionPendiente` | Una conversación, sus mensajes y las acciones que esperan confirmación. |
| Datos | `ConversacionRepository`, `EventoPublisher` | PostgreSQL propio y publicación de `CasoDerivado`. |

### 5.2 Herramientas del asistente
Cada herramienta llama a un servicio existente con el token del usuario (decisión 4.2).

| Herramienta | Llama a | ¿Requiere confirmación? | Requerimiento |
|-------------|---------|:-----------------------:|---------------|
| `consultarViajes` | Viajes: `GET /v1/viajes` | No | RF-24 |
| `consultarOpcionesReprogramacion` | Proveedores: `GET /v1/reservas-monitoreadas/{id}/opciones-reprogramacion` | No | RF-25 |
| `solicitarReprogramacion` | Proveedores: `POST /v1/reservas-monitoreadas/{id}/reprogramaciones` | **Sí** | RF-25 |
| `eliminarReserva` (duplicados) | Viajes: `DELETE /v1/reservas/{id}` | **Sí** | RF-26 |
| `derivarCaso` | Publica el evento `CasoDerivado` | **Sí** (los datos se comparten con la agencia) | RF-27, RF-29 |

### 5.3 Interfaces nuevas
**Servicio Asistente (a través del API Gateway):**
| Método y ruta | Descripción |
|---------------|-------------|
| `POST /v1/conversaciones` | Inicia una conversación. |
| `POST /v1/conversaciones/{id}/mensajes` | Envía un mensaje; la respuesta llega a medida que se genera (Server-Sent Events). |
| `POST /v1/conversaciones/{id}/acciones/{accionId}/confirmacion` | El usuario confirma o rechaza una acción pendiente (RF-28). |
| `GET /v1/conversaciones` | Historial de conversaciones del usuario (RF-31). |

**Servicio Proveedores (nuevas, decisión 4.6):**
| Método y ruta | Descripción |
|---------------|-------------|
| `GET /v1/reservas-monitoreadas/{id}/opciones-reprogramacion` | Opciones sin costo que ofrece el proveedor. Responde `409` si el proveedor no permite reprogramar por API. |
| `POST /v1/reservas-monitoreadas/{id}/reprogramaciones` | Solicita el cambio al proveedor. |

**Evento nuevo:**
| Evento | Publica | Consumen | Contenido de `datos` | Clave |
|--------|---------|----------|----------------------|-------|
| `CasoDerivado` | Asistente | Comunicaciones, Analítica | `conversacionId`, `reservaId` (si hay), motivo y resumen de la conversación | `usuarioId` |

Tópico: `asistente.casos-derivados`.

### 5.4 Tecnologías
| Decisión | Descartado | Justificación |
|----------|------------|---------------|
| **Amazon Bedrock** como proveedor del LLM | API directa de un proveedor de modelos | Bedrock no guarda las consultas ni las usa para entrenar modelos (R-5), corre en la misma nube ([[ADR 010 Despliegue multirregión]]) y ofrece varios modelos de distintos fabricantes: cambiar de modelo no requiere cambiar de proveedor (EV-4). |
| **Server-Sent Events** para enviar la respuesta por partes | WebSocket | La respuesta va en un solo sentido, del servidor al cliente; SSE es más simple y funciona sobre HTTP común (RE-6). |
| **PostgreSQL** propio para las conversaciones | Guardarlas en Redis | Las conversaciones se consultan en el historial (RF-31). Se eliminan a los 90 días para no acumular datos personales (SE-6). |


## Paso 6: Bosquejar vistas y registrar decisiones

### 6.1 Vista de componentes y conectores del asistente
```mermaid
flowchart LR
    cliente["App web / móvil"]
    gw["API Gateway"]

    subgraph asis["Servicio Asistente"]
        direction TB
        orq["Orquestador"]
        pol["PoliticaConfirmacion"]
        ml["ModeloLenguaje (interfaz)"]
        filtro["FiltroDatosSensibles"]
        reglas["MotorReglas<br/>(modo degradado)"]
        herr["Herramientas"]
        orq --> pol
        orq --> ml
        orq --> herr
        ml --> filtro
        ml -.->|"si Bedrock falla"| reglas
    end

    bedrock["Amazon Bedrock<br/>«sistema externo»"]
    viajes["Viajes"]
    prov["Proveedores"]
    kafka[["Kafka"]]
    comu["Comunicaciones"]

    cliente -->|"mensajes (SSE)"| gw --> orq
    filtro --> bedrock
    herr -->|"token del usuario"| viajes
    herr -->|"token del usuario"| prov
    herr -.->|"CasoDerivado"| kafka
    kafka -.-> comu

    classDef servicio fill:#1f6feb,stroke:#0b3d91,color:#fff;
    classDef interno fill:#ddf4ff,stroke:#0969da,color:#000;
    classDef infra fill:#8250df,stroke:#4c2889,color:#fff;
    classDef externo fill:#eeeeee,stroke:#666,color:#000;
    class viajes,prov,comu servicio;
    class orq,pol,herr,ml,filtro,reglas interno;
    class gw,kafka infra;
    class cliente,bedrock externo;
```

**Leyenda:** celeste = componentes internos del Asistente; azul = servicios existentes de Trotamundos; violeta = infraestructura; gris = externos. Línea continua = llamada síncrona; línea punteada = evento o camino alternativo.

**Lo único que el asistente conoce de los demás servicios son sus APIs públicas y un evento nuevo.** No accede a ninguna base ajena y no modifica ningún servicio existente, salvo las dos operaciones nuevas de Proveedores (decisión 4.6). Así se cumple IA-7.

### 6.2 Diagrama de secuencia: reprogramación de una reserva (RF-25, RF-28)
```mermaid
sequenceDiagram
    autonumber
    actor US as Viajero
    box Servicio Asistente
        participant OR as Orquestador
        participant PC as PoliticaConfirmacion
    end
    participant LLM as Amazon Bedrock
    participant PR as Proveedores

    US->>OR: "Pasá mi auto de alquiler al día siguiente"
    OR->>LLM: mensaje + lista de herramientas (sin datos sensibles)
    LLM-->>OR: propone consultarOpcionesReprogramacion(reserva)
    OR->>PR: GET opciones-reprogramacion (token del usuario)
    PR-->>OR: opción sin costo: retiro el 11/11 a las 10:00
    OR->>LLM: resultado de la herramienta
    LLM-->>OR: propone solicitarReprogramacion(reserva, opción)
    OR->>PC: ¿requiere confirmación?
    PC-->>OR: sí: queda como acción pendiente
    OR-->>US: "¿Confirmás pasar el retiro al 11/11 a las 10:00?"
    US->>OR: Confirmar
    OR->>PR: POST reprogramaciones (token del usuario)
    PR-->>OR: 202 solicitud enviada al proveedor
    OR-->>US: "Listo, pedí el cambio. Lo vas a ver en tu panel en unos minutos."
    Note over PR: El proveedor confirma por webhook y la reserva<br/>se actualiza por el circuito de la Iteración 2
```

- **Pasos 3 y 7:** el modelo solo **propone** herramientas; el orquestador decide si las ejecuta (decisión 4.3).
- **Pasos 4 y 12:** cada llamada usa el token del usuario: Proveedores solo responde sobre reservas de ese usuario (decisión 4.2, SE-4).
- **Pasos 8 a 11:** la reprogramación modifica una reserva, así que espera la confirmación explícita del usuario (RF-28, SE-5).
- **Nota final:** el cambio confirmado por el proveedor llega al panel por el mismo circuito de siempre (decisión 4.6).


### 6.3 Decisiones registradas
| ADR | Decisión |
|-----|----------|
| [[ADR 014 Servicio Asistente con herramientas]] | Ubicación del asistente y acceso a los datos (IA-7, SE-4) |
| [[ADR 015 El modelo propone y el orquestador decide]] | Control de las acciones del asistente (SE-4, SE-5) |
| [[ADR 016 Amazon Bedrock detrás de un adaptador]] | Proveedor del LLM e integración (R-5, EV-4, DI-4) |

La derivación por evento (decisión 4.5) y la reprogramación (decisión 4.6) reutilizan mecanismos existentes y se registran en esta página.


## Paso 7: Analizar el diseño y revisar el objetivo

### 7.1 ¿Se cumplió el objetivo?
**Sí.** El asistente quedó definido como un servicio nuevo que se integra mediante las APIs públicas existentes, un evento nuevo (`CasoDerivado`) y dos operaciones nuevas en Proveedores. No se modificó la estructura de la primera ronda: **IA-7 queda resuelta**.

### 7.2 Cobertura de la funcionalidad primaria
| Requerimiento | Cómo se resuelve | Estado |
|---------------|------------------|--------|
| RF-23 | `ConversacionesController` con respuesta por partes (SSE). | Completely |
| RF-24 | Herramienta `consultarViajes` → Viajes. | Completely |
| RF-25 | Herramientas de reprogramación → Proveedores (decisión 4.6); diagrama 6.2. | Completely |
| RF-27 | Herramienta `derivarCaso` → evento `CasoDerivado` → Comunicaciones (decisión 4.5). | Completely |
| RF-28 | `PoliticaConfirmacion` en el orquestador ([[ADR 015 El modelo propone y el orquestador decide]]). | Completely |

### 7.3 Riesgos identificados
| ID | Riesgo | Se trata en |
|----|--------|-------------|
| RI-8 | El modelo **podría** afirmar datos incorrectos (por ejemplo, que un vuelo sale a horario cuando está demorado), lo que se conoce como *alucinación*. | Iteración 6 |
| RI-9 | En una disrupción masiva, la cantidad de consultas al LLM **podría** superar los límites del proveedor y disparar el costo (ES-3, IA-11). | Iteración 6 |

### 7.4 Design Kanban al final de la Iteración 5 (segunda ronda)
| Not yet addressed | Partially addressed | Completely addressed |
|-------------------|---------------------|----------------------|
| IA-12 | ES-3, SE-4, SE-5, SE-6, DI-4, RE-6, US-5<br>IA-11 | RF-23, RF-24, RF-25, RF-27, RF-28<br>R-5<br>IA-7 |

**Movimientos principales:**
- **IA-7 → Completely:** el asistente se sumó sin rediseñar la primera ronda.
- **RF-23 a RF-28 (Must) → Completely:** cada uno tiene componentes, herramientas e interfaces.
- **R-5 → Completely:** Amazon Bedrock no guarda las consultas ni las usa para entrenar ([[ADR 016 Amazon Bedrock detrás de un adaptador]]).
- **SE-4, SE-5 → Partially:** la estructura ya contiene la manipulación (token del usuario y confirmaciones); falta detectar y auditar los intentos, y validarlo con pruebas.
- **DI-4, SE-6, IA-11 → Partially:** existe el punto único de integración con el LLM (modo degradado, filtro y medición); faltan sus tácticas concretas.

### 7.5 Próxima iteración
La **Iteración 6** se enfoca en la calidad del asistente: ES-3 y RI-9 (picos y costo), SE-4 a SE-6 (seguridad y privacidad), DI-4 (falla del proveedor), RE-6 (tiempo de respuesta), US-5 e IA-12 (calidad de las respuestas) y RI-8 (alucinaciones).