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


### Decisión 4.3: Fallas de una instancia (DI-1, DI-3)

No hay alternativas reales que comparar: con microservicios en contenedores, estas tácticas son la práctica estándar y las provee la infraestructura. Se documenta cómo se aplica cada una:

| Familia (Bass, cap. 4) | Táctica | Aplicación en Trotamundos |
|------------------------|---------|---------------------------|
| Detectar | **Ping/echo** | El orquestador consulta cada 10 s el endpoint de salud de cada instancia (`/actuator/health`, ya presente en el prototipo). Con 3 fallas seguidas, la instancia se considera caída: detección en ≤ 30 s (DI-1). |
| Recuperarse | **Redundancia activa** | Al menos 2 instancias de cada servicio atienden tráfico a la vez. Si una cae, el balanceador deja de enviarle peticiones y las otras siguen respondiendo: el usuario no lo percibe. |
| Recuperarse | **Reinicio escalonado** | El orquestador reemplaza automáticamente la instancia caída por una nueva. |
| Recuperarse | **Reconfiguración** | Si cae un consumidor de Kafka, sus particiones pasan a otra instancia del mismo grupo, que retoma desde el último evento procesado. |
| Recuperarse | **Reintento** + **circuit breaker** | Las llamadas a proveedores externos se reintentan con espera creciente. Si un proveedor falla repetidamente, se dejan de enviar llamadas por un tiempo para no saturarlo ni bloquear al servicio (DI-3, IA-3). |
| Prevenir | **Sacar de servicio** | Al desplegar una versión nueva, las instancias se reemplazan de a una (despliegue progresivo), sin cortes. |

### Decisión 4.4: Funcionamiento en varias regiones (DI-2, US-3, riesgo RI-2)

| Driver | A. Una región + copias de seguridad | B. Activo-pasivo (región de repuesto) | C. Activo-activo con región principal por usuario |
|--------|:---:|:---:|:---:|
| DI-2 (servicio restablecido en ≤ 2 min) | −− | + | ++ |
| US-3 (mismo tiempo de respuesta en cualquier región) | −− | − | ++ |
| RI-2 (gateway como punto único) | − | + | ++ |
| Costo y complejidad | ++ | − | −− |

- **A. Una región + copias de seguridad** (*cold spare*): si la región cae, hay que restaurar todo en otra. Tarda horas: incumple DI-2.
- **B. Activo-pasivo** (*warm spare*): una segunda región con los datos replicados, que se activa solo si cae la principal. Cumple DI-2, pero los usuarios lejanos a la región principal tienen más latencia (US-3).
- **C. Activo-activo con región principal por usuario:** varias regiones atienden tráfico a la vez y cada usuario es dirigido a la más cercana. Los datos de cada usuario tienen una región principal y se replican en forma asíncrona a una segunda región, que toma el control si la principal cae.

**Decisión: C. Activo-activo con región principal por usuario.**
- **Ruteo global:** un DNS con ruteo por latencia dirige a cada usuario a la región más cercana (US-3). Chequea la salud de cada región y, si una cae, redirige su tráfico a otra. Con un TTL de DNS de 60 s, la conmutación ocurre en ≤ 2 minutos (DI-2).
- **Datos:** cada usuario escribe solo en su región principal, lo que evita conflictos entre regiones. La réplica asíncrona hacia la segunda región tiene un retraso de segundos: se pierde como máximo 1 minuto de datos (medida de DI-2).
- **Eventos:** los tópicos de Kafka se replican entre regiones.
- **API Gateway (RI-2):** hay varias instancias del gateway en cada región, detrás de un balanceador, y además una región completa puede reemplazar a otra. Deja de ser un punto único de falla.

> Esta infraestructura no se levanta en el prototipo, que corre en una sola máquina (R-4). Se documenta como parte del diseño de producción.

### Decisión 4.5: Observabilidad (IA-2)

| Opción | Evaluación |
|--------|------------|
| A. Logs de cada servicio por separado | − Con 7 servicios y varias regiones, seguir un problema obliga a revisar decenas de logs a mano. |
| **B. Logs centralizados + métricas + trazas distribuidas** | ++ Permite medir los escenarios de calidad en producción y seguir un evento de punta a punta. |

**Decisión: B.** Aplica la táctica **monitorear** (Bass, cap. 4):
- **Logs centralizados:** todos los servicios envían sus logs a un mismo lugar, donde se pueden buscar.
- **Métricas:** latencia p95 de cada endpoint (RE-3), eventos pendientes en Kafka (ES-1), disponibilidad mensual (DI-1, DI-2).
- **Trazas distribuidas:** cada petición y cada evento llevan un identificador de correlación (en los eventos, el `eventoId`), que permite seguir el recorrido entre servicios y medir RE-1 y RE-2 en producción.
- **Alertas:** si alguna métrica supera el límite de su escenario, se avisa al equipo de operaciones.

### Decisión 4.6: Proveedor de nube (IA-10)

| Necesidad | AWS | Google Cloud | Azure |
|-----------|-----|--------------|-------|
| Kubernetes gestionado (orquestador) | EKS | GKE | AKS |
| PostgreSQL gestionado con réplicas entre regiones | RDS | Cloud SQL | Azure Database for PostgreSQL |
| Kafka gestionado | MSK | Mediante un proveedor externo | Mediante un proveedor externo |
| DNS con ruteo por latencia y chequeos de salud | Route 53 | Cloud DNS | Traffic Manager |

**Decisión: AWS**, porque ofrece Kafka gestionado propio (MSK) y cubre todas las necesidades con servicios nativos. Los tres proveedores son equivalentes en lo demás. Como todo corre en contenedores con Kubernetes, migrar a otro proveedor no exige rediseñar los servicios.

> Las notificaciones push de Gmail (decisión 4.1) usan un tópico de Google Cloud Pub/Sub, que reenvía los avisos al API Gateway de Trotamundos. Es un componente externo de uso mínimo, independiente de dónde corra el sistema.


## Paso 5: Instanciar los elementos y asignar responsabilidades

### 5.1 Regiones
| Región (AWS) | Atiende a | Réplica de sus datos en |
|--------------|-----------|-------------------------|
| `sa-east-1` (São Paulo) | Sudamérica | `us-east-1` |
| `us-east-1` (Virginia) | Norteamérica | `eu-west-1` |
| `eu-west-1` (Irlanda) | Europa | `us-east-1` |

Cada región tiene la misma infraestructura completa (decisión 4.4). Se pueden sumar regiones (por ejemplo, Asia) sin cambiar el diseño.

### 5.2 Configuración de los servicios en cada región
| Elemento | Configuración | Drivers |
|----------|---------------|---------|
| Instancias por servicio | Mínimo 2, máximo 20. | DI-1, ES-1 |
| Escalado de servicios con API (Viajes, Cuentas…) | Se agrega una instancia cuando la CPU promedio supera el 60 %. | ES-1, RE-3 |
| Escalado de consumidores (Correo, Proveedores…) | Se agregan instancias según los eventos pendientes en Kafka (KEDA). | ES-1, RE-1, RE-2 |
| Chequeo de salud | `/actuator/health` cada 10 s; 3 fallas seguidas = instancia caída. | DI-1 |
| Particiones de Kafka por tópico | 12, para permitir hasta 12 consumidores en paralelo por grupo. | ES-1 |
| Caché del panel | Redis, una entrada por usuario, expira a los 5 minutos o al recibir `ViajeActualizado`. | RE-3 |

### 5.3 Tecnologías
| Decisión | Descartado | Justificación |
|----------|------------|---------------|
| **Amazon EKS** (Kubernetes gestionado) | Kubernetes instalado a mano en máquinas virtuales | El proveedor gestiona el plano de control y su alta disponibilidad. |
| **Amazon RDS for PostgreSQL** con réplica entre regiones | PostgreSQL instalado a mano | Réplicas de lectura y entre regiones ya resueltas por el servicio. |
| **Amazon MSK** (Kafka gestionado) + **MirrorMaker 2** | Kafka instalado a mano | MSK gestiona los brokers; MirrorMaker 2 replica los tópicos entre regiones. |
| **Amazon ElastiCache (Redis)** | Caché en la memoria de cada instancia | Una caché compartida sirve igual sin importar qué instancia atiende la petición. |
| **Amazon Route 53** (ruteo por latencia + chequeos de salud) | Una sola dirección por región | Dirige a cada usuario a la región más cercana y conmuta si una cae. |
| **Resilience4j** | Reintentos escritos a mano | Librería estándar en Spring para reintentos y circuit breaker. |
| **OpenTelemetry** + **Prometheus/Grafana** + logs centralizados | Herramientas propias de cada servicio | Estándar abierto para trazas y métricas, independiente del proveedor de nube. |

### 5.4 Cambios en el servicio Correo (decisión 4.1)
| Capa | Elemento nuevo | Responsabilidad |
|------|----------------|-----------------|
| API | `NotificacionesCorreoController` | Recibe los avisos push de Gmail y Outlook (a través del API Gateway). |
| API | `BuzonesConNovedadesConsumer` | Consume el tópico `correo.buzones-con-novedades` y revisa los buzones con correos nuevos. |
| Servicios | `SuscripcionesService` | Crea las suscripciones de notificación al vincular una cuenta y las renueva antes de que venzan (S-15). |
| Servicios | `EscaneoRespaldoJob` | Revisa cada buzón cada 6 horas para recuperar avisos perdidos. |

Nuevo tópico: **`correo.buzones-con-novedades`**, con clave = identificador del buzón (así los avisos de un mismo buzón se procesan en orden).

### 5.5 Funciones críticas y no críticas ante un pico (decisión 4.2)
| Se mantienen siempre | Se pueden pausar en un pico |
|----------------------|-----------------------------|
| Consultar el panel (RE-3) | Consumidores de Analítica (los eventos quedan en Kafka y se procesan después) |
| Recibir y aplicar actualizaciones de proveedores (RE-1) | Publicación de itinerarios en redes sociales |
| Procesar correos nuevos (RE-2) | Revisión de respaldo de buzones |


## Paso 6: Bosquejar vistas y registrar decisiones

### 6.1 Vista de despliegue: nivel global
```mermaid
flowchart TB
    usuarios["Viajeros<br/>(web y móvil)"]
    dns["Route 53<br/>ruteo por latencia + chequeos de salud"]

    subgraph sa["Región sa-east-1 (São Paulo)"]
        sa_app["Gateway + servicios<br/>(EKS)"]
        sa_db[("PostgreSQL<br/>principal")]
        sa_k[["Kafka (MSK)"]]
    end
    subgraph us["Región us-east-1 (Virginia)"]
        us_app["Gateway + servicios<br/>(EKS)"]
        us_db[("PostgreSQL<br/>principal")]
        us_k[["Kafka (MSK)"]]
    end
    subgraph eu["Región eu-west-1 (Irlanda)"]
        eu_app["Gateway + servicios<br/>(EKS)"]
        eu_db[("PostgreSQL<br/>principal")]
        eu_k[["Kafka (MSK)"]]
    end

    usuarios --> dns
    dns -->|"Sudamérica"| sa_app
    dns -->|"Norteamérica"| us_app
    dns -->|"Europa"| eu_app

    sa_app --- sa_db
    sa_app --- sa_k
    us_app --- us_db
    us_app --- us_k
    eu_app --- eu_db
    eu_app --- eu_k

    sa_db -. "réplica asíncrona" .-> us_db
    us_db -. "réplica asíncrona" .-> eu_db
    eu_db -. "réplica asíncrona" .-> us_db
    sa_k -. "MirrorMaker 2" .-> us_k

    classDef region fill:#1f6feb,stroke:#0b3d91,color:#fff;
    classDef dato fill:#8250df,stroke:#4c2889,color:#fff;
    classDef externo fill:#eeeeee,stroke:#666,color:#000;
    class sa_app,us_app,eu_app region;
    class sa_db,us_db,eu_db,sa_k,us_k,eu_k dato;
    class usuarios,dns externo;
```

**Leyenda:** azul = cómputo (gateway y servicios en Kubernetes); violeta = datos y eventos; gris = externos. Línea continua = tráfico de usuarios o acceso a datos; línea punteada = replicación entre regiones. Los tópicos de Kafka de cada región se replican con MirrorMaker 2 hacia la región que guarda la réplica de sus datos (se dibuja solo uno para simplificar).

**Si cae una región:** Route 53 detecta que no responde y dirige su tráfico a la región que tiene la réplica de sus datos. Por ejemplo, si cae São Paulo, los usuarios de Sudamérica pasan a Virginia (DI-2).

### 6.2 Vista de despliegue: interior de una región
```mermaid
flowchart LR
    entrada["Tráfico de la región<br/>(desde Route 53)"]
    lb["Balanceador de carga"]

    subgraph eks["Clúster Kubernetes (EKS)"]
        gw["API Gateway<br/>×2 o más"]
        viajes["Viajes<br/>×2 a ×20"]
        prov["Proveedores<br/>×2 a ×20"]
        correo["Correo<br/>×2 a ×20"]
        otros["Cuentas, Compartir,<br/>Comunicaciones, Analítica<br/>×2 o más"]
    end

    redis[("Redis<br/>(ElastiCache)<br/>caché del panel")]
    rds[("PostgreSQL (RDS)<br/>principal + réplica de lectura<br/>una base por servicio")]
    msk[["Kafka (MSK)<br/>12 particiones por tópico"]]
    obs["Observabilidad<br/>logs, métricas, trazas"]

    entrada --> lb --> gw
    gw --> viajes
    gw --> prov
    gw --> correo
    gw --> otros
    viajes --> redis
    viajes --> rds
    prov --> rds
    correo --> rds
    otros --> rds
    viajes <-.-> msk
    prov <-.-> msk
    correo <-.-> msk
    otros <-.-> msk
    eks -.-> obs

    classDef servicio fill:#1f6feb,stroke:#0b3d91,color:#fff;
    classDef dato fill:#8250df,stroke:#4c2889,color:#fff;
    classDef externo fill:#eeeeee,stroke:#666,color:#000;
    class gw,viajes,prov,correo,otros servicio;
    class redis,rds,msk dato;
    class entrada,lb,obs externo;
```

**Leyenda:** ×N indica cuántas instancias de cada servicio corren (mínimo y máximo del escalado automático). Línea punteada doble = publicación y consumo de eventos.

**Correspondencia con el prototipo:** el prototipo levanta una versión mínima de esta vista en una sola máquina, con Docker Compose: una instancia de Viajes y de Proveedores, una base PostgreSQL por servicio y un nodo de Kafka.


### 6.3 Decisiones registradas
| ADR | Decisión |
|-----|----------|
| [[ADR 008 Notificaciones push para detectar correos]] | Detección de correos nuevos (RE-2) |
| [[ADR 009 Escalado automático con caché y degradación]] | Escalabilidad y rendimiento del panel (ES-1, RE-3) |
| [[ADR 010 Despliegue multirregión]] | Funcionamiento en varias regiones (DI-2, US-3) |



## Paso 7: Analizar el diseño y revisar el objetivo

### 7.1 ¿Se cumplió el objetivo?
**Sí.** Cada driver principal de calidad tiene tácticas concretas asignadas, y se resolvieron los riesgos RI-1 y RI-2 y las inquietudes IA-2, IA-3 e IA-10.

### 7.2 Análisis de los drivers
| Driver | Cómo se resuelve | Evidencia | Estado |
|--------|------------------|-----------|--------|
| RE-1 | Webhooks + eventos en Kafka ([[Iteración 2]], diagrama 6.3). | **Prototipo:** el cambio llega al panel en menos de 3 segundos (límite: 5 minutos). | Completely |
| RE-2 | Push + revisión de respaldo ([[ADR 008 Notificaciones push para detectar correos]]). | Cálculo: evita ~25.000 consultas/s. | Partially: falta prueba de carga |
| ES-1 | Escalado automático, caché y degradación ([[ADR 009 Escalado automático con caché y degradación]]). | — | Partially: falta prueba de carga |
| RE-3 | Caché del panel + réplicas de lectura. | — | Partially: falta prueba de carga |
| DI-1 | Ping/echo, redundancia activa, reinicio y reconfiguración (decisión 4.3). | El prototipo ya expone el chequeo de salud (`/actuator/health`). | Partially: falta prueba de fallas |
| DI-2, US-3 | Activo-activo en 3 regiones ([[ADR 010 Despliegue multirregión]]). | — | Partially: falta validar en la nube |

### 7.3 Riesgos
| ID | Riesgo | Estado |
|----|--------|--------|
| RI-1 | Límites de los proveedores de correo. | **Resuelto** con notificaciones push (ADR 008). |
| RI-2 | API Gateway como punto único de falla. | **Resuelto**: varias instancias por región y conmutación entre regiones (ADR 010). |
| RI-7 | Mantener 3 regiones completas tiene un costo alto; para una startup, **podría** superar el presupuesto inicial. | **Aceptado**, con una mitigación posible: arrancar con 2 regiones y sumar la tercera al crecer. El diseño no cambia. |

### 7.4 Design Kanban al final de la Iteración 3
| Not yet addressed | Partially addressed | Completely addressed |
|-------------------|---------------------|----------------------|
| IA-9 | RF-01<br>RE-2, RE-3, ES-1, DI-1, DI-2, US-3, SE-1, SE-2<br>IA-6, IA-7 | IA-1, IA-2, IA-3, IA-4, IA-5, IA-8, IA-10<br>RF-02, RF-03, RF-04, RF-08, RF-09, RF-12, RF-13<br>RE-1, IN-1, EV-1<br>R-1, R-2, R-3, R-4 |

**Movimientos principales:**
- **RE-1 → Completely:** diseñado y verificado con el prototipo.
- **RF-03 → Completely:** la estrategia de escaneo quedó definida (ADR 008).
- **RE-3, DI-2, US-3 → Partially:** tienen diseño completo; falta validarlos.
- **IA-2, IA-3, IA-10 → Completely:** observabilidad, reintentos con circuit breaker y proveedor de nube definidos.
- **R-3 → Completely:** las specs OpenAPI y AsyncAPI están publicadas en el repositorio, y los controladores implementan las interfaces generadas desde ellas.
- **R-4 → Completely:** el prototipo está terminado y funcionando.
- **IA-4 → Completely:** el README del repositorio vincula cada parte del código con su ADR o requerimiento.

### 7.5 Próxima iteración
La **Iteración 4** se enfoca en la seguridad: SE-1 (control de acceso a itinerarios compartidos), SE-2 (protección de los tokens de correo y datos personales), RF-01 (autenticación), IA-9 (tecnología del gateway y del proveedor de identidad) y el riesgo RI-6 (autenticidad de los webhooks).