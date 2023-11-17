Instituto Tecnológico de Costa Rica

Algoritmos y Estructuras de datos I

Estudiantes:

Joseph Piedra Montero - 2023047830

Ignacio Astúa Rodríguez

Jéssica Jiménez Ureña - 2023074492

Adrián Castro Robles - 2022058040

Profesor: Leonardo Araya Martinez.

Carpooling


# Proyecto 3: Carpooling



# Documentación

## a. Descripción del problema:

Se debe realizar una aplicación para dispositivos móviles que incentive el uso del servicio Carpooling entre los empleados y evitar la aglomeración de vehículos en la empresa debido al poco espacio de parqueo en su sede central.
La solución planteada deberá incluir una aplicación denominada "Employee App" dirigida a aquellos empleados que no disponen de vehículo, así como otra aplicación denominada "DriverApp" orientada a aquellos empleados que sí poseen vehículo. Por su parte, el "CarpoolingServer" se encargará de gestionar la lógica integral del sistema.

## b. Descripción de las estructuras de datos desarrolladas:

* Graph (Grafo): Se utiliza una estructura de grafo para representar el mapa del prototipo, donde cada destino es un nodo y las vías de comunicación entre ellos son aristas. Cada nodo del grafo almacena la información sobre su posición en el mapa y las aristas contienen la información de la distancia entre los destinos. Puede ser implementado como una matriz de adyacencia, donde cada nodo representa un destino y las aristas representan las conexiones entre destinos.
* Node (Nodo): Representa un destino en el mapa y contiene información sobre su posición y las vías de comunicación con otros destinos.
* User (Usuario): Representa a un usuario en el sistema, ya sea un empleado o un conductor. Contiene información como el identificador de empleado, ubicación y lista de amigos. Se implementa en una estructura que contiene campos para cada uno de los atributos mencionados.
* Mapa: El mapa es una representación del entorno de la empresa, con nodos que representan destinos y aristas que indican las vías de comunicación. Se basa  en la estructura de grafo mencionada anteriormente.
* Viaje: Almacena la información relacionada con un viaje específico, como el conductor, los pasajeros, la ruta, la cantidad de espacios disponibles en el vehículo, etc. Se implementa en una estructura que contiene campos para cada elemento relevante del viaje

## c. Descripción de los algoritmos desarrollados:

* Dijkstra para calcular la ruta más corta: Se utiliza el algoritmo de Dijkstra para encontrar la ruta más corta entre dos nodos en el grafo, considerando las distancias entre destinos. El resultado es una lista de nodos que forman la ruta más corta.
* Insertion Sort para el Top 5 de conductores: Se utiliza el algoritmo de ordenamiento Insertion Sort para ordenar la lista de conductores según la cantidad de viajes realizados. El resultado es una lista de los 5 conductores con más viajes, ordenados de mayor a menor.
* Algoritmo para Gestión de Rutas de Carpooling: Determinar la mejor ruta para el conductor, ya sea con o sin desvíos. Se utiliza Dijkstra para calcular la ruta más corta sin desvíos o se adapta Dijkstra para considerar la recogida de amigos seleccionados por el conductor.
* Algoritmo para Calcular ETA: Calcular el tiempo estimado para llegar a la empresa desde la ubicación actual del conductor. Se puede utiliza la velocidad promedio del conductor y la distancia total de la ruta para estimar el tiempo de llegada
