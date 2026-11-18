# Trotamundos – Diseño de Sistemas de Software

Trabajo Práctico Especial – Facultad de Ciencias Exactas (UNICEN)

**Integrantes:**
- David Herrera
- Carlos Urquiza

## Primera entrega

### Análisis y drivers
1. [[Análisis inicial]]
2. [[Alcance]]
3. [[Diagrama de contexto]]
4. [[Requerimientos funcionales]]
5. [[Atributos de calidad]]
6. [[Drivers]]

### Diseño con ADD (primera ronda)
- [[Iteración 1]]: estructura general
- [[Iteración 2]]: funcionalidad primaria
- [[Iteración 3]]: rendimiento, escalabilidad y disponibilidad
- [[Iteración 4]]: seguridad y privacidad

### Decisiones de arquitectura
- [[ADR 001 Microservicios de grano grueso]]
- [[ADR 002 Comunicación híbrida]]
- [[ADR 003 API Gateway]]
- [[ADR 004 Apache Kafka como broker de eventos]]
- [[ADR 005 Java y Spring Boot]]
- [[ADR 006 Modelo de reservas extensible]]
- [[ADR 007 Capas y patrón Adaptador]]
- [[ADR 008 Notificaciones push para detectar correos]]
- [[ADR 009 Escalado automático con caché y degradación]]
- [[ADR 010 Despliegue multirregión]]
- [[ADR 011 Acceso de invitados con verificación del correo]]
- [[ADR 012 Cifrado de tokens con gestor de claves]]
- [[ADR 013 Cognito y Spring Cloud Gateway]]

## Segunda entrega: asistente virtual (chatbot)

### Análisis y drivers
- [[Análisis del chatbot]]

### Diseño con ADD (segunda ronda)
- [[Iteración 5]]: estructura y funcionalidad primaria del asistente
- [[Iteración 6]]: calidad del asistente

### Decisiones de arquitectura
- [[ADR 014 Servicio Asistente con herramientas]]
- [[ADR 015 El modelo propone y el orquestador decide]]
- [[ADR 016 Amazon Bedrock detrás de un adaptador]]
- [[ADR 017 Camino rápido sin LLM]]
- [[ADR 018 Circuit breaker y región alternativa del LLM]]
- [[ADR 019 Defensa en profundidad del asistente]]
- [[ADR 020 Verificación de respuestas y pruebas de referencia]]

## Prototipo
- [[Prototipo]]: actualización de reservas (1ra entrega) y asistente virtual (2da entrega)