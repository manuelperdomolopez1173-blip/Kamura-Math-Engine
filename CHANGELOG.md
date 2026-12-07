# CHANGELOG — KAMURA Math Engine

## 20.0 — The End’s Journey

### Compatibilidad y preservación
- Se utiliza KAMURA 19.4.16 como base de trabajo.
- Se conservan sin modificación `PME_FREE_EVAL()` y `K19_SELFTEST()` respecto del archivo base 19.4.16.
- Se mantiene el menú principal Botón A / Botón B / Botón C.
- Prioridad de destino: HP Prime G1; G2 queda pendiente de prueba.

### Correcciones y mejoras
- Se ajusta la presentación del límite numérico para distinguir el valor del límite y las muestras a distancia finita.
- Se refuerza el caso de derivada numérica del polinomio cúbico y su contraste con la derivada analítica.
- Se normalizan las salidas simbólicas de derivadas sucesivas y se conserva la variable minúscula.
- Se incorpora la constante `+C` al presentar integrales indefinidas en el desarrollo de Operación Libre.
- Se añade una ruta conservadora de L’Hôpital para cocientes polinómicos 0/0 de grado <=2 en `x`, con verificación del candidato antes de presentar el desarrollo.
- Se aclaran los pasos de entrada para matrices 4×4, incluyendo el orden por filas y el tratamiento de escalares.
- Se distingue logaritmo natural `ln()` de logaritmo decimal `log10()` en el editor de Operación Libre.
- Se normaliza la presentación de derivación implícita y de la serie de Taylor de `sin(x)/x`.
- Se aclaran los mensajes para resultados CAS que no tienen verificación independiente.

### Editor y herramientas
- F5 Más incorpora el submenú “Constantes y símbolos”, con constantes matemáticas y operadores.
- F5 incluye el acceso a historial y el borrado completo de la expresión.
- SHIFT + SIN/COS/TAN inserta `asin()`, `acos()` y `atan()` en el editor de Operación Libre.
- Se añade selector de presentación exacta/decimal.
- Se añade historial reciente de operaciones.
- Se añade detección de variables simbólicas de una letra, reservando `e` e `i`.
- Se añade comparación de expresiones por simplificación CAS, con advertencia para revisar dominios.

### Documentación y pruebas
- Se prepara un libro con 210 casos organizados en 21 apartados de prueba.
- Se incluye matriz CSV para registrar resultados y observaciones.
- La historia del proyecto, créditos y compatibilidad se mantienen en el repositorio GitHub, no en la pantalla About de la calculadora.

### Estado de validación
- Revisión estática local: sin procedimientos duplicados; declaraciones `LOCAL` dentro del límite observado; llamadas `PME_SHOW_STEP` con aridad esperada; delimitadores balanceados.
- No se ha compilado físicamente esta fuente en una HP Prime G1 en este entorno.
- El resultado 34/34 y 4/4 informado por el usuario pertenece a la versión 19.4.16 y no certifica automáticamente la 20.0.
- Los 210 casos siguen pendientes de ejecución en hardware.

## Historial anterior

Las notas de auditoría y los instaladores de 0.17.3–0.17.5 se conservan en `docs/legacy/`. Las fuentes anteriores se conservan en `source/` para trazabilidad.
