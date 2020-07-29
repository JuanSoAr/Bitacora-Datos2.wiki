* Clase magistral sobre el manejo de memoria de los programas ==> "Programador"

***

## Manejo de memoria de los programas:

* La mejor estructura de datos no funciona sin una buena gestión de memoria.

## Memory Layout :
 
Existe en todo programa y define como esta diseñada la memoria de mi programa

<p align="center">
<img src="https://res.cloudinary.com/dfnxcoxdc/image/upload/v1582606722/Memory_Layout_tz0lno.jpg" width="200"/>
</p>

* Existe solo una copia de todos los programas de ejecución 
* EL Stak y el Heap crecen en dirección contraria y estas no deben cruzarse

## Stack:

* LIFO
* Se maneja solo
* Transparente con el programador
* Cada llamada a una funcion entra en un nuevo Stack frame
* Stack Frame ===>Tamaño bien conocido 

## Heap

* El programador actúa directamente con el Heap  
* Asigna tamaño en memoria
* Libera tamaño en memoria
* Cambia tamaño en memoria

## ¿Como interactuar con el Heap?

Por medio de:
(Malloc, Calloc, Realloc, Free)

## ¿Cuando usar Stack?

* Tipos bien conocidos 
* Variables que no crecen dinamicamente 
* No necesita persistencia de datos

## ¿Cuando usar Heap?

* Grandes Bloques de memoria
* Variables Globales
* Estructuras que crecen con el tiempo 

## Ventajas y desventajas del Stack

### Ventatajas:
* Eficiencia 
* Menor rango de error 
* Espacio en memoria temporal 

### Desvantajas:
* Poco tiempo de vidaa
* Comunicacion con el programado restrigida 

## Ventajas y desventajas del Heap

### Ventatajas:
* El programador tiene control en la  memoria
* El tiempo de vida de las variables es difinida por el programador

### Desvantajas:
* Mas trabajo para el programador
* Aumenta el error 

> Se hizo una introducción a punteros la cual aparecerá en la proxima fecha por cuestion de orden al estudiar 

