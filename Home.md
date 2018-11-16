Welcome to the ThreatDetector wiki!

## How to build

Use the provided Ant file to build with a simple "_ant build_"

## TODO 

| Task                                                           | Explicacion                                                                                                                      | Usuario |
|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|---------|
| Instalación de la base de datos                                | Documentar e instalar la base de datos NoSQL                                                                                     |         |
| Conectores Base                                                | Crear Clases o buscar ORM para realizar queries a la base                                                                        |         |
| Diseñar Esqueba DB                                             | Diseñar esquema de tablas para almacenamiento y consulta de datos                                                                |         |
| Búsqueda de Data Sets                                          | Búsqueda de data sets para detección de  spam, no spam                                                                           |         |
|  Entrenemiento de modelos  (trainning data)                    |  Entrenar modelos y luego hacer pruebas de eficiencia del modelo  (Buscar el mejor posible)                                      |         |
|  Distribuir carga de análisis a los nodos,   Manejo de request | Manejo de mensajes a otros nodos, lo anterior utilizando el api principal y un endpoint                                          |         |
| Análisis de mensajes de los nodos                              |  Cantidad limitada de nodos para poder procesar multiples mensajes  (encargado de montar algunas máquinas virtual con los nodos) |         |
| Cliente de ataques                                             |  Crear múltiples ataques dirigidos a un endpoint con múltiple contenido   (diferentes protocolos, diferentes parámetros)         |         |


## Índice de cosas

* [Eventos](https://github.com/josanuz/ThreatDetector/wiki/Esquema-de-Eventos)
* [Contenido del mensaje](https://github.com/josanuz/ThreatDetector/wiki/Contenido-del-mensaje)
* [Couchdb Installation](https://github.com/josanuz/ThreatDetector/wiki/Configuracion-Base-Datos)