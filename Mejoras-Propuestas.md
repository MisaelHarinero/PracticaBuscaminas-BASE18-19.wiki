# ¿ Mejoras Realizadas a partir de la Propuesta Original ?
A partir del proyecto original he realizado algunas mejoras que contiene el juego original y me resultan muy interesantes:
## ABRIR CASILLAS DE AL REDEDOR AL ENCONTRAR UN 0
Realizamos un método recursivo que recorre  una matriz de 3 x 3, en el caso de encontrar 0 recorre su matriz, y si una de las casillas abiertas es un 0 la vuelve a recorrer, para saber que casillas hemos recorrido, las casillas visitadas, las modificamos asignándole el valor -2, así no vuelve a recorrer su matriz.
## PANEL PARA SELECCIONAR DIFICULTAD 
Generamos una Clase enumerada con las diferentes opciones de dificultad. Luego generamos un panel al que le introducimos los radiobuttons que dependiendo cual sea seleccionado nos pondrá una dificultad o otra, al cambiar de dificultad la partida se reinicia.
## PONER UNA BANDERA EN LAS CASILLAS PARA INDICAR DONDE CREEMOS QUE HAY BOMBA
Para ello creamos una clase que herede de MouseAdapter, en la que sobrescribimos el método de onClick en el cual vemos cual de los botones del mouse  se ha accionado, y en el caso de ser el derecho, miramos si el botón es el de la bandera o el normal, si es el normal ponemos el de la bandera , y al revés .
