# ADR-004: Apache Kafka como broker de eventos

- **Estado:** aceptada
- **Fecha:** 2026-10-21
- **Iteración:** [[Iteración 1]], paso 5 (sección 5.5)

## Contexto y problema
La comunicación por eventos ([[ADR 002 Comunicación híbrida]]) requiere un broker que transporte los eventos entre servicios. Hay que elegir la tecnología.

## Drivers de la decisión
- ES-1: soportar el volumen de eventos de una disrupción masiva.
- RE-1: procesar en orden las actualizaciones de una misma reserva.
- IA-7: que un consumidor nuevo (chatbot, analítica) pueda procesar eventos pasados.
- R-4: que sea viable de levantar en el prototipo.

## Opciones consideradas
1. RabbitMQ
2. Apache Kafka

## Decisión
**Opción elegida: Apache Kafka.** Conserva los eventos en un log persistente, mantiene el orden por clave (por ejemplo, por identificador de reserva) y soporta altos volúmenes. Para el prototipo se levanta con un solo nodo en Docker.

### Consecuencias
- **Positiva:** un servicio nuevo puede reprocesar el historial de eventos (IA-7, analítica).
- **Positiva:** las actualizaciones de una misma reserva se procesan en orden.
- **Positiva:** si un consumidor falla, retoma desde el último evento procesado.
- **Negativa:** es más pesado y complejo de operar que RabbitMQ.

## Pros y contras de las opciones

### RabbitMQ
- **Bueno:** más simple de configurar y liviano para el prototipo.
- **Malo:** los mensajes se eliminan una vez consumidos: un consumidor nuevo no ve el historial.

### Apache Kafka
- **Bueno:** log persistente, orden por clave y alto volumen.
- **Malo:** mayor complejidad operativa.