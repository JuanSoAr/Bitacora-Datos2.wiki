* Presentaciones sobre lectura sistemas operativos modernos capitulo 3.

  1. Abstracción de memoria
  2. Bloque de direcciones
  3. Memoria Virtual 


* Apoyo del profesor después de cada presentación 

***
# Gestión de memoria:

## Sistemas operativos:
La gestión de la memoria es trabajo de sistema operativo 
Sistemas operativos ===> Software ===> Por encima del hardware
Provee un Api:
1. Interfaz ==> Abstraer recursos de la maquina 
2. Gestiona de procesos 
3. Gestiona de almacenamiento secundarios
4. Gestiona ipout/outpout 

## Formas de gestionar la memoria:
La multiprogramación ha ido cambiando la manera en la que se gestiona la memoria.
Antes la memoria no necesitaba ser gestionada porque las computadoras solo realizaban una tarea a la vez.

## Sin separación de memoria:
El mayor problema de este enfoque es el hecho de que un programa puede llegar a caer encima del sistema operativo.

Esto se soluciona con el **Static relocation** que cosiste en que en el momento donde se carga un programa se suma
la dirrecion donde esta el programa se le suma la dirrecion de inicio de este.

## Bloques de memoria:
Cada programa maneja sus propias direcciones y recalcula la dirección de memoria:

*  **Base :** Inicio del programa

*  **Limite :** Tamaño de este - cantidad de instrucciones 

*  **Dinamic relocation :** Suma el registro base dependiendo de la demanda, lo cual lo hace mas eficiente 

*  Se da inicio de la multiprogramacion 

## Memoria Virtual:

* Funciona en el momento que se quiere correr programas que tienen mayor tamaño que mi memoria física.

* No todo el programa se encentra en memoria

* El MMu convierte las direcciones virtuales en físicas






 