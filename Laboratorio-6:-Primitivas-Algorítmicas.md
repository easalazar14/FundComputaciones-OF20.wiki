**Ejemplo 3.7 Calculo del área de un triángulo** 

INICIO

//Declaración de variables

bas, h, area i(1-n)

//Inicialización de variables

bas=0, h=o, area=0

//Entrada de datos

<< "Ingrese la base del triángulo: "

>> bas

<< "Ingrese la altura del triángulo: "

>> h

//Proceso

area ← (bas*h)/2

<<"El área del triángulo es " + area

Fin 

**Ejemplo 3.8 Cálculo de la longitud de una circunferencia de radio r**

Inicio

//Declaración de las variables

r, pi, long d(1-n)

//Inicialización de las variables

r=0, pi= 3.1416, long=0

//Entrada de datos

<< "Ingrese el radio de la circunferencia: "

>> r

//Proceso

long← (2*pi*r)

<< "La longitud de la circunferencia es igual a " + long

Fin

**Ejemplo 3.9 Cálculo del volumen de un cono**

Inicio

//Declaración de las variables

gene, r, pi, h, volu d(1-n)

//Inicialización de las variables

gene=0, r=0, pi=3.1416, h=0, volu=0 

//Entrada de datos

<< "Ingrese la generatriz del cono: "

>> gene

<< "Ingrese el radio del cono: "

>>r

//Proceso

h ← √gene*gene-r*r

volu ← (pi*r*r*h)/3

<< "El volumen del cono es " + volu

Fin

**Ejemplo 3.10 Número total de conexiones entre los servidores de una red**

Inicio

//Declaración de las variables

n_serv, conex i(1-n)

//Inicialización de las variables

n_serv=0, conex=0
 
//Entrada de datos

<< "Ingrese el numero de servidores de la red: "

>> n_serv

//Proceso

conex ← n_serv*(n_serv-1)/2

<< "Para una cantidad de servidores n= " + n_serv  + " existe un total de conexiones= " + conex

Fin

**Ejemplo 3.11: Cálculo del número de metros cúbicos contaminados por una pila**

Inicio

//Declaración de las variables

n_pers, contam i(1-n)

//Inicialización de las variables

n_pers=0, contam=0
 
//Entrada de datos

<< "Ingrese el número de habitantes de la ciudad: "

>> n_pers

//Proceso

contam ← 4*175*n_pers

<< "Una ciudad con un número de " + n_pers + " millones de habitantes contamina " + contam + " millones de metros cúbicos de H2O"

Fin

**Ejemplo 3.12 Cálculo de la resistencia total de un circuito en paralelo**

Inicio

//Declaración de las variables

resis1, resis2, resisTot d(1-n)

//Inicialización de las variables

resis1=0, resis2=0, resisTot=0
 
//Entrada de datos

<< "Ingrese el valor del resistor 1: "

>> resis1

<< "Ingrese el valor del resistor 2: "

>> resis2

//Proceso

resisTot ← 1/((1/resis1)+(1/resis2))

<< "Para un circuito con dos resistores= + resis1 + "," + resis2 + " conectado en paralelo, la resistencia total es igual a= " + resisTot 

Fin

**Ejercicio 3.13 Área del trapecio circular**

Inicio

//Declaración de las variables

radiMa, radiMe, amplGrad, pi, area i(1-n)

//Inicialización de las variables

radiMa=0, radiMe=0, amplGrad=0, pi=3.1416, area=0
 
//Entrada de datos

<< "Ingrese el radio mayor: "

>> radiMa

<< "Ingrese el radio menor: "

>> radiMe

<< "Ingrese la amplitud en grados: "

>> amplGrad

//Proceso

area ← (pi*(radiMa*radiMa-radiMe*radiMe)*amplGrad)/360

<< "Para un trapecio de radio mayor y de radio menor iguales a= " + radiMa + "," + radiMe + " con una amplitud en grados de= " + amplGrad +
<< "El área del trapecio circular es igual a= " + area

Fin

**Ejemplo 3.14 Cálculo del valor presente**

Inicio

//Declaración de las variables

capit, anios i(1-n)

tasaInt, valPres d(1-n)

//Inicialización de las variables

capit=0, anios=0, tasaInt=7/100, valPres=0
 
//Entrada de datos

<< "Ingrese la cantidad de la capital invertida: "

>> capit

<< "Ingrese el número de años: "

>> anios

//Proceso

valPres ← capit/(1+tasaInt)**anios

<< "El valor presente de la inversion es= " + valPres

Fin

**Ejemplo 3.15 Método de ciframiento de Caesar**

 Inicio

//Declaración de las variables

digit, desplaz, cae i(1-n)

//Inicialización de las variables

digit=0, desplaz=0, cae=0
 
//Entrada de datos

<< "Ingrese el dígito: "

>> digit

<< "Ingrese el numero de desplazamientos: "

>> desplaz

//Proceso

cae ← (digit+desplaz) mod 10 

<< "El dígito de entrada= " + digit + " cifrado con el metodo de César con un desplazamiento de= " + desplaz

<< "El dígito cifrado es igual a= " + cae

Fin