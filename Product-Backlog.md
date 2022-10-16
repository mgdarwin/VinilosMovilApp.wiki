# Proyecto VinilosMovilApp
A continuación se relaciona el product Backlog para el proyecto **VinilosMovilApp** que tiene como objetivo brindar una aplicación para compartir recursos discográficos de manera sencilla con usuarios que poseen gustos similares.
## Táctica de calculo de puntos de historia de usuario (HU) 
Para la estimación del tamaño de las historias de usuario se utiliza la asignación de "**Puntos de historia de usuario**" a cada HU y para su calculo se hace uso de la técnica de "**Planning Poker**" tomada de Xtreme Programming, para esto se hacen los siguientes pasos.
- Se escoge en consenso una HU que posea una dificultad intermedia la cual servirá como la **HU pivote** a la cual se le asigna 5 puntos de HU tomado de la serie de Fibonacci (1, 3, 5, 8 o 13) siendo 13 la dificultad máxima para una HU. 
- Para cada HU del PBL se hace una ronda de calificación en la cual cada integrante del equipo de desarrollo da una puntuación y luego en consenso se selecciona el puntaje más común. 
- El paso anterior es repetido hasta finalizar con cada HU proyectada en el PBL.

El resultado de esta planeación se puede ver en el siguiente [video](https://uniandes-my.sharepoint.com/:v:/g/personal/d_moreno11_uniandes_edu_co/EZYvafpwrX9Jnj0U32Sm3HsB3edKlV2tmSJqamKIdKLtKw?e=LEmScM) y en el siguiente cuadro donde en la columna 7 se han registrado los puntos de HU de cada historia.
Finalmente, cada HU posee un **detalle** que puede observarse dando click sobre el identificador de cada HU, en el detalle se describen los **criterios de aceptación** y las **subtareas** de cada una de ellas, cada subtarea posee su relación a un **issue** (ver [issues](https://github.com/mgdarwin/VinilosMovilApp/issues) ) dentro del proyecto, igualmente puede accederse desde allí por medio del link dispuesto en cada subtarea.
## Product Backlog


|#|Identificador HU|Nombre HU|Descripción|Responsable|Revisión|PHU|#ITERACIÓN|
|---|---|---|---|---|---|---|---|
|1|[HU001](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu001)|Consultar catalogo de álbumes|**Como** usuario visitante **quiero** navegar el catalogo de los álbumes **para** escoger los que mas me interesan |@brayan-hernandez / @veiko-quiroz|@ricardo-arango / @darwin-moreno| - 3 - | 1 |
|2|[HU002](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu002)|Consultar la información detallada de un álbum|**Como** usuario visitante **quiero** ver el detalle de un álbum **para** ampliar la información sobre este y conocer sus detalles y canciones que lo componen |@ricardo-arango / @darwin-moreno|@brayan-hernandez / @veiko-quiroz| - 5 - | 1 |
|3|[HU003](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu003)|Consultar listado de artistas|**Como** usuario visitante **quiero** ver el listado de artistas **para** seleccionar los que mas me interesen|@ricardo-arango|@darwin-moreno| - 3 - | 2 |
|4|[HU004](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu004)|Consultar la información detallada de un artista|**Como** usuario visitante **quiero** ver el detalle de un artista **para** ampliar la información sobre él |@brayan-hernandez / @veiko-quiroz|@ricardo-arango / @darwin-moreno| - 3 - | 2 |
|5|[HU005](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu005)|Consultar listado de coleccionistas|**Como** usuario visitante **quiero** ver el listado de coleccionistas **para** escoger el que mas me interese|@darwin-moreno|@brayan-hernandez| - 3 - | 2 |
|6|[HU006](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu006)|Consultar la información detallada de coleccionista|**Como** usuario visitante **quiero** ver el detalle de un coleccionista para conocer sus gustos musicales|@brayan-hernandez|@ricardo-arango| - 5 - | 3 |
|7|[HU007](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu007)|Crear un álbum|**Como** coleccionista **quiero** agregar un álbum al listado **para** que sea consultado por los demás usuarios de la aplicación|@veiko-quiroz|@darwin-moreno| - 5 - | 3 |
|8|[HU008](https://github.com/mgdarwin/VinilosMovilApp/wiki/hu008)|Asociar tracks con un álbum|**Como** coleccionista **quiero** agregar tracks a un álbum **para** actualizar el catálogo |@ricardo-arango / @darwin-moreno|@brayan-hernandez| - 8 - | 3 |
