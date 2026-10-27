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


## Paso 3: Elegir los elementos a refinar

| Elemento | Tipo de refinamiento | Justificación |
|----------|----------------------|---------------|
| **API Gateway** y **proveedor de identidad** | Mejora | Se eligen sus tecnologías (IA-9) y se completa el flujo de autenticación (RF-01). |
| Servicio **Compartir** | Descomposición | Concentra el control de acceso a los itinerarios compartidos (SE-1). No se refinó en la [[Iteración 2]] porque no tenía requerimientos Must. |
| Servicio **Correo** | Mejora | Guarda los tokens de acceso a los buzones, el dato más sensible del sistema (SE-2, SE-3). |
| **Bases de datos** de todos los servicios | Mejora | Deben resultar ilegibles para quien obtenga una copia (SE-2). |
| Servicio **Proveedores** (webhooks) | Mejora | La autenticación con una clave fija por proveedor es vulnerable si la clave se filtra (RI-6). |