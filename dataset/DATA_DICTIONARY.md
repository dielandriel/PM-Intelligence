# DATA_DICTIONARY — PM Intelligence · Dataset sintético v0.1

| Campo | Valor |
|---|---|
| Tarea | U01-T001 |
| Decisiones | DEC-008 (PM Intelligence como proyecto integrador) · DEC-009 (datos sintéticos basados en la estructura de PROYECTOS 38) · DEC-010 (modelo relacional CLIENTES, PROYECTOS, MOVIMIENTOS para Google Sheets) |
| Versión del dataset | v0.1 (datos sin cambios en U01-T001-R01) |
| Versión del documento | v0.2 — revisión U01-T001-R01 (H-016, H-019) |
| Generador | `GENERATE_DATASET.py` v0.2 (semilla fija 20261128) · dependencias en `requirements.txt` |
| Estado | IMPLEMENTADO — pendiente de auditoría GPT y validación del Product Owner |

Todos los datos son **ficticios**. Los nombres de clientes y proyectos terminan en ` SINT` y los responsables son seudónimos `PM-SINT-nn`.

## 1. Modelo relacional

```
CLIENTES (IdCliente PK)
   1 ──< N
PROYECTOS (IdProy PK, IdCliente FK → CLIENTES.IdCliente)
   1 ──< N
MOVIMIENTOS (IdMovimiento PK, IdProy FK → PROYECTOS.IdProy)
```

| Tabla | Registros | Archivo CSV | Hoja Excel |
|---|---|---|---|
| CLIENTES | 5 | `CLIENTES.csv` | `CLIENTES` |
| PROYECTOS | 10 | `PROYECTOS.csv` | `PROYECTOS` |
| MOVIMIENTOS | 240 | `MOVIMIENTOS.csv` | `MOVIMIENTOS` |

Todos los campos son obligatorios (no se admiten vacíos).

## 2. Tabla CLIENTES

| Campo | Tipo | Clave | Formato / dominio | Significado |
|---|---|---|---|---|
| IdCliente | Texto | PK | `CLI-nnn` | Identificador único del cliente |
| Cliente | Texto | — | Nombre ficticio terminado en ` SINT` | Razón social ficticia |
| Industria | Texto | — | `TELECOMUNICACIONES` · `IT` | Industria del cliente |
| Pais | Texto | — | ISO 3166-1 alfa-2 (`AR`, `CL`, `UY`, `PE`, `CO`) | País del cliente |
| Estado | Texto | — | `ACTIVO` · `INACTIVO` | Estado comercial del cliente |

## 3. Tabla PROYECTOS

| Campo | Tipo | Clave | Formato / dominio | Significado |
|---|---|---|---|---|
| IdProy | Texto | PK | `PRY-nnn` | Identificador único del proyecto |
| IdCliente | Texto | FK → CLIENTES.IdCliente | `CLI-nnn` | Cliente al que pertenece el proyecto |
| Proyecto | Texto | — | Nombre ficticio terminado en ` SINT` | Nombre descriptivo del proyecto |
| Pais | Texto | — | ISO 3166-1 alfa-2 | País de ejecución del proyecto |
| Estado | Texto | — | `PLANIFICADO` · `EN_CURSO` · `SUSPENDIDO` · `CERRADO` | Estado operativo del proyecto |
| Responsable | Texto | — | `PM-SINT-nn` | Seudónimo del project manager (no es una persona real) |
| MargenObjetivoPct | Número entero | — | Porcentaje en escala 0–100 (ej. `30` = 30 %) | Margen bruto objetivo del proyecto |

## 4. Tabla MOVIMIENTOS

| Campo | Tipo | Clave | Formato / dominio | Significado |
|---|---|---|---|---|
| IdMovimiento | Texto | PK | `MOV-nnnn` (numerado por Fecha ascendente) | Identificador único del movimiento económico |
| IdProy | Texto | FK → PROYECTOS.IdProy | `PRY-nnn` | Proyecto al que se imputa el movimiento |
| CentroCosto | Texto | — | `CC-COM` comercial · `CC-ING` ingeniería · `CC-OPS` operaciones · `CC-TIC` tecnología/licencias · `CC-ADM` administración · `CC-FIN` finanzas/ajustes | Centro de costo que registra el movimiento |
| Fecha | Fecha | — | ISO 8601 `AAAA-MM-DD`; rango 2026-04-01 a 2026-11-20 (límite de registro) | Fecha del movimiento (registro / documento) |
| Fimp | Fecha | — | ISO 8601 `AAAA-MM-DD`; dentro de 2026-05 a 2026-10 | Fecha de imputación económica. **Determina el período** |
| TipoMov | Texto | — | `VTA` venta · `GTO` gasto | Naturaleza del movimiento |
| Concepto | Texto | — | Texto libre ASCII. Prefijo `AJUSTE:` identifica ajustes contables | Descripción del movimiento |
| Monto | Decimal (2) | — | Punto decimal, sin separador de miles; ≠ 0 | Importe con signo (ver reglas de signo) |
| Moneda | Texto | — | `USD` (única) | Moneda del importe |

### Reglas de signo de Monto

| Tipo | Movimiento ordinario | Ajuste (`Concepto` inicia con `AJUSTE:`) |
|---|---|---|
| VTA | Positivo | Positivo (facturación complementaria) o negativo (nota de crédito) |
| GTO | Negativo | Negativo (provisión adicional) o positivo (reversión / liberación de provisión) |

## 5. Períodos

Seis períodos mensuales, identificados como `AAAA-MM` y derivados de `Fimp`: 2026-05, 2026-06, 2026-07, 2026-08, 2026-09, 2026-10.

## 5.1 Clasificaciones temporales derivadas (no son columnas del modelo)

Se calculan a partir de `Fecha`, `Fimp` y un parámetro externo; no se agregan al modelo DEC-010.

| Clasificación | Cálculo | Valores |
|---|---|---|
| Relación Fecha–Fimp | Comparación de `AAAA-MM` de `Fimp` y de `Fecha` | `MISMO_PERIODO` · `DIFERIDA` · `RETROACTIVA` |
| Futura respecto del corte | `Fimp` > fecha de corte del análisis | Verdadero · Falso |

| Parámetro | Valor | Uso |
|---|---|---|
| Fecha de corte del análisis (`FECHA_CORTE_ANALISIS`) | 2026-08-31 (simulada) | Solo pruebas H-016; no filtra datos |
| Límite de registro (`FECHA_MAX_REGISTRO`) | 2026-11-20 | Validación de rango de `Fecha` |

Reglas completas en `BUSINESS_RULES.md` §3.1.

## 6. Archivo de resultados esperados (`04_TESTING_QA/UNIDAD_01/EXPECTED_RESULTS.csv`)

| Campo | Tipo | Significado |
|---|---|---|
| Nivel | Texto | `PROYECTO_PERIODO` (60) · `PROYECTO_TOTAL` (10) · `PERIODO_TOTAL` (6) · `CONSOLIDADO` (1) |
| IdProy | Texto | Proyecto, o `TODOS` en niveles agregados |
| Periodo | Texto | `AAAA-MM`, o `TODOS` en niveles agregados |
| CantMovimientos | Entero | Movimientos incluidos (0 si el proyecto no tiene movimientos en el período) |
| Ventas | Decimal (2) | Σ Monto VTA |
| GastosNetos | Decimal (2) | −Σ Monto GTO |
| ResultadoBruto | Decimal (2) | Ventas − GastosNetos |
| MargenBrutoPct | Decimal (4) o vacío | ResultadoBruto / Ventas × 100; **vacío = nulo** cuando Ventas ≤ 0 |
| MargenObjetivoPct | Entero o vacío | Objetivo del proyecto; vacío en niveles sin proyecto |
| ClasificacionAuxiliar | Texto o vacío | Clasificación de prueba (ver BUSINESS_RULES §4); vacío en niveles sin proyecto |

## 7. Formato de los archivos

| Aspecto | Valor |
|---|---|
| Codificación CSV | UTF-8 sin BOM; contenido 100 % ASCII |
| Separador / fin de línea | Coma `,` · LF |
| Decimales | Punto `.` · 2 decimales en importes |
| Fechas | Texto ISO 8601 `AAAA-MM-DD` |
| Excel | `PM_Intelligence_Dataset_v0.1.xlsx`: hojas `CLIENTES`, `PROYECTOS`, `MOVIMIENTOS`; fechas como fecha (`yyyy-mm-dd`), Monto numérico (`0.00`), sin fórmulas |

**Reproducibilidad (H-019):** los CSV son reproducibles byte a byte en los entornos probados. El XLSX es reproducible en **contenido** (hojas, encabezados, valores y formatos; huella SHA-256 `26685c511af2f8caeeb281987788b96b594f3c1fec49dc777f71654c799b6280`) en todos los entornos probados, y en **binario** solo en un entorno equivalente al de referencia (misma versión de openpyxl, misma presencia y versión de lxml, misma implementación de deflate). Ver `DATASET_TEST_REPORT.md` §6.1.

**Importación a Google Sheets:** con configuración regional que use coma decimal (p. ej. Argentina), los importes con punto pueden interpretarse como texto. Importar con configuración regional *Estados Unidos* o desactivar la conversión automática y convertir luego. Ver riesgos en el informe de pruebas.
