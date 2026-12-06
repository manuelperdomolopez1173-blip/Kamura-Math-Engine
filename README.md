# KAMURA Math Engine — 19.4.16

**Motor matemático para HP Prime G1**  
**Autor original:** SoldKratosX  
**Versión incluida:** `v0.19.4.16`  
**Identidad visual:** Wilds Edition

![Icono pixel art de KAMURA](assets/KAMURA_PIXEL_ICON_PREVIEW_152x152.png)

KAMURA es un motor matemático independiente escrito en PPL para HP Prime. Esta publicación reúne la fuente completa de la versión 19.4.16, recursos gráficos, documentación de instalación y una batería de pruebas manuales organizada siguiendo los menús reales del programa.

> **Aviso de validación:** en una HP Prime G1 física, el autodiagnóstico integrado de KAMURA 19.4.16 reportó **34/34 pruebas de consistencia simbólica, 0 pruebas no aprobadas y 4/4 comprobaciones de disponibilidad CAS**. Este resultado corresponde a la batería interna del programa. Los **194 casos del libro** son una batería manual ampliada que debe ejecutarse para revisar individualmente menús, submenús y funciones; no se afirma que ya estén todos ejecutados.

## Menú principal

La pantalla principal utiliza tres opciones:

- **Botón A — Motores matemáticos**
- **Botón B — Acerca de KAMURA**
- **Botón C — Salir**

Dentro de Motores matemáticos están las áreas:

1. Aritmética
2. Álgebra
3. Cálculo
4. Geometría
5. Álgebra lineal
6. Estadística
7. Avanzado
8. Gráficas
9. Operación libre
10. Motores universitarios

Los motores universitarios reúnen álgebra simbólica, cálculo diferencial, cálculo integral, cálculo multivariable y autodiagnóstico CAS. Los menús de geometría incluyen conversiones de unidades; álgebra lineal incluye operaciones 2×2, vectores 2D, matrices 4×4 y sistemas 4×4; Operación libre cuenta con plantillas, variables y herramientas de edición.

## Validación en HP Prime G1

**Resultado reportado del autodiagnóstico de la versión incluida:**

| Indicador | Resultado |
|---|---:|
| Consistencia simbólica | **34 / 34** |
| Pruebas no aprobadas | **0** |
| Disponibilidad CAS extendida | **4 / 4** |

El indicador CAS mide la disponibilidad detectada por el programa para las funciones extendidas que consulta. No sustituye la prueba de todos los argumentos, dominios y formatos de salida de cada operación.

Para completar la validación funcional se incluye:

- `docs/KAMURA_19.4.16_LIBRO_DE_EJERCICIOS_Y_PRUEBAS.pdf` — versión lista para imprimir.
- `docs/KAMURA_19.4.16_LIBRO_DE_EJERCICIOS_Y_PRUEBAS.docx` — versión editable.
- `tests/MATRIZ_DE_PRUEBAS_v0.19.4.16.csv` — matriz tabular de los mismos **194 casos en 20 secciones**.

Cada caso identifica ruta de navegación, entrada, resultado esperado y criterio de comprobación. Registra el resultado observado y marca pasa, falla o repetir. En resultados aproximados, aplica la tolerancia indicada en el libro.

## Instalación

Consulta [`INSTALL_v0.19.4.16.md`](INSTALL_v0.19.4.16.md). Resumen:

1. Haz una copia de seguridad de tu HP Prime.
2. Abre el archivo PPL de `source/` en HP Connectivity Kit o en el flujo de transferencia que utilices.
3. Transfiere el programa a la calculadora.
4. Ejecuta `START()` o `KAMURA()`.
5. Comprueba que aparece el menú principal A/B/C.
6. Ejecuta el autodiagnóstico CAS y después sigue el libro de 194 pruebas.

La distribución contiene código fuente PPL en formato `.txt`; no incluye un lanzador genérico ni un binario compilado independiente.

## Estructura del repositorio

```text
Kamura-Math-Engine-main/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── KAMURA-ADDITIONAL-TERMS.md
├── INSTALL_v0.19.4.16.md
├── AUDIT_v0.19.4.16.md
├── assets/                 # Iconos y arte del proyecto
├── screenshots/            # Capturas históricas de la rama 0.17.x
├── source/                 # Fuente actual e historial de versiones
├── docs/                   # Libro de pruebas en PDF y DOCX
└── tests/                  # Matriz CSV y guía de cobertura
```

Las capturas existentes en `screenshots/` proceden de la rama 0.17.5 y se conservan como material histórico; no deben interpretarse como capturas de la interfaz 19.4.16.

## Historial de versiones

La carpeta `source/` conserva archivos de la rama 0.17.x como historial de desarrollo. La fuente vigente de este paquete es:

`source/KAMURA_v0.19.4.16_HP_PRIME_G1_SOURCE.txt`

Consulta [`CHANGELOG.md`](CHANGELOG.md) y [`AUDIT_v0.19.4.16.md`](AUDIT_v0.19.4.16.md) para el estado de esta publicación.

## Licencia, gratuidad y atribución

KAMURA se distribuye bajo **PolyForm Noncommercial License 1.0.0** junto con las **Condiciones adicionales de KAMURA**. Deben leerse y cumplirse ambos documentos: [`LICENSE`](LICENSE) y [`KAMURA-ADDITIONAL-TERMS.md`](KAMURA-ADDITIONAL-TERMS.md).

- La descarga, copia y redistribución deben ofrecerse gratuitamente; no se permite cobrar ni revender KAMURA o versiones derivadas.
- Toda redistribución debe conservar los avisos y dar crédito visible a **SoldKratosX** como autor original.
- Las versiones derivadas deben identificar sus cambios y mantenedores y no presentarse como versiones oficiales.
- La licencia es no comercial con condiciones adicionales; **KAMURA no se presenta como software de código abierto según la definición OSI**.

Aviso obligatorio: `Required Notice: Copyright (c) 2026 SoldKratosX — KAMURA Math Engine.`

## Marcas y afiliación

KAMURA es un proyecto independiente y no está afiliado, patrocinado ni aprobado por HP. El arte de Magnamalo incluido en `assets/` es material fan art/no oficial y no implica afiliación ni respaldo de Capcom o de titulares de marcas de videojuegos.
