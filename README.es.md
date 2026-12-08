# Métodos Numéricos: trabajos del curso
🌐 [English](./README.md) | **Español**

Repositorio con los controles, prácticas calificadas y el trabajo grupal desarrollados en el curso **Métodos Numéricos 130146-A** (ciclo 2026-2), de la Facultad de Economía de la Universidad del Pacífico.

El hilo del curso es una idea que se repite en todas las entregas: **resolver bien un problema numérico no es lo mismo que modelarlo bien**, y por eso cada resultado debe acompañarse de diagnósticos (condicionamiento, estabilidad, residuos, factibilidad) y de una interpretación económica.

## Contenido

| Carpeta | Tipo | Tema |
|---|---|---|
| [`control-1-numerical-stability`](./control-1-numerical-stability) | Control | Estabilidad numérica |
| [`control_2_Linear_systems`](./control_2_Linear_systems) | Control | Sistemas lineales y métodos iterativos (modelo insumo-producto de Leontief) |
| [`control_3_Interpolation_&_Aproximation`](./control_3_Interpolation_&_Aproximation) | Control | Aproximación e interpolación en economía (ajuste de costos, regla de consumo y ahorro) |
| [`PC1_sensitivity_&_Stability`](./PC1_sensitivity_&_Stability) | Práctica calificada 1 | Sensibilidad y estabilidad en el rendimiento acumulado |
| [`PC2_Lineal_Systems`](./PC2_Lineal_Systems) | Práctica calificada 2 | Sistemas lineales |
| [`PC3_Approximation_&_Interpolation`](./PC3_Approximation_&_Interpolation) | Práctica calificada 3 | Aproximación e interpolación (ajuste de costos y curva de descuento) |
| [`PC4_Constraint_Optimization`](./PC4_Constraint_Optimization) | Trabajo grupal (PC4) | Optimización con restricciones (riesgo de una cartera de 49 sectores) |

Cada carpeta incluye el cuaderno `.ipynb` con el desarrollo y, en la mayoría de los casos, un `README.md` con el enunciado parafraseado.

## Temas por bloque

**Estabilidad y sensibilidad.** Condicionamiento de un problema frente a estabilidad de un algoritmo, propagación de errores de redondeo y comparación de algoritmos equivalentes en teoría, pero distintos en aritmética de punto flotante (por ejemplo, calcular un rendimiento acumulado de forma directa o con `log1p` y `expm1`).

**Sistemas lineales.** Solución directa con `solve` y factorización LU sin formar la inversa, número de condición, error inverso relativo, iteraciones de punto fijo con criterios de parada y cotas a posteriori, aplicados al modelo de Leontief con datos del INEI.

**Aproximación e interpolación.** Mínimos cuadrados mediante factorización QR, interpolación lineal por tramos, splines cúbicos y reglas que preservan propiedades económicas (positividad, monotonía, restricción de no endeudamiento).

**Optimización con restricciones.** Programación semidefinida para corregir una matriz de correlación estimada y minimizar la varianza de una cartera, con evaluación fuera de muestra.

## Herramientas

- Python 3
- NumPy, SciPy, pandas y Matplotlib
- CVXPY y SCS (trabajo grupal de optimización)
- Jupyter Notebook / Google Colab

## Cómo reproducir los resultados

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/lukasadrianzen-code/Numerical_methods_coursework.git
   ```

2. Instalar las dependencias:

   ```bash
   pip install numpy scipy pandas matplotlib cvxpy scs jupyter
   ```

3. Abrir el cuaderno de la carpeta que interese con Jupyter o subirlo a Google Colab, y ejecutarlo de inicio a fin.

## Notas

- Los enunciados incluidos en los `README.md` están **parafraseados**. El material original pertenece a la Universidad del Pacífico y a sus docentes.
- En las prácticas con parte manual (por ejemplo, la Parte I de la PC1), el desarrollo se hizo a mano en clase y **no está en el cuaderno**.
- Los datos de los casos son hipotéticos o provienen de las fuentes públicas citadas en cada enunciado.
- Este repositorio es un registro personal del trabajo del curso, no una solución de referencia.

## Autor

Lukas Adrianzen · Universidad del Pacífico
