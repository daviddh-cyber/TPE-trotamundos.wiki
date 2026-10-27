# Iteración 3: Rendimiento, escalabilidad y disponibilidad

## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** refinar la estructura de las iteraciones [[Iteración 1]] e [[Iteración 2]] para cumplir los drivers principales de calidad, que son los de mayor valor y mayor riesgo técnico del árbol de utilidad.

### Drivers que se atacan
| Driver | Qué exige |
|--------|-----------|
| **RE-2** | Reservas por correo visibles en ≤ 5 minutos, con ~7,5 M de buzones vinculados. |
| **ES-1** | Soportar picos de 10x (~1.000 peticiones/s) priorizando las funciones críticas. |
| **DI-2** | Restablecer el servicio en ≤ 2 minutos ante la caída de una región completa. |
| RE-1 | Actualizaciones de proveedores visibles en ≤ 5 minutos. |
| RE-3 | Panel web con p95 ≤ 800 ms en el pico semanal. |
| DI-1 | Detectar la falla de una instancia en ≤ 30 s, sin que el usuario la perciba. |
| US-3 | Mismo tiempo de respuesta para usuarios de cualquier región. |
| IA-2 | Observabilidad: poder medir en producción los escenarios de calidad. |
| IA-10 | Elegir el proveedor de nube y la estrategia multirregión. |

### Riesgos que se resuelven
| Riesgo | Descripción |
|--------|-------------|
| RI-1 | Revisar los buzones consultándolos periódicamente podría superar los límites de Gmail y Outlook. |
| RI-2 | El API Gateway es un punto único de entrada. |