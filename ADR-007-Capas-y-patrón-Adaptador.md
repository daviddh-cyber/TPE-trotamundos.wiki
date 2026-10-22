# ADR-007: Arquitectura en capas con patrón Adaptador para sistemas externos

- **Estado:** aceptada
- **Fecha:** 2026-10-22
- **Iteración:** [[Iteración 2]], paso 4 (decisión 4.2)

## Contexto y problema
Cada microservicio ([[ADR 001 Microservicios de grano grueso]]) necesita una organización interna. Algunos servicios, como Proveedores y Correo, además se comunican con muchos sistemas externos, cada uno con su propio formato (distintas aerolíneas, hoteles, rentadoras, Gmail, Outlook), y en el futuro se sumarán más.

## Drivers de la decisión
- IN-1: integrar un proveedor nuevo en ≤ 5 días-persona, sin modificar otros componentes.
- IN-2: absorber un cambio en la API de un proveedor modificando solo su adaptador.
- IA-5: usar una organización conocida por el equipo.
- R-4: diseño simple de implementar en el prototipo.

## Opciones consideradas
1. Arquitectura en capas (Service Application)
2. Puertos y adaptadores (hexagonal)
3. Arquitectura en capas + patrón Adaptador para sistemas externos

## Decisión
**Opción elegida: capas + patrón Adaptador.** Todos los servicios se organizan en capas: API (controladores REST y consumidores de eventos) → servicios (lógica de negocio) → dominio (entidades) → acceso a datos (repositorios). En los servicios que hablan con sistemas externos variables se agrega una capa de integración con una interfaz común y una implementación por sistema:
- **Proveedores:** interfaz `AdaptadorProveedor`, con una implementación por proveedor de viaje.
- **Correo:** interfaz `ConectorCorreo`, con `ConectorGmail` y `ConectorOutlook`.

Aplica la táctica de integrabilidad *adaptar la interfaz* (Bass, cap. 7).

### Consecuencias
- **Positiva:** sumar un proveedor = agregar una clase que implementa la interfaz común (IN-1).
- **Positiva:** si un proveedor cambia su API, solo cambia su adaptador (IN-2).
- **Positiva:** estructura estándar de Spring, conocida por el equipo y fácil de seguir en el código.
- **Negativa:** fuera de los adaptadores, las capas acoplan la lógica de negocio a la tecnología (por ejemplo, a Spring Data) más que una arquitectura hexagonal.

## Pros y contras de las opciones

### Capas
- **Bueno:** simple y conocida.
- **Malo:** sin una separación explícita, el código de cada proveedor termina mezclado con la lógica de negocio.

### Hexagonal
- **Bueno:** máximo aislamiento del dominio respecto de todo lo externo.
- **Malo:** más difícil de aprender y aplicar en el plazo disponible.

### Capas + Adaptador
- **Bueno:** obtiene el aislamiento donde realmente hace falta (sistemas externos) sin la complejidad de la hexagonal completa.
- **Malo:** el resto del servicio queda menos aislado de la tecnología que con la hexagonal.