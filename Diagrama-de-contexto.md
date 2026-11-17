# 3. Diagrama de contexto

El diagrama muestra a Trotamundos como una caja cerrada y su relación con los actores externos. La estructura interna del sistema se define durante las iteraciones de ADD.

```mermaid
flowchart LR
    viajero["Viajero<br/>(web y móvil)<br/>«persona»"]
    invitado["Persona con quien<br/>se comparte un itinerario<br/>«persona»"]
    datos["Equipo de datos<br/>«persona»"]

    sys["TROTAMUNDOS<br/>Panel de gestión de viajes"]

    correo["Proveedores de correo<br/>(Gmail, Outlook)<br/>«sistema externo»"]
    proveedores["APIs de proveedores de viaje<br/>(aerolíneas, hoteles, rentadoras)<br/>«sistema externo»"]
    agencia["Agencia de viajes preferida<br/>«sistema externo»"]
    redes["Redes sociales<br/>«sistema externo»"]
    llm["Proveedor de modelos de lenguaje (LLM)<br/>«sistema externo»"]

    viajero -- "consulta y gestiona sus viajes,<br/>vincula su correo, comparte itinerarios,<br/>conversa con el asistente" --> sys
    invitado -- "ve los itinerarios<br/>compartidos con él" --> sys
    datos -- "ejecuta consultas analíticas<br/>sobre datos anonimizados" --> sys

    sys -- "lee correos de viaje<br/>(OAuth, solo lectura)" --> correo
    sys -- "consulta reservas" --> proveedores
    proveedores -- "notifica actualizaciones<br/>y cancelaciones" --> sys
    sys -- "deriva casos del viajero" --> agencia
    sys -- "publica itinerarios" --> redes
    sys -- "envía consultas del asistente<br/>(sin credenciales)" --> llm

    classDef sistema fill:#1f6feb,stroke:#0b3d91,color:#fff,font-weight:bold;
    classDef persona fill:#ddf4ff,stroke:#0969da,color:#000;
    classDef externo fill:#eeeeee,stroke:#666,color:#000;
    class sys sistema;
    class viajero,invitado,datos persona;
    class correo,proveedores,agencia,redes,llm externo;
```

**Leyenda:** la caja azul es el sistema que se diseña. Las cajas celestes son personas. Las cajas grises son sistemas externos, que no se diseñan ni se controlan. Cada flecha apunta desde quien inicia la interacción.

## Actores externos
| Actor | Tipo | Qué intercambia con Trotamundos | Relacionado con |
|-------|------|----------------------------------|-----------------|
| Viajero | Persona | Consulta su panel de viajes, carga reservas a mano, vincula su correo, configura whitelists, comparte itinerarios. | Requerimientos funcionales principales; rendimiento y usabilidad |
| Persona con quien se comparte | Persona | Accede solo a los itinerarios que le compartieron. | Seguridad y privacidad |
| Equipo de datos | Persona | Ejecuta consultas analíticas sobre tendencias, destinos y cancelaciones. | Analítica de datos |
| Proveedores de correo | Sistema externo | Trotamundos lee los correos de viaje del usuario con acceso autorizado. | Procesamiento de correo; R-2; interoperabilidad |
| APIs de proveedores de viaje | Sistema externo | Trotamundos obtiene detalles de reservas; los proveedores informan actualizaciones y cancelaciones. | Integración con terceros; R-1; rendimiento (≤ 5 min) |
| Agencia de viajes preferida | Sistema externo | Recibe los casos del viajero para resolver problemas. | Resolución de problemas; S-5 |
| Redes sociales | Sistema externo | Reciben itinerarios que el viajero decide publicar. | Interoperabilidad |
| Proveedor de modelos de lenguaje (LLM) | Sistema externo | Recibe las consultas del asistente virtual, con solo los datos necesarios para responder, y devuelve la respuesta generada. *Agregado en la 2da entrega.* | [[Análisis del chatbot]]; S-16; R-5; SE-6 |