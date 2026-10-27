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


## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| **Infraestructura de despliegue** | Descomposición | Hasta ahora solo se definió que cada servicio corre en un contenedor. Hay que definir dónde corren, cuántas copias hay, cómo escalan y cómo se reparten entre regiones (ES-1, DI-1, DI-2, US-3, IA-10). |
| **Servicio Correo** (`EscaneoService`) | Descomposición | La forma de detectar los correos nuevos de ~7,5 M de buzones determina si se cumple RE-2 (riesgo RI-1). |
| **Servicio Viajes** (consultas del panel) | Mejora | Es el servicio más consultado: debe responder rápido en los picos (RE-3, ES-1). |
| **API Gateway** | Mejora | Es el único punto de entrada: no puede ser un punto único de falla (RI-2). |
| **Todos los servicios** | Mejora | Deben poder medirse en producción (IA-2). |

En términos de Bass et al., esta iteración trabaja sobre todo la **estructura de asignación** (*allocation*): la relación entre los componentes de software y la infraestructura donde se ejecutan.