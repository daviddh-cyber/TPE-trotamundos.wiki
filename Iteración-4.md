# Iteración 4: Seguridad y privacidad

## Paso 2: Establecer el objetivo de la iteración

**Objetivo:** completar el diseño de seguridad y privacidad del sistema. Trotamundos procesa los correos y los datos personales de millones de usuarios: una filtración afectaría directamente la confianza en el producto (OB-5).

### Drivers que se atacan
| Driver | Qué exige |
|--------|-----------|
| **SE-1** | Bloquear y auditar el 100 % de los accesos de personas no designadas a un itinerario compartido. |
| **SE-2** | Que un atacante con una copia de la base no pueda leer ningún token de correo ni dato personal; poder revocar todos los tokens en ≤ 1 hora. |
| RF-01 | Registro e inicio de sesión de los usuarios. |
| IA-9 | Elegir la tecnología del API Gateway y del proveedor de identidad. |

### Riesgos que se resuelven
| Riesgo | Descripción |
|--------|-------------|
| RI-6 | Si se filtra la clave de un proveedor, alguien podría enviar actualizaciones falsas por webhook. |

### Drivers que se tienen presentes
| Driver | Qué exige |
|--------|-----------|
| SE-3 | Al desvincular un correo, dejar de acceder al buzón en ≤ 1 minuto. |
| RE-3 | Los controles de seguridad no deben superar el límite de 800 ms del panel. |