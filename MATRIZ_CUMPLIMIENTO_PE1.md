# Matriz de cumplimiento · Pre-entrega 1 (Módulo 1)

**Fuente de requisitos:** consigna original y rúbrica de Coderhouse, releídas el 2026-11-29.

**Versión del agente:** System Prompt v0.2.2.

## Rúbrica

| Criterio de la rúbrica | Peso | Implementación | Evidencia |
|---|---|---|---|
| **System Prompt modular**: Rol → Ámbito → Objetivo → Reglas y Escalamiento, con prohibiciones explícitas | 30 % | System Prompt v0.2.2 de 8 módulos, en el orden de la consigna: 01 IDENTITY (Rol), 02 BUSINESS_CONTEXT (Ámbito), 03 OBJECTIVES (Objetivo) y 07 GUARDRAILS (Reglas y escalamiento), con 11 prohibiciones explícitas y escalamiento a una persona. Los módulos 04 a 06 y 08 detallan herramientas, reglas de negocio, protocolo y formato | `checkpoint1_diego_landriel.json` (`systemMessage`) |
| **Herramienta acoplada como Tool**, con Description de casos de negocio | 25 % | `consultar_clientes`: Google Sheets nativo, conectado en la entrada *Tool* del agente, con una Description de 4 casos de negocio. Además hay dos herramientas de subworkflow | JSON principal; `evidencias/PE1_EVIDENCIA_WORKFLOW_OK.png` |
| **Guardrail de iteraciones**: modo Tools Agent y máximo entre 5 y 10 | 20 % | AI Agent v3.1, que desde n8n 1.82 opera siempre como Tools Agent; `maxIterations = 5` | JSON principal (`options.maxIterations`) |
| **Log de observabilidad** con un nodo final de Slack o Gmail | 25 % | `Preparar log de observabilidad` → `Gmail · Log de observabilidad`, nodo final de la rama de log. El correo incluye la pregunta, las herramientas usadas con sus parámetros y resultados, la respuesta y el ID de ejecución | JSON principal; `evidencias/PE1_EVIDENCIA_WORKFLOW_OK.png` |

## Requisitos de forma

| Requisito | Cumplimiento |
|---|---|
| Trigger: Chat Trigger o Webhook | `Chat del usuario` (Chat Trigger) |
| Chat Model nativo con soporte de tools | Google Gemini Chat Model, `gemini-3.5-flash-lite` |
| Herramienta conectada lateralmente, no como nodo secuencial | Sí |
| El agente no queda después de bloques rígidos de decisión | Sí: el disparador conecta directo con el agente |
| Lenguaje inclusivo excluido | Sí: módulo 08 OUTPUT_FORMAT, sección «Lenguaje» |
| Prueba manual con el recorrido en verde antes de exportar | Sí: `evidencias/PE1_EVIDENCIA_WORKFLOW_OK.png`. La versión v0.2.2 se volvió a probar antes de exportarla |
| Archivo `checkpoint1_nombre_apellido.json` | `checkpoint1_diego_landriel.json`, en la raíz del repositorio |
| El JSON debe abrir sin errores al importarlo | Importado con *Import from File* de n8n, sin errores: lienzo, nodos, conexiones y configuración se reconstruyen igual. Las credenciales y los marcadores quedan para que los asigne quien importa |
| Entrega: link público a un repositorio de GitHub | Repositorio público |
