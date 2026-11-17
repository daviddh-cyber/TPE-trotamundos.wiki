# 6. Drivers arquitectónicos

Los drivers son las entradas del proceso ADD y se mantienen **inmutables** durante las iteraciones. Se identifican siguiendo *Software Architecture in Practice* (Bass et al., 4ta ed., caps. 19 y 20): propósito del diseño, funcionalidad primaria, escenarios de atributos de calidad priorizados, restricciones e inquietudes arquitectónicas.

## 6.1 Árbol de utilidad

Cada escenario se prioriza con el par **(Valor de negocio, Riesgo técnico)**, en escala Alta / Media / Baja:
- **Valor de negocio:** cuánto afecta a los objetivos de negocio (OB-1 a OB-5) si el escenario no se cumple.
- **Riesgo técnico:** qué tan difícil o incierto es lograrlo con la arquitectura.

```mermaid
flowchart LR
    U((Utilidad))

    U --> RE[Rendimiento]
    U --> ES[Escalabilidad]
    U --> DI[Disponibilidad]
    U --> IN[Interoperabilidad]
    U --> SE[Seguridad]
    U --> EV[Evolucionabilidad]
    U --> US[Usabilidad]

    RE --> REa[Frescura de los datos]
    RE --> REb[Tiempo de respuesta]
    RE --> REc[Aislamiento de cargas]
    REa --> RE1["RE-1 Actualización de proveedor ≤ 5 min<br/>(A, M)"]
    REa --> RE2["RE-2 Reserva por correo ≤ 5 min<br/>(A, A)"]
    REb --> RE3["RE-3 Panel web p95 ≤ 800 ms<br/>(A, M)"]
    REb --> RE4["RE-4 FCP móvil < 1,4 s<br/>(M, M)"]
    REc --> RE5["RE-5 Analítica sin afectar a viajeros<br/>(M, M)"]

    ES --> ESa[Picos de carga]
    ES --> ESb[Crecimiento]
    ESa --> ES1["ES-1 Disrupción masiva 10x<br/>(A, A)"]
    ESb --> ES2["ES-2 De 15 M a 30 M de cuentas<br/>(M, M)"]

    DI --> DIa[Fallas internas]
    DI --> DIb[Fallas externas]
    DIa --> DI1["DI-1 Falla de una instancia<br/>(A, M)"]
    DIa --> DI2["DI-2 Caída de una región ≤ 2 min<br/>(A, A)"]
    DIb --> DI3["DI-3 Proveedor sin respuesta<br/>(M, B)"]

    IN --> INa[Proveedores de viaje]
    IN --> INb[Proveedores de correo]
    INa --> IN1["IN-1 Nuevo proveedor ≤ 5 días-persona<br/>(A, M)"]
    INa --> IN2["IN-2 Cambio en la API de un proveedor<br/>(M, B)"]
    INb --> IN3["IN-3 Nuevo proveedor de correo<br/>(M, B)"]

    SE --> SEa[Confidencialidad de itinerarios]
    SE --> SEb[Protección del correo y datos personales]
    SEa --> SE1["SE-1 Acceso no autorizado bloqueado<br/>(A, M)"]
    SEb --> SE2["SE-2 Datos robados ilegibles<br/>(A, M)"]
    SEb --> SE3["SE-3 Desvinculación del correo ≤ 1 min<br/>(M, B)"]

    EV --> EVa[Nuevas capacidades]
    EV --> EVb[Trazabilidad]
    EVa --> EV1["EV-1 Nuevo medio de transporte<br/>(A, M)"]
    EVa --> EV3["EV-3 Nuevo idioma o región<br/>(M, B)"]
    EVb --> EV2["EV-2 Trazabilidad ADR-spec-código<br/>(M, B)"]

    US --> USa[Experiencia móvil]
    US --> USb[Incorporación de usuarios]
    US --> USc[Uso global]
    USa --> US1["US-1 Llegada al aeropuerto con GPS<br/>(M, B)"]
    USb --> US2["US-2 Primera vinculación del correo<br/>(A, B)"]
    USc --> US3["US-3 Usuario en otra región<br/>(A, M)"]

    classDef aa fill:#cf222e,stroke:#82071e,color:#fff,font-weight:bold;
    classDef am fill:#fff8c5,stroke:#9a6700,color:#000;
    class RE2,ES1,DI2 aa;
    class RE1,RE3,DI1,IN1,SE1,SE2,EV1,US3 am;
```

**Leyenda:** en rojo, los escenarios (A, A); en amarillo, los (A, M); el resto, sin color.

## 6.2 Justificación de las prioridades
| ID | Escenario | Valor | Riesgo | Justificación |
|----|-----------|-------|--------|---------------|
| RE-1 | Actualización de proveedor ≤ 5 min | A | M | Valor: tener los datos al día es la propuesta central (OB-1). Riesgo: los proveedores son heterogéneos, pero recibir notificaciones o consultar periódicamente son técnicas conocidas. |
| RE-2 | Reserva por correo ≤ 5 min | A | A | Valor: es la principal vía de carga automática (OB-1). Riesgo: hay que revisar ~7,5 M de buzones (S-10) con la frecuencia suficiente para cumplir los 5 minutos, respetando los límites de uso de los proveedores de correo. |
| RE-3 | Panel web p95 ≤ 800 ms | A | M | Valor: es la experiencia diaria del viajero. Riesgo: alcanzable con técnicas conocidas (caché, réplicas de lectura). |
| RE-4 | FCP móvil < 1,4 s | M | M | Valor: importante, pero depende en buena parte del cliente móvil. Riesgo: requiere respuestas livianas y adaptadas al móvil. |
| RE-5 | Analítica sin afectar a viajeros | M | M | Valor: habilita la monetización (OB-3), pero no afecta directamente al viajero. Riesgo: si la analítica comparte datos con la operación, la degrada; separarla es un patrón conocido. |
| ES-1 | Disrupción masiva 10x | A | A | Valor: es justo cuando el viajero más necesita la app; fallar ahí destruye la confianza. Riesgo: combina escalado automático rápido, una ola simultánea de actualizaciones y la priorización de funciones críticas. |
| ES-2 | De 15 M a 30 M de cuentas | M | M | Valor: crecimiento futuro, no inmediato. Riesgo: depende de poder particionar los datos. |
| DI-1 | Falla de una instancia | A | M | Valor: necesario para el 99,99 %. Riesgo: la redundancia es una táctica conocida. |
| DI-2 | Caída de una región ≤ 2 min | A | A | Valor: uso global con un presupuesto de solo 5 min/mes. Riesgo: operar en varias regiones con datos replicados y conmutación rápida es de lo más complejo del sistema. |
| DI-3 | Proveedor sin respuesta | M | B | Valor: afecta solo los datos de un proveedor. Riesgo: tácticas conocidas (cortar llamadas, reintentar). |
| IN-1 | Nuevo proveedor ≤ 5 días-persona | A | M | Valor: cuantos más proveedores, más valor tiene el producto. Riesgo: requiere un modelo de reserva común que sirva para todos. |
| IN-2 | Cambio en la API de un proveedor | M | B | Valor: frecuente, pero acotado. Riesgo: bajo si cada proveedor está aislado en su adaptador. |
| IN-3 | Nuevo proveedor de correo | M | B | Valor: amplía la base de usuarios. Riesgo: bajo si la extracción de reservas es independiente del proveedor. |
| SE-1 | Acceso no autorizado bloqueado | A | M | Valor: requisito explícito de privacidad (OB-5). Riesgo: control de acceso por recurso, conocido. |
| SE-2 | Datos robados ilegibles | A | M | Valor: los tokens de correo son lo más sensible; una filtración destruiría la confianza (OB-5). Riesgo: el cifrado y la gestión de claves son técnicas conocidas. |
| SE-3 | Desvinculación del correo ≤ 1 min | M | B | Valor: obligación de privacidad. Riesgo: bajo. |
| EV-1 | Nuevo medio de transporte | A | M | Valor: pedido explícito del enunciado (OB-4). Riesgo: depende de que el modelo de reservas sea extensible. |
| EV-2 | Trazabilidad ADR-spec-código | M | B | Valor: pedido explícito del enunciado; facilita evaluaciones futuras. Riesgo: es disciplina de documentación, no un desafío técnico. |
| EV-3 | Nuevo idioma o región | M | B | Valor: expansión internacional. Riesgo: bajo con textos externalizados. |
| US-1 | Llegada al aeropuerto con GPS | M | B | Valor: mejora la experiencia, no es esencial. Riesgo: bajo, la capacidad la provee el dispositivo. |
| US-2 | Primera vinculación del correo | A | B | Valor: sin correo vinculado no hay carga automática ni retención (OB-1). Riesgo: lo resuelve el flujo de autorización del proveedor. |
| US-3 | Usuario en otra región | A | M | Valor: uso global (OB-2). Riesgo: comparte la solución con DI-2 (despliegue en varias regiones). |

**Resultado:** 3 escenarios (A, A), 8 escenarios (A, M) y 11 escenarios de prioridad menor.

## 6.3 Drivers para el ADD

### Propósito del diseño
Diseño de un sistema nuevo (*greenfield*) para una startup. El diseño debe permitir salir rápido al mercado y evolucionar sin rediseños grandes.

### Funcionalidad primaria
Los requerimientos **Must**: RF-01, RF-02, RF-03, RF-04, RF-08, RF-09, RF-12 y RF-13 (ver Requerimientos Funcionales).

### Escenarios de atributos de calidad
| Prioridad | Escenarios |
|-----------|------------|
| **Drivers principales (A, A)** | RE-2, ES-1, DI-2 |
| **Drivers secundarios (A, M)** | RE-1, RE-3, DI-1, IN-1, SE-1, SE-2, EV-1, US-3 |

Los demás escenarios se tienen en cuenta en el diseño, pero no guían las decisiones de las iteraciones.

### Restricciones
R-1 (APIs estándar), R-2 (acceso al correo solo con OAuth), R-3 (contratos definidos antes de implementar) y R-4 (plazo de la cursada). Ver página Alcance.

### Inquietudes arquitectónicas
| ID | Inquietud |
|----|-----------|
| IA-1 | Establecer la estructura general del sistema. |
| IA-2 | Observabilidad: poder medir en producción los escenarios de calidad (tiempos, errores, disponibilidad). |
| IA-3 | Manejo uniforme de errores y reintentos en la comunicación con sistemas externos. |
| IA-4 | Trazabilidad entre drivers, ADRs, specs y código (EV-2). |
| IA-5 | Aprovechar los conocimientos del equipo (Java, Go, JavaScript) para reducir el riesgo de construir el prototipo. |
| IA-6 | Evitar acumular deuda técnica no planificada: cada decisión se registra en un ADR con sus consecuencias. |
| IA-7 | Facilitar la incorporación del módulo avanzado (chatbot) en la 2da entrega, sin rediseñar lo existente. |


> **2da entrega:** se agregan la restricción R-5, las inquietudes IA-11 e IA-12 y los drivers del asistente virtual. Ver [[Análisis del chatbot]], secciones 6 y 7.