****HAS CAÍDO EN LA TRAMPA****

Bienvenidos a _The Black Widow_, un juego virtual en el cual podrás probar tus conocimientos sobre temas diversos, entre los cuales se encuentran las arañas. Podrás sumergirte de lleno en un mundo distópico donde lucharás por sobrevivir y por poder salvar a otros. ¿Te atreves a adentrarte en la telaraña?

**Objetivos principales**

La historia del juego se remonta al año 4505 donde el mundo ha cambiado por culpa de un virus llamado La Viuda Negra. La humanidad ha dejado de existir tal y como la conocemos, y la que queda lucha por sobrevivir formando La Resistencia.
Una prueba, eso es lo que supone unirse a La Resistencia. Un total de treinta preguntas que deberás superar si quieres sobrevivir en este mundo. 

¿Estás preparado o serás un cobarde?

Tu misión: sobrevivir y unirte a la Resistencia. Si no lo consigues, por lo menos tu muerte será rápida.

**Programa**

_Estructuras_

Hemos definido un total de seis estructuras: 4 para los distintos niveles de dificultad que hay, 1 para la información del jugador y la última para guardar la información de los jugadores que han jugado en algún momento en el juego.

Las estructuras de los niveles se dividen en: nivel fácil, medio, difícil y muy difícil. Al aumentar el nivel del juego las preguntas se van dificultando al igual que los puntos obtenidos o perdidos por pregunta son mayores.

![Código niveles](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Estructuras%20niveles.png)

Además, a la hora de definir la estructura en el programa principal se han inicializado las respuestas correctas de cada preguntas para facilitar la programación de cada pregunta.

![Estructura con las respuestas](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Estructura%20definida%20con%20las%20respuestas.png)
(las respuestas han sido tapadas para que puedas jugar sin tener las soluciones)

Finalmente, la última estructura utilizada ha sido la histórica que guarda la información por jugador, indicando si ha jugado previamente en el juego con el nombre introducido. Mostrando a su vez los puntos obtenidos en la última partida jugada.

![Estructura jugador e histórica](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Estructuras%20restantes.png)

_Funciones_

La primera función que aparece en la pantalla es el banner, cuya programación está formada únicamente de `printf` en el que imprimen los símbolos que unidos forman la silueta de una araña.

![Banner impreso](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Ara%C3%B1a%20banner.png)

Esta ha sido llamada en el programa principal tal que: `Banner();` habiendo definido previamente (como ya se ha mencionado anteriormente) una función llamada Banner.

Las siguientes funciones definidas han sido para las respuestas de las preguntas: una para aquellas que son tipo test y otra que únicamente acepta respuestas escritas. Estas funciones son utilizadas en cada pregunta para indicar los puntos ganados o perdidos con cada pregunta.

![Función preguntas Test](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Preguntas%20Test.png)

Para la función de las respuestas escritas hemos utilizado la librería `<string.h>` para comparar la respuesta introducida por el jugador y la correcta.

![Función preguntas Escritas](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Preguntas%20escritas.png)

Las siguientes funciones definidas son para salir del juego. La primera de ellas se utiliza cuando el jugador va perdiendo puntos hasta quedarse con una puntuación igual o inferior a 0 puntos, donde la función saca al jugador del juego y lo lleva al menú principal una vez más.

![Función salida](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Funci%C3%B3n%20GAME%20OVER.png)

Por otro lado, la otra función de salida permite a los jugadores abandonar el juego entre nivel y nivel:

![Función salida por nivel](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Funci%C3%B3n%20salida%20por%20nivel.png)

_Ficheros_

Hemos creado 5 ficheros, cada uno con una historia que va apareciendo por nivel y al principio y final del juego. A la hora de llamarla en el programa lo hemos hecho con una función, es decir, un fichero dentro de una función.

![Función para los ficheros de las historias](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Funci%C3%B3n%20con%20historia.png)

(la foto corresponde a la primera historia, las otras son iguales pero cambiando el nombre del fichero)

El fichero principal del programa es el que recoge todos los nombres introducidos al iniciar sesión en el juego. Junto a estos, se guarda también la puntuación obtenida así como la última pregunta respondida. El fichero guarda estos datos pero a la hora de introducir un nombre que ya haya sido usado previamente e iniciar el juego, el programa muestra las veces que ha jugado ese nombre con sus puntuaciones y preguntas correspondientes. Sin embargo, no se guarda el progreso, es decir, si abandonas el juego e inicias sesión con el mismo nombre empezarás el juego por la primera pregunta y no por aquella por la que te quedaste. Así conseguimos que el jugador intente superarse continuamente hasta lograr la mayor puntuación.

![Fichero principal](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Fichero%20principal.png)

_Int main_

Finalmente el int main ha sido programado con un bucle do-while (usado para imprimir el menú principal) y un switch-case (el cual es usado para las opciones del menú principal).

Por último, mencionar el menú principal que está compuesto por un total de 5 opciones a elegir por el usuario: las intrucciones del juego (recomendable leer si es la primera vez que juegas), iniciar sesión (el jugador no puede empezar una partida sin hacer este paso previamente), ranking de puntuaciones (muestra los nombres, puntuaciones y ultima pregunta respondida por los jugadores que han jugado alguna vez en el juego), iniciar juego (empieza el juego, presentando las diferentes historias, los niveles y las preguntas distribuidas por niveles de dificultad) y salir (permite al jugador abandonar definitivamente el juego).

![Menú principal](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Men%C3%BA.png)

**Funcionamiento**

Representación del funcionamiento del propio juego mediante el uso de un flujograma:

![Flujograma](https://github.com/aigora/twQ103_2122-the-black-widow/blob/master/Images/Funcionamiento.png)