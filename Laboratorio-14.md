3.10.2 Ciclos

22. Describa la salida de los siguientes ciclos:

Entero: i, j, k

Para(i = 3, 1,−1)Haga

Para(j = 1, i, 1)Haga

Para(k = i, j,−1)Haga

Escriba i,j,k

Fin Para

Fin Para

Fin Para

Fin

a) Al usar un contador i que tiene valor inicial de 1, un valor final de 20 y un incremento de 1.

Para(int i = 1, i<=20 , i++)

<<i

Fin Para

b) Al usar un contador i cuenta que tiene un valor inicial de 1, un valor final 20 y un incremento de 2.

Para(int i = 1, i<=20 , i=i+2)

<<i

Fin Para

c) Al usar un contador j que tiene un valor inicial de 1, un valor final de 100 y un incremento de 5.

Para(int j = 1, i<=100 , i=i+2)

<<i

Fin Para

d) Al usar un contador i cuenta que tiene valor inicial de 20, un valor final de 1 y un incremento de -1.

Para(int i = 20, i<=1 , i--)

<<i

Fin Para

e) Al usar un contador i cuenta que tiene valor inicial de 20, un valor final de 1 y un incremento de -2.

Para(int i = 20, i<=1 , i=i-2)

<<i

Fin Para

f) Al usar un contador cuenta que tiene valor inicial de 1.0, un valor final de 16.2 y un incremento de 0.2.

Para(int i = 1.0, i<=16.2 , i=i+0.2)

<<i

Fin Para

g) Al usar un contador xcnt que tiene valor inicial de 20.0, un valor final de 10.0 y un incremento de -

Para(int xcnt = 20.0, i<=10.0 , i--)

<<i

Fin Para

a) Inicio

Entero: total, i

total ← 0

Para(i = 1, 10, 1)Haga

total ← total + 1 Fin Para

Fin Para

Fin

b) Inicio

Entero: total, cuenta

total ← 1

Para(cuenta = 1, 10, 1)Haga

total ← total ∗ 2 Fin Para

Fin Para

Fin

c) Inicio

Entero: total, i

total ← 0

Para(i = 10, 15, 1)Haga

total ← total + i Fin Para

Fin Para

Fin

d) Proc

Entero: total, i

total ← 50

Para(i = 1, 10, 1)Haga

total ← total − 1 Fin Para

Fin Para

Fin

e)Inicio

Entero: total, icnt

total ← 1

Para(icnt = 1, 8, 1)Haga

total ← total ∗ icnt

Fin Para

Fin

**f)Inicio **

Entero: total, j

total ← 1.0

Para(j = 1, 5, 1)

total ← total/2.0

Fin Para

Fin Para

Fin

INICIO

n,num,ma,me ,i(0-n)

suma,prom,d(0-n)

n<-0;num<-0;ma<-0;me<-0;suma<-0;prom<-0

<<"Ingrese la cantidad de numeros:"

<<n

Para(int i=0;i<n;i++)Haga

<<"Ingrese el numero " + (i+1) + ":"

num

suma=suma+num

Si(num<ma)entonces

ma=num

Fin_Si

Si(num>me)entonces

me=num

Fin_si

Fin_Para

prom= suma/num

<<"Media = " + pro

<<"Numero mayor =" + ma

<<"Numero menor =" + me

FIN

INICIO

n,fact,c,d(0-n)

n<- 0;fact<-1,c<-1

<<"Ingrese el numero: "

n

Mientras (c<=n) Hacer

fact<-fact*c

c<-c+1

Fin_Mientras

<<"EL factorial es : " + fact

FIN

INICIO

cant,num,ma, i(0-n)

cant<-0;num<-0;ma<-0

<<"Ingrese la cantidad de numeros:"

<<cant

Para(i=0;i<cant;i++)Haga

<<"Ingrese el numero + (i+1) + ":"

num

si(num>ma)entonces

ma=num

Fin_si

Fin_Para

<<"El numero mayor es : " + ma

FIN