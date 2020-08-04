Pathfinding (A*):
Tiene cierto nivel de precision no es la mejor respuesta pero encuntra una de las mejores,es rapido en ejecusio y confiable utilizado en juegos
### Pasos de los algoritmos:
   - Agregar el punto de inicio a una lista abierta de elementos
   - Chequear los cuadrados en los que se puede caminar, agregar los cuadrados a la lista abierta y guardar el punto de inicio como padre de esos cuadrados
   - Quitar el punto de inicio de la lista abierta y meterlo a la lista cerrada
   - Escoger un cuadrado adyacente de la lista abierta y repetir

Lista cerrada => Nodos ya escogidos

Lista abierta => Nodos por escoger 

F = G + H, Formula para escoger nodos

G: Costo estimado para moverse del punto inicial a un cuadrado dado en la cuadrícula

Movimiento horizontal o vertical vale 10 y el diagonal 14

H: Costo estimado para moverse de un cuadrado dado hasta su destino final

- Soluciones a ejercicios Pathfinding (A*)
