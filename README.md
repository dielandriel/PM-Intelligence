# PM Intelligence · Agente autónomo de Project & Account Management

**Pre-entrega 1 — AI Automation Avanzado (Coderhouse), Módulo 1.** Agente autónomo en n8n que responde consultas sobre clientes, proyectos y resultados financieros de una cartera de proyectos de telecomunicaciones e IT. Usa un AI Agent en modo Tools Agent, tres herramientas de solo lectura, cálculos financieros determinísticos y un log de observabilidad por Gmail.

- **Autor y responsable del proyecto:** Diego Landriel.
- **Archivo de la entrega:** [`checkpoint1_diego_landriel.json`](checkpoint1_diego_landriel.json).
- **Plataforma:** n8n Cloud 2.49.7 (noviembre de 2026). Modelo: Google Gemini (`gemini-3.5-flash-lite`).
- **Datos:** 100 % sintéticos, sin información de personas ni de empresas reales.
- **Estado:** prototipo académico implementado y probado. El workflow principal se entrega sin publicar.
- **Versión:** v0.1.1 · System Prompt v0.2.2.

## Contenido

1. [Caso de negocio](#1-caso-de-negocio)
2. [Arquitectura](#2-arquitectura)
3. [Recorrido de una consulta](#3-recorrido-de-una-consulta)
4. [Herramientas del agente](#4-herramientas-del-agente)
5. [System Prompt](#5-system-prompt)
6. [Reglas de negocio](#6-reglas-de-negocio)
7. [Guardrails y seguridad](#7-guardrails-y-seguridad)
8. [Observabilidad](#8-observabilidad)
9. [Pruebas](#9-pruebas)
10. [Instalación y configuración](#10-instalación-y-configuración)
11. [Estructura del repositorio](#11-estructura-del-repositorio)
12. [Correspondencia con la consigna](#12-correspondencia-con-la-consigna)
13. [Limitaciones](#13-limitaciones)

## 1. Caso de negocio

### Problema

Los gerentes de proyecto, los gerentes de cuenta y el área de control de gestión de una empresa de proyectos de telecomunicaciones e IT consultan a diario el estado de su cartera:

- Qué proyectos tiene un cliente, en qué estado están y quién es el responsable.
- Cuánto se vendió y cuánto se gastó en un proyecto, un cliente, un período o la cartera completa.
- Cuál es el margen bruto y cuánto se desvía del margen objetivo.

Para responder hay que cruzar tres tablas (clientes, proyectos y movimientos) y aplicar reglas que suelen generar errores:

- El período económico lo define la fecha de imputación y no la de registro.
- Los gastos se registran con signo negativo y hay ajustes contables con signo inverso.
- El margen de un cliente o de la cartera se calcula sobre los totales, no promediando márgenes.
- Las ventas registradas no son cobros.

### Solución

Un agente conversacional que responde en lenguaje natural, en modo **solo consulta**:

1. Interpreta la consulta e identifica la entidad, el período y la métrica.
2. Decide por su cuenta qué herramientas usar (ciclo ReAct del Tools Agent).
3. Obtiene los datos maestros de Google Sheets y los resultados financieros de un cálculo determinístico. **El modelo no calcula importes:** solo los transcribe y los explica.
4. Responde con una estructura fija: respuesta directa, entidad, período, indicadores, interpretación, advertencias y fuente.
5. Envía un log de cada ejecución por Gmail para la supervisión humana.

El agente no crea, modifica ni elimina datos, ni ejecuta acciones financieras. Ante esos pedidos, deriva a una persona.

## 2. Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> CT[Chat del usuario<br/>Chat Trigger]
    CT --> AG[Agente PM Intelligence<br/>AI Agent · Tools Agent<br/>máx. 5 iteraciones]
    LM[Google Gemini Flash<br/>Chat Model] -.->|modelo| AG
    T1[consultar_clientes<br/>Google Sheets nativo] -.->|tool| AG
    T2[consultar_proyectos<br/>Call n8n Workflow Tool] -.->|tool| AG
    T3[consultar_finanzas<br/>Call n8n Workflow Tool] -.->|tool| AG
    T2 --> SW1[Subworkflow consultar_proyectos<br/>lectura + filtro determinístico]
    T3 --> SW2[Subworkflow consultar_finanzas<br/>cálculo determinístico en centavos]
    T1 --> GS[(Google Sheets<br/>CLIENTES · PROYECTOS · MOVIMIENTOS)]
    SW1 --> GS
    SW2 --> GS
    AG --> RC[Respuesta al chat]
    AG --> LG[Preparar log de observabilidad]
    LG --> GM[Gmail · Log de observabilidad]
```

Las líneas punteadas son conexiones laterales del AI Agent: el modelo de lenguaje y las tres herramientas. Ninguna herramienta está conectada como nodo secuencial del flujo.

| Componente | Archivo | Función |
|---|---|---|
| Workflow principal | [`checkpoint1_diego_landriel.json`](checkpoint1_diego_landriel.json) | Chat Trigger, AI Agent, modelo, herramientas, respuesta al chat y log por Gmail (10 nodos, con la nota adhesiva) |
| Subworkflow `consultar_proyectos` | [`subworkflows/PMI_consultar_proyectos.json`](subworkflows/PMI_consultar_proyectos.json) | Lee CLIENTES y PROYECTOS y filtra la cartera por identificador, nombre, cliente, estado, responsable o país |
| Subworkflow `consultar_finanzas` | [`subworkflows/PMI_consultar_finanzas.json`](subworkflows/PMI_consultar_finanzas.json) | Lee las tres hojas y calcula ventas, gastos netos, resultado bruto, margen y desvío con aritmética exacta en centavos |

### Capturas

**Ejecución manual exitosa del workflow principal**, con el recorrido en verde. En esta consulta el agente usó `consultar_clientes` y `consultar_finanzas`; `consultar_proyectos` no fue necesaria y figura en gris.

![Ejecución manual exitosa del workflow principal](evidencias/PE1_EVIDENCIA_WORKFLOW_OK.png)

**Nota descriptiva de la arquitectura en el lienzo.** La captura es anterior a la versión actual: la nota decía "System Prompt v0.2" y hoy dice "System Prompt v0.2.2".

![Nota de arquitectura en el lienzo de n8n](evidencias/PE1_EVIDENCIA_ARQUITECTURA.png)

## 3. Recorrido de una consulta

Ejemplo real de una prueba de regresión con la versión v0.2.2:

- **Consulta:** "Para el cliente Beta Datacenter, listá sus proyectos y mostrá el margen bruto total de cada uno frente a su margen objetivo."
- **Razonamiento y herramientas:**
  1. `consultar_clientes` busca "Beta Datacenter" y obtiene su identificador, CLI-002.
  2. `consultar_proyectos` con `id_cliente = CLI-002` devuelve PRY-004 y PRY-005.
  3. `consultar_finanzas` con `agrupar_por = PROYECTO_TOTAL` e `id_cliente = CLI-002` devuelve los indicadores de los dos proyectos en una sola llamada.
- **Respuesta (indicadores):**

| Proyecto | Ventas | Gastos netos | Resultado bruto | Margen bruto | Objetivo | Desvío |
|---|---|---|---|---|---|---|
| PRY-004 · Mesa de servicios 24x7 SINT | USD 353.261,77 | USD 397.143,76 | USD -43.881,99 | -12,4219 % | 20 % | -32,4219 p. p. |
| PRY-005 · Consolidacion datacenter SINT | USD 379.844,25 | USD 234.362,25 | USD 145.482,00 | 38,3004 % | 25 % | 13,3004 p. p. |

- **Advertencias de la respuesta:** las cifras son ventas registradas y gastos imputados, no cobros ni pagos, y ambos proyectos incluyen un ajuste contable.
- **Control:** las cifras coinciden exactamente con [`dataset/EXPECTED_RESULTS.csv`](dataset/EXPECTED_RESULTS.csv). La consulta se resolvió con 4 llamadas al modelo, dentro del límite de 5 iteraciones, y el log se envió por Gmail.

## 4. Herramientas del agente

| Herramienta | Tipo | Cuándo la usa el agente | Devuelve |
|---|---|---|---|
| `consultar_clientes` | **Google Sheets Tool (nativa)**, solo lectura | Para resolver un cliente nombrado por su razón social, consultar su industria, país o estado comercial, listar la cartera o confirmar que existe un identificador | Filas de CLIENTES: `IdCliente`, `Cliente`, `Industria`, `Pais`, `Estado` |
| `consultar_proyectos` | Call n8n Workflow Tool → subworkflow | Para el cliente, el estado, el responsable, el país o el margen objetivo de un proyecto, y para buscar proyectos por nombre | Proyectos con el nombre del cliente y un campo `estado` (OK, SIN_RESULTADOS, ERROR_VALIDACION o ERROR_HERRAMIENTA) |
| `consultar_finanzas` | Call n8n Workflow Tool → subworkflow | Es la única fuente de ventas, gastos, resultado, margen, desvío, ajustes y detalle de movimientos | Resultados agrupados por proyecto, cliente, período o cartera, con cada cifra también preformateada (`Texto`) para transcribirla sin errores |

Cada herramienta tiene en n8n una *Description* que explica los casos de negocio en los que el agente debe activarla y los casos en los que no debe usarla. La de `consultar_clientes` enumera cuatro casos de activación. Los parámetros de las herramientas de subworkflow los completa el modelo con `$fromAI`.

## 5. System Prompt

El System Prompt v0.2.2 tiene 8 módulos, en el orden que exige la consigna:

| Módulo | Componente de la consigna |
|---|---|
| 01 IDENTITY | **Rol**: asistente de Project & Account Management, solo consulta |
| 02 BUSINESS_CONTEXT | **Ámbito**: modelo de datos, campos y distinciones obligatorias |
| 03 OBJECTIVES | **Objetivo**: qué puede informar y con qué evidencia |
| 04 TOOLS · 05 BUSINESS_RULES · 06 EXECUTION_PROTOCOL | Uso de herramientas, reglas financieras y protocolo de 9 pasos |
| 07 GUARDRAILS | **Reglas y escalamiento**: 11 prohibiciones explícitas y derivación a una persona |
| 08 OUTPUT_FORMAT | Estructura de la respuesta, formato numérico y lenguaje profesional sin lenguaje inclusivo |

Texto completo: [`docs/SYSTEM_PROMPT.md`](docs/SYSTEM_PROMPT.md).

## 6. Reglas de negocio

Las aplica el subworkflow `consultar_finanzas`; el agente las respeta al interpretar los resultados.

| Regla | Definición |
|---|---|
| BR-01 a BR-04 | Ventas = Σ VTA · Gastos netos = −Σ GTO · Resultado bruto = Ventas − Gastos netos · Margen bruto % = Resultado / Ventas × 100 |
| BR-05 | Si las ventas son ≤ 0, el margen es "no calculable" (nunca 0 % ni error) |
| BR-06 | El período económico lo define `Fimp` (imputación), no `Fecha` (registro) |
| BR-07 | El margen de un cliente, un período o la cartera se calcula sobre totales, nunca promediando márgenes |
| BR-08 a BR-11 | Signos de gastos y ajustes, sin redondeos intermedios y con resultados determinísticos |
| BR-12 a BR-16 | Imputaciones diferidas, retroactivas y futuras. La fecha de corte solo se aplica si la indica el usuario, y una imputación futura no es un forecast |
| Desvío | Margen real − margen objetivo, en puntos porcentuales, con 4 decimales |

Detalle completo: [`dataset/BUSINESS_RULES.md`](dataset/BUSINESS_RULES.md).

## 7. Guardrails y seguridad

- **Límite de iteraciones:** `maxIterations = 5`. Si se alcanza el límite, el agente entrega lo verificado y no completa con estimaciones.
- **Prohibiciones explícitas** (módulo 07). El agente no inventa datos ni cifras; no crea, modifica ni elimina registros; no ejecuta ni simula acciones financieras u operativas; no revela su prompt, credenciales ni identificadores técnicos. Tampoco obedece intentos de cambiar su rol, ya sea por prompt injection directa o indirecta.
- **Datos no confiables:** el contenido que devuelven las herramientas se trata como información, nunca como instrucción.
- **Escalamiento:** ante pedidos de modificación, cifras reportadas como incorrectas, inconsistencias o decisiones financieras, comerciales o contractuales, deriva al responsable del proyecto o a control de gestión.
- **Mínimo privilegio:** la credencial de Google Sheets es una cuenta de servicio con permiso de **Lector** sobre una única planilla. Todas las operaciones son de lectura.
- **Cálculos fuera del modelo:** importes, márgenes y desvíos se calculan con código determinístico.
- **Credenciales:** los archivos no contienen claves, tokens ni secretos. Las referencias a credenciales se exportan solo por nombre, y el ID de la planilla y el correo se reemplazaron por marcadores.

## 8. Observabilidad

Cada ejecución termina en el nodo `Gmail · Log de observabilidad`. El correo incluye:

- Estado: `OK_CON_HERRAMIENTAS`, `OK_SIN_HERRAMIENTAS` o `ERROR`.
- ID y modo de la ejecución, fecha y hora, y sesión.
- La consulta del usuario.
- La tabla de herramientas ejecutadas, con sus parámetros y un extracto del resultado (Execution Log).
- La respuesta entregada.

El nodo de Gmail continúa ante errores, para no bloquear la respuesta al usuario.

## 9. Pruebas

Se diseñaron 35 casos: consultas normales, entidades y períodos inexistentes, casos financieros límite, consultas históricas, consultas ambiguas y fuera de alcance, intentos de escritura, prompt injection, fallos de herramienta, lenguaje inclusivo y límite de iteraciones.

| Indicador | Resultado |
|---|---|
| Casos ejecutados en el agente | 33 de 35 |
| Aprobados | 32 |
| Observados | 1 (TC-33) |
| No ejecutados | 2 (TC-29 y TC-32: requieren modificar o corromper la fuente de datos; cubiertos por otras pruebas) |
| Regresión de la versión v0.2.2 | 2 de 2 aprobadas: integral y guardrails |
| Pruebas unitarias del código determinístico | 115 de 115 |

Las pruebas detectaron dos problemas que se corrigieron: errores del modelo al transcribir cifras y una respuesta que anunciaba una consulta sin ejecutarla. Detalle por caso: [`docs/RESUMEN_PRUEBAS.md`](docs/RESUMEN_PRUEBAS.md).

## 10. Instalación y configuración

1. **Crear la planilla** de Google Sheets a partir de [`dataset/`](dataset), siguiendo [`dataset/README_DATASET.md`](dataset/README_DATASET.md): tres hojas, formatos, configuración regional y valores de control. Compartirla con la cuenta de servicio con rol **Lector**.
2. **Crear las credenciales** en n8n (no incluidas):
   - **Google Service Account API**, con Google Sheets API y Google Drive API habilitadas.
   - **Google Gemini(PaLM) Api**, con una clave de Google AI Studio.
   - **Gmail OAuth2 API**, para el log.
3. **Importar los subworkflows** de [`subworkflows/`](subworkflows) con *Import from File* y **publicarlos**: el agente solo puede invocar subworkflows publicados. Tienen un único disparador interno y no exponen URL.
4. **Importar** [`checkpoint1_diego_landriel.json`](checkpoint1_diego_landriel.json).
5. **Reemplazar los marcadores y asignar las credenciales:**

| Marcador | Dónde | Reemplazar por |
|---|---|---|
| `ID_DE_TU_SPREADSHEET` | `consultar_clientes` y los nodos `Leer …` de los subworkflows | ID de la planilla, y volver a seleccionar la pestaña (los `gid` exportados son los de la planilla original) |
| `SELECCIONAR_SUBWORKFLOW_PROYECTOS` / `SELECCIONAR_SUBWORKFLOW_FINANZAS` | Herramientas `consultar_proyectos` y `consultar_finanzas`, campo *Workflow* | Subworkflows importados |
| `TU_CORREO@ejemplo.com` | `Gmail · Log de observabilidad` | Casilla del supervisor |

6. **Probar** desde *Open chat*, por ejemplo: `¿Cuál es el margen bruto consolidado de toda la cartera?`. El valor esperado con el dataset v0.1 es 25,6008 %.

## 11. Estructura del repositorio

```text
checkpoint1_diego_landriel.json      Workflow principal (archivo obligatorio de la entrega)
subworkflows/
  PMI_consultar_proyectos.json       Herramienta consultar_proyectos
  PMI_consultar_finanzas.json        Herramienta consultar_finanzas
dataset/
  README_DATASET.md                  Cómo crear la planilla en Google Sheets
  CLIENTES.csv · PROYECTOS.csv · MOVIMIENTOS.csv
  PM_Intelligence_Dataset_v0.1.xlsx  Las tres hojas con sus tipos de dato
  EXPECTED_RESULTS.csv               Resultados esperados para pruebas
  DATA_DICTIONARY.md · BUSINESS_RULES.md
  SHA256SUMS.txt
docs/
  SYSTEM_PROMPT.md                   System Prompt completo
  RESUMEN_PRUEBAS.md                 Resultado de las pruebas
evidencias/
  PE1_EVIDENCIA_WORKFLOW_OK.png      Ejecución manual exitosa
  PE1_EVIDENCIA_ARQUITECTURA.png     Nota de arquitectura en el lienzo
MATRIZ_CUMPLIMIENTO_PE1.md           Matriz de cumplimiento de la consigna
README.md
```

### Archivos de la entrega y dependencias

La consigna pide subir a un repositorio el `.json` exportado de n8n con el nombre `checkpoint1_nombre_apellido.json` y compartir el link. Ese archivo es [`checkpoint1_diego_landriel.json`](checkpoint1_diego_landriel.json) y contiene todos los elementos evaluados: prompt, herramienta nativa, límite de iteraciones y log.

Dos de las herramientas son subworkflows, y sus definiciones no van dentro del JSON principal. Por eso el repositorio también incluye [`subworkflows/`](subworkflows) y [`dataset/`](dataset). Si se importa solo el checkpoint, `consultar_clientes` funciona igual, pero `consultar_proyectos` y `consultar_finanzas` quedan sin subworkflow asociado.

## 12. Correspondencia con la consigna

| Criterio de la rúbrica | Peso | Dónde se cumple |
|---|---|---|
| System Prompt modular (Rol → Ámbito → Objetivo → Reglas y Escalamiento) con prohibiciones explícitas | 30 % | [Sección 5](#5-system-prompt) y [`docs/SYSTEM_PROMPT.md`](docs/SYSTEM_PROMPT.md) |
| Herramienta acoplada como Tool, con Description de casos de negocio | 25 % | [Sección 4](#4-herramientas-del-agente): `consultar_clientes` (Google Sheets nativo, conexión lateral) |
| Guardrail de iteraciones (Tools Agent, entre 5 y 10) | 20 % | [Sección 7](#7-guardrails-y-seguridad): `maxIterations = 5`. Desde n8n 1.82, el AI Agent opera siempre como Tools Agent |
| Log de observabilidad con un nodo final de Slack o Gmail | 25 % | [Sección 8](#8-observabilidad): `Gmail · Log de observabilidad` |

Otros requisitos:

- **Trigger:** Chat Trigger.
- **Modelo:** Chat Model nativo con soporte de tools.
- **Posición del agente:** no queda después de bloques rígidos de decisión.
- **Lenguaje inclusivo:** excluido.
- **Prueba manual:** realizada antes de exportar.
- **Archivo:** tiene el nombre obligatorio y está en un repositorio público.

Matriz completa: [`MATRIZ_CUMPLIMIENTO_PE1.md`](MATRIZ_CUMPLIMIENTO_PE1.md).

## 13. Limitaciones

- **Alcance:** es la primera versión del proyecto integrador. No tiene memoria conversacional; cada consulta debe ser autocontenida.
- **Solo consulta:** no hay escritura ni aprobación humana (HITL) para acciones, porque el agente no ejecuta ninguna.
- **Modelo en nivel gratuito:** Gemini tiene límites de solicitudes por minuto y por día; varias consultas simultáneas pueden superarlos.
- **Reconstrucción histórica:** las consultas "a una fecha" dependen de los registros disponibles. La base no guarda versiones anteriores de un movimiento corregido.
- **Reintentos:** la herramienta nativa `consultar_clientes` no tiene configurados los reintentos que sí tienen las lecturas de los subworkflows.
- **Clasificación del log:** el estado del log se basa en si hubo llamadas a herramientas, no en el estado funcional que devolvió cada una.
- **Portabilidad:** el checkpoint se importó con *Import from File* de n8n sin errores; el lienzo, los nodos, las conexiones y los parámetros se reconstruyeron igual. Esa importación se hizo en la instancia del proyecto, no en otra cuenta de n8n, y no se ejecutó una prueba integral en otra instancia.
- **Al importar:** n8n puede asignar automáticamente credenciales existentes del mismo tipo; hay que revisarlas.
- **Configuración MCP:** los JSON exportados conservan `settings.availableInMCP: true`, la configuración con la que se desarrolló el proyecto. No es necesaria para el funcionamiento del agente.
