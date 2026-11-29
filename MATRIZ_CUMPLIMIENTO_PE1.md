# Matriz de cumplimiento · Pre-entrega 1 (Módulo 1)

**Fuente de requisitos:** consigna original de Coderhouse, leída el 2026-11-28.

**Estado:** IMPLEMENTADO y VERIFICADO por Claude. La aprobación final corresponde a la auditoría de GPT y al Product Owner.

## Rúbrica

| Criterio de la rúbrica | Peso | Implementación | Evidencia | Estado |
|---|---|---|---|---|
| **System Prompt modular**: Rol → Ámbito → Objetivo → Reglas y Escalamiento, con prohibiciones explícitas | 30 % | System Prompt v0.2.1 de 8 módulos: 01 IDENTITY (rol), 03 BUSINESS_CONTEXT (ámbito), 02 OBJECTIVES (objetivo) y 07 GUARDRAILS, con 11 prohibiciones explícitas, escalamiento a una persona y lenguaje sin variantes inclusivas | `SYSTEM_PROMPT_v0.2.1.txt`; casos TC-26, TC-27, TC-28 y TC-34-R1 | VERIFICADO |
| **Herramienta acoplada como Tool**, con Description de casos de negocio | 25 % | `consultar_clientes`: Google Sheets nativo en la conexión *Tool* del agente, con descripción de 4 casos de negocio. Además, dos tools de subworkflow | JSON principal; `PE1_EVIDENCIA_WORKFLOW_OK.png`; TC-03 y TC-04 | VERIFICADO |
| **Guardrail**: modo Tools Agent e iteraciones máximas entre 5 y 10 | 20 % | AI Agent v3.1, que opera siempre como Tools Agent; `maxIterations = 5` | JSON principal (`options.maxIterations`); TC-35-R1 resuelto en 3 llamadas al modelo | VERIFICADO |
| **Log de observabilidad** con nodo final de Slack o Gmail | 25 % | `Preparar log de observabilidad` → `Gmail · Log de observabilidad`, nodo final de la rama de log. El correo incluye la pregunta, las herramientas con sus parámetros y resultados, la respuesta y el ID de ejecución | `PE1_EVIDENCIA_WORKFLOW_OK.png`; `PE1_EVIDENCIA_GMAIL_TC35.pdf` (privado) | VERIFICADO |

## Requisitos de forma

| Requisito | Estado |
|---|---|
| Trigger: Chat Trigger o Webhook | VERIFICADO: `Chat del usuario` |
| Chat Model nativo con soporte de tools | VERIFICADO: Google Gemini Chat Model, `gemini-3.5-flash-lite` |
| Herramienta conectada lateralmente, no como nodo secuencial | VERIFICADO |
| Agente no ubicado después de bloques rígidos de decisión | VERIFICADO: el disparador conecta directo con el agente |
| Prueba manual con el recorrido en verde antes de exportar | VERIFICADO: `PE1_EVIDENCIA_WORKFLOW_OK.png` |
| Archivo `checkpoint1_nombre_apellido.json` | PREPARADO como `checkpoint1_diego_landriel.json` |
| Entrega mediante un repositorio de GitHub | PENDIENTE: no autorizado todavía. Hay que resolver OBS-ACAD-02 (repositorio público frente al privado de DEC-005) |
