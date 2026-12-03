# 03. Representación vectorial y similitud

## Introducción

Para que una computadora pueda procesar el lenguaje natural, es necesario transformar las palabras y los documentos en representaciones numéricas. Esto permite utilizar herramientas de álgebra lineal para analizar, comparar y clasificar textos.

En este módulo se estudian diferentes métodos de representación vectorial, desde representaciones binarias hasta vectores que incorporan información semántica.

## Cuadernos de trabajo

| Notebook | Descripción |
|---|---|
| [One-Hot Encoding](./01_One_Hot_Encoding.ipynb) | Representación binaria de palabras y análisis del costo de almacenamiento. |
| [Bag-of-Words](./02_Bag_of_Words.ipynb) | Representación de documentos y comparación mediante producto punto. |
| [Frecuencia de términos](./03_Frecuencia_de_Terminos.ipynb) | Conteo, normalización y construcción de vectores de documentos. |
| [Embeddings GloVe](./04_Embeddings_GloVe.ipynb) | Representación semántica de palabras mediante vectores preentrenados. |

## 1. One-Hot Encoding

Sea un vocabulario $V=\{w_1,w_2,\ldots,w_n\}$ compuesto por $n$ palabras distintas.

Cada palabra $w_i$ se representa mediante un vector de la base canónica de $\mathbb{R}^n$:

$$
(e_i)_j =
\begin{cases}
1 & \text{si } i=j,\\
0 & \text{si } i\neq j.
\end{cases}
$$

Por ejemplo, para el vocabulario formado por las palabras gato, perro y casa:

| Palabra | Gato | Perro | Casa |
|---|---:|---:|---:|
| Gato | 1 | 0 | 0 |
| Perro | 0 | 1 | 0 |
| Casa | 0 | 0 | 1 |

### Interpretación matemática

Los vectores correspondientes a palabras distintas son ortogonales:

$$
e_i^T e_j=0,\qquad i\neq j.
$$

Por lo tanto, esta representación permite distinguir palabras, pero no identificar relaciones semánticas entre ellas.

### Ventajas y limitaciones

- Representación sencilla y fácil de interpretar.
- Identificación única de cada palabra.
- Dimensionalidad elevada cuando el vocabulario es grande.
- Ausencia de información semántica.

## 2. Bag-of-Words (BoW)

Bag-of-Words representa un documento mediante un vector cuyas componentes indican la presencia o frecuencia de las palabras del vocabulario.

En su versión binaria:

$$
x_j(d)=
\begin{cases}
1 & \text{si } w_j \text{ aparece en } d,\\
0 & \text{en otro caso}.
\end{cases}
$$

Para dos documentos representados por los vectores $x$ y $y$, el producto punto está dado por:

$$
\langle x,y\rangle=\sum_{j=1}^{n}x_jy_j.
$$

En el caso binario, este producto indica cuántas palabras distintas tienen en común ambos documentos.

La principal limitación del método es que no conserva el orden de las palabras.

## 3. Frecuencia de términos (TF)

La frecuencia de términos permite incorporar información sobre la cantidad de veces que aparece una palabra dentro de un documento.

Una normalización habitual se define mediante:

$$
TF(t,d)=\frac{f(t,d)}{\sum_{w\in V}f(w,d)}
$$

donde $f(t,d)$ representa el número de apariciones del término $t$ en el documento $d$.

En el cuaderno de clase se exploran distintas normalizaciones, utilizando tanto la longitud del documento como el tamaño del vocabulario.

La elección del denominador modifica la escala y la interpretación de los vectores obtenidos.

## 4. Similitud del coseno

La similitud del coseno mide la relación angular entre dos vectores no nulos:

$$
\operatorname{sim}(x,y)=
\frac{x^Ty}{\|x\|_2\|y\|_2}.
$$

A diferencia del producto punto, esta medida normaliza los vectores, reduciendo la influencia de sus magnitudes.

### Ejemplo adicional

Consideremos los vectores:

$$
x=(1,2,0),\qquad y=(2,4,0).
$$

Su producto punto es:

$$
x^Ty=10.
$$

Sin embargo, su similitud del coseno es:

$$
\operatorname{sim}(x,y)=
\frac{10}{\sqrt{5}\sqrt{20}}=1.
$$

Esto significa que ambos vectores tienen la misma dirección, aunque sus magnitudes sean diferentes.

## 5. Embeddings y GloVe

Los embeddings representan palabras mediante vectores densos de dimensión fija.

A diferencia de One-Hot Encoding, estas representaciones permiten incorporar relaciones semánticas aprendidas a partir de grandes corpus.

GloVe (Global Vectors for Word Representation) utiliza información estadística sobre la coocurrencia de palabras para construir representaciones vectoriales.

En el cuaderno de clase se utiliza el modelo preentrenado `glove-wiki-gigaword-100`, que representa cada palabra mediante un vector de 100 dimensiones.

Estas representaciones permiten calcular similitudes entre palabras y explorar analogías mediante operaciones vectoriales.

## Comparación de métodos

| Método | Representación | Información principal |
|---|---|---|
| One-Hot | Vector disperso | Identidad de una palabra |
| Bag-of-Words | Vector de documento | Presencia o frecuencia |
| TF | Vector normalizado | Frecuencia relativa |
| GloVe | Vector denso | Relaciones semánticas |

## Infografía

![Infografía de representación vectorial](./Plantilla_infografica_03.png)

## Requisitos de ejecución

Los cuadernos utilizan principalmente las siguientes bibliotecas:

- NumPy
- Pandas
- NLTK
- Gensim

El cuaderno de frecuencia de términos requiere el archivo `kite text.txt`.

El cuaderno de GloVe requiere conexión a internet para descargar el modelo preentrenado.

## Referencias y recursos complementarios

- [Documentación de NumPy](https://numpy.org/doc/)
- [Documentación de Pandas](https://pandas.pydata.org/docs/)
- [Documentación de NLTK](https://www.nltk.org/)
- [Documentación de Gensim](https://radimrehurek.com/gensim/)
- Pennington, J., Socher, R. y Manning, C. D. (2014). [GloVe: Global Vectors for Word Representation](https://nlp.stanford.edu/projects/glove/).

---

[Regresar al índice principal](../README.md)
