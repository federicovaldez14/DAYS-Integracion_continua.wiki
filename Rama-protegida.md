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

![Ruleset activo](images/11-ruleset.png)

Reglas activas: **Restrict deletions**, **Require a pull request before merging**, **Require status checks to pass** y **Block force pushes**.

![Reglas del ruleset](images/11b-ruleset-reglas.png)

Check obligatorio: **`Build, pruebas y cobertura`**, reportado por GitHub Actions.

![Check requerido por el ruleset](images/11c-ruleset-check-requerido.png)

Las 4 reglas del ruleset, consultadas en la API pública de GitHub (`GET /repos/federicovaldez14/DAYS-Integracion_continua/rules/branches/main`):

```text
"type": "deletion"                 -> Restrict deletions
"type": "non_fast_forward"         -> Block force pushes
"type": "pull_request"             -> Require a pull request before merging
"type": "required_status_checks"   -> "context": "Build, pruebas y cobertura"
```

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

Resultado: el PR queda en rojo y no se puede integrar.

**Pull Request:** [#1 — Redondea la nota necesaria al valor más cercano](https://github.com/federicovaldez14/DAYS-Integracion_continua/pull/1)
(se deja abierto, sin integrar, como evidencia).

![Pull Request bloqueado](images/12-pr-bloqueado.png)

Lectura de la captura:
- **"All checks have failed — 6 failing checks"** y el indicador **Checks failing** arriba a la derecha.
- Los checks `CI / Build, pruebas y cobertura` tienen la etiqueta **Required**: es el check que exige el ruleset, y está en rojo,
  así que GitHub no habilita el merge.
- Hay **6** checks y no 3 porque el workflow se dispara dos veces para el mismo commit: una por el `push` a la rama
  (`on: push` sin filtro de ramas) y otra por el `pull_request`. Cada evento ejecuta los 3 jobs (Java 17, Java 21 y el agregador).
  El que importa para el merge es el de `pull_request`, que prueba el resultado de **mezclar** la rama con `main`.
  En un proyecto real se podría limitar `push` a `main` para no gastar el doble de minutos de runner; aquí lo dejé como venía
  en la plantilla porque así cada rama recibe retroalimentación aunque todavía no tenga PR.

## Qué demuestra

Sin la rama protegida, el pipeline solo **avisaría**: el rojo aparece en la pestaña Actions, pero nada impide hacer merge igual.
Con el ruleset, el pipeline **decide**: el cambio defectuoso no puede llegar a `main`. Y como la decisión depende de las pruebas,
la protección es tan buena como las pruebas. Con solo las pruebas de la plantilla, este PR habría quedado en verde y se habría integrado.
