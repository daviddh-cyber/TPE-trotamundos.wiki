# ADR-016: Amazon Bedrock como proveedor del LLM, detrás de una interfaz propia

- **Estado:** aceptada
- **Fecha:** 2026-11-17
- **Iteración:** [[Iteración 5]], paso 4 (decisión 4.4) y paso 5 (sección 5.4)

## Contexto y problema
El asistente necesita un modelo de lenguaje de un proveedor externo (S-16). El proveedor no puede guardar los datos ni usarlos para entrenar (R-5), puede cambiar por costo o calidad (EV-4), puede fallar (DI-4) y cobra por cada consulta (IA-11). Hay que elegir el proveedor y cómo se integra.

## Drivers de la decisión
- R-5 y SE-6: privacidad de los datos enviados.
- EV-4: cambiar de proveedor en ≤ 3 días-persona.
- DI-4: seguir respondiendo si el proveedor falla.
- IA-11: medir y controlar el costo.

## Opciones consideradas
**Integración:** llamar directamente a la librería del proveedor desde el orquestador, o una interfaz propia (`ModeloLenguaje`) con un adaptador por proveedor.
**Proveedor:** la API directa de un fabricante de modelos, o Amazon Bedrock.

## Decisión
**Opción elegida: interfaz `ModeloLenguaje` + adaptadores, con Amazon Bedrock como proveedor.** Aplica el patrón de [[ADR 007 Capas y patrón Adaptador]]:
- `AdaptadorBedrock`: implementación de producción.
- `MotorReglas`: implementación sin LLM, que reconoce las consultas más comunes con palabras clave. Es el modo degradado (DI-4) y la implementación del prototipo (R-4).

Bedrock no guarda las consultas ni las usa para entrenar modelos (R-5), corre en la misma nube que el resto del sistema ([[ADR 010 Despliegue multirregión]]) y ofrece modelos de varios fabricantes.

### Consecuencias
- **Positiva:** cambiar de modelo dentro de Bedrock es una configuración; cambiar de proveedor es un adaptador nuevo (EV-4).
- **Positiva:** toda consulta pasa por un único punto, donde se filtran los datos sensibles (SE-6) y se mide el costo (IA-11).
- **Positiva:** si Bedrock falla, el asistente sigue respondiendo en modo degradado (DI-4).
- **Negativa:** cada modelo responde distinto: cambiar de modelo requiere volver a probar las conversaciones de referencia (IA-12).
- **Negativa:** dependencia adicional de AWS.

## Pros y contras de las opciones

### Librería del proveedor llamada directamente
- **Bueno:** menos código.
- **Malo:** el proveedor queda acoplado al orquestador; cambiarlo afecta al núcleo.

### Interfaz propia + adaptadores
- **Bueno:** aislamiento, un punto de control y modo degradado.
- **Malo:** una capa más que mantener.

### API directa de un fabricante
- **Bueno:** acceso inmediato a sus modelos más nuevos.
- **Malo:** las condiciones de privacidad dependen de cada fabricante; atado a un solo fabricante.

### Amazon Bedrock
- **Bueno:** privacidad compatible con R-5, misma nube y varios fabricantes.
- **Malo:** los modelos más nuevos pueden tardar en estar disponibles.