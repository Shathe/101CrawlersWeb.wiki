MÍNIMOS

1. Un DSL con su correspondiente librería (guía de uso y ejemplos) que permita especificar un trabajo de crawler que se transforma en una especificación de Docker (Dockerfile) que crea un Sistema de crawling a medida.

1. Una aplicación (Un shell propio) que puede gestionar desde línea de comandos dicho DSL creando, ejecutando y parando un contenedor. Esta aplicación debe ser capaz de:

* Crear el docker-crawler personalizado
* Poder ponerlo en marcha
* Poder extraer su contenido
* Poder pararlo cuando se desee
* Poder eliminarlo
* Otras operaciones que se vean útiles como monitorización

Esto es lo primero que se debe de tener y mínimo. Se quiere tener una base consistente y escalable antes de seguir con lo siguiente.

IMPORTANTE: PENSAR CUAL DE LOS DOS PUNTOS REALIZAR PRIMERO

1. Una aplicación Web que permita que múltiples usuarios puedan de forma concurrente utilizar la máquina local donde se encuentra la aplicación Web o varias máquinas remotas que pueden hospedar contenedores Docker para realizar tareas de crawler. La aplicación Web asegura que todas ellas utilizan el mismo sistema de almacenamiento de resultados y ofrece una API de extracción. Web API para el anterior

1. Según como se vaya con el tiempo se buscaría algún tema relacionado  con machine learning/aprendizaje automático/clustering/recuperación de información, es decir, realizar por ejemplo mejores algoritmos o técnicas para la recuperación de la información de la API antes nombrada. Por ejemplo, sistemas de recomendación de búsquedas, clustering de toda la info recogida, resumidores, etc… . Esto ya sería por el final, pensando alguna idea concreta. Algo más enfocado también a la computación.