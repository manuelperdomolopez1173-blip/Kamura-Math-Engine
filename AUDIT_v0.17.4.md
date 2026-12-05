# KAMURA v0.17.4 — Audit note

## Applied

1. `PME_SHOW_STEP` now displays `ESPACIO: Siguiente` or `ESPACIO: Finalizar` and waits for the HP Prime space-key event (`GETKEY == 49`) or ESC (`GETKEY == 4`).
2. The handler is scoped to the procedure-step screen; no global key mapping was added.
3. Pending key events are drained before waiting, so the key used to enter the procedure should not be consumed as the next-step action.
4. The Operation Free preview already has its own local space/ESC handler and remains unchanged.

## Findings / unresolved

- The submitted source already normalizes `×`, `·`, `∙` to `*` and preserves the variable `x`; it does not contain the previously suspected blanket `x`-to-multiplication replacement.
- `PME_FREE_RUN` rejects input before preview when either `PME16_PARSE_CHECK(normalized)` or `PME_FREE_VALIDATE_INPUT(normalized)` returns false. The current generic message hides which gate rejected the expression.
- No parser behavior was altered in this release because the exact failing expression from the physical calculator was not supplied, and changing parser acceptance without reproducing it could admit malformed expressions or damage valid CAS input.
- The splash screen and About screen still use ENTER/ESC. They were intentionally not changed: the requested SPACE behavior was limited to Operation Free confirmation and developed-procedure screens.

## Verification limits

This is a source-level patch and static audit, not a successful PPL compile or physical-device certification. Confirm on the calculator that SPACE advances/finalizes a procedure and ESC exits it. Then reproduce the Operation Free failure with the exact expression typed and, if possible, run `PME16_SELFTEST()` to identify whether the validator tests pass on the physical device.
