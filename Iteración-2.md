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