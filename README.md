¡Hola! Bienvenidos a mi portafolio. En este espacio comparto mis ejercicios y algoritmos en pseudocódigo para documentar mi aprendizaje y el desarrollo de mi lógica de programación.
Temas y algoritmos practicados
 * Pseudocódigo
 * GitHub
 * LinkedIn
# Ejercicio 1 
**Explicacion:** Pide la edad y determina si es mayor de edad.

´´´Pseudocodigo´´´

Algoritmo Ejercicio1

	//Zona de definicion de datos
	Definir edad Como Entero
	// Zona de entrada de datos
	Escribir "Introduzca su edad"
	Leer edad
	// Zona de procesamiento y salida de datos
	si edad >= 18 Entonces
		Escribir "Eres Mayor de edad"
	SiNo
		Escribir "Eres menor de edad"
	FinSi
	
FinAlgoritmo

### Evidencia
![Resultado del Ejercicio1](Ejercicio1.png)
![Resultado del Ejercicio1](DiagramaDeFlujo1.png)

## Ejercicio 2
**Explicacion:** Evaluacion de notas.

´´´Pseudocodigo´´´

Algoritmo Ejercicio7

	// Zona de definicion de datos
	Definir nota Como Real
	// Zona de entrada de datos
	Escribir " Introduzca su nota"
	Leer nota
	// Zona de procesamiento y salida de datos
	si nota >= 9 Entonces
		Escribir "Sobresaliente"
	SiNo
		si nota >= 7 Entonces
			Escribir "Notable"
		SiNo
			si nota >= 5 Entonces
				Escribir "Aprobado"
			SiNo
				Escribir "Fracasaste"
			FinSi
		FinSi
	FinSi
	
FinAlgoritmo

### Evidencia
![Resultado del Ejercicio2](Ejercicio2.png)
![Resultado del Ejercicio2](DiagramaDeFlujo2.png)

## Ejercico 3
**Explicacion:** Solicita dos numeros enteros y determina si el primero es multiplo del segundo usando el residuo de la division(MOD)

´´´Pseudocodigo´´´

Algoritmo Ejercicio10

	// Zona de definicion de variable
	Definir numero Como Entero
	// Zona de entrada de datos
	Escribir " Introduzca un numero"
	Leer numero
	// Zona de procesamiento y salida de datos
	si numero mod 2 = 0 Entonces
		Escribir " Es divisible entre 2"
	 FinSi
		si numero mod 3 = 0 Entonces
			Escribir " es divisible entre 3"
		FinSi
		si numero mod 2 <> 0 Y numero mod 3 <> 0
		Escribir " No es divisible ni por 2 ni por 3"
		FinSi
	
FinAlgoritmo

### Evidencia
![Resultado del Ejercicio3](Ejercicio3.png)
![Resultado del Ejercicio3](DiagramaDeFlujo3.png)

## Ejercicio 4
**Explicacion:** Solicita la edad del usuario y si posee carnet de conducir para determinar si cumple ambas condiciones para alquilar un coche o indicar exactamente cual requisito le falta.

´´´Pseudocodigo´´´

Algoritmo Ejercicio2_Condiciones_Logica

	// Zona de definicion de variable
	Definir edad Como Entero
	Definir licencia Como Caracter
	// Zona de entrada de datos
	Escribir " Introduzca su edad"
	Leer edad
	Escribir "Cuenta con carnet de conducir"
	Leer licencia
	// Zona de procesamiento y salida  de datos
	si (edad >= 18) Y (licencia = "si") Entonces
		Escribir " Puede alquilar el coche"
	SiNo
		si licencia = "no" Entonces
			si edad < 18 Entonces
				Escribir "No puede alquilar, debido a que no es mayor de edad y no cuenta con el carnet"
			SiNo
				Escribir "No puede alquilar debido a que le falta el carnet"
			FinSi
		SiNo
			Escribir "No puede alquilar debido a que no es mayor de edad"
		FinSi
	FinSi
	
FinAlgoritmo

## Evidencia
![Resultado del Ejercicio4](Ejercicio4.png)
![Resultado Ejercicio4](DiagramaDeFlujo4.png)

## Ejercicio 5
**Explicacion:** Solicita una contraseña en bucle MIENTRAS hasta ingresar "contraseña123", concediendo el acceso o contando los intentos fallidos para mostrarlos al final.

´´´Pseudocodigo´´´

Algoritmo Ejercicio4_BucleMIENTRASconValidacion

	// Zona de definicion de variable
	Definir password Como caracter
	Definir IntentosFallidos Como Entero
	
	// Zona de entrada y procesamiento de datos
	password <-  " "
	IntentosFallidos <- 0
	Mientras password <> "contraseña123" Hacer
		Escribir " Escriba su contraseña"
		Leer password
		si password = "contraseña123" Entonces
			Escribir "Acceso concebido"
		SiNo
			Escribir "Contraseña incorrecta, intente nuevamente"
			IntentosFallidos <- IntentosFallidos + 1
		FinSi
	FinMientras
	// Zona de salida de datos
	Escribir " Tuvo: " ,IntentosFallidos " intentos."
	
FinAlgoritmo

## Evidencia
![Resultado de Ejercicio5](Ejercicio5.png)
![Resultado de Ejercicio5](DiagramaDeFlujo5.png)


## Ejercicio 6
**Explicacion:**Almacena 8 temperaturas en un arreglo unidimensional y lo recorre mediante ciclos MIENTRAS para calcular el promedio general, identificar la temperatura maxima y minima, y contar cuantas superan la media.

´´´Pseudocodigo´´´

Algoritmo Ejercicio6_Lista_RecorridoYBusqueda

	// Zona de definicion de variable
	Definir  temperatura Como Real
	Definir i Como Entero
	Definir TempMax Como Real
	Definir TempMin Como Real
	Definir EncimaMedia Como Entero
	Definir suma Como real
	Definir  media Como real
	Dimensionar temperatura[8]
	// Zona de entrada de datos
	i <- 0
	suma <- 0
	Mientras i < 8 Hacer
		Escribir "Introduzca las temperaturas"
		Leer temperatura[i]
		suma <- suma + temperatura[i]
		i <- i + 1
	FinMientras
	// Zona de procesamiento de datos
	i <- 0
	TempMax <- temperatura[0]
	TempMin <- temperatura[0]
	media <- suma/8
	EncimaMedia <- 0
	Mientras i < 8 Hacer
		si temperatura[i] > TempMax Entonces
			TempMax <- temperatura[i]
		FinSi
			si temperatura[i] < TempMin Entonces
				TempMin <- temperatura[i]
			FinSi
			si temperatura[i] > media Entonces
				EncimaMedia <- EncimaMedia + 1
			FinSi
		i <- i + 1
	FinMientras
	// Zona de salida de datos
	Escribir " La temperatura maxima es: ", TempMax
	Escribir " La temperatura minima es: ", TempMin
	Escribir "Los que estan por encima de la media son: ", EncimaMedia
FinAlgoritmo

## Evidencia
![Resultado del Ejercicio6](Ejercicio6.png)
![Resultado del Ejercicio](DiagramaDeFlujo6.png)

## Ejercicio 7
**Explicacion:** Calcula el numero mas alto de un arreglo de 10 enteros aleatorios(1 a 50) mediante una funcion que recibe el arreglo.

´´´Pseudocodigo´´´

Funcion resultado <- NumeroAlto(numero Por Referencia,tam)

	Definir i Como Entero
	Definir resultado Como Entero
	resultado <- numero[0]
	Para i = 0 Hasta tam-1 Con Paso 1 Hacer
		si numero[i] > resultado Entonces
			resultado <- numero[i]
		FinSi
	FinPara
FinFuncion

Algoritmo Ejercicio3

	Definir lista Como Entero
	Definir tam Como Entero
	Definir i Como Entero
	Definir mayor Como Entero
	Dimensionar lista[10]
	tam <- 10
	Para i <- 0 Hasta tam - 1 Con Paso 1 Hacer
		lista[i] <- Aleatorio(1,50)
		Escribir lista[i]
	FinPara
	mayor <- NumeroAlto(lista,tam)
    Escribir "El numero mas alto es: ", mayor

FinAlgoritmo

## Evidencia
![Resultado del Ejercicio7](Ejercicio7.png)
![Resultado del Ejercicio7](DiagramaDeFlujo7.png)


## Ejercicio 8
**Explicacion:** Genera una matriz de 5x7 con valores aleatorios (10 a 50) y usa una funcion con parametro POR REFERENCIA para encontrar el valor maximo y devolver su posicion.

´´´Pseudocodigo´´´

Funcion Posicion <- BuscarMayor(matriz Por Referencia,Filas,Columnas)

	Definir posicion Como Caracter
	Definir fila como entero
	Definir columna Como Entero
	Definir FilaMax Como Entero
	Definir ColumnaMax Como Entero
	Definir Mayor Como Entero
	
	FilaMax <- 0
	ColumnaMax <- 0
	Mayor <- matriz[0,0]
	Para fila <- 0 Hasta Filas-1 Con Paso 1 Hacer
		Para columna <- 0 Hasta Columnas -1 Con Paso 1 Hacer
			si matriz[fila,Columna] > mayor Entonces
				mayor <- matriz[fila,columna]
				FilaMax <- fila
				ColumnaMax <- columna
			FinSi
		FinPara
	FinPara
	Posicion <- "[" + ConvertirATexto(FilaMax) + " , " + ConvertirATexto(ColumnaMax) + "]"
FinFuncion

Algoritmo Ejercicio4

	Definir posicion Como Caracter
	definir fila Como Entero
	Definir columna Como Entero
	Definir Filas Como Entero
	Definir Columnas Como Entero
	Definir matriz Como Entero
	Dimensionar matriz[5,7]
	
	Filas <- 5
	Columnas <- 7
	Para fila <- 0 Hasta Filas - 1 Con Paso 1 Hacer
		Para columna <- 0 Hasta Columnas - 1 Con Paso 1 Hacer
			matriz[fila,columna] <- Aleatorio(10,50) 
		Escribir Sin Saltar matriz[fila,columna], " "
	FinPara
	Escribir " "
FinPara
posicion <- BuscarMayor(matriz,Filas,Columnas)
	Escribir"La posicion del numero alto es: ", posicion
	
FinAlgoritmo

## Evidencia
![Resultado de Ejercicio8](Ejercicio8.png)
![Resultado del Ejercicio8](DiagramaDeFlujo8.png)


##Ejercicio 9
**Explicacion:** Llena una matriz de 5x7 con valores aleatorios(10 a 50) y recorre sus filas y columnas con bucles PARA anidados para sumar cada fila.

´´´Pseudocodigo´´´

SubProceso SumaFila <- SumarFilas(matriz,filas,columnas)

	Definir SumaFila Como Caracter
	Definir SumaTotal Como Entero
	Definir i Como Entero
	Definir j Como Entero
	
	SumaFila <- ""
	
	Para i <- 0 Hasta filas - 1 Con Paso 1 Hacer
		SumaTotal <- 0
		Para j <- 0 Hasta columnas - 1 Con Paso 1 Hacer
			SumaTotal <- SumaTotal + matriz[i,j]
		FinPara
		SumaFila <- SumaFila + ConvertirATexto(SumaTotal) + " "
	FinPara
FinSubProceso

Algoritmo Ejercicio5

	Definir resultado Como Caracter
	Definir filas Como Entero
	Definir columnas Como Entero
	Definir matriz como entero
	Definir i Como Entero
	Definir j Como Entero
	Dimensionar matriz[5,7]
	
	filas <- 5
	columnas <- 7
	
	Para i <- 0 Hasta filas - 1 Con Paso 1 Hacer
		Para j <- 0 Hasta columnas - 1 Con Paso 1 Hacer
			matriz[i,j] <- Aleatorio(10,50)
			Escribir Sin Saltar matriz[i,j]," "
		FinPara
		Escribir " " 
	FinPara
	resultado <- SumarFilas(matriz,filas,columnas)
	Escribir "La suma de cada fila es: ", resultado
	
FinAlgoritmo

## Evidencia
![Resultado del Ejercicio9](Ejercicio9.png)
![Resultado del Ejercicio9](DiagramaDeFlujo9.png)
