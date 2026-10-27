# ADR-011: Acceso de invitados a itinerarios con verificación del correo designado

- **Estado:** aceptada
- **Fecha:** 2026-10-27
- **Iteración:** [[Iteración 4]], paso 4 (decisión 4.1)

## Contexto y problema
El viajero puede compartir un itinerario con personas específicas (RF-16), y solo esas personas deben poder verlo (SE-1). Los invitados no necesariamente son usuarios de Trotamundos. Hay que decidir cómo se identifican.

## Drivers de la decisión
- SE-1: bloquear y auditar el 100 % de los accesos de personas no designadas.
- RF-17: poder revocar el acceso en cualquier momento.
- Usabilidad: no obligar al invitado a crear una cuenta solo para ver un itinerario.

## Opciones consideradas
1. Link público con un código secreto
2. Invitación + cuenta completa de Trotamundos
3. Invitación + verificación del correo designado con un código de un solo uso

## Decisión
**Opción elegida: invitación + verificación del correo designado.** El viajero invita a una persona por su correo. Al abrir el itinerario, el sistema envía un código de un solo uso a ese correo, y quien lo ingresa obtiene una sesión de 1 hora. Cada consulta vuelve a verificar que la invitación siga vigente. Ver el diagrama de secuencia de la [[Iteración 4]], sección 6.1.

Aplica las tácticas de seguridad *autenticar actores*, *autorizar actores*, *revocar el acceso*, *limitar la exposición* y *auditar* (Bass, cap. 11).

### Consecuencias
- **Positiva:** un link reenviado no sirve sin acceso al correo invitado (SE-1).
- **Positiva:** el invitado no necesita crear una cuenta.
- **Positiva:** revocar una invitación corta el acceso en la siguiente consulta (RF-17).
- **Negativa:** el invitado debe esperar el correo con el código cada vez que su sesión vence.
- **Negativa:** la seguridad depende de la seguridad del correo del invitado.

## Pros y contras de las opciones

### Link público
- **Bueno:** lo más simple para el invitado.
- **Malo:** cualquiera con el link entra; incumple SE-1.

### Cuenta completa
- **Bueno:** máxima seguridad, con todas las protecciones del inicio de sesión.
- **Malo:** obliga al invitado a registrarse solo para ver un itinerario.

### Verificación del correo
- **Bueno:** seguridad equivalente a la del correo, sin necesidad de cuenta.
- **Malo:** un paso extra (el código) en cada sesión.