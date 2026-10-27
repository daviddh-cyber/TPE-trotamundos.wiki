# ADR-013: Amazon Cognito como proveedor de identidad y Spring Cloud Gateway como API Gateway

- **Estado:** aceptada
- **Fecha:** 2026-10-27
- **Iteración:** [[Iteración 4]], paso 4 (decisión 4.3)

## Contexto y problema
En la [[Iteración 1]] se decidió usar un API Gateway como único punto de entrada ([[ADR 003 API Gateway]]) y delegar la autenticación a un proveedor de identidad, pero sus tecnologías quedaron pendientes (IA-9). Hay que elegirlas para completar RF-01 (registro e inicio de sesión).

## Drivers de la decisión
- RF-01 y SE-1: autenticación segura de los usuarios.
- IA-5: aprovechar los conocimientos del equipo.
- Coherencia con la vista de despliegue (gateway replicado dentro del clúster de cada región).
- Esfuerzo de construcción y operación.

## Opciones consideradas
**Proveedor de identidad:** autenticación propia, Keycloak administrado por el equipo, Amazon Cognito.
**API Gateway:** Amazon API Gateway, Spring Cloud Gateway dentro del clúster.

## Decisión
**Opción elegida: Amazon Cognito + Spring Cloud Gateway.**
- **Cognito** registra a los usuarios, gestiona el inicio de sesión (incluido el ingreso con Google o Apple y el segundo factor), bloquea tras varios intentos fallidos y emite tokens OpenID Connect.
- **Spring Cloud Gateway** corre con varias instancias en el clúster de cada región. En cada petición valida el token de Cognito, agrega el identificador del usuario (`X-Usuario-Id`, el mismo header que usa el prototipo) y aplica un límite de peticiones por usuario.

### Consecuencias
- **Positiva:** el equipo no desarrolla ni mantiene autenticación propia, una fuente clásica de vulnerabilidades.
- **Positiva:** el gateway usa el mismo stack que los servicios ([[ADR 005 Java y Spring Boot]]).
- **Positiva:** en el prototipo, el header `X-Usuario-Id` ya simula lo que agregará el gateway: los servicios no cambian al incorporarlo.
- **Negativa:** dependencia de un servicio propio de AWS para la identidad; migrar de proveedor de nube requeriría reemplazar Cognito.
- **Negativa:** el gateway lo opera el equipo (actualizaciones, escalado), a diferencia de un gateway gestionado.

## Pros y contras de las opciones

### Autenticación propia
- **Bueno:** control total.
- **Malo:** alto riesgo de errores de seguridad y mucho esfuerzo.

### Keycloak
- **Bueno:** completo y de código abierto, sin dependencia del proveedor de nube.
- **Malo:** el equipo debe operarlo y mantenerlo con alta disponibilidad.

### Cognito
- **Bueno:** gestionado, con alta disponibilidad incluida.
- **Malo:** atado a AWS.

### Amazon API Gateway
- **Bueno:** gestionado por AWS.
- **Malo:** no aprovecha el conocimiento del equipo y queda fuera del clúster que muestra la vista de despliegue.

### Spring Cloud Gateway
- **Bueno:** mismo stack que los servicios; corre replicado en cada región.
- **Malo:** el equipo lo opera.