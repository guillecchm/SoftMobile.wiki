# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 2. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto, así como el cómputo de horas que describe el tiempo real empleado para el cálculo de los costes reales. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Mejoras con respecto a la iteración anterior
* En esta iteración se ha considerado que no era necesario la generación de un archivo vpp para cada disciplina dentro de cada iteración. En su lugar, para esta iteracion y las siguiente, se trabajará con un único proyecto con todos los diagramas correctamente nombrados de acuerdo a los documentos de gestión de procesos. De esta forma, aparte de facilitar el desarrollo del proyecto puesto que no tenemos que estar atentos a múltiples proyectos en Visual, se puede apreciar el crecimiento (iterativo e incremental) del proyecto software.
* Hemos comenzado a incluir la especificación de cada uno de los diagramas. En la iteración 1 no se realizaban ni descripciones de los diagramas ni tampoco se incluían los aspectos del PUD, como puede ser la version, fase, etc. Esta decisión se ha realizado para llevar un control acerca de lo que se está desarrollando.
* Se ha actualizado el documento de gestión de requisitos, con el objetivo de aumentar los datos que representan en los diagramas de requisitos y casos de uso, con el objetivo de mejorar la coordinación y evitar errores en el equipo de desarrollo. Estos cambios se reflejan en la v1.2 del documento de gestión de requisitos.

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó y finalizó el día 04/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/1PTQ4lgqPuksjn3rcb3CgZA8DCZvJE2Uc/view?usp=sharing

Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:
* El cómputo de tiempo de transición entre estados de un box se deja para la iteración 6 en el que se trata las estadísticas. Esto supone que todas los requisitos funcionales y no funcionales relacionados con ello no se incluirán en el diagrama de requisitos de esta iteración.
* El requisito funcional Cancelar reserva box no aparece relacionado con ningún caso de uso del diagrama de casos de uso, esto es porque el sistema lo realiza automáticamente y no requiere la intervención del usuario.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: 

El cómputo de horas para la fase de requisitos ha sido de 2h.


# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de diseño comenzó y finalizó el día 06/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:
* Se ha decidido no incluir una entidad cliente por ahora. Se entiende que el registro de un cliente se realiza guardando nombre y DNI sobre la entrada de la reserva, y no guardaremos información sobre el mismo en la base de datos de la organización.
* En los diagramas de comunicación del cdu3 se ha decidido que la clase GestorReservas se comunique con las clases GestorMecanicos y GestorBoxes, con el objetivo futuro de tener el código más ordenado y que cada gestor se encargue de operar con las entidades correspondientes.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: https://drive.google.com/file/d/1K_DYIzcw15LO3oeQdBj-QlKScvQFIJGz/view?usp=sharing

El cómputo de horas para la fase de análisis ha sido de 4 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de diseño comenzó el día 06/11/2019 y finalizó el día 07/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:
* Como esta iteración (y todas las demás) se construyen sobre la iteración anterior, este diagrama crece conforme se suceden las iteraciones, y no se disponen en diagramas independientes. La razón se debe a que se utilizan los mismos paquetes.
* Se ha decidido no incluir por ahora una clase que almacene información acerca de los clientes. La información de los mismos se almacena en las reservas que realiza el jefe de taller. La información almacenada es el nombre y el DNI.
* En el diseño dinámico, cuando no se puede realizar una operación sobre la base de datos centralizada, se lanza una excepción que es tratada por la clase interfaz, y por lo tanto no se generan mensajes de respuesta desde el agente hacia la interfaz.

El cómputo de horas para la fase de diseño ha sido de 5 horas.


# Implementación
`Julio Alberto Burgos Roma`

La fase de implementación comenzó y finalizó el día 13/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. Sobre este apartado pocas decisiones de equipo se pueden tomar, ya que el esqueleto lo genera automáticamente el Visual Paradigm y los detalles se encuentran en el código del repositorio.

El cómputo de horas para la fase de implementación ha sido de 1,5 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

# Documento y documentación Visual Paradigm
Enlace al archivo vpp: https://drive.google.com/file/d/1TK3kiVn-q6rzeWXf2aSfGO48W1Qtp_kg/view?usp=sharing

Enlace a la documentación generada por el Visual Paradigm: https://drive.google.com/file/d/1JQQ-9tIcNjvCyrbnJafG60towQUZmhS3/view?usp=sharing
