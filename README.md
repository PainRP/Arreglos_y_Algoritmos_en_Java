# Reporte de Ingeniería Inversa: introduction-0.0.1-SNAPSHOT.jar



## 1\. Proceso de Decompilación



**Herramienta utilizada:** Enhanced Class Decompiler 3.5.1 (extensión de Eclipse).



**Procedimiento:** Se cargó el archivo JAR en el IDEk para inspeccionar el bytecode transformado a código fuente Java.


<details>
<summary> Evidencias: </summary>

1.
![Captura de pantalla 1](docs/decompilacion1.png)
2.
![Captura de pantalla 2](docs/decompilacion2.png)
3.
![Captura de pantalla 3](docs/decompilacion3.png)
4.
![Captura de pantalla 4](docs/decompilacion4.png)

</details>

**2. Análisis de Clases y Operaciones**

Paquete: umg.edu.gt.data_structure.array
    La mayoria son formas de ordenar un array, excepto uno, que es de sumar.

### Clases
**1. BubbleSort.class**

El Bubble Sort usa dos ciclos y una bandera para no trabajar de más: el ciclo anidado compara el valor actual con el siguiente hasta el límite n−1−i y, si el actual es mayor, hace un intercambio usando una variable temp para mover los valores y levanta la bandera. Si al terminar una vuelta la bandera sigue abajo porque no hubo cambios, el algoritmo entiende que ya todo está ordenado y detiene el ciclo principal, ahorrando procesos innecesarios.

<details> <summary>Mi explicación personal (La explicación con mis palabras)</summary>

El bubble sort funciona con dos ciclos y una bandera que va a servir para indicar cuando ya no se hacen cambios en una iteración del ciclo anidado permitiendo que pase a otro ciclo el principal.

Este va realiza el cambio en el ciclo anidado que va a tener como limite el n-1-i que es el tamaño del array menos el índice del primer ciclo, haciendo que nunca haga cosas de más.

Para este tipo de ordenamiento se requiere también de una variable temp para realizar el cambio, si se comprueba que el valor del índice que se esta comprobando es mayor al del siguiente se realiza el cambio si este no lo es, la bandera se queda agachada cambiando de ciclo en el principal, pero si este es mayor el cambio es de la siguiente manera, la variable temp va a ser igual a valor del índice comprobado, en el índice comprobado se va copiar el valor del siguiente, y en el siguiente índice se va a copiar el valor del temp, y la bandera se alza para continuar con los ciclos del anidado, los valores terminando en un intercambio.

</details>

#### Fragmento de código

```java
for (int j = 0; j < n - 1 - i; ++j) {
	if (arr[j] > arr[j + 1]) {
		int temp = arr[j];
		arr[j] = arr[j + 1];
		arr[j + 1] = temp;
		swapped = true;
	}
}
```

**2. MergeSortDemo.class**

El Merge Sort divide el arreglo a la mitad usando un punto medio (mid) y recursión hasta llegar a lo más mínimo, para luego ordenar y juntar todo mediante el método merge. En este proceso, se comparan los elementos de las mitades izquierda y derecha usando tres índices (i, j, k): el que sea menor se copia al arreglo principal y se avanza su posición. Al final, un par de ciclos while adicionales se encargan de vaciar cualquier elemento que haya quedado pendiente en alguno de los lados, logrando que el arreglo se reconstruya totalmente ordenado desde el call-stack.

<details> <summary>Mi explicación personal (La explicación con mis palabras)</summary>
El merge sort funciona con dos métodos mergeSort y merge, cada uno tiene una función importante.

mergeSort en este se comprueba que el array sea mayor a 1, si este cumple la condición, entonces se mira cual es la mita del array de manera entera (5/2 = 2 o 3, creo que suele ser redondeado hacía abajo) y se guarda en una variable "mid", una vez hecho eso, se necesitan de dos arrays "izquierda" y "derecha", cada uno de estos va a ser una copia del array principal, solo que cada uno pues va a tomar un lado del array, esto se logra gracias al "mid".

Después se usa la recursión para llegar al minimo posible y se van resolviendo del último creado hasta el primero (call-stack).

merge este es el método donde se ordena cada uno de los arrays creados por mergeSort.

En este se va a necesitar de 3 variables enteras (i,j,k) y 3 ciclos while.

El primer ciclo while va a ser ejecutado siempre y cuando i sea menor a la parte izquierda y j sea menos a la parte derecha; dentro de este ciclo se va a encontrar un condicional, donde se va a ver si izquierda con el indice i es menor o igual a derecha indice j, si esto es cierto, al array principal o el que se este uniendo se va a igualar al de la izquierda y cada uno de sus indices se le incremente en 1 (i y k pasa de 0 a 1, j queda igual).

Si la condición falla en vez de ser izquierda es derecha (j y k pasan de 0 a 1, i queda igual, esto depende si es el primer ciclo o no, si no pues pasan de donde esta al siguiente, puede que k este ya 3 y j en 0) una vez i o j sean mayores a su lado (i = izquierda y j = derecha), se acaba el primer bucle while, y siguen dos bucles while, los dos hacen lo mismo, solo que para cada lado, el que se vaya a utilizar va a ser el que no haya superado a su lado.

Todo eso no ocurre con un array grande, si no que va de lo más chiquito al grande (básicamente, el call-stack)
</details>

```java
int i = 0;
int j = 0;
int k = 0;

		while (i < left.length && j < right.length) {
			if (left[i] <= right[j]) {
				a[k++] = left[i++];
			} else {
				a[k++] = right[j++];
			}
		}

		while (i < left.length) {
			a[k++] = left[i++];
		}

		while (j < right.length) {
			a[k++] = right[j++];
		}
```

**3. QuickSort.class**

El QuickSort usa los métodos quickSort y partition para ordenar mediante un pivote. En partition, se toma el último elemento como pivote y, con un ciclo y un índice i, se mueven todos los números menores a la izquierda mediante intercambios con una variable temporal; al final, el pivote se coloca en su lugar definitivo (i + 1) y se devuelve ese índice. Luego, el método principal aplica recursión para repetir el proceso en las sublistas izquierda (pivotIndex - 1) y derecha (pivotIndex + 1), logrando que cada elemento quede en su posición correcta basándose en esos pivotes.

<details> <summary>Mi explicación personal (La explicación con mis palabras)</summary>
Al igual que mergeSort este cuenta con dos métodos, quickSort y partition.

quickSort, este funciona de una manera similar al de mergeSort, primero va a comprobar que el bajo sea menor al alto, si esto se cumple va a incializar una variable llamada pivotIndex (un indice que va a estar pivoteando), este va a ser igual al valor que retorne la función partition (un int).

Luego se recurre a la recursión, uno donde se utiliza la variable pivotIndex como alto, solo que se pone como pivotIndex-1 y luego se utiliza como bajo, solo que como pivotIndex+1.

partition este método lo que hace es ordenar el array, va agarrar el valor del indice más alto y lo va a asignar a una variable pivot, luego se inicializa la variable i y se le asigna el valor bajo-1 () y se inicializa una variable j.

Se incia un ciclo for que dice que j es igual a bajo y va a seguir mientras j sea menor a alto, y va de 1 en 1; al iniciar este ciclo se tiene un condicional que se va activar si el valor del indice j es menor o igual a la variable pivot, si es igual se va activar y se le va a incrementar a i en 1.

Se incializa una variable temporal asigandole el valor del indice i (por ejemplo en la primera ejecución de este condicional seria 1) a al indice i se le va asigar el valor del indice j y al indice j se le asigna el valor temporal, una vez haya terminado el ciclo for, se continua la función.

A la variable j se le va a asignar el valor del indice i + 1, al indice i+1 se le asigna el valor del alto, al indice de alto se le asigna j y la función devuelve i+1.

Al ejecutar este deja un valor pivote que ya esta ordenado y se usa como pivote valga la redundancia para aplicar los algoritmos e ir avanzando hasta que se haya ordenado y se usa su indice como base para seguir aplicando los algoritmos.
</details>

```java
    int pivot = arr[high];
		int i = low - 1;

		int j;
		for (j = low; j < high; ++j) {
			if (arr[j] <= pivot) {
				++i;
				int temp = arr[i];
				arr[i] = arr[j];
				arr[j] = temp;
			}
		}

		j = arr[i + 1];
		arr[i + 1] = arr[high];
		arr[high] = j;
		return i + 1;
```

**4. SumArray.class**

Este pues es un algoritmo para sumar los valores de un array, va a utilizar dos variables enteras, total y var4 (que es la cantidad de elementos que tiene el array), un array de enteros que es una copia del array que se le envia al método.

Después se tiene un ciclo que como contador usa la variable var5 y va a llegar a un numero antes que var4 (osea el indice máximo del array).

Dentro del for se va a inicializar una variable n que se le asigna el valor del indice var5 y luego se le suma a total.

Una vez termina el ciclo, retorna total.

```java
int total = 0;
		int[] var3 = nums;
		int var4 = nums.length;

		for (int var5 = 0; var5 < var4; ++var5) {
			int n = var3[var5];
			total += n;
		}

		return total;
```

**5. app.class**

 este como tal es el main, solo porque java es raro, y todo debe de estar en una clase, lo agrego con el resto de clases; en este lo que se realiza es las instancias de las demás clases y se hacen pruebas de que cada clase anteriormente explicadas funcionan.

```java
int[] arr1 = new int[]{10, 7, 8, 9, 1, 5};
		quick.quickSort(arr1, 0, arr1.length - 1);
		int[] arr2 = arr1;
		n = arr1.length;

		for (int var11 = 0; var11 < n; ++var11) {
			int n = arr2[var11];
			System.out.print(n + " ");
		}

```

## 2. Ejercicio algorítmico
**1. Algoritmo en pseudocódigo**
```pseudicódigo
 int [] numeros;
int max2, max, min2,min;


for each num in  números
{
	if max = null
		max = num

	else if num > max
		max2 = max
		max = num

	else if num < max && num > max2
		max2 = num

	if min = null  
		min = num

	else if num < min 
		min2 = min
		min = num

	else if num > min && num < min2
		min2 = num

}
```

**2. Explicación breve**

Utiliza un for each por lo que va a pasar por cada elemento del array, y por cada iteración, se realizan comprobaciones para guardarse o no en una de las 4 variables

**3. Análisis de complejidad**

Tiempo O(n)
Espacio O(1)
