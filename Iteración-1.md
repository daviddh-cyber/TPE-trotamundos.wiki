# Iteración 1: Estructura general del sistema

## Paso 1: Revisar las entradas

| Categoría | Detalle |
|-----------|---------|
| Propósito del diseño | Sistema nuevo (*greenfield*) en un dominio maduro (gestión y agregación de reservas de viaje). Se sigue la hoja de ruta recomendada para este contexto: estructura general → funcionalidad primaria → atributos de calidad. |
| Funcionalidad primaria | RF-01, RF-02, RF-03, RF-04, RF-08, RF-09, RF-12, RF-13 (requerimientos Must) |
| Escenarios de calidad (drivers) | Principales (A, A): RE-2, ES-1, DI-2. Secundarios (A, M): RE-1, RE-3, DI-1, IN-1, SE-1, SE-2, EV-1, US-3 |
| Restricciones | R-1, R-2, R-3, R-4 |
| Inquietudes arquitectónicas | IA-1 a IA-7 |

Ver el detalle de cada driver en las páginas [[Requerimientos funcionales]], [[Atributos de calidad]], [[Alcance]] y [[Drivers]].

### Plan tentativo de iteraciones
| Iteración | Objetivo | Drivers principales |
|-----------|----------|---------------------|
| 1 | Establecer la estructura general del sistema | IA-1, IA-5, IA-7 (teniendo presentes RE-2, ES-1, DI-2, SE-1, SE-2) |
| 2 | Estructuras que soportan la funcionalidad primaria | RF Must, R-3, EV-1 |
| 3 | Rendimiento, escalabilidad y disponibilidad | RE-2, ES-1, DI-2, RE-1, RE-3, DI-1, US-3, IA-2 |
| 4 | Seguridad e integración con sistemas externos | SE-1, SE-2, IN-1, IA-3 |

> El plan puede cambiar: cada iteración puede generar nuevas inquietudes o mover drivers de una iteración a otra.

### Design Kanban inicial
| Not yet addressed | Partially addressed | Completely addressed |
|-------------------|---------------------|----------------------|
| RF-01, RF-02, RF-03, RF-04, RF-08, RF-09, RF-12, RF-13<br>RE-1, RE-2, RE-3, ES-1, DI-1, DI-2, IN-1, SE-1, SE-2, EV-1, US-3<br>R-1, R-2, R-3, R-4<br>IA-1, IA-2, IA-3, IA-4, IA-5, IA-6, IA-7 | — | — |


## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** establecer la estructura general del sistema (**IA-1**).

Al ser un sistema nuevo, la primera iteración define los elementos principales y cómo se comunican. Sin esa estructura no es posible aplicar tácticas para los atributos de calidad, que se refinan en las iteraciones 3 y 4.

### Drivers que se atacan
| Driver | Por qué en esta iteración |
|--------|---------------------------|
| IA-1 | Es el objetivo de la iteración. |
| IA-5 | Las tecnologías base se eligen junto con la estructura, aprovechando lo que conoce el equipo. |
| IA-7 | La estructura debe permitir sumar el chatbot en la 2da entrega sin rediseñar. |

### Drivers que se tienen presentes
La estructura elegida no debe impedir cumplirlos más adelante:

| Driver | Qué exige de la estructura |
|--------|----------------------------|
| RE-2 | Procesar continuamente ~7,5 M de buzones, separado de la atención de los usuarios. |
| ES-1 | Poder escalar las partes más exigidas sin escalar todo el sistema. |
| DI-2 | Poder desplegarse en más de una región. |
| SE-1, SE-2 | Un punto de entrada controlado y datos sensibles (tokens de correo) aislados. |
| R-1, R-2 | Integraciones con proveedores mediante APIs estándar y acceso al correo solo con OAuth. |
| R-4 | La estructura no puede ser tan compleja que el prototipo no se termine en el plazo. |


## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| Trotamundos completo (la caja central del [[Diagrama de contexto]]) | Descomposición | Es un sistema nuevo y todavía no tiene estructura interna. Se lo divide en sus elementos principales, que se refinan en las iteraciones siguientes. |

Las interfaces externas ya están definidas por el diagrama de contexto: viajeros (web y móvil), personas con itinerarios compartidos, equipo de datos, proveedores de correo, proveedores de viaje, agencias y redes sociales. La descomposición debe asignar cada una de esas interacciones a algún elemento interno.


## Paso 4: Elegir los conceptos de diseño

Cada decisión se evalúa contra los drivers de la iteración. Escala: **++** favorece mucho · **+** favorece · **0** neutro · **−** perjudica · **−−** perjudica mucho.

### Decisión 4.1: Estilo general del backend

| Driver | A. Monolito en capas | B. Monolito modular | C. Microservicios de grano grueso |
|--------|:---:|:---:|:---:|
| RE-2 (correo en ≤ 5 min) | − | − | ++ |
| ES-1 (picos de 10x) | −− | − | ++ |
| DI-2 (caída de una región) | 0 | 0 | + |
| IA-7 (sumar el chatbot) | − | + | ++ |
| R-4 (plazo del prototipo) | ++ | + | − |

- **A. Monolito en capas:** es la opción más simple de construir. Pero el escaneo de ~7,5 M de buzones (RE-2) competiría por recursos con la atención de los viajeros, y ante un pico (ES-1) habría que replicar la aplicación entera.
- **B. Monolito modular:** ordena el código en módulos con límites claros y facilita sumar el chatbot. Pero sigue siendo una sola unidad de despliegue: no permite escalar por separado el procesamiento de correo y la atención de usuarios.
- **C. Microservicios de grano grueso:** pocos servicios (entre 5 y 7), cada uno con una responsabilidad de negocio clara, su propia base de datos y despliegue independiente. Permite escalar solo las partes exigidas (procesamiento de correo, consultas del panel), aislar fallas y sumar el chatbot como un servicio nuevo.

**Decisión: C. Microservicios de grano grueso**, con **una base de datos por servicio**. Ningún servicio accede a la base de otro; se evita la base de datos compartida, que acopla a los servicios.

**Cómo se mitiga R-4:** se usan servicios de grano grueso (no decenas de servicios chicos), y el prototipo implementa solo los necesarios para demostrar los drivers principales.

### Decisión 4.2: Comunicación entre servicios

| Driver | A. Solo request-response síncrono (REST) | B. Solo eventos asíncronos | C. Híbrido |
|--------|:---:|:---:|:---:|
| RE-1, RE-2 (actualizaciones en ≤ 5 min) | 0 | ++ | ++ |
| RE-3 (panel en ≤ 800 ms) | + | − | + |
| ES-1 (ola de actualizaciones en un pico) | −− | ++ | ++ |
| DI-1 (falla de una instancia) | − | + | + |
| IA-7 (sumar el chatbot) | 0 | + | + |
| R-4 (plazo del prototipo) | ++ | − | 0 |

- **A. Solo REST síncrono:** es simple, pero si un servicio se cae o se pone lento, la falla se propaga a los que lo llaman. Además, ante una ola de actualizaciones, todas deben atenderse en el momento.
- **B. Solo eventos asíncronos:** desacopla los servicios y absorbe picos en una cola. Pero las consultas de los viajeros necesitan una respuesta inmediata, que no encaja con un modelo solo de eventos.
- **C. Híbrido:** las **consultas** de los clientes son síncronas (REST), y la **propagación de cambios** entre servicios es asíncrona, mediante **eventos publicados en un broker** (patrón publicación-suscripción). Por ejemplo, "se detectó una reserva" o "un vuelo cambió de horario".

**Decisión: C. Híbrido.** Los eventos permiten que la ola de actualizaciones de una disrupción (ES-1) quede en cola y se procese sin perderse, y que nuevos consumidores (el chatbot, la analítica) se sumen sin modificar a quien publica.

### Decisión 4.3: Punto de entrada para los clientes

| Driver | A. Clientes acceden directo a cada servicio | B. API Gateway |
|--------|:---:|:---:|
| SE-1 (acceso no autorizado bloqueado) | − | ++ |
| SE-2 (protección de datos) | − | + |
| EV-1, IA-7 (cambiar o sumar servicios) | − | + |
| R-4 (plazo del prototipo) | + | 0 |

**Decisión: B. API Gateway.** Es el único punto de entrada: centraliza la autenticación y el enrutamiento, y los servicios quedan en una red privada, sin exposición directa. Si se reorganizan los servicios por dentro, los clientes no se enteran.

### Decisión 4.4: Arquitectura de referencia de los clientes

Se adopta una **aplicación web de página única (SPA)**, que corre en el navegador y consume la API, y **apps móviles nativas** (iOS y Android), según el supuesto S-4. Las apps nativas permiten usar el GPS (US-1) y optimizar la primera carga (RE-4). Ambos clientes consumen la misma API a través del gateway.

### Decisión 4.5: Tácticas de seguridad desde el inicio
| Táctica (Bass, cap. 11) | Aplicación en Trotamundos | Drivers |
|-------------------------|---------------------------|---------|
| Autenticar actores | Los usuarios se autentican con un proveedor de identidad (OpenID Connect), que emite tokens. | SE-1 |
| Autorizar actores | El gateway valida el token en cada petición, y cada servicio verifica los permisos sobre el recurso (por ejemplo, quién puede ver un itinerario). | SE-1 |
| Limitar el acceso | Solo el gateway es accesible desde internet; los servicios y las bases de datos quedan en una red privada. | SE-1, SE-2 |
| Cifrar datos | Todo el tráfico usa TLS (HTTPS). El cifrado de datos almacenados se detalla en la iteración 4. | SE-2 |


## Paso 5: Instanciar los elementos y asignar responsabilidades

### 5.1 Servicios del backend
Se definen 7 microservicios de grano grueso, cada uno alineado a una capacidad de negocio:

| Servicio | Responsabilidades | Requerimientos | Drivers |
|----------|-------------------|----------------|---------|
| **Cuentas** | Perfil y preferencias del usuario (idioma, región, agencia preferida). La autenticación se delega al proveedor de identidad. | RF-01, RF-19 | US-3 |
| **Correo** | Vinculación de cuentas de correo con OAuth, custodia de los tokens, whitelists y filtros, escaneo de correos nuevos y extracción de reservas. | RF-02 a RF-07 | RE-2, SE-2, R-2 |
| **Proveedores** | Un adaptador por proveedor de viaje. Obtiene detalles de reservas y recibe o consulta actualizaciones y cancelaciones. | RF-08, RF-09 | RE-1, IN-1, EV-1, R-1 |
| **Viajes** | Fuente de verdad de reservas y viajes: alta, modificación y baja manual, agrupación en viajes, archivado y consultas del panel. | RF-10, RF-12 a RF-15 | RE-3, ES-1 |
| **Compartir** | Itinerarios compartidos y control de acceso por itinerario y por persona. | RF-16, RF-17 | SE-1 |
| **Comunicaciones** | Comunicaciones salientes: derivación de casos a la agencia, notificaciones al usuario y publicación en redes sociales. | RF-11, RF-18, RF-20 | — |
| **Analítica** | Recibe los eventos, los anonimiza y los guarda en un almacén separado para las consultas del equipo de datos. | RF-21, RF-22 | RE-5 |

### 5.2 Otros elementos
| Elemento | Responsabilidad |
|----------|-----------------|
| **App web (SPA)** y **apps móviles** | Interfaz de los viajeros y de las personas con itinerarios compartidos. |
| **API Gateway** | Único punto de entrada: valida tokens y enruta hacia los servicios. También recibe las notificaciones (webhooks) de los proveedores de viaje. |
| **Broker de eventos** | Transporta los eventos entre servicios (publicación-suscripción). |
| **Proveedor de identidad** | Componente externo: registro, inicio de sesión y emisión de tokens (OpenID Connect). |

### 5.3 Eventos principales
| Evento | Publica | Consumen |
|--------|---------|----------|
| `ReservaDetectada` | Correo | Viajes, Analítica |
| `ReservaActualizada` / `ReservaCancelada` | Proveedores | Viajes, Analítica |
| `ViajeActualizado` | Viajes | Compartir, Comunicaciones, Analítica |

### 5.4 Interfaces
- **Externas (clientes → gateway → servicios):** REST + JSON, documentadas con **OpenAPI** antes de implementar (R-3).
- **Entre servicios:** eventos en JSON, documentados con **AsyncAPI** (R-3).
- El detalle de cada interfaz se define en la Iteración 2.

### 5.5 Tecnologías elegidas en esta iteración
| Decisión | Alternativas descartadas | Justificación |
|----------|-------------------------|---------------|
| **Apache Kafka** como broker de eventos | RabbitMQ | Kafka conserva los eventos (log persistente): un consumidor nuevo, como el chatbot (IA-7) o la analítica, puede reprocesar el historial. Soporta el volumen de una disrupción (ES-1) y mantiene el orden por clave (por ejemplo, por reserva). RabbitMQ es más simple, pero borra los mensajes una vez consumidos. |
| **Contenedores Docker**, uno por servicio | Máquinas virtuales | Cada servicio se despliega y escala por separado, y el mismo contenedor corre igual en la notebook (prototipo) y en la nube. |

### 5.6 Pendientes generados por esta iteración
| ID | Pendiente | Se resuelve en |
|----|-----------|----------------|
| IA-8 | Elegir lenguaje y framework del backend (Java + Spring Boot o Go). | Iteración 2 |
| IA-9 | Elegir la tecnología del API Gateway y del proveedor de identidad. | Iteración 4 |
| IA-10 | Elegir el proveedor de nube y la estrategia de despliegue en varias regiones. | Iteración 3 |

### 5.7 Chequeo contra el diagrama de contexto
| Interacción externa | Elemento responsable |
|---------------------|---------------------|
| Viajero (web y móvil) | App web / apps móviles → API Gateway |
| Persona con itinerario compartido | App web → API Gateway → Compartir |
| Equipo de datos | Analítica |
| Proveedores de correo | Correo |
| Proveedores de viaje | Proveedores (consultas) y API Gateway → Proveedores (notificaciones) |
| Agencia de viajes preferida | Comunicaciones |
| Redes sociales | Comunicaciones |

Todas las interacciones del diagrama de contexto tienen un elemento responsable.

> **IA-7 (chatbot):** en la 2da entrega se suma como un servicio nuevo que consulta a Viajes, deriva casos mediante Comunicaciones y se suscribe a los eventos existentes, sin modificar los servicios actuales.]


## Paso 6: Bosquejar vistas y registrar decisiones

### 6.1 Vista de componentes y conectores: comunicación síncrona
Muestra cómo llegan las peticiones al sistema y con qué sistemas externos se comunica cada servicio.

```mermaid
flowchart LR
    web["App web (SPA)"]
    movil["Apps móviles"]
    pv1["Proveedores de viaje<br/>«sistema externo»"]
    idp["Proveedor de identidad<br/>«componente externo»"]

    gw["API Gateway"]

    subgraph privada["Red privada"]
        cuentas["Cuentas"]
        compartir["Compartir"]
        viajes["Viajes"]
        correo["Correo"]
        prov["Proveedores"]
        comu["Comunicaciones"]
        analitica["Analítica"]
    end

    ec["Proveedores de correo<br/>«sistema externo»"]
    pv2["Proveedores de viaje<br/>«sistema externo»"]
    ag["Agencia preferida<br/>«sistema externo»"]
    rs["Redes sociales<br/>«sistema externo»"]
    datos["Equipo de datos<br/>«persona»"]

    web -->|"HTTPS + token"| gw
    movil -->|"HTTPS + token"| gw
    pv1 -->|"webhooks"| gw
    gw -->|"valida token"| idp

    gw --> cuentas
    gw --> compartir
    gw --> viajes
    gw --> correo
    gw --> prov
    gw --> comu

    correo -->|"lee correos (OAuth)"| ec
    prov -->|"consulta reservas"| pv2
    comu -->|"deriva casos"| ag
    comu -->|"publica itinerarios"| rs
    datos -->|"consultas analíticas"| analitica

    classDef servicio fill:#1f6feb,stroke:#0b3d91,color:#fff;
    classDef infra fill:#8250df,stroke:#4c2889,color:#fff;
    classDef cliente fill:#ddf4ff,stroke:#0969da,color:#000;
    classDef externo fill:#eeeeee,stroke:#666,color:#000;
    class cuentas,correo,prov,viajes,compartir,comu,analitica servicio;
    class gw infra;
    class web,movil cliente;
    class idp,ec,pv1,pv2,ag,rs,datos externo;
```

### 6.2 Vista de componentes y conectores: flujo de eventos
Muestra qué eventos publica cada servicio y quién los consume. Viajes aparece dos veces porque publica y consume eventos.

```mermaid
flowchart LR
    correo["Correo"]
    prov["Proveedores"]
    viajesP["Viajes"]

    kafka[["Broker de eventos<br/>(Kafka)"]]

    viajesC["Viajes"]
    compartir["Compartir"]
    comu["Comunicaciones"]
    analitica["Analítica"]

    correo -.->|"ReservaDetectada"| kafka
    prov -.->|"ReservaActualizada<br/>ReservaCancelada"| kafka
    viajesP -.->|"ViajeActualizado"| kafka

    kafka -.->|"ReservaDetectada<br/>ReservaActualizada<br/>ReservaCancelada"| viajesC
    kafka -.->|"ViajeActualizado"| compartir
    kafka -.->|"ViajeActualizado"| comu
    kafka -.->|"todos los eventos"| analitica

    classDef servicio fill:#1f6feb,stroke:#0b3d91,color:#fff;
    classDef infra fill:#8250df,stroke:#4c2889,color:#fff;
    class correo,prov,viajesP,viajesC,compartir,comu,analitica servicio;
    class kafka infra;
```

**Leyenda (ambas vistas):** azul = microservicios de Trotamundos; violeta = infraestructura (gateway y broker); celeste = clientes; gris = sistemas y componentes externos. Línea continua = petición síncrona (request-response); línea punteada = evento asíncrono (publicación-suscripción). Cada microservicio tiene su propia base de datos, que no se dibuja para simplificar.

**Ejemplo de recorrido:** una aerolínea cambia el horario de un vuelo → notifica al API Gateway (webhook) → Proveedores publica `ReservaActualizada` → Viajes actualiza la reserva y publica `ViajeActualizado` → Comunicaciones avisa al usuario y Analítica registra el cambio. El viajero ve la reserva actualizada la próxima vez que consulta su panel (RE-1).

### 6.3 Decisiones registradas
| ADR | Decisión |
|-----|----------|
| [[ADR 001 Microservicios de grano grueso]] | Estilo general del backend |
| [[ADR 002 Comunicación híbrida]] | Comunicación entre servicios |
| [[ADR 003 API Gateway]] | Punto de entrada |
| [[ADR 004 Apache Kafka como broker de eventos]] | Tecnología del broker |


## Paso 7: Analizar el diseño y revisar el objetivo

### 7.1 ¿Se cumplió el objetivo?
**Sí.** El sistema quedó estructurado en 7 microservicios de grano grueso, con un API Gateway como único punto de entrada y comunicación híbrida (REST y eventos sobre Kafka). Todas las interacciones del diagrama de contexto tienen un elemento responsable (sección 5.7). IA-1 queda **completamente resuelta**.

### 7.2 Análisis de los drivers principales
| Driver | Cómo lo soporta la estructura | Qué falta |
|--------|-------------------------------|-----------|
| RE-2 (correo en ≤ 5 min) | El servicio Correo escala de forma independiente y publica las reservas como eventos, sin competir con la atención de los viajeros. | Estrategia para revisar ~7,5 M de buzones dentro de los límites de los proveedores de correo (Iteración 3). |
| ES-1 (picos de 10x) | Los servicios escalan por separado; el broker encola la ola de actualizaciones. | Escalado automático y priorización de funciones críticas (Iteración 3). |
| DI-2 (caída de una región) | Los servicios son contenedores independientes, desplegables en cualquier región. | Despliegue multirregión y replicación de datos (Iteración 3, IA-10). |

### 7.3 Riesgos identificados
| ID | Riesgo | Se trata en |
|----|--------|-------------|
| RI-1 | Si el servicio Correo revisa los buzones consultándolos periódicamente, **podría** superar los límites de uso de Gmail y Outlook y no cumplir RE-2. | Iteración 3 |
| RI-2 | El API Gateway es un punto único de entrada; si falla, **podría** dejar todo el sistema inaccesible (DI-1, DI-2). | Iteración 3 |
| RI-3 | 7 servicios más Kafka son mucha infraestructura para el plazo; **podría** impedir terminar el prototipo (R-4). | Alcance del prototipo: implementar solo 2 o 3 servicios. |
| RI-4 | Con consistencia eventual, un cambio tarda en verse en todos los servicios; el panel **podría** mostrar datos desactualizados por unos segundos. | Aceptado: está dentro del margen de 5 minutos de RE-1 y RE-2. |

### 7.4 Design Kanban al final de la Iteración 1
| Not yet addressed | Partially addressed | Completely addressed |
|-------------------|---------------------|----------------------|
| RE-3, DI-2, US-3<br>IA-2, IA-3, IA-8, IA-9, IA-10 | RF-01, RF-02, RF-03, RF-04, RF-08, RF-09, RF-12, RF-13<br>RE-1, RE-2, ES-1, DI-1, IN-1, SE-1, SE-2, EV-1<br>R-1, R-2, R-3, R-4<br>IA-4, IA-5, IA-6, IA-7 | IA-1 |

**Movimientos principales:**
- **IA-1 → Completely:** la estructura general quedó definida.
- **Requerimientos Must → Partially:** cada uno tiene un servicio responsable, pero falta su diseño interno (Iteración 2).
- **RE-1, RE-2, ES-1, DI-1 → Partially:** la estructura los hace posibles (servicios independientes y eventos), pero faltan las tácticas específicas.
- **SE-1, SE-2 → Partially:** gateway, proveedor de identidad, red privada y TLS; falta el cifrado de datos almacenados y el control de acceso por itinerario.
- **IA-7 → Partially:** el chatbot puede sumarse como un servicio nuevo, pero se confirma recién al diseñarlo en la 2da entrega.
- **Nuevas inquietudes:** IA-8, IA-9 e IA-10 surgieron durante esta iteración.

### 7.5 Próxima iteración
La **Iteración 2** se enfoca en la funcionalidad primaria: el modelo de dominio (Viaje, Reserva, etc.), el diseño interno de los servicios y la elección del lenguaje y framework del backend (IA-8).