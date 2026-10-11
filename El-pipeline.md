# El pipeline

Archivo: [`.github/workflows/ci.yml`](https://github.com/federicovaldez14/DAYS-Integracion_continua/blob/main/.github/workflows/ci.yml)

## Vista general

```text
 push / pull_request / manual
            │
            ▼
 ┌──────────────────────────┐   ┌──────────────────────────┐
 │  Pruebas en Java 17      │   │  Pruebas en Java 21      │   ← matriz: corren en paralelo
 │  checkout → setup-java   │   │  checkout → setup-java   │
 │  mvn -B verify           │   │  mvn -B verify           │
 │  resumen + artefactos    │   │  resumen + artefactos    │
 └────────────┬─────────────┘   └────────────┬─────────────┘
              └──────────────┬───────────────┘
                             ▼
              ┌──────────────────────────────┐
              │ Build, pruebas y cobertura   │   ← check que exige el ruleset de main
              │ ¿todas las versiones pasaron?│
              └──────────────────────────────┘
```

## Bloque por bloque

### `on:` — cuándo corre

```yaml
on:
  push:
  pull_request:
    branches: [main]
  workflow_dispatch:
```

- `push` sin filtro: corre en **cualquier rama**. Así, incluso antes de abrir un PR, quien sube una rama ya sabe si rompió algo.
- `pull_request` hacia `main`: corre sobre el resultado de *mezclar* la rama con `main`. Es el que alimenta el check del ruleset.
- `workflow_dispatch`: botón **Run workflow** en la pestaña Actions, útil para relanzarlo sin hacer un commit vacío.

### `permissions: contents: read` — mínimo privilegio

El token automático (`GITHUB_TOKEN`) que reciben los pasos solo puede **leer** el repositorio. Si una action de terceros
estuviera comprometida, no podría hacer push, crear releases ni modificar issues. El pipeline no necesita más que leer el código.

### `concurrency` — *agregado por mí*

```yaml
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Si hago dos push seguidos a la misma rama, la ejecución del primero se cancela: solo importa el resultado del último commit.
Ahorra minutos de runner y evita que una ejecución vieja termine después y confunda. El grupo incluye `github.ref`,
así que ramas distintas no se cancelan entre sí.

### `runs-on: ubuntu-latest` + `timeout-minutes: 10` — dónde y cuánto

Cada ejecución arranca en una máquina virtual **nueva y limpia**: no queda nada instalado de la anterior. Por eso el pipeline
tiene que instalar Java en cada corrida, y por eso "en mi máquina funciona" deja de ser excusa.

`timeout-minutes: 10` (*agregado por mí*) corta el job si se queda colgado; el valor por defecto de GitHub son 6 horas.
Diez minutos es además el límite que pone el enunciado del Proyecto 3 para el pipeline de integración.

> En las anotaciones de las ejecuciones GitHub avisa que `ubuntu-latest` pasa a Ubuntu 26 desde el 19 de octubre de 2026.
> Como el pipeline instala su propio Java con `setup-java` y no depende de nada del sistema, el cambio no debería afectarlo;
> si se quisiera total reproducibilidad habría que fijar `ubuntu-24.04`.

### `strategy.matrix` — *reto opcional*

```yaml
strategy:
  fail-fast: false
  matrix:
    java: ['17', '21']
```

El mismo job se ejecuta dos veces en paralelo: con Java 17 (la versión que fija el `pom.xml` con `maven.compiler.release`)
y con Java 21 (la siguiente LTS). Comprueba que el proyecto no depende de algo que cambie entre versiones del JDK.
`fail-fast: false` hace que, si una versión falla, la otra termine igual: así se sabe si el problema es del código (fallan las dos)
o de la versión (falla una sola).

### `actions/checkout@v7`

Descarga el código del commit que disparó el pipeline. Sin este paso el runner está vacío.

### `actions/setup-java@v6` con `cache: maven`

Instala el JDK Temurin de la versión de la matriz y guarda `~/.m2/repository` en caché con una llave calculada a partir del
`pom.xml`. Mientras el `pom.xml` no cambie, Maven no vuelve a descargar JUnit, JaCoCo ni los plugins, y el build es más rápido.

### `mvn -B verify` — el corazón del pipeline

`-B` es modo *batch* (sin colores ni interacción, logs limpios). La fase `verify` ejecuta en orden:

1. `compile` / `test-compile` — si el código no compila, falla aquí (**rojo por compilación**).
2. `jacoco:prepare-agent` — engancha el agente de JaCoCo a la JVM de las pruebas.
3. `test` (Surefire) — si alguna prueba falla, falla aquí (**rojo por pruebas**).
4. `jacoco:report` — genera `target/site/jacoco/` (HTML, XML y CSV).
5. `jacoco:check` — compara la cobertura de líneas con `jacoco.cobertura.minima` (0.80); si es menor, falla (**rojo por cobertura**).

Cualquier fallo devuelve un código de salida distinto de 0, el paso falla y el pipeline queda en rojo.

### `Resumen de cobertura` (`if: always()`)

Lee `jacoco.csv` y suma las columnas de líneas perdidas (8) y cubiertas (9) de todas las clases. Escribe el resultado en
`$GITHUB_STEP_SUMMARY`, que aparece en la página de la ejecución sin abrir logs. Lo ajusté para que indique la versión de Java,
porque con la matriz aparecen dos resúmenes. Si el build falló antes de generar el reporte (compilación o pruebas), lo dice explícitamente.

### `actions/upload-artifact@v7` (`if: always()`)

Publica `target/surefire-reports/` (resultado de cada prueba) y `target/site/jacoco/` (reporte HTML de cobertura) como artefacto
descargable. El `if: always()` es clave: los reportes se suben **sobre todo cuando el build falla**, que es cuando más se necesitan.
Con la matriz el artefacto se llama `reportes-java-17` / `reportes-java-21`, porque dos jobs no pueden subir artefactos con el mismo nombre.

### Job `resultado` — *agregado por mí*

```yaml
resultado:
  name: Build, pruebas y cobertura
  needs: build-y-pruebas
  if: always()
  steps:
    - run: test "${{ needs.build-y-pruebas.result }}" = "success"
```

Problema que resuelve: con la matriz, los checks pasan a llamarse `Pruebas en Java 17` y `Pruebas en Java 21`. Si el ruleset exigiera
esos nombres, cada vez que se agregue o quite una versión habría que editar el ruleset, y si se olvida, un check que ya no existe
deja **todos** los PR bloqueados para siempre.

Este job espera a la matriz completa y produce **un solo check con nombre fijo** (`Build, pruebas y cobertura`), que es el que exige
el ruleset. Lleva `if: always()` porque, sin él, cuando la matriz falla este job quedaría *skipped*, y GitHub trata un check
omitido como satisfecho. Así, el check solo queda en verde si todas las versiones pasaron.

## Por qué el umbral está en el `pom.xml` y no en el YAML

El YAML solo ejecuta `mvn verify`; quien decide si la cobertura alcanza es Maven. Por eso `mvn verify` en mi máquina da **exactamente**
el mismo resultado que en el runner. Lo comprobé antes de cada push: el rojo por cobertura salió local con el mismo mensaje
(`lines covered ratio is 0.74`). Lo desarrollo más en la [[Reflexión final|Reflexion-final]].
