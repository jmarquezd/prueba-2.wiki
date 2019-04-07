# Descripción del proyecto

El presente web scraper recoge la composición nutricional de un conjunto de alimentos en base a la información recopilada de la web de la red BEDCA (Base de Datos Española de Composición de Alimentos).
El dataset generado, en formato csv, contiene un conjunto de alimentos en los que se indica su nombre común y científico, y el contenido detallado en grasas, hidratos de carbono, vitaminas minerales y proximales.

# Componentes del grupo

* **Azucena González** - *azucenagm* 
* **Jesús Márquez** - *jmarquez01*

# Descripción de los ficheros

## Documento PDF
Contiene las respuestas a las preguntas presentadas en la práctica.

## Carpeta src con el código Python
Contiene el código fuente del NutriScraper con el que se han obtenidos los datos para construir el dataset:

* main.py -> Programa principal desde el que se lanza la ejecución.
* constants.py -> Fichero que almacena las constantes que son utilizadas en el scraper.
* nutriscraper.py -> Clase que contiene toda la funcionalidad asociada al proceso de scraping.

## Otros ficheros
* nutricional-info.csv -> Fichero separado por comas que contiene el dataset generado por el código Python.
* nutrition-facts.png -> Imagen descriptiva del dataset generado.


