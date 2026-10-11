# Cobertura

## Reporte JaCoCo

Descargado del artefacto `reportes-java-17` de la ejecución en verde de `main` (`target/site/jacoco/index.html`):

![Reporte JaCoCo](images/09-jacoco-reporte.png)

![Detalle de CalculadoraNotas en JaCoCo](images/10-jacoco-detalle.png)

## Evolución de la cobertura de líneas

| Ejecución | Estado del código | Pruebas | Líneas cubiertas | Umbral 80 % |
|---|---|---|---|---|
| #1 | Plantilla | 11 | 16 / 16 (100 %) | ✅ |
| #4 | + `notaNecesariaTercerCorte` | 16 | 23 / 23 (100 %) | ✅ |
| #5 | + `concepto` sin pruebas | 16 | 23 / 31 (74.2 %) | ❌ |
| #6 | + `ConceptoTest` | 26 | 31 / 31 (100 %) | ✅ |
| #7 | + `NotaNecesariaBordesTest` | 39 | 31 / 31 (100 %) | ✅ |

Llama la atención la última fila: **13 pruebas nuevas y la cobertura no se movió**. Si la cobertura midiera la calidad de las
pruebas, esas 13 no valdrían nada. Más abajo muestro que sí detectan errores que las otras no detectan.

## Cómo recuperé el verde: `ConceptoTest`

La forma más rápida de volver al 80 % habría sido llamar `concepto()` cuatro veces, una por rama. Eso no lo hice; diseñé las pruebas
a partir de las **fronteras** de la regla:

```java
@CsvSource({
        "5.0, Excelente",      // máximo
        "4.5, Excelente",      // frontera exacta
        "4.4, Sobresaliente",  // una décima por debajo
        "4.0, Sobresaliente",
        "3.9, Aprobado",
        "3.0, Aprobado",
        "2.9, Reprobado",
        "0.0, Reprobado"       // mínimo
})
```

Cada frontera se prueba **por los dos lados**. Si alguien cambia `>= 4.5` por `> 4.5`, el caso `4.5` falla; si mueve el límite a 4.3,
falla el caso `4.4`. También verifico que las definitivas fuera de rango (`-0.1`, `5.1`) lancen `IllegalArgumentException`
**con el mensaje correcto**, no solo que lancen algo.

## Experimento: ¿se puede llegar al 80 % sin verificar nada?

La pregunta para discutir del paso 4 la respondí con un experimento, sin tocar el repositorio (en una copia aparte):

1. Reemplacé `ConceptoTest` por una prueba que llama `concepto(4.8)`, `concepto(4.2)`, `concepto(3.5)` y `concepto(1.0)`
   **sin ningún `assert`**, y quité `NotaNecesariaBordesTest`.
2. Corrí `mvn clean verify`: **BUILD SUCCESS, 31 / 31 líneas (100 %)**. El pipeline habría quedado en verde.
3. Para medir si las pruebas detectan errores, corrí **pruebas de mutación** con [PIT](https://pitest.org/). PIT introduce errores
   pequeños en el código (cambiar `>=` por `>`, negar una condición, devolver `""`) y verifica si alguna prueba falla
   (mutante *eliminado*) o si todas siguen pasando (mutante *sobreviviente*).

| Suite de pruebas | Cobertura de líneas | Mutantes eliminados |
|---|---|---|
| Sin aserciones en `concepto` y sin pruebas de borde | **100 %** | **11 / 22 (50 %)** |
| Suite final del repositorio | **100 %** | **22 / 22 (100 %)** |

Con la suite sin aserciones sobrevivieron los 10 mutantes de `concepto()`: se puede cambiar `>=` por `>`, invertir las condiciones
o devolver `""`, y ninguna prueba falla. **Misma cobertura, la mitad de capacidad de detectar errores.**

El mutante número 11 que sobrevivió está en `notaNecesariaTercerCorte`: cambiar `necesaria > NOTA_MAXIMA` por `necesaria >= NOTA_MAXIMA`.
Las pruebas de la plantilla **no lo detectan**, porque ningún caso necesita exactamente 5.0. Lo elimina mi prueba
`permiteNecesitarExactamenteCinco` (`2.0, 1.4 → 5.0`).

> PIT no lo agregué al pipeline porque el taller pide JaCoCo y no quería cambiar el criterio de calidad que se evalúa. Lo usé como
> herramienta de análisis. Para el proyecto sí sería una buena adición: ver la [[Reflexión final|Reflexion-final]].

## Las pruebas de borde en acción

La prueba de que `NotaNecesariaBordesTest` aporta aunque no sube la cobertura está en la [[Rama protegida|Rama-protegida]]:
un cambio de `RoundingMode.CEILING` a `RoundingMode.HALF_UP` pasa **todas** las pruebas de la plantilla y lo detectan dos de mis pruebas de borde.
