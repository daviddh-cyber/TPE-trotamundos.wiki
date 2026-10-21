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


## Paso 4: Elegir los conceptos de diseño

Cada decisión se evalúa contra los drivers de la iteración. Escala: **++** favorece mucho · **+** favorece · **0** neutro · **−** perjudica · **−−** perjudica mucho.

### Decisión 4.1: Estilo general del backend

| Driver | A. Monolito en capas | B. Monolito modular | C. Microservicios de grano grueso |
|--------|:---:|:---:|:---:|
| RE-2 (correo en ≤ 5 min) | − | − | ++ |
| ES-1 (picos de 10x) | −− | − | ++ |
| DI-2 (caída de una región) | 0 | 0 | + |
| IA-7 (sumar el chatbot) | − | + | ++ |
| R-4 (plazo del prototipo) | ++ | + | − |

- **A. Monolito en capas:** es la opción más simple de construir. Pero el escaneo de ~7,5 M de buzones (RE-2) competiría por recursos con la atención de los viajeros, y ante un pico (ES-1) habría que replicar la aplicación entera.
- **B. Monolito modular:** ordena el código en módulos con límites claros y facilita sumar el chatbot. Pero sigue siendo una sola unidad de despliegue: no permite escalar por separado el procesamiento de correo y la atención de usuarios.
- **C. Microservicios de grano grueso:** pocos servicios (entre 5 y 7), cada uno con una responsabilidad de negocio clara, su propia base de datos y despliegue independiente. Permite escalar solo las partes exigidas (procesamiento de correo, consultas del panel), aislar fallas y sumar el chatbot como un servicio nuevo.

**Decisión: C. Microservicios de grano grueso**, con **una base de datos por servicio**. Ningún servicio accede a la base de otro; se evita la base de datos compartida, que acopla a los servicios.

**Cómo se mitiga R-4:** se usan servicios de grano grueso (no decenas de servicios chicos), y el prototipo implementa solo los necesarios para demostrar los drivers principales.

### Decisión 4.2: Comunicación entre servicios

| Driver | A. Solo request-response síncrono (REST) | B. Solo eventos asíncronos | C. Híbrido |
|--------|:---:|:---:|:---:|
| RE-1, RE-2 (actualizaciones en ≤ 5 min) | 0 | ++ | ++ |
| RE-3 (panel en ≤ 800 ms) | + | − | + |
| ES-1 (ola de actualizaciones en un pico) | −− | ++ | ++ |
| DI-1 (falla de una instancia) | − | + | + |
| IA-7 (sumar el chatbot) | 0 | + | + |
| R-4 (plazo del prototipo) | ++ | − | 0 |

- **A. Solo REST síncrono:** es simple, pero si un servicio se cae o se pone lento, la falla se propaga a los que lo llaman. Además, ante una ola de actualizaciones, todas deben atenderse en el momento.
- **B. Solo eventos asíncronos:** desacopla los servicios y absorbe picos en una cola. Pero las consultas de los viajeros necesitan una respuesta inmediata, que no encaja con un modelo solo de eventos.
- **C. Híbrido:** las **consultas** de los clientes son síncronas (REST), y la **propagación de cambios** entre servicios es asíncrona, mediante **eventos publicados en un broker** (patrón publicación-suscripción). Por ejemplo, "se detectó una reserva" o "un vuelo cambió de horario".

**Decisión: C. Híbrido.** Los eventos permiten que la ola de actualizaciones de una disrupción (ES-1) quede en cola y se procese sin perderse, y que nuevos consumidores (el chatbot, la analítica) se sumen sin modificar a quien publica.

### Decisión 4.3: Punto de entrada para los clientes

| Driver | A. Clientes acceden directo a cada servicio | B. API Gateway |
|--------|:---:|:---:|
| SE-1 (acceso no autorizado bloqueado) | − | ++ |
| SE-2 (protección de datos) | − | + |
| EV-1, IA-7 (cambiar o sumar servicios) | − | + |
| R-4 (plazo del prototipo) | + | 0 |

**Decisión: B. API Gateway.** Es el único punto de entrada: centraliza la autenticación y el enrutamiento, y los servicios quedan en una red privada, sin exposición directa. Si se reorganizan los servicios por dentro, los clientes no se enteran.

### Decisión 4.4: Arquitectura de referencia de los clientes

Se adopta una **aplicación web de página única (SPA)**, que corre en el navegador y consume la API, y **apps móviles nativas** (iOS y Android), según el supuesto S-4. Las apps nativas permiten usar el GPS (US-1) y optimizar la primera carga (RE-4). Ambos clientes consumen la misma API a través del gateway.

### Decisión 4.5: Tácticas de seguridad desde el inicio
| Táctica (Bass, cap. 11) | Aplicación en Trotamundos | Drivers |
|-------------------------|---------------------------|---------|
| Autenticar actores | Los usuarios se autentican con un proveedor de identidad (OpenID Connect), que emite tokens. | SE-1 |
| Autorizar actores | El gateway valida el token en cada petición, y cada servicio verifica los permisos sobre el recurso (por ejemplo, quién puede ver un itinerario). | SE-1 |
| Limitar el acceso | Solo el gateway es accesible desde internet; los servicios y las bases de datos quedan en una red privada. | SE-1, SE-2 |
| Cifrar datos | Todo el tráfico usa TLS (HTTPS). El cifrado de datos almacenados se detalla en la iteración 4. | SE-2 |