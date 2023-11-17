***
Instituto Tecnológico de Costa Rica

Algoritmos y Estructuras de datos I

Estudiantes:

Joseph Piedra Montero - 2023047830

Ignacio Astúa Rodríguez

Jéssica Jiménez Ureña - 2023074492

Adrián Castro Robles - 2022058040

Profesor: 

Leonardo Araya Martinez.

Proyecto #3 _Carpooling_

***

# Proyecto 3: _Carpooling_


## a. Descripción del problema:

Una empresa ha decidido implementar un sistema para contribuir con la solución del problema de disponibilidad de espacios de parqueo en su sede central. Para esto ha iniciado un proyecto que consiste en una aplicación mobile que tiene por fin motivar el _Carpooling_ entre sus empleados y disminuir la cantidad de vehículos en el recinto.

Esta aplicación debe permitir que los empleados que cuentan con un vehículo para trasladarse a la empresa indiquen si cuentan con espacios disponibles y que los empleados que requieren transporte registren su requerimiento. Con base en esta información, el sistema debe seleccionar dos opciones:

1. La aplicación determina cuales empleados estarán en la ruta para que el empleado-conductor los pueda recoger
2. El conductor selecciona los pasajeros que trasladará con base en la información que tiene registrada. El sistema calcula la mejor ruta para pasar por los empleados y llegar a la empresa.

Como parte del proyecto la empresa ha solicitado la implementación de un prototipo que simule el funcionamiento de la aplicación. Lo anterior tiene por fin validar con los empleados aspectos de usabilidad de la versión final del producto.

Este prototipo estará compuesto por los siguientes elementos:

* EmployeeApp: Aplicación mobile para uso de los empleados sin vehículo.

* DriverApp: Aplicación mobile que usan los empleados que tienen vehículos.

* CarpoolingServer: Encargado de gestionar toda la lógica del sistema.


## b. Descripción de las estructuras de datos desarrolladas:

* _Graph_ (Grafo): Se utiliza una estructura de grafo para representar el mapa del prototipo, donde cada destino es un nodo y las vías de comunicación entre ellos son aristas. Cada nodo del grafo almacena la información sobre su posición en el mapa y las aristas contienen la información de la distancia entre los destinos. Implementando como una matriz de adyacencia, donde cada nodo representa un destino y las aristas representan las conexiones entre destinos.
* _Node_ (Nodo): Representa un destino en el mapa y contiene información sobre su posición y las vías de comunicación con otros destinos.
* _User_ (Usuario): Representa a un usuario en el sistema, ya sea un empleado o un conductor. Contiene información como el identificador de empleado, ubicación y lista de amigos. Se implementa en una estructura que contiene campos para cada uno de los atributos mencionados.
* Mapa: El mapa es una representación del entorno de la empresa, con nodos que representan destinos y aristas que indican las vías de comunicación. Se basa  en la estructura de grafo mencionada anteriormente.
* Viaje: Almacena la información relacionada con un viaje específico, como el conductor, los pasajeros, la ruta, la cantidad de espacios disponibles en el vehículo, etc. Se implementa en una estructura que contiene campos para cada elemento relevante del viaje

## c. Descripción de los algoritmos desarrollados:

* Dijkstra para calcular la ruta más corta: Se utiliza el algoritmo de Dijkstra para encontrar la ruta más corta entre dos nodos en el grafo, considerando las distancias entre destinos. El resultado es una lista de nodos que forman la ruta más corta.
* Insertion Sort para el Top 5 de conductores: Se utiliza el algoritmo de ordenamiento Insertion Sort para ordenar la lista de conductores según la cantidad de viajes realizados. El resultado es una lista de los 5 conductores con más viajes, ordenados de mayor a menor.
* Algoritmo para Gestión de Rutas de _Carpooling_: Determinar la mejor ruta para el conductor, ya sea con o sin desvíos. Se utiliza Dijkstra para calcular la ruta más corta sin desvíos o se adapta Dijkstra para considerar la recogida de amigos seleccionados por el conductor.
* Algoritmo para Calcular ETA: Calcular el tiempo estimado para llegar a la empresa desde la ubicación actual del conductor. Se puede utiliza la velocidad promedio del conductor y la distancia total de la ruta para estimar el tiempo de llegada
