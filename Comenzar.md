Una vez hayamos seguido la guía de instalación, ya podemos comenzar a dar rienda a nuestra imaginación.

Lo primero que debemos hacer para comenzar a usar _PixelSmash_ es crear un archivo en la carpeta de nuestra carpeta, este archivo será el _main_ y lo necesitaremos obligatoriamente ya que sin él no podremos ejecutar nuestro juego.

Una vez creado ese archivo, lo primero que debemos hacer será importar _PixelSmash_ para ello debemos escribir la siguiente instrucción en la primera línea del archivo:

`from ps.nucleo import Nucleo`

Después de haber importado el motor, debemos crear el _main_. Para ello, debemos incluir el siguiente código:

`if __name__ == "__main__":`

Una vez hayamos importado el motor y declarado el _main_, tenemos que crear un objeto del tipo **nucleo**

`Nucleo(titulo, ancho_pantalla, alto_pantalla, FPS, color_de_la_pantalla)`

* titulo: Título que tendrá la ventana de nuestra aplicación.
* ancho_pantalla: Anchura en píxeles de la ventana de nuestra aplicación.
* alto_pantalla: Altura en píxeles de la ventana de nuestra aplicación.
* FPS: Velocidad de ejecución de nuestra aplicación.
* color_de_la_pantalla: Color de fondo que tendrá nuestra pantalla

Una vez hayamos creado el objeto de tipo núcleo tenemos que añadir algún estado de juego. Para ello, lo primero que debemos hacer será seguir la guía de creación de estados.

Una vez hayamos creado un estado, tendremos que meterlo dentro de nuestro núcleo e iniciar su ejecución.

`nucleo.gestorEstados.addEstado("juego", Juego())`

`nucleo.gestorEstados.cambiarEstado("juego")`

En mi caso, el estado que creé se llama Juego

Una vez hayamos metido los estados que tendrá nuestro juego dentro del núcleo, tendremos que comenzar su ejecución
`nucleo.iniciar()`

Para seguir con la creación de su proyecto deberá leerse la mayor parte de esta guía para entender cada uno de los componentes que forman parte del motor.

## Ejemplo Completo
`from ps.nucleo import Nucleo`

`from juego import Juego`

`if __name__ == "__main__":`

    `n = Nucleo("MSTU", 320, 240, 60, (0, 0, 0))`

    `n.gestorEstados.addEstado("juego", Juego())`

    `n.gestorEstados.cambiarEstado("juego")`

    `n.iniciar()`
