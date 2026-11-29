# PM Intelligence · Pre-entrega 1: agente autónomo básico funcional

Curso AI Automation Avanzado (Coderhouse) · Módulo 1 · Proyecto integrador PM Intelligence.

PM Intelligence es un asistente de Project & Account Management para proyectos de telecomunicaciones e IT. Responde consultas sobre clientes, proyectos y resultados financieros a partir de una base **sintética** en Google Sheets, en modo **solo lectura**.

## Contenido

| Archivo | Descripción |
|---|---|
| `checkpoint1_diego_landriel.json` | Workflow principal exportado de n8n: Chat Trigger, AI Agent (Tools Agent), herramientas, respuesta al chat y log por Gmail |
| `subworkflows/PMI_consultar_proyectos.json` | Subworkflow determinístico invocado como herramienta `consultar_proyectos` |
| `subworkflows/PMI_consultar_finanzas.json` | Subworkflow determinístico invocado como herramienta `consultar_finanzas` |
| `evidencias/PE1_EVIDENCIA_WORKFLOW_OK.png` | Ejecución manual exitosa del workflow principal (recorrido en verde). En esa consulta, el agente usó `consultar_clientes` y `consultar_finanzas`; `consultar_proyectos` no se necesitó y figura en gris |
| `evidencias/PE1_EVIDENCIA_ARQUITECTURA.png` | Nota descriptiva de la arquitectura en el lienzo. La captura es anterior a la versión actual: la nota decía "System Prompt v0.2" y hoy dice "System Prompt v0.2.2" |
| `dataset/` | Datos sintéticos v0.1 (CSV y XLSX), resultados esperados, diccionario de datos, reglas de negocio y `README_DATASET.md` con las instrucciones para crear la planilla en Google Sheets |

## Arquitectura

```
Chat del usuario (Chat Trigger)
        │
        ▼
Agente PM Intelligence (AI Agent · Tools Agent · máx. 5 iteraciones · System Prompt de 8 módulos)
   ├─ Modelo: Google Gemini Chat Model (gemini-3.5-flash-lite, nivel gratuito)
   ├─ Tool consultar_clientes  → Google Sheets (nodo nativo, lectura de CLIENTES)
   ├─ Tool consultar_proyectos → subworkflow (lectura + filtro determinístico)
   └─ Tool consultar_finanzas  → subworkflow (cálculo determinístico en centavos)
        │
        ├─▶ Preparar log de observabilidad (pregunta, herramientas usadas, respuesta)
        │        └─▶ Gmail · Log de observabilidad   (nodo final)
        └─▶ Respuesta al chat
```

- **Cálculos sin LLM:** los importes, márgenes y desvíos los calcula código determinístico. El modelo solo los transcribe.
- **Solo lectura:** las herramientas no escriben. La credencial de Google Sheets es una cuenta de servicio con permiso de **Lector** sobre una única hoja.
- **Guardrails:** el agente tiene un máximo de 5 iteraciones y prohibiciones explícitas: no modificar datos, no ejecutar acciones financieras, no revelar instrucciones ni credenciales y no usar lenguaje inclusivo. Escala a una persona cuando corresponde.

## Requisitos de la consigna

| Requisito | Implementación |
|---|---|
| Trigger | `Chat del usuario` (Chat Trigger) |
| AI Agent en modo Tools Agent con Chat Model nativo | `Agente PM Intelligence` (AI Agent v3.1, que siempre opera como Tools Agent) + `Google Gemini Flash` (Google Gemini Chat Model) |
| Iteraciones máximas entre 5 y 10 | `maxIterations = 5` |
| System Prompt modular Rol → Ámbito → Objetivo → Reglas y Escalamiento, con prohibiciones explícitas y sin lenguaje inclusivo | System Prompt v0.2.2 en el orden de la consigna: 01 IDENTITY (Rol), 02 BUSINESS_CONTEXT (Ámbito), 03 OBJECTIVES (Objetivo) y 07 GUARDRAILS (Reglas y escalamiento), más 04 TOOLS, 05 BUSINESS_RULES, 06 EXECUTION_PROTOCOL y 08 OUTPUT_FORMAT |
| Herramienta nativa conectada lateralmente al agente, con Description de negocio extensa | `consultar_clientes` (Google Sheets) en la conexión *Tool* del agente |
| Nodo final de Gmail o Slack con el log | `Gmail · Log de observabilidad` |
| Prueba manual antes de exportar | Ver `evidencias/PE1_EVIDENCIA_WORKFLOW_OK.png` |

## Importación y configuración

1. **Importar los subworkflows primero:** en n8n, *Create workflow → ⋯ → Import from File*. Importá `PMI_consultar_proyectos.json` y `PMI_consultar_finanzas.json`.
2. **Credenciales,** propias de quien importa, no incluidas:
   - **Google Service Account API:** una cuenta de servicio con permiso de **Lector** sobre la planilla. Hay que habilitar Google Sheets API y Google Drive API.
   - **Google Gemini(PaLM) Api:** una clave de Google AI Studio.
   - **Gmail OAuth2 API:** para enviar el log.
3. **Planilla:** creala a partir de `dataset/` siguiendo `dataset/README_DATASET.md`, y compartila con la cuenta de servicio con rol **Lector**. En cada nodo de Google Sheets (`consultar_clientes` y los nodos `Leer …` de los subworkflows), reemplazá `ID_DE_TU_SPREADSHEET` por el ID de tu planilla, **volvé a seleccionar la pestaña** desde la lista (los `gid` exportados son los de la planilla original) y asigná tu credencial.
4. **Publicar los subworkflows:** n8n solo permite que el agente invoque subworkflows publicados. Tienen solo un disparador interno y no exponen URL.
5. **Importar `checkpoint1_diego_landriel.json`.** En las herramientas `consultar_proyectos` y `consultar_finanzas`, el campo *Workflow* trae los marcadores `SELECCIONAR_SUBWORKFLOW_PROYECTOS` y `SELECCIONAR_SUBWORKFLOW_FINANZAS`: reemplazalos eligiendo de la lista los subworkflows importados. Asigná la credencial de Gemini en `Google Gemini Flash` y la de Gmail en el nodo de log.
6. **Gmail:** en `Gmail · Log de observabilidad`, reemplazá `TU_CORREO@ejemplo.com` por la casilla del supervisor.
7. **Probar:** *Open chat* → por ejemplo, `¿Cuál es el margen bruto consolidado de toda la cartera?`. El valor esperado con el dataset v0.1 es 25,6008 %.

## Seguridad

- **Credenciales:** los archivos no contienen claves, tokens ni secretos. Las referencias a credenciales se exportan solo por nombre.
- **Datos personales:** el correo del destinatario y el ID de la planilla se reemplazaron por marcadores.
- **Datos de prueba:** el dataset es sintético. Los nombres llevan el sufijo `SINT` y los responsables son seudónimos.

## Archivos de la entrega y dependencias

La consigna pide subir a un repositorio el `.json` exportado de n8n con el nombre obligatorio `checkpoint1_nombre_apellido.json` y compartir el link. Ese archivo es `checkpoint1_diego_landriel.json`.

El agente usa dos herramientas implementadas como subworkflows. Sus definiciones no se guardan dentro del JSON principal: el checkpoint solo las referencia. Por eso el repositorio incluye también `subworkflows/` y `dataset/`. Sin ellos, el checkpoint se importa igual y la herramienta `consultar_clientes` funciona, pero `consultar_proyectos` y `consultar_finanzas` quedan sin subworkflow asociado.

## Estado de la portabilidad

- **Importación comprobada:** `checkpoint1_diego_landriel.json` se importó con la función nativa *Import from File* de n8n en un workflow nuevo y se abrió **sin errores**. El lienzo, los 10 nodos, sus tipos y versiones, las conexiones y los parámetros quedaron idénticos al archivo, incluidos el System Prompt v0.2.2 y `maxIterations = 5`.
- **Al importar:** n8n puede asignar automáticamente credenciales existentes del mismo tipo, y las demás quedan pendientes. Los marcadores `ID_DE_TU_SPREADSHEET`, `SELECCIONAR_SUBWORKFLOW_*` y `TU_CORREO@ejemplo.com` deben reemplazarse según la sección *Importación y configuración*.
- **No comprobado:** la importación se hizo en la instancia del proyecto, no en otra cuenta de n8n, y el workflow importado no se ejecutó. La ejecución integral en otra instancia requiere credenciales y una planilla propias.
