# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 4. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto, así como el cómputo de horas que describe el tiempo real empleado para el cálculo de los costes reales. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Mejoras con respecto a la iteración anterior
* Se ha elaborado un documento de gestión de la implementación, con el objetivo de mantener una uniformidad en los códigos que se generan a lo largo del proceso de desarrollo y evitar confrontamientos. El documento puede consultarse en el apartado implementación de esta entrada.
* Se ha actualizado el documento de gestión de análisis a la v2.1, ya que en los diagramas de comunicación no se contemplaban el tipo de mensajes intercambiados entre entidades. Además, se han corregido ciertos errores de procedimiento que podrán apreciarse más específicamente en el documento. Tanto el documento como su aplicación se encuentra en el apartado análisis de esta entrada.
* Se ha actualizado el documento de gestión de diseño a la v1.1, en el que se establecen diversos aspectos como por ejemplo como se deben establecer los constructores, getters y setters, además de mejorar los ejemplos que se muestran para evitar disconformidades y dudas supérfluas. Tanto el documento como la aplicación del mismo pueden encontrarse en el apartado de diseño de esta entrada.
* El equipo de desarrollo ha decidido empezar a aplicar conceptos de gestión de configuración, con el objetivo de facilitar la integridad de los diferentes elementos de configuración. Puede apreciarse en los commits de la iteración 4, donde en el mensaje además se especifica la versión del producto software, y en el propio proyecto Maven, donde ahora también se especifica la versión de cada uno de los módulos y la versión del proyecto en general. El enlace al documento de gestión de configuración redactado por el equipo es el siguiente: https://drive.google.com/file/d/1yuE0GZC2K5_NGh17Hj-37DwLvMRSh-lG/view?usp=sharing

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó el día 04/11/2019 y finalizó el día 05/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/1PTQ4lgqPuksjn3rcb3CgZA8DCZvJE2Uc/view?usp=sharing

Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:

* El cambio de estado dentro de un box lo produce el mecánico que trabaja dentro del box en ciertas ocasiones, es decir, no todos los cambios los ejecuta el sistema de manera automática.
* El pedido de las piezas que se encuentren por debajo de un determinado umbral no lo realiza automáticamente el sistema, sino que el mozo de almacén será el encargado de obtener la lista de piezas que necesiten ser pedidas (esta parte si la realiza el sistema) y con esa lista realizar el pedido. Una funcionalidad no especificada en el problema y añadida en este aspecto es que el mozo de almacén puede añadir una pieza que no se encuentre en el sistema y que se quiera pedir.
* La lectura de los pedidos cuando llegan al almacén serán realizadas mediante un lector de código de barras. Se va a diseñar una interfaz que permita al mozo de almacén llevar el recuento de los pedidos que ha registrado con el lector y modificar el número de elementos que se van a introducir.
* Con objetivo de mantener la consistencia en el sistema, se ha decidido dividir la actividad del pedido de piezas al almacén desde el box del mecánico en dos partes. En la primera se realizará una solicitud al almacén y este le responde acerca de la disponibilidad de las piezas. En esta parte, el sistema no considera esta cantidad de piezas para otro box que quiera realizar el pedido. En la segunda parte, el mecánico confirmará el listado de piezas, para evitar tener que llevar piezas al box por equivocación.
* Un mecánico puede establecer en que box está trabajando en un momento determinado si trabaja para varios a la vez. Para evitar inconsistencias, antes de poder entrar a un box el mecánico debe seleccionarlo en su dispositivo para acceder a las funcionalidades relacionados con este.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: https://drive.google.com/file/d/1TK3kiVn-q6rzeWXf2aSfGO48W1Qtp_kg/view?usp=sharing

El cómputo de horas para la fase de requisitos ha sido de 7h.

# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de diseño comenzó el día 05/11/2019 y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* El mecánico cuenta con una única interfaz a la hora de realizar sus operaciones. La justificación de esta decisión reside en mantener al mecánico lo menos ocupado posible buscando elementos en su dispositivo, para que pueda centrarse más en su trabajo real.

El documento en el que nos hemos basado para realizar el análisis se encuentra en el siguiente enlace: https://drive.google.com/file/d/1c2Xbohj-i2yiaQ4vQOCgJ8KmFwtgy-NS/view?usp=sharing

El cómputo de horas para la fase de análisis ha sido de 5 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de análisis comenzó y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* Con motivos de haber modificado el documento de diseño e implementación, y a modo de evitar que los diagramas de diseño tengan un diseño considerable, se ha decidido que el constructor de todas las clases no incluyan los parámetros sobre el diagrama.
* La interfaz IU_Mecanicos almacenará como atributos el mecánico que está operando y trabajando en un box determinado. La justificación reside en poder mantener una traza de todas las operaciones realizadas por el mecánico en todo momento.
* Solamente se incluye un diagrama de secuencia para el caso de uso 8, en el que los mecánicos modifican el estado de un box. La justificación reside en que la única diferencia entre el caso normal y alternativo (que no se alcanzaría a modificar el estado del box) es el valor devuelto por la base de datos, y como tal no tiene sentido tener dos diagramas iguales. El nombrado de este diagrama será igual que los demás quitando el campo si indica si es normal y alternativo, además del nombre. Esta decisión ha conllevado a la actualización del documento del proceso de diseño

El documento en el que nos hemos basado para realizar el diseño se encuentra en el siguiente enlace: https://drive.google.com/file/d/1BPK85f8EnkSM_kplf66195WLaejSNpRE/view?usp=sharing

El cómputo de horas para la fase de diseño ha sido de 10 horas.

# Implementación
`Julio Alberto Burgos Roma`

La fase de implementación comenzó el día 06/11/2019 y finalizó el día 07/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. A diferencia de las iteraciones anteriores, tras la redacción del documento de gestión de configuración, se han tomado las siguientes decisiones sobre la implementación y el control de las versiones:
* No se llevaba un control de las versiones de los módulos en Maven hasta esta iteración. Hemos comprendido la importancia de ello, y como se trata de un error de poco alcance para este proyecto se ha corregido en esta iteración.

El documento en el que nos hemos basado para realizar la implementación se encuentra en el siguiente enlace: https://drive.google.com/file/d/1K8thU19PTPz0SwN-fKegjnLxpGQgsEAi/view?usp=sharing

El cómputo de horas para la fase de implementación ha sido de 15 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

# Documento y documentación Visual Paradigm
Enlace al archivo vpp: https://drive.google.com/file/d/1c2Xbohj-i2yiaQ4vQOCgJ8KmFwtgy-NS/view?usp=sharing

Enlace a la documentación generada por el Visual Paradigm: https://drive.google.com/file/d/1V-miywYRoxSuqs8lm30-teRDB-93UEQj/view?usp=sharing