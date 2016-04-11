Crear nuevos proyectos y reestructurar el proyecto de github. (Butler local, distribuido y sistemaWeb)

Mirar si spring shell se puede hacer en modo detach
Ahora butler hay que ponerlo para que los comandos puedan ejecutarse desde línea de comandos desde el servidor para crear y monitorizacion, cambiar el id de las imágenes y los contenedores. Como ahora los proyectos tendrán un identificador único, quitar en los comandos lo de idusuario y cambiar id crawl por id proyecto 

Documentarlo en un issue.

Ahora cada wiki irá sobre un proyecto,  dejarlo claro en las wikis.

Crear Diagramas para los distintos proyectos  con UMLET.

Crear esquemas sobre los datos de esta primera versión distribuida 1 proyecto N imagenes, 1 Imagen 1 Contenedor..etc
Desarrollo web:

-Comprobar si ya actualiza el ng-repeat

-Realizar un diseño en html primero de los proyectos para listar, crear, editar y borrar (mirar bootsnip)

-Implementarlo en el servidor y realizar comprobaciones de funcionamiento con esas 4 operaciones.

-Realizar lo mismo con las imágenes y los contenedores.

-Traspasar el código de _butler_ al servidor y transformar _butler_ en peticiones a este.
(Recordar que hasta ahora los Dockers descargaban _butler_ desde Shathe/101CrawlersWeb y cogían el jar para indexar desde dentro, comprobar que funciona ahora con el nuevo sistema, el _butler_ local puede funcionar así pero el distribuido habrá que pensar alguna otra forma)
(Parar el contenedor borra los datos o es como un pause?)