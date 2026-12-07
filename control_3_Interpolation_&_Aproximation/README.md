# Control: Aproximación e interpolación en economía

**Curso:** Métodos Numéricos 130146-A (2026-2) · **Puntaje total:** 5 puntos · **Modalidad:** individual · **Duración estimada:** 90 minutos

## Indicaciones de entrega

Se entrega un cuaderno ejecutado completo y su exportación a PDF (máximo cuatro páginas de resultados y respuestas), con las tablas, figuras y justificaciones pedidas. Se pueden usar NumPy, SciPy y Matplotlib. Se debe trabajar con la precisión completa y redondear solo al presentar los resultados.

---

## 1. Producción y costos (2 pts)

Una empresa registra distintos niveles de producción $q_i$ y sus costos totales $C_i$. La producción está en cientos de unidades y el costo en miles de soles. Los datos son hipotéticos y reflejan observaciones con variación operativa y error de medición.

| $q_i$ | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $C_i$ | 13 | 17 | 24 | 32 | 43 | 56 |

La empresa propone modelar su costo con una función cuadrática:

```math
\widehat{C}(q) = \alpha + \beta q + \gamma q^2,
```

eligiendo los coeficientes que minimizan la suma de los errores al cuadrado en las seis observaciones.

**a) (0,75 pts)** Plantear el problema como

```math
\min_{\theta \in \mathbb{R}^3} \lVert A\theta - b \rVert_2^2,
```

especificando $A$, $b$ y $\theta$. Calcular los coeficientes con la factorización QR reducida, resolviendo el sistema triangular resultante, y reportar $\lVert b - A\widehat{\theta} \rVert_2$. No se permite formar la inversa ni resolver las ecuaciones normales.

**b) (0,75 pts)** Estimar el costo total y el costo marginal en $q = 4$, indicando las unidades de cada uno. Graficar las observaciones junto con la función ajustada en $[1, 6]$ y determinar, apoyándose en las derivadas, si el costo estimado es creciente y convexo en ese intervalo.

**c) (0,50 pts)** Demostrar que $A$ tiene rango columna completo, usando que un polinomio de grado a lo sumo dos con tres raíces distintas es el polinomio nulo. Concluir sobre la unicidad del minimizador. Comprobar numéricamente que

```math
A^T (b - A\widehat{\theta}) \approx 0
```

e interpretar esta condición de optimalidad.

**Criterio de evaluación.** Cada cifra debe ir acompañada de su formulación matemática y de una breve interpretación económica. Se debe distinguir el residual del ajuste (lo que el modelo no explica) de los errores que pueda introducir el cálculo numérico.

---

## 2. Una regla de consumo y ahorro (3 pts)

Un hogar vive durante dos periodos. En el primero cuenta con recursos $m > 0$, consume $c$ y ahorra $a = m - c \ge 0$. En el segundo consume $a + Y$, donde $Y$ toma el valor 1 o 3 con igual probabilidad. El ahorro rinde un retorno bruto de 1, la utilidad es $u(c) = -1/c$ y el factor de descuento es $0{,}96$.

Para una elección interior, la condición de optimalidad es

```math
\frac{1}{c^2} = \frac{0{,}96}{2} \left( \frac{1}{(a+1)^2} + \frac{1}{(a+3)^2} \right).
```

El método de la malla endógena fija valores de ahorro y de ellos obtiene el consumo y los recursos correspondientes:

```math
c_i = \left[ \frac{0{,}96}{2} \left( \frac{1}{(a_i+1)^2} + \frac{1}{(a_i+3)^2} \right) \right]^{-1/2},
\qquad
m_i = a_i + c_i.
```

Así se obtienen decisiones óptimas solo en ciertos niveles de recursos; para evaluar la regla de consumo entre esos puntos hace falta interpolar. Se usa $a_i \in \{0;\ 0{,}5;\ 1;\ 2;\ 4\}$ con índices $i = 0, \dots, 4$. La restricción de no endeudamiento implica que $c(m) = m$ para $0 < m \le m_0$. Se debe incluir además el punto límite $(0, 0)$ al construir las curvas, aunque la utilidad no esté definida en $c = 0$.

**a) (0,50 pts)** Construir la tabla $(a_i, m_i, c_i)$ y comprobar que los $m_i$ están estrictamente ordenados. Explicar por qué los nodos de interpolación son los $m_i$ y qué papel cumplen los $a_i$ en su construcción.

**b) (0,75 pts)** Construir el interpolante lineal por tramos $L(m)$ con los cinco pares $(m_i, c_i)$ y el punto $(0, 0)$. Escribir la fórmula de un tramo genérico y calcular el consumo y el ahorro que predice para $m = 4$. Verificar las condiciones de interpolación. Se puede usar `numpy.interp`.

**c) (0,75 pts)** Construir un spline cúbico natural $S(m)$ para los mismos seis pares, indicando sus condiciones de continuidad y de frontera. Se puede usar `CubicSpline(x, y, bc_type='natural')`. Graficar $L$, $S$, los nodos y la recta $c = m$ en $[0, m_4]$. Sobre una malla uniforme de 1001 puntos, reportar

```math
\min \big( m - L(m) \big) \quad \text{y} \quad \min \big( m - S(m) \big).
```

¿Alguno de los dos predice endeudamiento? Si es así, señalar un punto donde ocurra. Usar una tolerancia de $10^{-10}$ para descartar ruido de redondeo.

**d) (1,00 pt)** Demostrar que, si los extremos de un tramo cumplen $0 \le c_i \le m_i$, entonces su interpolación lineal cumple $0 \le L(m) \le m$ en todo el tramo, usando una combinación convexa de los extremos.

Después, en máximo 100 palabras, recomendar una regla para este hogar y explicar qué tratamiento necesita la zona $0 \le m \le m_0$ si se quiere usar interpolación cúbica en el resto. La recomendación debe sustentarse en la demostración y en el experimento anteriores.

---

## Origen y alcance

Adaptación con fines docentes de Carroll, C. D. (2006), *The method of endogenous gridpoints for solving dynamic stochastic optimization problems*, Economics Letters, 91(3), 312–320. [doi:10.1016/j.econlet.2005.09.013](https://doi.org/10.1016/j.econlet.2005.09.013). El modelo de dos periodos, los parámetros y la comparación con un spline natural son decisiones propias de esta tarea.
