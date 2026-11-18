# Iteración 6: Calidad del asistente virtual

Segunda iteración de la segunda ronda de diseño. Refina el asistente definido en la [[Iteración 5]] para cumplir sus escenarios de calidad ([[Análisis del chatbot]], sección 5).

## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** que el asistente sea seguro, confiable, rápido y de costo controlado, incluso durante una disrupción masiva.

### Drivers que se atacan
| Driver | Qué exige |
|--------|-----------|
| **ES-3** | ~33 mensajes/s en una disrupción, sin perder mensajes. |
| **SE-4** | 0 datos de otros usuarios expuestos y el 100 % de los intentos de manipulación auditados. |
| SE-5 | 0 acciones ejecutadas sin confirmación del usuario. |
| SE-6 | 0 credenciales o tokens de correo enviados al proveedor del LLM. |
| DI-4 | Respuesta (aunque sea degradada) al 100 % de los mensajes si el proveedor del LLM falla. |
| RE-6 | Comienzo de la respuesta en ≤ 2 s y respuesta completa en ≤ 6 s (p95). |
| US-5 | Al menos el 70 % de las conversaciones resueltas sin derivar. |
| IA-11 | Controlar el costo del uso del LLM. |
| IA-12 | Evaluar la calidad de las respuestas y detectar si empeoran. |

### Riesgos que se resuelven
| Riesgo | Descripción |
|--------|-------------|
| RI-8 | El modelo podría afirmar datos incorrectos (*alucinaciones*). |
| RI-9 | Una disrupción podría superar los límites del proveedor del LLM y disparar el costo. |

## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| **Orquestador** del Asistente | Mejora | Concentra las reglas de seguridad y de calidad de las respuestas (SE-4, SE-5, RI-8). |
| **`ModeloLenguaje`** y sus adaptadores | Mejora | Punto único para el control de costos, la detección de fallas y el modo degradado (IA-11, DI-4, RI-9). |
| **`FiltroDatosSensibles`** | Mejora | Debe definir qué datos se bloquean antes de enviarlos al proveedor (SE-6). |
| **API Gateway** | Mejora | Debe limitar cuántos mensajes puede enviar cada usuario (ES-3, IA-11). |
| **Pruebas de conversaciones de referencia** | Descomposición | Elemento nuevo, fuera del sistema en ejecución: un conjunto de conversaciones con sus respuestas esperadas, que se ejecuta antes de cada despliegue (IA-12). |


## Paso 4: Elegir los conceptos de diseño (tácticas)

Las tácticas siguen los catálogos de *Software Architecture in Practice* (Bass et al., 4ta ed.): rendimiento (cap. 9), disponibilidad (cap. 4) y seguridad (cap. 11).

Escala: **++** favorece mucho · **+** favorece · **0** neutro · **−** perjudica · **−−** perjudica mucho.

### Decisión 4.1: Picos de consultas y costo del LLM (ES-3, RI-9, IA-11)

> **Supuesto S-21:** durante una disrupción masiva, al menos el 60 % de los mensajes al asistente son consultas de estado ("¿qué pasa con mi vuelo?").

**El problema en números:** con el diseño de la [[Iteración 5]], cada mensaje requiere **2 consultas al LLM**: una para interpretar el mensaje y elegir la herramienta, y otra para redactar la respuesta. En una disrupción (~33 mensajes/s, S-17) serían **~66 consultas por segundo** al proveedor, que limita cuántas acepta por minuto y cobra por cada una.

| Driver | A. Escalar el Asistente y consultar al LLM en cada mensaje | B. Contratar capacidad reservada en el proveedor del LLM | C. Reducir y controlar la demanda al LLM |
|--------|:---:|:---:|:---:|
| ES-3 (33 mensajes/s sin perder mensajes) | − | ++ | ++ |
| RI-9 (límites del proveedor) | −− | ++ | + |
| IA-11 (costo) | − | −− | ++ |
| RE-6 (tiempo de respuesta) | 0 | + | ++ |
| R-4 (complejidad) | ++ | + | − |

- **A. Consultar siempre al LLM:** el Asistente escala, pero el proveedor no. En una disrupción se superan sus límites y los mensajes fallan, justo cuando más se usa el asistente.
- **B. Capacidad reservada:** el proveedor garantiza la capacidad del pico, pero se paga todo el tiempo, aunque las disrupciones ocurran pocas veces al año. Es el mismo problema que la capacidad fija de la [[Iteración 3]] (decisión 4.2).
- **C. Reducir y controlar la demanda:** responder sin el LLM todo lo que se pueda y limitar lo que llega al proveedor.

**Decisión: C. Reducir y controlar la demanda al LLM.** Tácticas aplicadas (rendimiento, cap. 9):

| Táctica | Aplicación en Trotamundos | Drivers |
|---------|---------------------------|---------|
| **Reducir la sobrecarga computacional** | **Camino rápido:** el `MotorReglas` revisa primero cada mensaje. Si reconoce con seguridad una consulta de estado, la responde con una **plantilla** armada con los datos de Viajes, sin consultar al LLM, y ofrece botones con los siguientes pasos ("Ver opciones de reprogramación", "Hablar con la agencia"). Si no la reconoce, el mensaje sigue al LLM. | ES-3, IA-11, RE-6 |
| **Reducir la sobrecarga computacional** | Al LLM se le envían solo los últimos 10 mensajes de la conversación, no el historial completo. | IA-11 |
| **Gestionar las solicitudes de trabajo** | El API Gateway limita cada usuario a 10 mensajes por minuto (una conversación normal tiene 5 mensajes en total, S-17). Si se supera, responde `429` con un aviso amable. | ES-3, IA-11 |
| **Priorizar eventos** | Las consultas de estado nunca esperan en la cola del LLM, porque las resuelve el camino rápido. | ES-3 |
| **Acotar el tamaño de las colas** | Cada instancia del Asistente envía al LLM una cantidad máxima de consultas simultáneas. Si un mensaje lleva más de 3 s esperando su turno, se responde en **modo degradado** (decisión 4.2): nunca se descarta. | ES-3 |
| **Aumentar los recursos** | El Asistente escala automáticamente según la cantidad de mensajes en curso, igual que los demás servicios ([[Iteración 3]], decisión 4.2). | ES-3 |

**Resultado en números:** con S-21, solo el 40 % de los mensajes llega al LLM: 33 × 0,4 = **~13 mensajes/s, ~26 consultas/s** en lugar de 66. Esto reduce la carga y el costo de una disrupción en un 60 %. Además:
- Se solicita al proveedor, por adelantado, un límite de consultas por minuto dimensionado para ese pico (RI-9).
- El costo de cada consulta ya se mide en el adaptador ([[Iteración 5]], decisión 4.4). Una alarma avisa al equipo cuando el gasto del mes supera el 80 % del presupuesto (IA-11).

> **Beneficio adicional:** una respuesta armada con una plantilla usa los datos tal como están en Viajes. En las consultas de estado, que son las más frecuentes, el modelo no puede afirmar datos incorrectos (RI-8, decisión 4.6).

### Decisión 4.2: Falla del proveedor del LLM (DI-4)

| Driver | A. Reintentar hasta obtener respuesta | B. Circuit breaker + modo degradado | C. B + región alternativa del proveedor |
|--------|:---:|:---:|:---:|
| DI-4 (falla detectada en ≤ 30 s) | −− | ++ | ++ |
| DI-4 (100 % de los mensajes con respuesta) | −− | + | ++ |
| DI-4 (el resto de Trotamundos no se ve afectado) | − | ++ | ++ |
| Costo y complejidad | ++ | + | 0 |

- **A. Reintentar:** si el proveedor no responde, los mensajes se acumulan esperando y el Asistente se satura.
- **B. Circuit breaker + modo degradado:** cuando el proveedor falla repetidamente, se dejan de enviarle consultas y el asistente responde con el `MotorReglas`.
- **C. B + región alternativa:** Bedrock funciona en cada región de AWS por separado. Si falla en una región, el adaptador consulta el mismo modelo en otra región donde también está desplegado Trotamundos ([[ADR 010 Despliegue multirregión]]). Solo si fallan ambas se pasa al modo degradado.

**Decisión: C. Circuit breaker + región alternativa + modo degradado.** Tácticas aplicadas (disponibilidad, cap. 4):

| Familia | Táctica | Aplicación en Trotamundos |
|---------|---------|---------------------------|
| Detectar | **Detección de excepciones** + **monitoreo** | Una consulta falla si el proveedor responde con error o si no empieza a responder en **5 s**. Si falla al menos la mitad de las últimas 20 consultas, en una ventana de 10 s, el circuito se abre: la falla se detecta en ≤ 10 s (DI-4 pide ≤ 30 s). |
| Recuperarse | **Reintento** | Un único reintento, solo para errores transitorios y sin superar el límite de 5 s. |
| Recuperarse | **Redundancia: repuesto** | Con el circuito abierto, el adaptador usa Bedrock en la región alternativa. |
| Recuperarse | **Degradación** | Si también falla la región alternativa, responde el `MotorReglas`: consultas de estado con plantillas y, para todo lo demás, la opción de derivar a la agencia. El usuario ve un aviso: "El asistente funciona en modo limitado". |
| Recuperarse | **Reintroducción** | Cada 30 s, el circuito deja pasar una consulta de prueba. Si responde bien, vuelve solo al modo normal (DI-4). |
| Prevenir | **Sacar de servicio** | Mientras el circuito está abierto, no se envían consultas al proveedor caído: el Asistente no se satura esperando respuestas que no van a llegar. |

> **El resto de Trotamundos no se entera:** el Asistente es un servicio separado ([[ADR 014 Servicio Asistente con herramientas]]). Además, dentro del Asistente, las consultas al LLM tienen su propio grupo de hilos (*bulkhead*), así que una demora del proveedor no bloquea las herramientas ni el historial.

### Decisión 4.3: Tiempo de respuesta (RE-6)

**El problema en números:** según S-20, el proveedor tarda entre 1 y 3 s en empezar a responder. Con 2 consultas por mensaje (decisión 4.1), el usuario esperaría hasta **~6 s** antes de ver la primera palabra. RE-6 exige ≤ 2 s.

| Driver | A. Enviar la respuesta completa al final | B. Enviar la respuesta por partes (SSE) | C. B + camino rápido + aviso de progreso + modelo liviano para interpretar |
|--------|:---:|:---:|:---:|
| RE-6 (comienzo en ≤ 2 s) | −− | − | ++ |
| RE-6 (respuesta completa en ≤ 6 s) | − | − | + |
| IA-11 (costo) | 0 | 0 | + |
| R-4 (complejidad) | ++ | + | − |

- **A. Respuesta completa:** el usuario mira una pantalla vacía durante toda la espera.
- **B. Por partes:** solo ayuda en la segunda consulta. La primera, que elige la herramienta, no se puede mostrar al usuario.
- **C. Combinación de tácticas:** ver la tabla siguiente.

**Decisión: C.** Tácticas aplicadas (rendimiento, cap. 9):

| Táctica | Aplicación en Trotamundos |
|---------|---------------------------|
| **Reducir la sobrecarga computacional** | Las consultas de estado van por el camino rápido (decisión 4.1) y se responden en menos de 1 s. |
| **Aumentar la eficiencia en el uso de los recursos** | La interpretación del mensaje usa un **modelo liviano**, más rápido y barato. Solo la redacción de la respuesta usa el modelo principal. Ambos se acceden por el mismo adaptador. |
| **Mantener múltiples copias de los datos** | `consultarViajes` lee el panel desde la caché de la [[Iteración 3]], que responde en milisegundos. |
| **Introducir concurrencia** | Si el modelo propone varias herramientas, el orquestador las ejecuta en paralelo. |
| **Acotar los tiempos de ejecución** | Las herramientas tienen un límite de 1 s, y el LLM uno de 5 s para empezar a responder (decisión 4.2). |

Además, apenas el modelo elige una herramienta, el orquestador envía un **aviso de progreso** por SSE con datos concretos: "Estoy consultando las opciones para tu vuelo AR1234…".

**Presupuesto de tiempo** de un mensaje que requiere al LLM (valores típicos):

| Etapa | Tiempo | Acumulado |
|-------|:------:|:---------:|
| Interpretar el mensaje (modelo liviano) | ~1 s | 1 s |
| Ejecutar la herramienta | ≤ 0,2 s | **~1,2 s → aviso de progreso visible** (≤ 2 s ✓) |
| Comienzo de la redacción (modelo principal) | 1 a 2 s | ~3 s |
| Redacción completa | ~2 s | **~5 s** (≤ 6 s ✓) |

> Estos tiempos son estimaciones basadas en S-20; se validan con pruebas de carga antes de la salida a producción.