# Algoritmo Huffman

El algoritmo de Huffman se utiliza para la encriptacion de datos mediante la frecuencia de aparicion de los caracteres de una cadena de datos. Es necesario calcular los pesos, es decir la frecuencia de aparicion de los simbolos. Con el fin de obtener un codigo binario con un menor tamaño.


## Funcionamiento de la clase

Primero es necesario saber la frecuencia de aparicion de cada caracter de una cadena. Con ello se calculan los pesos asociados a los simbolos. Seguidamente, se construye un arbol binario donde las hojas representan los simbolos del conjunto de entrada. Este se construye mendiante el metodo `buildHuffmanTree()`. Finalmente, se codifica mediante el metodo `encode()` el cual toma el arbol binario y construye la cadena binaria.

![Metodo que construye el arbol binario](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/buildTree.png)

Metodo que construye el arbol binario

![Metodo que codifica el mensaje](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/encode.png)

Metodo que codifica el mensaje

***

# Algoritmo divider

Esta clase se encarga de dividir ina cadena de texto en partes iguales para la insercion en el RAID. Ademas, crea y lee los libros donde es almacenada la informacion en el RAID. Finalmente, esta clase se encarga de realizar la operacion XOR para la recuperacion de los datos en caso de que un disco se pierda.

## Funcionamiento de la clase

***

# Algoritmo DiskNode

descripcion 

## Funcionamiento de la clase

***

# Algoritmo TECFSDisk

Esta clase recibe como parametros el puerto para la comunicacion cpon el Controller Node y el Path donde se guardaran los datos. Se encarga de mantener que cada disco tenga un tamaño fijo e igual al de los otros discos pertenecientes del RAID.  

## Funcionamiento de la clase

Primero, lee la configuracion de esta mediante un archivo XML, despues crea las direcciones para los discos y configura el DiskNode con los nuevos parametros.

![](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/tecDIsk.png)

