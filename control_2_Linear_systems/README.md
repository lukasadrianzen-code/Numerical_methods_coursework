# Control 2: Sistemas lineales, auditar antes de confiar

**Curso:** Métodos Numéricos 130146-A (2026-2) · **Puntaje total:** 5 puntos · **Modalidad:** individual · **Duración estimada:** hasta 2 horas

## Objetivo

Revisar de forma crítica una solución computacional de un modelo insumo-producto que parece correcta. Se busca descubrir por qué un resultado numéricamente "limpio" puede estar respondiendo a un modelo equivocado, y sustituirlo por un procedimiento reproducible, con diagnósticos y útil para decidir.

## Contexto del caso

Un equipo de análisis económico quiere calcular cuánta producción total se necesita para satisfacer un vector de demanda final. Para ello se usa el modelo de Leontief:

```math
x = Cx + d, \qquad (I - C)x = d,
```

donde $x$ y $d$ están en millones de nuevos soles y $c_{ij}$ es el insumo del producto $i$ que se necesita por cada unidad producida por el sector $j$.

Se trabaja con un extracto de cuatro productos de la *Matriz Insumo-Producto a precios básicos total, 2007* del INEI (101 productos, precios corrientes, millones de nuevos soles):

```math
Z =
\begin{pmatrix}
449 & 1911 & 0 & 544 \\
0 & 122 & 0 & 0 \\
0 & 0 & 0 & 0 \\
17 & 11 & 14 & 0
\end{pmatrix},
\qquad
q =
\begin{pmatrix}
15849 \\ 9490 \\ 1013 \\ 657
\end{pmatrix},
\qquad
d =
\begin{pmatrix}
3000 \\ 1500 \\ 200 \\ 300
\end{pmatrix}.
```

Filas y columnas siguen este orden:

1. Productos agrícolas
2. Animales vivos y productos pecuarios
3. Productos de la caza, silvicultura y madera
4. Servicios agrícolas y ganaderos

Aquí $z_{ij}$ es lo que se compra del producto $i$ para producir el producto $j$, y $q_j$ es la producción total del sector $j$.

### Solución propuesta originalmente

Un asistente entregó el siguiente código y aseguró que la solución es correcta, estable y que el sistema está bien condicionado porque el residuo es prácticamente cero:

```python
C = Z / q[:, None]
M = np.eye(4) - C
x = np.linalg.inv(M) @ d
residuo = np.linalg.norm(M @ x - d)
print(x, residuo)
```

Además sugirió resolver por iteración, $x^{(k+1)} = Cx^{(k)} + d$, parando solo cuando $\lVert x^{(k+1)} - x^{(k)} \rVert_2 < 10^{-8}$. Si se alcanzan 25 iteraciones, la función devuelve el último vector sin indicar que no hubo convergencia.

## Trabajo solicitado

Se debe usar el cuaderno base entregado. Cada afirmación tiene que respaldarse en una definición, una cifra o un experimento reproducible. Importa justificar qué número resuelve qué problema, no obtener un valor aislado.

### 1. Reconstrucción del modelo (0,80 pts)

a) Usando el significado de $z_{ij}$ y $q_j$, construir correctamente $C$ y $M = I - C$. Explicar en una o dos frases qué se normaliza y por qué.

b) Comprobar dimensiones, unidades y signos de las entradas, y verificar que $\rho(C) < 1$. Interpretar esta condición en términos del modelo económico.

### 2. Auditoría de la solución propuesta (1,35 pts)

a) Señalar al menos tres debilidades concretas, incluyendo: la construcción de $C$, el uso explícito de la inversa y la conclusión que se saca a partir del residuo absoluto.

b) Ejecutar la propuesta tal como llegó y compararla con el modelo corregido, reportando la discrepancia relativa:

```math
\frac{\lVert x_{\text{probable}} - x_{\text{correcto}} \rVert_2}{\lVert x_{\text{correcto}} \rVert_2}
```

c) Explicar cómo una solución puede tener residuo casi nulo y aun así responder una pregunta económica distinta. Diferenciar entre modelo, algoritmo, residuo y condicionamiento.

### 3. Solución directa robusta y reutilizable (1,25 pts)

a) Resolver $Mx = d$ con `solve` o con una factorización LU, sin calcular $M^{-1}$. Reportar el error inverso relativo

```math
\eta = \frac{\lVert d - Mx \rVert_2}{\lVert M \rVert_2 \, \lVert x \rVert_2 + \lVert d \rVert_2}
```

y el número de condición $\kappa_2(M)$.

b) Con una única factorización, resolver a la vez tres escenarios: $d$, $d + 0{,}10\, d_1 e_1$ y $d + 0{,}10\, d_2 e_2$. Presentar una tabla compacta con la producción total y la variación porcentual por sector.

c) Interpretar qué sectores transmiten más el aumento de cada demanda. No atribuir causalidad más allá de este modelo reducido.

### 4. Iteración corregida y prueba de estrés (0,80 pts)

Mejorar la iteración para que en cada paso guarde el cambio relativo y $\eta$, termine por tolerancia o por máximo de iteraciones, y devuelva de forma explícita el motivo de salida. Probarla con el caso INEI y con la siguiente matriz:

```math
C_{\text{stress}} =
\begin{pmatrix}
0.35 & 0.25 & 0.10 & 0.10 \\
0.20 & 0.35 & 0.15 & 0.05 \\
0.10 & 0.15 & 0.40 & 0.20 \\
0.10 & 0.10 & 0.20 & 0.45
\end{pmatrix}
```

En ambos casos usar $d$ y $x^{(0)} = 0$. Reportar $\rho(C)$, número de iteraciones y motivo de salida, y graficar $\eta_k$ en escala semilogarítmica. Explicar por qué el segundo caso converge más despacio. Tratarlo como una prueba numérica sintética, no como una estimación del INEI.

### 5. Recomendación ejecutiva (0,30 pts)

En máximo 160 palabras: ¿se aceptaría la respuesta inicial?, ¿qué se modificaría antes de automatizar el análisis? y ¿qué evidencia se guardaría para auditar ejecuciones futuras?

### 6. Demostración corta (0,50 pts)

Sea la iteración $x^{(k+1)} = Cx^{(k)} + d$ con punto fijo $x^*$, y supóngase que $\alpha = \lVert C \rVert_2 < 1$.

a) Probar por inducción que, definiendo $e^{(k)} = x^* - x^{(k)}$, se cumple

```math
e^{(k)} = C^k e^{(0)}.
```

Concluir que $x^{(k)} \to x^*$ y dar una cota para $\lVert e^{(k)} \rVert_2$.

b) Partiendo de

```math
x^* - x^{(k)} = \sum_{j=k}^{\infty} \left( x^{(j+1)} - x^{(j)} \right),
```

demostrar la cota a posteriori

```math
\lVert x^* - x^{(k)} \rVert_2 \le \frac{\alpha}{1-\alpha} \, \lVert x^{(k)} - x^{(k-1)} \rVert_2.
```

Explicar en una frase por qué fijarse solo en que el cambio entre iteraciones sea pequeño, sin conocer $\alpha$ ni revisar el residuo, es un criterio insuficiente.

## Entregables y reglas

- Un cuaderno `.ipynb` ejecutado completo, con código, salidas y respuestas breves en las celdas indicadas.
- El mismo cuaderno exportado a PDF; no se pide un informe aparte.
- Trabajar en doble precisión. Se permite NumPy, SciPy, pandas y Matplotlib.
- Si se usa una herramienta de IA, el estudiante sigue siendo responsable de cada definición, dato, resultado y conclusión. La auditoría debe ser propia y reproducible.

## Distribución sugerida del tiempo

Modelo: 15 min · Auditoría: 25 min · Solución directa y escenarios: 30 min · Iteración: 20 min · Recomendación: 10 min · Demostración: 10 min · Revisión final: 10 min.

## Rúbrica

| Criterio | Puntos |
|---|---|
| Modelo, orientación de los datos y condiciones básicas | 0,80 |
| Auditoría crítica, evidencia cuantitativa y distinciones conceptuales | 1,35 |
| Solución directa robusta, diagnósticos y reutilización | 1,25 |
| Iteración mejorada, prueba de estrés e interpretación | 0,80 |
| Recomendación ejecutiva precisa | 0,30 |
| Demostración de convergencia y cota a posteriori | 0,50 |
| **Total** | **5,00** |

**Criterio transversal:** los errores aritméticos aislados se penalizan poco si el método y la interpretación son coherentes. En cambio, se exige mucho en tres casos: conclusiones que no se derivan de la evidencia, confundir resolver bien con modelar bien, y omitir el motivo de salida de un algoritmo.
