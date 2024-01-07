### Patrón Observer

El patrón de diseño Observer permite observar los cambios producidos por un objeto, de esta forma, cada cambio que afecte el estado del objeto observado lanzará una notificación a los observadores; a esto se le conoce como Publicador-Suscriptor.

### Componentes:

* IObservable: Interface que deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar.

* ConcreteObservable: Clase que desea ser observada, esta implementa IObservable y debe implementar sus métodos.

* IObserver: Interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable.

* ConcreteObserver: Clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.