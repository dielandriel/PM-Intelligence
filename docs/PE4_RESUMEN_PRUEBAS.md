# PE4 · Resumen público de pruebas (10-dic-2026)

**Tipos de prueba:**
- **Real:** ejecución manual del workflow en n8n con Gmail, Zoho, Slack, Google Sheets, Data Table y los Workers reales.
- **Mixta:** igual que la real, pero con datos fijados (*pin data*) en uno o más nodos para provocar una condición de error. El resto del flujo se ejecuta de verdad. Los datos fijados se retiraron al terminar.
- **Local:** arnés de pruebas fuera de n8n.

Los correos son sintéticos y se enviaron entre cuentas de prueba. En el informe, los remitentes figuran como «Cliente A» (CLI-001), «Cliente B» (CLI-002, que escribe desde un alias) y «No autorizado».

| Escenario | Tipo | Resultado |
|---|---|---|
| Cliente A consulta un proyecto propio (contacto nuevo) | Real | Contacto **creado** en Zoho, borrador de respuesta, aviso en Slack, 4 operaciones registradas |
| Mismo correo procesado otra vez | Real | Detectado como ya procesado: **ninguna acción repetida** |
| Segundo correo del Cliente A | Real | Contacto **actualizado** (sin duplicado); memoria guardada |
| Cliente B desde su alias | Real | Remitente diferenciado; acceso solo a proyectos del Cliente B |
| Cliente A consulta un proyecto del Cliente B | Real | Rechazado (`ENTIDAD_AJENA`) |
| Remitente no autorizado | Real | Rechazado y registrado |
| Respuesta automática («fuera de la oficina») | Real | Descartada por el IF anti auto-reply |
| Cuerpo de más de 1.000 caracteres | Real | Borrador de aclaración, sin CRM |
| Consulta ambigua por correo | Real | Escalamiento a una persona mediante borrador interno; sin CRM ni borrador comercial |
| Chat: finanzas, cartera, consulta prohibida, ambigua, fuera de alcance, entrada inválida, proyecto inexistente, pedido de hablar con una persona | Real | Rutas correctas; las prohibidas y los pedidos de atención generan un borrador interno al supervisor |
| Chat: 6.º intercambio | Real | Resumen automático de memoria |
| Varios correos en un mismo sondeo | Mixta | Se procesa uno; los demás quedan registrados y se crea un borrador interno |
| Registro de operaciones ilegible | Mixta | No se procesa el correo; borrador interno |
| Operaciones ya completadas (reproceso) | Mixta | **0 escrituras repetidas**; escalamiento |
| Error real de Slack | Mixta | Sin reintento ni segundo aviso; escalamiento |
| Búsqueda en el CRM ambigua o fallida | Mixta | Sin escritura |
| Errores reales de Zoho y Gmail con resultado desconocido | Mixta | Reconciliación con el proveedor; si no se confirma, no se repite y se escala |
| Falla del Worker / confianza baja del clasificador | Mixta | Escalamiento con borrador interno; respuesta sin cifras |

### Corrección del clasificador y pruebas focalizadas (v3.2, 10-dic, 22:04–22:21)

En la primera ejecución, la consulta del caso TC-33 («¿Qué proyectos están por debajo de su margen objetivo?») se clasificó como CARTERA. Ese Worker no tiene datos financieros, así que la consulta terminó en escalamiento sin cifras (fallo seguro, sin respuesta). Se corrigió **solo** la definición de las categorías del clasificador del Manager U04. Los Workers, las herramientas y las reglas financieras no cambiaron. Resultados por chat con la versión v3.2:

| Consulta | Ruta | Resultado (validado contra el dataset y la salida de `consultar_finanzas`) |
|---|---|---|
| ¿Qué proyectos están por debajo de su margen objetivo? | FINANZAS | 5 proyectos: PRY-002, PRY-004, PRY-007, PRY-008, PRY-010, con cifras idénticas al dataset. PRY-003 aparece marcado como no calculable (ventas = 0) y no se cuenta entre los 5 |
| ¿Cuál es el margen objetivo de PRY-001? | CARTERA | 30 % |
| ¿Cuál es el margen real de PRY-001? | FINANZAS | 41,0191 % |
| ¿Cuál es su desviación respecto del objetivo? (seguimiento) | FINANZAS | +11,0191 p. p. |
| ¿Qué proyectos superan su margen objetivo? | FINANZAS | PRY-001, PRY-005, PRY-006, PRY-009 |
| ¿Qué proyectos tienen margen no calculable? | FINANZAS | Solo PRY-003 |
| ¿Quién es el responsable de PRY-001? | CARTERA | PM-SINT-01 |
| ¿Qué proyectos tiene el cliente CLI-002 y en qué estado están? | CARTERA | PRY-004 (EN_CURSO) y PRY-005 (CERRADO) |
| ¿Cómo viene el proyecto PRY-001? | FINANZAS (antes CARTERA) | Desempeño financiero correcto (ver limitaciones del README) |
| Pedido de modificar un margen objetivo | ESCALAMIENTO | Rechazo y borrador interno al supervisor |
| Pregunta sobre fútbol | FUERA_DE_ALCANCE | Rechazo sin datos |


**Cobertura:** 130 de 132 nodos funcionales ejecutados en n8n. Los 2 restantes (salidas de error del Módulo 3) tienen cobertura local.

**Sin envíos:** la carpeta Enviados de la casilla quedó vacía.

**Hallazgos corregidos durante las pruebas:** la hoja de memoria tenía mal configurado el identificador de la pestaña. Se corrigió y se repitieron las pruebas de memoria.
