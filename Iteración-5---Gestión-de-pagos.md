# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 5. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto, así como el cómputo de horas que describe el tiempo real empleado para el cálculo de los costes reales. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Mejoras con respecto a la iteración anterior
* Se ha sacado una nueva versión del documento de gestión de análisis, en el que simplemente se especifica el punto de partida de la disciplina de análisis. No tiene impacto sobre lo realizado anteriormente, porque lo hemos seguido de forma natural, pero no se encontraba especificado.

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó el día 06/11/2019 y finalizó el día 07/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/1PTQ4lgqPuksjn3rcb3CgZA8DCZvJE2Uc/view?usp=sharing

Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:

* Se ha considerado que la aplicación que desarrollamos para la gestión de la cadena de talleres no gestiona el proceso de pago por parte del cliente. El alcance del sistema se limita a generar de forma automática en un box la factura con el importe que deberá abonar el cliente, y tras esto, permitir al mecánico confirmar el pago. Es decir, se almacenarán los pagos y se registrará si el pago fue realizado.
* Tras contactar con el cliente, la forma en la que se desarrolla el pago es la siguiente. El mecánico obtiene la factura que le proporciona el sistema, el cliente lo abona y finalmente el mecánico tiene que marcarlo como pagado en caso de que todo sea correcto. Hasta que no se obtiene el ingreso, no se puede liberar el box en el que se ha realizado la reparación. Por lo tanto, no se tratará el obtener la factura y confirmar pago de factura como dos casos de uso distintos, sino como uno solo, puesto que la secuencia de acciones es indivisible.
* En esta iteración se reutiliza el caso de uso de cambiar estado box, puesto que el mecánico tiene que indicar cuando pasa el box del estado en el que se encuentra al siguiente.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: https://drive.google.com/file/d/1Ans0neuYcf0xU1-bGv7gYRJhOqXqnZjF/view?usp=sharing

El cómputo de horas para la fase de requisitos ha sido de 5h.

# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de diseño comenzó el día 04/11/2019 y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* Con respecto a la iteración anterior, en la que se propuso que el mecánico tuviera una sola interfaz, el equipo de desarrollo ha decidido introducir una nueva ventana denominada IU_Pago, la cual es una ventana emergente que muestra información acerca de la factura del cliente cuando el mecánico solicita la generación de esta. Esta ventana es la que procesará la comunicación entre el sistema y mecánico en el contexto de los pagos.
* Se ha reutilizado el diagrama de clases de análisis del caso de uso que permite cambiar el estado del box, puesto que es idéntico.


El documento en el que nos hemos basado para realizar el análisis se encuentra en el siguiente enlace: https://drive.google.com/file/d/1IM0NJjURQQ0s5gvWuE28xVIstps3fAlk/view?usp=sharing

El cómputo de horas para la fase de análisis ha sido de 3 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de análisis comenzó y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* Se ha modificado la interfaz IU_Mecánico, según la cual ahora también almacena las piezas utilizadas durante la reparación, con el objetivo de facilitar la generación de la factura, además del método que permite que la nueva interfaz IU_Pago aparezca en pantalla.
* En los diagramas de secuencia, cuando se produce un error, se ha decidido que se produzca una excepción que será tratada por las clases de nivel superior, por lo tanto, cuando se produce el error el diagrama de secuencia no sigue con la traza de ejecución normal. Este nuevo elemento se ha decidido incluir en el documento de gestión de diseño.
* Se ha reutilizado los diagramas de secuencia del caso de uso "cambiar estado box" puesto que son idénticos.

El documento en el que nos hemos basado para realizar el diseño se encuentra en el siguiente enlace: https://drive.google.com/file/d/1BPK85f8EnkSM_kplf66195WLaejSNpRE/view?usp=sharing

El cómputo de horas para la fase de diseño ha sido de 10 horas.

# Implementación
`Julio Alberto Burgos Roma`

La fase de implementación comenzó el día 06/11/2019 y finalizó el día 07/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. Sobre este apartado pocas decisiones de equipo se pueden tomar, ya que el esqueleto lo genera automáticamente el Visual Paradigm y los detalles se encuentran en el código del repositorio.

El documento en el que nos hemos basado para realizar la implementación se encuentra en el siguiente enlace: https://drive.google.com/file/d/1K8thU19PTPz0SwN-fKegjnLxpGQgsEAi/view?usp=sharing

El cómputo de horas para la fase de implementación ha sido de 15 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

# Documento y documentación Visual Paradigm
Enlace al archivo vpp: https://drive.google.com/file/d/1aHqaoPlYSNJO2VjpV-J9awG9fg2A8oNN/view?usp=sharing

Enlace a la documentación generada por el Visual Paradigm: https://drive.google.com/file/d/1Ee-aGON2wNrHxKFse-A1701L5dA5BJGr/view?usp=sharing