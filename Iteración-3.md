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


## Paso 4: Elegir los conceptos de diseño (tácticas)

Las tácticas siguen los catálogos de *Software Architecture in Practice* (Bass et al., 4ta ed.): rendimiento (cap. 9) y disponibilidad (cap. 4).

Escala: **++** favorece mucho · **+** favorece · **0** neutro · **−** perjudica · **−−** perjudica mucho.

### Decisión 4.1: Detección de correos nuevos (RE-2, riesgo RI-1)

**El problema en números:** para cumplir los 5 minutos de RE-2 revisando cada buzón periódicamente, habría que consultar ~7,5 M de buzones cada 5 minutos: **7.500.000 / 300 s = ~25.000 consultas por segundo** a Gmail y Outlook, la mayoría para no encontrar nada nuevo.

| Driver | A. Consulta periódica de todos los buzones | B. Notificaciones push de los proveedores de correo | C. Push + consulta de respaldo poco frecuente |
|--------|:---:|:---:|:---:|
| RE-2 (≤ 5 min) | − | ++ | ++ |
| RI-1 (límites de los proveedores) | −− | ++ | + |
| Confiabilidad (no perder correos) | + | − | ++ |
| R-4 (complejidad) | + | 0 | − |

- **A. Consulta periódica:** simple, pero genera ~25.000 consultas por segundo y choca con los límites de uso de los proveedores.
- **B. Push:** Gmail y Outlook pueden **avisar** cuando llega un correo nuevo a un buzón. Trotamundos solo revisa los buzones con novedades. Si se pierde un aviso, ese correo no se procesa.
- **C. Push + respaldo:** igual que B, más una revisión de cada buzón cada 6 horas para recuperar avisos perdidos.

**Decisión: C. Push + consulta de respaldo.** Aplica la táctica de rendimiento **controlar la demanda de recursos**: solo se trabaja cuando hay un correo nuevo. Los avisos llegan al API Gateway, el servicio Correo los encola en Kafka (tópico `correo.buzones-con-novedades`) y varias instancias de trabajo los procesan en paralelo (táctica **introducir concurrencia**).

> **Supuesto S-15:** las suscripciones de notificación vencen y deben renovarse periódicamente (en Gmail, cada 7 días). El servicio Correo las renueva automáticamente.

### Decisión 4.2: Escalabilidad y tiempo de respuesta del panel (ES-1, RE-3)

| Driver | A. Capacidad fija dimensionada para el pico | B. Escalado automático | C. Escalado automático + caché del panel + degradación |
|--------|:---:|:---:|:---:|
| ES-1 (pico de 10x) | + | + | ++ |
| RE-3 (p95 ≤ 800 ms) | + | + | ++ |
| Costo | −− | + | + |
| R-4 (complejidad) | + | 0 | − |

- **A. Capacidad fija:** se paga todo el tiempo la capacidad de una disrupción que ocurre pocas veces al año.
- **B. Escalado automático:** el orquestador agrega instancias cuando sube la carga y las quita cuando baja.
- **C. B + caché + degradación:** además, las respuestas del panel se guardan en una caché, y ante una disrupción se apagan las funciones no críticas.

**Decisión: C.** Combina estas tácticas de Bass:

| Táctica | Aplicación en Trotamundos | Drivers |
|---------|---------------------------|---------|
| **Mantener múltiples copias de los cómputos** | Varias instancias de cada servicio detrás de un balanceador de carga. | ES-1, RE-3 |
| **Aumentar los recursos** (escalado automático) | El orquestador suma instancias según la carga: CPU para los servicios con API, y cantidad de eventos pendientes en Kafka para los consumidores. | ES-1 |
| **Mantener múltiples copias de los datos** | Caché (Redis) del panel de cada usuario, que se invalida al recibir `ViajeActualizado`. Réplicas de lectura de la base de Viajes. | RE-3, ES-1 |
| **Acotar el tamaño de las colas / limitar la respuesta** | La ola de actualizaciones de una disrupción queda en Kafka y se procesa al ritmo de los consumidores, sin perderse. | ES-1 |
| **Priorizar eventos / degradación controlada** | Ante un pico, se pausan los consumidores no críticos (Analítica) y la publicación en redes sociales. Ver el panel y recibir actualizaciones siguen funcionando. | ES-1 |

> **Por qué la caché no rompe RE-1:** se invalida apenas Viajes publica `ViajeActualizado`, y además expira sola a los 5 minutos. En el peor caso, el dato tarda lo mismo que permite RE-1.