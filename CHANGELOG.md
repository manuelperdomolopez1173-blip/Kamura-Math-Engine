# Changelog

## v0.19.4.16 — Integración universitaria y autodiagnóstico

- Se integra el menú principal de tres opciones: Botón A (Motores matemáticos), Botón B (Acerca de KAMURA) y Botón C (Salir).
- Se conserva la navegación por las diez áreas principales de motores matemáticos.
- Se agrupan motores universitarios de álgebra simbólica, cálculo diferencial, cálculo integral y cálculo multivariable, además del autodiagnóstico CAS.
- El autodiagnóstico reportó 34/34 pruebas de consistencia, 0 no aprobadas y 4/4 funciones CAS extendidas disponibles en una HP Prime G1 física, según resultado compartido por el usuario.
- Se añade un libro de 194 casos manuales organizados en 20 secciones y una matriz CSV para registrar resultados por menú y submenú.
- La batería manual amplía el alcance del autodiagnóstico: no se afirma que los 194 casos estén ya ejecutados.
- Se conserva la licencia, las condiciones adicionales, los recursos gráficos y el historial de fuentes anteriores.

## Validación y alcance de la versión 19.4.16

- Resultado comunicado en el dispositivo de referencia: 34/34 pruebas internas y 4/4 comprobaciones de disponibilidad CAS.
- La ejecución individual de las 194 pruebas manuales queda como actividad de validación posterior.
- La forma textual de resultados CAS puede variar por la representación simbólica; comprobar equivalencia, dominios y restricciones cuando el caso lo indique.

---


## v0.17.5 — Wilds Edition / Space Navigation

- Changed the shared developed-procedure screen (`PME_SHOW_STEP`) from `OK/ENTER` to `ESPACIO` for both advancing and finishing a procedure.
- Bound the space-key action locally to `PME_SHOW_STEP` only; ESC continues to exit the procedure.
- Drains pending key events before waiting, preventing the key used to open a procedure from accidentally advancing its first step.
- Kept the existing Operation Free preview's space-to-continue behavior local to that preview screen.
- Preserved the existing Magnamalo pixel-art splash, mathematical modules, and calculation routes.

## Validation status

- Static source inspection and patch consistency checks completed.
- Not compiled or runtime-tested on an HP Prime emulator or physical calculator in this turn. Physical confirmation of the space-key event remains required.
- The reported Operation Free rejection is not claimed fixed by this navigation-only patch. The supplied source already preserves `x` in `PME_FREE_NORMALIZE`; the rejection occurs in the combined `PME16_PARSE_CHECK` / `PME_FREE_VALIDATE_INPUT` gate and needs a reproducible exact input plus on-device confirmation before a safe parser change is made.

## v0.17.5
- Normalización global de la barra espaciadora a ENTER en las rutinas de teclado (WAIT y GETKEY).
- ESC conserva la salida/cancelación.
- El editor de expresiones también recibe ESPACIO como ENTER/confirmar.
