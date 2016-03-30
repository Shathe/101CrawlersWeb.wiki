
### Comandos

Las imagenes y los contenedores que se crean, tendrán el nombre formado por:
idUsuario_idCrawler
Así serán únicos y fácilmente identificables.

CONFIG:
- El comando config, crea todos los ficheros the configuración necesarios si el fichero está correctamente formado. Si el fichero está mal formado se informará que tipo de error y qué valor es el erróneo
- Config command, the one which crates every configuration file as long as the configuration file is well formed. If there's any error, the system will infom about it, both the error name and the value
```sh
$> config --file conf.yml --idUser 1 --idCrawl 1
$> config --help
```

BUILD:
- El comando build, crea la imagen de docker siempre que existan los ficheros necesarios
- Build command, the one which creates the docker image as long as the files exist
```sh
$> build --idUser 1 --idCrawl 1
$> build --help
```

START:
- El comando start, crea el contenedor docker siempre que la imagen docker exista
- Start command, the one which create and start the docker container as long as the docker image exists
```sh
$> start --idUser 1 --idCrawl 1
$> start --help
```

RUN:
- El comando run, arranca el sistema de crawling siempre que el contendor exista
- Run command, the one which starts the crawling as long as the container exists
```sh
$> run --idUser 1 --idCrawl 1
$> run --help
```

FINISHED:
- El comando finished, te dice si el crawler ha terminado
- Extract command, the one which says whether the crawler has finished or not
```sh
$> finished --idUser 1 --idCrawl 1 --path /home/shathe/salida.txt
$> finished --help
```
EXTRACT:
- El comando extract, extrae la información recopilada siempre que el contendor exista
- Extract command, the one which extract the information crawled as long as the container exists
```sh
$> extract --idUser 1 --idCrawl 1 --path /home/shathe/salida.txt
$> extract --help
```

STOPCRAWL:
- El comando stopCrawl, para el crawler siempre que el contenedor exista
- stopCrawl command, the one which stops the crawler as long as the container exists
```sh
$> stopCrawl --idUser 1 --idCrawl 1
$> stopCrawl --help
```


STOPCONTAINER:
- El comando stopContainer, para el contenedor siempre que este exista
- StopContainer command, the one which stops the container as long as the container exists
```sh
$> stopContainer --idUser 1 --idCrawl 1
$> stopContainer --help
```

PAUSECONTAINER:
- El comando pauseContainer, pausa el contenedor siempre que este exista
- pauseContainer command, the one which pauses the container as long as the container exists
```sh
$> pauseContainer --idUser 1 --idCrawl 1
$> pauseContainer --help
```


DELETEIMAGEN:
- El comando deleteImage, elimina la imagen de docker
- deleteImage command, the one which deletes the docker image
```sh
$> deleteImage --idUser 1 --idCrawl 1
$> deleteImage --help
```

DELETECONTAINER:
- El comando deleteContainer, elimina el contenedor de docker
- deleteContainer command, the one which deletes the docker contenedor
```sh
$> deleteContainer --idUser 1 --idCrawl 1
$> deleteContainer --help
```

Commands not implemented yet:

-index --idUser --idCrawler
-search --words -idUSer -idCrawler

Estos comandos tendrán sentido una vez se implante Lucene y el sistema de indexacion en el DSL

-images --idUser //Shows all of the images created by a specific user 
-containers --idUser //Shows all of the containers created by t a specific user

El sentido de estos dos comandos, lo veo en el spring shell remote, no en el que hay ahora, dado que un usuario podría tener en varias maquinas diferentes, y esto solo podria consultarlo el servidor central