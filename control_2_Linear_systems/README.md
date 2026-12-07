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

Un asistente entregó el siguiente código y aseguró que la solución
