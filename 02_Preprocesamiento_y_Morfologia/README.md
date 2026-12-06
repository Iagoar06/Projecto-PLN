# 02. Preprocesamiento y Morfología

## Introducción

El preprocesamiento consiste en transformar un texto para facilitar su análisis computacional. Su objetivo es reducir la variabilidad del lenguaje y obtener una representación que nos permita aplicar herramientas matemáticas.

## 1. Tokenización

La tokenización consiste en dividir un texto en unidades más pequeñas llamadas tokens, que pueden ser palabras, caracteres u oraciones.

Podemos representar este proceso mediante una función:

$$
T:\Sigma^{\ast}\to(\Sigma^{\ast})^{\ast}
$$

Donde, para un documento $d$:

$$
T(d)=(t_1,t_2,\ldots,t_n)
$$

### Ejemplo

Texto original:

`El perro juega en el parque.`

Después de tokenizar:

`["El", "perro", "juega", "en", "el", "parque", "."]`

A diferencia de un conjunto, una secuencia de tokens conserva el orden y las repeticiones de las palabras.

## 2. Expresiones regulares

Las expresiones regulares permiten identificar patrones dentro de un texto. En Python podemos utilizarlas mediante la biblioteca `re`.

| Expresión | Significado |
|---|---|
| `\d` | Dígito |
| `\w` | Carácter alfanumérico o guion bajo |
| `\s` | Espacio en blanco |
| `+` | Una o más repeticiones |
| `*` | Cero o más repeticiones |
| `[a-z]` | Letras minúsculas de a a z |

Por ejemplo, podemos utilizar `re.split()` para separar palabras de acuerdo con un patrón.

Aunque las expresiones regulares son útiles para reconocer patrones específicos, tienen limitaciones frente a errores ortográficos y distintas formas de expresar una misma idea.

## 3. Normalización

La normalización busca representar distintas variantes de una palabra de una misma manera, por ejemplo, convirtiendo todas las letras a minúsculas.

`PERRO`, `Perro` y `perro` → `perro`

### Relaciones de equivalencia

Sea $V$ un vocabulario y $N$ una función de normalización. Definimos la relación:

$$
x\sim y\iff N(x)=N(y)
$$

Veamos que es una relación de equivalencia.

**Reflexividad:**

$$
N(x)=N(x)\implies x\sim x
$$

**Simetría:**

$$
x\sim y\implies N(x)=N(y)
$$

$$
\implies N(y)=N(x)\implies y\sim x
$$

**Transitividad:**

$$
x\sim y,\quad y\sim z
$$

$$
\implies N(x)=N(y)=N(z)
$$

$$
\implies x\sim z
$$

Por lo tanto, podemos definir las clases de equivalencia:

$$
[x]=\{y\in V:N(y)=N(x)\}
$$

Por ejemplo, si consideramos el vocabulario formado por las tres variantes anteriores:

$$
[\mathrm{perro}]=\{\mathrm{PERRO},\mathrm{Perro},\mathrm{perro}\}
$$

De esta manera, podemos representar distintas palabras mediante un mismo elemento y reducir el tamaño del vocabulario.

## 4. Eliminación de stopwords

Las stopwords son palabras que aparecen frecuentemente en un idioma y que, dependiendo del problema, pueden aportar poca información al análisis.

Algunos ejemplos son `el`, `la`, `de` y `en`.

Sea $V$ el vocabulario de un documento y $S$ el conjunto de stopwords. El vocabulario resultante está dado por:

$$
V'=V\setminus S
$$

Por lo tanto:

$$
|V'|=|V|-|V\cap S|
$$

Al reducir el tamaño del vocabulario, también podemos reducir la dimensión de su representación vectorial.

### Ejemplo

Texto original:

`El perro juega en el parque.`

Después de normalizar, eliminar la puntuación y filtrar las stopwords:

`["perro", "juega", "parque"]`

Durante el curso utilizamos NLTK y spaCy para obtener conjuntos de stopwords en distintos idiomas.

## 5. Stemming y lematización

Ambos métodos buscan reducir las distintas formas gramaticales de una palabra a una representación común.

- **Stemming:** elimina determinadas terminaciones para obtener una raíz aproximada, que no necesariamente es una palabra válida.
- **Lematización:** obtiene la forma base de una palabra considerando, cuando es necesario, su información gramatical.

| Palabra | Lema |
|---|---|
| Corriendo | Correr |
| Corrieron | Correr |
| Caminamos | Caminar |
| Gatos | Gato |

Estos métodos también permiten agrupar palabras y reducir la cantidad de elementos distintos del vocabulario.

## 6. Etiquetado gramatical (POS Tagging)

Consiste en asignar una categoría gramatical a cada token de un texto.

| Token | Categoría |
|---|---|
| El | Determinante |
| perro | Sustantivo |
| juega | Verbo |
| en | Preposición |
| el | Determinante |
| parque | Sustantivo |

Esto nos permite incorporar información sobre la estructura de una oración, ya que una misma palabra puede tener distintas funciones dependiendo del contexto.

## 7. Flujo de preprocesamiento

Texto original → Tokenización → Normalización → Eliminación de stopwords → Lematización → Representación vectorial.

No siempre es necesario aplicar todos estos procedimientos, ya que depende del problema que queremos resolver.

## 8. Prácticas computacionales

En este módulo se trabajan los siguientes conceptos:

- Tokenización mediante expresiones regulares.
- Eliminación de stopwords con NLTK y spaCy.
- Preprocesamiento de textos en español.
- Comparación de documentos después del preprocesamiento.

## 9. Ventajas y limitaciones

| Ventajas | Limitaciones |
|---|---|
| Reduce el tamaño del vocabulario. | Puede eliminar información relevante. |
| Reduce la dimensionalidad. | Depende del idioma y del contexto. |
| Facilita la comparación de documentos. | Puede perder diferencias de significado. |

Por ejemplo, si eliminamos la palabra `no` de la oración `No me gusta esta película`, podemos cambiar completamente su significado.

## 10. Reflexión personal

Desde las matemáticas aplicadas, me parece interesante cómo procesos tan sencillos como convertir palabras a minúsculas o eliminar ciertas palabras se pueden explicar mediante relaciones de equivalencia y operaciones entre conjuntos.

El preprocesamiento nos permite reducir la complejidad del lenguaje antes de aplicar otras herramientas matemáticas. Sin embargo, al simplificar un texto también podemos perder información importante.

Por eso, considero que no siempre es mejor reducir el vocabulario lo máximo posible, sino encontrar un equilibrio entre simplificar el texto y conservar la información necesaria para resolver el problema.

## Infografía

![Infografía de preprocesamiento y morfología](./Infografia_02.png)

## Referencias

- Material de clase: *Expresiones regulares*.
- Material de clase: *Tarea 2: Preprocesamiento de Texto en Inglés*.
- [Documentación de NLTK](https://www.nltk.org/)
- [Documentación de spaCy](https://spacy.io/)
- [Expresiones regulares en Python](https://docs.python.org/3/library/re.html)

## Módulo siguiente

[03. Representación Vectorial y Similitud](../03_Representacion_Vectorial_y_Similitud/)
