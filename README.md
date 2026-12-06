# Portafolio de Procesamiento de Lenguaje Natural

**Autor:** Santiago Arenas Olivares  
**Carrera:** Licenciatura en Matemáticas Aplicadas  
**Materia:** Procesamiento de Lenguaje Natural  
**Semestre:** 5

## 1. Descripción del proyecto

En este repositorio se reúnen los temas que vimos durante el curso de Procesamiento de Lenguaje Natural (PLN), tanto la parte matemática y teórica como las prácticas que realizamos en Python.

A lo largo del semestre vimos diferentes maneras de representar el lenguaje mediante estructuras matemáticas que nos permiten analizar, comparar, clasificar y generar textos.

El repositorio está dividido en seis módulos, cada uno con sus explicaciones teóricas, ejemplos matemáticos, prácticas e infografías. También se incluye una carpeta con los recursos utilizados durante el curso.

## 2. Objetivos

- Comprender las matemáticas detrás de los métodos de procesamiento de lenguaje natural.
- Aplicar los conocimientos de álgebra lineal, probabilidad, estadística y optimización al análisis de textos.
- Implementar en Python los métodos que vimos durante el semestre.
- Entender cómo funcionan los distintos modelos, así como sus ventajas y limitaciones.
- Organizar los temas del curso para poder consultarlos y utilizarlos en un futuro.

## 3. Contenido del repositorio

### 01. Fundamentos de IA y PLN

Introducción al procesamiento de lenguaje natural, diferencias entre lenguajes formales y naturales, máquinas de estados finitos, Test de Turing y Habitación China.

- [Desarrollo teórico](./01_Fundamentos_IA_y_PLN/)
- [Infografía](./01_Fundamentos_IA_y_PLN/Infografia_01.png)

### 02. Preprocesamiento y morfología

Métodos que nos permiten preparar un texto antes de analizarlo, como la tokenización, normalización, expresiones regulares, eliminación de stopwords y análisis morfológico.

- [Desarrollo teórico](./02_Preprocesamiento_y_Morfologia/)
- [Tokenización y stopwords](./02_Preprocesamiento_y_Morfologia/01_Tokenizacion_y_Stopwords.ipynb)
- [Preprocesamiento en español](./02_Preprocesamiento_y_Morfologia/02_Preprocesamiento_en_Espanol.ipynb)
- [Stopwords, spaCy y LSA](./02_Preprocesamiento_y_Morfologia/03_Stopwords_spaCy_y_LSA.ipynb)
- [Infografía](./02_Preprocesamiento_y_Morfologia/Infografia_02.png)

### 03. Representación vectorial y similitud

Representación de palabras y documentos mediante vectores. Vemos cómo podemos utilizar la frecuencia de términos, el producto punto, la similitud del coseno y los embeddings para comparar textos.

- [Desarrollo teórico](./03_Representacion_Vectorial_y_Similitud/)
- [One-Hot Encoding](./03_Representacion_Vectorial_y_Similitud/01_One_Hot_Encoding.ipynb)
- [Bag of Words](./03_Representacion_Vectorial_y_Similitud/02_Bag_of_Words.ipynb)
- [Frecuencia de términos](./03_Representacion_Vectorial_y_Similitud/03_Frecuencia_de_Terminos.ipynb)
- [Embeddings GloVe](./03_Representacion_Vectorial_y_Similitud/04_Embeddings_GloVe.ipynb)
- [Infografía](./03_Representacion_Vectorial_y_Similitud/Plantilla_infografia_03.png)

### 04. Modelos probabilísticos y sentimiento

Aplicación de la probabilidad al análisis y clasificación de textos mediante el teorema de Bayes, la independencia condicional, el clasificador Naive Bayes y el suavizado de Laplace. También se estudia el análisis de sentimientos mediante VADER.

- [Desarrollo teórico](./04_Modelos_Probabilisticos_y_Sentimiento/)
- [Análisis de sentimientos con VADER](./04_Modelos_Probabilisticos_y_Sentimiento/01_Sentimiento_VADER.ipynb)
- [Naive Bayes: películas](./04_Modelos_Probabilisticos_y_Sentimiento/02_Naive_Bayes_Peliculas.ipynb)
- [Naive Bayes: recetas](./04_Modelos_Probabilisticos_y_Sentimiento/03_Naive_Bayes_Recetas.ipynb)
- [Infografía](./04_Modelos_Probabilisticos_y_Sentimiento/Infografia_04.png)

### 05. Reducción dimensional, SVD y LSA

Métodos que nos permiten reducir la dimensión de los datos intentando conservar la mayor cantidad de información posible. Estudiamos SVD, LSA, PCA, la aproximación de matrices y el error de reconstrucción.

- [Desarrollo teórico](./05_Reduccion_Dimensionalidad_SVD_y_LSA/)
- [PCA: conjunto de datos Iris](./05_Reduccion_Dimensionalidad_SVD_y_LSA/01_PCA_Iris.ipynb)
- [TF-IDF, LSA y similitud](./05_Reduccion_Dimensionalidad_SVD_y_LSA/02_TFIDF_LSA_y_Similitud.ipynb)
- [Análisis discriminante lineal](./05_Reduccion_Dimensionalidad_SVD_y_LSA/03_Analisis_Discriminante_Lineal.ipynb)
- [SVD y LSA](./05_Reduccion_Dimensionalidad_SVD_y_LSA/04_SVD_y_LSA.ipynb)
- [Visualización tridimensional de LSA](./05_Reduccion_Dimensionalidad_SVD_y_LSA/05_LSA_3D.ipynb)
- [Error de reconstrucción](./05_Reduccion_Dimensionalidad_SVD_y_LSA/06_Error_de_Reconstruccion.ipynb)
- [PCA: mensajes SMS](./05_Reduccion_Dimensionalidad_SVD_y_LSA/07_PCA_Mensajes_SMS.ipynb)
- [Infografía](./05_Reduccion_Dimensionalidad_SVD_y_LSA/Infografia_05.png)

### 06. Redes neuronales para PLN

Introducción al funcionamiento de las redes neuronales, empezando por el perceptrón y estudiando las funciones de activación, el descenso de gradiente y su aplicación al procesamiento y generación de textos.

- [Desarrollo teórico](./06_Redes_Neuronales_para_PLN/)
- [Perceptrón](./06_Redes_Neuronales_para_PLN/01_Perceptron.ipynb)
- [Keras y descenso de gradiente](./06_Redes_Neuronales_para_PLN/02_Keras_y_Descenso_de_Gradiente.ipynb)
- [Generación de texto con Qwen](./06_Redes_Neuronales_para_PLN/03_Generacion_de_Texto_Qwen.ipynb)
- [Práctica del 11 de noviembre](./06_Redes_Neuronales_para_PLN/11_11_2026.ipynb)
- [Infografía](./06_Redes_Neuronales_para_PLN/Infografia_06.png)

## 4. Recursos complementarios

En esta carpeta se encuentran los archivos de texto que utilizamos en algunas prácticas, así como referencias y documentación que nos pueden servir para profundizar en los temas del curso.

- [Recursos y referencias](./recursos/)
- [Corpus de frecuencia de términos](./recursos/datos/kite%20text.txt)
- [Corpus para análisis de textos](./recursos/datos/texto_2.txt)

## 5. Instalación y ejecución

### Requisitos técnicos

- Python 3.
- Google Colab o un entorno compatible con Jupyter Notebook.
- Conexión a internet para descargar algunos modelos y conjuntos de datos.

Las librerías utilizadas durante las prácticas se encuentran en el archivo [requirements.txt](./requirements.txt).

### Clonar el repositorio

Para descargar el repositorio de manera local:

```bash
git clone https://github.com/Iagoar06/Projecto-PLN.git
cd Projecto-PLN
```

### Instalar las dependencias

```bash
pip install -r requirements.txt
```

### Ejecución en Google Colab

La mayoría de las prácticas se realizaron utilizando Google Colab. Para ejecutarlas:

1. Abrir Google Colab.
2. Seleccionar la opción de abrir un notebook desde GitHub.
3. Introducir el enlace de este repositorio.
4. Seleccionar el notebook que se quiere ejecutar.
5. Instalar las librerías y cargar los archivos necesarios.
6. Ejecutar las celdas en orden.

Algunas prácticas necesitan descargar modelos o conjuntos de datos adicionales. Para ejecutar los modelos de mayor tamaño se recomienda utilizar una GPU.

Los archivos de texto utilizados en las prácticas se encuentran en `recursos/datos/`. En algunos casos será necesario cargarlos manualmente o modificar la ruta del archivo dependiendo del entorno en el que se esté trabajando.

## 6. Referencias bibliográficas

- Turing, A. M. (1950). Computing Machinery and Intelligence.
- Searle, J. R. (1980). Minds, Brains, and Programs.
- Jurafsky, D. y Martin, J. H. [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/).
- [Documentación de NLTK](https://www.nltk.org/)
- [Documentación de spaCy](https://spacy.io/)
- [Documentación de NumPy](https://numpy.org/doc/)
- [Documentación de Scikit-learn](https://scikit-learn.org/)
- [Documentación de TensorFlow](https://www.tensorflow.org/)
- [Documentación de Keras](https://keras.io/)
- [GloVe - Stanford University](https://nlp.stanford.edu/projects/glove/)
- [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct)

El resto de las referencias se encuentran organizadas por tema en la [carpeta de recursos](./recursos/README.md).

## 7. Créditos

Los notebooks están basados en las prácticas que realizamos en clase durante el semestre. El desarrollo teórico de cada módulo complementa estas prácticas con definiciones, explicaciones matemáticas, ejemplos e infografías.

## 8. Reflexión final

Desde las matemáticas aplicadas, me parece interesante cómo podemos utilizar conocimientos de distintas materias para resolver problemas relacionados con el lenguaje humano.

Durante el semestre vimos cómo herramientas del álgebra lineal, la probabilidad, la estadística y la optimización nos permiten representar palabras, comparar documentos, clasificar textos y entrenar redes neuronales.

Sin embargo, cada uno de estos métodos tiene sus limitaciones. El hecho de que una computadora pueda analizar un texto o generar una respuesta coherente no significa necesariamente que comprenda su significado.

Considero que este curso me permitió entender mejor las matemáticas detrás de la inteligencia artificial y conocer algunas de las aplicaciones que tienen los temas que estudiamos durante la carrera.
