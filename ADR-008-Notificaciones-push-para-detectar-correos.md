# ADR-008: Notificaciones push de los proveedores de correo, con revisión de respaldo

- **Estado:** aceptada
- **Fecha:** 2026-10-27
- **Iteración:** [[Iteración 3]], paso 4 (decisión 4.1)

## Contexto y problema
El servicio Correo debe detectar los correos de viaje nuevos de ~7,5 M de buzones (S-10) y mostrarlos en el panel en ≤ 5 minutos (RE-2). En la [[Iteración 1]] se identificó el riesgo RI-1: revisar los buzones periódicamente podría superar los límites de uso de Gmail y Outlook.

## Drivers de la decisión
- RE-2: reservas por correo visibles en ≤ 5 minutos.
- RI-1: respetar los límites de uso de los proveedores de correo.
- No perder correos de viaje.

## Opciones consideradas
1. Consulta periódica de todos los buzones
2. Notificaciones push de los proveedores de correo
3. Notificaciones push + revisión de respaldo poco frecuente

## Decisión
**Opción elegida: notificaciones push + revisión de respaldo.** Gmail y Outlook avisan cuando llega un correo nuevo a un buzón vinculado. El servicio Correo recibe el aviso, lo encola en Kafka (`correo.buzones-con-novedades`) y varias instancias revisan en paralelo solo esos buzones. Además, cada buzón se revisa cada 6 horas para recuperar avisos perdidos.

Para cumplir RE-2 con consulta periódica harían falta **~25.000 consultas por segundo** (7,5 M de buzones cada 5 minutos), casi todas sin novedades. Con push, la carga es proporcional a los correos que realmente llegan. Aplica la táctica de rendimiento *controlar la demanda de recursos* (Bass, cap. 9).

### Consecuencias
- **Positiva:** se cumple RE-2 con una fracción de la carga de la consulta periódica.
- **Positiva:** se respetan los límites de uso de los proveedores (RI-1 resuelto).
- **Positiva:** la revisión de respaldo cubre los avisos perdidos.
- **Negativa:** las suscripciones vencen y hay que renovarlas (S-15); si una renovación falla, ese buzón depende solo de la revisión de respaldo hasta que se renueve.
- **Negativa:** Gmail requiere un tópico de Google Cloud Pub/Sub como intermediario de los avisos.

## Pros y contras de las opciones

### Consulta periódica
- **Bueno:** simple; no depende de avisos externos.
- **Malo:** ~25.000 consultas por segundo; supera los límites de los proveedores.

### Solo push
- **Bueno:** carga mínima y reacción inmediata.
- **Malo:** un aviso perdido significa un correo no procesado.

### Push + respaldo
- **Bueno:** combina la reacción inmediata del push con la seguridad de una revisión periódica.
- **Malo:** dos mecanismos que mantener.