# ADR-018: Circuit breaker, región alternativa y modo degradado ante fallas del LLM

- **Estado:** aceptada
- **Fecha:** 2026-11-18
- **Iteración:** [[Iteración 6]], paso 4 (decisión 4.2) y paso 6 (diagrama 6.2)

## Contexto y problema
El asistente depende de un proveedor externo del LLM (S-16), que puede dejar de responder o responder con errores. DI-4 exige detectar la falla en ≤ 30 s, responder el 100 % de los mensajes (aunque sea en forma degradada), no afectar al resto de Trotamundos y volver solo al modo normal cuando el proveedor se recupera.

## Drivers de la decisión
- DI-4: falla detectada en ≤ 30 s.
- DI-4: el 100 % de los mensajes recibe una respuesta.
- DI-4: el resto de Trotamundos no se ve afectado.
- DI-4: vuelta automática al modo normal.

## Opciones consideradas
1. Reintentar hasta obtener respuesta.
2. Circuit breaker + modo degradado.
3. Circuit breaker + región alternativa del proveedor + modo degradado.

## Decisión
**Opción elegida: 3. Circuit breaker + región alternativa + modo degradado.** Se implementa en el `AdaptadorBedrock` con Resilience4j, ya elegida en la [[Iteración 3]]:
- **Detección:** una consulta falla si el proveedor responde con error o no empieza a responder en 5 s. Si falla al menos la mitad de las últimas 20 consultas, en una ventana de 10 s, el circuito se abre.
- **Reintento:** uno solo, para errores transitorios, sin superar el límite de 5 s.
- **Región alternativa:** con el circuito abierto, se consulta Bedrock en la región secundaria ([[ADR 010 Despliegue multirregión]]).
- **Modo degradado:** si también falla la región alternativa, responde el `MotorReglas`: consultas de estado con plantillas y, para todo lo demás, la opción de derivar a la agencia. El usuario ve el aviso "El asistente funciona en modo limitado".
- **Vuelta al modo normal:** cada 30 s pasa una consulta de prueba; si responde bien, el circuito se cierra.
- **Aislamiento (*bulkhead*):** las consultas al LLM usan su propio grupo de hilos, así que una demora del proveedor no bloquea las herramientas ni el historial.

Tácticas de disponibilidad (Bass, cap. 4): detección de excepciones, monitoreo, reintento, redundancia (repuesto), degradación, reintroducción y sacar de servicio.

### Consecuencias
- **Positiva:** la falla se detecta en ≤ 10 s, por debajo de los 30 s de DI-4.
- **Positiva:** si la falla es de una sola región, los usuarios siguen recibiendo respuestas completas, no degradadas.
- **Positiva:** el Asistente es un servicio separado ([[ADR 014 Servicio Asistente con herramientas]]) y aísla las consultas al LLM, así que una falla del proveedor no afecta al resto de Trotamundos.
- **Negativa:** consultar otra región agrega latencia (del orden de 100 ms) mientras dura la falla.
- **Negativa:** en modo degradado, el asistente solo resuelve consultas de estado y derivaciones; durante ese tiempo baja el porcentaje de conversaciones resueltas sin derivar (US-5).
- **Negativa:** si el modelo deja de funcionar en todas las regiones a la vez, la región alternativa no ayuda y solo queda el modo degradado.

## Pros y contras de las opciones

### 1. Reintentar hasta obtener respuesta
- **Bueno:** no requiere componentes adicionales.
- **Malo:** los mensajes se acumulan esperando, el Asistente se satura y el usuario no recibe respuesta.

### 2. Circuit breaker + modo degradado
- **Bueno:** detecta la falla rápido y siempre responde algo.
- **Malo:** ante cualquier falla, aunque sea de una sola región, el asistente pasa directamente al modo limitado.

### 3. Circuit breaker + región alternativa + modo degradado
- **Bueno:** dos niveles de recuperación; el modo limitado queda como último recurso.
- **Malo:** hay que configurar el acceso a Bedrock en dos regiones y probar ambos caminos.