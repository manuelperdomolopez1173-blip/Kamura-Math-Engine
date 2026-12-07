# Incidencias reportadas y tratamiento en KAMURA 20.0

Esta lista vincula las observaciones del usuario con los cambios y casos del libro. No sustituye la ejecución en calculadora.

| Caso | Tratamiento incluido en v20.0 / libro |
|---|---|
| 03-02 | Se explica la diferencia entre muestras laterales a distancia finita y valor exacto del límite. |
| 03-03 | Se contrasta la derivada del cúbico con su expresión analítica para evitar presentar 7.0000001 como exacto. |
| 03-CAS-02 | Se mantiene la segunda derivada en forma simbólica `2*exp(x)*cos(x)`. |
| 03-CAS-03 | Se espera forma simplificada `60*x^2`. |
| 03-CAS-06 | Se espera la constante de integración `+C`. |
| 05-4X4-02 a 04 | Se explican los 16 campos, el orden por filas y la captura aparte del escalar. |
| 09-03 | Se añade una ruta conservadora de L’Hôpital para el caso polinómico 0/0 cubierto y el libro exige revisar el paso a paso. |
| 09-07 | Se diferencia insertar variables de asignarles valores; se documenta el ejemplo que produce 14. |
| 09-08 | Se aclara que una equivalencia por CAS no debe rotularse como verificación independiente. |
| 09-14 | Se incluye `e` en el catálogo F5 de constantes. |
| 09-15 | Se distingue `log10()` de `ln()` y se documenta la normalización del editor. |
| 10-DIF-05 | Se reconoce `-2*x/(2*y)` como equivalente a `-x/y`, conservando `y!=0`. |
| 10-DIF-07 | Se aclara el polinomio de Taylor y se separa el término de resto. |
| 10-DIF-08 | Se registra el resultado numérico con tolerancia `1e-5`. |

## Adiciones solicitadas

- F5 Más > Constantes y símbolos > Constantes / Operadores.
- SHIFT + SIN/COS/TAN para `asin`/`acos`/`atan` en Operación Libre.
- Historial, precisión, detección de variables y comparación de expresiones.

Los casos del libro deben ejecutarse y marcarse como Pasa/Falla/Repetir. La incorporación del cambio en el código no equivale por sí misma a una prueba exitosa.
