# Changelog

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
