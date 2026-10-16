# 5. Atributos de calidad

Los atributos de calidad del enunciado se especifican como **escenarios de seis partes** (fuente, estímulo, entorno, artefacto, respuesta y medida de respuesta), siguiendo *Software Architecture in Practice* (Bass, Clements, Kazman, 4ta ed.). La priorización de los escenarios se realiza en la página **Drivers**, mediante el árbol de utilidad.

## 5.1 Correspondencia con el libro
| Atributo del enunciado | Atributo en Bass et al. (4ta ed.) |
|------------------------|-----------------------------------|
| Rendimiento y latencia | Performance (cap. 9) |
| Disponibilidad | Availability (cap. 4) |
| Escalabilidad | Variante de Modifiability (cap. 8): capacidad de acomodar más carga agregando recursos (escalado horizontal o vertical). Relacionada con Performance (cap. 9). |
| Interoperabilidad | Integrability (cap. 7): costo y riesgo de integrar sistemas externos. También aparece en la lista ISO 25010 (cap. 14) y como propiedad de las interfaces (cap. 15). |
| Seguridad y privacidad | Security (cap. 11) |
| Evolucionabilidad y mantenibilidad | Modifiability (cap. 8) |
| Usabilidad e internacionalización | Usability (cap. 13). La internacionalización se trata también como modificabilidad. |

## 5.2 Supuestos de carga y medición
El enunciado no define algunos valores necesarios para que los escenarios sean medibles. El equipo asume:

| ID | Supuesto |
|----|----------|
| S-7 | Cada usuario activo semanal realiza en promedio 30 peticiones por semana. Con 2 M de usuarios activos, la carga promedio es de **~100 peticiones/s**. |
| S-8 | Los picos semanales (domingo-lunes y jueves-viernes) triplican la carga promedio: **~300 peticiones/s**. |
| S-9 | Una disrupción masiva (por ejemplo, una tormenta que cancela vuelos en un aeropuerto principal) multiplica por 10 la carga promedio, **~1.000 peticiones/s**, durante hasta 2 horas. |
| S-10 | El 50 % de las cuentas vincula al menos un correo: **~7,5 M de buzones**. |
| S-11 | El límite de 5 minutos para las actualizaciones aplica a ambas fuentes externas: APIs de proveedores y correo. |
| S-12 | Los tiempos de respuesta se miden en el **percentil 95** (p95). El de la web se mide en el servidor, desde que recibe la petición hasta que responde. |
| S-13 | 5 minutos de inactividad no planificada por mes equivalen a **≈ 99,99 % de disponibilidad**. Los mantenimientos planificados no cuentan, pero se busca desplegar sin cortes. |

## 5.3 Escenarios

### Rendimiento

**RE-1. Actualización desde un proveedor de viaje** (Origen: enunciado)
| Parte | Valor |
|-------|-------|
| Fuente | API de una aerolínea |
| Estímulo | Informa un cambio de horario de un vuelo |
| Entorno | Operación normal |
| Artefacto | Trotamundos (integración con proveedores y panel) |
| Respuesta | Actualiza la reserva y la muestra modificada en la web y en la app |
| Medida | El 99 % de las actualizaciones se ve en la aplicación en ≤ 5 minutos desde que el proveedor la genera |

**RE-2. Reserva nueva recibida por correo** (Origen: enunciado; S-11)
| Parte | Valor |
|-------|-------|
| Fuente | Proveedor de viaje (a través del correo del usuario) |
| Estímulo | Llega un correo de confirmación de reserva al buzón vinculado |
| Entorno | Operación normal, ~7,5 M de buzones vinculados (S-10) |
| Artefacto | Procesamiento de correo |
| Respuesta | Detecta el correo, extrae la reserva y la agrega al viaje correspondiente |
| Medida | El 99 % de las reservas aparece en el panel en ≤ 5 minutos desde la llegada del correo |

**RE-3. Consulta del panel desde la web** (Origen: enunciado; S-8, S-12)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero desde el navegador |
| Estímulo | Abre su panel de viajes |
| Entorno | Pico semanal (~300 peticiones/s) |
| Artefacto | Trotamundos (backend que atiende la web) |
| Respuesta | Devuelve los viajes del usuario con sus reservas |
| Medida | p95 ≤ 800 ms |

**RE-4. Apertura de la app móvil** (Origen: enunciado)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero desde la app móvil |
| Estímulo | Abre la app |
| Entorno | Pico semanal, conexión móvil 4G típica |
| Artefacto | App móvil y backend |
| Respuesta | Muestra el primer contenido útil (próximo viaje) |
| Medida | First Contentful Paint < 1,4 s en el p95 |

**RE-5. Consultas analíticas pesadas** (Origen: enunciado; RF-21, RF-22)
| Parte | Valor |
|-------|-------|
| Fuente | Equipo de datos |
| Estímulo | Ejecuta una consulta analítica pesada (por ejemplo, tendencias de cancelaciones del último año) |
| Entorno | Pico semanal (~300 peticiones/s de viajeros) |
| Artefacto | Datos de viajes y backend que atiende a los viajeros |
| Respuesta | Resuelve la consulta sin competir por recursos con la operación de los viajeros |
| Medida | El p95 del panel (RE-3) no aumenta más de un 5 % mientras corre la consulta |

### Escalabilidad

**ES-1. Pico por disrupción masiva** (Origen: enunciado; S-9)
| Parte | Valor |
|-------|-------|
| Fuente | Cientos de miles de viajeros afectados por cancelaciones |
| Estímulo | Consultan masivamente sus viajes, mientras los proveedores envían una ola de actualizaciones |
| Entorno | Disrupción masiva (~1.000 peticiones/s, 10 veces lo normal) |
| Artefacto | Trotamundos completo |
| Respuesta | Aumenta su capacidad automáticamente. Prioriza las funciones críticas (ver viajes y actualizaciones) y puede degradar las no críticas (analítica, publicar en redes) |
| Medida | La capacidad adicional está disponible en ≤ 5 minutos. Mientras escala, las funciones críticas responden con p95 ≤ 2 s. Una vez escalado, vuelven a p95 ≤ 800 ms. En todo momento hay menos del 0,1 % de peticiones con error |

**ES-2. Crecimiento de la base de usuarios** (Origen: enunciado; OB-2)
| Parte | Valor |
|-------|-------|
| Fuente | Dirección de la startup |
| Estímulo | La base crece de 15 M a 30 M de cuentas |
| Entorno | Operación normal |
| Artefacto | Trotamundos completo |
| Respuesta | Absorbe el crecimiento agregando instancias (escalado horizontal) |
| Medida | Sin cambios de diseño ni de código. Los escenarios de rendimiento se siguen cumpliendo |

### Disponibilidad

**DI-1. Falla de una instancia** (Origen: enunciado; S-13)
| Parte | Valor |
|-------|-------|
| Fuente | Falla de hardware o de software interna |
| Estímulo | Una instancia de un componente del sistema deja de responder |
| Entorno | Operación normal |
| Artefacto | Cualquier componente del backend |
| Respuesta | Detecta la falla, deja de enviarle tráfico y levanta un reemplazo |
| Medida | Detección en ≤ 30 s, sin pérdida de datos confirmados. El usuario no percibe la falla |

**DI-2. Caída de una región completa** (Origen: enunciado; uso global)
| Parte | Valor |
|-------|-------|
| Fuente | Proveedor de infraestructura (nube) |
| Estímulo | Una región completa queda fuera de servicio |
| Entorno | Operación normal en varias regiones |
| Artefacto | Trotamundos completo |
| Respuesta | Redirige el tráfico de esa región a otra región disponible |
| Medida | Servicio restablecido en ≤ 2 minutos. Se pierde como máximo 1 minuto de datos. El total del mes no supera 5 minutos de inactividad |

**DI-3. Proveedor externo sin respuesta** (Origen: inferido)
| Parte | Valor |
|-------|-------|
| Fuente | API de un proveedor de viaje |
| Estímulo | Deja de responder o responde con errores |
| Entorno | Operación normal |
| Artefacto | Integración con proveedores |
| Respuesta | Corta las llamadas a ese proveedor, muestra el último dato conocido indicando su antigüedad y reintenta periódicamente |
| Medida | El resto del sistema no se ve afectado. La sincronización se retoma sola en ≤ 5 minutos desde que el proveedor se recupera |

### Interoperabilidad

**IN-1. Integración de un nuevo proveedor** (Origen: enunciado; R-1)
| Parte | Valor |
|-------|-------|
| Fuente | Equipo de desarrollo |
| Estímulo | Debe integrar una nueva aerolínea que expone una API estándar |
| Entorno | Tiempo de desarrollo |
| Artefacto | Integración con proveedores |
| Respuesta | Se agrega un nuevo adaptador para ese proveedor |
| Medida | ≤ 5 días-persona. No se modifica ningún otro componente |

**IN-2. Cambio en la API de un proveedor** (Origen: inferido)
| Parte | Valor |
|-------|-------|
| Fuente | Proveedor de viaje |
| Estímulo | Publica una nueva versión de su API, con cambios de formato |
| Entorno | Operación normal |
| Artefacto | Adaptador de ese proveedor |
| Respuesta | Solo se adapta el componente que habla con ese proveedor |
| Medida | ≤ 2 días-persona. Cero cambios fuera de ese adaptador |

**IN-3. Nuevo proveedor de correo** (Origen: enunciado; S-1)
| Parte | Valor |
|-------|-------|
| Fuente | Dirección de la startup |
| Estímulo | Decide soportar un nuevo proveedor de correo (por ejemplo, Yahoo) |
| Entorno | Tiempo de desarrollo |
| Artefacto | Procesamiento de correo |
| Respuesta | Se agrega el conector del nuevo proveedor, reutilizando la extracción de reservas existente |
| Medida | ≤ 10 días-persona. La lógica de extracción de reservas no se modifica |

### Seguridad

**SE-1. Acceso no autorizado a un itinerario compartido** (Origen: enunciado)
| Parte | Valor |
|-------|-------|
| Fuente | Persona no designada (por ejemplo, alguien que recibió el link reenviado) |
| Estímulo | Intenta ver un itinerario compartido |
| Entorno | Operación normal |
| Artefacto | Funcionalidad de compartir itinerarios |
| Respuesta | Niega el acceso y registra el intento |
| Medida | El 100 % de los accesos de personas no designadas es bloqueado y queda auditado |

**SE-2. Robo de datos almacenados** (Origen: enunciado; R-2)
| Parte | Valor |
|-------|-------|
| Fuente | Atacante externo |
| Estímulo | Obtiene una copia de la base de datos |
| Entorno | Operación normal |
| Artefacto | Datos almacenados (tokens de acceso al correo y datos personales) |
| Respuesta | Los datos están cifrados y no se pueden leer sin las claves, que se guardan por separado |
| Medida | 0 tokens de correo y 0 datos personales legibles. Todos los tokens se pueden revocar en ≤ 1 hora |

**SE-3. Desvinculación del correo** (Origen: enunciado; RF-02; S-2)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero |
| Estímulo | Desvincula su cuenta de correo |
| Entorno | Operación normal |
| Artefacto | Procesamiento de correo |
| Respuesta | Elimina el token de acceso y deja de leer ese buzón |
| Medida | Ningún acceso al buzón luego de ≤ 1 minuto. No queda almacenado ningún correo que no sea de viaje |

### Evolucionabilidad

**EV-1. Nuevo medio de transporte** (Origen: enunciado; W-1)
| Parte | Valor |
|-------|-------|
| Fuente | Equipo de desarrollo |
| Estímulo | Debe agregar trenes como nuevo tipo de reserva |
| Entorno | Tiempo de desarrollo |
| Artefacto | Gestión de reservas e integración con proveedores |
| Respuesta | Se agrega el nuevo tipo de reserva y sus adaptadores, sin rediseñar los módulos existentes |
| Medida | ≤ 20 días-persona. El núcleo de gestión de viajes no se modifica. Se despliega sin cortes |

**EV-2. Trazabilidad de decisiones** (Origen: enunciado)
| Parte | Valor |
|-------|-------|
| Fuente | Desarrollador nuevo o evaluador de la arquitectura |
| Estímulo | Necesita saber por qué existe un componente y qué requerimientos cumple |
| Entorno | Mantenimiento o evaluación |
| Artefacto | Documentación (ADRs y specs) y código |
| Respuesta | Encuentra el ADR que justifica el componente, los drivers que atiende y la spec que implementa |
| Medida | ≤ 30 minutos, sin consultar a otra persona |

**EV-3. Nuevo idioma o región** (Origen: enunciado; internacionalización)
| Parte | Valor |
|-------|-------|
| Fuente | Dirección de la startup |
| Estímulo | Decide lanzar el producto en un nuevo país con otro idioma |
| Entorno | Tiempo de desarrollo |
| Artefacto | Clientes web y móvil |
| Respuesta | Se agregan las traducciones y la configuración regional |
| Medida | ≤ 5 días-persona, sin cambios de código |

### Usabilidad

**US-1. Llegada al aeropuerto** (Origen: enunciado; GPS)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero con la app móvil |
| Estímulo | Abre la app al llegar al aeropuerto |
| Entorno | Día del viaje, ubicación habilitada |
| Artefacto | App móvil |
| Respuesta | Usa la ubicación para mostrar primero la reserva relevante (vuelo del día, terminal, puerta) |
| Medida | La información del vuelo se ve en ≤ 1 toque |

**US-2. Primera vinculación del correo** (Origen: inferido)
| Parte | Valor |
|-------|-------|
| Fuente | Usuario nuevo |
| Estímulo | Quiere vincular su correo por primera vez |
| Entorno | Operación normal |
| Artefacto | Web y app móvil |
| Respuesta | Lo guía paso a paso con la autorización del proveedor de correo |
| Medida | El 90 % de los usuarios lo completa sin ayuda en ≤ 2 minutos |

**US-3. Usuario en otra región** (Origen: enunciado; multirregión)
| Parte | Valor |
|-------|-------|
| Fuente | Viajero en otro país (por ejemplo, Japón) |
| Estímulo | Consulta su panel |
| Entorno | Operación normal |
| Artefacto | Trotamundos completo |
| Respuesta | Muestra la información en su idioma, con los horarios en la zona horaria local de cada reserva |
| Medida | 100 % de los textos en el idioma configurado. Se cumple el mismo p95 ≤ 800 ms que en las demás regiones |

## 5.4 Resumen
| Atributo | Escenarios |
|----------|------------|
| Rendimiento | RE-1, RE-2, RE-3, RE-4, RE-5 |
| Escalabilidad | ES-1, ES-2 |
| Disponibilidad | DI-1, DI-2, DI-3 |
| Interoperabilidad | IN-1, IN-2, IN-3 |
| Seguridad | SE-1, SE-2, SE-3 |
| Evolucionabilidad | EV-1, EV-2, EV-3 |
| Usabilidad | US-1, US-2, US-3 |