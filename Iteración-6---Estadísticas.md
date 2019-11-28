# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 6. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto, así como el cómputo de horas que describe el tiempo real empleado para el cálculo de los costes reales. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó y finalizó el día 04/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/16_I7E5Vc3-vFT_EukcgpQIZ-D9K4Zyup/view?usp=sharing

Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:

* El equipo de desarrollo ha decidido que la generación y la obtención de estadísticas se desarrolle de forma centralizada para cada uno de los talleres, debido a la inexperiencia en el desarrollo de sistemas distribuidos. Esta cambio ha conllevado creación de una nueva versión de la planificación del proyecto, en el que se elimina el actor Servidor Central.
* Las estadísticas se generan a partir de todas las acciones desempeñadas por los diferentes actores que interactúan con el sistema, pero es el Jefe de cada uno de los talleres quien tiene que revisar las estadísticas, por lo que es el único actor que interactúa con los casos de uso generados. Esto conlleva a una modificación en la nueva versión del diagrama general de casos de uso, en el que el 

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: https://drive.google.com/file/d/1Ans0neuYcf0xU1-bGv7gYRJhOqXqnZjF/view?usp=sharing

El cómputo de horas para la fase de requisitos ha sido de 5h.

# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de diseño comenzó el día 04/11/2019 y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

Con respecto a la iteración anterior, en la que se propuso que el mecánico tuviera una sola interfaz, el equipo de desarrollo ha decidido introducir una nueva ventana denominada IU_Pago, la cual es una ventana emergente que muestra información acerca de la factura del cliente cuando el mecánico solicita la generación de esta. Esta ventana es la que procesará la comunicación entre el sistema y mecánico en el contexto de los pagos.
Se ha reutilizado el diagrama de clases de análisis del caso de uso que permite cambiar el estado del box, puesto que es idéntico.
El documento en el que nos hemos basado para realizar el análisis se encuentra en el siguiente enlace: https://drive.google.com/file/d/1c2Xbohj-i2yiaQ4vQOCgJ8KmFwtgy-NS/view?usp=sharing

El cómputo de horas para la fase de análisis ha sido de 3 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de análisis comenzó y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

Se ha modificado la interfaz IU_Mecánico, según la cual ahora también almacena las piezas utilizadas durante la reparación, con el objetivo de facilitar la generación de la factura, además del método que permite que la nueva interfaz IU_Pago aparezca en pantalla.
En los diagramas de secuencia, cuando se produce un error, se ha decidido que se produzca una excepción que será tratada por las clases de nivel superior, por lo tanto, cuando se produce el error el diagrama de secuencia no sigue con la traza de ejecución normal. Este nuevo elemento se ha decidido incluir en el documento de gestión de diseño.
Se ha reutilizado los diagramas de secuencia del caso de uso "cambiar estado box" puesto que son idénticos.
El documento en el que nos hemos basado para realizar el diseño se encuentra en el siguiente enlace: https://drive.google.com/file/d/144mPRLd2xkO03B773EikU1-tpJM7DIo9/view?usp=sharing

El cómputo de horas para la fase de diseño ha sido de 10 horas.

# Implementación
`Julio Alberto Burgos Roma`

La fase de implementación comenzó el día 06/11/2019 y finalizó el día 07/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. Sobre este apartado pocas decisiones de equipo se pueden tomar, ya que el esqueleto lo genera automáticamente el Visual Paradigm y los detalles se encuentran en el código del repositorio.

El documento en el que nos hemos basado para realizar la implementación se encuentra en el siguiente enlace: https://drive.google.com/file/d/1K8thU19PTPz0SwN-fKegjnLxpGQgsEAi/view?usp=sharing

El cómputo de horas para la fase de implementación ha sido de 15 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

Documento y documentación Visual Paradigm
Enlace al archivo vpp: https://drive.google.com/file/d/1aHqaoPlYSNJO2VjpV-J9awG9fg2A8oNN/view?usp=sharing

Enlace a la documentación generada por el Visual Paradigm: https://drive.google.com/file/d/1Ee-aGON2wNrHxKFse-A1701L5dA5BJGr/view?usp=sharing