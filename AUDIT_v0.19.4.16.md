# Informe de estado y auditoría — KAMURA 19.4.16

## Identificación

- Proyecto: KAMURA Math Engine
- Versión: 0.19.4.16
- Plataforma objetivo prioritaria: HP Prime G1
- Lenguaje: PPL, con integración de funciones CAS de HP Prime
- Fuente de publicación: `source/KAMURA_v0.19.4.16_HP_PRIME_G1_SOURCE.txt`

## Resultado comunicado desde el dispositivo

El usuario ejecutó el autodiagnóstico integrado en una HP Prime G1 física y compartió la siguiente pantalla:

| Indicador | Resultado comunicado |
|---|---:|
| Consistencia simbólica | 34/34 |
| Pruebas no aprobadas | 0 |
| Disponibilidad CAS extendida | 4/4 |

Este es un resultado de autodiagnóstico interno de KAMURA 19.4.16 en el equipo del usuario. El indicador de disponibilidad CAS detecta presencia/disponibilidad de cuatro funciones extendidas; no certifica todos sus argumentos, dominios ni formas de salida.

## Cobertura funcional incluida

El menú principal contiene Botón A (Motores matemáticos), Botón B (Acerca de KAMURA) y Botón C (Salir). Bajo Motores matemáticos se encuentran aritmética, álgebra, cálculo, geometría, álgebra lineal, estadística, avanzado, gráficas, operación libre y motores universitarios.

La batería externa que acompaña a esta publicación contiene:

- 194 casos manuales.
- 20 secciones de cobertura.
- Navegación, entradas positivas, resultados exactos, resultados aproximados, comprobaciones visuales y casos negativos.
- Rutas para los submenús de álgebra simbólica, cálculo simbólico, conversión de unidades, matrices 4×4 y los cuatro bloques universitarios.

## Límite de alcance

No se afirma que los 194 casos externos hayan sido ejecutados. El libro está diseñado para que el usuario realice esa validación de forma sistemática. Gráficas 2D/3D requieren inspección visual; algunas EDO y cálculos numéricos usan tolerancias; las operaciones CAS requieren comprobar equivalencia matemática y no solo comparar el texto literal de salida.

## Archivos incluidos

- Fuente PPL 19.4.16 completa.
- Libro de pruebas en PDF y DOCX editable.
- Matriz de casos en CSV.
- Arte pixel y material histórico del repositorio original.
- Licencia y condiciones adicionales originales, conservadas sin modificaciones.

## Recomendación de siguiente ronda

1. Conservar una copia exacta de la fuente 19.4.16 que reportó 34/34.
2. Ejecutar los 194 casos por secciones.
3. Registrar versión de firmware, modo angular y resultados observados.
4. Reportar las incidencias con el ID del caso, entrada exacta y fotografía.
5. No cambiar simultáneamente código y datos de prueba: separar reproducción, corrección y regresión.
