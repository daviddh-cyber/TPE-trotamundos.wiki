# 2. Alcance

## 2.1 Dentro del alcance
- Registro e inicio de sesión de usuarios.
- Vinculación de cuentas de correo y escaneo de correos de viaje.
- Filtros y listas de remitentes seguros (whitelists).
- Integración con APIs de aerolíneas, hoteles y rentadoras (detalles, actualizaciones, cancelaciones).
- Alta, modificación y baja manual de reservas.
- Agrupación de reservas por viaje y archivado automático de viajes finalizados.
- Presentación en el panel de las actualizaciones de viaje (cambios de horario, cancelaciones, etc.) informadas por fuentes externas.
- Compartir itinerarios con personas designadas y en redes sociales.
- Derivación de problemas a la agencia de viajes preferida.
- Recolección de datos para analítica.
- Clientes web y móvil.

## 2.2 Fuera del alcance
- **Comprar o reservar** viajes desde Trotamundos: el sistema solo organiza reservas existentes.
- **Procesar pagos.**
- **Las herramientas de análisis del equipo de datos:** Trotamundos les provee los datos, pero no construye los tableros ni los modelos.
- **Trenes y autobuses en esta versión.** El enunciado los menciona en la descripción general, pero en el requisito de evolucionabilidad los presenta como una "integración futura". El equipo interpreta que la primera versión cubre vuelos, hoteles y autos, y que la arquitectura debe permitir sumar nuevos medios de transporte sin rediseñarla.
- **Módulo avanzado (recomendador o chatbot):** se definió en la 2da entrega. Se eligió el asistente virtual (chatbot), con su propio alcance en [[Análisis del chatbot]].

## 2.3 Restricciones
| ID | Restricción | Origen |
|----|-------------|--------|
| R-1 | La integración con proveedores de viaje debe hacerse mediante APIs estándar. | Enunciado |
| R-2 | El acceso al correo se realiza solo mediante la autorización que ofrece cada proveedor (OAuth 2.0). Trotamundos nunca almacena contraseñas de correo. | Enunciado (seguridad) y políticas de los proveedores de correo |
| R-3 | Las interfaces del sistema se definen como contratos (specs) antes de implementarlas. | Cátedra (Spec-driven development) |
| R-4 | El prototipo debe estar terminado dentro del cronograma de la cursada, con un equipo de 2 personas. | Cátedra |

> La operación multirregión y la internacionalización se tratan como atributos de calidad, no como restricciones.

## 2.4 Supuestos
Donde el enunciado no da información, el equipo asume lo siguiente:

| ID | Supuesto |
|----|----------|
| S-1 | Proveedores de correo soportados inicialmente: Gmail y Outlook, con acceso de solo lectura. |
| S-2 | Solo se procesan los correos que vienen de remitentes de viaje reconocidos o de la whitelist del usuario. El resto se descarta sin almacenarse. |
| S-3 | Los proveedores de viaje informan las actualizaciones por API, ya sea notificando ellos (webhooks) o consultadas periódicamente por Trotamundos. |
| S-4 | Clientes: navegador web y apps móviles nativas (iOS y Android), que permiten usar capacidades del dispositivo como el GPS. |
| S-5 | La agencia preferida ofrece un canal para recibir los casos (API o correo). |
| S-6 | El equipo de datos trabaja sobre datos anonimizados. |