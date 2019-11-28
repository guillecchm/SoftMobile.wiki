# Disclaimer
En este apartado se encontrarán los artefactos software generados en la iteración 1. No se explica el contenido de los diagramas, puesto que se incluyen enlaces a lo largo de la misma entrada donde se podrá ver de forma detallada el contenido, pero si que se explican las diferentes soluciones planteadas en cada fase por el equipo de trabajo. También se añade el documento de gestión que justifica la realización de cada artefacto. Finalmente, al final de esta entrada se incluye tanto el archivo vpp del proyecto como la documentación generada por el propio Visual Paradigm.

# Requisitos
`Joel Bautista-Cerro Núñez`

La fase de requisitos comenzó y finalizó el día 04/11/2019. Con el objetivo de especificar los actores, requisitos funcionales y requisitos no funcionales, se elaboró un documento de especificación de requisitos que resume brevemente dichos aspectos, y que se puede encontrar en el siguiente enlace: https://drive.google.com/file/d/1t0EWCkEwt6eOMiDtsDXcss8RszwBQomN/view?usp=sharing

No obstante, en un primer lugar se consideró que el mozo de almacén no tenía un login, sino que el dispositivo que tenía en el almacén no contaba con login. Tras consultarlo con el cliente y por motivos de seguridad, se ha preferido que el mozo de almacén tenga también que loguearse en el sistema antes de poder utilizarlo. Por ello, se tuvo que actualizar el documento de especificación de requisitos para que incluyera esta posibilidad. El enlace al mismo es el siguiente: https://drive.google.com/file/d/1ee--_StfUTSOsd7N8De3PnmQ6uW3LM2P/view?usp=sharing


Los diagramas que se elaboran en esta fase son el diagrama de requisitos y el diagrama de casos de uso. Las decisiones tomadas son las siguientes:
* Se añade un actor que no viene determinado en la especificación del proyecto. Este actor es el mozo de almacén, y será el encargado de gestionar todo lo relacionado con el pedido de piezas y mantenimiento de suministros en el almacén.
* Se ha añadido la v1.1 del diagrama de requisitos puesto que en la v1.0 no se consideran los requisitos no funcionales.
* Se ha incluido el diagrama de casos de uso global que se utilizará además en el desarrollo del resto de iteraciones, con el objetivo de tener una vista global del sistema.
* Se ha añadido la v1.1 del diagrama de casos de uso, donde se añade el actor Mozo de almacén para cumplir con el requisito de seguridad anteriormente mencionado.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace: https://drive.google.com/file/d/1Ans0neuYcf0xU1-bGv7gYRJhOqXqnZjF/view?usp=sharing

El cómputo de horas para la fase de requisitos ha sido de 1,5h.

# Análisis
`Guillermo Carmelo Chacón Millán`

La fase de análisis comenzó y finalizó el día 04/11/2019. Esta fase se apoya sobre la fase de requisitos del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:
* Por ahora los clientes no se almacenan en el sistema. Por lo tanto, los datos de los mismos (DNI y nombre) se almacenarán en una Reserva.

El documento en el que nos hemos basado para realizar los requisitos se encuentra en el siguiente enlace:
https://drive.google.com/file/d/1K_DYIzcw15LO3oeQdBj-QlKScvQFIJGz/view?usp=sharing

El cómputo de horas para la fase de análisis ha sido de 3,5 horas.

# Diseño
`Antonio Felipe Rojo`

La fase de diseño comenzó el día 04/11/2019 y finalizó el día 05/11/2019. Esta fase se apoya sobre la fase de análisis del apartado anterior, y las decisiones tomadas por el equipo son las siguientes:

* Como esta iteración (y todas las demás) se construyen sobre la iteración anterior, este diagrama crece conforme se suceden las iteraciones, y no se disponen en diagramas independientes. La razón se debe a que se utilizan los mismos paquetes.
* Cuando se realiza el login, la consulta sobre la base de datos devolverá un entero. Este entero representa el tipo de usuario, y de esta forma se sabe como lanzar la interfaz de usuario correspondiente. El usuario no existente se representará como otro número entero.

El cómputo de horas para la fase de diseño ha sido de 5 horas.

# Implementación
`Julio Alberto Burgos Roma`

La fase de implementación comenzó el día 05/11/2019 y finalizó el día 06/11/2019. Esta fase se apoya sobre la fase de diseño del apartado anterior. Las acciones llevadas a cabo son las siguientes:
* Se ha creado el esqueleto del proyecto. Se ha decidido que el código se va a incluir en un proyecto multimódulo de Maven.
* Se ha decidido que se va a utilizar el código fuente generado por el visual paradigm como base, aprovechando de esta forma los diagramas de diseño.
* Hemos comprendido de forma parcial el funcionamiento de GitHub. Se ha decidido crear una rama por cada una de las iteraciones del proyecto a lo largo del desarrollo del mismo, con el objetivo de evitar cambios indeseados sobre la rama master.

El cómputo de horas para la fase de implementación ha sido de 10 horas.

# Testing
`Lucía Calzado Piedrabuena`

La fase de testing se realizará con el producto plenamente integrado, a partir del día 28/11/2019.

# Documento y documentación Visual Paradigm
Requisitos - Enlace al archivo vpp: https://drive.google.com/file/d/1Y5UsBRgJGh94C0X8OcW7kA4oBn_S6SDl/view?usp=sharing

Análisis - Enlace al archivo vpp: https://drive.google.com/file/d/16-lRtEqd0pJuX8hRg5znfMmm5kBVNB9W/view?usp=sharing

Diseño - Enlace al archivo vpp: https://drive.google.com/file/d/1Bt5kcLlMAXDJwpFh4ouOUTiKQy7vNNiv/view?usp=sharing

Enlace a la documentación generada por el Visual Paradigm (considerando el vpp de diseño): https://drive.google.com/file/d/1Ii6SRAfv_3fRmpYXD3HOHLAgyNOXJCx7/view?usp=sharing