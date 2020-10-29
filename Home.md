# PRÁCTICA 1. Web Scraping
## Euromillones dataset
### Javier Plo Moreno	
### Elena Segundo Martín

### 1. Contexto. Explicar en qué contexto se ha recolectado la información. Explique  porqué el sitio web elegido proporciona dicha información.

El contexto corresponde a los resultados de sorteos de Euromillones desde 2004.
La web de la cual obtendremos la información es https://www.euromillones.com.es. En concreto, dicha información es accesible desde la página https://www.euromillones.com.es/historico/euromillones-anos-anteriores.html.



Los resultados se encuentran agrupados por años. En la página inicial de resultados encontramos un enlace para cada año que nos lleva a la página HTML que contiene los resultados. 



Para cada año, los resultados se muestran en una tabla ordenados por fecha. Cada combinación ganadora consta de 5 números y otros dos números denominados estrellas.

Podemos escoger entre dos estrategias para acceder a los datos de los resultados. Realizar el proceso de Scraping indicando directamente los enlaces de las páginas que contienen los resultados (una por año) o indicar la página de inicio y hacer clic sobre los enlaces necesarios hasta llegar a cada una de las páginas de resultados.

Para la segunda estrategia utilizaremos Qt,  un framework compuesto de librerías en C++ https://www.qt.io/product/framework.

Hay dos enlaces de Python disponibles para el framework de Qt, uno que requiere licencia comercial PyQt y otro PySide liberado con una licencia LGPL más permisiva

Las instrucciones para descargar e instalar Qt y PySide están disponibles en http://qt-project.org/wiki/Setting_up_PySide (https://wiki.qt.io/Setting_up_PySide)

Desde dicha página descargaremos e instalaremos:
Qt (4.8)
PySide (documentation http://pyside.github.io/docs/pyside/)

Installing prerequisites
Install latest pip distribution: download get-pip.py and run it using the python interpreter.
Installing PySide on a Windows System
To install PySide on Windows you can choose from the following options:
Use pip to install the wheel binary packages by issuing the command:
pip install -U PySide


Desde Python podemos manejar dichas interacciones con la extensión Python-WebKit.
El proyecto DOM de Python Webkit hace que Python tenga una visión completa de javascript cuando se trata de acceder y manipular todas las funciones disponibles para Webkit, como HTML5. Todo lo que se puede hacer con javascript, como getElementsbyTagName y appendChild, devoluciones de llamada de eventos a través de onclick, devoluciones de llamada de tiempo de espera a través de window.setTimeout, e incluso AJAX usando XMLHttpRequest, también se puede hacer desde python.


https://www.gnu.org/software/pythonwebkit/
https://wiki.python.org/moin/PythonWebKit


### 2. Definir un título para el dataset. Elegir un título que sea descriptivo.

Euromillones_resultados

### 3. Descripción del dataset. Desarrollar una descripción breve del conjunto de datos que se ha extraído (es necesario que esta descripción tenga sentido con el título elegido).
### 4. Representación gráfica. Presentar una imagen o esquema que identifique el   dataset visualmente
### 5. Contenido. Explicar los campos que incluye el dataset, el periodo de tiempo de los datos y como se ha recogido.
### 6. Agradecimientos. Presentar al propietario del conjunto de datos. Es necesario incluir citas de investigación o análisis anteriores (si los hay).
### 7. Inspiración. Explique por qué es interesante este conjunto de datos y que preguntas se pretenden responder.
### 8. Licencia. Seleccione una de estas licencias para su dataset y explique el motivo de su selección:
Released Under CC0: Public Domain License
Released Under CC BY-NC-SA 4.0 License
Released Under CC BY-SA 4.0 License
Database released under Open Database License, individual contents
under Database Contents License
Other (specified above)
Unknown License

### 9. Código. Adjuntar el código con el que se ha generado el dataset, preferiblemente en Python o, alternativamente, en R.
### 10. Dataset. Publicación del dataset en formato CSV en Zenodo (obtención del DOI) con una breve descripción.

Contribuciones
Firma
Investigación previa
Integrante 1, Integrante 2, ...
Redacción de las respuestas
Integrante 1, Integrante 2, ...
Desarrollo código
Integrante 1, Integrante 2, ...


