## CÓDIGO: Ejemplo del uso de la Programación Reactiva

![image](https://github.com/Williamedina1/Trabajo-de-consulta-2/assets/116178988/18a9aa0d-985f-4fd1-9944-943fb1142e19)


### Definición de Listas:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-2/assets/116178988/aee5b336-2c7b-4a72-b4a1-856cfa580d90)

**Se definen dos listas, una de frutas y otra de verduras, que representan los datos que se procesarán de manera reactiva.**

### Observable 1 y 2:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-2/assets/116178988/c07bb374-94f4-41cc-ac36-49d5cc87c730)

**Se utilizan Observables para emitir elementos de las listas de frutas y verduras.**
* **_fromIterable_ convierte la lista en un flujo de elementos.**
* **_concatMap_ toma cada elemento y, a través de Observable.just(item).delay(...), emite ese elemento con un retraso de 1 segundo.**
* **_subscribe_ imprime cada elemento del flujo en la consola.**

### Observable 3 (Combinación):

![image](https://github.com/Williamedina1/Trabajo-de-consulta-2/assets/116178988/c8154651-fa0e-49e6-9c88-7c9058777a04)

**Se crean dos Observables (ObsFrutas y ObsVegetales) que emiten elementos de las listas de frutas y verduras con un retraso de 1 segundo.**
* **_Observable.zip_ combina elementos de ambos Observables y utiliza una función lambda para crear un nuevo elemento a partir de las frutas y verduras combinadas.**
* **_.subscribe_ imprime el resultado de la combinación en la consola.**


### Esperar a que los flujos se completen:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-2/assets/116178988/9eb55856-32d7-48a8-ac35-9be79b91a276)

**Se incluye una pausa para garantizar que haya suficiente tiempo para que los flujos se ejecuten y se completen.**