## Nueva Escala de Story Points
Para la estimación se utilizó una escala basada en Fibonacci (1-8), donde 1 es complejidad mínima y 8 es máxima
‎ ‎ ‎ 
*  1 - 2 pts‎ ‎ ---> ‎ Tareas visuales o cambios de lógica menores
*  3 - 5 pts‎ ‎ ---> ‎ Lógica de cálculo o manejo de archivos
*  8 pts ‎ ‎ ‎ ‎ ‎ ---> ‎ Algoritmos complejos o integraciones de backend pesadas


Se decidió mantener la misma escala de Story Points utilizada en el Hito 2. Esta decisión se tomó porque la escala original siguió siendo útil para diferenciar adecuadamente entre tareas simples, tareas de complejidad media y funcionalidades de mayor dificultad técnica.

***

## Historias de Usuario

### HU 1: Sugerencia condiciones óptimas _[Implementada]_
La estimación inicial fue precisa, ya que se consideró una complejidad en base a la lógica de cálculo, la que finalmente fue implementada exitosamente. La funcionalidad quedó resuelta principalmente mediante una validación matemática que compara la cuota calculada con el 25% del sueldo ingresado por el usuario, mostrando luego un mensaje en la interfaz. Debido a esto, la estimación original resultó correcta respecto al trabajo real, ya que no se requirió una lógica avanzada de recomendación automática ni un algoritmo más complejo de búsqueda de condiciones óptimas.

### HU 2: Captura digital de documentos _[Implementada]_
La estimación inicial sí fue adecuada, ya que la implementación implicó un mayor nivel de complejidad técnica. Esta HU requirió manejo de archivos, procesamiento mediante OCR, extracción de texto desde documentos, validación de formatos y búsqueda de datos relevantes como RUT y sueldo líquido. Por lo tanto, el esfuerzo realizado fue coherente con una estimación alta, debido a la integración de procesamiento de archivos y lógica backend más compleja.

### HU 3: Validación y completado manual de datos faltantes
* Estimación: 3 pts
* Se mantiene la  estimacion
* Justificación: Dado a que no es un simple cambio visual, y requiere logica, manejar estados vinculados a lo extraido por el OCR, sin ser de una alta complejidad de implementar, se decidio por mantener los 3 puntos. 

### HU 4: Generación de carpeta digital
* Estimación: 5pts
* Alza de estimacion
* Justificación: El motivo del incremento de estimacion, es el segundo criterio de aceptacion, el cual incluye comprimir y empaquetar multiples archivos guardados en el backend y la base de datos, lo que implica una implementacion avanzada de archivos del servidor junto a una compresion en tiempo real, optimizacion de memoria, generacion de descargas y manejo de multiples concurrencias. Todo esto se puede clasificar como un manejo de archivos y calculo complejo, por lo que queda perfecto en la frontera entre complejidad media y alta.


### HU 5: Notificaciones datos faltantes
* Estimación: 2 pts
* Disminuye la estimacion
* Justificación: En hitos anteriores, se sobre estimo la HU pensando en detectar y procesar un error, cuando ya en la HU 2 se encarga de fallar o cargar los documentos. Dado a esto, esta HU solo requiere una reaccion a los resultados, mostrando algun tipo de señal clara que indique advertencia. 
Al ser una tarea altamente visual y vinculada casi que exclusivamente a la interfaz, se disminuye a 2 pts de prioridad
