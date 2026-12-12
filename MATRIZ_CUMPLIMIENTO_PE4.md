# Matriz de cumplimiento · Pre-entrega 4

Fuente: consigna de la Pre-entrega 4 en la plataforma de Coderhouse (relevada en ACAD-001 y verificada el 8 y el 10 de diciembre de 2026; revisada en U04-T002-R01 y U04-T003-R01).

| Requisito de la consigna | Cumplimiento | Evidencia |
|---|---|---|
| Repositorio público en GitHub con `checkpoint4_nombre_apellido.json` y `README.md` | Preparado; la publicación la hace el autor | `checkpoint4_diego_landriel.json`, `README.md` |
| El JSON se importa sin errores | Cumple: el archivo saneado se importó en n8n el 10-dic, con 140 nodos y 180 conexiones idénticos al original | Paquete de auditoría U04-T002 |
| Captura de Credentials con las 3 conexiones activas | Incluida | `evidencias/PE4_CREDENCIALES_N8N.png` (lista) y `evidencias/PE4_CONEXIONES_OAUTH2.png` (estado «conectada» de cada credencial) |
| 1. Tres conectores nativos por rol (CRM, correo, canal) | Cumple | Zoho CRM · Gmail · Slack |
| 2. OAuth2 con todas las conexiones en verde | Cumple | `evidencias/PE4_CONEXIONES_OAUTH2.png`: indicador verde «Account connected» / «Connected as» en Gmail, Zoho y Slack |
| 3. Scopes acotados (mínimo privilegio) | **Parcial** | Slack: solo `chat:write`. Gmail: `gmail.readonly` y `gmail.compose`; `gmail.compose` permite crear borradores **y también enviar**, así que la ausencia de envíos la garantiza la configuración del workflow, no la credencial. Zoho: permisos efectivos amplios. Limitaciones declaradas en el README |
| 4–5. IF anti auto-reply tras el trigger | Cumple | `IF anti auto-reply (¿respuesta automática?)` conectado directo al trigger (vista 1 de `evidencias/PE4_LIENZO_MANAGER_U04.png`); prueba real con «Respuesta automática». «RE:» y «FW:» no se excluyen en general (respuestas legítimas); justificación en el README |
| 6. Look up antes del Create (409) | Cumple | Look up → ¿Existe? → actualizar o crear → un único Create/Update (upsert por email) (vista 4 del lienzo); contacto creado y luego actualizado sin duplicados; búsqueda ambigua o fallida → sin escritura |
| 7. Create Draft (HITL), sin envío directo | Cumple | 0 operaciones de envío en el workflow (verificado con pruebas que también reconocen el valor por defecto de Gmail 2.2 y rechazan `send`, `reply` y `sendAndWait`); Enviados vacía. El permiso `gmail.compose` permitiría enviar: el control es del workflow |
| 8. Set de limpieza antes de Slack (400) | Cumple | `Slack · Set de limpieza del payload (evita 400)`; el Post Message toma el texto solo de ese Set (vista 5 del lienzo) |
| 9. Prueba de regresión manual en cada nodo | Cumple con limitación | 130/132 nodos en n8n; 2 salidas de error heredadas con cobertura local |
| Aplicado al proyecto propio, partiendo del Módulo 3 | Cumple | Manager con memoria y Workers del Módulo 3 + integraciones (vistas 2 y 3 del lienzo; `evidencias/PE4_HANDOFF.png`, reconstrucción visual de la ejecución 654) |
