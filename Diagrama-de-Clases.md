## Diagrama

<img width="940" height="1896" alt="UML (2)" src="https://github.com/user-attachments/assets/649dc8a6-91dc-4c0c-9687-0861f8ca4796" />

## Explicación

La relación entre Persona y GrafoPersonas es de composición, Persona representa un nodo del grafo y GrafoPersonas almacena estos nodos.
GrafoPersonas posee una colección de objetos donde guarda instancias de Persona. Además posee métodos para crear nuevas instancias de Persona, agregarlas al grafo y modificar sus relaciones. Accediendo a los atributos de Persona, GrafoPersonas puede obtener las relaciones entre nodos y realizar cálculos asociados a las distancias entre ellos