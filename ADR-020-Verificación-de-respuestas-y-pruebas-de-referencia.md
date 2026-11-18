# ADR-020: Verificación de respuestas, pruebas de conversaciones de referencia y monitoreo de calidad

- **Estado:** aceptada
- **Fecha:** 2026-11-18
- **Iteración:** [[Iteración 6]], paso 4 (decisión 4.6) y paso 5 (secciones 5.1 y 5.3)

## Contexto y problema
Un modelo de lenguaje puede afirmar datos incorrectos con total seguridad, por ejemplo que un vuelo sale a horario cuando está demorado (*alucinación*, RI-8). Además, la calidad de las respuestas puede empeorar al cambiar de modelo o de instrucciones, y hoy no habría forma de detectarlo antes de que lo noten los usuarios (IA-12). EV-4 exige que, al cambiar de proveedor, las pruebas de conversaciones de referencia sigan pasando en al menos un 95 %, y US-5 exige que al menos el 70 % de las conversaciones termine sin derivar.

## Drivers de la decisión
- RI-8: datos incorrectos en las respuestas.
- IA-12: evaluar la calidad y detectar si empeora.
- US-5: al menos el 70 % de las conversaciones resueltas sin derivar.
- EV-4: pruebas de referencia ≥ 95 % al cambiar de proveedor.

## Opciones consideradas
1. Revisión manual de una muestra de conversaciones.
2. Verificar automáticamente cada respuesta contra los datos.
3. Verificación automática + pruebas de conversaciones de referencia + monitoreo en producción.

## Decisión
**Opción elegida: 3.** Tres mecanismos que actúan en momentos distintos:

| Momento | Mecanismo | Táctica (Bass) |
|---------|-----------|----------------|
| **En cada respuesta** | El `VerificadorRespuestas` compara las fechas, horarios, códigos y estados de cada oración con los datos de las herramientas. Si algo no coincide, se pide otra respuesta; si vuelve a fallar, se usa la plantilla del camino rápido ([[ADR 017 Camino rápido sin LLM]]). | Verificación de coherencia (cap. 4) |
| **Antes de cada despliegue** | ~200 conversaciones de referencia con servicios simulados (JUnit 5 + WireMock en GitHub Actions). Se compara la herramienta elegida, la confirmación y la aprobación del verificador, no el texto. Para desplegar: ≥ 95 % en general y 100 % en los casos de seguridad. | Abstraer las fuentes de datos, limitar el no determinismo (cap. 12) |
| **En producción** | Se miden la tasa de derivación, las consultas de estado resueltas en ≤ 2 mensajes y las valoraciones 👍/👎. Un cambio de modelo se activa primero para el 5 % de las conversaciones y se revierte si sus métricas empeoran. Las conversaciones derivadas o mal valoradas se anonimizan y se suman a las pruebas. | Monitoreo (cap. 4), escalar los despliegues y revertir (cap. 5), registrar y reproducir (cap. 12) |

Para no romper RE-6, la verificación se hace **oración por oración**: cada oración se muestra apenas se completa y pasa la verificación.

### Consecuencias
- **Positiva:** una respuesta con un dato de viaje incorrecto no llega al usuario (RI-8).
- **Positiva:** cambiar de modelo o de proveedor tiene un criterio objetivo de aceptación (EV-4, IA-12).
- **Positiva:** si la calidad empeora en producción, se detecta en días y se revierte sin redesplegar (US-5).
- **Negativa:** el verificador solo controla datos concretos (fechas, horarios, códigos, estados). No detecta una respuesta confusa o poco útil; eso lo miden las valoraciones y la tasa de derivación.
- **Negativa:** verificar oración por oración agrega unas décimas de segundo a la respuesta.
- **Negativa:** las ~200 conversaciones de referencia hay que escribirlas y mantenerlas.

## Pros y contras de las opciones

### 1. Revisión manual
- **Bueno:** detecta problemas de tono o de claridad que una regla automática no ve.
- **Malo:** detecta los problemas cuando los usuarios ya los vieron, y no escala.

### 2. Verificación automática
- **Bueno:** evita que lleguen al usuario respuestas con datos incorrectos.
- **Malo:** no mide si el asistente, en general, empeora; no sirve para evaluar un cambio de modelo.

### 3. Verificación + pruebas + monitoreo
- **Bueno:** cubre cada respuesta, cada despliegue y el uso real.
- **Malo:** es la opción con más trabajo de construcción y mantenimiento.