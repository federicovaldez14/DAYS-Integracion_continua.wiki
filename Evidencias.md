# Evidencias

Historial completo: [pestaña Actions](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/workflows/ci.yml)

![Lista de ejecuciones](images/01-actions-lista.png)

## Resumen de todas las ejecuciones

| # | Paso | Commit | Resultado | Causa / qué demuestra |
|---|---|---|---|---|
| [1](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38184670293) | 2 | [`5ecb416`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/5ecb416152f91809fe358d149b7537506ae8f209) Agrega integrantes | 🟢 | Primer pipeline: 11 pruebas, 100 % de cobertura. |
| [2](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38184735537) | 3 (Red) | [`5645f77`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/5645f7710192cb1908ccc43a11e90546faa3cfcd) Solo la prueba | 🔴 | **Compilación**: `cannot find symbol`. |
| [3](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38184808891) | 3 (Red, variante) | [`9fcc852`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/9fcc852ce4592030883d15a7bc40505b96937d08) Método con `return 0;` | 🔴 | **Pruebas fallidas**: 4 de 16. |
| [4](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38184894006) | 3 (Green) | [`37e94ea`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/37e94eaf128da0f34de0a552f6a5e771f2ea9209) Implementación | 🟢 | 16 pruebas, 100 % (23/23 líneas). |
| [5](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38184956042) | 4 | [`3665fc1`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/3665fc11bc03def901c3881a9bb2e9c32a820fde) `concepto()` sin pruebas | 🔴 | **Cobertura**: 0.74 < 0.80, con todas las pruebas en verde. |
| [6](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38185017388) | 4 | [`509f4da`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/509f4dadd01752804f29f8b032f7c851eaa1359f) `ConceptoTest` | 🟢 | 26 pruebas, 100 % (31/31). |
| [7](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38185078969) | Extra | [`ab05d14`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/ab05d14f92b49fab2b154dcc04eb5df9a6972558) `NotaNecesariaBordesTest` | 🟢 | 39 pruebas. |
| [8](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38185129955) | Reto 1 | [`4b30603`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/4b30603ea9e8f74872f4392005d251d2f0148b2e) Matriz Java 17/21 | 🟢 | 3 checks: Java 17, Java 21 y el agregador. |
| [9](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38185227657) | Reto 2 | [`aeabc02`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/aeabc02e5d25686015813662176051a01296650b) Badge en README | 🟢 | |
| [10](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/runs/38185304525) | 5 | [`c7eec98`](https://github.com/federicovaldez14/DAYS-Integracion_continua/commit/c7eec9808f97fdac36eff86adef17b8e40886254) rama `demo/redondeo-al-mas-cercano` | 🔴 | Bug detectado por mis pruebas de borde (ver [[Rama protegida|Rama-protegida]]). |

Todas las ejecuciones en rojo son **intencionales** y cada una tiene su explicación abajo.

---

## Paso 2 — Primer pipeline en verde (ejecución #1)

![Ejecución 1 en verde](images/02-run1-verde.png)

Primer push del fork, solo con `integrantes.txt`. Sirvió para confirmar tres cosas antes de empezar el ejercicio:
que los workflows quedaron habilitados en el fork, que las versiones de las actions (`checkout@v7`, `setup-java@v6`,
`upload-artifact@v7`) existen y corren, y que el código de la plantilla pasa el umbral (11 pruebas, 100 %).
Así, cualquier rojo posterior se debe a mis cambios y no al entorno.

---

## Paso 3 — TDD en el pipeline

Requisito: *"Como estudiante, quiero saber qué nota necesito en el tercer corte para aprobar"*.

### Red, por compilación (ejecución #2)

Commit con **solo** `NotaNecesariaTest.java`, sin tocar `CalculadoraNotas`.

![Ejecución 2 en rojo por compilación](images/03-run2-rojo-compilacion.png)

```text
[ERROR] COMPILATION ERROR :
[ERROR] .../NotaNecesariaTest.java:[22,43] cannot find symbol
[ERROR]   symbol:   method notaNecesariaTercerCorte(double,double)
[ERROR]   location: variable calculadora of type edu.unisabana.dyas.notas.CalculadoraNotas
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:testCompile
```

**Lectura del log:** falla el goal `testCompile` (no `compile`): el código de producción compila bien; lo que no compila son
las pruebas, porque llaman un método que todavía no existe. Las líneas 22 y 27 son las dos llamadas a `notaNecesariaTercerCorte`.
Como Maven se detiene ahí, **no se ejecutó ninguna prueba** (ni siquiera las 11 viejas que estaban bien) y no se generó
reporte de cobertura: el resumen dice *"No se generó reporte de cobertura"*.

### Red, por pruebas fallidas (ejecución #3 — variante del enunciado)

Agregué el método con cuerpo `return 0;` para que compile.

![Ejecución 3 en rojo por pruebas](images/04-run3-rojo-pruebas.png)

```text
[ERROR] Tests run: 5, Failures: 4, Errors: 0, Skipped: 0 <<< FAILURE! -- in edu.unisabana.dyas.notas.NotaNecesariaTest
[ERROR]   NotaNecesariaTest.avisaCuandoYaNoEsPosibleAprobar:27 Expected java.lang.IllegalStateException to be thrown, but nothing was thrown.
[ERROR]   NotaNecesariaTest.calculaLaNotaNecesariaEnElTercerCorte:22 expected: <3.0> but was: <0.0>
[ERROR]   NotaNecesariaTest.calculaLaNotaNecesariaEnElTercerCorte:22 expected: <4.5> but was: <0.0>
[ERROR]   NotaNecesariaTest.calculaLaNotaNecesariaEnElTercerCorte:22 expected: <2.8> but was: <0.0>
[ERROR] Tests run: 16, Failures: 4, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

**Comparación con la #2:** ahora sí se ejecutan las 16 pruebas; las 11 de `CalculadoraNotasTest` pasan y fallan 4 de las 5 nuevas.
El log dice **qué** se esperaba y **qué** salió, que es mucha más información que un error de compilación.
Detalle interesante: el caso `5.0, 5.0 -> 0.0` **pasó** con `return 0;`. Una implementación falsa puede satisfacer algunos casos,
y por eso se necesitan varios casos y no uno solo.

### Green (ejecución #4)

Implementación en `CalculadoraNotas`:

```java
BigDecimal acumulado = validar(corte1, "corte 1").multiply(PESO_CORTE_1)
        .add(validar(corte2, "corte 2").multiply(PESO_CORTE_2));
// CEILING: si se redondeara hacia abajo, la nota "necesaria" podría no alcanzar para aprobar.
BigDecimal necesaria = NOTA_APROBATORIA.subtract(acumulado)
        .divide(PESO_CORTE_3, 1, RoundingMode.CEILING);
if (necesaria.compareTo(NOTA_MAXIMA) > 0) {
    throw new IllegalStateException("Ya no es posible aprobar: se necesitaría " + necesaria + " en el tercer corte");
}
return necesaria.max(NOTA_MINIMA).doubleValue();
```

Decisiones:
- **`BigDecimal`** como el resto de la clase. Lo comprobé en `jshell`: con `double`, el caso `3.0, 3.0` da
  `(3.0 - (0.3*3.0 + 0.3*3.0)) / 0.4 = 3.0000000000000004`, y al redondear hacia arriba con `Math.ceil(x*10)/10` sale **3.1**
  en lugar de 3.0. Con redondeo hacia arriba, cualquier error minúsculo de punto flotante sube una décima completa.
- **`divide(..., 1, CEILING)`**: divide y redondea hacia arriba a una décima en una sola operación.
- **Reutilizar `validar`**: las notas de entrada se validan igual que en `calcularDefinitiva`, como pide el enunciado.
- **`max(NOTA_MINIMA)`** en lugar de un `if`: con las reglas actuales el resultado nunca es negativo (el máximo acumulado es 3.0),
  así que un `if` sería una rama imposible de cubrir con pruebas.

![Ejecución 4 en verde](images/05-run4-verde-tdd.png)

16 pruebas, 0 fallos, 23 de 23 líneas cubiertas.

---

## Paso 4 — Rojo por cobertura (ejecución #5) y recuperación (ejecución #6)

Agregué `concepto(double definitiva)` **sin pruebas**.

![Ejecución 5 en rojo por cobertura](images/06-run5-rojo-cobertura.png)

```text
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jacoco:0.8.15:report (reporte) @ calculadora-notas ---
[INFO] --- jacoco:0.8.15:check (verificar-umbral) @ calculadora-notas ---
[WARNING] Rule violated for bundle calculadora-notas: lines covered ratio is 0.74, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

**Lectura del log:** este rojo es distinto a los anteriores. **Todas las pruebas pasan** y el reporte se genera; lo que falla es el
último goal, `jacoco:check`. Las cuentas: el método agregó 8 líneas ejecutables que ninguna prueba toca, así que quedan 23 cubiertas
de 31, es decir 74.2 % < 80 %. El resumen de la ejecución sí muestra el porcentaje, porque el reporte se generó antes del check.

Para recuperar el verde escribí `ConceptoTest` (ver [[Cobertura|Cobertura]] para el análisis de por qué esas pruebas y no otras).

![Ejecución 6 en verde](images/07-run6-verde-cobertura.png)

---

## Retos opcionales

### Matriz Java 17 / 21 (ejecución #8)

![Matriz de versiones](images/08-run8-matriz.png)

El grafo muestra los dos jobs de la matriz en paralelo y el job `Build, pruebas y cobertura` esperando a ambos. El funcionamiento
se explica en [[El pipeline|El-pipeline]].

### Badge

Agregado al inicio del `README.md` (ejecución #9). Muestra en tiempo real el estado del workflow en `main`:

[![CI](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/federicovaldez14/DAYS-Integracion_continua/actions/workflows/ci.yml)

---

## Verificación local antes de cada push

Antes de cada push corrí `mvn verify` en mi máquina (JDK 17.0.12, Maven 3.9.11) y obtuve el mismo resultado que luego dio el
pipeline, incluido el mismo mensaje de JaCoCo (`0.74`). Esto confirma la buena práctica *"mismo comando local y en CI"*:
el pipeline no tiene lógica propia de calidad, solo ejecuta el build.

**Un caso donde local y CI no coincidieron.** Al escribir este Wiki volví al commit de la ejecución #5 (`git checkout 3665fc1`)
y corrí `mvn verify` para copiar el log… y me dio **BUILD SUCCESS** con *"All coverage checks have been met"*. La causa:
`target/test-classes` todavía tenía compilado `ConceptoTest.class` de un commit posterior; Maven no borra clases de archivos
que ya no existen, así que esas pruebas "fantasma" se ejecutaron y cubrieron `concepto()`. Con `mvn clean verify` apareció
el rojo esperado (0.74). En el runner de GitHub esto no puede pasar porque cada ejecución empieza en una máquina limpia,
y es un ejemplo concreto de por qué el resultado oficial es el del pipeline y no el de mi máquina.
