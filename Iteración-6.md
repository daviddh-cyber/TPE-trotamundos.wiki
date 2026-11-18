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