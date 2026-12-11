---
name: simular-solicitud
description: Valida la solicitud antes de mostrar el resumen, sin guardar nada. Para vacaciones calcula la fecha de terminación, la de reintegro, los días hábiles y no hábiles y el saldo, y valida que no supere los días disponibles. Para permisos de trabajo valida los 5 datos del colaborador, el tipo de permiso, el motivo médico, la descripción, las fechas y las horas. Úsala antes de mostrar el resumen y cada vez que el colaborador corrija un dato.
---
# Simular solicitud

**Tipo:** flujo del agente

Valida la solicitud según `Tipo_De_Solicitud`. No guarda, no envía y no registra nada. Úsala antes de mostrar el resumen y cada vez que el colaborador corrija un dato.

## Cómo decide qué validar
Lee la variable `Tipo_De_Solicitud`:

| `Tipo_De_Solicitud` | Qué hace |
|---|---|
| `SOLICITAR VACACIONES` | Sección A. Vacaciones |
| `PERMISO DE TRABAJO` | Sección B. Permiso de trabajo |
| Vacía (`""`) u otro valor | No simula. Devuelve `válido = false` y el error "Tipo de solicitud no definido". |

Reglas comunes:
- No guarda, no envía y no registra nada. Solo valida y devuelve el resultado.
- Usa únicamente los datos que recibe. No inventa, no supone y no completa ningún dato que falte; si falta, lo reporta en `errores` o en `campos pendientes`.
- No aplica reglas que no estén escritas en esta skill.

---

## A. Vacaciones (`SOLICITAR VACACIONES`)

### Recibe
- `Tipo_De_Solicitud`
- `TIPO_DE_CALCULO`
- `FECHA_INICIO` (inicio del periodo)
- `FECHA_FINAL` (fin del periodo)
- `DIAS_DISPONIBLES`
- `FECHA_SALIDA`
- `DIAS_DISFRUTAR`

### Devuelve
- válido (`true` solo si no hay errores)
- errores (lista: campo + motivo, en una línea cada uno)
- `FECHA_TERMINACION`
- `FECHA_REINTEGRO`
- `DIAS_HABILES`
- `DETALLE_NO_HABILES`
- `SALDO_PERIODO`

### Reglas
| Campo | Validación |
|---|---|
| `TIPO_DE_CALCULO` | Si contiene "PLANTA" o "HABILES" → regla planta. Si contiene "PDR" o "CALENDARIO" → regla PDR. Cualquier otro valor o vacío → "POR CONFIRMAR": no calcula y devuelve las fechas calculadas **vacías** (`""`) (no es error). |
| `FECHA_SALIDA` | Obligatoria. Fecha que exista en el calendario, en formato `AAAA-MM-DDT00:00:00`. |
| `DIAS_DISFRUTAR` | Obligatorio. Número entero mayor que 0. No puede ser mayor que `DIAS_DISPONIBLES`. |
| `DIAS_DISPONIBLES` | Debe venir de la consulta y ser mayor que 0. Si es 0 o no viene, es error. |

Cálculo (igual que el paso 4 de la skill de vacaciones):
- **Planta (días hábiles):** solo cuentan lunes a viernes no festivos. Se saltan sábados, domingos y festivos hasta completar `DIAS_DISFRUTAR`.
- **PDR (días calendario):** cuentan todos los días seguidos. `FECHA_TERMINACION` = `FECHA_SALIDA` + (`DIAS_DISFRUTAR` − 1).
- `FECHA_REINTEGRO` = día siguiente a `FECHA_TERMINACION` (en planta, el siguiente día hábil).
- `DETALLE_NO_HABILES`: las fechas de los sábados, domingos y festivos de Colombia que quedan entre `FECHA_SALIDA` y `FECHA_TERMINACION` (separadas por coma).
- `SALDO_PERIODO` = `DIAS_DISPONIBLES` − `DIAS_DISFRUTAR`. No redondees.
- Si no hay certeza de un festivo, no lo inventes: márcalo "por confirmar".

**Mostrar el resumen (obligatorio):** después de que el colaborador seleccione vacaciones y se corra esta simulación, **siempre** se muestra el resumen, sin importar el resultado:
- Si hay errores, se muestra el resumen con los errores detallados (y `válido = false`).
- Si `TIPO_DE_CALCULO` es "POR CONFIRMAR" (fechas calculadas vacías), también se muestra el resumen con lo que haya y lo pendiente marcado.
- Si todo es válido, se muestra el resumen completo con `FECHA_TERMINACION`, `FECHA_REINTEGRO`, `DIAS_HABILES`, `DETALLE_NO_HABILES` y `SALDO_PERIODO`.
- En ningún caso se omite el resumen ni se guarda o envía nada: solo se muestra para que el colaborador confirme o corrija.

**Reglas pendientes de definir:** RN-02, RN-03, RN-04, RN-07, RN-09, RN-11, anticipación y cruces. **No las apliques** mientras no estén escritas en esta skill.

---

## B. Permiso de trabajo (`PERMISO DE TRABAJO`)

### Recibe
- `Tipo_De_Solicitud`
- `NOMBRE`
- `DOCUMENTO`
- `CENTRO_COSTO`
- `CARGO`
- `JEFE`
- `TIPO_PERMISO`
- `SUBTIPO_PERMISO`
- `DESCRIPCION_PERMISO`
- `FECHA_INICIO` (primer día del permiso, con su hora, formato `AAAA-MM-DDTHH:MM:00`)
- `FECHA_FINAL` (último día del permiso, con su hora, formato `AAAA-MM-DDTHH:MM:00`)

### Devuelve
- válido (`true` solo si no hay errores; los campos pendientes no lo invalidan)
- errores (lista: campo + motivo, en una línea cada uno)
- campos pendientes (uso interno del agente: nombres de los campos **vacíos** (`""`) o "Pendiente"; no se envía al flujo)

### Reglas
| Campo | Validación |
|---|---|
| `NOMBRE` | Mínimo 2 palabras, solo letras, espacios y tildes/ñ. En MAYÚSCULAS. |
| `DOCUMENTO` | Número de documento. Sin `.` `,` `-` ni espacios. Solo dígitos, 6–10. |
| `CENTRO_COSTO` | 2–80 caracteres. |
| `CARGO` | 2–80 caracteres. |
| `JEFE` | Mínimo 2 palabras. En MAYÚSCULAS. |
| `TIPO_PERMISO` | Obligatorio. Texto exacto de una de estas 6 opciones: `Calamidad Doméstica`, `Luto`, `Electoral / deber público`, `Asuntos Médicos`, `Permiso Personal`, `Otros`. (Ir a votar / sufragio / jurado va dentro de `Electoral / deber público`; `Permiso de votación` ya no es un valor válido.) |
| `SUBTIPO_PERMISO` | Obligatorio **solo si** `TIPO_PERMISO` = `Asuntos Médicos`. Texto exacto de una de estas opciones: `Cita médica`, `Dolor de Cabeza`, `Dolores Musculares`, `Dolores Articulares`, `Problemas Respiratorios (tos, asma, congestión nasal, etc.)`, `Problemas Digestivos (dolor abdominal, diarrea, vómito, etc.)`, `Problemas de Piel (irritaciones, quemaduras, etc.)`, `Problemas Oculares (conjuntivitis, visión borrosa, etc.)`, `Problemas Auditivos (dolor de oído, zumbidos, etc.)`, `Problemas Urinarios (ardor al orinar, frecuencia urinaria, etc.)`, `Enfermedad diagnosticada`, `Malestar General`, `Otras`. Para cualquier otro tipo va en blanco (`""`): **no es error ni campo pendiente**, no se pregunta y no impide `válido = true`. |
| `DESCRIPCION_PERMISO` | Obligatoria para todos los tipos. No puede ir vacía. |
| `FECHA_INICIO` | Primer día del permiso con su hora de inicio. Obligatoria para todos los tipos. Fecha que exista en el calendario, en formato `AAAA-MM-DDTHH:MM:00` (ej.: `2026-12-04T08:00:00`). |
| `FECHA_FINAL` | Último día del permiso con su hora de fin. Obligatoria para todos los tipos. Formato `AAAA-MM-DDTHH:MM:00` (ej.: `2026-12-04T17:00:00`). El día debe ser igual o posterior al de `FECHA_INICIO`; **si es el mismo día, la hora de `FECHA_FINAL` debe ser posterior a la de `FECHA_INICIO`**. |

- Un campo **vacío** (`""`) o "Pendiente" no es error: va en `campos pendientes` (menos `SUBTIPO_PERMISO` cuando el tipo no es `Asuntos Médicos`: ahí el blanco es lo correcto y no se reporta).
- Excepción: `TIPO_PERMISO` siempre es obligatorio, y los campos marcados como obligatorios para el tipo elegido también. Si vienen **vacíos** (`""`), "Pendiente" o con un valor que no cumple su validación, es error.
- Un campo con valor que no cumple su validación sí es error: va en `errores` y `válido = false`.
- En permisos no se calculan días hábiles, festivos ni saldo.
