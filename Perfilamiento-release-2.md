## Dispositivo 1
* Dispositivo: Pixel 3a
* API: 33

![image](https://user-images.githubusercontent.com/78182716/202963875-8de92e3d-7fae-4496-8293-efe613387aea.png)

Se observa un alto consumo de memoria cuando se es consultado un detalle de álbum, la aplicación muestra la acción del garaje colector principalmente en estas acciones pero la aplicación funciona de manera adecuada.

![image](https://user-images.githubusercontent.com/78182716/202964071-348128d3-c600-4d66-840b-8e14aa3efca1.png)

De la misma manera el consumo de CPU se lleva a cabo principalmente cuando se ejecuta una acción sobre la actividad main y su fragmento detalle de álbum.
Los hilos usados por la aplicación son calculados en 40 cuando la aplicación es lanzada y se incrementan a 42 cuando ese hace uso de `Glide` para pintar las imágenes de las portadas de los álbumes en la vista de lista. Cuando se genera un evento de clic sobre un item de álbum y se apertura la vista d detalle un hilo mas es usado y se mantiene de esa manera. Los resultados se ven tanto el la figura anterior como en la siguiente. .

![image](https://user-images.githubusercontent.com/78182716/202964296-a3ce9454-f82e-4abf-84fc-0b8621efcb5c.png)

A nivel de energía la aplicación se considera tiene un consumo bajo como sede verse en la figura a continuación.

![image](https://user-images.githubusercontent.com/78182716/202964606-687f2c05-b2e6-41bf-91c7-0e188d650ab5.png)


## Dispositivo 2
* Dispositivo: Pixel 3a
* API: 33
