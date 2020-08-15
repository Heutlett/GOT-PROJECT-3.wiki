Linked List
-----

Es una estructura de datos más simple que existen. Sirven para almacenar información, donde esta está almacenada en un nodo de la lista nodos. Cada nodo posee una referencia y un enlace al siguiente nodo, permitiendo recorrer la lista completa, conociéndo solamente el nodo inicial.
<p align="center"> 
<img src="https://www.geeksforgeeks.org/wp-content/uploads/gq/2013/03/Linkedlist.png">
</p>
En el proyecto esta fue empleada para una variedad de funciones de almacenamiento, como por ejemplo las listas simples utilizadas para el almacenamieno de entidades en el GameManager.  



Huffman
-----

El algoritmo de Huffman es un algoritmo de compresion desarrollado por David Huffman en 1952. Este algoritmo toma un alfabeto con n cantidad de simbolos junto con sus frecuencias de aparicion. Consiste en la creacion de un arbol binario que contiene simbolos en cada una de sus hojas. El proceso consiste en crear arboles individuales, en sus hojas se mantedran sus simbolos con su frecuencia y se ordenaran de manera ascendente. Sus hojas con menor frecuencia de aparicion se empezaran a juntar creando nuevos nodos y arboles con sus frecuencias sumadas. Se reordena y etiqueta con un 0 el nodo de la izquierda y con un 1 en el nodo de la derecha. Se repite el proceso hasta que el arbol esta totalmente formado.

En el proyecto se implementó de forma que se crea un objeto Huffman que recibe la cadena a comprimir. Luego, el objeto realiza el cálculo y crea el árbol correspondiente. De modo que almacena el diccionario de los digitos en la cadena con sus respectivos códigos en binario.

Además, el objeto posee dos funciones para comprimir y descomprimir una cadena haciendo uso de el diccionario guardado.

