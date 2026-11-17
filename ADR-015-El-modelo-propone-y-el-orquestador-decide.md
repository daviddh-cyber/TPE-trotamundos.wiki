# ADR-015: El modelo de lenguaje propone y el orquestador decide

- **Estado:** aceptada
- **Fecha:** 2026-11-17
- **Iteración:** [[Iteración 5]], paso 4 (decisión 4.3)

## Contexto y problema
El asistente usa un modelo de lenguaje para entender los mensajes de los usuarios. Pero a un modelo se lo puede manipular con instrucciones escritas por un usuario malicioso, o escondidas en el contenido que lee, como un correo de reserva falso (*prompt injection*). No existe una forma de garantizar que el modelo siempre "obedezca" sus instrucciones. Hay que decidir cuánto control tiene el modelo sobre lo que hace el asistente.

## Drivers de la decisión
- SE-4: 0 datos de otros usuarios expuestos.
- SE-5: 0 acciones ejecutadas sin confirmación del usuario.
- SE-6, R-5: enviar al proveedor solo los datos necesarios.
- IA-11: controlar el costo de cada consulta.
- EV-5: sumar capacidades sin tocar el núcleo.

## Opciones consideradas
1. El modelo responde libremente, con todos los datos del usuario incluidos en la consulta
2. El modelo solo propone qué herramienta usar, y un orquestador escrito en código decide y ejecuta (*function calling*)

## Decisión
**Opción elegida: el modelo propone, el orquestador decide.** El modelo se trata como un componente **no confiable**, igual que la entrada de un usuario. El orquestador aplica reglas que el modelo no puede saltear:
1. **Solo existen las herramientas registradas;** el modelo no puede inventar operaciones.
2. **Las herramientas que modifican o comparten datos** (reprogramar, eliminar un duplicado, derivar a la agencia) quedan como acción pendiente hasta que el usuario las confirma (RF-28).
3. **Al modelo solo se le envían los datos que devuelve la herramienta usada,** filtrados por `FiltroDatosSensibles`.

### Consecuencias
- **Positiva:** un ataque de *prompt injection* puede, como mucho, hacer que el modelo proponga algo indebido; pero no puede ver datos ajenos ([[ADR 014 Servicio Asistente con herramientas]]) ni ejecutar nada sin confirmación (SE-4, SE-5).
- **Positiva:** se envían menos datos al proveedor (SE-6) y cada consulta es más corta y barata (IA-11).
- **Positiva:** una capacidad nueva es una herramienta nueva (EV-5).
- **Negativa:** el asistente solo puede hacer lo que permiten sus herramientas; las consultas fuera de ese conjunto se derivan.
- **Negativa:** pedir confirmación agrega un paso para el usuario en las acciones.

## Pros y contras de las opciones

### Respuesta libre
- **Bueno:** simple de construir; el modelo puede responder cualquier cosa.
- **Malo:** envía todos los datos al proveedor, y la seguridad depende de que el modelo no sea manipulado.

### El modelo propone, el orquestador decide
- **Bueno:** la seguridad vive en el código, no en las instrucciones al modelo.
- **Malo:** menos flexible; más pasos en las acciones.