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