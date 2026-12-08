# Práctica Calificada 3, Parte II: Aproximación e interpolación

**Curso:** Métodos Numéricos 130146-A (2026-2) · **Puntaje total:** 6 puntos · **Modalidad:** individual · **Tiempo sugerido:** 40 minutos

## Organización

Se completa el cuaderno `PC3_Parte_II_Variante_2026-2.ipynb`, trabajando con NumPy en doble precisión y Matplotlib para las figuras. El cuaderno ya trae implementada una función de spline natural. No se permite formar inversas ni resolver el ajuste mediante las ecuaciones normales.

**Notación:** $M^T$ es la traspuesta de $M$, y para un vector real $z = (z_i)$ se usa la norma euclídea

```math
\lVert z \rVert_2 = \Big( \sum_i z_i^2 \Big)^{1/2}.
```

---

## 4. Ajuste de costos y diagnóstico (3 pts)

Se tienen los siguientes datos hipotéticos, que incluyen variación de medición:

| Producción $q_i$ (cientos de unidades) | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Costo $C_i$ (miles de soles) | 15 | 20 | 28 | 39 | 50 | 65 |

Se ajusta por mínimos cuadrados el modelo

```math
\widehat{C}(q) = \alpha + \beta q + \gamma q^2.
```

Se denota $\widehat{\theta} = (\alpha, \beta, \gamma)^T$ al vector de coeficientes ajustados, $b = (C_1, \dots, C_6)^T$ al vector de costos observados y $A \in \mathbb{R}^{6 \times 3}$ a la matriz de diseño asociada a la base $1, q, q^2$. La factorización QR reducida es $A = QR$, con $Q \in \mathbb{R}^{6 \times 3}$ de columnas ortonormales y $R \in \mathbb{R}^{3 \times 3}$ triangular superior.

**a) (1,5 pts)** Completar la matriz de diseño, aplicar la QR reducida y resolver

```math
R\widehat{\theta} = Q^T b.
```

Reportar $\widehat{\theta}$, $\lVert r \rVert_2$ y $\lVert A^T r \rVert_2$, donde $r = b - A\widehat{\theta}$. Graficar los datos junto con el ajuste.

**b) (0,5 pts)** Calcular el costo marginal en $q = 3{,}5$ y expresarlo en soles por unidad física producida.

**c) (1 pt)** Un asistente sostiene: "como $\lVert r \rVert_2 > 0$, el algoritmo QR no encontró un minimizador". Evaluar esta afirmación con ambos diagnósticos y decir qué se puede concluir sobre la calidad del ajuste. Responder en máximo tres líneas.

---

## 5. Curva de descuento y valoración de un bono (3 pts)

Una curva de descuento debe reproducir los precios de los bonos cupón cero con los que fue calibrada. El factor $D(t)$ es el precio hoy de recibir un sol dentro de $t$ años. Los datos hipotéticos, ya calibrados, son:

| Vencimiento $t_i$ (años) | 0 | 1 | 2 | 3 | 5 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Factor $D_i$ | 1 | 0,992 | 0,981 | 0,865 | 0,72 |

Aquí $D(0) = 1$ es una normalización; para $t_i > 0$, el precio de un bono de nominal 100 soles es $100 D_i$. En este ejercicio, el modelo de valoración exige que $D(t) > 0$ y que $D$ sea no creciente.

Se compara el spline cúbico natural $S$ de los pares $(t_i, D_i)$ con la regla *log-lineal*

```math
L(t) = \exp\big(\ell(t)\big),
```

donde $\ell$ interpola linealmente los pares $(t_i, \log D_i)$, con $\log$ el logaritmo natural y $\exp(u) = e^u$.

Un nuevo bono paga 3, 3 y 103 soles en $t = 0{,}75$; $1{,}75$ y $2{,}75$, respectivamente, de modo que su precio es

```math
P = 3\,D(0{,}75) + 3\,D(1{,}75) + 103\,D(2{,}75).
```

**a) (1 pt)** Construir $L$ y $S$. Para cada una, reportar los tres factores en las fechas de pago, el precio $P$ y el máximo error en los nodos de calibración.

**b) (1 pt)** Sobre la malla uniforme $\tau_j = j/200$, con $j = 0, \dots, 1000$, en $[0, 5]$, reportar el factor mínimo y el mayor incremento

```math
\Delta_{\max} = \max_{0 \le j < 1000} \big[ D(\tau_{j+1}) - D(\tau_j) \big].
```

Contar además cuántos incrementos superan $10^{-10}$. Graficar ambas curvas con los nodos, incluyendo un acercamiento a $[0, 2]$.

**c) (1 pt)** Recomendar una regla para este ejercicio y justificar por qué la log-lineal conserva la positividad y la monotonía. Indicar si un ajuste cuadrático por mínimos cuadrados garantizaría reproducir los precios de calibración. Responder en máximo cuatro líneas.

---

## Entrega

Cuaderno `.ipynb` ejecutado, con tablas, figuras y respuestas breves para los apartados 4(c) y 5(c).

## Contexto del ejercicio 5

Caso docente inspirado en Hagan, P. S. y West, G. (2006), *Interpolation Methods for Curve Construction*, Applied Mathematical Finance, 13(2), 89–129. Los datos son hipotéticos.
