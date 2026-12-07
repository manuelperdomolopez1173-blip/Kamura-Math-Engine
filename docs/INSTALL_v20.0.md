# Instalación — KAMURA 20.0

## Antes de comenzar

1. Haz una copia de seguridad de la HP Prime con HP Connectivity Kit.
2. Conserva `KAMURA_v19.4.16_G1_BASELINE.txt` como referencia de retorno.
3. La fuente 20.0 es un archivo de texto PPL; no es un instalador binario.
4. Este procedimiento está orientado primero a HP Prime G1. No presupone compatibilidad G2.

## Transferencia

1. Abre HP Connectivity Kit y conecta la calculadora.
2. Abre el programa `Main(PPL)` en el editor PPL de la calculadora o en el flujo de edición que utilices.
3. Guarda una copia del código existente.
4. Sustituye el contenido completo de `Main(PPL)` por `source/KAMURA_v20.0_THE_ENDS_JOURNEY_HP_PRIME_G1_SOURCE.txt`. No pegues el nuevo código al final del anterior.
5. Ejecuta **Check** en el editor PPL.
6. Si la comprobación termina sin errores, transfiere/sincroniza el programa a la HP Prime y ejecútalo con el punto de entrada que ya uses (`KAMURA()` o `START()`, si corresponde a tu instalación).

## Primera ronda de comprobación

1. Comprueba que la pantalla de inicio abre.
2. Comprueba el menú principal: A (Motores matemáticos), B (Acerca de KAMURA), C (Salir).
3. Ejecuta Autodiagnóstico CAS y registra el resultado observado; no presupongas que la 20.0 repetirá el resultado de 19.4.16.
4. Ejecuta los casos del libro en orden, primero Resultado rápido y después Desarrollo paso a paso donde corresponda.
5. Para SHIFT + SIN/COS/TAN, comprueba las teclas físicas en tu modelo y firmware.
6. Registra modelo, firmware, modo angular, entrada exacta, salida y foto para cada incidencia.

## Si aparece un error

- No continúes con una prueba de motor si `Check` falla.
- Registra el número de línea y la captura del mensaje.
- Conserva la fuente exacta y no mezcles fragmentos de versiones distintas.
- Restaura el respaldo 19.4.16 si necesitas volver a la compilación que ya habías probado.

## Archivos de esta publicación

- Fuente candidata: `source/KAMURA_v20.0_THE_ENDS_JOURNEY_HP_PRIME_G1_SOURCE.txt`
- Base anterior: `source/KAMURA_v19.4.16_G1_BASELINE.txt`
- Libro: `docs/KAMURA_20.0_LIBRO_DE_EJERCICIOS_Y_PRUEBAS.pdf` / `.docx`
- Matriz: `tests/MATRIZ_DE_PRUEBAS_210_CASOS.csv`
