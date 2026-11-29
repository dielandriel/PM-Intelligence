# BUSINESS_RULES — PM Intelligence · Dataset sintético v0.1

| Campo | Valor |
|---|---|
| Tarea | U01-T001 |
| Decisiones | DEC-008 · DEC-009 · DEC-010 |
| Versión | v0.2 — revisión U01-T001-R01 (H-016) · datos sin cambios (v0.1) |
| Estado | IMPLEMENTADO — pendiente de auditoría GPT y validación del Product Owner |

## 1. Reglas financieras aprobadas (U01-T001 §7)

| ID | Regla | Implementación de referencia |
|---|---|---|
| BR-01 | Ventas = Σ Monto donde TipoMov = `VTA` | `agregar()` en `GENERATE_DATASET.py` |
| BR-02 | Gastos netos = Σ Monto donde TipoMov = `GTO`, con signo invertido | `GastosNetos = −Σ Monto GTO` |
| BR-03 | Resultado bruto = Ventas − Gastos netos | `ResultadoBruto` |
| BR-04 | Margen bruto % = Resultado bruto / Ventas × 100 | `MargenBrutoPct` |
| BR-05 | Si Ventas ≤ 0, el margen es **nulo** (no 0, no error) | Campo vacío en CSV |
| BR-06 | El período económico se determina por `Fimp`, no por `Fecha` | `Periodo = Fimp[0:7]` |
| BR-07 | El margen consolidado se calcula sobre Ventas y Gastos totales, **no** como promedio de márgenes | Nivel `CONSOLIDADO` |
| BR-08 | Los gastos ordinarios tienen signo negativo | Validado por prueba T09 |
| BR-09 | Los ajustes contables pueden tener signo inverso | Concepto con prefijo `AJUSTE:` |
| BR-10 | No redondear resultados intermedios | Aritmética `Decimal` exacta; el margen se redondea solo al presentar |
| BR-11 | Cálculos determinísticos | Sin dependencias de reloj, red ni aleatoriedad no sembrada |

### Ejemplo de BR-07 (datos v0.1)

Margen consolidado sobre totales: **25.6008 %**. Promedio simple de los 9 márgenes de proyecto no nulos: 20.9739 % (**incorrecto**). La diferencia demuestra que el agente debe agregar importes, no márgenes.

## 2. Reglas de integridad del dataset

| ID | Regla |
|---|---|
| DI-01 | Claves primarias únicas en las tres tablas |
| DI-02 | Toda `PROYECTOS.IdCliente` existe en CLIENTES; todo `MOVIMIENTOS.IdProy` existe en PROYECTOS |
| DI-03 | Ningún campo vacío |
| DI-04 | `Fecha` y `Fimp` en ISO 8601 y válidas; `Fimp` dentro de los 6 períodos; `Fecha` entre 2026-04-01 y 2026-11-20 (límite de registro, distinto de la fecha de corte del análisis) |
| DI-05 | `Moneda` = `USD` |
| DI-06 | `TipoMov` ∈ {`VTA`, `GTO`} |
| DI-07 | `Monto` ≠ 0, 2 decimales; VTA ordinaria > 0; GTO ordinario < 0; los ajustes admiten ambos signos |
| DI-08 | Valores de Estado, Industria y CentroCosto dentro de su dominio |

## 3. Convenciones adoptadas (supuestos — pendientes de validación)

| ID | Supuesto | Motivo |
|---|---|---|
| S-01 | Un ajuste contable se identifica por el prefijo `AJUSTE:` en `Concepto` | El modelo aprobado no tiene un campo de clase de movimiento y no puede modificarse sin autorización |
| S-02 | ~~Imputación futura = Fimp en un mes posterior al de Fecha~~ — **REEMPLAZADO en U01-T001-R01 (H-016)** por las reglas BR-12 a BR-16 | Corrección de auditoría GPT: esa situación es una imputación *diferida*, no *futura* |
| S-03 | Períodos 2026-05 a 2026-10 (meses cerrados respecto de la fecha de generación) | Evitar movimientos con fechas posteriores a la fecha de trabajo |
| S-04 | `MargenObjetivoPct` se expresa en escala 0–100, coherente con `MargenBrutoPct = … × 100` | Comparación directa sin conversión |
| S-05 | `Pais` en ISO 3166-1 alfa-2 | Identificador estándar, sin caracteres especiales |
| S-06 | Responsables como seudónimos `PM-SINT-nn` | Restricción de no usar personas reales |
| S-07 | Proyecto-período sin movimientos: Ventas = Gastos = Resultado = 0 y margen nulo; se distingue de un proyecto o período **inexistente**, que debe informarse como no encontrado | Tratamiento explícito de nulos y consultas inválidas |
| S-08 | La estructura de PROYECTOS 38 (DEC-009) se tomó a través del modelo aprobado en DEC-010; no se dispuso del archivo original | No se proporcionó el archivo y no debía usarse información real |

## 3.1 Reglas temporales (U01-T001-R01 · H-016)

| ID | Regla | Definición | Prueba |
|---|---|---|---|
| BR-12 | Imputación diferida | El mes de `Fimp` es **posterior** al mes de `Fecha` | T18 (28 movimientos) |
| BR-13 | Imputación retroactiva | El mes de `Fimp` es **anterior** al mes de `Fecha` | T19 (28 movimientos; incluye los 7 ajustes) |
| BR-14 | Imputación futura | `Fimp` es **estrictamente posterior** a la fecha de corte del análisis. `Fimp` igual al corte no es futura | T20, N11, N12 (64 movimientos con corte 2026-08-31) |
| BR-15 | Fecha de corte simulada | Para las pruebas se usa **2026-08-31**. Es un parámetro del análisis: no filtra ni modifica el dataset ni `EXPECTED_RESULTS.csv`, que siguen incluyendo los 6 períodos | T21 |
| BR-16 | Interpretación | Una imputación futura **no** se interpreta automáticamente como compromiso contractual, backlog firme ni forecast validado. Es un registro con imputación económica posterior al corte; su naturaleza requiere confirmación de negocio | Documental |

Las dimensiones son independientes: diferida/retroactiva/mismo período describe la relación entre `Fecha` y `Fimp`; futura/no futura describe la relación entre `Fimp` y el corte. Un movimiento puede ser diferido y futuro a la vez (8 casos), o retroactivo y futuro (6 casos).

Información complementaria (no es una regla): de las 64 imputaciones futuras, 5 ya estaban registradas al corte (`Fecha` ≤ 2026-08-31); las demás se registraron después.

Referencias determinísticas (datos v0.1, corte 2026-08-31): mismo período 184 · diferidas 28 · retroactivas 28 · futuras 64 (VTA 1086024.29 · GTO −792626.32) · no futuras 176.

## 4. Clasificación auxiliar de prueba (no es una regla de negocio aprobada)

Se usa solo en `EXPECTED_RESULTS.csv` para verificar la cobertura de escenarios, en este orden de evaluación:

| Valor | Condición |
|---|---|
| `SIN_MOVIMIENTOS` | CantMovimientos = 0 |
| `MARGEN_NULO` | Ventas ≤ 0 |
| `RESULTADO_NEGATIVO` | ResultadoBruto < 0 |
| `BAJO_OBJETIVO` | MargenBrutoPct < MargenObjetivoPct |
| `EN_O_SOBRE_OBJETIVO` | MargenBrutoPct ≥ MargenObjetivoPct |

Su adopción como regla del agente requiere aprobación de GPT y del Product Owner.

## 5. Diseño de escenarios

| Proyecto | Cliente | Estado | Escenario diseñado |
|---|---|---|---|
| PRY-001 | CLI-001 | EN_CURSO | Rentable sobre objetivo; ajuste positivo de gasto (reversión de provisión) |
| PRY-002 | CLI-001 | EN_CURSO | Rentable bajo objetivo |
| PRY-003 | CLI-001 | PLANIFICADO | Gastos sin ventas (preventa); sin movimientos en 2026-05 a 2026-07 |
| PRY-004 | CLI-002 | EN_CURSO | Resultado negativo; ajuste negativo de gasto (provisión por penalidad) |
| PRY-005 | CLI-002 | CERRADO | Rentable; cerrado en 2026-08 con liberación de provisión |
| PRY-006 | CLI-003 | EN_CURSO | Rentable; ajuste positivo de venta |
| PRY-007 | CLI-003 | SUSPENDIDO | Resultado negativo; período 2026-08 solo con gastos de suspensión |
| PRY-008 | CLI-004 | EN_CURSO | Bajo objetivo; nota de crédito parcial (ajuste negativo de venta) |
| PRY-009 | CLI-004 | EN_CURSO | Rentable; inicia en 2026-06 |
| PRY-010 | CLI-005 (INACTIVO) | CERRADO | Bajo objetivo; período 2026-08 con ventas negativas por nota de crédito → margen nulo |

## 6. Historial

| Versión | Revisión | Cambio |
|---|---|---|
| v0.1 | U01-T001 | Versión inicial |
| v0.2 | U01-T001-R01 | H-016: reglas BR-12 a BR-16 (diferida, retroactiva, futura con corte simulado 2026-08-31); S-02 reemplazado; aclaración de DI-04 |
