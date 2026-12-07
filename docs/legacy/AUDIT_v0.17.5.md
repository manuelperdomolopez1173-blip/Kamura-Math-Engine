# Auditoría de cambios — KAMURA v0.17.5

- Fuente base: KAMURA v0.17.4 SPACE_NAV.
- Se normalizaron los códigos de ESPACIO (49) a ENTER (30) en todas las lecturas de teclado localizadas mediante `WAIT` y `GETKEY`.
- Se actualizaron las condiciones de espera que antes buscaban el código 49, para que acepten el código normalizado 30.
- El editor de expresiones procesa ESPACIO como ENTER/confirmación.
- ESC (4) se conserva como salida/cancelación.

**Alcance:** cubre las rutinas de teclado implementadas en KAMURA. No intercepta diálogos nativos del sistema de la HP Prime que no pasan por `WAIT`/`GETKEY`.

**Validación:** revisión estática de todas las apariciones `WAIT`/`GETKEY` y consistencia de condiciones. No se ha ejecutado en una HP Prime física en esta sesión.
