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