                                                    Solución Reto

Introducción: 

Utilizando los conocimientos adquiridos en la unidad de formación "Diseño con Lógica Programable", se nos propuso como reto crear un videojuego, utilizando como herramientas el software de processing y vivado, en cuanto a hardware, usar un sensor de acelerómetro ADXL345. 



Para nuestra solución, decidimos crear un juego con 2 personajes, uno con movimientos dependientes de la posición del acelerómetro, y el otro puede ser manipulado mediante teclado (teclas; 'a', 'd', 'w' y 's'). 

En la primera parte, diseñamos los componentes que nos permitirían, obtener los datos del sensor, y al mismo tiempo enviarlos a la computadora, para posteriormente usarlos en los movimientos del personaje en el juego. 
Los componentes declarados fueron los siguientes: modulo UART, modulo SPI, un registro y como intermediario PicoBlaze. Una vez diseñados dichos componentes, se procede a hacer la unión de los mismos mediante diseño jerárquico en un archivo llamado "top_level". 
El resultado se puede mostrar en la siguiente imagen del diagrama a bloques, en la cual podemos verificar que nuestros componentes están conectados de la manera correcta.

![image](https://user-images.githubusercontent.com/100887194/158908967-e15b2aff-1479-4020-b899-e5ebdfc1bd6f.png)

Para la parte del juego usamos processing, en la cual creamos clases para los distintos personajes, añadiéndoles características que hicieran ver el videojuego de una manera mas fluida. Para el programa principal usamos los personajes creados anteriormente, además de que añadimos una imagen y música de fondo con la finalidad de darle una mejor estética y hacer mas atractivo el videojuego.  



Conclusión: Nos pareció un reto bastante interesante, pues nos permitió reflejar los conocimientos que adquirimos durante la unidad de formación, al mismo tiempo también reforzábamos dichos conocimientos. 
Mediante el desarrollo encontramos algunas dificultades, como lo fueron errores en la lógica de programación u otros como la lectura de los datos del sensor, sin embargo, con la ayuda de los docentes, logramos darle solución al reto de manera exitosa, como se puede observar haciendo click en el siguiente enlace: [Video demostrativo](https://www.youtube.com/watch?v=5emoO7hrtCA)

