# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 1. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó y finalizó el día 04/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/1TK3kiVn-q6rzeWXf2aSfGO48W1Qtp_kg/view?usp=sharing

Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:
* Se añade un actor que no viene determinado en la especificación del proyecto. Este actor es el mozo de almacén, y será el encargado de gestionar todo lo relacionado con el pedido de piezas y mantenimiento de suministros en el almacén.
* Se ha añadido la v1.1 del diagrama de requisitos puesto que en la v1.0 no se consideran los requisitos no funcionales.
* Se ha incluido el diagrama de casos de uso global que se utilizará además en el desarrollo del resto de iteraciones, con el objetivo de tener una vista global del sistema.
* En un primer lugar consideramos que el mozo de almacén no tenía un login, sino que el dispositivo que tenía en el almacén no contaba con login. No obstante, tras consultarlo con el cliente y por motivos de seguridad, se ha preferido que el mozo de almacén tenga también un logueo. Esto implica que se ha añadido funcionalidad al diagrama de casos de uso, que pasa a tener una v1.1, donde se contempla esta posibilidad.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace:

El cómputo de horas para la fase de requisitos ha sido de 1,5h.

# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de análisis comenzó y finalizó el día 04/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:
* Por ahora los clientes no se almacenan en el sistema. Por lo tanto, los datos de los mismos (DNI y nombre) se almacenarán en una Reserva.


El documento en el que nos hemos basado para realizar el análisis se encuentra en el siguiente enlace:

El cómputo de horas para la fase de análisis ha sido de 3,5 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de diseño comenzó el día 04/11/2019 y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* Como esta iteración (y todas las demás) se construyen sobre la iteración anterior, este diagrama crece conforme se suceden las iteraciones, y no se disponen en diagramas independientes. La razón se debe a que se utilizan los mismos paquetes.
* Cuando se realiza el login, la consulta sobre la base de datos devolverá un entero. Este entero representa el tipo de usuario, y de esta forma se sabe como lanzar la interfaz de usuario correspondiente. El usuario no existente se representará como otro número entero.

El documento en el que nos hemos basado para realizar el diseño se encuentra en el siguiente enlace:

El cómputo de horas para la fase de diseño ha sido de 5 horas.


Proyecto en Visual Paradigm: https://drive.google.com/file/d/1mLw3oqnko3fnWDBY7rreSENMWtExJ9-6/view?usp=sharing

# Implementación
`Julio Alberto Burgos Roma`

La fase de implementación comenzó el día 05/11/2019 y finalizó el día 06/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. Sobre este apartado pocas decisiones de equipo se pueden tomar, ya que el esqueleto lo genera automáticamente el Visual Paradigm y los detalles se encuentran en el código del repositorio.

El documento en el que nos hemos basado para realizar la implementación se encuentra en el siguiente enlace:

El cómputo de horas para la fase de implementación ha sido de 10 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

# Documento y documentación Visual Paradigm
Enlace al archivo vpp:

Enlace a la documentación generada por el Visual Paradigm: