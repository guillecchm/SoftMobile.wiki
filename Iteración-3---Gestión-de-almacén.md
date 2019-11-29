# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 3. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto, así como el cómputo de horas que describe el tiempo real empleado para el cálculo de los costes reales. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Mejoras con respecto a la iteración anterior
* Se ha incluido el diagrama general de casos de uso al proyecto, con el objetivo de que los ingenieros de requisitos tengan una perspectiva global del sistema y solventar algunas dudas que puedan surgir al respecto.
* Se ha desarrollado un documento de gestión de diseño, con el objetivo de mejorar los resultados de diseño con respecto a las iteraciones anteriores y que el equipo tenga una referencia común. Este documento como la aplicación del mismo se puede apreciar en el apartado de diseño de esta entrada.
* Se ha actualizado el documento de gestión de análisis a la v2.0, en el que se amplia dicho documento para abarcar la realización de los diagramas de comunicación, que a pesar de que antes también se realizaba, no contar con ese marco de desarrollo común derivó en distintos problemas de comunicación dentro del equipo. Este documento como la aplicación del mismo se puede apreciar en el apartado de análisis de esta entrada.

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó y finalizó el día 04/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/1PTQ4lgqPuksjn3rcb3CgZA8DCZvJE2Uc/view?usp=sharing

Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:
* Cuando se pide una pieza, el mozo de almacén lo puede hacer de manera independiente de la lista de piezas generadas por el sistema que te indica las piezas a pedir porque se encuentran debajo del umbral de calidad. Es decir, comienza con una lista vacía. Si quiere hacer el pedido conforme a las piezas previstas por el sistema, generará primero la lista y sobre esta lista añadirá si así lo requiere más piezas necesarias que no estén contempladas.
* Para que el mozo de almacén pueda consultar las piezas del sistema a modo informativo si no quiere pedir, se tiene que introducir de igual manera en pedir piezas. Tras ello, puede cancelar el pedido.
* El requisito que representa la alarma emitida por el sistema cuando se encuentran piezas debajo del umbral no aparece en el diagrama de casos de uso porque ningún actor interactúa directamente con ella. La alarma aparecerá como un aviso en la pantalla del mozo de almacén y desaparecerá cuando se realice el pedido de las piezas correspondientes.
* El caso de uso modificar número de piezas en stock hemos constatado con el cliente que funciona de la siguiente manera. Cuando el mozo de almacén recibe las piezas, este las pasa por un lector de código de barras, tras lo cual se le mostrará la información de la pieza en pantalla. En dicha pantalla se puede incluir también el número de unidades de la misma pieza para que no tenga que pasarlas todas.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: https://drive.google.com/file/d/1Ans0neuYcf0xU1-bGv7gYRJhOqXqnZjF/view?usp=sharing

El cómputo de horas para la fase de requisitos ha sido de 4h.

# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de diseño comenzó el día 04/11/2019  y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:
* El mozo de almacén selecciona las operaciones desde la interfaz de MozoAlmacen. Esta interfaz contiene dos botones que le permitirá satisfacer los requisitos funcionales con los que está relacionados.
* El botón PedirPiezas te lanza la interfaz PedirPiezas, la cual como indica su nombre te permitirá crear pedidos. Pero también puede ser utilizada por el usuario para comprobar que piezas están por debajo de un determinado umbral antes de pedirlas, ya que se puede salir de la interfaz sin realizar ningún pedido.

El documento en el que nos hemos basado para realizar el análisis se encuentra en el siguiente enlace: https://drive.google.com/file/d/1UV1GaGK7zmE-rZojWIRttp-tGHNRbOHh/view?usp=sharing

El cómputo de horas para la fase de análisis ha sido de 5 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de análisis comenzó y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:
* Se ha añadido el método abrirVentanaMozoAlmacen() en la interfaz del Login puesto que no estaba contemplado en la iteración anterior, así como la dependencia entre la clase JefeTaller y GestorBoxes. Esta información también aparece representada en la v1.1 del diagrama de clases de análisis estático del proyecto en la iteración 2.
* En dominio, a partir de la clase pedido se instancia un objeto pedido que incluye el id, precio total del pedido y un array de PedidoPieza. Cada PedidoPieza almacenará el id de la pieza y el número de piezas solicitadas.
* El id_pieza de la clase PedidoPieza es el mismo que el id de Piezas. Piezas almacena la información técnica de cada una de las piezas, además del precio y el stock de las mismas en almacén.
* Cada vez que se pasa un paquete por el lector de código de barras, se creará un objeto de tipo PedidoPieza por cada una de las líneas de la lista del pedido. Se pasará un array de objetos de tipo PedidoPieza a GestorPedido para que te pueda crear el pedido correspondiente.

El documento en el que nos hemos basado para realizar el diseño se encuentra en el siguiente enlace: https://drive.google.com/file/d/144mPRLd2xkO03B773EikU1-tpJM7DIo9/view?usp=sharing

El cómputo de horas para la fase de diseño ha sido de 7 horas.

# Implementación
`Julio Alberto Burgos Roma`

La fase de análisis comenzó el día 06/11/2019 y finalizó el día 07/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. Sobre este apartado pocas decisiones de equipo se pueden tomar, ya que el esqueleto lo genera automáticamente el Visual Paradigm y los detalles se encuentran en el código del repositorio.

El cómputo de horas para la fase de implementación ha sido de 15 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

# Documento y documentación Visual Paradigm
Enlace al archivo vpp: https://drive.google.com/file/d/1q7GviqHrus1mz3H-nhL7z5b3bz7tFlo3/view?usp=sharing

Enlace a la documentación generada por el Visual Paradigm: https://drive.google.com/file/d/1la5LSrYonZpVqxr5BXwyRo7oc3ZsFfTC/view?usp=sharing
