# ¿ Mejoras Realizadas a partir de la Propuesta Original ?
A partir del proyecto original he realizado algunas mejoras que contiene el juego original y me resultan muy interesantes:
## ABRIR CASILLAS DE AL REDEDOR AL ENCONTRAR UN 0
Realizamos un método recursivo que recorre  una matriz de 3 x 3, en el caso de encontrar 0 recorre su matriz, y si una de las casillas abiertas es un 0 la vuelve a recorrer, para saber que casillas hemos recorrido, las casillas visitadas, las modificamos asignándole el valor -2, así no vuelve a recorrer su matriz.
[AbrirCasillas](https://github.com/MisaelHarinero/PracticaBuscaminas-BASE18-19/blob/master/doc/ActionBoton.html)