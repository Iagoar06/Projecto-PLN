# 06. Redes Neuronales para PLN

## Introducción

Las redes neuronales son modelos matemáticos que aprenden relaciones entre datos mediante el ajuste de sus parámetros. En el procesamiento del lenguaje natural podemos utilizarlas para clasificar documentos, analizar sentimientos y generar texto.

## 1. Perceptrón

El perceptrón es uno de los modelos más sencillos de una neurona artificial.

Sea un vector de entrada $x\in\mathbb{R}^n$, un vector de pesos $w\in\mathbb{R}^n$ y un sesgo $b\in\mathbb{R}$.

La salida del perceptrón está dada por:

$$
\widehat{y}=f(w^Tx+b)
$$

Donde $f$ es una función de activación.

Si utilizamos una función escalón:

$$
f(z)=\begin{cases}
1 & z\geq 0\\
0 & z<0
\end{cases}
$$

### Interpretación geométrica

La ecuación:

$$
w^Tx+b=0
$$

Define un hiperplano que divide el espacio en dos regiones, permitiendo clasificar los datos según el lado en el que se encuentren.

Una limitación del perceptrón es que únicamente puede resolver problemas linealmente separables.

### Ejemplo: operación OR

Consideremos:

$$
w=(1,1),\qquad b=-0.5
$$

| Entrada | $w^Tx+b$ | Salida |
|---|---:|---:|
| (0,0) | -0.5 | 0 |
| (0,1) | 0.5 | 1 |
| (1,0) | 0.5 | 1 |
| (1,1) | 1.5 | 1 |

De esta manera, podemos representar la operación lógica OR mediante un perceptrón.

## 2. Funciones de activación

Las funciones de activación permiten introducir relaciones no lineales en una red neuronal.

### Sigmoide

$$
\sigma(z)=\frac{1}{1+e^{-z}}
$$

Su imagen es el intervalo $(0,1)$, por lo que es útil en problemas de clasificación binaria.

Su derivada está dada por:

$$
\sigma'(z)=\sigma(z)(1-\sigma(z))
$$

### ReLU

$$
\mathrm{ReLU}(z)=\max(0,z)
$$

Se utiliza frecuentemente en las capas ocultas de las redes neuronales.

### Softmax

$$
p_i=\frac{e^{z_i}}{\sum_{j=1}^{n}e^{z_j}}
$$

Permite transformar un vector de valores reales en una distribución de probabilidad, ya que:

$$
p_i>0,\qquad\sum_{i=1}^{n}p_i=1
$$

Es útil para clasificar datos en distintas categorías y generar texto.

## 3. Función de pérdida y descenso de gradiente

El entrenamiento de una red neuronal consiste en ajustar sus parámetros para minimizar una función de pérdida.

Sea $\theta$ el conjunto de parámetros del modelo y $L(\theta)$ su función de pérdida. Buscamos resolver:

$$
\min_{\theta}L(\theta)
$$

Mediante el descenso de gradiente podemos actualizar los parámetros de la siguiente manera:

$$
\theta_{t+1}=\theta_t-\eta\nabla L(\theta_t)
$$

Donde $\eta>0$ es la tasa de aprendizaje.

El gradiente indica la dirección de mayor crecimiento de la función, por lo que nos desplazamos en la dirección contraria para intentar minimizarla.

Una tasa de aprendizaje demasiado grande puede provocar que el modelo no converja, mientras que una demasiado pequeña puede hacer que el entrenamiento sea lento.

### Ejemplo

Consideremos la función:

$$
L(w)=(w-3)^2
$$

Su derivada es:

$$
L'(w)=2(w-3)
$$

Si comenzamos con $w_0=0$ y $\eta=0.1$, obtenemos:

$$
w_1=0-0.1(2(0-3))=0.6
$$

$$
w_2=0.6-0.1(2(0.6-3))=1.08
$$

Al repetir este procedimiento, los valores de $w$ se aproximan al mínimo de la función, ubicado en $w=3$.

## 4. Perceptrón multicapa (MLP)

Una MLP está formada por varias capas de neuronas conectadas entre sí.

Podemos representar cada capa mediante:

$$
a^{(l)}=f^{(l)}(W^{(l)}a^{(l-1)}+b^{(l)})
$$

Donde $W^{(l)}$ es la matriz de pesos, $b^{(l)}$ el vector de sesgos y $a^{(l)}$ la salida de la capa.

La estructura general es:

Capa de entrada → Capas ocultas → Capa de salida.

Las funciones de activación no lineales permiten que una MLP aprenda relaciones que un perceptrón simple no puede representar.

## 5. Redes Neuronales Convolucionales (CNN)

Las CNN permiten identificar patrones locales dentro de los datos. En PLN podemos utilizarlas para reconocer relaciones entre palabras cercanas dentro de una oración.

Si tenemos una secuencia de valores $x$ y un filtro $w$ de tamaño $k$, una operación utilizada en las capas convolucionales es:

$$
z_i=\sum_{j=0}^{k-1}w_jx_{i+j}+b
$$

El filtro recorre la secuencia y detecta determinados patrones.

### Pooling

El pooling permite reducir la dimensión de la representación. Por ejemplo, el max pooling selecciona el mayor valor de una región:

$$
p=\max(z_1,z_2,\ldots,z_k)
$$

En el análisis de sentimientos, una CNN puede aprender a reconocer expresiones que aportan información sobre si una reseña es positiva o negativa.

## 6. Redes Neuronales Recurrentes (RNN)

Las RNN están diseñadas para trabajar con datos secuenciales.

A diferencia de una MLP, una RNN utiliza información de los elementos anteriores mediante un estado oculto:

$$
h_t=f(W_xx_t+W_hh_{t-1}+b)
$$

Donde:

- $x_t$: entrada actual.
- $h_{t-1}$: estado anterior.
- $h_t$: estado actual.
- $W_x$ y $W_h$: matrices de pesos.

Esto permite considerar el orden de las palabras y parte del contexto anterior.

Una de sus limitaciones es la dificultad para conservar información cuando las secuencias son demasiado largas.

## 7. Comparación de arquitecturas

| Modelo | Característica principal | Aplicación |
|---|---|---|
| Perceptrón | Separación lineal | Clasificación binaria |
| MLP | Relaciones no lineales | Clasificación de documentos |
| CNN | Patrones locales | Análisis de sentimientos |
| RNN | Relaciones secuenciales | Procesamiento de secuencias |
| Transformer | Mecanismos de atención | Generación de texto |

## 8. Generación de texto con Qwen

Durante el curso utilizamos el modelo `Qwen/Qwen2.5-3B-Instruct` para generar calaveritas literarias mediante instrucciones específicas.

Este tipo de modelo genera texto de manera autorregresiva, es decir, predice cada token considerando los anteriores.

La probabilidad de una secuencia puede expresarse como:

$$
P(t_1,\ldots,t_n)=\prod_{i=1}^{n}P(t_i\mid t_1,\ldots,t_{i-1})
$$

### Temperatura

La temperatura modifica la distribución de probabilidad utilizada para seleccionar el siguiente token:

$$
P(t_i)=\frac{e^{z_i/T}}{\sum_{j=1}^{n}e^{z_j/T}}
$$

Donde $T>0$ es la temperatura y $z_i$ representa la puntuación asignada a cada posible token.

Una temperatura baja favorece los tokens con mayor probabilidad, mientras que una temperatura alta permite una mayor variedad de respuestas.

### Parámetros de generación

| Parámetro | Función | Valor utilizado |
|---|---|---:|
| `temperature` | Modifica la distribución de probabilidad. | 0.4 |
| `top_p` | Limita el muestreo según la probabilidad acumulada. | 0.7 |
| `max_new_tokens` | Limita la cantidad de tokens generados. | 150 |
| `do_sample` | Activa el muestreo probabilístico. | True |

En esta práctica se buscó generar una calaverita de dos estrofas, con cuatro versos cada una, rima consonante y una métrica aproximada de ocho sílabas.

Sin embargo, establecer estas instrucciones no garantiza que el modelo las cumpla correctamente.

## 9. Prácticas computacionales

- Implementación y entrenamiento de un perceptrón.
- Construcción de redes neuronales mediante Keras.
- Descenso de gradiente y ajuste de parámetros.
- Análisis de sentimientos mediante CNN.
- Generación de calaveritas literarias con Qwen.

## 10. Ventajas y limitaciones

| Ventajas | Limitaciones |
|---|---|
| Aprenden relaciones no lineales. | Pueden requerir grandes cantidades de datos. |
| Identifican patrones complejos. | Su entrenamiento puede ser costoso. |
| Pueden considerar relaciones entre palabras. | Sus resultados pueden ser difíciles de interpretar. |
| Permiten clasificar y generar texto. | No garantizan respuestas correctas. |

## 11. Reflexión personal

Desde las matemáticas aplicadas, me parece interesante cómo podemos combinar herramientas del álgebra lineal, el cálculo y la probabilidad para construir modelos capaces de clasificar y generar texto.

Las redes neuronales muestran cómo, mediante la composición de funciones y la optimización de sus parámetros, podemos representar relaciones cada vez más complejas.

Sin embargo, como sucede con la generación de calaveritas, obtener una respuesta coherente no garantiza que el modelo cumpla todas las condiciones del problema. Por eso, considero importante entender tanto el funcionamiento matemático del modelo como sus limitaciones.

## Infografía

![Infografía de redes neuronales para PLN](./Infografia_06.png)

## Referencias

- Notas y prácticas de clase.
- Goodfellow, I., Bengio, Y. y Courville, A. (2016). *Deep Learning*.
- [Documentación de Keras](https://keras.io/)
- [Documentación de TensorFlow](https://www.tensorflow.org/)
- [Documentación de Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct)

## Regresar al índice

[README principal](../README.md)
