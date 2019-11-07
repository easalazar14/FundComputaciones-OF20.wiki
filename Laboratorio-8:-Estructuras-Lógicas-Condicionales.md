**3.10.1 Condicionales**

**1. Escriba instrucciones Si-Sino apropiadas para cada una de las siguientes condiciones:**

a) Si un ángulo es igual a 90 grados, imprima el mensaje “El ángulo es un ángulo recto”; de lo contrario imprima el mensaje “El ángulo no es un ángulo recto”.

Si (angulo = 90) entonces

System.out.println ("El ángulo es un ángulo recto")

SiNo

System.out.println ("El ángulo no es un ángulo recto")

b) Si la temperatura está por encima de 100 grados, despliegue el mensaje “arriba del punto de ebullición del agua”; de lo contrario despliegue el mensaje “abajo del punto de ebullición del agua”.

Si (temperatra > 100) entonces

System.out.println ("arriba del punto de ebullición del agua")

SiNo

System.out.println ("abajo del punto de ebullición del agua")

c) Si el número es positivo, sume al número sumpos, sino sume el número a sumneg.
 
Si (numero = +) entonces

System.out.println ("numero + sumpos")

SiNo

System.out.println ("numero - sumneg")

d) Si la pendiente es menor que 0.5, fije la variable flag en 0; de lo contrario fijar flag en 1.

Si (pendiente < 0.5) entonces

System.out.println ("flag = 0")

SiNo

System.out.println ("flag = 1")

e) Si la edad es mayor que 18, muestre el mensaje “La persona es mayor de edad”; en caso contrario, muestre “La persona es menor de edad”.

Si (edad > 18) entonces

System.out.println ("La persona es mayor de edad")

SiNo

System.out.println ("La persona es menor de edad")

f ) Si el ingreso es ‘F’, muestre el mensaje “Es una mujer”; en caso contrario,
“Es un hombre”.

Si (ingreso = false) entonces

System.out.println ("Es una mujer")

SiNo

System.out.println ("Es un hombre")

g) Si la diferencia entre voltios1 y voltios2 es menor que 0.001, fije la variable aprox en 0, de lo contrario calcule aprox como la cantidad (voltios1 − voltios2)/2.0.

Si (voltiTot < 0.001) entonces

System.out.println ("aprox = 0")

SiNo

System.out.println ("aprox = (voltios1 − voltios2)/2.0")

h) Si la frecuencia es superior a 60, despliegue el mensaje “La frecuencia es demasiado alta”.

Si (frec > 60) entonces

System.out.println ("La frecuencia es demasiado alta")

i ) Si la diferencia entre temp1 y temp2 excede 2.4, calcule error como
(temp1 − temp2) ∗ 0.01.

Si (tempTot > 2.4) entonces

System.out.println ("Error")

SiNo ((tem1 - temp2) * 0.01)

System.out.println ("Correcta")


j ) Si la diferencia entre teorico y experimental excede en 5, calcule error como 
(teorico − experimental) ∗ 100/teorico.

Si (tot > 5)entonces

System.out.println ("Error")

SiNo ((teorico − experimental) ∗ 100/teorico.)

System.out.println ("Es la respuesta correcta")

k) Si x es mayor que y y z es menor que 20, lea un valor para p.

Si (x > y && z < 20) entonces

System.out.println ("p = nextInt")

l ) Si la distancia es mayor que 20 y es menor que 35, lea un valor para tiempo.

Si (dist > 20 & < 35) entonces

System.out.println ("time = dist")

2. Haga un algoritmo que dada una fecha entre 01/01/1990 al 31/12/2010, determine si es correcta o incorrecta. Tenga en cuenta los años bisiestos.

Inicio

//Declaracion de variables

date i(1-31), mes(1-12), anio i(1990-2010)

//Inicialización de variables

date<-0, mes<-0, anio<-0

//Entrada de datos

<< "Ingrese el dia: "

>> date

<< "Ingrese el mes: "

>> mes

<< "Ingrese el año: "

>> anio

//Proceso

Si (date <= 31) entonces

Si (mes <= 12) entonces
 
SiNo (anio => 1990 && anio <= 2010)

Fin

3. Haga un algoritmo que dado dos números determine si uno es divisor del otro.

Inicio

//Declaración de variables

num1, num2 i(1-n)

//Inicialización de variables

num1<-0, num2<-0

//Proceso

Si ( num1 mod num2 = 0) entonces
<< "El número "+ num1 + " es divisible para " + num2
SiNo
<< "El número "+ num1 + " no es divisible para " + num2

Fin

4. Escriba un algoritmo para calcular el valor de la presión en libras por pulgada cuadrada (psi) de una onda descrita como sigue:
* Para tiempo, t, igual a o menor que 35 segundos, la presión es 0.46*t psi, y para tiempo mayor que 35 segundos la * presión es 0.19*t + 9.45 psi. 
* El programa deberá pedir el tiempo como entrada y deberá desplegar la presión como salida.

Inicio

//Declaración de variables

time, pL d(0_n)

//Inicialización de variables

time<-0, pl<-0

//Entrada de datos

<< "Ingresar el tiempo: "

>> time

//Proceso

Si (time <= 35) entonces

p <- 0.46*t

<< " La presion es: " + p

SiNo

p <- 0.19*t + 9.45

<< "La presion es: " + p

Fin

5. Construya un algoritmo que reciba como datos de entrada tres números enteros, y regrese como dato de salida un mensaje que diga si esos tres números enteros pueden ser las medidas de los lados de un triángulo rectángulo.

Inicio

//Declaración de variables

a, b, c, e d(0-n)

//Inicialización de variables

a<-0, b<-0, c<-0, ed<-0

//Entrada de datos

<< "Ingresar el valor de a: "

>> a

<< "Ingresar el valor de b: "

>> b

<< "Ingresar el valor de c: "

>> c

e<- raiz((a^2)+(b^2))

Si (c=e) entonces

<< "Si pueden ser las medidas de un triángulo"

SiNo

<< "No pueden ser las medidas de un triángulo"

Fin

7. Escriba un algoritmo que le pida al usuario que introduzca dos números. Si el primer número introducido es mayor que el segundo, el programa deberá imprimir el mensaje “El primer número es mayor”; de lo contrario deberá imprimir el mensaje “El primer número es menor”. Pruebe su algoritmo introduciendo los números 5 y 8 y luego usando los números 11 y 2. ¿Qué piensa que desplegará su algoritmo si los dos números introducidos son iguales?

Inicio

//Declaración de variables

num1, num2 i(1-n)

//Inicialización de variables

num1<-0, num2<-0

//Entrada de datos

<< "Ingrese el primer número: "

>> num1

<< "Ingrese el segundo número: "

>> num2

//Proceso

Si (num1 = num2)entonces
<< "Se produjo un error"

Si (num1 > num2)entonces

<< "El primer número es mayor"

SiNo

<< "El primer número es menor"

Fin

8. Usando esta información de la tabla escriba un algoritmo que acepte la lectura de tolerancia de un componente y determine la especificación que debería asignarse al componente.

Inicio

//Declaración de las variables

eS, gM, gC, gJ x(10)

comp d(0-n)

//Inicialización de variables

comp<-0.02

//Proceso

eS <- Exploracion espacial

gM <- Grado militar

gC <- Grado comercial

gJ <- Grado de juguete

Si (comp < 0.1) entonces

<< "Estaría en la especificación de: " + eS

Si (comp => 0.1  & comp < 1) entonces

<< "Estaría en la especificación de: " + gM

Si (comp => 1  & comp < 10) entonces

<< "Estaría en la especificación de: " + gC

SiNo (comp => 10)

<< " Estaría en la especificación de: " + gJ

Fin

10. Escriba un programa que lea tres enteros y emita un mensaje que indique si están o no en orden numérico.

Inicio

//Declaración de variables

num1, num2, num3 i(1-n)

//Inicialización de variables

num1<-0, num2<-0, num3<-0

//Entrada de datos

<< "Ingrese un número: "

>> num1

<< "Ingrese un segundo número: "

>> num2

<< "Ingrese un tercer número: "

>> num3

//Proceso
 
Si (num2 > num1 & num3 > num2) entonces

<< "Los números están en orden"

SiNo

<< "Los números no están en orden"

Fin

11. Escriba una sentencia Si-Sino que clasifique un entero en una de las siguientes categorías y escriba un mensaje adecuado:

                                   x<0            0≤ x ≤ 100        x > 100

Inicio

//Declaración de  variables

x i(n-n)

//Inicialización de variables

x<-0

//Entrada de datos

<< "Ingrese un numero: "

>> x

//Proceso

Si (0 <= x <= 100) entonces

<< "El número " + x + ", es menor o igual que 100"

SiNo 

<< "El numero " + x + ", es mayor o igual que cero"

Fin

14. Escriba un algoritmo que clasifique un entero leído del teclado de acuerdo a los siguientes puntos:
a) Si es 30 o mayor, o negativo, visualice un mensaje en ese sentido;
b) Si es un numero primo, potencia de 2 o un número compuesto, visualice el mensaje correspondiente;
c) Si es 0 o 1, muestre “cero” o “unidad”, seg´un corresponda.

Inicio

//Declaración de variables

num1 i(n-n)

//Inicialización de variables

num1<-0

//Entrada de datos

<< "Ingresa el numero: "

>>num1

//Proceso

Si (num1 => 30) entonces

<< "El numero " + num1 + ", es un número mayor o igual a 30."

Si (num1 < 0) entonces

<< "El numero " + num1 + ", es un número negativo."

Si (num1 = 0 & num1 = 1)

<< "El numero " + num1 + ", es un cero o unidad"

Fin

17. El costo de inscripción en un concurso de Algoritmia es de 100 000 pesos por inscripción de la universidad más    5 000 pesos por cada alumno participante. Si la universidad se inscribe con al menos 250 participantes, no se cobran los 100 000 pesos de inscripción del colegio. Haga un algoritmo que reciba como entrada el número de estudiantes que un colegio va a inscribir en un evento de olimpiadas y que calcule el monto del pago por la inscripción.

Inicio

//Declaración de variables

estu, precio i(1-n)

//Inicialización de variables

estu<-0, prec<-0

//Entrada de datos

<< "Ingrese el numero de estudiantes: "

>> estu

Si (estu > 250)

prec<-estu*5000

<< "El precio de la inscripción seria de: " + prec

SiNo

prec<-(10000+(estu*5000))

<<"El precio seria de: "+ prec

Fin

18. Haga un programa que reciba como entrada tres números y diga si hay alguno que sea múltiplo de los otros dos; en caso afirmativo debe decir cuál es.

Inicio

//Declaración de variables

a, b, c i(1-n)

//Inicialización de variables

a<-0, b<-0, c<-0

//Entrada de datos

<< "Ingrese un número: "

>> a

<< "Ingrese un segundo número: "

>> b

<< "Ingrese un tercer número: "

>> c

//Proceso

Si (a / b) entonces

<< "El numero si es múltiplo"

Si (b / c) entonces

<< "El numero si es múltiplo"

Si (a / c) entonces

<< "El numero si es múltiplo"

SiNo

<< "El numero no es múltiplo"

Fin