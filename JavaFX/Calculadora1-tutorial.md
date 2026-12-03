# Microtutorial guiado · Calculadora1 con JavaFX

En esta práctica montarás una calculadora en Scene Builder, conectarás sus botones y comprobarás que responden. Después escribirás el código que decide qué operación hacer y qué ocurre si se intenta dividir entre cero.

## 1. Crea el proyecto

1. En IntelliJ IDEA, entra en **File → New → Project → JavaFX**.
2. Usa `Calculadora1` como nombre, `es.fempa.prg` como grupo y selecciona **Java**, **Maven** y **Temurin 25**.
3. En **Additional libraries**, deja las casillas desmarcadas y pulsa **Create**.
4. Si el `pom.xml` generado tiene `<source>8</source>` y `<target>8</target>`, sustituye esas dos líneas por `<release>25</release>` dentro de `<configuration>` del compilador. Sincroniza Maven.
5. Comprueba que el paquete generado es `es.fempa.prg.calculadora1` y ejecuta `Launcher.main()` desde IntelliJ. Antes de continuar, debe abrirse la ventana de ejemplo.

## 2. Monta la pantalla en Scene Builder

Abre `hello-view.fxml` en `src/main/resources` y entra en la pestaña **Scene Builder**. Si aparece **Download Scene Builder Kit**, pulsa ese botón.

Conserva el `VBox` principal y sustituye los controles de «Hello!» por esta estructura. En el panel **Hierarchy** puedes comprobar qué control está dentro de cada contenedor.

```text
VBox
├── Label «Calculadora»
├── HBox
│   ├── VBox → Label «Primer número» y TextField
│   └── VBox → Label «Segundo número» y TextField
├── HBox → Botones «+», «−», «×» y «÷»
├── VBox → Label «Resultado», TextField y Label de aviso
└── HBox → Botones «Usar resultado» y «Limpiar»
```

En el `VBox` principal, pon **Spacing** a `16` y **Pref Width** a `540`. Usa **Spacing** de `12` para la fila de los campos, `10` para las filas de botones y `5` para los `VBox` interiores. Puedes aplicar `HBox.hgrow="ALWAYS"` a los dos `VBox` de los operandos para que aprovechen el ancho disponible.

Selecciona cada control de la tabla y escribe su **fx:id** en el panel **Code**. Respeta las mayúsculas y minúsculas.

| Control | `fx:id` | Ajuste |
| --- | --- | --- |
| Campo del primer número | `primerNumero` | `Prompt Text` a `0` |
| Campo del segundo número | `segundoNumero` | `Prompt Text` a `0` |
| Campo del resultado | `resultado` | Desmarca `Editable` |
| Etiqueta de aviso | `aviso` | Deja `Text` vacío y activa `Wrap Text` |
| Botón «Usar resultado» | `usarResultado` | Marca `Disable` para que empiece desactivado |

## 3. Copia el controlador de partida

Sustituye el contenido de `HelloController.java` por el bloque siguiente. Puedes copiarlo entero. El código ya lee los campos, convierte el texto a `double` y prepara los avisos y los botones auxiliares. La operación queda pendiente en el comentario `TODO`.

```java
package es.fempa.prg.calculadora1;

import javafx.fxml.FXML;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.TextField;

public class HelloController {
    @FXML private TextField primerNumero;
    @FXML private TextField segundoNumero;
    @FXML private TextField resultado;
    @FXML private Label aviso;
    @FXML private Button usarResultado;

    @FXML
    private void sumar() {
        calcular('+');
    }

    @FXML
    private void restar() {
        calcular('-');
    }

    @FXML
    private void multiplicar() {
        calcular('*');
    }

    @FXML
    private void dividir() {
        calcular('/');
    }

    private void calcular(char operacion) {
        double primero;
        double segundo;

        try {
            primero = Double.parseDouble(primerNumero.getText().replace(',', '.'));
            segundo = Double.parseDouble(segundoNumero.getText().replace(',', '.'));
        } catch (NumberFormatException excepcion) {
            aviso.setText("Introduce dos números válidos.");
            return;
        }

        // TODO: escribe el switch completo sobre operacion.
        // Usa primero y segundo. En la división, comprueba el divisor.
        // Si hay resultado, llama a mostrarResultado con el valor calculado.
        aviso.setText("Operación conectada. Falta programar el cálculo.");
    }

    private void mostrarResultado(double valor) {
        resultado.setText(String.valueOf(valor));
        aviso.setText("");
        usarResultado.setDisable(false);
    }

    @FXML
    private void reutilizarResultado() {
        primerNumero.setText(resultado.getText());
        segundoNumero.clear();
        aviso.setText("");
        segundoNumero.requestFocus();
    }

    @FXML
    private void limpiar() {
        primerNumero.clear();
        segundoNumero.clear();
        resultado.clear();
        aviso.setText("");
        usarResultado.setDisable(true);
        primerNumero.requestFocus();
    }
}
```

## 4. Conecta los eventos y comprueba la pantalla

1. En Scene Builder, comprueba que la **Controller class** del documento sea `es.fempa.prg.calculadora1.HelloController`. Si lo revisas en la pestaña **Text**, el dato aparece como `fx:controller` en el `VBox` principal.
2. Selecciona el botón `+`. En **Code → On Action**, escribe `sumar`. Si el editor ya muestra el prefijo `#`, escribe solo el nombre. En el FXML la conexión queda como `onAction="#sumar"`.
3. Guarda y ejecuta `Launcher.main()`. Escribe `8` y `4` y pulsa `+`. Debes ver **«Operación conectada. Falta programar el cálculo.»** Esto comprueba que el clic llega al método.
4. Vuelve a Scene Builder y conecta los demás botones siguiendo la tabla. Guarda y vuelve a ejecutar.

| Botón | Método en **On Action** |
| --- | --- |
| `+` | `sumar` |
| `−` | `restar` |
| `×` | `multiplicar` |
| `÷` | `dividir` |
| Usar resultado | `reutilizarResultado` |
| Limpiar | `limpiar` |

Si tienes la hoja de estilos de la calculadora de clase, copia `calculadora.css` junto a `hello-view.fxml` y asigna `@calculadora.css` a `stylesheets` en el `VBox` principal. Usa las clases `calculadora` en el contenedor, `titulo` en el encabezado, `operacion` en los cuatro botones de cálculo, `resultado` en el campo de salida, `aviso` en la etiqueta de mensajes, `primario` en «Usar resultado» y `secundario` en «Limpiar».

## 5. Tu parte · Programa la lógica

Trabaja en `calcular`, donde aparece `// TODO`. Retira la línea del aviso provisional cuando completes el ejercicio. Todo el código que necesitas escribir va en ese punto.

- Escribe el **`switch` completo** que decide qué hacer según `operacion`. Los valores que recibe son los caracteres `+`, `-`, `*` y `/`. Los símbolos visibles de los botones pueden ser distintos.
- Usa `primero` y `segundo`, que ya son valores `double`. Respeta el orden de los operandos en la resta y en la división.
- En la división, decide qué hacer si el segundo número es cero. En ese caso, muestra el aviso **«No se puede dividir entre cero.»**, termina la operación y deja el último resultado visible.
- Si la operación produce un valor, pásalo al método `mostrarResultado`. Ese método actualiza la pantalla y activa «Usar resultado».

## 6. Prueba tu solución

| Qué haces | Qué debe pasar |
| --- | --- |
| Introduces `8` y `4` y pulsas `+` | Aparece `12.0`. |
| Introduces `4` y `8` y pulsas `−` | Aparece `-4.0`. |
| Introduces `2,5` y `4` y pulsas `×` | Aparece `10.0`. |
| Introduces `7` y `2` y pulsas `÷` | Aparece `3.5`. |
| Después del caso anterior, cambias el segundo número a `0` y pulsas `÷` | Aparece el aviso y el resultado sigue siendo `3.5`. |
| Pulsas «Usar resultado» | `3.5` pasa al primer campo y el segundo se vacía. |
| Pulsas «Limpiar» | Se vacían los campos, el resultado y el aviso. «Usar resultado» vuelve a quedar desactivado. |

Para cerrar la práctica, explica qué valor recibe `operacion` al pulsar `×`, qué método toma la decisión y qué método escribe el resultado en pantalla.
