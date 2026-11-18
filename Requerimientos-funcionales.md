# 4. Requerimientos funcionales

## 4.1 Criterio de priorización (MoSCoW)
| Prioridad | Significado en Trotamundos |
|-----------|----------------------------|
| **Must** (debe) | Sin esto no se cumple el objetivo principal: ser el único punto de verdad de las reservas del viajero (OB-1). |
| **Should** (debería) | Lo pide el enunciado y aporta valor importante, pero el sistema puede funcionar en una primera versión sin esto. |
| **Could** (podría) | Deseable. Se incorpora si el tiempo lo permite. |
| **Won't** (no en esta versión) | Queda explícitamente fuera de esta versión (ver página Alcance). |

## 4.2 Requerimientos

### Cuentas de usuario
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-01 | El usuario puede registrarse e iniciar sesión desde la web o la app móvil. | Must | Inferido (necesario para todo lo demás) |

### Procesamiento de correo
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-02 | El usuario puede vincular una o más cuentas de correo (Gmail, Outlook) autorizando acceso de solo lectura, y desvincularlas en cualquier momento. | Must | Enunciado; R-2; S-1 |
| RF-03 | El sistema revisa periódicamente los correos nuevos de las cuentas vinculadas y detecta los relacionados con viajes. | Must | Enunciado |
| RF-04 | El sistema extrae los datos de la reserva (tipo, proveedor, código, fechas, lugares) de cada correo de viaje y la agrega al viaje correspondiente. | Must | Enunciado |
| RF-05 | Si el sistema no puede interpretar un correo de viaje con certeza, crea la reserva como "pendiente de revisión" para que el usuario la confirme o la complete. | Should | Inferido |

### Filtros y whitelists
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-06 | El usuario puede agregar y quitar remitentes de su lista de remitentes seguros (whitelist). Los correos de esos remitentes siempre se procesan. | Should | Enunciado |
| RF-07 | El usuario puede definir filtros para excluir remitentes o tipos de correo del escaneo. | Should | Enunciado |

### Integración con proveedores de viaje
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-08 | El sistema obtiene los detalles de una reserva desde la API del proveedor (aerolínea, hotel, rentadora) a partir de su código de reserva. | Must | Enunciado; R-1; S-3 |
| RF-09 | El sistema recibe o consulta las actualizaciones y cancelaciones de los proveedores y las refleja en la reserva correspondiente. | Must | Enunciado |
| RF-10 | El panel resalta qué cambió en una reserva actualizada (por ejemplo, nuevo horario o nueva puerta). | Should | Inferido |
| RF-11 | El sistema notifica al usuario (push o correo) los cambios importantes en sus reservas, como una cancelación. | Could | Inferido |

### Gestión manual
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-12 | El usuario puede agregar, modificar y eliminar reservas manualmente desde el panel. | Must | Enunciado |

### Ciclo de vida del viaje
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-13 | El sistema agrupa automáticamente las reservas en viajes según sus fechas y destinos. | Must | Enunciado |
| RF-14 | El usuario puede corregir la agrupación: crear viajes, renombrarlos y mover reservas entre viajes. | Should | Inferido |
| RF-15 | Cuando un viaje finaliza, el sistema lo archiva automáticamente y lo saca de la vista principal. El usuario puede consultarlo en su historial. | Should | Enunciado |

> **Decisión:** el enunciado permite "archivar o eliminar" los viajes finalizados. Se elige **archivar**, porque permite al usuario consultar su historial y conserva los datos para la analítica.

### Compartir itinerarios
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-16 | El usuario puede compartir un itinerario con personas específicas, identificadas por su correo. Solo esas personas pueden verlo. | Should | Enunciado (seguridad) |
| RF-17 | El usuario puede revocar en cualquier momento el acceso a un itinerario compartido. | Should | Inferido |
| RF-18 | El usuario puede publicar un itinerario en redes sociales. | Could | Enunciado (interoperabilidad) |

### Resolución de problemas
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-19 | El usuario puede configurar su agencia de viajes preferida. | Should | Enunciado |
| RF-20 | Desde una reserva, el usuario puede iniciar un caso de problema, que el sistema deriva a su agencia preferida junto con los datos de la reserva. | Should | Enunciado; S-5 |

### Analítica de datos
| ID | Requerimiento | Prioridad | Origen |
|----|---------------|-----------|--------|
| RF-21 | El sistema recolecta datos anonimizados de los viajes (destinos, fechas, tendencias, cancelaciones). | Should | Enunciado; S-6 |
| RF-22 | El equipo de datos puede ejecutar consultas analíticas sobre esos datos. | Should | Enunciado |

### Fuera de esta versión (Won't)
| ID | Requerimiento | Motivo |
|----|---------------|--------|
| W-1 | Soporte de trenes y autobuses. | Integración futura (ver Alcance). La arquitectura debe permitir agregarlos. |
| W-2 | Compra de viajes y procesamiento de pagos. | Fuera del alcance del sistema. |
| W-3 | Módulo avanzado (recomendador o chatbot). | Se definió en la 2da entrega: se eligió el chatbot (ver [[Análisis del chatbot]]). |

## 4.3 Resumen
| Prioridad | Cantidad | Requerimientos |
|-----------|----------|----------------|
| Must | 8 | RF-01, 02, 03, 04, 08, 09, 12, 13 |
| Should | 12 | RF-05, 06, 07, 10, 14, 15, 16, 17, 19, 20, 21, 22 |
| Could | 2 | RF-11, 18 |
| Won't | 3 | W-1, W-2, W-3 |

## 4.4 Requerimientos funcionales con impacto en la arquitectura
La prioridad MoSCoW mide el valor para el negocio. Algunos requerimientos, además, condicionan fuertemente la arquitectura, y por eso se tendrán en cuenta como drivers en ADD:

| Requerimiento | Por qué impacta en la arquitectura |
|---------------|-------------------------------------|
| RF-03, RF-04 (escaneo de correo) | Implica revisar continuamente los correos de millones de cuentas: requiere procesamiento masivo en segundo plano, separado de la atención de usuarios. |
| RF-08, RF-09 (integración con proveedores) | Muchos proveedores con APIs distintas, y las actualizaciones deben verse en ≤ 5 minutos. Además, se deben poder sumar nuevos proveedores y medios de transporte (evolucionabilidad). |
| RF-16, RF-17 (compartir itinerarios) | Requiere un control de acceso fino, por itinerario y por persona. |
| RF-21, RF-22 (analítica) | Las consultas analíticas pesadas no deben afectar el rendimiento del sistema que usan los viajeros. |