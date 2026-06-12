## 1. Estructuras de Datos Eficientes

### Árboles Binarios de Búsqueda (ABB)

Un Árbol Binario de Búsqueda (ABB) es una estructura de datos donde ada nodo puede tener como máximo dos hijos: uno izquierdo y uno derecho.

La regla principal es que los valores menores se colocan a la izquierda del nodo y los valores mayores a la derecha. Gracias a este orden, encontrar un dato suele ser más rápido que buscarlo en una lista común.

Por ejemplo, si el nodo principal contiene el número 50, los números menores como 30 o 20 se colocan a la izquierda, mientras que números mayores como 70 u 80 se colocan a la derecha.

Su principal desventaja ocurre cuando los datos se insertan en orden ascendente o descendente. En ese caso, el árbol se vuelve parecido a una lista enlazada, perdiendo eficiencia y haciendo que las búsquedas sean más lentas.

La regla principal es:

- El hijo izquierdo contiene valores menores que el nodo padre.
- El hijo derecho contiene valores mayores que el nodo padre.

Por ejemplo, si la raíz es 10, un valor 5 iría a la izquierda y un valor 15 iría a la derecha.

La principal desventaja ocurre cuando los datos se insertan en orden secuencial, por ejemplo: 1, 2, 3, 4, 5. En ese caso, el árbol pierde su forma balanceada y se convierte casi en una lista enlazada. Esto hace que las búsquedas ya no sean eficientes, porque en lugar de tener complejidad O(log n), pueden llegar a ser O(n).

### Árboles AVL

Los Árboles AVL son una versión mejorada de los Árboles Binarios de Búsqueda. Su característica principal es que se mantienen balanceados automáticamente para evitar que se deformen.

Para saber si un árbol está balanceado se utiliza el factor de balance, que se obtiene restando la altura del subárbol derecho a la altura del subárbol izquierdo.

Factor=Altura
izquierda
	​

−Altura
derecha
	​


Si el resultado es -1, 0 o 1, el árbol se considera balanceado. Cuando el factor supera esos valores, el árbol realiza rotaciones para reorganizar los nodos y recuperar el equilibrio.

Gracias a este mecanismo, las operaciones de búsqueda, inserción y eliminación mantienen una complejidad de O(log n), lo que significa que siguen siendo rápidas incluso cuando la cantidad de datos crece mucho.




Un árbol AVL es un árbol binario de búsqueda auto-balanceado o sea que se ajusta automáticamente cuando se insertan o eliminan nodos, para evitar que quede muy inclinado hacia un lado.

El balance se mide con el factor de balanceo:

Gracias a este balanceo, las operaciones principales como búsqueda, inserción y eliminación se mantienen en O(log n), porque la altura del árbol siempre se conserva controlada.

## 2. Fundamentos de Web APIs

### ¿Qué es una API?

Una API es un conjunto de reglas que permite que dos aplicaciones se comuniquen entre sí. En una Web API, esa comunicación normalmente ocurre por medio del protocolo HTTP.

En el modelo cliente-servidor, el cliente es quien solicita información o envía datos, por ejemplo una aplicación web, Postman o un navegador. El servidor recibe esa petición, la procesa y devuelve una respuesta.

El proceso sería así:

1. El cliente envía una Request HTTP.
2. El servidor recibe la petición.
3. El servidor procesa lo solicitado.
4. El servidor responde con una Response HTTP.

Por ejemplo, si el cliente pide una lista de nodos, el servidor puede responder con un JSON que contiene esos datos.

### Verbos HTTP

#### GET

GET se utiliza para recuperar información del servidor. No debería modificar datos.

Ejemplo:

GET /api/nodos

Este endpoint puede devolver todos los nodos registrados.

GET se puede ejecutar muchas veces y el resultado no cambia los datos del servidor (idempotente).

#### POST

POST se utiliza para crear nuevos recursos en el servidor.

Ejemplo:

POST /api/nodos

Con este verbo se puede enviar un nuevo nodo en formato JSON para guardarlo en la colección.

POST no es idempotente, porque si se ejecuta varias veces con los mismos datos, podría crear varios registros repetidos.