
# Agendaletric - Clasificador de averías mediante Machine Learning

## 1. Descripción del proyecto

Esta prueba de concepto utiliza Machine Learning para clasificar descripciones de averías automotrices en el proyecto Agendaletric, un software de agendamiento de citas para un taller eléctrico y electrónico automotriz.

## 2. Objetivo

Desarrollar un modelo básico que permita analizar una descripción de avería y sugerir una categoría para facilitar el registro y clasificación de los problemas reportados por los clientes.

## 3. Tecnologías utilizadas

- Google Colab.
- Python.
- Pandas.
- Scikit-learn.
- Archivo CSV para almacenar los ejemplos de entrenamiento.
- GitHub para almacenar el código y los archivos del proyecto.

## 4. Funcionamiento

El modelo utiliza ejemplos de descripciones de averías previamente clasificadas. Primero carga los datos, después los divide en datos de entrenamiento y prueba. Posteriormente utiliza TF-IDF para transformar los textos y el algoritmo Naive Bayes para aprender a clasificarlos.

Finalmente, recibe una descripción nueva y sugiere una categoría de avería.

## 5. Categorías utilizadas

- Batería.
- Sistema de arranque.
- Iluminación.
- Sistema eléctrico.

## 6. Resultados de la prueba

- Registros utilizados: 80.
- Datos de entrenamiento: 64.
- Datos de prueba: 16.
- Resultado obtenido: 87,5 % de aciertos.

## 7. Archivos del repositorio

- `Agendaletric_Machine_Learning.ipynb`: cuaderno con el desarrollo y las pruebas.
- `averias_agendaletric.csv`: datos ficticios utilizados para entrenar y evaluar el modelo.

## 8. Limitaciones

Esta prueba de concepto utiliza un conjunto pequeño de datos ficticios. Sus resultados son educativos y no garantizan una clasificación correcta de todas las averías. El modelo no realiza diagnósticos mecánicos ni reemplaza la revisión de un técnico.

## 9. Posible integración

En una versión futura, el modelo podría conectarse con el formulario de registro de citas de Agendaletric para sugerir una categoría a partir de la descripción ingresada por el cliente. La clasificación deberá ser revisada por el personal técnico.

## 10. Autor y propósito

Desarrollo realizado como prueba de concepto para la evidencia GA8_220501096_AA2_EV04_ITC del SENA.
