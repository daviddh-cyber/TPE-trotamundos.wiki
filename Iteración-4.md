# Iteración 4: Seguridad y privacidad

## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** completar el diseño de seguridad y privacidad del sistema. Trotamundos procesa los correos y los datos personales de millones de usuarios: una filtración afectaría directamente la confianza en el producto (OB-5).

### Drivers que se atacan
| Driver | Qué exige |
|--------|-----------|
| **SE-1** | Bloquear y auditar el 100 % de los accesos de personas no designadas a un itinerario compartido. |
| **SE-2** | Que un atacante con una copia de la base no pueda leer ningún token de correo ni dato personal; poder revocar todos los tokens en ≤ 1 hora. |
| RF-01 | Registro e inicio de sesión de los usuarios. |
| IA-9 | Elegir la tecnología del API Gateway y del proveedor de identidad. |

### Riesgos que se resuelven
| Riesgo | Descripción |
|--------|-------------|
| RI-6 | Si se filtra la clave de un proveedor, alguien podría enviar actualizaciones falsas por webhook. |

### Drivers que se tienen presentes
| Driver | Qué exige |
|--------|-----------|
| SE-3 | Al desvincular un correo, dejar de acceder al buzón en ≤ 1 minuto. |
| RE-3 | Los controles de seguridad no deben superar el límite de 800 ms del panel. |


## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| **API Gateway** y **proveedor de identidad** | Mejora | Se eligen sus tecnologías (IA-9) y se completa el flujo de autenticación (RF-01). |
| Servicio **Compartir** | Descomposición | Concentra el control de acceso a los itinerarios compartidos (SE-1). No se refinó en la [[Iteración 2]] porque no tenía requerimientos Must. |
| Servicio **Correo** | Mejora | Guarda los tokens de acceso a los buzones, el dato más sensible del sistema (SE-2, SE-3). |
| **Bases de datos** de todos los servicios | Mejora | Deben resultar ilegibles para quien obtenga una copia (SE-2). |
| Servicio **Proveedores** (webhooks) | Mejora | La autenticación con una clave fija por proveedor es vulnerable si la clave se filtra (RI-6). |


## Paso 4: Elegir los conceptos de diseño (tácticas)

Las tácticas siguen el catálogo de seguridad de *Software Architecture in Practice* (Bass et al., 4ta ed., cap. 11), organizado en cuatro categorías: **resistir, detectar, reaccionar y recuperarse** de ataques.

Escala: **++** favorece mucho · **+** favorece · **0** neutro · **−** perjudica · **−−** perjudica mucho.

### Decisión 4.1: Acceso a los itinerarios compartidos (SE-1)

| Driver | A. Link público con código secreto | B. Invitación + cuenta completa de Trotamundos | C. Invitación + verificación del correo designado |
|--------|:---:|:---:|:---:|
| SE-1 (bloquear al 100 % a personas no designadas) | −− | ++ | ++ |
| Usabilidad para el invitado | ++ | −− | + |
| RF-17 (revocar el acceso) | − | ++ | ++ |

- **A. Link público:** cualquiera que tenga el link entra. Si el invitado lo reenvía, un tercero ve el itinerario: incumple SE-1.
- **B. Cuenta completa:** el invitado debe registrarse en Trotamundos. Es seguro, pero obliga a crear una cuenta solo para ver un itinerario.
- **C. Verificación del correo:** el viajero invita a una persona por su correo. Al abrir el link, el sistema envía un **código de un solo uso a ese correo**. Solo quien controla ese correo puede entrar, sin necesidad de crear una cuenta.

**Decisión: C. Invitación + verificación del correo designado.** Tácticas aplicadas:
- **Autenticar actores** (resistir): el código de un solo uso demuestra que quien entra controla el correo invitado. Un link reenviado no sirve sin acceso a ese correo.
- **Autorizar actores** (resistir): Compartir verifica, en cada petición, que el correo verificado esté en la lista de invitados de ese itinerario.
- **Revocar el acceso** (reaccionar): la sesión del invitado dura 1 hora y se vuelve a validar contra la lista. Al revocar una invitación (RF-17), el acceso se corta en ≤ 1 hora, y de inmediato para sesiones nuevas.
- **Auditar** (recuperarse): cada intento de acceso denegado queda registrado (medida de SE-1).

### Decisión 4.2: Protección de los tokens de correo y datos personales (SE-2)

| Driver | A. Solo cifrado del disco de la base | B. Cifrado del disco + cifrado de los campos sensibles en la aplicación |
|--------|:---:|:---:|
| SE-2 (copia de la base ilegible) | − | ++ |
| SE-2 (revocar todos los tokens en ≤ 1 hora) | − | ++ |
| RE-3 (rendimiento) | ++ | + |

- **A. Solo disco cifrado:** protege si roban el disco físico, pero no si el atacante obtiene una copia de los datos a través de la base: la base descifra al leer.
- **B. Cifrado en la aplicación:** el servicio Correo cifra cada token antes de guardarlo, con claves custodiadas en un **gestor de claves** (AWS KMS), separado de la base. Una copia de la base solo contiene datos cifrados.

**Decisión: B.** Tácticas aplicadas:
- **Cifrar datos** (resistir): los tokens OAuth y los datos personales se cifran en la aplicación; además, todos los discos y las copias de seguridad están cifrados, y todo el tráfico usa TLS.
- **Separar entidades** (resistir): las claves están en el gestor de claves, y los tokens solo en la base de Correo, separada del resto ([[ADR 001 Microservicios de grano grueso]]). Comprometer otro servicio no da acceso a los tokens.
- **Limitar la exposición** (resistir): no se guardan los correos que no son de viaje (S-2), y Analítica solo recibe datos anonimizados (S-6).
- **Revocar el acceso** (reaccionar): ante una filtración, se deshabilita la clave en el gestor y **todos los tokens quedan ilegibles al instante**. Después se revocan ante Gmail y Outlook y se pide a los usuarios que vuelvan a vincular sus cuentas. Cumple el límite de ≤ 1 hora de SE-2.


### Decisión 4.3: Autenticación de usuarios y tecnologías del gateway y del proveedor de identidad (RF-01, IA-9)

**Proveedor de identidad:**

| Driver | A. Autenticación desarrollada por el equipo | B. Keycloak administrado por el equipo | C. Amazon Cognito (gestionado) |
|--------|:---:|:---:|:---:|
| RF-01, SE-1 (autenticación segura) | −− | ++ | ++ |
| R-4 (esfuerzo) | −− | − | ++ |
| Operación (actualizaciones, disponibilidad) | −− | − | ++ |

**Decisión: C. Amazon Cognito.** Desarrollar autenticación propia es una fuente clásica de vulnerabilidades. Cognito implementa OpenID Connect, inicio de sesión con Google o Apple, segundo factor de autenticación y bloqueo ante intentos fallidos. Además, es coherente con la elección de AWS ([[Iteración 3]], decisión 4.6).

**API Gateway:**

| Driver | A. Amazon API Gateway | B. Spring Cloud Gateway dentro del clúster |
|--------|:---:|:---:|
| IA-5 (conocimientos del equipo) | 0 | ++ |
| Coherencia con la vista de despliegue (gateway replicado en cada región) | + | ++ |
| Esfuerzo de operación | ++ | + |

**Decisión: B. Spring Cloud Gateway**, desplegado con varias instancias dentro del clúster de cada región, como muestra la vista de despliegue de la Iteración 3. Usa el mismo stack que los servicios ([[ADR 005 Java y Spring Boot]]). Por cada petición:
1. Valida el token emitido por Cognito (firma y vencimiento).
2. Agrega el identificador del usuario a la petición (el header `X-Usuario-Id` que usa el prototipo).
3. Aplica un **límite de peticiones por usuario** (táctica *detectar denegación de servicio*): un cliente que abusa no degrada el servicio para el resto (ES-1).

### Decisión 4.4: Autenticidad de los webhooks de los proveedores (RI-6)

| Driver | A. Clave fija en un header (prototipo) | B. Firma HMAC de cada mensaje | C. TLS mutuo (certificados de cliente) |
|--------|:---:|:---:|:---:|
| RI-6 (clave filtrada) | −− | ++ | ++ |
| Evitar mensajes repetidos maliciosamente | −− | ++ | − |
| Facilidad de integración para los proveedores (IN-1) | ++ | + | −− |

- **A. Clave fija:** si la clave se filtra (por ejemplo, en un log), cualquiera puede enviar notificaciones falsas indefinidamente.
- **B. Firma HMAC:** el proveedor firma cada mensaje con un secreto compartido que **nunca viaja** en la petición, e incluye la fecha y hora en la firma. Trotamundos verifica la firma y rechaza mensajes con más de 5 minutos de antigüedad. Es el mecanismo estándar de los webhooks de la industria.
- **C. TLS mutuo:** muy seguro, pero cada proveedor debe gestionar certificados, lo que encarece cada integración nueva (IN-1).

**Decisión: B. Firma HMAC.** Aplica la táctica *verificar la integridad de los mensajes* (detectar). Una firma interceptada no sirve para otro mensaje ni pasados 5 minutos.

> **Deuda técnica registrada (IA-6):** el prototipo usa la opción A (clave fija en `X-Clave-Proveedor`) por simplicidad (R-4). La migración a firma HMAC queda pendiente y solo afecta a `WebhookController` y `MonitoreoService` del servicio Proveedores.

### Decisión 4.5: Resumen de tácticas por categoría
Bass recomienda cubrir las cuatro categorías: detectar sin poder reaccionar o recuperarse es un diseño incompleto.

| Categoría | Táctica | Aplicación en Trotamundos |
|-----------|---------|---------------------------|
| **Resistir** | Identificar y autenticar actores | Cognito (usuarios), código de un solo uso (invitados), firma HMAC (proveedores). |
| | Autorizar actores | Gateway (token válido) + cada servicio (permisos sobre el recurso). |
| | Limitar el acceso | Solo el gateway es accesible desde internet; servicios y bases en red privada ([[ADR 003 API Gateway]]). |
| | Limitar la exposición | No se guardan correos que no son de viaje; Analítica recibe datos anonimizados. |
| | Cifrar datos | TLS en tránsito; discos y copias cifrados; tokens cifrados en la aplicación. |
| | Separar entidades | Una base por servicio; claves en un gestor separado. |
| | Validar las entradas | Las specs OpenAPI validan cada petición antes de llegar a la lógica (prototipo: `@Valid` en las interfaces generadas). |
| **Detectar** | Detectar denegación de servicio | Límite de peticiones por usuario en el gateway. |
| | Verificar la integridad de los mensajes | Firma HMAC de los webhooks. |
| | Detectar intrusiones | Alertas ante patrones anómalos, como muchos accesos denegados a itinerarios desde un mismo origen (sobre la observabilidad de la Iteración 3). |
| **Reaccionar** | Revocar el acceso | Deshabilitar la clave de los tokens (SE-2); revocar invitaciones (RF-17); desvincular correos (SE-3). |
| | Restringir el inicio de sesión | Bloqueo temporal tras varios intentos fallidos (Cognito). |
| | Informar a los actores | Aviso al usuario ante un inicio de sesión desde un dispositivo nuevo; alerta al equipo ante una intrusión. |
| **Recuperarse** | Auditar | Registro de accesos denegados, vinculaciones y desvinculaciones de correo. |
| | Restaurar el servicio | Copias de seguridad cifradas y réplica en otra región ([[ADR 010 Despliegue multirregión]]). |


## Paso 5: Instanciar los elementos y asignar responsabilidades

### 5.1 Servicio Compartir (decisión 4.1)
| Capa | Elemento | Responsabilidad |
|------|----------|-----------------|
| API | `InvitacionesController` | El viajero invita a una persona por su correo y revoca invitaciones (RF-16, RF-17). |
| API | `AccesoInvitadoController` | El invitado pide el código de un solo uso, lo verifica y consulta el itinerario. |
| API | `EventosViajeConsumer` | Consume `ViajeActualizado` para mantener actualizada su copia del itinerario. |
| Servicios | `VerificacionCorreoService` | Genera los códigos (6 dígitos, válidos 10 minutos) y los envía mediante Comunicaciones. |
| Servicios | `AutorizacionService` | En cada consulta, verifica que el correo verificado siga invitado a ese itinerario (SE-1). |
| Dominio | `Invitacion`, `ItinerarioCompartido` | Invitación (itinerario, correo, estado) y copia de solo lectura del itinerario. |
| Datos | `RegistroAuditoria` | Registra los accesos denegados (medida de SE-1). |

| Método y ruta | Descripción |
|---------------|-------------|
| `POST /v1/viajes/{id}/invitaciones` | Invita a una persona a ver el itinerario (requiere el token del viajero). |
| `DELETE /v1/invitaciones/{id}` | Revoca una invitación (RF-17). |
| `POST /v1/accesos-invitado` | El invitado pide un código de un solo uso para su correo. |
| `POST /v1/accesos-invitado/verificacion` | El invitado envía el código y recibe una sesión de 1 hora. |
| `GET /v1/itinerarios-compartidos/{id}` | Consulta del itinerario, con la sesión de invitado. |

### 5.2 Cifrado de los tokens en el servicio Correo (decisión 4.2)
Se usa **cifrado por sobres** (*envelope encryption*), el mecanismo estándar con un gestor de claves:
1. Una **clave maestra** vive solo dentro de AWS KMS y nunca sale de él.
2. El servicio Correo usa **claves de datos** para cifrar los tokens; esas claves se guardan cifradas con la clave maestra.
3. Para leer un token, Correo le pide a KMS que descifre la clave de datos.

**Revocación masiva (SE-2):** deshabilitar la clave maestra en KMS impide descifrar todas las claves de datos y, por lo tanto, todos los tokens.

### 5.3 Tecnologías
| Decisión | Descartado | Justificación |
|----------|------------|---------------|
| **Amazon Cognito** | Autenticación propia, Keycloak | Ver decisión 4.3. |
| **Spring Cloud Gateway** | Amazon API Gateway | Ver decisión 4.3. |
| **AWS KMS** | Claves en archivos de configuración | Las claves nunca quedan junto a los datos que protegen. |
| **AWS Secrets Manager** | Contraseñas y secretos en `application.yml` | Guarda y rota las contraseñas de las bases y los secretos HMAC de los proveedores. En el prototipo están en el archivo de configuración (R-4). |

> Con esta iteración, el inquietud **IA-9** queda resuelta: Spring Cloud Gateway como API Gateway y Amazon Cognito como proveedor de identidad.


## Paso 6: Bosquejar vistas y registrar decisiones

### 6.1 Diagrama de secuencia: acceso de un invitado a un itinerario compartido (SE-1)
```mermaid
sequenceDiagram
    autonumber
    actor IN as Invitado
    participant GW as API Gateway
    box Servicio Compartir
        participant AI as AccesoInvitadoController
        participant VC as VerificacionCorreoService
        participant AU as AutorizacionService
    end
    participant CO as Comunicaciones

    IN->>GW: POST /v1/accesos-invitado (correo, itinerario)
    GW->>AI: reenvía
    AI->>VC: generarCodigo(correo, itinerario)
    VC->>VC: ¿el correo está invitado? Si no, se registra en auditoría
    VC->>CO: enviar código de un solo uso al correo invitado
    AI-->>IN: 202 (se envió un código a tu correo)
    IN->>GW: POST /v1/accesos-invitado/verificacion (código)
    GW->>AI: reenvía
    AI->>VC: verificar(código)
    VC-->>AI: válido
    AI-->>IN: sesión de invitado (1 hora)
    IN->>GW: GET /v1/itinerarios-compartidos/{id} (con la sesión)
    GW->>AI: reenvía
    AI->>AU: autorizar(correo verificado, itinerario)
    AU->>AU: ¿la invitación sigue vigente? Si no, 403 y auditoría
    AU-->>AI: autorizado
    AI-->>IN: 200 itinerario
```

- **Pasos 1 a 6:** la respuesta es siempre la misma (`202`), esté o no invitado el correo. Así no se revela quién está invitado a un itinerario (táctica *limitar la exposición*). Si el correo no está invitado, no se envía ningún código y el intento queda en la auditoría.
- **Pasos 7 a 11:** solo quien recibe el código en el correo invitado puede obtener la sesión. Un link reenviado no alcanza (táctica *autenticar actores*).
- **Pasos 12 a 17:** cada consulta vuelve a verificar que la invitación siga vigente. Si el viajero la revocó (RF-17), el acceso se corta en la siguiente consulta (táctica *autorizar actores*).


### 6.2 Decisiones registradas
| ADR | Decisión |
|-----|----------|
| [[ADR 011 Acceso de invitados con verificación del correo]] | Acceso a itinerarios compartidos (SE-1) |
| [[ADR 012 Cifrado de tokens con gestor de claves]] | Protección de los tokens de correo (SE-2) |
| [[ADR 013 Cognito y Spring Cloud Gateway]] | Proveedor de identidad y API Gateway (RF-01, IA-9) |

La firma HMAC de los webhooks (decisión 4.4) se registra en esta página, junto con la deuda técnica del prototipo.


## Paso 7: Analizar el diseño y revisar el objetivo

### 7.1 ¿Se cumplió el objetivo?
**Sí.** El diseño cubre las cuatro categorías de tácticas de seguridad de Bass (resistir, detectar, reaccionar y recuperarse; tabla 4.5), quedaron elegidas las tecnologías del gateway y del proveedor de identidad (IA-9), y se resolvió el riesgo RI-6.

### 7.2 Riesgos y deuda técnica
| ID | Descripción | Estado |
|----|-------------|--------|
| RI-6 | Clave fija de los webhooks. | **Resuelto en el diseño** con firma HMAC (decisión 4.4). |
| DT-1 | El prototipo autentica los webhooks con clave fija. | **Deuda técnica aceptada** (R-4). Afecta solo a `WebhookController` y `MonitoreoService`. |
| DT-2 | El prototipo guarda las contraseñas y claves en `application.yml`. | **Deuda técnica aceptada** (R-4). En producción van en AWS Secrets Manager. |
| DT-3 | El prototipo no incluye el gateway ni el proveedor de identidad; usa el header `X-Usuario-Id`. | **Deuda técnica aceptada** (R-4). Los servicios no cambian al incorporarlos ([[ADR 013 Cognito y Spring Cloud Gateway]]). |

### 7.3 Design Kanban al final de la Iteración 4
| Not yet addressed | Partially addressed | Completely addressed |
|-------------------|---------------------|----------------------|
| — | RE-2, RE-3, ES-1, DI-1, DI-2, US-3, SE-1, SE-2<br>IA-6, IA-7 | IA-1, IA-2, IA-3, IA-4, IA-5, IA-8, IA-9, IA-10<br>RF-01, RF-02, RF-03, RF-04, RF-08, RF-09, RF-12, RF-13<br>RE-1, IN-1, EV-1<br>R-1, R-2, R-3, R-4 |

**Movimientos principales:**
- **RF-01, IA-9 → Completely:** Cognito + Spring Cloud Gateway.
- **SE-1, SE-2 → siguen en Partially:** el diseño está completo, pero sus medidas (100 % de accesos bloqueados, 0 tokens legibles) se verifican con pruebas de seguridad.
- **Ya no quedan drivers en *Not yet addressed*.**

### 7.4 ¿Se realiza otra iteración?
**No en esta entrega.** Siguiendo el criterio de ADD de iterar mientras haya riesgo (*"let risk be your guide"*):
- **Todos los drivers tienen diseño completo.** Los que siguen en *Partially* no necesitan más diseño: necesitan **validación** (pruebas de carga, de fallas y de seguridad), que no se resuelve con otra iteración de diseño.
- **Los riesgos identificados** (RI-1 a RI-7) están resueltos o aceptados con justificación.
- **IA-6** (deuda técnica) no se cierra nunca: cada decisión puede agregar deuda, por eso se registra y se gestiona (sección 7.2).
- **IA-7** se resuelve en la 2da entrega, al diseñar el chatbot como una nueva iteración.

| Pendiente | Cómo se valida |
|-----------|----------------|
| RE-2, RE-3, ES-1 | Pruebas de carga con el volumen de los supuestos S-7 a S-10. |
| DI-1, DI-2, US-3 | Pruebas de fallas: apagar instancias y simular la caída de una región. |
| SE-1, SE-2 | Pruebas de seguridad (intentos de acceso no autorizado, revisión del cifrado). |

## Resumen del proceso ADD (primera entrega)
| Iteración | Objetivo | Decisiones | Drivers resueltos al final |
|-----------|----------|------------|----------------------------|
| [[Iteración 1]] | Estructura general | ADR 001 a 004 | 1 |
| [[Iteración 2]] | Funcionalidad primaria | ADR 005 a 007 | 13 |
| [[Iteración 3]] | Rendimiento, escalabilidad y disponibilidad | ADR 008 a 010 | 21 |
| [[Iteración 4]] | Seguridad y privacidad | ADR 011 a 013 | 23 |

El diseño se acompaña de un **prototipo funcional** en el repositorio, que implementa el recorrido de actualización de reservas de la Iteración 2 y verifica RE-1.