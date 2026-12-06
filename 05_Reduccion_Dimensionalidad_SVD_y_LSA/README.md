# 05. Reducción Dimensional, SVD y LSA

## Introducción

Al representar documentos mediante Bag-of-Words o TF-IDF, podemos obtener matrices con miles de columnas. La reducción dimensional busca representar estos documentos en un espacio de menor dimensión, conservando la mayor cantidad posible de información.

## 1. Descomposición en Valores Singulares (SVD)

Sea $A\in\mathbb{R}^{m\times n}$ una matriz de rango $r$. Podemos descomponerla de la siguiente manera:

$$
A=U\Sigma V^T
$$

Donde:

- $U\in\mathbb{R}^{m\times m}$ es una matriz ortogonal.
- $V\in\mathbb{R}^{n\times n}$ es una matriz ortogonal.
- $\Sigma\in\mathbb{R}^{m\times n}$ contiene los valores singulares en su diagonal.

Los valores singulares se ordenan de mayor a menor:

$$
\sigma_1\geq\sigma_2\geq\cdots\geq\sigma_r>0
$$

Estos valores se obtienen a partir de los valores propios de $A^TA$:

$$
\sigma_i=\sqrt{\lambda_i}
$$

También podemos expresar la matriz como una suma de matrices de rango uno:

$$
A=\sum_{i=1}^{r}\sigma_i u_i v_i^T
$$

Cada término representa una parte de la información contenida en la matriz original.

## 2. SVD truncada

En lugar de utilizar todos los valores singulares, podemos conservar únicamente los $k$ mayores, donde $k\leq r$.

$$
A_k=U_k\Sigma_kV_k^T
$$

Equivalentemente:

$$
A_k=\sum_{i=1}^{k}\sigma_i u_i v_i^T
$$

De esta manera, obtenemos una aproximación de la matriz original cuyo rango es menor o igual a $k$.

En Python podemos utilizar `TruncatedSVD` de scikit-learn para realizar esta reducción.

## 3. Norma de Frobenius

Para medir la diferencia entre la matriz original y su aproximación, podemos utilizar la norma de Frobenius.

Sea $A=(a_{ij})$ una matriz. Definimos:

$$
\|A\|_F=\sqrt{\sum_{i=1}^{m}\sum_{j=1}^{n}a_{ij}^2}
$$

Esta norma también puede expresarse mediante los valores singulares:

$$
\|A\|_F^2=\sum_{i=1}^{r}\sigma_i^2
$$

Por lo tanto, podemos medir el error de reconstrucción mediante:

$$
\|A-A_k\|_F
$$

Cuanto menor sea este valor, más cercana será la aproximación a la matriz original.

## 4. Teorema de Eckart-Young

El teorema de Eckart-Young establece que la SVD truncada proporciona una mejor aproximación de rango menor o igual a $k$ respecto a la norma de Frobenius.

Es decir:

$$
A_k\in\arg\min_{\mathrm{rango}(B)\leq k}\|A-B\|_F
$$

Además, el error está dado por:

$$
\|A-A_k\|_F=\sqrt{\sum_{i=k+1}^{r}\sigma_i^2}
$$

Esto significa que el error depende de los valores singulares que decidimos eliminar.

### Ejemplo

Consideremos la matriz:

$$
A=\begin{pmatrix}
5&0&0\\
0&3&0\\
0&0&1
\end{pmatrix}
$$

Sus valores singulares son 5, 3 y 1.

Si conservamos únicamente el mayor:

$$
A_1=\begin{pmatrix}
5&0&0\\
0&0&0\\
0&0&0
\end{pmatrix}
$$

El error de reconstrucción es:

$$
\|A-A_1\|_F=\sqrt{3^2+1^2}=\sqrt{10}
$$

Si conservamos los dos mayores:

$$
A_2=\begin{pmatrix}
5&0&0\\
0&3&0\\
0&0&0
\end{pmatrix}
$$

Obtenemos:

$$
\|A-A_2\|_F=1
$$

Como podemos ver, al aumentar el número de componentes disminuye el error de reconstrucción.

## 5. Análisis Semántico Latente (LSA)

LSA utiliza la SVD truncada para representar documentos en un espacio de menor dimensión e identificar relaciones entre palabras y documentos.

Sea $A$ una matriz documento-término, donde cada fila representa un documento y cada columna una palabra del vocabulario.

Aplicando SVD truncada:

$$
A_k=U_k\Sigma_kV_k^T
$$

La representación de los documentos en el nuevo espacio está dada por:

$$
Z=AV_k=U_k\Sigma_k
$$

Si originalmente tenemos $n$ términos, cada documento pasa de estar representado en $\mathbb{R}^n$ a estar representado en $\mathbb{R}^k$.

Las filas de $V_k^T$ contienen los pesos asociados a las palabras en cada componente. Estos pesos nos permiten interpretar posibles temas presentes en el corpus.

Por ejemplo, palabras como `perro`, `gato` y `mascota` podrían tener pesos importantes dentro de un mismo componente.

Sin embargo, los componentes no siempre corresponden a temas fáciles de interpretar.

## 6. Análisis de Componentes Principales (PCA)

PCA busca encontrar las direcciones en las que los datos presentan mayor varianza.

Sea $X$ una matriz de datos centrados con $m$ observaciones. Su matriz de covarianzas está dada por:

$$
S=\frac{1}{m-1}X^TX
$$

La primera componente principal corresponde al vector propio asociado al mayor valor propio de $S$.

Podemos expresar este problema como:

$$
\max_{\|v\|=1}v^TSv
$$

Las siguientes componentes se obtienen buscando direcciones ortogonales que expliquen la mayor varianza restante.

Si $V_k$ contiene los primeros $k$ vectores propios, la proyección de los datos está dada por:

$$
Z=XV_k
$$

### Varianza explicada

La proporción de varianza explicada por las primeras $k$ componentes es:

$$
R_k=\frac{\sum_{i=1}^{k}\lambda_i}{\sum_{i=1}^{n}\lambda_i}
$$

Esto nos permite decidir cuántas componentes conservar dependiendo de la cantidad de varianza que queremos mantener.

## 7. Comparación entre PCA y LSA

| PCA | LSA |
|---|---|
| Trabaja con datos centrados. | Generalmente trabaja sin centrar los datos. |
| Busca conservar la mayor varianza. | Busca obtener una aproximación de bajo rango. |
| Se relaciona con la matriz de covarianzas. | Utiliza SVD truncada sobre una matriz documento-término. |
| Se utiliza en distintos tipos de datos. | Se utiliza principalmente en el análisis de textos. |

Ambos métodos permiten representar datos en espacios de dos o tres dimensiones para visualizar relaciones entre observaciones.

## 8. Prácticas computacionales

Los principales temas de las prácticas de este módulo son:

- Reducción dimensional mediante PCA.
- Representación de documentos mediante TF-IDF y LSA.
- Descomposición en valores singulares.
- Visualización de documentos en dos y tres dimensiones.
- Error de reconstrucción de matrices.
- Comparación entre PCA y LSA.

## 9. Ventajas y limitaciones

| Ventajas | Limitaciones |
|---|---|
| Reduce la dimensionalidad de los datos. | Puede perder información relevante. |
| Facilita la visualización de documentos. | Los componentes pueden ser difíciles de interpretar. |
| Permite identificar relaciones entre términos. | No considera directamente el orden de las palabras. |
| Puede reducir el costo computacional de procesos posteriores. | Depende del número de componentes seleccionadas. |

Algunas aplicaciones de estos métodos son la búsqueda de documentos, la identificación de temas y los sistemas de recomendación.

## 10. Reflexión personal

Desde las matemáticas aplicadas, me parece interesante cómo podemos utilizar conceptos del álgebra lineal, como los valores propios, la ortogonalidad y las normas matriciales, para encontrar relaciones entre documentos.

El teorema de Eckart-Young nos permite justificar matemáticamente por qué conservar los mayores valores singulares es una buena manera de aproximar una matriz.

Sin embargo, reducir el error de reconstrucción no significa necesariamente conservar toda la información semántica de un texto. Por eso, considero importante elegir el número de componentes dependiendo del problema que queremos resolver.

## Infografía

![Infografía de reducción dimensional, SVD y LSA](./Infografia_05.png)

## Referencias

- Notas y prácticas de clase.
- Golub, G. H. y Van Loan, C. F. (2013). *Matrix Computations*.
- Eckart, C. y Young, G. (1936). *The Approximation of One Matrix by Another of Lower Rank*.
- [Documentación de TruncatedSVD](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html)
- [Documentación de PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)

## Módulo siguiente

[06. Redes Neuronales para PLN](../06_Redes_Neuronales_para_PLN/)
