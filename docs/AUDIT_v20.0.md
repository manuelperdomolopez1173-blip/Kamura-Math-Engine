# Auditoría de fuente — KAMURA 20.0

## Resumen

La fuente `KAMURA_v20.0_THE_ENDS_JOURNEY_HP_PRIME_G1_SOURCE.txt` fue sometida a revisión estática local. Esta revisión inspecciona estructura y consistencia del texto PPL; **no equivale a compilar ni ejecutar en una HP Prime**.

| Comprobación estática | Resultado |
|---|---:|
| Declaraciones de procedimientos | 147 |
| Nombres de procedimiento duplicados | 0 |
| Declaraciones `LOCAL` inspeccionadas | 283 |
| Máximo de variables por declaración `LOCAL` | 8 |
| Declaraciones `LOCAL` por encima de 8 | 0 |
| Llamadas `PME_SHOW_STEP` inspeccionadas | 245 |
| Llamadas `PME_SHOW_STEP` con aridad distinta de 10 | 0 |
| Errores de delimitadores | 0 |
| Referencias de procedimiento `K20_` sin resolver | 0 (la variable global `K20_HISTORY` se excluye del conteo de procedimientos) |
| `PME_FREE_EVAL()` idéntico al baseline 19.4.16 | Sí |
| `K19_SELFTEST()` idéntico al baseline 19.4.16 | Sí |

## Qué se preserva

- La función `PME_FREE_EVAL()` se conservó byte por byte respecto al archivo base 19.4.16.
- `K19_SELFTEST()` se conservó byte por byte. La prueba 34/34 reportada por el usuario pertenece al baseline 19.4.16; KAMURA 20.0 aún debe ejecutar su propio diagnóstico en hardware.
- Se mantienen los motores y menús preexistentes, incluida la estructura A/B/C.

## Capas añadidas

- Editor F5: constantes matemáticas y operadores.
- Atajos SHIFT para funciones trigonométricas inversas en Operación Libre.
- Herramientas de precisión exacta/decimal, historial, detección de variables y comparación simbólica CAS.
- Ajustes puntuales de límites, cálculo y presentación para los casos reportados.
- Instrucciones ampliadas para la entrada de matrices 4×4.

## Validación pendiente en dispositivo

1. Ejecutar Check/compilación de la fuente completa en HP Prime G1.
2. Comprobar los menús A/B/C y la navegación.
3. Ejecutar el autodiagnóstico integrado de 34 pruebas y registrar la salida real.
4. Ejecutar los 210 casos del libro, incluidos los negativos y los casos de teclado físico.
5. Verificar SHIFT + SIN/COS/TAN en el hardware/firmware concreto.
6. Probar el rendimiento y la memoria al realizar operaciones con expresiones grandes.

**No se afirma que los 210 casos estén aprobados, ni que esta fuente esté certificada en hardware.**
