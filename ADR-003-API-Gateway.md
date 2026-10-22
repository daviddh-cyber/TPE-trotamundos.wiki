# ADR-003: API Gateway como único punto de entrada

- **Estado:** aceptada
- **Fecha:** 2026-10-21
- **Iteración:** [[Iteración 1]], paso 4 (decisión 4.3)

## Contexto y problema
Los clientes (app web, apps móviles) y los proveedores de viaje (webhooks) necesitan comunicarse con los microservicios ([[ADR-001 Microservicios de grano grueso]]). Hay que decidir si acceden directamente a cada servicio o a través de un intermediario.

## Drivers de la decisión
- SE-1: bloquear el 100 % de los accesos no autorizados.
- SE-2: proteger los datos sensibles.
- EV-1, IA-7: poder reorganizar o sumar servicios sin afectar a los clientes.

## Opciones consideradas
1. Acceso directo de los clientes a cada servicio
2. API Gateway

## Decisión
**Opción elegida: API Gateway.** Es el único componente accesible desde internet. Valida el token de cada petición contra el proveedor de identidad y enruta hacia el servicio correspondiente. Los servicios y sus bases de datos quedan en una red privada. Aplica las tácticas de seguridad *autenticar actores* y *limitar el acceso* (Bass, cap. 11).

### Consecuencias
- **Positiva:** la autenticación se resuelve en un solo lugar.
- **Positiva:** los servicios no quedan expuestos a internet.
- **Positiva:** los clientes no conocen la estructura interna; los servicios pueden cambiar sin afectarlos.
- **Negativa:** el gateway es un punto único de falla. Debe replicarse (se trata en la Iteración 3).
- **Negativa:** agrega un salto de red a cada petición (impacto menor frente al límite de 800 ms).

## Pros y contras de las opciones

### Acceso directo
- **Bueno:** sin intermediarios ni latencia extra.
- **Malo:** cada servicio queda expuesto y debe implementar su propia autenticación.
- **Malo:** los clientes quedan acoplados a la estructura interna.

### API Gateway
- **Bueno:** un punto de control para la seguridad y el enrutamiento.
- **Malo:** debe diseñarse con alta disponibilidad.