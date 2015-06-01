
WRAPPERS

Java tiene incorporado un conjunto de tipos de datos primitivos o básicos como por ejemplo los enteros (int), los reales (double), los caracteres (char) o los lógicos (boolean) pero además proporciona la declaración de un tipo de clase para cada uno de estos tipos primitivos, denominadas clases envoltorio o wrapper. 

Estas clases envoltorio están en el paquete java.lang, y este se incorpora automáticamente en todo programa de Java.


Constructores de objetos de las clases envoltorio



	   Integer  v = new Integer(valor entero)

	   Double v = new Double (valor real) 	

  	   Character  v = new Character(caracter)

 	   Boolean  v = new Boolean(valor logico) 





 

Clase  Integer

Esta clase se corresponde con el tipo primitivo entero (int), cada objeto de esta clase contiene un entero de tipo int.

Las variables de la clase Integer son referencias a objetos que se crean con el operador new.
El constructor que se aplica al crear un objeto de la clase Integer tiene como argumento o
parametro un valor entero.


	        	Integer  v = new Integer(valor entero)


La variable v es una referencia al objeto creado y que se ha inicializado con el valor entero.


Ejemplos para crear un objeto entero:



		Integer  y = new Integer(450);

     		   Y			D2995
	          D2995	       	   450



		int  x = 7;
		Integer  objX = new Integer(x);

		X	      	
		7	          

	     	objX			D1530
	          D1530	       	     7



		x = 35;

		X	      	
		35	          

	     	objX			D1530
	          D1530	       	     7


 
Además del constructor, la clase Integer tiene diversos métodos algunos de los cuales se describen a continuación:


static Integer valueOf(String s)	Devuelve un Integer a partir de un String. Estático.


static int parseInt(String s)	Devuelve un int a partir de un String. Estático.


int intValue() 	Devuelve el valor en el formato  int.


String toString()	 


boolean equals(Object obj)	Devuelve true si el objeto con el que se compara es un Integer y su valor es el mismo.
 

valueOf( )

Este método crea un objeto Integer.
Es un método de clase es decir  static  que tiene como argumento una cadena y crea devuelve un objeto Integer cuyo valor entero corresponde a la conversión de los dígitos de la cadena. Si la conversión no es posible genera un error, una excepción, en tiempo de ejecución.

El ser un método static implica que se llama a dicho método desde la clase Integer y no desde un objeto de dicha clase.




	       static     Integer   valueOf( String cadena)



Ejemplos:

		Integer  x = Integer.valueOf(“27”) ;
	
		
	     	   X		        D4960
	          D4860	       	27





		String  cad = “27”;
		Integer  x = Integer.valueOf(cad) ;
	
	
	
	     	cad			D1357
	          D1830	       	 ’’27’’


	     	   X		        D4960
	          D4860	       	27


 

ParseInt( )  



	  	static  int  ParseInt (String  cadena)  


Este tambien es un método de clase es decir  static  que tiene como argumento una cadena y devuelve el valor entero correspondiente a la conversión de los dígitos de la cadena. Si la conversión no es posible genera un error, una excepción, en tiempo de ejecución.


Ejemplos:

		int  x = Integer.parseInt(“145”);

		  X	      	
		145	          


	String  cad = “145”;
	int  x = Integer.parseInt(cad);

	     	cad			D1830
	          D1830	       	’’145’’

		 X	      	
		145	          

 


intValue( )

Este método devuelve el valor entero que tiene almacenado el objeto.


	        		     int   intValue( )



Ejemplos:

		Integer  x = new Integer(27) ;
		int y = x.intValue();
	

	     	   X		        D4860
	          D4860	       	27

		 Y	      	
		27	          


 


toString( )

Este método devuelve el dato entero en forma de cadena de caracteres.

Este método lo tienen todos los objetos y transforma el objeto en su representación en forma de String..


	        		String  toString( )



Ejemplos:


Integer  x = new Integer(450);
String  cad = x.toString();


     		   X			D2995
	          D2995	       	   450


	     	cad			D1830
	          D1830	       	’’450’’

	



