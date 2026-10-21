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


## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** establecer la estructura general del sistema (**IA-1**).

Al ser un sistema nuevo, la primera iteración define los elementos principales y cómo se comunican. Sin esa estructura no es posible aplicar tácticas para los atributos de calidad, que se refinan en las iteraciones 3 y 4.

### Drivers que se atacan
| Driver | Por qué en esta iteración |
|--------|---------------------------|
| IA-1 | Es el objetivo de la iteración. |
| IA-5 | Las tecnologías base se eligen junto con la estructura, aprovechando lo que conoce el equipo. |
| IA-7 | La estructura debe permitir sumar el chatbot en la 2da entrega sin rediseñar. |

### Drivers que se tienen presentes
La estructura elegida no debe impedir cumplirlos más adelante:

| Driver | Qué exige de la estructura |
|--------|----------------------------|
| RE-2 | Procesar continuamente ~7,5 M de buzones, separado de la atención de los usuarios. |
| ES-1 | Poder escalar las partes más exigidas sin escalar todo el sistema. |
| DI-2 | Poder desplegarse en más de una región. |
| SE-1, SE-2 | Un punto de entrada controlado y datos sensibles (tokens de correo) aislados. |
| R-1, R-2 | Integraciones con proveedores mediante APIs estándar y acceso al correo solo con OAuth. |
| R-4 | La estructura no puede ser tan compleja que el prototipo no se termine en el plazo. |


## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| Trotamundos completo (la caja central del [[Diagrama de contexto]]) | Descomposición | Es un sistema nuevo y todavía no tiene estructura interna. Se lo divide en sus elementos principales, que se refinan en las iteraciones siguientes. |

Las interfaces externas ya están definidas por el diagrama de contexto: viajeros (web y móvil), personas con itinerarios compartidos, equipo de datos, proveedores de correo, proveedores de viaje, agencias y redes sociales. La descomposición debe asignar cada una de esas interacciones a algún elemento interno.