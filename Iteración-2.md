# Iteración 2: Estructuras que soportan la funcionalidad primaria

## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** diseñar las estructuras internas que soportan la funcionalidad primaria (requerimientos Must), partiendo de la estructura definida en la [[Iteración 1]].

Esta iteración define el modelo de dominio, la organización interna de los servicios, sus interfaces y el lenguaje del backend. Con eso queda todo listo para empezar el prototipo.

### Drivers que se atacan
| Driver | Por qué en esta iteración |
|--------|---------------------------|
| RF-02, RF-03, RF-04 | Procesamiento de correo: vinculación, escaneo y extracción de reservas. |
| RF-08, RF-09 | Integración con proveedores: detalles, actualizaciones y cancelaciones. |
| RF-12, RF-13 | Gestión de reservas y agrupación en viajes. |
| RF-01 | Registro e inicio de sesión (resuelto con el proveedor de identidad). |
| IA-8 | Elegir el lenguaje y framework del backend, necesarios para diseñar el interior de los servicios. |
| R-3 | Las interfaces se especifican como contratos antes de implementarlas. |
| EV-1 | El modelo de dominio debe permitir agregar nuevos tipos de reserva (trenes, autobuses). |

### Drivers que se tienen presentes
| Driver | Qué exige del diseño |
|--------|----------------------|
| IN-1 | Agregar un proveedor nuevo debe requerir solo un adaptador nuevo. |
| RE-1 | El recorrido de una actualización debe ser corto, sin pasos innecesarios. |
| R-4 | El diseño interno debe ser simple para poder prototiparlo en el plazo. |


## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| Servicio **Viajes** | Descomposición | Es la fuente de verdad de reservas y viajes: concentra RF-12 y RF-13 y recibe todos los eventos de reservas. |
| Servicio **Proveedores** | Descomposición | Resuelve RF-08 y RF-09. Su estructura interna determina cuánto cuesta sumar un proveedor nuevo (IN-1). |
| Servicio **Correo** | Descomposición | Resuelve RF-02, RF-03 y RF-04: vinculación OAuth, escaneo y extracción de reservas. |

**No se refinan en esta iteración:**
- **Cuentas:** RF-01 se resuelve delegando la autenticación al proveedor de identidad (Iteración 1); el servicio solo guarda el perfil y las preferencias.
- **Compartir, Comunicaciones y Analítica:** no tienen requerimientos Must. Su estructura queda definida a nivel general por la Iteración 1.


## Paso 4: Elegir los conceptos de diseño

Escala: **++** favorece mucho · **+** favorece · **0** neutro · **−** perjudica · **−−** perjudica mucho.

### Decisión 4.1: Modelo de dominio

| Driver | A. Modelo único compartido entre servicios | B. Un modelo de dominio por servicio |
|--------|:---:|:---:|
| Independencia de los servicios ([[ADR 001 Microservicios de grano grueso]]) | −− | ++ |
| EV-1 (nuevos tipos de reserva) | − | + |
| R-4 (plazo del prototipo) | + | 0 |

- **A. Modelo único compartido:** todos los servicios usan las mismas clases (por ejemplo, una librería común). Es rápido al principio, pero un cambio en el modelo obliga a modificar y desplegar todos los servicios a la vez.
- **B. Un modelo por servicio:** cada servicio define solo los conceptos que necesita, con su propio vocabulario (en *Domain-Driven Design* se llama *bounded context*). Por ejemplo, para Correo una reserva es "algo extraído de un correo", y para Viajes es "una parte de un viaje".

**Decisión: B. Un modelo de dominio por servicio.** Los servicios comparten solo el formato de los eventos, que es un contrato documentado (R-3), y nunca sus clases internas.

### Decisión 4.2: Organización interna de los servicios

| Driver | A. Arquitectura en capas (Service Application) | B. Puertos y adaptadores (hexagonal) |
|--------|:---:|:---:|
| IN-1 (nuevo proveedor en ≤ 5 días) | + (con patrón Adaptador) | ++ |
| IA-5 (conocimientos del equipo) | ++ | 0 |
| R-4 (plazo del prototipo) | ++ | − |

- **A. Capas:** cada servicio se divide en **API** (controladores REST y consumidores de eventos) → **servicios** (lógica de negocio) → **dominio** (entidades) → **acceso a datos** (repositorios). Es la arquitectura de referencia *Service Application*, que no tiene interfaz de usuario y expone una API.
- **B. Hexagonal:** el dominio queda en el centro y todo lo externo se conecta mediante "puertos". Favorece mucho la integración, pero es más difícil de aprender y aplicar.

**Decisión: A. Capas en todos los servicios**, sumando el **patrón Adaptador** donde hay sistemas externos variables:
- En **Proveedores**, una interfaz común `AdaptadorProveedor`, con una implementación por proveedor (aerolínea, hotel, rentadora). Agregar un proveedor = agregar una clase nueva (IN-1).
- En **Correo**, una interfaz común `ConectorCorreo`, con una implementación por proveedor de correo (Gmail, Outlook).

Esto aplica la táctica de integrabilidad *adaptar la interfaz* (Bass, cap. 7) y obtiene el beneficio principal de B con la simplicidad de A.

### Decisión 4.3: Modelo de reservas extensible

| Driver | A. Una clase por tipo de reserva (herencia) | B. Núcleo común + detalles por tipo |
|--------|:---:|:---:|
| EV-1 (agregar trenes en ≤ 20 días-persona) | − | ++ |
| Validación de los datos | ++ | + |
| R-4 (plazo del prototipo) | 0 | + |

- **A. Herencia:** `Reserva` abstracta con subclases `ReservaVuelo`, `ReservaHotel`, `ReservaAuto`. Cada tipo nuevo exige una clase nueva, una tabla o columnas nuevas y cambios en la API.
- **B. Núcleo común + detalles:** todas las reservas comparten los datos que el panel necesita para ordenar y agrupar (tipo, proveedor, código, fechas, origen y destino). Lo específico de cada tipo (asiento, número de vuelo, tipo de habitación) se guarda en un campo de **detalles** estructurado, validado según el tipo.

**Decisión: B. Núcleo común + detalles por tipo.** Agregar trenes = un nuevo valor de tipo, su esquema de detalles y un adaptador, sin cambiar la agrupación en viajes ni la API (EV-1).

### Decisión 4.4: Lenguaje y framework del backend (IA-8)

| Driver | A. Java + Spring Boot | B. Go |
|--------|:---:|:---:|
| IA-5 (conocimientos del equipo) | ++ | + |
| R-3 (generar código desde OpenAPI) | ++ | + |
| Integración con Kafka ([[ADR 004 Apache Kafka como broker de eventos]]) | ++ | + |
| R-4 (plazo del prototipo) | + | + |
| Consumo de recursos (varios servicios en una notebook) | − | ++ |

- **A. Java + Spring Boot:** es el lenguaje que mejor conoce el equipo. Tiene soporte maduro para REST, Kafka (Spring Kafka), bases de datos (Spring Data) y generación de código desde OpenAPI. Es el stack del caso de estudio de la cátedra.
- **B. Go:** más liviano y rápido para arrancar, pero el equipo lo conoce menos.

**Decisión: A. Java + Spring Boot.** El conocimiento del equipo y el soporte del ecosistema pesan más que el consumo de recursos, que se mitiga levantando en el prototipo solo los servicios necesarios.