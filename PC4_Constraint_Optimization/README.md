# Trabajo grupal 2026-2: Optimización con restricciones aplicada a la economía

**Curso:** Métodos Numéricos 130146-A · **Nota grupal:** 20 puntos · **Entregable:** video de máximo 10 minutos

> **Nota:** el enunciado original contiene cinco ejercicios. Este repositorio recoge únicamente el **Ejercicio 3**, que fue el desarrollado por el grupo, junto con la rúbrica de calificación.

---

## Ejercicio 3: Riesgo de una cartera de 49 sectores

**Técnica:** programación semidefinida · **Herramientas:** Python con CVXPY y SCS

### Planteamiento

Se emplean los retornos mensuales, ponderados por valor, de las 49 carteras sectoriales de Kenneth French, desde enero de 2021 hasta diciembre de 2025. Con una ventana de 36 meses, la matriz muestral de correlación $\widehat{R}$ tiene rango a lo sumo 35. La ventana inicial 2021-2023 sirve para comprobar este hecho con los datos.

Antes de cada mes de 2024 y 2025, se calculan $\widehat{R}$ y la matriz diagonal $D$ de desviaciones estándar con los 36 meses previos. Para cada piso $\tau \in \{0{,}01;\ 0{,}05\}$ se busca la matriz simétrica $R$ de diagonal unitaria que resuelve

```math
\min_{R} \ \max_{i \ne j} \ \lvert R_{ij} - \widehat{R}_{ij} \rvert
\qquad \text{sujeto a} \qquad R \succeq \tau I.
```

Con cada matriz obtenida se minimiza la varianza de la cartera:

```math
\min_{w} \ w^\top D R D \, w
\qquad \text{sujeto a} \qquad w \ge 0, \quad \sum_i w_i = 1.
```

Como cartera de referencia se usa $\widehat{R}$ sin corregir.

### Figura de referencia

El gráfico del enunciado muestra el corte del conjunto de riesgo $z^\top \widehat{R} z \le 1$ antes de corregir, en dos direcciones de la matriz inicial: una dirección nula (eje horizontal) y la dirección principal (eje vertical).

### Tareas

1. Verificar el rango inicial. Escribir el programa semidefinido con una variable que acote los cambios de correlación. Comprobar la diagonal, el menor autovalor y la cota de ajuste.

2. En el mismo plano de la figura, dibujar el conjunto $z^\top R z \le 1$ con el piso elegido. Explicar qué ocurre con la dirección que tenía riesgo estimado igual a cero. Usar el mismo par de direcciones en ambos cortes.

3. Aplicar cada vector de pesos al retorno del mes siguiente. Elegir el piso con menor volatilidad realizada en 2024. Comparar la volatilidad mensual de esa política con la de la referencia en 2025, y explicar si la mejora de la matriz se traduce en un menor riesgo realizado.

### Datos y referencias

- Kenneth French, *49 Industry Portfolios* (CSV), bloque *Average Value Weighted Returns - Monthly*.
- Higham, *Computing the Nearest Correlation Matrix*.

---

## Rúbrica de calificación

**Nota grupal sobre 20 puntos.** La misma rúbrica se aplica a cualquiera de los cinco ejercicios. El puntaje de cada criterio resulta de sumar las evidencias de la tabla. Cada evidencia otorga el puntaje completo si es correcta y suficiente, la mitad si es parcialmente correcta, y cero si falta o es incorrecta.

| Criterio | Evidencia en el video | Máximo |
|---|---|:---:|
| **Formulación del modelo** | Define las variables con sus unidades (1 pt). Formula el objetivo y señala si se maximiza o se minimiza (1 pt). Representa bien las restricciones y el dominio (2 pts). | 4 |
| **Método y optimalidad** | Explica la resolución en Python con pasos reproducibles (2 pts). Aplica un argumento de optimalidad o verifica la solución con un método independiente adecuado al problema (2 pts). | 4 |
| **Resultados y verificación** | Reporta la solución y el valor objetivo de los escenarios pedidos (1 pt). Comprueba la factibilidad e identifica las restricciones activas cuando corresponda (2 pts). | 3 |
| **Intuición geométrica** | Representa un conjunto factible o una sección, e identifica los ejes o elementos del diagrama (1 pt). Ubica el óptimo y la frontera o decisión relevante (1 pt). Explica cómo la figura ayuda a entender el óptimo o su cambio entre escenarios (1 pt). | 3 |
| **Interpretación económica** | Cuantifica las diferencias entre escenarios (1 pt). Sustenta la decisión económica con los resultados y los supuestos del caso (2 pts). | 3 |
| **Presentación del video** | Expone con claridad y con apoyos legibles (1 pt). Los cuatro integrantes explican una parte del trabajo (1 pt). El video dura 10 minutos como máximo (1 pt). | 3 |
| **Total** | | **20** |

Los puntos por la participación de los cuatro integrantes y por la duración se otorgan completos siempre que se cumpla el requisito correspondiente.
