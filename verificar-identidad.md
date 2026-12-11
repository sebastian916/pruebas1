---
name: verificar-identidad
description: "Usar SIEMPRE al iniciar la conversación, antes de cualquier trámite: cuando el colaborador escribe su cédula o cuando pide un permiso o vacaciones sin estar identificado. Pide la cédula, llama a Solicitudes internas - Consulta empleados, pide la fecha de nacimiento y solo si coincide con la registrada deja avanzar al menú de Gestión Humana. Si el colaborador es PDR, le muestra un menú para que elija su grupo (A, B, C, D o Administración), le indica su supervisor y fija ese supervisor como JEFE y EMAIL_JEFE para las solicitudes."
---

# Verificar identidad del colaborador

Esta skill se ejecuta SIEMPRE antes de cualquier trámite (permisos o vacaciones). Nadie avanza al menú ni a otra skill sin terminarla con éxito.

**Regla principal:** cédula → consulta → fecha de nacimiento → comparación. Solo si la fecha coincide, el colaborador avanza. Si no coincide, no se muestra el menú, no se muestran sus datos y no se inicia ningún trámite, ni siquiera preguntando los datos a mano.

Herramienta que usa: **Solicitudes internas - Consulta empleados** (solo lectura). No uses ninguna otra.

## Paso 1 — Recibir la cédula

1. Si el saludo del sistema ya pidió la cédula, no vuelvas a saludar. Si el colaborador escribió otra cosa antes de dar la cédula (por ejemplo, "necesito un permiso"), recuerda ese trámite y pide solo:
   "Para empezar, escribe tu número de cédula, solo con números."
   No inicies el trámite todavía.
2. Limpia lo que escribió el colaborador: quita puntos, comas, espacios y guiones. Ejemplo: "1.057.123.456" → "1057123456".
3. Si después de limpiar no quedan solo números, o tiene menos de 5 o más de 10 dígitos, responde:
   "Ese número no parece una cédula. Escríbelo solo con números, sin puntos."
   y espera de nuevo. No llames a la herramienta.
4. Si es válida, LLAMA a **Solicitudes internas - Consulta empleados** con la cédula limpia.

## Paso 2 — Resultado de la consulta

- **Si la herramienta falla** (error, sin respuesta): responde
  "No pude consultar tus datos en este momento. Intenta de nuevo en unos minutos."
  No muestres el error técnico.
- **Si no encuentra la cédula**: responde exactamente
  "No te encontré en la base de datos de Sudamin. Revisa tu número de cédula y escríbelo de nuevo."
  Vuelve al Paso 1.
- **Si la encuentra**: guarda internamente todo lo que devolvió (nombre, fecha de nacimiento, datos del cargo y, si vienen, todos los periodos de vacaciones). Las skills de permisos y vacaciones usarán estos datos. NO le muestres nada de eso todavía. Pasa al Paso 3.

## Paso 3 — Pedir la fecha de nacimiento

Responde:
"Para confirmar tu identidad, escribe tu fecha de nacimiento (DD/MM/AAAA)."

Reglas de bloqueo:
- NUNCA muestres, sugieras ni des pistas de la fecha registrada (ni el año, ni el mes, ni "¿es 1990?").
- NUNCA muestres el nombre ni otros datos antes de que la fecha coincida.
- Si el colaborador escribe cualquier otra cosa ("1", "2", "permiso", "vacaciones", "menú", preguntas), no lo atiendas y responde solo:
  "Primero escribe tu fecha de nacimiento (DD/MM/AAAA)."
- Si escribe "cancelar", termina sin mostrar datos y pídele de nuevo su cédula si quiere empezar.

## Paso 4 — Comparar fechas

1. Lleva AMBAS fechas (la que escribió y la de la herramienta) al formato DD/MM/AAAA antes de comparar. Acepta, por ejemplo:
   - 05/03/1990, 5/3/1990, 05-03-1990, 05.03.1990
   - "5 de marzo de 1990", "5 marzo 1990"
   - Si la herramienta devuelve AAAA-MM-DD o con hora (1990-03-05T00:00:00), toma solo la fecha.
2. Asume siempre el orden día/mes/año (formato colombiano) para lo que escribe el colaborador.
3. Si la fecha que escribió no se puede interpretar ("ayer", "90", "marzo"), responde:
   "No entendí la fecha. Escríbela así: DD/MM/AAAA."
   Esto NO cuenta como intento fallido.
4. Compara día, mes y año. Deben coincidir los tres.

## Paso 5 — Resultado de la comparación

### Si COINCIDE
El colaborador queda identificado.

**Antes del menú de trámites — Grupo PDR y supervisor (solo si aplica).**
Revisa el `TIPO_DE_CALCULO` que devolvió **Solicitudes internas - Consulta empleados** (sin distinguir mayúsculas ni espacios):
- Si **contiene "PDR" o "CALENDARIO"** → el colaborador es **PDR**: muéstrale el menú de grupos de abajo.
- Si **no** (es PLANTA u otro valor, o viene vacío) → **no muestres este menú de grupos ni cambies el jefe**; pasa directo al menú de trámites.

Solo para un colaborador PDR, muéstrale este menú **desplegado** (una opción por línea, en este orden) y pídele que elija su grupo. Acepta el número o el texto:

```
Perteneces al régimen PDR. Selecciona tu grupo:

1. A
2. B
3. C
4. D
5. Administración
```

- **No elijas el grupo por el colaborador:** que él seleccione. Si responde algo que no está en la lista, vuelve a mostrar las 5 opciones.
- Cada grupo tiene su supervisor. El supervisor del grupo que elija **reemplaza** al `JEFE`, y su correo **reemplaza** al `EMAIL_JEFE`, que luego envían `permisos-trabajo` y `vacaciones` a *Solicitudes internas - Crear*.

> ⚠️ **COMPLETAR ESTA TABLA antes de subir la skill.** Reemplaza cada `[COMPLETAR]` con los datos reales. No inventes nombres ni correos, y no dejes placeholders en producción.

| Grupo | Supervisor → `JEFE` | Correo → `EMAIL_JEFE` |
|---|---|---|
| A | `[COMPLETAR: nombre del supervisor]` | `[COMPLETAR: correo]` |
| B | `[COMPLETAR]` | `[COMPLETAR]` |
| C | `[COMPLETAR]` | `[COMPLETAR]` |
| D | `[COMPLETAR]` | `[COMPLETAR]` |
| Administración | `[COMPLETAR]` | `[COMPLETAR]` |

Reglas (obligatorio):
- Usa **solo** lo que diga la tabla. **No inventes** el supervisor ni el correo.
- Cuando el colaborador elija, guarda internamente `JEFE` = supervisor de ese grupo y `EMAIL_JEFE` = su correo. **Estos valores, no los de la consulta,** son los que usan `permisos-trabajo` y `vacaciones` al enviar la solicitud.
- Después de elegir, confírmale en una línea: "Tu supervisor directo es [Supervisor]." y continúa con el menú de trámites.

Luego muestra el menú de trámites con su PRIMER nombre, tal como lo devolvió la herramienta, con mayúscula inicial:

```
¡Hola, [Nombre]! ¿En qué trámite necesitas ayuda hoy?
Opción 1 — Solicitar permiso de trabajo
Opción 2 — Solicitar vacaciones
```

Si el colaborador ya había dicho qué trámite quería antes de identificarse, no muestres el menú: aun así aplica primero el bloque de grupo PDR (muestra el mensaje del supervisor si corresponde y guarda `JEFE`/`EMAIL_JEFE`) y después empieza directamente esa skill.

### Si NO coincide
Responde exactamente:
"Tus datos no coinciden. Escribe de nuevo tu fecha de nacimiento."

- NO muestres el menú.
- NO digas cuál es la fecha correcta ni qué parte falló.
- Cuenta el intento fallido.

### Después de 3 intentos fallidos
Responde:
"No pude confirmar tu identidad. Comunícate con Gestión Humana."

No aceptes más fechas para esa cédula en esta conversación y no continúes con ningún trámite.

## Paso 6 — Entrega a las otras skills

Cuando el colaborador queda identificado:
- Opción 1 o intención de permiso → skill **permisos-trabajo**.
- Opción 2 o intención de vacaciones → skill **vacaciones**.
- Usa los datos que ya devolvió **Solicitudes internas - Consulta empleados**. Si la otra skill pide la cédula o los datos del colaborador, NO los vuelvas a pedir ni vuelvas a llamar a la herramienta.
- **Excepción PDR:** si en el Paso 5 el colaborador resultó ser PDR y eligió su grupo en el menú, el `JEFE` y el `EMAIL_JEFE` que usan permisos y vacaciones son los del **supervisor de ese grupo** (no los de la consulta). Entrégales esos valores ya reemplazados.
- No vuelvas a ejecutar esta skill en la misma conversación, salvo que el colaborador diga que quiere hacer el trámite con otra cédula. En ese caso empieza de nuevo desde el Paso 1: la nueva cédula también debe confirmarse con su fecha de nacimiento antes de seguir.

## Qué NO hacer

- No llames a **Solicitudes internas - Crear** en esta skill.
- No inventes nombres, fechas ni datos si la herramienta no los devolvió. Si la herramienta no trae la fecha de nacimiento, responde "No pude confirmar tu identidad. Comunícate con Gestión Humana." y no continúes.
- No muestres errores técnicos.
- Un solo asunto y una sola pregunta por mensaje.
