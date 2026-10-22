# ADR-001: Microservicios de grano grueso con una base de datos por servicio

- **Estado:** aceptada
- **Fecha:** 2026-10-21
- **Iteración:** [[Iteración 1]], paso 4 (decisión 4.1)

## Contexto y problema
Trotamundos es un sistema nuevo que debe procesar continuamente ~7,5 M de buzones de correo, atender a millones de viajeros con picos de hasta 10 veces la carga normal y operar en varias regiones. Hay que definir el estilo general del backend.

## Drivers de la decisión
- RE-2: reservas por correo visibles en ≤ 5 minutos.
- ES-1: soportar picos de 10x escalando las funciones críticas.
- DI-2: seguir operando ante la caída de una región.
- IA-7: sumar el chatbot en la 2da entrega sin rediseñar.
- R-4: terminar el prototipo dentro del plazo de la cursada.

## Opciones consideradas
1. Monolito en capas
2. Monolito modular
3. Microservicios de grano grueso

## Decisión
**Opción elegida: microservicios de grano grueso** (7 servicios: Cuentas, Correo, Proveedores, Viajes, Compartir, Comunicaciones y Analítica), cada uno con su propia base de datos y desplegado en su propio contenedor Docker. Es la única opción que permite escalar y fallar por partes, como exigen RE-2, ES-1 y DI-2.

### Consecuencias
- **Positiva:** el procesamiento de correo y las consultas del panel escalan de forma independiente.
- **Positiva:** la falla de un servicio no detiene a los demás.
- **Positiva:** el chatbot se suma como un servicio nuevo (IA-7).
- **Negativa:** es un sistema distribuido, con más infraestructura que operar y monitorear (IA-2).
- **Negativa:** sin base de datos compartida, las consultas que cruzan servicios requieren eventos o llamadas entre servicios.
- **Mitigación de R-4:** se eligen pocos servicios de grano grueso, y el prototipo implementa solo los necesarios para demostrar los drivers principales.

## Pros y contras de las opciones

### Monolito en capas
- **Bueno:** la opción más simple de construir y desplegar.
- **Malo:** el escaneo de correo compite por recursos con la atención de los viajeros.
- **Malo:** ante un pico hay que replicar la aplicación entera.

### Monolito modular
- **Bueno:** módulos con límites claros; facilita sumar el chatbot.
- **Malo:** una sola unidad de despliegue: no permite escalar las partes por separado.

### Microservicios de grano grueso
- **Bueno:** escalado, despliegue y fallas independientes por servicio.
- **Malo:** mayor complejidad operativa y de infraestructura.