# Perfilamiento Dispositivo 1
- Dispositivo: LG K8 LTE
- Version de Android: 6.0 Marshmallow

Se realizo el perfilamiento de la aplicacion Vinilos en el dispositivo y se obtuvieron los siguientes resultados:

Uso de CPU:
- Archivo generado al momento de realizar el perfilamiento, se debe importar en la seccion de Profiler de Android Studio para ver los resultados.
- Dirigirse a la seccion del "profiler" y dar clic en el incono de "+", luego seleccionar "Load from file..." y escoger el archivo.
- Resultados: En el archivo puede verse como algunas partes de la aplicacion son ejecutadas en el hilo principal y como las llamadas a la API son ejecutadas en hilos separados al revisar que en los hilos de ejecucion se encuentra el componente de Android "NetworkDispatcher", por lo que podemos ver que el hilo principal no se esta encargando de realizar estos procesos adicionales que pueden tardar mas tiempo.
- https://uniandes-my.sharepoint.com/:u:/g/personal/bs_hernandezb1_uniandes_edu_co/EX8R5-dRE3hDpX9xvtqB9l0BnyyAYOKOqurpvsTntLgoGQ?e=NMYGU9

Uso de RAM:
- Archivo generado al momento de realizar el perfilamiento, se debe importar en la seccion de Profiler de Android Studio para ver los resultados.
- Dirigirse a la seccion del "profiler" y dar clic en el incono de "+", luego seleccionar "Load from file..." y escoger el archivo.
- https://uniandes-my.sharepoint.com/:u:/g/personal/bs_hernandezb1_uniandes_edu_co/EQXf77yQ5I1Oqse3pkvzslsB4MVTY-wU4tDAhwEUv-ONjQ?e=jrYJdh
- Resultados: Se puede observar en la grafica que la memoria va aumentado uniformemente para cada uno de los aspectos hasta que termina de estabilizarce luego de realizar las pruebas de la aplicacion, los puntos de color rosado encima de la grafica representan interacciones con la aplicacion, podemos ver que al comenzar a ejecutar la aplicacion estos puntos causaron algunos picos de memoria, sin embargo, los ultimos puntos se mantuvieron estables sin muchos cambios.
- Grafica:

![image (3)](https://user-images.githubusercontent.com/98659712/202961016-565f1768-bfb4-4605-8c58-56b716df0bc0.png)


Este dispositivo tenia una version muy antigua que no permitia hacer seguimiento a la bateria y al trafico de red del dispositivo desde el profiler de Android Studio. Por lo tanto no se pudo visualizar los resultados del perfilamiento en este dispositivo para estas dos categorias.

# Perfilamiento Dispositivo 2
- Dispositivo: Moto g(8) power
- Version de Android: 11.0

Se realizo el perfilamiento de la aplicacion Vinilos en el dispositivo y se obtuvieron las siguientes evidencias:

Uso de CPU:
- Archivo generado al momento de realizar el perfilamiento, se debe importar en la seccion de Profiler de Android Studio para ver los resultados.
- Dirigirse a la seccion del "profiler" y dar clic en el incono de "+", luego seleccionar "Load from file..." y escoger el archivo.
- Resultados: Aqui tambien puede verse como algunas partes de la aplicacion son ejecutadas en el hilo principal y como las llamadas a la API son ejecutadas en hilos separados al revisar que en los hilos de ejecucion se encuentra el componente de Android "NetworkDispatcher", por lo que podemos ver que el hilo principal no se esta encargando de realizar estos procesos adicionales que pueden tardar mas tiempo.
- https://uniandes-my.sharepoint.com/:u:/g/personal/bs_hernandezb1_uniandes_edu_co/ESS8Qmrw9dZOgxebP2v5G4gBMUpM5lueSKA1GHPBbjZgrw?e=yRMD7S

Uso de RAM:
- Archivo generado al momento de realizar el perfilamiento, se debe importar en la seccion de Profiler de Android Studio para ver los resultados.
- Dirigirse a la seccion del "profiler" y dar clic en el incono de "+", luego seleccionar "Load from file..." y escoger el archivo.
- https://uniandes-my.sharepoint.com/:u:/g/personal/bs_hernandezb1_uniandes_edu_co/EWhkwtf6hUlIrRYJXQ6B220BKqkaU_w2zvqS8C5Mde_2tA?e=J11iso
- Resultados: Se puede observar en la grafica que la memoria va aumentado uniformemente para cada uno de los aspectos hasta que termina de estabilizarce luego de realizar las pruebas de la aplicacion, los puntos de color rosado encima de la grafica representan interacciones con la aplicacion, podemos ver que al comenzar a ejecutar la aplicacion estos puntos causaron algunos picos de memoria, sin embargo, los ultimos puntos se mantuvieron estables sin muchos cambios, debe tenerse en cuenta que los picos de memoria pueden verse mas grandes ya que el zoom en la grafica tenia un porcentaje considerable, tambien podemos notar que en este segundo dispositivo la aplicacion usa mas memoria RAM de la que usaba en el primer dispositivo, aunque su comportamiento es muy parecido.
- Grafica:

![image (4)](https://user-images.githubusercontent.com/98659712/202961301-150f3630-6a28-4c82-ab32-a3304b0c538e.png)

Uso de Energia:
- Resultados: Podemos observar que la primera vez que se incia la aplicacion la energia que esta consume tiene algunos picos grandes que suben al umbral de llegar al consumo medio de energia, sin embargo si observamos las partes finales de la grafica podemos ver que el consumo se estabiliza y se mantiene en el nivel bajo, lo que significa que el mayor gasto de energia al menos en este dispositivo se realiza cuando la aplicacion comienza a ejecutarse por primera vez.
- Grafica:

![image (5)](https://user-images.githubusercontent.com/98659712/202961439-f130e9ae-68bf-4729-bf75-fef33c026404.png)

Trafico de Red:
- Resultados: Podemos observar segun la grafica un gran pico de trafico al incio de las pruebas, y luego a medida que avanzamos en la prueba podemos ver otros picos de trafico mas pequeños casi identicos, con esto podemos observar y concluir que las solicitudes mas pesadas de realizar son las solicitudes que se ejeuctan al comenzar la aplicacion, estas serian las solicitudes de los albumes, ya que hay varias y ademas tambien se deben cargar imagenes para cada uno de los items de la lista, los otros dos picos mas pequeños de trafico corresponden a la lista de los artistas y los coleccionistas respectivamente, ya que esta parte de la aplicacion tiene muchos menos datos que mostrar, o los datos son mucho mas simples y no contienen tanta informacion.
- Grafica:

![image (6)](https://user-images.githubusercontent.com/98659712/202961499-0f41006e-3ff0-494c-ae0b-831b755abca7.png)

# Perfilamiento Dispositivo 3
- Dispositivo: Pixel 3a
- Version de Android: 6.0 Marshmallow

![image](https://user-images.githubusercontent.com/78182716/202963875-8de92e3d-7fae-4496-8293-efe613387aea.png)

Se observa un alto consumo de memoria cuando se es consultado un detalle de álbum, la aplicación muestra la acción del garaje colector principalmente en estas acciones pero la aplicación funciona de manera adecuada.

![image](https://user-images.githubusercontent.com/78182716/202964071-348128d3-c600-4d66-840b-8e14aa3efca1.png)

De la misma manera el consumo de CPU se lleva a cabo principalmente cuando se ejecuta una acción sobre la actividad main y su fragmento detalle de álbum.
Los hilos usados por la aplicación son calculados en 40 cuando la aplicación es lanzada y se incrementan a 42 cuando ese hace uso de `Glide` para pintar las imágenes de las portadas de los álbumes en la vista de lista. Cuando se genera un evento de clic sobre un item de álbum y se apertura la vista d detalle un hilo mas es usado y se mantiene de esa manera. Los resultados se ven tanto el la figura anterior como en la siguiente. .

![image](https://user-images.githubusercontent.com/78182716/202964296-a3ce9454-f82e-4abf-84fc-0b8621efcb5c.png)

A nivel de energía la aplicación se considera tiene un consumo bajo como sede verse en la figura a continuación.

![image](https://user-images.githubusercontent.com/78182716/202964606-687f2c05-b2e6-41bf-91c7-0e188d650ab5.png)



