## Micro optimizaciones sprint 2

A Continuación se relacionan las micro-optimizaciones realizadas en la aplicación.

### 1 - Uso de estructuras amigables con la memoria.

Dentro del componente de `Network` se ha creado una clase para la administración de cache (`cacheManager`) cuya función principal es gestionar el almacenado o lectura de los datos en cache para ser entregados al `repository` respectivo, para dicha labor se ha utilizado e implementado la estructura de datos `hashMap` como se observa en la siguiente imagen para el caso de `albumDetail`.

_**Figura 1 -** Porción de código de la clase `cachemanager` donde se hace uso de la estructura `hashMap`_
![image](https://user-images.githubusercontent.com/78182716/202946476-22babdfd-f867-4c46-a848-8a0059d5eb70.png)


### 2 - Eliminar recursos y código no utilizado.

Haciendo uso de Lint para Android Studio se evidenciaron las siguientes sugerencias de mejora estática para el código.

_**Figura 2 -** Resultado inicial de la inspección estática mediante Lint de Android Studio_
![Resultado Inicial](https://github.com/mgdarwin/ImagenesRecursos/blob/main/Lint-resultado-inicial.png)

De estos resultados la mayoría corresponden a recursos o usados en la aplicación, por tanto se recurre a su depuración como se observan en las siguientes imágenes.

_**Figura 3 -** Depuración de referencias no utilizadas en los layouts_
![](https://github.com/mgdarwin/ImagenesRecursos/blob/main/Lint-warnings_xml_inicial.png)


### 3 - Disminución del tamaño del APK mediante optimización de dependencias.
De igual manera se actualizan las dependencias para optimizar el código y disminuir eventualmente el tamaño del APK.

_**Figura 4 -** Actualización de dependencias en el grádale a nivel de aplicación_
![](https://github.com/mgdarwin/ImagenesRecursos/blob/main/Lint-warnings_dependencias_desactualizadas.png)

### 4 - **Optimizacion en clases**
Se micro optimizaron las clases utilizadas para las pruebas para que cualquier excepción generada durante la ejecución de la prueba se capture y resulte en una prueba fallida.
 
<img width="425" alt="image" src="https://user-images.githubusercontent.com/78182716/202946873-3433b829-539a-4ab6-b76f-8c3ff6e193b7.png">

Para las clases terminadas en tittle se reemplazó la forma como se captura la informacion que va a ser comparada para realizar la validación de la función del detalle de los álbumes, ahora en vez de escribir el título del álbum manualmente en las pruebas, se captura el primer y segundo valor de la lista de álbumes y se ingresa al detalle de cada uno para verificar que el título del álbum en el detalle coincida con el título del álbum que fue seleccionado sin necesidad de escribir el título, probando directamente con la informacion que trae la interfaz.

<img width="425" alt="image" src="https://user-images.githubusercontent.com/78182716/202947045-d9719689-83fd-4b40-b718-6f96072dc39e.png">
