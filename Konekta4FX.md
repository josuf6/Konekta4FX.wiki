# Índice

* [Abstract](#Abstract-bilingüe)
  * [Español](#Español)
  * [Inglés](#Inglés)
* [Introducción](#Introducción)
* [Estado del arte](#Estado-del-arte)
* [Herramientas colaborativas](#Herramientas-colaborativas)
  * [Nuestra elección](#Nuestra-elección)
  * [Alternativas](#Alternativas)
    * [Gestor de documentación](#Gestor-de-documentación)
    * [Herramienta de control de versiones](#Herramienta-de-control-de-versiones)
* [Implicaciones legales](#Implicaciones-legales)
  * [Software utilizado](#Software-utilizado)
  * [Datos utilizados](#Datos-utilizados)
* [Planificación temporal](#Planificación-temporal)
* [Plan de riesgos](#Plan-de-riesgos)
* [Diseño e Implementación](#Diseño-e-implementación)
  * [Diseño del programa](#Diseño-del-programa)
  * [Implementación](#Implementación)
* [Conclusiones](#Conclusiones)
* [Bibliografía](#Bibliografía)



# Abstract bilingüe
[//]: # (planteamiento del problema, proposito, metodologia, resulados o hallazgos, conlusion)
### Español:
El problema a resolver que nos hemos propuesto para este proyecto es el de hacer más "user-friendly" un programa que realizamos hace unos años. Para ello, decidimos usar técnicas que hemos aprendido en e tiempo que ha pasado desde esa primera versión del programa. Gracias a estos conocimientos adquiridos, también hemos sido capaces de implementar nuevas metodologías y herramientas de trabajo. Esto nos lo planteamos de tal manera que el conecta 4 original, que se jugaba desde la terminal, se pudiera jugar de una manera más visual.

Estamos contentos con los resultados pues podemos decir que conseguimos nuestro objetivo inicial con creces ya que pudimos añadir nuevas funcionalidades al proyecto original. A pesar de todo somos conscientes de que hay cosas que se pueden mejorar del resultado modernizando la interfaz gráfica o añadiendo efectos de sonido.

### Inglés:

The problem to solve that we have proposed ourselves for this project is to make more "user-friendly" a program that we carried out a few years ago. To do this, we decided to use techniques that we have learned in the time that has passed since that first version of the program. Thanks to this acquired knowledge, we have also been able to implement new methodologies and tools. We approached this in such a way that the original connect 4, which was played from the terminal, could be played in a more visual way.

We are happy with the results because we can say that we achieved our initial goal by far since we were able to add new functionalities to the original project. Nevertheless we are aware that there are things that can be improved by modernizing the graphic interface or adding sound effects.



# Introducción

Esta es la documentación que recopila el proceso de realización de el proyecto **Konekta4FX**.
Decidimos tomar como tema para nuestro proyecto ampliar y mejorar el juego de Conecta 4 que desarrollamos para el proyecto final de la asignatura de Programación Modular Orientada a Objetos (PMOO) de 1º curso. Para ello hemos hecho uso de herramientas que hemos ido conociendo después de la realización del proyecto original, la más destacable, JavaFX; para añadir una interfaz gráfica.

El juego Conecta 4 consiste en un tablero sobre el que dos jugadores ponen sus fichas con el objetivo de conectar 4 del mismo color entre sí en una línea recta. Por lo tanto hay 3 opciones: en horizontal, en vertical y en diagonal.

Lo especial de nuestra versión es que implementamos un cambio substancial al juego base, que se trata de la introducción de comodines. Diseñamos dos tipos de comodines: bomba y transformar.
El primero hace desaparecer las fichas contiguas (independientemente si son suyas o del rival), por lo tanto, si las hubiera, las fichas de los lados y la inferior. El segundo, convierte la ficha sobre la que haya caído en el color contrario (cambiando su color). Los comodines se obtendrán aleatoriamente cuando se caiga sobre la una casilla especial **C**. Estas casillas especiales se les asignarán a posiciones del tablero de manera aleatoria, al comienzo de cada partida.

Una vez obtengamos un comodín podremos decidir si lo queremos usar después de haber tirado la ficha (incluso en el mismo turno en la que lo consigamos), de manera que los efectos se le apliquen a esta. En caso de poseer un comodín y caer sobre otra de las casillas especiales este nuevo comodín se sobrescribirá sobre el anterior (borrando el anterior).


# Estado del arte

Poco nuevo se puede decir del estado del arte de los juegos de mesa, y en específico, del Conecta 4. Ya se han hecho versiones del Conecta 4 digitales, por eso mismo hemos decidido añadir algo nunca antes visto en un intento de colocarnos en la vanguardia de un juego que no ha recibido actualizaciones en 47 años (salió originalmente en el 1974) [[1]](https://es.wikipedia.org/wiki/Conecta_4). Esta actualización rompedora se caracteriza por los poderes especiales que te proporcionan los comodines en nuestra versión del juego clásico.

Además hemos decidido añadir más opciones a los colores amarillo y rojo tradicionales que caracterizan el juego, para que los jugadores puedan escoger el color que prefieran para las fichas con las que van a jugar.

Por último nuestra última idea innovadora ha sido añadir una base de datos que guarda un histórico de las partidas permitiéndonos ver quien es la persona que más partidas ha ganado (además de con cuantos movimientos, con cuanto tiempo, contra quién y cuándo).

<img src="https://github.com/josuf6/Konekta4FX/blob/master/download.jpg" alt="conect4" width="350"/>

<https://www.toysrus.es/Conecta-4/p/K238694>

# Herramientas colaborativas

Para el desarrollo de un proyecto colaborativo, es necesario hacer uso de herramienta colaborativas tanto para la realización de la documentación acorde con el trabajo, como para llevar un control sobre las versiones del programa realizado.

## Nuestra elección

En el caso de Konekta4FX, hemos utilizado la wiki de GitHub [[2]](https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis) como gestor de documentación, y un repositorio de GitHub [[3]](https://docs.github.com/es/repositories/creating-and-managing-repositories/about-repositories) como control de versiones. Utilizando estas dos herramientas, podemos disponer de la información contenida en ellas en un mismo lugar, ya que la wiki del proyecto está integrada en el repositorio utilizado para almacenar el código.

Esta elección se debe principalmente al hecho de tener acceso al código del programa y a la documentación del proyecto desde la misma plataforma. Teniendo toda la información en un mismo lugar, resulta más sencillo manejarla. A este hecho se le suma la popularidad de la plataforma, GitHub [[4]](https://github.com/), que hace posible que haya una gran cantidad de documentos sobre cómo utilizarla, a los que poder recurrir en caso de tener alguna dificultad a la hora de realizar una tarea. Por último, es necesario mencionar que el uso habitual de GitHub facilita bastante nuestra elección.

## Alternativas
### Gestor de documentación

A pesar de haber tomado la decisión de utilizar la plataforma que ofrece GitHub como medio para almacenar la documentación del proyecto, valoramos MediaWiki [[5]](<https://www.mediawiki.org/wiki/MediaWiki>) como alternativa. La decisión sobre qué plataforma usar fue basada en las ventajas y desventajas que tiene cada una de ellas.

La wiki de GitHub permite integrar directamente la documentación en el resto del proyecto en caso de utilizar un repositorio de GitHub para almacenar el código. MediaWiki, por su parte, es unos de los softwares wiki más populares utilizado, por ejemplo, en Wikipedia [[6]](<https://es.wikipedia.org/wiki/Wikipedia:Portada>). Una característica destacable que ofrece MediaWiki es el mantenimiento y soporte a largo plazo [[7]](<https://www.mediawiki.org/wiki/Manual:Deciding_which_wiki_software_to_use/es>).

En cuanto a desventajas, ambas opciones son complejas de utilizar, puesto que requieren un nivel algo avanzado de conocimientos para poder utilizar de manera correcta los recursos que ponen a disposición de quienes utilicen las plataformas. En el caso de MediaWiki, además, el mantenimiento también es complejo; a menudo el uso de extensiones es necesario, y la configuración de ellas resulta complicada, especialmente para novatos [[8]](<https://www.mediawiki.org/wiki/Manual:Deciding_which_wiki_software_to_use/es>).


### Herramienta de control de versiones

Como alternativa de herramienta de control de versiones planteamos la posibilidad de utilizar las plataformas GitLab [[9]](<https://about.gitlab.com/>) y Bitbucket [[10]](<https://bitbucket.org/>). Para tomar la decisión sobre la plataforma a elegir tuvimos que centrarnos en las ventajas y desventajas que ofrecía cada opción [[11]](<https://www.clubdetecnologia.net/blog/2017/github-vs-gitlab-vs-bitbucket-que-repositorio-elegir/>).

Como ventajas, en GitHub destaca la popularidad de la plataforma sobre la competencia, y la integración de ella en los softwares de programación más populares (Eclipse, IntelliJ, ...). En nuestro caso, destaca también la familiarización con GitHub, debido a la cual no necesitaríamos un periodo de adaptación para poder trabajar con esta herramienta. En el caso de GitLab, es destacable el plan gratuito que ofrece; no hay límite en cuanto a la cantidad de repositorios públicos y privados que se permite crear a un usuario. Por último, cabe destacar que la interfaz de usuario que ofrece Bitbucket es bastante atractiva y sencilla de usar.

En el apartado de desventajas, en GitHub destacan una interfaz de usuario compleja de utilizar, la cual impide a los nuevos usuarios desenvolverse con soltura desde el primer momento. En el caso de GitLab, los problemas técnicos son más frecuentes que en las alternativas disponibles. Para finalizar, Bitbucket no es una plataforma pensada para trabajar con proyectos de código abierto, aunque los admite.


# Implicaciones legales

En este apartado del documento vamos a hablar de las implicaciones legales del proyecto.

## Software utilizado

Para llevar a cabo este proyecto hemos tenido que utilizar dos lenguajes:
Java [[12]](https://www.java.com/es/) y SQL. Para programar el juego en sí nos hemos apoyado en Java ya que es lo ideal para programar este tipo de juegos básicos. Como software para llevar a cabo nuestro código hemos hecho uso de IntelliJ [[13]](https://www.jetbrains.com/es-es/idea/), una aplicación que nos sirve para reflejar nuestro código, comprobar que nuestro código funciona correctamente y ver los errores cometidos.

Además del código hemos añadido una interfaz gráfica basada en JavaFX, y para ello hemos hecho uso de la aplicación Scene Builder [[14]](https://gluonhq.com/products/scene-builder/), software que ha hecho posible que el código escrito sea visible en una interfaz gráfica haciendo uso de los distintos componentes que nos ofrece.

El juego lo hemos unido con una base de datos que al final de cada partida muestra al jugador su puntuación, y para eso hemos utilizado el lenguaje SQL.
Para utilizar este recurso hemos utilizado el software de SQLite [[15]](https://www.sqlite.org/index.html) que sirve como una base de datos y la hemos conectado con el código a base de IntelliJ.

A lo que se refiere a las imágenes que hemos utilizado para esta interfaz, en nuestro caso los distintos colores de las fichas, las hemos creado mediante los software GIMP [[16]](https://www.gimp.org/) y Paint 3D. Todos los softwares anteriormente mencionados son libres de uso, por lo tanto son públicos.

## Datos utilizados

Los únicos datos utilizados en el proyecto son los nombres de los participantes (o el nickname que ellos eligan que puede ser cualquiera) que van a jugar la partida. Se requieren dos nombres por partida, los de los usuarios que la jueguen, y estos nombres son posteriormente utilizados para guardarlos en la base de datos y asignarles una puntuación.

En lo que se refiere al RGPD (uso de datos de índole personal) [[17]](https://www.boe.es/doue/2016/119/L00001-00088.pdf) no nos ha sido necesario cumplir este reglamento ya que no utilizamos ningun tipo de dato personal. Como nuestro proyecto no incluye ninguna web personal tampoco nos ha sido necesario cumplir el reglamento LSSI, que se utiliza para empresas a nivel estatal que sacan benficios de una web [[18]](https://www.boe.es/buscar/act.php?id=BOE-A-2002-13758).

# Planificación temporal

<img src="https://github.com/josuf6/Konekta4FX/blob/master/gant.png" alt="conect4" width="350"/>


# Plan de riesgos

Tratándose de un proyecto grupal, es bastante conveniente llevar a cabo un plan de riesgos, en el cual primero se identifican posibles problemas durante la realización del proyecto. Una vez identificados, se diseña un plan de actuación frente a cada posible problema.

En nuestro caso, el mayor riesgo está relacionado con la indisposición de algún miembro del grupo en un momento inesperado, por enfermedad o cualquier otro motivo. En caso de darse tal circunstancia, y en caso de ser un intervalo de tiempo demasiado prolongado, otro miembro del grupo se haría cargo de las tareas, y se trataría de asignárselas al miembor con menor carga de trabajo en ese momento.

Otro riesgo sería tener que realizar un cambio grande en el diseño e implementación del programa, como puede ser una reestructuración integral del código. Esto conllevaría una gran inversión de tiempo, por lo que como medida preventiva decidimos comenzar a construir nuestro programa con bastante antelación. De este modo, podríamos disponer de tiempo necesario en caso de ser necesario.

Por último, hemos identificado algunos riesgos menos importantes, los cuales no necesitan ser planificados porque consideramos que, en caso de existir podríamos solventarlos sin demasiadas dificultades y sin influir demasiado en el transcurso del proyecto. Dentro de estos encontramos dos: necesidad de buscar información o documentación y la instalación de software adicional necesario.


# Diseño e implementación

El diseño de esta aplicación está basado en una versión anterior, por lo que las similitudes entre ambos son evidentes. La mayor diferencia está relacionada con el entorno de ejecución de la aplicación; la versión en la que se basa Konekta4FX está pensada para utilizar en una terminal, mientras que con Konekta4FX hemos aprovechado las capacidades de JavaFX para desarrollar una aplicación con una interfaz gráfica.

## Diseño del programa

Al ejecutar el programa, los usuarios se encuentran con una pantalla en la que deben especificar sus nombres y el color de ficha con el que quieren jugar. Esta información se guarda para utilizarla durante la partida.

<img src="https://github.com/josuf6/Konekta4FX/blob/master/hasiera.png" alt="conect4" width="350"/>

Después de especificar los nombres y los colores de ficha de cada usuario, da comienzo la partida. Encontramos una segunda pantalla en la cual se lleva a cabo la partida, en la que aparece el tablero y los elementos necesarios para comprender el estado del juego; estos son el indicador de turno, el comodín disponible de cada jugador (en caso de disponer de alguno) y un contador que indica la duración de la partida. En cada turno, los jugadores deberán primero seleccionar la columna donde desean colocar su ficha. Después de colocarla y, si disponen de algún comodín, deberan decidir si lo utilizan, mediante 2 botones que aparecen en la pantalla.

<img src="https://github.com/josuf6/Konekta4FX/blob/master/jokoa.png" alt="conect4" width="350"/>

Una vez que termina la partida aparece una última pantalla, en la cual los jugadores podrán ver el resultado de la misma. También aparece un ranking con el histórico de partidas.


<img src="https://github.com/josuf6/Konekta4FX/blob/master/amaiera.png" alt="conect4" width="350"/>

## Implementación

Un cambio importante en el programa ha sido la implementación del patrón MVC [[19]](<https://es.wikipedia.org/wiki/Modelo%E2%80%93vista%E2%80%93controlador>), para tratar las diferentes partes del programa por separado; cada pantalla del programa tiene su clase asociada, y las interacciones de los usuarios con ellas se redirigen a la clase Konekta4FX, el controlador principal y también la clase principal del programa. Esta es la clase encargada de dar órdenes al resto de objetos del programa. Por último, para manejar la información que la vista del programa necesita mostrar, tenemos varias clases que son utilizadas como modelos, entre las que se incluyen Jokalaria, Taula o Gelaxka.

En esta versión de la aplicación también ha sido implementado un ranking al final de la partida, en el cual se muestra información de anteriores partidas y usuarios. Para ello, ha sido necesario desarrollar una base de datos, con su correspondiente controlador, el cual resulta útil a la hora de relacionar el programa con la base de datos.

INSERTAR PANTALLAZO KLASE DIAGRAMA
INSERTAR PANTALLAZO KLASE DIAGRAMA
INSERTAR PANTALLAZO KLASE DIAGRAMA
INSERTAR PANTALLAZO KLASE DIAGRAMA

# Conclusiones
Para terminar, ha sido un proyecto muy interesante debido a todas las herramientas que hemos tenido que utilizar para completarlo.
La idea de coger un proyecto anterior y mejorarlo haciendo así varias versiones de ello demuestra que siempre se pueden hacer mejoras pensandolo
detenidamente en grupo. De cómo estaba antes el programa a cómo lo está ahora hay un gran paso ya que ha pasado de ser un simple codigo a tener una interfaz gráfica y una base de datos. Así, hemos recreado el mítico juego de cuatro en raya en versión online y con varias novedades ya que hemos implementado comodines que hacen que el juego sea más divertido.

Para concluir hemos aprendido a manejar varios software diferentes y a utilizar herramientas colaborativas que ayudan que el trabajo en grupo sea mucho más fácil. Hemos profundizado e interiorizado en varios aspectos de la programación y a relacionar el codigo con una interfaz gráfica y con una base de datos y a arreglar los errores que por el camino hemos tenido.

A lo que se refiere a las herramientas colaborativas usadas en el proyecto tenemos que destacar dos: el repositorio de Github y la wiki de Github. Como gestor de versiones hemos utilizado el repositorio de Github, con esto hemos podido hacer un control de las versiones del proyecto y que cada cambio realizado en este quede grabado para así no perder ningún nada de lo hecho anteriormente si algo falla y saber quién ha hecho cada aportación. Además esto nos ha servido para poder ir haciendo cada uno por su lado el trabajo y no tener que poner horarios. El problema de esto es que si alguien hace algún cambio sin antes haber actualizado el código pueden haber problemas, aunque no hemos tenido ningún tipo de problemas por suerte. Por el lado del gestor de documentación hemos utilizado la wiki de Github, una herramienta que al igual que el repositorio de Github nos permite trabajar simultáneamente con lo que nos da una gran ventaja.

Para terminar hay que hablar de las futuras versiones del programa y es que ya tenemos varias cosas pensadas. Para empezar hemos pensado en añadir animaciones como pueden ser unos sonidos al caer las fichas y al elegir los comodines o al ganar la partida.  Además de eso hemos pensado en hacer un cambio muy importante como es el juego online, de esta manera se podría jugar contra alguien al otro lado de la pantalla y es una manera de juego mas entretenida.  

# Bibliografía
[1] <https://es.wikipedia.org/wiki/Conecta_4>

[2] <https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis>

[3] <https://docs.github.com/es/repositories/creating-and-managing-repositories/about-repositories>

[4] <https://github.com/>

[5] <https://www.mediawiki.org/wiki/MediaWiki>

[6] <https://es.wikipedia.org/wiki/Wikipedia:Portada>

[7] <https://www.mediawiki.org/wiki/Manual:Deciding_which_wiki_software_to_use/es>

[8] <https://www.mediawiki.org/wiki/Manual:Deciding_which_wiki_software_to_use/es>

[9] <https://about.gitlab.com/>

[10] <https://bitbucket.org/>

[11] <https://www.clubdetecnologia.net/blog/2017/github-vs-gitlab-vs-bitbucket-que-repositorio-elegir/>

[12] https://www.java.com/es/

[13] https://www.jetbrains.com/es-es/idea/

[14] https://gluonhq.com/products/scene-builder/

[15] https://www.sqlite.org/index.html

[16] https://www.gimp.org/

[17] https://www.boe.es/doue/2016/119/L00001-00088.pdf

[18] https://www.boe.es/buscar/act.php?id=BOE-A-2002-13758

[19] <https://es.wikipedia.org/wiki/Modelo%E2%80%93vista%E2%80%93controlador>
