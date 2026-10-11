# Reflexión final

## 1. ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?

Las tres dejan el pipeline en rojo, pero fallan en **momentos distintos** del ciclo de Maven y dicen cosas muy distintas:

| | Compilación (#2) | Pruebas fallidas (#3) | Cobertura (#5) |
|---|---|---|---|
| Goal que falla | `compiler:testCompile` | `surefire:test` | `jacoco:check` |
| ¿Se ejecutan pruebas? | **Ninguna**, ni las que estaban bien | Todas | Todas, y **todas pasan** |
| ¿Hay reporte de cobertura? | No | No | Sí (74.2 %) |
| Qué significa | El código **no es un programa válido** | El código **hace algo distinto** a lo especificado | El código hace lo especificado **en lo que se probó**, pero hay código que nadie probó |
| Qué dice el log | Archivo, línea y símbolo que falta | Valor esperado vs. obtenido por caso | Porcentaje alcanzado vs. mínimo |

El orden también importa. El rojo por compilación es el más grave porque **oculta todo lo demás**: en la #2 no se puede saber si
las 11 pruebas viejas seguían bien. El rojo por cobertura es el más sutil: el código funciona; lo que falla es la **disciplina**
(se agregó código sin pruebas). Un equipo sin umbral nunca vería ese rojo, y el código sin probar entraría a `main` en silencio.

En TDD el rojo por compilación es la fase Red "natural" en Java. La variante con `return 0;` (#3) es más útil porque ya muestra
**qué** se espera y **qué** sale. Además, el caso `5.0, 5.0 → 0.0` pasó con la implementación falsa, lo que muestra por qué
una sola prueba no basta.

## 2. ¿Qué garantiza y qué **no** garantiza un 80 % de cobertura?

**Garantiza:**
- Que al menos el 80 % de las líneas **se ejecutó** durante las pruebas sin lanzar excepciones inesperadas.
- Que no se puede agregar una cantidad grande de código sin ninguna prueba: lo demostró la ejecución #5, donde un método de 8 líneas bastó para bajar del umbral.
- Un piso **automático y objetivo**: no depende de que alguien revise el PR "a ojo".

**No garantiza:**
- **Que las pruebas verifiquen algo.** Lo medí (detalle en [[Cobertura|Cobertura]]): con una prueba de `concepto()` sin ningún `assert`,
  la cobertura quedó en **100 %** y el pipeline en verde, pero las pruebas de mutación mostraron que solo detectaban **11 de 22**
  errores introducidos. Con la suite final, la misma cobertura detecta **22 de 22**.
- **Que se prueben los valores que importan.** La cobertura de líneas se satisface con un solo valor por rama; los errores viven en las
  fronteras (`>=` vs `>`, 4.5 vs 4.4). Mis 13 pruebas de borde **no subieron la cobertura ni una décima** (ya estaba en 100 %), y aun así
  fueron las únicas que detectaron el cambio de `CEILING` a `HALF_UP` del PR bloqueado.
- **Que la especificación sea correcta.** Las pruebas verifican la regla del enunciado, no si la regla tiene sentido. Al analizar
  el caso `2.0, 1.3` noté algo: la regla dice que se necesitaría 5.1 (imposible), pero `calcularDefinitiva(2.0, 1.3, 5.0)` da 2.99,
  que redondeado a una décima es **3.0, aprobado**. La nota necesaria se redondea hacia arriba y la definitiva al más cercano, así que
  la regla es más estricta de lo que la calculadora realmente exige. Ninguna métrica de cobertura detecta eso; se detecta pensando en los casos.
- **Que el 20 % restante no importe.** El umbral es global: se podría tener 100 % en código trivial y 0 % en la regla más crítica.

Conclusión: la cobertura sirve como **condición necesaria, pero no suficiente**. Detecta la ausencia de pruebas, no su calidad.
Por eso tiene sentido acompañarla de revisión de las pruebas en los PR y, si el costo lo permite, de pruebas de mutación.

## 3. ¿Por qué el umbral de cobertura se define en el `pom.xml` y no en el YAML?

1. **Mismo resultado en todas partes.** `mvn verify` en mi máquina y en el runner aplican la misma regla. Antes de cada push supe
   si iba a quedar en rojo o en verde, con el mismo mensaje (`0.74`). Si el umbral estuviera en el YAML, solo existiría en GitHub
   y me enteraría del fallo minutos después del push.
2. **El YAML no queda atado a una plataforma.** El `gitlab/.gitlab-ci.yml` del repositorio también ejecuta solo `mvn -B verify`
   y obtiene el mismo umbral sin repetirlo. Si se cambia de GitHub Actions a GitLab o Jenkins, la regla de calidad no se pierde.
3. **La regla viaja con el código.** El umbral está versionado junto al código que mide: si un PR intenta bajar
   `jacoco.cobertura.minima`, ese cambio aparece en el diff del `pom.xml` y se discute en la revisión. Un umbral escondido en la
   configuración del CI es más fácil de cambiar sin que nadie lo note.
4. **Separación de responsabilidades.** El pipeline orquesta (cuándo, dónde, qué publicar); el build define qué significa "correcto".
   Por eso el `ci.yml` no tiene ni una línea de lógica de calidad.

También aprendí el límite de "si pasa local, pasa en CI": al volver a un commit viejo, `mvn verify` me dio verde porque `target/`
tenía clases de pruebas compiladas en otro commit. El runner limpio no tiene ese problema. El umbral en el `pom.xml` garantiza
**la misma regla**; el runner limpio garantiza **el mismo punto de partida**. Se necesitan las dos cosas.

## 4. ¿Qué tendría que agregarle a este pipeline para cumplir la entrega 3 del proyecto?

Lo que ya queda resuelto con este taller y se puede llevar tal cual al proyecto:
- ✅ Workflow en cada push y cada Pull Request.
- ✅ Umbral de cobertura que rompe el build (en el proyecto bajaría a **70 % del dominio**, como exige el enunciado, o lo dejaría más alto).
- ✅ Reportes de pruebas y cobertura publicados como artefactos, con `if: always()`.
- ✅ Caché de dependencias y `timeout-minutes: 10` (el pipeline de integración debe tardar menos de 10 minutos).
- ✅ Badge de estado en el README.
- ✅ Check con nombre estable para el ruleset, aunque el pipeline crezca con más jobs.

Lo que falta, en el orden en que lo agregaría:

1. **Pruebas de integración del Corte 2 en el pipeline.** Separarlas de las unitarias (Surefire para unitarias, Failsafe para
   `*IT.java` en la fase `integration-test`), y si necesitan base de datos, levantarla con `services:` del job o con Testcontainers.
   El umbral debería medir **el paquete del dominio**: en JaCoCo eso es cambiar el `<element>BUNDLE</element>` por `PACKAGE` con
   `<includes>` del paquete de dominio, para que el código de infraestructura o los DTO no inflen ni bajen el porcentaje.
2. **Ruleset completo.** Además de lo de este taller: **aprobación de al menos otro integrante** (*Require approvals: 1*) y
   *Dismiss stale approvals* para que un push posterior a la aprobación obligue a revisar de nuevo. Con un equipo, nadie integra su propio código sin revisión.
3. **Construcción de la imagen Docker** como job que depende (`needs`) del de pruebas: solo se construye una imagen de código que pasó el quality gate.
   Usar build multi-stage (compilar con la imagen de Maven, ejecutar con un JRE liviano) y etiquetar la imagen con el SHA del commit para trazabilidad.
4. **Escaneos de seguridad (DevSecOps)**:
   - Dependencias vulnerables (OWASP Dependency-Check o Dependabot).
   - Análisis estático del código (CodeQL o SonarCloud, que además puede mostrar la cobertura en el PR).
   - Escaneo de la imagen Docker (Trivy) que falle con vulnerabilidades críticas.
   - Ojo con los permisos: subir resultados de CodeQL requiere `security-events: write`, solo en ese job, manteniendo el mínimo privilegio en los demás.
5. **Despliegue (CD)** como último job, solo en `main` (`if: github.ref == 'refs/heads/main'`), con un `environment` de GitHub para
   guardar los secretos del despliegue y, si se quiere, exigir aprobación manual antes de producción.
6. **Opcional pero valioso**: pruebas de mutación (PIT) sobre el dominio, por lo menos en un job programado (`schedule`) o informativo,
   por lo visto en la pregunta 2. El 100 % de cobertura de este taller habría escondido 11 errores sin ellas.

## Aprendizajes

- Un pipeline en rojo **no es un problema, es información**. Las tres ejecuciones rojas de este taller fueron las más útiles,
  y cada una se lee distinto.
- El valor del CI no está en el YAML (son unas 90 líneas), sino en **lo que el YAML hace imposible ignorar**: el umbral, las pruebas y el bloqueo del merge.
- La protección de `main` es tan buena como las pruebas que la alimentan. Con las pruebas de la plantilla, el PR con el bug de
  redondeo habría pasado. Escribir pruebas de frontera fue lo que convirtió el pipeline en una barrera real.
