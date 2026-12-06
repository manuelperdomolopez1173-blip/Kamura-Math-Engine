# Instalación — KAMURA 19.4.16 (HP Prime G1)

## Archivo que debes transferir

`source/KAMURA_v0.19.4.16_HP_PRIME_G1_SOURCE.txt`

Este archivo contiene el programa PPL completo. El paquete no incluye un binario compilado ni un lanzador independiente.

## Procedimiento recomendado

1. **Respalda tu calculadora.** Conserva cualquier versión previa de KAMURA y los programas personales antes de reemplazarlos.
2. Abre HP Connectivity Kit y conecta la HP Prime G1 mediante USB.
3. Importa/abre el archivo `.txt` de la carpeta `source/` como programa PPL, o utiliza el mecanismo de transferencia de programas PPL que ya tengas configurado.
4. Transfiere el programa a la calculadora. El programa principal exportado se llama `KAMURA` y también se proporciona el envoltorio `START`.
5. En la HP Prime, ejecuta `START()` o `KAMURA()`.
6. Comprueba que el menú principal muestra:
   - Botón A — Motores matemáticos
   - Botón B — Acerca de KAMURA
   - Botón C — Salir
7. Desde A, abre **Motores universitarios → Autodiagnóstico CAS**. En el equipo de referencia, la versión 19.4.16 reportó 34/34 pruebas de consistencia, 0 no aprobadas y 4/4 funciones CAS extendidas disponibles.
8. Continúa con el libro de ejercicios y la matriz CSV de `docs/` y `tests/`.

## Notas de prueba

- Registra el modelo exacto, firmware, fecha, modo angular y versión instalada.
- Para distinguir fallos, prueba primero una función en Resultado rápido y después en Desarrollo paso a paso cuando el menú ofrezca ambos modos.
- No cambies el código entre casos de una misma ronda de pruebas.
- Si aparece un error, registra el ID del libro, la entrada exacta, la pantalla de resultado y una fotografía.
- Una prueba interna del autodiagnóstico no sustituye la ejecución de los 194 casos manuales.

## Recursos

- Libro imprimible: `docs/KAMURA_19.4.16_LIBRO_DE_EJERCICIOS_Y_PRUEBAS.pdf`
- Libro editable: `docs/KAMURA_19.4.16_LIBRO_DE_EJERCICIOS_Y_PRUEBAS.docx`
- Matriz CSV: `tests/MATRIZ_DE_PRUEBAS_v0.19.4.16.csv`

**Precaución:** esta guía describe el procedimiento de transferencia del código fuente; el resultado de importación puede depender de la versión de Connectivity Kit y del flujo configurado en el equipo. Haz respaldo antes de cualquier sustitución.
