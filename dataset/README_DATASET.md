# Dataset de PM Intelligence (v0.1, sintético)

Estos son los datos que usa el agente de la Pre-entrega 1. Son **100 % sintéticos**: los nombres de clientes y proyectos llevan el sufijo `SINT`, los responsables son seudónimos `PM-SINT-nn` y no hay datos de personas ni de empresas reales. Moneda única: USD.

Los archivos de datos (`CLIENTES.csv`, `PROYECTOS.csv`, `MOVIMIENTOS.csv`, `PM_Intelligence_Dataset_v0.1.xlsx` y `EXPECTED_RESULTS.csv`) son copias exactas de la versión aprobada v0.1 y no deben editarse. Para comprobar que no cambiaron, compará sus SHA-256 con `SHA256SUMS.txt`, en esta misma carpeta. `DATA_DICTIONARY.md` y `BUSINESS_RULES.md` son ediciones públicas de la documentación, con el mismo contenido técnico.

| Archivo | Contenido |
|---|---|
| `PM_Intelligence_Dataset_v0.1.xlsx` | Las tres hojas, con los tipos de dato ya aplicados. **Es la vía recomendada para crear la planilla** |
| `CLIENTES.csv` | 5 clientes |
| `PROYECTOS.csv` | 10 proyectos |
| `MOVIMIENTOS.csv` | 240 movimientos (ventas y gastos) entre 2026-05 y 2026-10 |
| `EXPECTED_RESULTS.csv` | 77 resultados financieros esperados, para pruebas de regresión |
| `DATA_DICTIONARY.md` | Modelo de datos, columnas y formatos |
| `BUSINESS_RULES.md` | Reglas financieras BR-01 a BR-16 y reglas de integridad |

En `BUSINESS_RULES.md`, la sección 3 figura como "pendiente de validación". Esas convenciones quedaron aprobadas después:

- El desvío de margen se expresa en puntos porcentuales (margen real − margen objetivo).
- Las finanzas se consolidan por cliente.
- Las consultas históricas usan Fecha (fecha de registro) y Fimp (fecha de imputación).
- Los cálculos financieros son determinísticos y nunca los hace el LLM.

## Crear la planilla en Google Sheets

### Opción A (recomendada): subir el XLSX

El XLSX ya trae el tipo de cada celda, así que la conversión no depende de la configuración regional.

1. En Google Drive, elegí **Nuevo → Subir archivo** y subí `PM_Intelligence_Dataset_v0.1.xlsx`.
2. Abrilo con **Abrir con → Hojas de cálculo de Google**. Se crea una copia nativa de Google Sheets; el XLSX queda como archivo aparte.
3. En la copia nativa, abrí **Archivo → Configuración** y ajustá:
   - **Configuración regional:** Estados Unidos. Así el punto es el separador decimal.
   - **Zona horaria:** (GMT-03:00) Buenos Aires.
   - Guardá y volvé a cargar.
4. Cambiá el nombre de la planilla a `PM Intelligence - Database`. Es opcional, pero coincide con lo que informan las herramientas.
5. Revisá los formatos (ver la tabla de más abajo) y aplicá el endurecimiento de los identificadores.

### Opción B: importar los CSV

1. Creá una planilla vacía y configurá primero **Archivo → Configuración**: regional Estados Unidos y zona horaria Buenos Aires. Si la configuración regional usa coma decimal, como Argentina, los importes pueden quedar como texto.
2. Para cada CSV, en este orden (`CLIENTES`, `PROYECTOS`, `MOVIMIENTOS`), andá a **Archivo → Importar → Subir**.
   - Elegí **Insertar hojas nuevas**.
   - Separador: **Coma**.
   - **Convertir texto en números, fechas y fórmulas:** activado.
3. Cambiá el nombre de cada pestaña exactamente a `CLIENTES`, `PROYECTOS` y `MOVIMIENTOS`, y borrá la hoja vacía inicial.
4. Aplicá los formatos de la tabla siguiente.

### Formatos requeridos

| Columnas | Formato en Sheets |
|---|---|
| `IdCliente`, `IdProy`, `IdMovimiento` (y las columnas que los referencian) | **Formato → Número → Texto sin formato** (endurecimiento recomendado) |
| `Cliente`, `Industria`, `Pais`, `Estado`, `Proyecto`, `Responsable`, `CentroCosto`, `TipoMov`, `Concepto`, `Moneda` | Texto (automático) |
| `Fecha`, `Fimp` | Fecha, con formato personalizado `yyyy-mm-dd` |
| `Monto` | Número `0.00`: dos decimales, con signo. Los gastos son negativos |
| `MargenObjetivoPct` | Número en escala 0 a 100 (`30` significa 30 %). **No uses formato de porcentaje** |

Además:

- **Encabezados:** van en la fila 1, con los nombres y el orden exactos de los CSV, sin columnas agregadas.
- **Contenido:** no agregues fórmulas, filas de totales ni filtros que oculten filas.

### Verificación

Después de crear la planilla, controlá estos valores:

| Control | Valor esperado |
|---|---|
| Filas de datos | CLIENTES 5 · PROYECTOS 10 · MOVIMIENTOS 240 |
| Suma de `Monto` con `TipoMov = VTA` | 3922495.67 |
| Suma de `Monto` con `TipoMov = GTO` | -2918303.54 |
| Resultado bruto de la cartera | 1004192.13 |
| Margen bruto consolidado | 25,6008 % (lo devuelve el agente) |
| Rango de `Fimp` | 2026-05-02 a 2026-10-28 |
| Ajustes (`Concepto` que empieza con `AJUSTE:`) | 7 |

En Google Sheets podés calcular las sumas con `=SUMIF(MOVIMIENTOS!F:F,"VTA",MOVIMIENTOS!H:H)` y `=SUMIF(MOVIMIENTOS!F:F,"GTO",MOVIMIENTOS!H:H)`. Hacelo en una hoja aparte, que después borrás.

## Conectar la planilla con n8n

1. Compartí la planilla con la cuenta de servicio de tu credencial de Google Sheets, con rol **Lector**. No le des permiso de edición.
2. Copiá el ID de la planilla: es la parte de la URL entre `/d/` y `/edit`.
3. En n8n, en cada nodo de Google Sheets (`consultar_clientes` y los nodos `Leer …` de los subworkflows), reemplazá `ID_DE_TU_SPREADSHEET` por ese ID y **volvé a seleccionar la pestaña** desde la lista. Los identificadores internos de pestaña (`gid`) de los archivos exportados son los de la planilla original y no existen en una copia nueva.
