### Operadores

Los operadores son herramientas esenciales en la programación reactiva y son utilizados para manipular flujos de datos observables.

### map:

Transforma cada elemento emitido por un observable aplicando una función a ese elemento.

**Ejemplo:** Transformar números a sus cuadrados.

### filter:

Filtra los elementos emitidos por un observable según una condición específica.

**Ejemplo:** Filtrar números mayores a cierto valor.

### merge:

Combina varios observables en uno solo, emitiendo eventos de todos ellos.

**Ejemplo:** Combinar flujos de datos de diferentes fuentes.

### combineLatest:

Combina los eventos más recientes de varios observables en un nuevo evento.

**Ejemplo:** Combinar los últimos valores emitidos por dos observables.

### switchMap:

Mapea cada evento a un nuevo observable y cambia al nuevo observable, desechando eventos no completados del observable anterior.

**Ejemplo:** Cambiar a un nuevo observable cuando ocurre cierto evento.

### debounceTime:

Retarda la emisión de eventos, permitiendo solo que se emita un evento después de un período de tiempo específico sin eventos adicionales.

**Ejemplo:** Evitar la emisión de eventos rápidos y capturar solo el último.

### scan:

Acumula valores emitidos por un observable aplicando una función acumuladora.

**Ejemplo:** Calcular la suma acumulativa de los valores emitidos.

### take:

Toma un número específico de elementos emitidos por un observable y luego completa el observable.

**Ejemplo:** Tomar los primeros n elementos de un flujo de datos.