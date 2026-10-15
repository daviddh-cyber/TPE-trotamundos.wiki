# 1. Análisis inicial

## 1.1 Descripción del sistema
Trotamundos es un panel de gestión de viajes, web y móvil, que reúne en un único lugar todas las reservas de un viajero (vuelos, hoteles, autos y, a futuro, trenes y autobuses), organizadas por viaje. Las reservas se incorporan de tres formas:
- automáticamente, escaneando el correo del usuario;
- a través de integraciones con aerolíneas, hoteles y rentadoras;
- manualmente, cargadas por el propio usuario.

El objetivo es que el viajero no tenga que rastrear múltiples aplicaciones y bandejas de correo: Trotamundos es su **único punto de verdad** sobre sus viajes.

## 1.2 Objetivos de negocio
| ID | Objetivo |
|----|----------|
| OB-1 | Ser el único punto de verdad de las reservas del viajero, para lograr su retención y uso frecuente. |
| OB-2 | Operar a escala global (15 M de cuentas, 2 M de usuarios activos semanales), en múltiples regiones. |
| OB-3 | Monetizar los datos analíticos de viajes (tendencias, destinos, cancelaciones) a través del equipo de datos. |
| OB-4 | Evolucionar rápido: incorporar nuevos medios de transporte y módulos avanzados (recomendador o chatbot) con bajo costo de cambio. |
| OB-5 | Ganar la confianza del usuario protegiendo su correo y sus datos personales. |

## 1.3 Stakeholders
| Stakeholder | Interés principal | Origen |
|-------------|-------------------|--------|
| Viajero (usuario web y móvil) | Ver sus viajes completos y actualizados, rápido y desde cualquier lugar. Que su correo y sus datos estén protegidos. | Enunciado |
| Persona con quien se comparte un itinerario | Ver solo el itinerario que le compartieron, de forma simple. | Enunciado (seguridad) |
| Equipo de datos de Trotamundos | Ejecutar consultas analíticas pesadas sin depender de la operación diaria. | Enunciado (analítica) |
| Agencia de viajes preferida | Recibir los casos del viajero con la información necesaria para resolverlos rápido. | Enunciado (resolución de problemas) |
| Dirección de la startup | Crecer rápido, controlar costos y monetizar los datos. | Enunciado (es quien financia el sistema) |
| Equipo de desarrollo y operaciones | Desplegar, mantener y evolucionar el sistema con bajo riesgo. | Inferido (evolucionabilidad) |
| Organismos de protección de datos personales (por ej., GDPR) | Que el tratamiento de correos y datos personales cumpla la normativa de cada región. | Inferido (uso global + datos personales) |