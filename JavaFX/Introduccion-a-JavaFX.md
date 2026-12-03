# Introducción a JavaFX

JavaFX es una biblioteca de Java para construir interfaces gráficas. Una aplicación puede abrir ventanas, mostrar información y reaccionar cuando el usuario pulsa un botón o escribe en un campo. En la práctica de la calculadora usarás una interfaz gráfica para ejecutar código Java como el que ya conoces, con variables, métodos y estructuras de decisión. [Guía de OpenJFX](https://openjfx.io/openjfx-docs/)

## 1. De la ventana a cada control

Piensa en un teatro. El escenario es el espacio donde se presenta la obra, y una escena reúne lo que está colocado en él en un momento dado. En JavaFX, los nombres se usan de forma parecida.

- **`Stage`** es la ventana. Tiene título y se puede mostrar, cerrar o redimensionar.
- **`Scene`** contiene la interfaz que se muestra dentro de la ventana.
- **`Node`** es cada pieza de esa interfaz. Un botón, una etiqueta y el contenedor que los agrupa son nodos.
- **Nodo raíz** es el primer nodo del que cuelgan los demás. Cuando dibujas sus relaciones de padre e hijo, obtienes el **árbol de la escena**.

En la calculadora, el nodo raíz es un `VBox`. Uno de sus hijos es la fila que contiene los cuatro botones de operación. Los botones son hijos de esa fila. [Documentación de `Scene`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/Scene.html)

```text
Stage  Ventana «Calculadora»
└── Scene
    └── VBox  Raíz de la interfaz
        ├── Label  Título
        ├── HBox   Fila de los operandos
        ├── HBox   Fila de las operaciones
        │   ├── Button  +
        │   ├── Button  −
        │   ├── Button  ×
        │   └── Button  ÷
        └── …
```

## 2. Controles, distribución y tamaño

Los **controles** son piezas con una función concreta. Un `Label` muestra texto, un `TextField` permite introducir texto de una línea y un `Button` permite lanzar una acción. En la calculadora, el resultado se muestra en un `TextField` con `editable="false"`.

Los **contenedores** organizan las piezas, como las bandejas de un cajón. Un `HBox` coloca sus hijos en una fila, un `VBox` los apila en una columna y un `GridPane` permite colocarlos en una cuadrícula. Puedes meter una fila dentro de una columna para construir una pantalla con varias secciones. [Documentación de `HBox`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/layout/HBox.html) · [Documentación de `VBox`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/layout/VBox.html) · [Documentación de `GridPane`](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/layout/GridPane.html)

- **`spacing`** es el hueco entre hijos consecutivos. Con cuatro botones y `spacing="10"` hay tres huecos de 10 píxeles. En un `HBox` son horizontales y en un `VBox` son verticales.
- **`padding`** deja un margen interior entre el borde del contenedor y su contenido.
- **`minWidth`, `prefWidth` y `maxWidth`** indican el ancho mínimo, preferido y máximo de un control. El padre le asigna el ancho efectivo según el espacio disponible. En un `HBox`, `HBox.hgrow="ALWAYS"` permite que un hijo reciba espacio sobrante hasta su máximo.

## 3. FXML, Scene Builder, CSS y el controlador

El **FXML** se parece al plano de una habitación. Indica qué objetos hay, cómo se agrupan y con qué propiedades empiezan. **Scene Builder** es el editor visual de ese plano. Al arrastrar un botón a una fila, Scene Builder guarda la estructura en el archivo FXML. Al ejecutar el programa, `FXMLLoader` lee ese archivo y crea los objetos de JavaFX. [Guía de FXML](https://openjfx.io/javadoc/21/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html) · [Scene Builder en IntelliJ](https://www.jetbrains.com/help/idea/opening-fxml-files-in-javafx-scene-builder.html)

El **CSS de JavaFX** se parece a la elección de acabados. Define, por ejemplo, el fondo, el color del texto o los bordes. Los cuatro botones de operación pueden compartir la clase `operacion` y verse iguales. JavaFX usa propiedades como `-fx-background-color` y `-fx-text-fill`. [Referencia de CSS de JavaFX](https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/doc-files/cssref.html)

El **controlador** es la clase Java que recibe acciones de la pantalla y actualiza los controles. En esta práctica es `HelloController`. Conviene distinguir las tres conexiones que aparecen en la vista.

| En FXML | Para qué sirve | Ejemplo |
| --- | --- | --- |
| `fx:id` | Permite identificar un control para usarlo desde el controlador. | `fx:id="primerNumero"` |
| `onAction` | Asocia la acción de un control a un método. | `onAction="#sumar"` |
| `styleClass` | Indica qué clase visual se aplica al control. | `styleClass="operacion"` |

`fx:controller` indica la clase del controlador para toda la vista. En el controlador, `@FXML` permite al cargador acceder a los campos y métodos privados que usa el FXML. [Controladores en la guía de FXML](https://openjfx.io/javadoc/21/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html#controllers)

## 4. Qué pasa cuando pulsas un botón

Un evento funciona como un timbre. Al pulsarlo, suena un aviso y alguien ejecuta la acción correspondiente. En JavaFX, el botón genera un evento de acción y el método que lo atiende se llama **manejador de eventos**. [Eventos y manejadores en FXML](https://openjfx.io/javadoc/21/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html#event_handlers)

1. El usuario pulsa `+`.
2. JavaFX llama a `sumar()` porque el botón tiene `onAction="#sumar"`.
3. `sumar()` indica qué operación se ha pedido. El controlador lee los campos. `getText()` entrega un `String`, que el código de partida convierte a `double`.
4. La lógica que escribirás en el ejercicio decide qué hacer con esos números. El controlador muestra el resultado o un aviso.

Durante la práctica, puedes comprobar la conexión con el mensaje **«Operación conectada. Falta programar el cálculo.»**. Si aparece, ya sabes que el clic ha llegado al controlador y puedes centrarte en tu código Java.

## 5. Antes de empezar la práctica

- Localiza en Scene Builder el `VBox` raíz y encuentra el `HBox` de las operaciones.
- Elige el botón `+` y averigua qué método llama y qué clase de estilo usa.
- Localiza en el controlador el punto donde termina la lectura de los datos y empieza la lógica que vas a programar.

Continúa con el [microtutorial de Calculadora1](Calculadora1-tutorial.md).
