# ADR-005: Java y Spring Boot para el backend

- **Estado:** aceptada
- **Fecha:** 2026-10-22
- **Iteración:** [[Iteración 2]], paso 4 (decisión 4.4)

## Contexto y problema
Los microservicios definidos en la [[Iteración 1]] necesitan un lenguaje y un framework para implementarse. La decisión quedó pendiente como IA-8 y debe tomarse antes de diseñar el interior de los servicios y de empezar el prototipo.

## Drivers de la decisión
- IA-5: aprovechar los conocimientos del equipo.
- R-3: generar código a partir de las especificaciones OpenAPI.
- R-4: terminar el prototipo dentro del plazo.
- Integración con Kafka ([[ADR 004 Apache Kafka como broker de eventos]]).

## Opciones consideradas
1. Java + Spring Boot
2. Go

## Decisión
**Opción elegida: Java 21 + Spring Boot 3.** Es el lenguaje que mejor conoce el equipo, y Spring cubre todo lo que necesitan los servicios: API REST, consumo y publicación de eventos en Kafka (Spring Kafka), acceso a PostgreSQL (Spring Data) y generación de código desde OpenAPI. Además, es el stack del caso de estudio de la cátedra, que sirve como referencia.

### Consecuencias
- **Positiva:** el equipo puede entender y revisar el código del prototipo sin aprender un lenguaje nuevo.
- **Positiva:** soporte maduro para Kafka, PostgreSQL y OpenAPI, sin integraciones manuales.
- **Negativa:** cada servicio consume más memoria y tarda más en arrancar que en Go. Se mitiga levantando en el prototipo solo los servicios necesarios.

## Pros y contras de las opciones

### Java + Spring Boot
- **Bueno:** conocimiento del equipo y ecosistema muy completo.
- **Malo:** servicios más pesados.

### Go
- **Bueno:** servicios livianos, rápidos y con código simple.
- **Malo:** el equipo lo conoce menos; más esfuerzo para integrar Kafka y la generación desde OpenAPI.