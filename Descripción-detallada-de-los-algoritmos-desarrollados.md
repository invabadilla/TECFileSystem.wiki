# Algoritmo Huffman

El algoritmo de Huffman se utiliza para la encriptacion de datos mediante la frecuencia de aparición de los caracteres de una cadena de datos. Es necesario calcular los pesos, es decir la frecuencia de aparicion de los símbolos. Con el fin de obtener un código binario con un menor tamaño.


## Funcionamiento de la clase

Primero es necesario saber la frecuencia de aparición de cada carácter de una cadena. Con ello se calculan los pesos asociados a los símbolos. Seguidamente, se construye un árbol binario donde las hojas representan los símbolos del conjunto de entrada. Este se construye mediante el método `buildHuffmanTree()`. Finalmente, se codifica mediante el método `encode()` el cual toma el árbol binario y construye la cadena binaria.

![Método que construye el árbol binario](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/buildTree.png)

Método que construye el árbol binario

![Método que codifica el mensaje](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/encode.png)

Método que codifica el mensaje

***

# Algoritmo divider

Esta clase se encarga de dividir una cadena de texto en partes iguales para la inserción en el RAID. Ademas, crea y lee los libros donde es almacenada la información en el RAID. Finalmente, esta clase se encarga de realizar la operación XOR para la recuperación de los datos en caso de que un disco se pierda.

## Funcionamiento de la clase

![](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/createDat.png)

El método `createDat()` toma como parámetros el path, nombre del archivo y crea todas las direcciones de los nuevos .dat donde se almacena la información. 

![](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/strBin.png)

El método `strToBin()` toma como parámetro un string, lo recorre y convierte cada valor en su valor binario.

![](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/XOR.png)

Esta operación aplica XOR con el fin de obtener la cadena resultante y recuperar la información perdida 


***

# Algoritmo TECFSDisk

Esta clase recibe como parametros el puerto para la comunicacion cpon el Controller Node y el Path donde se guardaran los datos. Se encarga de mantener que cada disco tenga un tamaño fijo e igual al de los otros discos pertenecientes del RAID.  

## Funcionamiento de la clase

Primero, lee la configuracion de esta mediante un archivo XML, despues crea las direcciones para los discos y configura el DiskNode con los nuevos parametros.

![](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/tecDIsk.png)

