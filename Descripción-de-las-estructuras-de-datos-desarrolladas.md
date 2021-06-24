# Estructuras
Las estructuras de datos abstractas desarrolladas son:
* Lista
* Árbol binario 


A continuación se explica como se utilizan dichas estructuras, para el desarrollo del videojuego.

# Lista

## ¿Dónde y por qué? se utilizan

La clase lista permite crear una lista de manera dinámica, esta funciona como una template que permite ingresar diferente tipos de datos. Se utiliza esta clase en diferentes partes de la aplicación pero principalmente se utiliza en los algoritmos de huffman, RAID y ContollerNode. Esta clase usa una sub clase llamada Node que permite almacenar los valores como tal y la clase lista se encarga de unir esos nodos. 

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/insert.png)

por ejemplo, el método `insertFirst()` permite insertar un elemento al inicio de la lista.

***

# Arbol binario

## ¿Dónde y por qué? se utilizan

La clase Huffman permite codificar una cadena de `string` y la convierte en un cadena de bytes. Para ello utiliza un árbol binario el cual se utiliza para codificar y decodificar. Un árbol binario es una estructura en la cual cada nodo puede tener un hijo derecho y uno izquierdo. Cada nodo no puede tener mas de 2 hijos. Se utiliza esta clase en diferentes partes de la aplicación pero principalmente se utiliza en el algoritmo de huffman. Esta clase usa una sub clase llamada `Tree_Node` que permite almacenar los valores como tal. 

![](https://github.com/invabadilla/TECFileSystem/blob/main/wiki/treeNode.jpeg)

por ejemplo, la clase `Tree_Node()` permite almacenar los hijos del arbol y su informacion 

![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FHuffman_coding&psig=AOvVaw2OuEWYrlxh2POmtQ0LIJa6&ust=1624640251037000&source=images&cd=vfe&ved=0CAoQjRxqFwoTCLj-4-LesPECFQAAAAAdAAAAABAJ)

Ejemplo de arbol generado por el algoritmo de Huffman

