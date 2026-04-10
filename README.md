# clase-10-04.md

# Posición del mouse
* mouseX;     ->  sintaxis (mouseX,mouseY);
* mouseY;     -> ejemplo: ellipse(mouseX, mouseY, 100, 100);

si quieres que tenga estela el background debe ir arriba en el *function setup*
si quieres que sea mas limpio lo colocas abajo del *function draw*

--------------
# Crea tus propias variables
1. Declarar tu variable -> Let (variable dinamica) / const (variable constante) ejemplo: let circuloMorado=0; (se declaran arriba del todo) (arriba del setup y del draw)
2. Inicializa tu variable -> bajo el draw
3. Usa tu variable

---------------
# Javascript Objects
* nos sirve para organizar nuestro codigo de forma adecuada y ordenada.
* es la forma de agrupar muchas variables dentro de una variable

---------------
* está (R, G, B, Alpha), el alpha hace que los colores tengan transparencia
* (width , height); -> Variables integradas en p5, que corresponden a los valores definidos en el createCanvas.
* (windowWidth, windowHeight); -> Variables integradas en p5, que permiten ajustar el tamaño del lienzo al tamaño de la ventana del navegador. Se usan en el createCanvas.

-----------------
# map(); fuction
* Esta función nos permite convertir un valor de un rango a otro.
* En términos simples: toma un número que está en una "escala" y lo traduce proporcionalmente a una "escala" nueva.
* Sintaxis:  map(valor, min_original, max_original, min_nuevo, max_nuevo)
* valor: La variable que quieres "mapear" (por ejemplo, mouseX).
* min_original y max_original: El rango en el que se encuentra ese valor actualmente
* min_nuevo y max_nuevo: El rango al que lo quieres transformar.
