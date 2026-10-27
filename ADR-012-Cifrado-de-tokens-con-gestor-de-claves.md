# ADR-012: Cifrado de los tokens de correo en la aplicación con un gestor de claves

- **Estado:** aceptada
- **Fecha:** 2026-10-27
- **Iteración:** [[Iteración 4]], paso 4 (decisión 4.2)

## Contexto y problema
El servicio Correo guarda los tokens OAuth que permiten leer los buzones de millones de usuarios. Es el dato más sensible del sistema: si se filtra, un atacante podría leer correos ajenos. SE-2 exige que una copia robada de la base no permita leer ningún token, y que todos se puedan revocar en ≤ 1 hora.

## Drivers de la decisión
- SE-2: 0 tokens legibles en una copia de la base; revocación total en ≤ 1 hora.
- OB-5: proteger la confianza del usuario.
- RE-3: no degradar el rendimiento de forma perceptible.

## Opciones consideradas
1. Solo cifrado del disco de la base
2. Cifrado del disco + cifrado de los campos sensibles en la aplicación, con claves en un gestor de claves

## Decisión
**Opción elegida: cifrado en la aplicación con AWS KMS**, mediante cifrado por sobres (*envelope encryption*): la clave maestra nunca sale de KMS, y las claves de datos que cifran los tokens se guardan cifradas con ella. Además, todos los discos y las copias de seguridad están cifrados, y todo el tráfico usa TLS.

**Revocación masiva:** ante una filtración, se deshabilita la clave maestra en KMS. Todas las claves de datos, y por lo tanto todos los tokens, quedan ilegibles al instante. Después se revocan los tokens ante Gmail y Outlook y se pide a los usuarios que vuelvan a vincular sus cuentas.

Aplica las tácticas *cifrar datos*, *separar entidades* y *revocar el acceso* (Bass, cap. 11).

### Consecuencias
- **Positiva:** una copia de la base solo contiene tokens cifrados (SE-2).
- **Positiva:** revocación de todos los tokens en minutos, sin recorrer millones de registros.
- **Positiva:** las claves y los datos están en lugares distintos: comprometer la base no alcanza.
- **Negativa:** cada lectura de un token requiere descifrar su clave de datos (se mitiga guardando las claves de datos descifradas en memoria durante unos minutos).
- **Negativa:** si se pierde el acceso a KMS, Correo no puede leer los buzones (KMS es un servicio regional replicado por AWS).

## Pros y contras de las opciones

### Solo disco cifrado
- **Bueno:** sin cambios en la aplicación ni costo de rendimiento.
- **Malo:** no protege ante un atacante que lee los datos a través de la base, porque la base los descifra al leer.

### Cifrado en la aplicación
- **Bueno:** los datos siguen cifrados aunque se acceda a la base.
- **Malo:** más complejidad en el servicio Correo.