# ADR-017: Camino rápido sin LLM y control de la demanda al proveedor

- **Estado:** aceptada
- **Fecha:** 2026-11-18
- **Iteración:** [[Iteración 6]], paso 4 (decisiones 4.1 y 4.3) y paso 5 (secciones 5.3 y 5.4)

## Contexto y problema
Con el diseño de la [[Iteración 5]], cada mensaje al asistente requiere 2 consultas al LLM: una para interpretar el mensaje y otra para redactar la respuesta. En una disrupción masiva (~33 mensajes/s, S-17) serían ~66 consultas por segundo. El proveedor limita cuántas acepta por minuto (RI-9) y cobra por cada una (IA-11). Además, cada consulta tarda entre 1 y 3 s en empezar a responder (S-20), y RE-6 exige que el usuario vea el comienzo de la respuesta en ≤ 2 s.

## Drivers de la decisión
- ES-3: 33 mensajes/s sin perder mensajes y con menos del 1 % de errores.
- RI-9: límites de consultas del proveedor del LLM.
- IA-11: costo por consulta.
- RE-6: comienzo de la respuesta en ≤ 2 s y respuesta completa en ≤ 6 s (p95).

## Opciones consideradas
1. Escalar el Asistente y consultar al LLM en cada mensaje.
2. Contratar capacidad reservada en el proveedor del LLM.
3. Reducir y controlar la demanda al LLM.

## Decisión
**Opción elegida: 3. Reducir y controlar la demanda al LLM.** Durante una disrupción, al menos el 60 % de los mensajes son consultas de estado (S-21). El diseño aprovecha esto:
- **Camino rápido:** el `MotorReglas` revisa primero cada mensaje. Si reconoce una consulta de estado, `PlantillasRespuesta` arma la respuesta con los datos de Viajes, sin consultar al LLM.
- **Límite por usuario:** el API Gateway acepta hasta 10 mensajes por minuto de cada usuario.
- **Cola acotada:** si un mensaje espera más de 3 s su turno para el LLM, se responde en modo degradado, nunca se descarta.
- **Dos modelos:** un modelo liviano interpreta el mensaje, y solo la redacción usa el modelo principal.
- **Aviso de progreso:** apenas se elige una herramienta, el usuario ve un aviso con datos concretos ("Estoy consultando las opciones para tu vuelo AR1234…").
- **Control del costo:** historial acotado a los últimos 10 mensajes y una alarma al superar el 80 % del presupuesto mensual.

Tácticas de rendimiento (Bass, cap. 9): reducir la sobrecarga computacional, gestionar las solicitudes de trabajo, priorizar eventos, acotar el tamaño de las colas, aumentar los recursos y aumentar la eficiencia en el uso de los recursos.

### Consecuencias
- **Positiva:** en una disrupción llegan al LLM ~13 mensajes/s (~26 consultas/s) en lugar de 33 (66 consultas): un 60 % menos de carga y de costo (ES-3, RI-9, IA-11).
- **Positiva:** las consultas de estado se responden en menos de 1 s (RE-6).
- **Positiva:** las respuestas por plantilla usan los datos tal como están en Viajes, sin riesgo de alucinaciones (RI-8).
- **Negativa:** el `MotorReglas` puede clasificar mal un mensaje. Se mitiga respondiendo con botones que ofrecen los siguientes pasos y la opción de seguir conversando.
- **Negativa:** usar dos modelos duplica la configuración y las pruebas (IA-12).
- **Negativa:** el beneficio depende de S-21; si las consultas de estado fueran menos, la carga sobre el LLM sería mayor. Se verifica con las métricas de producción.

## Pros y contras de las opciones

### 1. Consultar al LLM en cada mensaje
- **Bueno:** el diseño más simple; todas las respuestas tienen la misma calidad.
- **Malo:** en una disrupción se superan los límites del proveedor y los mensajes fallan, justo cuando más se usa el asistente.

### 2. Capacidad reservada
- **Bueno:** el proveedor garantiza la capacidad del pico.
- **Malo:** se paga todo el tiempo una capacidad que se usa pocas veces al año, como la capacidad fija descartada en [[ADR 009 Escalado automático con caché y degradación]].

### 3. Reducir y controlar la demanda
- **Bueno:** menos carga, menos costo y respuestas más rápidas para las consultas más frecuentes.
- **Malo:** más componentes en el Asistente (clasificación, plantillas y cola acotada).