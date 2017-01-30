* Una vez creado el proyecto usando la plantilla del Google Maps, obtengo los permisos para la localización del usuario. Para mostrar la ubicación actual del usuario uso la capa My Location, que proporciona una manera simple de mostrar la ubicación de un dispositivo en el mapa. NO PROPORCIONA DATOS.

* Después, obtengo las coordenadas de la posición del usuario a través de la clase Location Manager. Estas coordenadas las uso más tarde para calcular la distancia entre la marca oculta en el mapa y la posición de usuario (método calcularDistancia()). Comparo la distancia entre 20(metros) en el método compararDistancia() y si esta es menor o igual, la marca oculta se hará visible.

* La creación de la zona delimitada la hice usando la clase CircleOptions en el método crearZonaDelimitada(). 

* Por último, creo una ActionBar y un AlertDialog con las instrucciones del juego. El AlertDialog se muestra al ejecutar la aplicación. (También se accede a él a través del la barra de herramientas).


