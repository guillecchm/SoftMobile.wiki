# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 6. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto, así como el cómputo de horas que describe el tiempo real empleado para el cálculo de los costes reales. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Mejoras con respecto a la iteración anterior
* Se ha actualizado el documento de gestión de la implementación a la v1.1, ya que no reflejaba el funcionamiento real de la organización, y se ha optado por eliminar ciertos apartados que no se irían a aplicar realmente. El documento puede encontrarse en el apartado de implementación de esta entrada.
* El equipo de desarrollo ha comprendido la importancia de gestionar las dependencias entre módulos en Maven, para poder realizar los imports de forma correcta. Se han eliminado además clases residuales que se incorporaban con la inicialización del proyecto multimódulo. Los resultados de ello pueden apreciarse en el código fuente y el pom de cada módulo en el producto mínimo viable, que se relaciona con la v1.5 del repositorio.

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó y finalizó el día 04/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/1PTQ4lgqPuksjn3rcb3CgZA8DCZvJE2Uc/view?usp=sharing

Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:

* El equipo de desarrollo ha decidido que la generación y la obtención de estadísticas se desarrolle de forma centralizada para cada uno de los talleres, debido a la inexperiencia en el desarrollo de sistemas distribuidos. Esta cambio ha conllevado creación de una nueva versión de la planificación del proyecto, en el que se elimina el actor Servidor Central.
* Las estadísticas se generan a partir de todas las acciones desempeñadas por los diferentes actores que interactúan con el sistema, pero es el Jefe de cada uno de los talleres quien tiene que revisar las estadísticas, por lo que es el único actor que interactúa con los casos de uso generados. Esto conlleva a una modificación en la nueva versión del diagrama general de casos de uso, en el que se contempla que el mecánico no se relaciona con el caso de uso de gestor de estadísticas.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: https://drive.google.com/file/d/1Ans0neuYcf0xU1-bGv7gYRJhOqXqnZjF/view?usp=sharing

El cómputo de horas para la fase de requisitos ha sido de 5h.

# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de diseño comenzó el día 04/11/2019 y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* Se ha considerado que el jefe de taller cuente con una interfaz nueva desde la cual va a solicitar y obtener las estadísticas de los diferentes aspectos del sistema.
* Se ha incluido un gestor estadísticas que será quien se encargue de controlar todas las operaciones para obtener todos los datos, el cálculo de las medias y devolver dichos valores a la interfaz.

El documento en el que nos hemos basado para realizar el análisis se encuentra en el siguiente enlace: https://drive.google.com/file/d/1IM0NJjURQQ0s5gvWuE28xVIstps3fAlk/view?usp=sharing

El cómputo de horas para la fase de análisis ha sido de 6 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de diseño comenzó y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* Se ha modificado la interfaz IU_JefeTaller, contando con un nuevo método que permite abrir la interfaz de IU_Estadisticas mencionada anteriormente.
* GestorEstadisticas contendrá todos los métodos necesarios para obtener las medias. Esta clase se comunica directamente con el agente de la base de datos.

El documento en el que nos hemos basado para realizar el diseño se encuentra en el siguiente enlace: https://drive.google.com/file/d/1BPK85f8EnkSM_kplf66195WLaejSNpRE/view?usp=sharing

El cómputo de horas para la fase de diseño ha sido de 8 horas.

# Implementación
`Julio Alberto Burgos Roma`

La fase de implementación comenzó el día 06/11/2019 y finalizó el día 07/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. Sobre este apartado pocas decisiones de equipo se pueden tomar, ya que el esqueleto lo genera automáticamente el Visual Paradigm y los detalles se encuentran en el código del repositorio.

* Se han realizado diversas modificaciones en las clases para corregir errores del programa.
* Se ha conseguido gestionar las dependencias entre diferentes módulos con Maven, comprendiendo la potencia de esta funcionalidad que te ofrece la herramienta.

El documento en el que nos hemos basado para realizar la implementación se encuentra en el siguiente enlace: https://drive.google.com/file/d/1NDojj11s4hX1sIrG-N4_4BLlRtqtvAM3/view?usp=sharing

El cómputo de horas para la fase de implementación ha sido de 15 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

# Documento y documentación Visual Paradigm
Enlace al archivo vpp: https://drive.google.com/file/d/1I1MBPE3VzXHNhE9lq1CDVxPo-ozDkKk9/view?usp=sharing

Enlace a la documentación generada por el Visual Paradigm: https://drive.google.com/file/d/1Kj4Xt05aZZr0VdxkTKljzM-8LW3lRdp2/view?usp=sharing