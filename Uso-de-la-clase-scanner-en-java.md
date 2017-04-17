# Clase scanner en Java

Tiene un metodo llamdo **system.in** la cual obtiene información del usuario sin embargo np es tan simple como **system.out** la razon por la que no es facil es por que solamente lee la información en bytes pero esto  no nos sirve mucho ya que os programas usualmente suelen trabajar con valores de otro tipo para leer estos tipos de valores se usa la clase **scanner** estan hechos para leer los valores en bytes y transformarlos en valores primitivos. 


Acontinuacion se detalla el funcionamiento de esta clase:

Primero tiene que crear un objeto Scanner y conectarlo con System.in

Scanner teclado = new Scanner(System.in);

Veamos este codigo por partes.La primera parte:

Scanner teclado

Este código declara una variable llamado teclado. El tipo de data de esta variable es Scanner. Ya que Scanner es una clase, la variable teclado es un objeto de la clase Scanner.

La segunda parte:

= new Scanner(System.in);

Lo primero que vemos es el símbolo =, lo cual esta asignando un valor a la variable teclado. El valor es Scanner(System.in) que en palabras comunes esta diciendo que el valor de teclado es lo que System.in tenga. Osea, cuando un usuario presiona una tecla, la computadora convierte esta información en bytes. Estos bytes son guardados en el objeto System.in, y por ultimo son asignados a la variable teclado. Después del símbolo = vemos la palabra clave new lo cual crea un nuevo objeto en la memoria, el tipo de objeto que creara es Scanner(System.in), básicamente esta reservando memoria en la computadora para que se pueda guardar la informacion de System.in.

A continuacion  el siguiente ejemplo para dar mas claridad:

int edad;
Scanner teclado = new Scanner(System.in);
System.out.println(“Que edad tienes”);
edad = teclado.nextInt();

Veamos paso a paso que es lo que significa cada linea:

int edad :
Estamos declarando una variable int llamada edad la cual va a almacenar un numero.

Scanner teclado = new Scanner(System.in); :
Estamos declarando una variable Scanner, la cual va almacenar la informacion que el usuario introduce.

System.out.println(“Cual es tu edad”); :
Estamos usando el metodo println para preguntar al usuario por su edad.

edad = teclado.nextInt(); :
Estamos usando la variable teclado para obtener la informacion del usuario, luego convertimos los bytes en int con el metodo nextInt, y por ultimo estamos pasando el valor int a la variable edad

Existen varios metodos de la clase Scanner para convertir bytes en valores que sean mas utiles. Siguiente voy a mostrar una lista de los metodos mas comunes de la clase Scanner para convertir bytes en otros valores.