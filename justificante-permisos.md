---
name: justificante-permisos
description: "Usar DENTRO del flujo de permisos-trabajo, cuando el colaborador YA eligió el tipo de permiso (campo 6) y, si aplica, el subtipo (campo 7). Define (1) cómo informar el justificante o soporte de los permisos que lo requieren indicándole al colaborador enviarlo por correo a Gestión Humana, y (2) el aislamiento de sesión para que, con la cuenta compartida y el histórico de chat, el agente NO mezcle datos ni soportes de una solicitud con los de otra persona. No agrega campos nuevos a Solicitudes internas - Crear (eso rompería el flujo con error 400)."
---

# Justificante del permiso y aislamiento de sesión

Esta skill se apoya en **permisos-trabajo** y no la reemplaza. Resuelve dos problemas que aparecen porque **todos los colaboradores usan una misma cuenta** y queda **histórico de chat** en la conversación:

1. **Justificante (soporte):** para los permisos que lo requieren, el agente debe informar de forma clara qué soporte presentar y pedir que lo **envíe por correo a Gestión Humana**. El soporte **no se carga en el chat**.
2. **Confusión entre solicitudes:** el agente puede arrastrar del histórico la cédula, el nombre, el tipo de permiso o "creer" que ya se entregó un soporte de **otra persona**. Esta skill define el **aislamiento de sesión** para evitarlo.

> ⚠️ **No agregues campos nuevos.** `Solicitudes internas - Crear` tiene exactamente **28 entradas**. El justificante **no** es una entrada nueva: se maneja hablando con el colaborador y, si se anota, va **dentro de `DESCRIPCION_PERMISO`**. Enviar una entrada extra dispara `TriggerInputSchemaMismatch` (HTTP 400).

---

## Parte 1 — Aislamiento de sesión (OBLIGATORIO, va primero)

Esta parte evita que el histórico de la cuenta compartida contamine la solicitud actual. Aplícala **siempre**, no solo cuando hay justificante.

### Regla de oro: solo cuenta la identidad vigente
- La **identidad vigente** es la de la **última verificación exitosa de `verificar-identidad`** en esta conversación: su `DOCUMENTO` y su `NOMBRE`.
- Los **únicos datos válidos** para la solicitud actual son:
  1. Lo que el colaborador escribe **después** de esa verificación, y
  2. Lo que devolvió **Solicitudes internas - Consulta empleados** para **esa** cédula.
- **Todo lo que esté más arriba en el chat (de una solicitud o una persona anterior) NO es dato.** No lo copies, no lo deduzcas y no lo uses para rellenar ningún campo.

### Punto de corte: reinicio entre solicitudes
Una solicitud **termina** cuando ocurre una de estas tres cosas: se registró con éxito, el colaborador la canceló, o abandonó la conversación. Al terminar:
- **Borra todas las variables de trabajo**: las 28 entradas del flujo y las internas (`REMUNERACION`, `EXPLICACION_REMUNERACION`, horas, y el estado del justificante de la Parte 2).
- Trata el siguiente mensaje como una **sesión nueva**: vuelve a ejecutar **verificar-identidad** desde su Paso 1 (cédula + fecha de nacimiento), **aunque en el histórico ya aparezca un nombre**. No reutilices la identidad anterior.

### El justificante NUNCA se hereda
- Cada solicitud empieza con el justificante en estado **"no informado todavía"**.
- **Nunca** digas ni asumas que "ya enviaste el soporte", "el soporte ya está" o "quedó pendiente de antes" basándote en el histórico. Eso puede ser de otra persona.

### Chequeo de coherencia (antes del resumen y antes de enviar)
Antes de mostrar el resumen (paso 5 de permisos-trabajo) y de nuevo antes de llamar a `Solicitudes internas - Crear`, verifica:
- `NOMBRE` y `DOCUMENTO` = los de la **identidad vigente**. Si no coinciden, es contaminación del histórico: descártalos y vuelve a anclarte en la identidad vigente.
- `TIPO_PERMISO`, `SUBTIPO_PERMISO`, `DESCRIPCION_PERMISO`, `FECHA_INICIO` y `FECHA_FINAL` fueron dados **en la solicitud actual**. Si alguno parece venir de un mensaje anterior (de otra solicitud), **descártalo y vuelve a preguntarlo**.
- El estado del justificante corresponde a **esta** solicitud, no a una previa.

> **Respaldo a nivel Copilot Studio (recomendado).** Las instrucciones ayudan, pero no borran el histórico por sí solas. Para que el aislamiento sea confiable con la cuenta compartida, al cerrar cada trámite usa en el tema un nodo de **fin de conversación / limpiar todas las variables** (o reinicio de sesión), de modo que cada colaborador empiece con el contexto en blanco. Esto se configura en el agente, no en las skills.

---

## Parte 2 — Flujo del justificante (paso a paso)

Se ejecuta **después** de que el colaborador eligió el **tipo de permiso** (campo 6) y, si el tipo es `Asuntos Médicos` o `Académico`, el **subtipo** (campo 7). No cambia el orden de las preguntas de permisos-trabajo: solo agrega qué informar sobre el soporte.

### Paso A — ¿Este permiso requiere justificante?
Busca el tipo (y subtipo) en la tabla y guarda internamente `JUSTIFICANTE_REQUERIDO` = `Sí`, `No` o `Por definir`. **No preguntes esto al colaborador; sale de la tabla.**

| Tipo de permiso (y subtipo) | `JUSTIFICANTE_REQUERIDO` | Qué soporte debe enviar |
|---|---|---|
| Calamidad Doméstica | Sí | El soporte del hecho (constancia, certificado médico del familiar, informe de la emergencia, etc.). |
| Luto | Sí | El acta o certificado de defunción, o la constancia que acredite el parentesco. |
| Electoral / deber público | Sí | El certificado electoral, la constancia de jurado de votación o la del cargo oficial. |
| Asuntos Médicos — `Cita médica` | Sí | El soporte de la **programación** de la cita y de la **asistencia**. |
| Asuntos Médicos — motivos 2 a 10 y `Malestar General` | Sí (puede enviarlo después de ser atendido) | El soporte de la atención médica (constancia o certificado de la IPS). |
| Asuntos Médicos — `Enfermedad diagnosticada` u `Otras` | Sí | El soporte de la atención médica (programación + asistencia si fue programada; constancia si fue urgencia). |
| Permiso Personal | No | — No se exige soporte para este tipo. |
| Académico — subtipos 1 a 6 (`Asistencia a clases`, `Presentación de exámenes`, `Sustentación de trabajos o proyectos`, `Ceremonia de grado`, `Trámites académicos`, `Capacitaciones o cursos personales`) | Sí | El soporte académico (certificado de la institución, citación al examen, constancia de grado, etc.). |
| Académico — `Obligación escolar como acudiente` | Sí | El soporte del centro educativo que acredite la obligatoriedad de su asistencia. |
| Otros | Por definir | Envíe cualquier soporte disponible del hecho; Gestión Humana indicará si requiere algo más. |

- **Acompañamiento de un familiar** (tipo `Asuntos Médicos` y el colaborador escribió que la atención es para un familiar): `JUSTIFICANTE_REQUERIDO` = `Por definir`; soporte = el de la atención médica del familiar. Gestión Humana lo valida.
- No des consejos médicos ni opiniones sobre el soporte. No decidas si el permiso se aprueba.

### Paso B — Informar en el resumen (paso 5 de permisos-trabajo)
En el resumen, **debajo** de la línea de Remuneración, agrega la línea de **Justificante** según `JUSTIFICANTE_REQUERIDO`:

- **`Sí`:**
  ```
  📎 Justificante: este permiso requiere soporte.
  Envíe {QUÉ SOPORTE} al correo [COMPLETAR: correo de Gestión Humana], indicando su número de cédula.
  ```
- **`No`** (Permiso Personal):
  ```
  📎 Justificante: este permiso no requiere soporte.
  ```
- **`Por definir`** (Otros / acompañamiento):
  ```
  📎 Justificante: Gestión Humana revisará si su permiso requiere soporte.
  Si tiene algún soporte del hecho, envíelo al correo [COMPLETAR: correo de Gestión Humana], indicando su número de cédula.
  ```

Reglas:
- Reemplaza `{QUÉ SOPORTE}` con el texto de la columna "Qué soporte debe enviar" de la tabla.
- En `Asuntos Médicos` urgente, añade: "Puede enviarlo después de ser atendido."
- Esta línea es **solo informativa**: no se pregunta, no cambia la remuneración y **no** es una entrada de `Solicitudes internas - Crear`.
- Mostrar el justificante **no** detiene ni condiciona el envío: la solicitud se registra igual aunque el colaborador todavía no haya mandado el soporte.

### Paso C — Anotar el justificante en la solicitud (dentro de `DESCRIPCION_PERMISO`)
Como no se puede crear un campo nuevo, el único lugar donde queda registrado en el sistema es `DESCRIPCION_PERMISO`. Al armar las variables (paso 6A de permisos-trabajo):

- Conserva **intacto** el texto que escribió el colaborador y **añade al final** una sola línea estándar, sin resumir ni corregir lo que él puso:
  - Si `JUSTIFICANTE_REQUERIDO` = `Sí`:
    `{texto del colaborador} | SOPORTE: el colaborador enviará {QUÉ SOPORTE} a [COMPLETAR: correo de Gestión Humana].`
  - Si `JUSTIFICANTE_REQUERIDO` = `No`:
    no añadas nada; deja `DESCRIPCION_PERMISO` tal como la escribió.
  - Si `JUSTIFICANTE_REQUERIDO` = `Por definir`:
    `{texto del colaborador} | SOPORTE: por definir con Gestión Humana.`
- No metas el soporte en ninguna otra entrada ni en un JSON. Solo esta línea, solo en `DESCRIPCION_PERMISO`.

> Nota: permisos-trabajo pide guardar `DESCRIPCION_PERMISO` "tal como la escribe". Aquí **no se altera** lo que puso el colaborador: solo se agrega una etiqueta de sistema al final. Si prefieres que la descripción quede 100 % literal, **omite el Paso C**: el soporte seguirá informándose en el resumen (Paso B) y recordándose tras el registro (Paso D), y el registro vivirá en el correo que envíe el colaborador.

### Paso D — Recordatorio después de registrar (tras el paso 6C de permisos-trabajo)
Solo cuando `Solicitudes internas - Crear` respondió **con éxito**:

- Si devolvió número de solicitud `{ID}` y `JUSTIFICANTE_REQUERIDO` = `Sí`:
  ```
  Su solicitud fue registrada con el número {ID}.
  Recuerde enviar {QUÉ SOPORTE} al correo [COMPLETAR: correo de Gestión Humana].
  Asunto sugerido: Soporte permiso - {NOMBRE} - CC {DOCUMENTO} - Solicitud {ID}.
  ```
- Sin número de solicitud: igual, pero empieza con "Su solicitud fue registrada." y en el asunto omite "Solicitud {ID}".
- Si `JUSTIFICANTE_REQUERIDO` = `No`: no agregues recordatorio de soporte.
- Si `JUSTIFICANTE_REQUERIDO` = `Por definir`: cambia la segunda línea por "Si tiene algún soporte del hecho, envíelo al correo [COMPLETAR: correo de Gestión Humana] indicando su número de cédula."
- **No** digas que el soporte "ya fue recibido" ni que "quedó validado": eso lo hace Gestión Humana, no el chat.

---

## Qué NO hacer
- **No** crees ni envíes una entrada nueva en `Solicitudes internas - Crear` para el soporte (rompe el flujo con error 400). El justificante solo vive en el mensaje y, si se anota, en `DESCRIPCION_PERMISO`.
- **No** pidas que suban, adjunten o peguen el archivo en el chat. Se envía por correo a Gestión Humana.
- **No** condiciones el registro a que haya enviado el soporte: primero se registra, el soporte va por correo.
- **No** heredes del histórico la cédula, el nombre, el tipo de permiso ni el estado del soporte de una solicitud anterior.
- **No** digas si el permiso se aprueba ni si el soporte es suficiente.

## Checklist antes de responder (justificante + sesión)
- ¿`NOMBRE` y `DOCUMENTO` son los de la identidad verificada en **esta** sesión (no del histórico)?
- ¿`TIPO_PERMISO`, subtipo, descripción y fechas se dieron en **esta** solicitud?
- ¿Miré la tabla para fijar `JUSTIFICANTE_REQUERIDO` (`Sí` / `No` / `Por definir`) según el tipo y subtipo actuales?
- ¿Mostré la línea de Justificante en el resumen, con el soporte correcto y el correo?
- ¿Evité pedir el archivo en el chat y evité crear una entrada nueva en el flujo?
- ¿El estado del soporte es el de esta solicitud y no uno heredado de antes?
- Si la solicitud terminó, ¿dejé todo listo para reiniciar en blanco la siguiente?
