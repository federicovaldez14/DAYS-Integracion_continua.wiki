# Taller de Integración Continua con GitHub Actions

[![CI](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/workflows/ci.yml)

**Curso:** Diseño y Arquitectura de Software — Universidad de La Sabana

## Integrante

| Nombre | Correo institucional |
|---|---|
| Federico Valdez Muñoz | federicovamu@unisabana.edu.co |

## Propósito

El objetivo del taller es montar un pipeline de Integración Continua que, en cada commit, compile el proyecto,
ejecute las pruebas y **rechace el cambio** si no cumple el umbral de calidad (todas las pruebas en verde y
cobertura de líneas ≥ 80 %). Además, la rama `main` queda protegida para que nada que rompa el build pueda integrarse.

El proyecto es una calculadora de la nota definitiva (30 % – 30 % – 40 %). Sobre ella hice el ciclo completo:
TDD visible en el pipeline (rojo → verde), un rojo por cobertura y su recuperación, los retos opcionales
(matriz de versiones y badge) y la protección de `main` con un ruleset.

## Qué agregué yo sobre la plantilla

La plantilla ya traía `CalculadoraNotas` (definitiva y aprobación), `CalculadoraNotasTest`, el `pom.xml` y el `ci.yml`.
Esto es lo que desarrollé encima:

| Aporte | Archivo | Detalle |
|---|---|---|
| Integrante | `integrantes.txt`, `README.md` | Nombre, correo, badge del pipeline y enlace a este Wiki. |
| Nueva regla de negocio | `CalculadoraNotas.notaNecesariaTercerCorte` | Implementada con `BigDecimal` y `RoundingMode.CEILING`; lanza `IllegalStateException` si se necesitaría más de 5.0. |
| Nueva regla de negocio | `CalculadoraNotas.concepto` | Excelente / Sobresaliente / Aprobado / Reprobado. |
| Pruebas propias | `ConceptoTest` (10 casos) | Cada frontera probada por los dos lados (4.5/4.4, 4.0/3.9, 3.0/2.9), extremos 0.0 y 5.0 y mensaje de error de las notas fuera de rango. |
| Pruebas propias | `NotaNecesariaBordesTest` (13 casos) | Redondeo hacia arriba vs. al más cercano, límite exacto de 5.0, primer valor imposible (5.1), validación de las dos entradas y una prueba de coherencia: sacar la nota necesaria **sí alcanza** para aprobar según `calcularDefinitiva`. |
| Pipeline | `.github/workflows/ci.yml` | Matriz Java 17 / 21, job agregador con nombre fijo para el ruleset, `timeout-minutes`, `concurrency` y artefactos por versión. |
| Protección | Ruleset `proteger-main` | Pull Request obligatorio + check `Build, pruebas y cobertura`. |

Resultado final en `main`: **39 pruebas, 0 fallos, 100 % de cobertura de líneas** (31 de 31), en Java 17 y en Java 21.

## Contenido del Wiki

1. [[El pipeline|El-pipeline]] — qué hace cada bloque del `ci.yml` y por qué.
2. [[Evidencias|Evidencias]] — todas las ejecuciones en verde y en rojo, con el log de cada error explicado.
3. [[Cobertura|Cobertura]] — reporte JaCoCo y análisis de las pruebas que recuperaron el umbral.
4. [[Rama protegida|Rama-protegida]] — ruleset y Pull Request bloqueado.
5. [[Reflexión final|Reflexion-final]]
