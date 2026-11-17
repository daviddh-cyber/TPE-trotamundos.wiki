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