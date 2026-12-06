# 04. Modelos Probabilísticos y Sentimiento

## Introducción

El análisis de sentimientos busca identificar la opinión o actitud expresada en un texto. Podemos utilizar herramientas de probabilidad para clasificar documentos a partir de las palabras que contienen.

## 1. Análisis de sentimientos

Generalmente, podemos clasificar el sentimiento de un texto en tres categorías:

| Texto | Sentimiento |
|---|---|
| Me encantó la película. | Positivo |
| La película fue terrible. | Negativo |
| La película dura dos horas. | Neutral |

Algunas aplicaciones son el análisis de reseñas, opiniones de consumidores y comentarios en redes sociales.

## 2. VADER

VADER (Valence Aware Dictionary and sEntiment Reasoner) utiliza un diccionario de palabras con valores asociados a su sentimiento, además de reglas que consideran elementos como la puntuación, las mayúsculas y las negaciones.

Devuelve cuatro valores:

- `pos`: proporción de sentimiento positivo.
- `neg`: proporción de sentimiento negativo.
- `neu`: proporción de sentimiento neutral.
- `compound`: puntuación general normalizada.

El valor de `compound` se encuentra en el intervalo:

$$
-1\leq c\leq 1
$$

Cuanto más cercano sea a 1, más positivo será el sentimiento, y cuanto más cercano sea a -1, más negativo.

Una ventaja de VADER es que no necesita ser entrenado previamente con nuestro conjunto de datos. Sin embargo, tiene limitaciones para interpretar el sarcasmo y determinadas expresiones que dependen del contexto.

## 3. Teorema de Bayes

Sean $A$ y $B$ dos eventos tales que $P(B)>0$. Por definición de probabilidad condicional:

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
$$

Si además $P(A)>0$, tenemos:

$$
P(B\mid A)=\frac{P(A\cap B)}{P(A)}
$$

Despejando y sustituyendo obtenemos el teorema de Bayes:

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

En el análisis de sentimientos, podemos utilizar este teorema para calcular la probabilidad de que un documento $d$ pertenezca a una clase $C$:

$$
P(C\mid d)=\frac{P(d\mid C)P(C)}{P(d)}
$$

Donde:

- $P(C)$: probabilidad a priori de la clase.
- $P(d\mid C)$: verosimilitud del documento dada la clase.
- $P(d)$: probabilidad del documento.
- $P(C\mid d)$: probabilidad a posteriori de la clase.

## 4. Naive Bayes

Naive Bayes es un clasificador probabilístico basado en el teorema de Bayes. Su principal supuesto es que las características son independientes entre sí dada la clase.

Si representamos un documento como una secuencia de palabras:

$$
d=(w_1,w_2,\ldots,w_n)
$$

Bajo el supuesto de independencia condicional:

$$
P(d\mid C)=\prod_{i=1}^{n}P(w_i\mid C)
$$

Sustituyendo en el teorema de Bayes:

$$
P(C\mid d)=\frac{P(C)\prod_{i=1}^{n}P(w_i\mid C)}{P(d)}
$$

Como el denominador es el mismo para todas las clases, podemos clasificar el documento eligiendo la clase que maximice:

$$
\widehat{C}=\arg\max_{C}\left[P(C)\prod_{i=1}^{n}P(w_i\mid C)\right]
$$

### Multinomial Naive Bayes

Este modelo utiliza la frecuencia de las palabras dentro de un documento. Si $f(w,d)$ representa el número de veces que aparece la palabra $w$ en el documento $d$, podemos escribir:

$$
\widehat{C}=\arg\max_{C}\left[P(C)\prod_{w\in V}P(w\mid C)^{f(w,d)}\right]
$$

Donde $V$ es el vocabulario y el producto puede restringirse a las palabras presentes en el documento.

## 5. Suavizado de Laplace

Uno de los problemas de Naive Bayes ocurre cuando una palabra del vocabulario nunca ha aparecido en una determinada clase.

Si su probabilidad estimada es cero, todo el producto de probabilidades será cero.

Para evitar esto, utilizamos el suavizado de Laplace:

$$
P(w\mid C)=\frac{N_{w,C}+1}{N_C+|V|}
$$

Donde:

- $N_{w,C}$: número de apariciones de la palabra $w$ en la clase $C$.
- $N_C$: número total de palabras de la clase.
- $|V|$: tamaño del vocabulario.

Podemos comprobar que las probabilidades siguen sumando 1:

$$
\sum_{w\in V}P(w\mid C)
=\frac{\sum_{w\in V}N_{w,C}+|V|}{N_C+|V|}
$$

$$
=\frac{N_C+|V|}{N_C+|V|}=1
$$

De esta manera, evitamos probabilidades nulas sin perder las propiedades de una distribución de probabilidad.

## 6. Ejemplo de clasificación

Supongamos que tenemos dos clases, positiva y negativa, ambas con probabilidad inicial de 0.5.

Consideremos las siguientes probabilidades:

| Palabra | Positivo | Negativo |
|---|---:|---:|
| excelente | 0.30 | 0.05 |
| película | 0.20 | 0.20 |

Queremos clasificar el documento `excelente película`.

Para la clase positiva:

$$
0.5(0.30)(0.20)=0.03
$$

Para la clase negativa:

$$
0.5(0.05)(0.20)=0.005
$$

Normalizando ambos resultados:

$$
P(C_{pos}\mid d)=\frac{0.03}{0.03+0.005}
\approx 0.8571
$$

$$
P(C_{neg}\mid d)=\frac{0.005}{0.03+0.005}
\approx 0.1429
$$

Por lo tanto, el modelo clasificaría el documento como positivo.

## 7. Evaluación del modelo

Una manera de evaluar un clasificador es mediante la exactitud (accuracy), que representa la proporción de predicciones correctas:

$$
\mathrm{Accuracy}=\frac{\mathrm{Predicciones\ correctas}}{\mathrm{Total\ de\ predicciones}}
$$

Es importante distinguir entre evaluar un modelo con los datos utilizados para entrenarlo y evaluarlo con datos nuevos. Una exactitud alta durante el entrenamiento no garantiza que el modelo clasifique correctamente otros documentos.

## 8. Prácticas computacionales

En este módulo se trabajan los siguientes temas:

- Análisis de sentimientos mediante VADER.
- Clasificación de reseñas de películas mediante Naive Bayes.
- Clasificación de sentimientos en reseñas de recetas.
- Representación de documentos mediante Bag-of-Words.
- Cálculo de probabilidades y evaluación del clasificador.

## 9. Ventajas y limitaciones

| Ventajas | Limitaciones |
|---|---|
| Tiene un fundamento probabilístico. | Supone independencia condicional. |
| Es rápido de entrenar. | No considera directamente el orden de las palabras. |
| Permite estimar probabilidades de clasificación. | Tiene dificultades para interpretar el contexto. |
| Funciona con vocabularios grandes. | Depende de los datos de entrenamiento. |

## 10. Reflexión personal

Desde las matemáticas aplicadas, me parece interesante cómo podemos utilizar el teorema de Bayes para clasificar un texto a partir de las probabilidades asociadas a sus palabras.

Aunque sabemos que las palabras de una oración no son necesariamente independientes dada una clase, este supuesto nos permite simplificar el problema y obtener un modelo útil.

Esto muestra cómo, en las matemáticas aplicadas, podemos utilizar supuestos que no representan perfectamente la realidad, pero que nos permiten obtener buenas aproximaciones sin aumentar demasiado la complejidad del problema.

## Infografía

![Infografía de modelos probabilísticos y sentimiento](./Infografia_04.png)

## Referencias

- Notas y prácticas de clase.
- [Documentación de Naive Bayes en scikit-learn](https://scikit-learn.org/stable/modules/naive_bayes.html)
- [Documentación de VADER](https://github.com/cjhutto/vaderSentiment)
- [Documentación de NLTK](https://www.nltk.org/)

## Módulo siguiente

[05. Reducción Dimensional, SVD y LSA](../05_Reduccion_Dimensionalidad_SVD_y_LSA/)
