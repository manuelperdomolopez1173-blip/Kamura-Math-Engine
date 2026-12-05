# KAMURA — Field Mathematical Engine

**KAMURA v0.17.2 · Wilds Edition**  
Motor matemático para **HP Prime G1**  
Autor y desarrollo: **SoldKratosX**

> KAMURA es un proyecto independiente de software matemático para HP Prime. La edición Wilds utiliza una identidad visual de exploración en carbón, bronce, arena y oliva.

![Icono pixel art de KAMURA](assets/KAMURA_PIXEL_ICON_PREVIEW_152x152.png)

## Estado del proyecto

- Versión publicada: `0.17.2`
- Plataforma objetivo: HP Prime G1
- Equipo de referencia: HP Prime G1, Hardware C
- Firmware/OS reportado en el equipo de prueba: 2.4.2 / V0.050.640
- Estado: versión de desarrollo probada en calculadora física; no se presenta como certificación exhaustiva de todos los módulos.

## Módulos

La interfaz presenta las siguientes áreas: aritmética, álgebra, cálculo, geometría, álgebra lineal, estadística, herramientas avanzadas y gráficas. También incluye un editor de operación libre.

## Pruebas documentadas

En una HP Prime G1 física se observaron estas pruebas:

- Inicio de KAMURA y navegación por el menú principal.
- Suma `125 + 75 = 200` en modo de procedimiento desarrollado.
- Sistema lineal 2×2 con solución `x = 4`, `y = 3`.

Estas pruebas no equivalen a una validación completa de cada función o módulo. Se recomienda respaldar la calculadora y probar las operaciones importantes antes de usar el programa en actividades críticas.

## Archivos

- `source/KAMURA_v0.17.2_WILDS_EDITION.txt` — código fuente PPL de la versión 0.17.2.
- `assets/KAMURA_PIXEL_ICON_G1_38x38.png` — icono pixel art preparado para la biblioteca de aplicaciones de HP Prime G1.
- `assets/KAMURA_PIXEL_ICON_PREVIEW_152x152.png` — vista ampliada del icono.
- `screenshots/` — capturas de la interfaz y de las pruebas documentadas.

## Instalación

La instalación depende de cómo esté organizada la aplicación y el programa motor en cada HP Prime. Utiliza HP Connectivity Kit para transferir los programas y el icono. Antes de reemplazar o editar cualquier programa, crea una copia de seguridad de la calculadora.

El método para integrar el motor dentro de una aplicación personalizada puede variar según cómo esté organizada la instalación en cada calculadora. Este repositorio distribuye el motor fuente y los recursos gráficos; no incluye un lanzador genérico no verificado.

## Gratuidad, atribución y licencia

KAMURA se distribuye gratuitamente. **Está prohibido cobrar por descargar, obtener, acceder, copiar, distribuir o vender KAMURA, así como sus versiones modificadas o derivadas.** Las copias y redistribuciones deben ofrecerse sin pago obligatorio. Las donaciones solo pueden ser voluntarias y nunca condicionar el acceso.

El proyecto utiliza **PolyForm Noncommercial License 1.0.0** (`LICENSE`) junto con las **Condiciones adicionales de KAMURA** (`KAMURA-ADDITIONAL-TERMS.md`). La licencia principal permite cambios y redistribución para propósitos permitidos no comerciales; las condiciones adicionales establecen expresamente la prohibición de cobro y los requisitos de crédito para este proyecto. Hay que cumplir ambos documentos.

Toda redistribución debe conservar el aviso de copyright y dar crédito visible a **SoldKratosX** como autor original. Las versiones derivadas deben identificar sus cambios y a sus propios mantenedores, sin presentarse como versiones oficiales.

**Aviso obligatorio:** `Required Notice: Copyright (c) 2026 SoldKratosX — KAMURA Math Engine.`

Esta licencia es de uso no comercial y con restricciones adicionales; **KAMURA no se presenta como software de código abierto según la definición OSI**. Para usos comerciales o dudas sobre permisos, se requiere autorización escrita del titular.

## Marcas y afiliación

KAMURA es un proyecto independiente y no está afiliado, patrocinado ni aprobado por HP. “Wilds Edition” describe únicamente la estética de esta edición; no implica afiliación con los titulares de marcas de videojuegos.
