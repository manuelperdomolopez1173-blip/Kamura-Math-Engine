# KAMURA Math Engine — 20.0 “The End’s Journey”

**Objetivo principal:** HP Prime G1 (PPL + CAS integrado).  
**Estado:** candidato de cierre; la validación física de la versión 20.0 sigue pendiente.  
**Autor original del proyecto:** **SoldKratosX**.

![Icono pixel art de KAMURA](assets/KAMURA_PIXEL_ICON_PREVIEW_152x152.png)

KAMURA es un motor matemático independiente para HP Prime. La versión 20.0 conserva el núcleo de la 19.4.16 y suma correcciones puntuales, herramientas de edición y utilidades de presentación. El objetivo de esta entrega es cerrar la experiencia sin reemplazar los motores heredados que ya estaban funcionando.

> **Importante sobre el estado:** en la HP Prime G1 del usuario se reportó el autodiagnóstico de KAMURA 19.4.16 con 34/34 pruebas simbólicas y 4/4 indicadores de disponibilidad CAS. Ese resultado pertenece a la 19.4.16. La fuente 20.0 ha pasado una revisión estática local, pero todavía debe compilarse y probarse físicamente en la G1. Los 210 casos del libro son una batería pendiente de ejecución; no se presentan como 210 pruebas aprobadas.

## Menú principal

- **Botón A — Motores matemáticos:** Aritmética, Álgebra, Cálculo, Geometría, Álgebra lineal, Estadística, Avanzado, Gráficas, Operación libre, Motores universitarios y Herramientas KAMURA.
- **Botón B — Acerca de KAMURA:** identificación de la edición y aviso de gratuidad. La historia y los créditos completos están en esta documentación del repositorio.
- **Botón C — Salir:** termina KAMURA y devuelve el control a la calculadora.

## Cambios principales de 20.0

- Se conserva el evaluador heredado `PME_FREE_EVAL()` y el autodiagnóstico `K19_SELFTEST()` de la base 19.4.16.
- Ajustes de los casos reportados de límites, derivadas, integrales y presentación algebraica.
- Ruta conservadora de L’Hôpital para cocientes polinómicos de hasta grado 2 en la variable `x`; no pretende resolver todos los límites posibles.
- Mejoras de instrucciones para matrices 4×4: captura de 16 valores por matriz, orden por filas, captura separada del escalar.
- **F5 Más:** variables, funciones trigonométricas, logaritmos/raíces, álgebra/CAS, sumatorias, constantes/símbolos, operadores, borrar expresión e historial.
- Catálogo F5 de constantes/símbolos: `e`, `pi`, `i`, `euler_gamma`, `infinity`, `tau` como `2*pi`, `phi` como `(1+sqrt(5))/2`, radicales frecuentes y `k`.
- **SHIFT + SIN/COS/TAN:** inserción de `asin()`, `acos()` y `atan()` en el editor de Operación Libre.
- Herramientas KAMURA: presentación exacta/decimal (2–12 cifras), historial reciente, detección de variables de una letra y comparación simbólica CAS.
- La pantalla About se mantiene compacta; el historial del proyecto y la atribución detallada se conservan aquí, no en la pantalla de la calculadora.

## Alcance y límites conocidos

- **Plataforma:** prioridad HP Prime G1. No se declara compatibilidad validada con G2 ni con todos los firmwares.
- **Teclado:** las asignaciones de SHIFT requieren comprobarse en el teclado físico y el firmware de destino.
- **Historial:** memoria de operaciones recientes de la sesión/programa; no se promete persistencia tras reiniciar la calculadora.
- **Detección de variables:** identifica símbolos libres de una letra, reservando `e` y `i` como constantes.
- **Comparación de expresiones:** confirmación simbólica por CAS; deben conservarse las restricciones del dominio original.
- **Precisión decimal:** es una forma de presentación, no un cambio en la precisión interna del CAS; resultados simbólicos se dejan en forma simbólica.
- **Gráficas, EDO numéricas e integrales aproximadas:** requieren validación de pantalla y tolerancias en dispositivo.
- **Autodiagnóstico 4/4:** indica disponibilidad detectada de comandos CAS, no certifica todos sus argumentos o resultados.

## Instalación

Consulta [`docs/INSTALL_v20.0.md`](docs/INSTALL_v20.0.md). El archivo que debe transferirse como programa PPL es:

`source/KAMURA_v20.0_THE_ENDS_JOURNEY_HP_PRIME_G1_SOURCE.txt`

Se recomienda guardar una copia de la 19.4.16 antes de sustituir `Main(PPL)`.

## Pruebas

- Libro imprimible: [`PDF`](docs/KAMURA_20.0_LIBRO_DE_EJERCICIOS_Y_PRUEBAS.pdf)
- Libro editable: [`DOCX`](docs/KAMURA_20.0_LIBRO_DE_EJERCICIOS_Y_PRUEBAS.docx)
- Matriz de casos: [`CSV — 210 casos`](tests/MATRIZ_DE_PRUEBAS_210_CASOS.csv)
- Procedimiento y registro: [`tests/README.md`](tests/README.md)

El libro contiene **210 casos en 21 apartados de prueba**. Ejecutarlos todos en la HP Prime G1 es el paso pendiente para cerrar la validación funcional de la versión 20.0.

## Historia y atribución

Consulta [`docs/PROJECT_HISTORY.md`](docs/PROJECT_HISTORY.md). KAMURA evolucionó de PRIME MATH ENGINE (PME) al nombre KAMURA. Se conserva el crédito al autor original **SoldKratosX** conforme a la licencia y las condiciones adicionales.

## Licencia y uso gratuito

Este repositorio incluye el texto original de **PolyForm Noncommercial License 1.0.0** (`LICENSE`) y las **Condiciones adicionales de KAMURA** (`KAMURA-ADDITIONAL-TERMS.md`). Ambos documentos aplican conjuntamente.

- KAMURA y sus versiones modificadas deben ofrecerse gratuitamente; no se permite cobrar por descarga, acceso, copia, distribución ni reventa.
- La atribución visible a **SoldKratosX** y el aviso obligatorio deben conservarse.
- Las versiones derivadas deben identificar sus cambios y no presentarse como versiones oficiales respaldadas por el autor.
- **No se presenta como software de código abierto según la definición OSI**; la licencia es no comercial y contiene condiciones adicionales.

Aviso requerido: `Required Notice: Copyright (c) 2026 SoldKratosX — KAMURA Math Engine.`

## Marcas y materiales de terceros

KAMURA es independiente y no está afiliado, patrocinado ni aprobado por HP. El material visual inspirado en Magnamalo es fan art no oficial; no implica afiliación con Capcom ni concede derechos sobre sus marcas o personajes.
