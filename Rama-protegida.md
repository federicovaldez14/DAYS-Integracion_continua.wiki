# Rama protegida

## Ruleset `proteger-main`

Configurado en **Settings → Rules → Rulesets**:

| Opción | Valor | Por qué |
|---|---|---|
| Enforcement status | **Active** | En *Evaluate* solo registraría las violaciones sin bloquear nada. |
| Target branches | **Include default branch** (`main`) | Si algún día la rama por defecto cambia de nombre, la regla la sigue. |
| Require a pull request before merging | ✅ | Nadie (ni yo) puede hacer `git push` directo a `main`: todo entra por PR. |
| Require status checks to pass | ✅ check **`Build, pruebas y cobertura`** | El PR no se puede integrar si el pipeline no está en verde. |
| Block force pushes | ✅ (viene activo por defecto) | Nadie puede reescribir el historial de `main`. |
| Restrict deletions | ✅ (viene activo por defecto) | Nadie puede borrar `main`. |

![Configuración del ruleset](images/11-ruleset.png)

El check requerido es el del job agregador y no los de la matriz (`Pruebas en Java 17` / `Pruebas en Java 21`), por la razón
explicada en [[El pipeline|El-pipeline]]: el nombre es estable aunque cambien las versiones de Java, y ese job solo queda en verde
si **todas** las versiones pasaron.

## Pull Request bloqueado

Para la demostración no rompí una prueba a mano: simulé un **cambio realista**. En la rama `demo/redondeo-al-mas-cercano`
alguien decide que redondear al valor más cercano "es más justo" y cambia una sola palabra:

```diff
         BigDecimal necesaria = NOTA_APROBATORIA.subtract(acumulado)
-                .divide(PESO_CORTE_3, 1, RoundingMode.CEILING);
+                .divide(PESO_CORTE_3, 1, RoundingMode.HALF_UP);
```

El cambio compila y **pasa las 5 pruebas de `NotaNecesariaTest` de la plantilla y las 11 de `CalculadoraNotasTest`**.
Lo detectan dos de mis pruebas de borde:

```text
[ERROR]   NotaNecesariaBordesTest.lanzaExcepcionApenasSeNecesitaMasDeCinco:35 Expected java.lang.IllegalStateException to be thrown, but nothing was thrown.
[ERROR]   NotaNecesariaBordesTest.redondeaHaciaArribaYNoAlMasCercano:23 expected: <2.1> but was: <2.0>
[ERROR] Tests run: 39, Failures: 2, Errors: 0, Skipped: 0
```

- Con `3.8, 3.5` se necesitan 2.025: con `HALF_UP` el sistema le diría al estudiante **2.0**, y 2.0 no es suficiente según la regla del enunciado.
- Con `2.0, 1.3` se necesitan 5.025: con `HALF_UP` le diría que **todavía puede aprobar con 5.0**, cuando según la regla ya no es posible.

Resultado: la ejecución del PR queda en rojo y el botón de *merge* queda bloqueado por el ruleset.

![Pull Request bloqueado](images/12-pr-bloqueado.png)

![Detalle de los checks del PR](images/13-pr-checks.png)

**Pull Request:** [Redondea la nota necesaria al valor más cercano](https://github.com/federicovaldez14/DAYS-Integracion_continua/pulls?q=is%3Apr)
(se deja abierto, sin integrar, como evidencia).

## Qué demuestra

Sin la rama protegida, el pipeline solo **avisaría**: el rojo aparece en la pestaña Actions, pero nada impide hacer merge igual.
Con el ruleset, el pipeline **decide**: el cambio defectuoso no puede llegar a `main`. Y como la decisión depende de las pruebas,
la protección es tan buena como las pruebas. Con solo las pruebas de la plantilla, este PR habría quedado en verde y se habría integrado.
