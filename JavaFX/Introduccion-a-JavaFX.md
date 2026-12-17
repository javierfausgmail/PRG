# Introducción a JavaFX

JavaFX es una biblioteca de Java para construir interfaces gráficas. Una aplicación puede abrir ventanas, mostrar información y reaccionar cuando el usuario pulsa un botón o escribe en un campo. Los métodos, las variables y las estructuras de decisión de Java siguen siendo los que ya conoces. JavaFX permite conectarlos a una interfaz. [Guía de OpenJFX](https://openjfx.io/openjfx-docs/)

## 1. De la ventana a cada control

Piensa en un teatro. El escenario es el espacio donde se presenta la obra, y una escena reúne lo que está colocado en él en un momento dado. En JavaFX, los nombres se usan de forma parecida.

- **`Stage`** es la ventana. Tiene título y se puede mostrar, cerrar o redimensionar.
- **`Scene`** contiene la interfaz que se muestra dentro de la ventana.
- **`Node`** es cada pieza de esa interfaz. Un botón, una etiqueta y el contenedor que los agrupa son nodos.
- **Nodo raíz** es el nodo del que cuelgan los demás. Las relaciones de padre e hijo forman el **árbol de la escena**.

En una aplicación de biblioteca, la ventana «Catálogo» puede mostrar un título, una fila de búsqueda y una lista de libros. El campo y el botón son hijos de la fila. La fila, la lista y el título son hijos del contenedor raíz. [Documentación de `Scene`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/Scene.html)

```text
Stage  Ventana «Catálogo»
└── Scene
    └── VBox  Raíz
        ├── Label  Título
        ├── HBox   Fila de búsqueda
        │   ├── TextField  Título o autor
        │   └── Button     Buscar
        └── ListView  Resultados
```

## 2. Controles, distribución y tamaño

Los **controles** son piezas con una función concreta. Un `Label` muestra texto, un `TextField` permite introducir texto de una línea y un `Button` permite lanzar una acción. Una `ListView` muestra una lista de elementos.

Los **contenedores** organizan las piezas, como las bandejas de un cajón. Un `HBox` coloca sus hijos en una fila, un `VBox` los apila en una columna y un `GridPane` permite colocarlos en una cuadrícula. Una fila dentro de una columna permite agrupar unos controles sin perder el orden general de la pantalla. [Documentación de `HBox`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/layout/HBox.html) · [Documentación de `VBox`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/layout/VBox.html) · [Documentación de `GridPane`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/layout/GridPane.html)

- **`spacing`** es el hueco entre hijos consecutivos. Una fila de cuatro botones con `spacing="10"` tiene tres huecos de 10 píxeles. En un `HBox` son horizontales y en un `VBox` son verticales.
- **`padding`** deja un margen interior entre el borde del contenedor y su contenido.
- **`minWidth`, `prefWidth` y `maxWidth`** indican el ancho mínimo, preferido y máximo de un control. El padre le asigna el ancho efectivo según el espacio disponible. En una barra de búsqueda, `HBox.hgrow="ALWAYS"` permite que el campo aproveche el ancho sobrante hasta su máximo y que el botón conserve su ancho preferido.

## 3. FXML, Scene Builder, CSS y el controlador

El **FXML** se parece al plano de una habitación. Indica qué objetos hay, cómo se agrupan y con qué propiedades empiezan. **Scene Builder** es el editor visual de ese plano. Si colocas el botón «Buscar» junto al campo de texto, Scene Builder guarda esa distribución en el FXML. Al ejecutar el programa, `FXMLLoader` lee el archivo y crea los objetos de JavaFX. [Guía de FXML](https://openjfx.io/javadoc/21/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html) · [Scene Builder en IntelliJ](https://www.jetbrains.com/help/idea/opening-fxml-files-in-javafx-scene-builder.html)

El **CSS de JavaFX** se parece a la elección de acabados. Define, por ejemplo, el fondo, el color del texto o los bordes. En un formulario, «Guardar» y «Enviar» pueden compartir la clase `accion-principal` para tener el mismo aspecto. JavaFX usa propiedades como `-fx-background-color` y `-fx-text-fill`. [Referencia de CSS de JavaFX](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/doc-files/cssref.html)

El **controlador** recibe las acciones de la pantalla y actualiza sus controles. En un formulario de inscripción, por ejemplo, `FormularioController` puede leer el nombre, comprobar si está vacío y mostrar un aviso. Estas son las conexiones que se ven en el FXML.

| En FXML | Para qué sirve | Ejemplo |
| --- | --- | --- |
| `fx:id` | Permite identificar un control para usarlo desde el controlador. | `fx:id="nombre"` |
| `onAction` | Asocia la acción de un control a un método. | `onAction="#enviar"` |
| `styleClass` | Indica qué clase visual se aplica al control. | `styleClass="accion-principal"` |

`fx:controller` indica la clase del controlador para toda la vista. En esa clase, `@FXML` permite al cargador acceder a los campos y métodos privados que usa el FXML. [Controladores en la guía de FXML](https://openjfx.io/javadoc/21/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html#controllers)

## 4. Qué pasa cuando pulsas un botón

Un evento funciona como un timbre. Al pulsarlo, suena un aviso y alguien ejecuta la acción correspondiente. En JavaFX, el botón genera un evento de acción y el método que lo atiende se llama **manejador de eventos**. [Eventos y manejadores en FXML](https://openjfx.io/javadoc/21/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html#event_handlers)

1. El usuario pulsa «Enviar» en un formulario.
2. JavaFX llama a `enviar()` porque el botón tiene `onAction="#enviar"`.
3. El método lee el nombre con `getText()`, que devuelve un `String`.
4. Si el campo está vacío, el método muestra un aviso. Si hay un nombre, puede continuar con el registro.

El usuario puede corregir el nombre y pulsar «Enviar» otra vez. El mismo manejador vuelve a ejecutarse sobre los controles que ya estaban en pantalla.

## 5. Ciclo de vida de la aplicación

Abrir y cerrar una aplicación se parece a abrir y cerrar un centro de atención. Antes de que llegue el público se prepara lo necesario, después se abre la puerta y al final se recogen los recursos compartidos. En JavaFX, la clase que extiende `Application` dispone de estos tres métodos. [Ciclo de `Application`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/application/Application.html)

| Método | Cuándo se ejecuta | Ejemplo en un programa de gestión |
| --- | --- | --- |
| `init()` | Antes de `start()`, en el hilo de arranque. | Leer las preferencias iniciales. La creación del `Stage` y de la `Scene` corresponde al hilo de JavaFX. |
| `start(Stage stage)` | Una vez al arrancar, en el hilo de JavaFX. | Cargar la pantalla principal, asignarla a la ventana y llamar a `show()`. |
| `stop()` | Durante el cierre normal de JavaFX. | Cerrar una conexión compartida o solicitar la cancelación de tareas que sigan activas. |

Por defecto, JavaFX termina cuando se cierra la última ventana. También se puede solicitar el cierre general con `Platform.exit()`. Cerrar una ventana secundaria deja abierta la aplicación mientras quede otra ventana. [Documentación de `Platform`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/application/Platform.html)

## 6. Cargar, cambiar y limpiar una vista

Cambiar de vista se parece a cambiar el contenido de un escaparate. El marco sigue en su sitio y se sustituye lo que hay dentro. En una aplicación de tienda, la misma ventana puede pasar de la lista de productos a la ficha de uno de ellos. `stage.setScene(otraEscena)` sustituye la escena que se muestra. [Documentación de `Stage`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/stage/Stage.html)

- **Al cargar**, `FXMLLoader` crea los controles, asigna los campos vinculados mediante `fx:id` y llama a `initialize()` si el controlador lo define. Por ejemplo, un controlador puede rellenar el selector de categorías cuando se carga la ficha. [Inicialización de controladores FXML](https://openjfx.io/javadoc/21/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html#controllers)
- **Al volver**, puedes reutilizar la vista y conservar lo escrito, o cargar el FXML de nuevo para obtener controles nuevos. Volver a mostrar la vista ya cargada conserva su controlador.
- **Al salir**, si esa pantalla tiene recursos propios, llama a un método del controlador antes de cambiar de escena. Por ejemplo, una pantalla que actualiza un reloj cada segundo puede detener su temporizador en un método propio llamado `liberarRecursos()`. Cambiar la escena tampoco dispara el evento `onHidden` de la ventana, que sigue abierta. [Eventos de `Window`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/stage/Window.html)
- **Al limpiar un formulario**, puedes llamar a `clear()` en cada campo de texto y vaciar sus avisos. Eso cambia los datos de la vista que ya tienes. [Documentación de `TextInputControl`](https://openjfx.io/javadoc/21/javafx.controls/javafx/scene/control/TextInputControl.html#clear())

`Scene` carece de un método estándar de cierre o limpieza. La aplicación decide cuándo reiniciar los controles y cuándo liberar los recursos de la vista.

## 7. Mostrar, ocultar y cerrar una ventana

Piensa en una ventana secundaria de **Editar ficha**. La aplicación puede mostrarla, comprobar si hay cambios pendientes cuando el usuario pulsa la **X** y detener una previsualización cuando se oculta.

| Método o evento | Para qué se usa |
| --- | --- |
| `stage.show()` y `setOnShown(...)` | Mostrar la ventana y reaccionar justo después de que se muestre. |
| `stage.hide()` o `stage.close()` | Ocultarla desde el programa. En `Stage`, las dos llamadas son equivalentes. |
| `setOnCloseRequest(...)` | Atender una petición externa de cierre, como pulsar la **X**. Si el usuario decide seguir editando, `event.consume()` impide ese cierre. |
| `setOnHidden(...)` | Ejecutar una acción tras ocultar una ventana, tanto si el programa la oculta como si se cierra desde su decoración. Por ejemplo, detener la previsualización. |

Si conservas la ventana y su escena, puedes mostrarla otra vez con los mismos datos mientras JavaFX siga activo. Usa `onCloseRequest` para decidir si se permite cerrar y `onHidden` para actuar cuando la ventana ya se ha ocultado. [Documentación de `Stage.close()`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/stage/Stage.html#close()) · [Eventos de ventana](https://openjfx.io/javadoc/21/javafx.graphics/javafx/stage/WindowEvent.html)

## 8. Ciclo de una tarea en segundo plano

Importar un archivo grande se parece a llevar un pedido al almacén. El almacén prepara el pedido mientras el mostrador sigue atendiendo a otras personas. En JavaFX, una `Task` puede leer el archivo en segundo plano mientras el hilo de JavaFX mantiene la ventana lista para recibir clics y mostrar el progreso. [Documentación de `Task`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/concurrent/Task.html)

| Estado | Qué significa en la importación |
| --- | --- |
| `READY` | La tarea está preparada. |
| `SCHEDULED` | Se ha programado su ejecución. |
| `RUNNING` | Está leyendo el archivo. |
| `SUCCEEDED` | Terminó correctamente y la pantalla puede mostrar los datos importados. |
| `FAILED` | Hubo un error y la pantalla puede mostrar un aviso. |
| `CANCELLED` | Se canceló la importación. |

`READY`, `SCHEDULED` y `RUNNING` describen el avance hacia la ejecución. Los otros tres son posibles desenlaces. Los manejadores `setOnSucceeded(...)`, `setOnFailed(...)` y `setOnCancelled(...)` pueden actualizar la interfaz desde el hilo de JavaFX. Si hay un botón «Cancelar», la tarea debe colaborar con la cancelación, por ejemplo comprobando `isCancelled()` entre bloques de lectura. [Estados de `Worker`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/concurrent/Worker.html) · [Cancelación de `Task`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/concurrent/Task.html)

## Comprueba que distingues los ciclos

1. Borras el nombre de un formulario con «Limpiar». ¿Qué datos han cambiado y qué controles siguen siendo los mismos?
2. Pasas de la lista de productos a una ficha dentro de la misma ventana. ¿En qué momento llamarías al método que detiene el temporizador de la vista anterior?
3. Cierras una ventana secundaria mientras se importa un archivo. ¿Qué tendría que hacer tu aplicación si esa importación debía cancelarse al cerrar la ventana?
