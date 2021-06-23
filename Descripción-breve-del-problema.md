# Disk Nodes

Uno de los principales objetivos del proyecto es realizar un sistema de archivos que almacene los datos del usuario. Para esto se implementará una estructura basada en el RAID 5 que separa los datos en 4 discos distintos donde se guardarán los bytes de información.

# Controller Node

Otra parte esencial del proyecto es la creación de un programa que gestione el almacenamiento y lectura de los libros donde se encuentra la información. Esta parte será la encargada de la distribución de los libros en el RAID, lo cual incluye almacenar libros en los discos que forman parte del RAID y brindar la información almacenada con respecto a los libros. Además, como es necesario debido al RAID 5, debe de realizar el cálculo de la paridad para permitir la tolerancia a fallos, lo cual incluye generar la información de paridad y utilizar esta para la carga de los libros aun cuando se pierda algún disco del RAID. 

# ceROBOT y ceSEARCH

ceROBOT: Es una aplicación dedicada a indexar carpetas con libros, recibe como parámetro una carpeta en el dispositivo para proceder a abrir todos los libros e insertar estos en el RAID, guardando cada libro en partes, en los diferentes nodos que forman el RAID
ceSEARCH: Es una aplicación encargada de buscar libros RAID, donde básicamente se deben ingresar palabras y debe retornar la lista libros que coincidan con las palabras ingresadas.


***



# Aspectos técnicos del proyecto

El lenguaje que se utiliza para desarrollar el proyecto es C++, además se utiliza Qt para el desarrollo de la interfaz, además de importar las bibliotecas externas:

* nlohmann/json
* tinyxml



La comunicación todos los eventos del juego, se realiza por una comunicación de Sockets de C++. Los eventos los envía de son enviados desde un Servidor echo en C++. El cliente, interpreta los datos y realiza todo el despliegue gráfico de la aplicacion mediante Qt.

***

# Implementacion de objetivos del curso 

Para el desarrollo del proyecto se utiliza las prácticas de programación de:

* Investigar e implementar RAID levels
* Investigar y desarrollar una aplicación en el lenguaje de programación C++.
* Implementar sockets en C++.➔Aprender e implementar conceptos de computación distribuida.
* Aplicar conocimientos adquiridos de organización de discos, registros, file systems, RAIDlevels y archivos.
* Aplicar patrones de diseño en la solución de un problema.
* Diseñar e implementar un protocolo de comunicación en formato JSON

Por último para la planificación y modelización del proyecto se realiza con Azure DevOps.