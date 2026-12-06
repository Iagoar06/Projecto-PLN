# 01. Fundamentos de Inteligencia Artificial y Procesamiento del Lenguaje Natural

## Introducción

El procesamiento del lenguaje natural (PLN) es una rama de la inteligencia artificial que busca desarrollar métodos computacionales capaces de procesar, interpretar y generar lenguaje humano.

Desde una perspectiva matemática, uno de los principales problemas del PLN consiste en transformar información lingüística en representaciones numéricas sobre las cuales podamos realizar operaciones algebraicas, estadísticas y probabilísticas.

## 1. Lenguaje natural y lenguaje formal

El lenguaje natural es aquel que utilizamos los seres humanos para comunicarnos. Se caracteriza por depender del contexto y por permitir distintas interpretaciones de una misma expresión.

Por otro lado, los lenguajes formales se construyen mediante conjuntos de símbolos y reglas específicas.

Sea $\Sigma$ un alfabeto finito. Denotamos por $\Sigma^*$ al conjunto de todas las cadenas finitas que pueden construirse utilizando los símbolos de $\Sigma$.

Un lenguaje formal es un subconjunto:

$$
L\subseteq\Sigma^*
$$

Por ejemplo, si $\Sigma=\{0,1\}$, podemos definir un lenguaje formado por todas las cadenas binarias que terminan en 1.

La dificultad del lenguaje natural es que conocer sus reglas sintácticas no siempre es suficiente para determinar el significado de una oración.

## 2. Representación binaria de la información

Toda información procesada por una computadora puede codificarse mediante secuencias de bits.

Desde el punto de vista algebraico, un bit es un elemento del cuerpo finito:

$$
\mathbb{F}_2=\{0,1\}
$$

Un byte puede representarse como un vector de ocho dimensiones:

$$
v=(b_7,b_6,\ldots,b_0)\in\mathbb{F}_2^8
$$

Como cada componente tiene dos posibles valores, la cardinalidad de este espacio es:

$$
|\mathbb{F}_2^8|=2^8=256
$$

En general:

$$
|\mathbb{F}_2^n|=2^n
$$

### Ejemplo

El número binario 1011 puede interpretarse como:

$$
1(2^3)+0(2^2)+1(2^1)+1(2^0)=11
$$

Esta representación permite almacenar información mediante estructuras discretas y constituye una base para comprender cómo las computadoras procesan datos.

## 3. Máquinas de estados finitos

Una máquina de estados finitos es un modelo matemático que procesa una secuencia de símbolos mediante transiciones entre un conjunto finito de estados.

Un autómata finito determinista puede definirse mediante:

$$
M=(Q,\Sigma,\delta,q_0,F)
$$

Donde:

- $Q$: conjunto finito de estados.
- $\Sigma$: alfabeto de entrada.
- $\delta$: función de transición.
- $q_0$: estado inicial.
- $F$: conjunto de estados de aceptación.

La función de transición está dada por:

$$
\delta:Q\times\Sigma\to Q
$$

### Ejemplo: reconocimiento de cadenas binarias

Consideremos una máquina que acepta todas las cadenas binarias que terminan en 1.

Definimos dos estados:

- $q_0$: estado inicial y de rechazo.
- $q_1$: estado de aceptación.

| Estado | Entrada 0 | Entrada 1 |
|---|---|---|
| $q_0$ | $q_0$ | $q_1$ |
| $q_1$ | $q_0$ | $q_1$ |

La cadena 101 es aceptada, mientras que la cadena 110 es rechazada.

### Transductores de estados finitos

A diferencia de un autómata que reconoce cadenas, un transductor también produce símbolos de salida durante el procesamiento.

Una aplicación sencilla de esta idea es la función `str.translate()` de Python, que permite realizar sustituciones de caracteres.

## 4. Evolución de la inteligencia artificial

El desarrollo de la inteligencia artificial ha pasado por diferentes enfoques:

- Autómatas y sistemas mecánicos.
- Sistemas basados en reglas y lógica.
- Redes neuronales artificiales.
- Modelos estadísticos de aprendizaje automático.
- Modelos de lenguaje de gran tamaño (LLM).

Esta evolución permite observar el paso de sistemas que siguen instrucciones explícitas hacia modelos capaces de aprender relaciones a partir de datos.

## 5. Inteligencia y comprensión del lenguaje

### Prueba de Turing

La prueba de Turing plantea evaluar el comportamiento inteligente de una máquina mediante su capacidad para mantener una conversación en la que un interlocutor humano no pueda distinguirla de otra persona.

### Habitación china

El experimento mental de John Searle cuestiona si manipular símbolos siguiendo reglas es suficiente para afirmar que una máquina comprende su significado.

Ambos planteamientos permiten distinguir entre producir respuestas lingüísticamente correctas y comprender realmente el lenguaje.

## 6. Modelos de lenguaje y teoría de la mente

La teoría de la mente se refiere a la capacidad de atribuir conocimientos, creencias, deseos e intenciones a otros individuos.

En 2024, Michal Kosinski publicó un estudio en el que evaluó once modelos de lenguaje mediante cuarenta tareas de falsas creencias.

Algunos de los resultados fueron:

| Modelo evaluado | Tareas resueltas |
|---|---:|
| Modelos antiguos | 0% |
| GPT-3-davinci-003 | 20% |
| ChatGPT-3.5-turbo | 20% |
| ChatGPT-4 (junio de 2023) | 75% |

Estos resultados muestran una mejora en la capacidad de los modelos para resolver problemas relacionados con las creencias de otras personas. Sin embargo, no demuestran necesariamente que posean una comprensión equivalente a la humana.

## 7. Aplicaciones y limitaciones

Entre las principales aplicaciones del PLN se encuentran:

- Traducción automática.
- Clasificación de documentos.
- Análisis de sentimientos.
- Generación automática de texto.
- Asistentes conversacionales.

Algunas de sus principales limitaciones son la ambigüedad del lenguaje, la dependencia del contexto y la dificultad para distinguir entre generar una respuesta correcta y comprender su significado.

## 8. Reflexión personal

Desde las matemáticas aplicadas, me parece interesante cómo podemos transformar algo tan complejo como el lenguaje humano en estructuras matemáticas que una computadora pueda procesar, utilizando herramientas del álgebra lineal, la probabilidad y la estadística.

Sin embargo, el lenguaje no solo depende de reglas, sino también del contexto, las experiencias y las intenciones de las personas. Por eso, las máquinas de estados finitos son útiles para reconocer patrones, pero tienen limitaciones al interpretar conversaciones complejas.

Los resultados del estudio de Kosinski muestran el avance de los modelos de lenguaje, aunque considero que responder correctamente no significa necesariamente comprender. Una máquina puede generar respuestas coherentes sin entender realmente su significado.

Esto me lleva a preguntarme: ¿hasta qué punto podemos considerar inteligente a una máquina que imita el comportamiento humano sin saber si realmente lo comprende?

## Infografía

![Infografía de fundamentos de IA y PLN](./Infografia_01.png)

## Referencias

- Material de clase: *Introducción al Procesamiento del Lenguaje Natural*.
- Stella, M. *Historia del procesamiento de lenguaje natural*. Material de clase.
- Kosinski, M. (2024). *Evaluating large language models in theory of mind tasks*. Proceedings of the National Academy of Sciences. https://doi.org/10.1073/pnas.2405460121
- Turing, A. M. (1950). *Computing Machinery and Intelligence*.
- Searle, J. R. (1980). *Minds, Brains, and Programs*.
