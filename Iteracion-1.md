# Iteración 1: Estructura general del sistema

## Paso 1: Revisar las entradas

| Categoría | Detalle |
|-----------|---------|
| Propósito del diseño | Sistema nuevo (*greenfield*) en un dominio maduro (gestión y agregación de reservas de viaje). Se sigue la hoja de ruta recomendada para este contexto: estructura general → funcionalidad primaria → atributos de calidad. |
| Funcionalidad primaria | RF-01, RF-02, RF-03, RF-04, RF-08, RF-09, RF-12, RF-13 (requerimientos Must) |
| Escenarios de calidad (drivers) | Principales (A, A): RE-2, ES-1, DI-2. Secundarios (A, M): RE-1, RE-3, DI-1, IN-1, SE-1, SE-2, EV-1, US-3 |
| Restricciones | R-1, R-2, R-3, R-4 |
| Inquietudes arquitectónicas | IA-1 a IA-7 |

Ver el detalle de cada driver en las páginas [[Requerimientos funcionales]], [[Atributos de calidad]], [[Alcance]] y [[Drivers]].

### Plan tentativo de iteraciones
| Iteración | Objetivo | Drivers principales |
|-----------|----------|---------------------|
| 1 | Establecer la estructura general del sistema | IA-1, IA-5, IA-7 (teniendo presentes RE-2, ES-1, DI-2, SE-1, SE-2) |
| 2 | Estructuras que soportan la funcionalidad primaria | RF Must, R-3, EV-1 |
| 3 | Rendimiento, escalabilidad y disponibilidad | RE-2, ES-1, DI-2, RE-1, RE-3, DI-1, US-3, IA-2 |
| 4 | Seguridad e integración con sistemas externos | SE-1, SE-2, IN-1, IA-3 |

> El plan puede cambiar: cada iteración puede generar nuevas inquietudes o mover drivers de una iteración a otra.

### Design Kanban inicial
| Not yet addressed | Partially addressed | Completely addressed |
|-------------------|---------------------|----------------------|
| RF-01, RF-02, RF-03, RF-04, RF-08, RF-09, RF-12, RF-13<br>RE-1, RE-2, RE-3, ES-1, DI-1, DI-2, IN-1, SE-1, SE-2, EV-1, US-3<br>R-1, R-2, R-3, R-4<br>IA-1, IA-2, IA-3, IA-4, IA-5, IA-6, IA-7 | — | — |