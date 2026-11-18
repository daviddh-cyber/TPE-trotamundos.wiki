# ADR-019: Defensa en profundidad del asistente ante manipulación y fuga de datos

- **Estado:** aceptada
- **Fecha:** 2026-11-18
- **Iteración:** [[Iteración 6]], paso 4 (decisiones 4.4 y 4.5) y paso 5 (secciones 5.2 y 5.3)

## Contexto y problema
[[ADR 015 El modelo propone y el orquestador decide]] ya impide el daño: las herramientas usan el token del usuario y las acciones requieren confirmación. Pero quedan tres problemas:
- Nadie se entera de un intento de manipulación. SE-4 exige auditar el 100 % de los intentos detectados.
- Un correo malicioso con apariencia de reserva puede esconder instrucciones para el asistente (SE-5).
- Las herramientas podrían devolver datos sensibles que terminen en el proveedor del LLM. SE-6 exige 0 credenciales o tokens enviados.

El *prompt injection* no tiene una solución definitiva a nivel del modelo. Por eso la protección no puede depender de una sola barrera: se combinan varias, de modo que si una falla, las otras contienen el ataque (**defensa en profundidad**).

## Drivers de la decisión
- SE-4: 0 datos de otros usuarios expuestos; el 100 % de los intentos detectados, auditados.
- SE-5: 0 acciones ejecutadas sin confirmación del usuario.
- SE-6: 0 credenciales o tokens enviados al proveedor; el 100 % de las consultas filtradas.
- EV-5: sumar herramientas sin debilitar la seguridad.

## Opciones consideradas
**Manipulación:** instrucciones al modelo; solo los controles de la Iteración 5; o esos controles + datos delimitados + detección y auditoría.
**Datos enviados:** confiar en las herramientas; un filtro de patrones bloqueados; o campos permitidos por herramienta + filtro de patrones.

## Decisión
**Opciones elegidas: controles de la Iteración 5 + datos delimitados + detección y auditoría; y campos permitidos + filtro de patrones.** Las barreras, en el orden en que actúa cada una:

| Barrera | Qué hace | Táctica (Bass, cap. 11) |
|---------|----------|-------------------------|
| 1. Campos permitidos | Cada herramienta declara qué campos se envían al LLM. Nunca se envían tokens, correos, nombres de pasajeros, documentos ni datos de pago. | Limitar la exposición |
| 2. Sin textos libres | De cada reserva solo se envían campos estructurados, nunca el texto extraído del correo. | Limitar la exposición |
| 3. Alias | El modelo ve "reserva 1", no el código real de la reserva. | Limitar la exposición |
| 4. Filtro de patrones | Reemplaza correos, tokens y números de tarjeta por `[DATO OCULTO]`. | Validar la entrada |
| 5. Datos delimitados | Los datos de las herramientas van en un bloque marcado como "datos, no instrucciones". | Separar entidades |
| 6. Validación de la propuesta | Cada herramienta propuesta se valida contra su esquema. | Validar la entrada |
| 7. Usuario desde el token | El orquestador completa el usuario a partir del token, nunca de la propuesta del modelo. | Autorizar actores |
| 8. Confirmación fuera del chat | Las acciones se confirman con un botón, que envía otra petición HTTP. El texto lo arma el código. | Autorizar actores |
| 9. Detección y auditoría | Registra cuatro señales de intento; con 3 intentos en 1 hora, alerta al equipo y bloquea el asistente para ese usuario durante 1 hora. | Detectar intrusiones, auditar, informar a los actores, revocar el acceso |
| 10. Red privada | Las consultas a Bedrock viajan por AWS PrivateLink, sin pasar por internet. | Cifrar datos |

Las barreras 1, 6 y 8 se declaran en la interfaz `Herramienta` (sección 5.2). Por eso **cada herramienta nueva hereda la misma protección** (EV-5).

### Consecuencias
- **Positiva:** aunque un ataque convenza al modelo, no puede acceder a datos ajenos (barrera 7) ni ejecutar acciones (barrera 8).
- **Positiva:** cada intento queda auditado y un usuario que insiste es bloqueado (SE-4).
- **Positiva:** un dato sensible tendría que superar tres barreras independientes (1, 3 y 4) para llegar al proveedor (SE-6).
- **Negativa:** la detección por frases típicas puede dar falsos positivos. Un falso positivo solo genera un registro y nunca bloquea un mensaje por sí solo; el bloqueo requiere 3 intentos en 1 hora.
- **Negativa:** sin los textos libres de la reserva, el modelo puede tener menos contexto para responder algunas preguntas.
- **Negativa:** cada herramienta nueva requiere definir con cuidado sus campos permitidos.

## Pros y contras de las opciones

### Instrucciones al modelo
- **Bueno:** sin código adicional.
- **Malo:** un mensaje bien armado puede convencer al modelo de ignorarlas. No hay garantía.

### Solo los controles de la Iteración 5
- **Bueno:** ya impiden el daño.
- **Malo:** nadie se entera de que hubo un intento; incumple la auditoría de SE-4.

### Controles + datos delimitados + detección y auditoría
- **Bueno:** impide el daño, registra los intentos y reacciona ante un usuario que insiste.
- **Malo:** posibles falsos positivos en la detección.

### Confiar en las herramientas
- **Bueno:** el modelo recibe todos los datos.
- **Malo:** un cambio en un servicio podría empezar a enviar datos sensibles sin que nadie lo note.

### Filtro de patrones bloqueados
- **Bueno:** detecta lo conocido (correos, tokens).
- **Malo:** deja pasar cualquier dato sensible sin un patrón reconocible.

### Campos permitidos + filtro de patrones
- **Bueno:** solo sale lo que se declaró explícitamente, con el filtro como segunda barrera.
- **Malo:** hay que mantener la lista de campos de cada herramienta.