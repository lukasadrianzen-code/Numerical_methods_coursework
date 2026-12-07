# Práctica Calificada 1: Rendimiento acumulado, sensibilidad y estabilidad

**Curso:** Métodos Numéricos 130146-A (2026-2) · **Puntaje total:** 20 puntos · **Modalidad:** individual · **Duración:** 90 minutos

## Organización

La práctica tiene dos partes de 45 minutos cada una. La Parte I se resuelve a mano y la Parte II en Colab. Se entregan las hojas de desarrollo y el cuaderno `.ipynb` ejecutado.

---

## Parte I. Análisis manual (10 pts)

> **Nota:** esta parte se desarrolló **a mano durante la clase**, por lo que su solución **no está incluida en el notebook** de este repositorio. Se transcribe el enunciado solo como contexto de la Parte II.

Una inversión rinde una tasa efectiva $r > 0$ a lo largo de $n = 120$ periodos. Su rendimiento acumulado, descontando el capital inicial, es

```math
F(r) = (1 + r)^n - 1 = \operatorname{expm1}\big(n \operatorname{log1p}(r)\big).
```

Se comparan dos secuencias de cálculo:

**Algoritmo A (directo):**

```math
s \leftarrow 1 + r, \qquad p \leftarrow s^n, \qquad y_A \leftarrow p - 1.
```

**Algoritmo B (estable):**

```math
\ell \leftarrow \operatorname{log1p}(r), \qquad v \leftarrow n\ell, \qquad y_B \leftarrow \operatorname{expm1}(v).
```

Para cada función elemental $\phi$ se usa el modelo de error

```math
\mathrm{fl}\big(\phi(z)\big) = \phi(z)(1 + \delta_i), \qquad |\delta_i| \le u,
```

despreciando los productos de perturbaciones. Se asume que `log1p` y `expm1` están correctamente redondeadas. Además, para este análisis se toma la potencia $y \mapsto y^m$ (con $m$ entero positivo) como una función elemental disponible, de modo que

```math
\mathrm{fl}(y^m) = y^m (1 + \delta_i), \qquad |\delta_i| \le u.
```

### 1. Sensibilidad a la tasa de entrada (4 pts)

La tasa disponible es $\widetilde{r} = r + \Delta r = r(1 + \varepsilon_r)$, con $|\varepsilon_r| \le \eta$. Se pide obtener la aproximación diferencial del error de salida y deducir una cota de la forma

```math
\frac{|\Delta F_{\text{entrada}}|}{|F(r)|} \lesssim \kappa_r(r)\, \eta.
```

Luego se debe calcular $\lim_{r \to 0} \kappa_r(r)$ y concluir si el problema se vuelve mal condicionado para tasas pequeñas. La conclusión debe referirse a la función $F$ y no a un algoritmo en particular.

### 2. Comparación de los dos algoritmos (6 pts)

Suponiendo ahora que $r$ es exacto, se deben propagar los tres errores locales de cada algoritmo y escribir la aproximación de primer orden de $\widehat{y}_q - F(r)$ para $q \in \{A, B\}$. Se pueden usar $\ell = \log(1 + r)$ y $e^{n\ell} = (1 + r)^n$.

Después se comparan las cotas relativas cuando $r \to 0$: identificar qué coeficientes se amplifican en A, mostrar por qué B se mantiene del orden de $u$ y proponer una recomendación de implementación. Se debe distinguir explícitamente entre el condicionamiento del problema y la estabilidad del algoritmo.

---

## Parte II. Evidencia computacional en Colab (10 pts)

Se trabaja con el cuaderno `PC1_Colab_Rendimiento_Acumulado_2026-2.ipynb`. Para $n = 120$, el gráfico base compara el error algorítmico relativo de A y B en las tasas

```math
r_k = 10^{-k}, \qquad k = 1, \dots, 18,
```

tomando como referencia un cálculo con 90 cifras decimales.

### 3. Interpretación del gráfico (6 pts)

En una sola respuesta de máximo 180 palabras:

- Describir las curvas e indicar desde qué tasa se separan de forma clara.
- Relacionar su comportamiento con las cotas de la Parte I.
- Explicar por qué A llega a devolver cero, por qué eso no significa que $F(r) = 0$ y por qué B sigue dando un resultado útil.

La respuesta debe apoyarse en valores leídos del gráfico y escribirse en la celda Markdown **Respuesta 3**.

### 4. Modificación a `float32` y conclusión (4 pts)

En la única celda **MODIFICACIÓN**, repetir el experimento con `dtype=np.float32` y $k = 1, \dots, 12$, manteniendo en la leyenda $u$ definido como `np.finfo(dtype).eps/2`.

En **Respuesta 4**, reportar la primera tasa para la cual A devuelve cero en cada precisión y explicar el desplazamiento entre ambas. Cerrar con una recomendación de a lo sumo tres líneas para calcular rendimientos acumulados con tasas muy pequeñas.

---

## Entrega mínima

El cuaderno debe incluir los dos gráficos, las Respuestas 3 y 4, y todas las celdas ejecutadas. No se deben eliminar puntos de las gráficas ni reemplazar la referencia con `Decimal`.

## Rúbrica

| Criterio | Puntos |
|---|---|
| Sensibilidad y condicionamiento de $F$ | 4 |
| Propagación y comparación de los algoritmos | 6 |
| Interpretación integrada del gráfico | 6 |
| Modificación a `float32` y recomendación | 4 |
| **Total** | **20** |
