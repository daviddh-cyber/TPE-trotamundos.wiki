# ADR-002: Comunicación híbrida, REST síncrono para consultas y eventos asíncronos entre servicios

- **Estado:** aceptada
- **Fecha:** 2026-10-21
- **Iteración:** [[Iteración 1]], paso 4 (decisión 4.2)

## Contexto y problema
Con el backend dividido en microservicios ([[ADR-001 Microservicios de grano grueso]]), hay que definir cómo se comunican. Los viajeros necesitan respuestas inmediatas, mientras que las actualizaciones de reservas llegan en olas (por ejemplo, durante una disrupción masiva) y deben llegar a varios servicios.

## Drivers de la decisión
- RE-1, RE-2: actualizaciones visibles en ≤ 5 minutos.
- RE-3: panel web con p95 ≤ 800 ms.
- ES-1: absorber la ola de actualizaciones de una disrupción.
- DI-1: que la falla de una instancia no se propague.
- IA-7: sumar nuevos consumidores (chatbot, analítica) sin modificar a quien publica.

## Opciones consideradas
1. Solo request-response síncrono (REST)
2. Solo eventos asíncronos
3. Híbrido: REST para consultas y eventos para la propagación de cambios

## Decisión
**Opción elegida: híbrido.** Las consultas de los clientes son síncronas (REST a través del API Gateway). Los cambios (reserva detectada, reserva actualizada, viaje actualizado) se propagan como **eventos publicados en un broker** (publicación-suscripción).

### Consecuencias
- **Positiva:** las olas de actualizaciones quedan en cola y se procesan sin perderse (ES-1).
- **Positiva:** quien publica un evento no conoce a sus consumidores: el chatbot o la analítica se suman sin cambios (IA-7).
- **Positiva:** si un consumidor se cae, los eventos lo esperan en el broker (DI-1).
- **Negativa:** consistencia eventual: un cambio tarda un tiempo en verse en todos los servicios (aceptable dentro del margen de 5 minutos de RE-1 y RE-2).
- **Negativa:** requiere un broker y mecanismos para rastrear un evento entre servicios (IA-2).

## Pros y contras de las opciones

### Solo REST síncrono
- **Bueno:** simple de implementar y depurar.
- **Malo:** si un servicio se cae o se pone lento, la falla se propaga a quienes lo llaman.
- **Malo:** una ola de actualizaciones debe atenderse en el momento.

### Solo eventos asíncronos
- **Bueno:** máximo desacoplamiento.
- **Malo:** no encaja con las consultas de los viajeros, que esperan una respuesta inmediata.

### Híbrido
- **Bueno:** cada tipo de interacción usa el mecanismo que mejor le sirve.
- **Malo:** conviven dos estilos de comunicación que hay que documentar (OpenAPI y AsyncAPI).