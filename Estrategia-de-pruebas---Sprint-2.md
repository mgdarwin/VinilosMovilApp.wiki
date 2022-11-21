## 1 - Documento de estrategia de pruebas para VinilosMovilApp
Link al documento **[aqui](https://uniandes-my.sharepoint.com/:b:/g/personal/d_moreno11_uniandes_edu_co/EZHqDrG5n35PtdvEYC4OI20BuQwqasT8er53HRB7gg8w5g?e=QLerzo)**

## 2 - Detalle del código usado en Android Studio con Espresso para realizar la pruebas E2E de las HU003, HU004 y HU005
Se han creado un total de 8 test E2E para las 5 historias de usuario desarrolladas hasta el fin del sprint 2.

Para la **HU003** que lista los artistas se prueba que el icono que condice a este fragmento opere y que liste por medio de un recycler view al menos un ID de artista. El código se muestra enseguida.

![image](https://user-images.githubusercontent.com/78182716/202923305-b74321be-c629-4917-85c1-2104cd6bfb1a.png)

Para la **HU004** que muestra el detalle de un artista se prueba que efectivamente se navegue a este fragmento habiendo seleccionado un item en el listado, adquiriendo el id del item del recycler view, luego se valida que efectivamente se ingrese al detalle del artista validando su titulo i ID. Parte del código se muestra en la siguiente figura, las pruebas se encuentran en los archivos _java/com/example/vinilosmovilapp/testE2E_hu004_nav.java_ y _java/com/example/vinilosmovilapp/testE2E_hu004_tittle.java_.

![image](https://user-images.githubusercontent.com/78182716/202923669-89d2965d-d4c9-485d-9f84-acfd9d3410dc.png)

Para la **HU005** se prueba que la navegación sea correcta y que el recyler view sea alimentado correctamente, un parcial del código se muestra enseguida, el código puede detallarse en _java/com/example/vinilosmovilapp/testE2E_hu005_nav.java_ y _java/com/example/vinilosmovilapp/testE2E_hu005_tittle.java_.

![image](https://user-images.githubusercontent.com/78182716/202924272-fd6f3bb8-19be-4e12-8f40-8ce9eeffe3e3.png)

## 3 - Resultado y analisis
Se han ejecutado las pruebas y son satisfactorias según los assert planteados, en algunos test la prueba HU003_nav, es un tema de tiempos que se ha ajustado lo mas fino posible. cuando dicha prueba es corrida sola funciona sin inconveniente.

![image](https://user-images.githubusercontent.com/78182716/202924411-bbc51f67-f3a2-4ebb-a890-2cc1e8d7106a.png)

Aqui el resultado corriendo solo el test _java/com/example/vinilosmovilapp/testE2E_hu003_nav.java_.

![image](https://user-images.githubusercontent.com/78182716/202924902-33b68475-cc00-4737-b474-bebb945e5b75.png)

Se evidencia que la temporizacion es un factor clave para el éxito de las pruebas, fue bastante a prueba y error ajustar los valores de delay en las pruebas, ya que depende mucho de otros factores que los recursos sean "pintados", como retardos de red, cantidad de items cargados en el recycler view etc. por lo demás los resultados han sido enriquecedores y el proceso de pruebas cada vez mas se interioriza y se aplica de manera fluida en el desarrollo.
 
 



