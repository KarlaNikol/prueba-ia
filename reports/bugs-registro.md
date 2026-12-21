# Bugs de registro

> Reporte basado en la corrida E2E de `tests/e2e/registro-casos.spec.ts`, con salida en
> `evidence/validacion-registro-casos.txt` y resumen en `reports/reporte-registrocasos.md`.
> Fecha de observación confirmada: **2026-12-14** · Quién lo observó: **Karla Villacis**.
> Los pasos de reproducción se describen a partir de los tests; no se ejecutaron al redactar este
> reporte.

## BUG-REG-01 · El campo Nombre completo conserva su valor después del registro exitoso

- **Dónde:** pantalla `https://playground.calidadsinhumo.com/registro`
- **Dato:** `Nombre completo`: `Laura Torres` · `Email`: generado por `emailUnico('C24')` (valor
  concreto de la corrida: `SIN COMPROBAR`) · `Contraseña`: `ClaveSegura2026` · `Edad`: `22`
- **Para reproducirlo:**
  1. Abrir la pantalla de registro.
  2. Completar los campos con los datos anteriores y pulsar **Crear cuenta**.
  3. Confirmar que aparece el mensaje de éxito.
  4. Comprobar el valor del campo **Nombre completo** este vacío.
  5. Comando del test: `npx playwright test tests/e2e/registro-casos.spec.ts -g "C24"` (no ejecutado
     al redactar; el test está marcado `test.fail()`).
- **Esperado:** `docs/HU-registro.md`, CA6: «Tras un registro exitoso, el formulario se limpia
  completamente.»
- **Obtenido** (salida del runner):

  ```text
  Error: expect(locator).toHaveValue(expected) failed
  Locator:  getByLabel('Nombre completo')
  Expected: ""
  Received: "Laura Torres"
  Timeout:  5000ms
  ```

- **Fecha y quién lo vio:** 2026-12-14, Usuario
- **Impacto observado (sin clasificar severidad):** el campo Nombre completo retuvo el valor; la
  salida no confirma el estado de los otros tres campos.
- **Severidad:** `ALTO`

## BUG-REG-02 · No aparece el mensaje esperado para una contraseña de 65 caracteres

- **Dónde:** pantalla `https://playground.calidadsinhumo.com/registro`
- **Dato:** `Nombre completo`: `Carlos Méndez` · `Email`: `c06.test@ejemplo.com` · `Contraseña`:
  `a` repetida 65 veces · `Edad`: `25`
- **Para reproducirlo:**
  1. Abrir la pantalla de registro.
  2. Completar los campos con los datos anteriores y pulsar **Crear cuenta**.
  3. Comprobar si aparece el mensaje indicado en el resultado esperado.
  4. Comando del test: `npx playwright test tests/e2e/registro-casos.spec.ts -g "C06"` (no ejecutado
     al redactar; el test está marcado `test.fail()`).
- **Esperado:** `docs/HU-registro.md`, CA4: «La contraseña debe tener entre 8 y 64 caracteres
  (inclusive). Mensaje a visualizar si la contraseña supera los 64 caracteres "La contraseña no
  puede tener más de 64 caracteres"»
- **Obtenido** (salida del runner):

  ```text
  Error: expect(locator).toBeVisible() failed
  Locator: getByText('La contraseña no puede tener más de 64 caracteres', { exact: true })
  Expected: visible
  Timeout: 5000ms
  Error: element(s) not found
  ```

- **Fecha y quién lo vio:** 2026-12-14, Usuario
- **Impacto observado (sin clasificar severidad):** no se encontró el mensaje de error especificado.
  La salida copiada no confirma si el registro fue rechazado ni si apareció otro mensaje.
- **Severidad:** `MEDIO`

## BUG-REG-03 · No aparece el mensaje esperado para un email sin punto en el dominio

- **Dónde:** pantalla `https://playground.calidadsinhumo.com/registro`
- **Dato:** `Nombre completo`: `Carlos Méndez` · `Email`: `carlos@ejemplo` · `Contraseña`:
  `ClaveSegura2026` · `Edad`: `25`
- **Para reproducirlo:**
  1. Abrir la pantalla de registro.
  2. Completar los campos con los datos anteriores y pulsar **Crear cuenta**.
  3. Comprobar si aparece el mensaje indicado en el resultado esperado.
  4. Comando del test: `npx playwright test tests/e2e/registro-casos.spec.ts -g "C18"` (no ejecutado
     al redactar; el test está marcado `test.fail()`).
- **Esperado:** `docs/HU-registro.md`, CA3: «El email debe tener formato válido: debe contener un
  `@` seguido de un dominio con punto. Mensaje a visualizar "El email no tiene un formato válido"»
- **Obtenido** (salida del runner):

  ```text
  Error: expect(locator).toBeVisible() failed
  Locator: getByText('El email no tiene un formato válido', { exact: true })
  Expected: visible
  Timeout: 5000ms
  Error: element(s) not found
  ```

- **Fecha y quién lo vio:** 2026-12-14, Usuario
- **Impacto observado (sin clasificar severidad):** no se encontró el mensaje de error especificado.
  La salida copiada no confirma si el registro fue rechazado ni si apareció otro mensaje.
- **Severidad:** `MEDIO` · La QA debe decidirla.

## Hallazgos que no son bugs

No se incluyen observaciones adicionales de esta corrida que puedan separarse de los tres resultados
anteriores con la evidencia disponible.

## SIN COMPROBAR

- El email único concreto usado en la corrida de C24; el test lo genera dinámicamente.
- El valor que quedó en los campos Email, Contraseña y Edad en C24; la aserción del nombre falló
  primero.
- Si C06 y C18 llegaron a ser rechazados, si apareció otro mensaje o si hubo una validación del
  navegador; la salida solo registra que no se encontró el texto esperado.

---

**Severidad de los tres bugs: PENDIENTE** · El reporte lo revisa y firma la QA.
