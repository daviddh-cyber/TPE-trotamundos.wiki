# ADR-014: Servicio Asistente que accede a los datos mediante herramientas con el token del usuario

- **Estado:** aceptada
- **Fecha:** 2026-11-17
- **Iteración:** [[Iteración 5]], paso 4 (decisiones 4.1 y 4.2)

## Contexto y problema
La segunda entrega incorpora un asistente virtual ([[Análisis del chatbot]]) que debe consultar los viajes del usuario, pedir reprogramaciones y derivar casos a la agencia. Hay que decidir dónde vive y cómo accede a los datos y operaciones de los demás servicios, cumpliendo la promesa de la primera ronda: sumarlo sin rediseñar (IA-7).

## Drivers de la decisión
- IA-7: incorporar el asistente sin rediseñar lo existente.
- SE-4: el asistente no debe poder acceder a datos de otros usuarios, aunque sea manipulado (*prompt injection*).
- ES-3, DI-4: escalar ante picos de consultas y aislar las fallas del proveedor del LLM.
- [[ADR 001 Microservicios de grano grueso]]: una base por servicio.

## Opciones consideradas
**Ubicación:** dentro de un servicio existente, o un microservicio nuevo.
**Acceso a los datos:** leer las bases de otros servicios; mantener una copia propia alimentada por eventos; o "herramientas" que llaman a las APIs existentes con el token del usuario.

## Decisión
**Opción elegida: nuevo microservicio Asistente, que accede a todo mediante herramientas.** Cada herramienta (`consultarViajes`, `solicitarReprogramacion`, `derivarCaso`, etc.) llama a la API pública de un servicio existente **con el token del usuario que está conversando**. Los servicios aplican las mismas reglas de autorización que con cualquier otro cliente.

### Consecuencias
- **Positiva:** aunque un mensaje malicioso convenza al modelo de pedir datos de otra persona, el servicio lo rechaza porque el token no lo autoriza (SE-4). La seguridad no depende del modelo.
- **Positiva:** el asistente no tiene base de datos con información de viajes, así que no hay una copia de los datos de todos los usuarios que pueda filtrarse.
- **Positiva:** se suma sin modificar los servicios existentes, salvo dos operaciones nuevas en Proveedores (IA-7).
- **Positiva:** escala y falla de forma independiente (ES-3, DI-4).
- **Negativa:** cada consulta del asistente genera llamadas a otros servicios, lo que agrega latencia (se tiene en cuenta en RE-6).

## Pros y contras de las opciones

### Dentro de un servicio existente
- **Bueno:** un servicio menos que operar.
- **Malo:** sus picos y las fallas del LLM afectarían a ese servicio.

### Leer las bases de otros servicios
- **Bueno:** acceso rápido y directo.
- **Malo:** rompe la regla de una base por servicio y da acceso a los datos de todos los usuarios.

### Copia propia de los datos
- **Bueno:** respuestas rápidas.
- **Malo:** el asistente guardaría datos de todos los usuarios; un error de filtrado los expondría.

### Herramientas con el token del usuario
- **Bueno:** reutiliza la autorización existente; datos siempre actualizados.
- **Malo:** más llamadas entre servicios por consulta.