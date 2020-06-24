Welcome to the best Portafolio-CE-2103 wiki!


# Memory Management

## Sistema operativo

**Funciones principales (De alto nivel):**  
* Provee una API (Application Programming Interface) para desarrolladores  
* Controla todos los recursos de la máquina  

**Funciones principales:**  
* Manejo de procesos  
* Manejo de memoria (Código):  
⮕ La parte del sistema operativo encargada se llama "Memory Manager" 
⮕ A nivel de programación cada programa en ejecución o proceso tiene una estructura para su memoria, este diseño puede depender del lenguaje de programación en el que sea escrito, pero conceptualmente es similar.   
⮕ Existen varios enfoques sobre cómo manejar la memoria apropiadamente:  
     * No separar de la memoria física 
     * Espacios de dirección
     * Memoria Virtual  
* Manejo de archivos y discos  
* Manejo de Input/Output (I/O)  

## Stack and Heap Memory

### Stack 
Es una estructura dinámica de datos que almacena la información sobre las subrutinas activas de un programa en ejecución. Cuando hacemos una llamada a una función, un bloque en el tope de la pila es reservado para guardar las variables locales junto con algunos datos necesarios para garantizar el funcionamiento adecuado de la estructura (como la dirección a la que tendrá que retornar el hilo de ejecución cuando termine la función). Después de retornar, el bloque de la pila que ocupaba el llamado, se libera para poder utilizarse más adelante de ser necesario.    
Se llama pila de ejecución porque es una estructura de datos que funciona bajo el concepto de LIFO (last in first out). Esto hace que sea más sencillo mantener el control de los bloques que deben ser liberados, puesto que será aquel que esté en el tope de la pila.  



### Heap
Es una estructura dinámica de datos utilizada para almacenar datos en ejecución. A diferencia de la pila de ejecución que solamente almacena las variables declaradas en los bloques previo a su ejecución, el heap permite reservar memoria dinámicamente, es decir, es el encargado de que la "magia" de la memoria dinámica ocurra. Las variables globales y estáticas también son almacenadas en él.  
Como esta estructura de datos no sigue ninguna metodología, es un poco complicado mantener el control de los bloques de memoria reservados puesto que se pueden ocupar y liberar espacios en cualquier momento.  
  
![](https://i.stack.imgur.com/HOY4C.png)

## Punteros
Un puntero es un tipo de datos cuyo valor es una dirección de memoria.  
Cuando una variable de tipo puntero tiene almacenada una dirección de memoria, se dice que «apunta» al valor que está en esa dirección.

### Declaración de punteros

`#include <stdio.h>

int main () {

   int  var = 20;   /* actual variable declaration */
   int  *ip;        /* pointer variable declaration */

   ip = &var;  /* store address of var in pointer variable*/

   printf("Address of var variable: %x\n", &var  );

   /* address stored in pointer variable */
   printf("Address stored in ip variable: %x\n", ip );

   /* access the value using the pointer */
   printf("Value of *ip variable: %d\n", *ip );

   return 0;
}
'

**Resultado:**  

'
Address of var variable: bffd8b3c  
Address stored in ip variable: bffd8b3c  
Value of *ip variable: 20  
`

## Garbage Collector
* Algunos lenguajes como Java tienen Garbage Collector automatizado  
* Normalmente funciona en dos fases:  
⮕ Fase de marcado: Revisa si las celdas están siendo referenciadas o no  
⮕ Fase de reclamo: Todas las celdas marcadas son retornadas al "memory pool"   

***


# UML, Patrones y Calidad de Software

### UML  
Tres tipos de modelos:  
• Modelo funcional  
• Modelo objeto  
• Modelo dinamico  
  
Cada uno se compone por un conjunto de diagramas  

**Casos de uso**  
• Especifica la comunicación y el comportamiento de un sistema mediante su interacción con los usuarios y/u otros sistemas.  
• Tiene un diagrama y especificaciones
  
**Modelo funcional:**  
Es usado para capturar comportamientos del sistema, subsitema, clase o componente  
El caso de uso tiene un diagrama y especificaciones

![](https://ingsotfwarekarlacevallos.files.wordpress.com/2015/07/8.png)

![](https://miro.medium.com/max/792/0*Argi8t1Gtl7lE-3d.png)

## OOP (Object Oriented Paradigm)

Se define como un paradigma de la programación, una manera de programar específica, donde se organiza el código en unidades denominadas clases, de las cuales se crean objetos que se relacionan entre sí para conseguir los objetivos de las aplicaciones. 
 
**Objeto:**  
Se caracteriza por dos cosas:  
• Cualidades  
• Comportamientos  
Todos los objetos son referencias  

**Abtracción:**  
Tomar algo complicado y expresarlo en términos propios // Modelar en base a conceptos básicos  

**Encapsulamiento:**  
Privar los atributos de ser cambiados, solo leídos  
• Todos los atributos de los objetos deben ser private  

**Modificadores de acceso:**  
• Public:  
• Private:  
• Protected:  
• Friendly… nada:

**Overload:**  
Dos métodos con el mismo nombre, pero diferentes parámetros  
  
**Polimorfismo**  
Definir clases diferentes que tienen metodos iguales, pero se comportan diferente
  
**Código:**  
Crear clases que sirvan de “molde” para crear objetos en la clase principal con aquellos atributos. Clases = Moldes de los objetos  

## Calidad de Software

Asegurar que el software realice su funcion correctamente y de la manera más óptima posible (costo, tamaño, rendimiento, etc).  

Proceso eficiente: Seguimiento detallado durante la creación del software (comunicación con el cliente).  
Buen proceso ⮕ mejor calidad de producto    

### Factores importantes para asegurar calidad de software: 
 
**Quality Control (QC):**  Evaluar un producto desarrollado y sus etapas  

**Quality Assurance (QA):** Asegurar que el proceso de creación del producto es adecuado  

**Testing:** Medida que verifica la calidad del producto final y sus etapas, ejecutándolo. Existen herramientas automatizadas. No se debe dejar hasta el final.    
* Black Box:  
* White Box:  

**Framework vs Toolkit:**  


**International Standard Organization (ISO):**  Grado de satisfaccion de requerimientos funcionales y no funcionales de un software.  
La organización se encarga de promover los parámetros y normas que deben cumplir la fabricación, comunicación y comercio de varias ramas industriales y que sirven también para la calidad de los procesos productivos, control de las empresas y de las organizaciones internacionales que se dedican al perfeccionamiento de la calidad y seguridad de productos en el mundo.  

**ISO/IEC 9126-1 Software Quality**  
![External and Internal Quality of ISO/IEC 9126-1](https://www.researchgate.net/profile/Ali_Ameen2/publication/319077177/figure/fig4/AS:526413607911424@1502518192208/ISO-9126-quality-model-for-external-and-internal-quality-characteristics-and.png)

Cómo evitar que el software se complique?  

## Algoritmos

Sistema de resolución sistemática de problemas  

* Se puede representar por pseudocódigo, diagramas de flujo, etc...   
* Cada paso es definido con precisión  
* Siempre con la misma entrada produce la misma salida  

Big-O:  
 

## Algoritmos de Búsqueda  

### Binary Search:  

### Interpolation Search  

### Hashing  

### Pathfinding  


## Backtracking
  Se trata de un algoritmo o técnica de resolución de problemas recursivamente, intenrando contruir una solcuión incrementalmente, parte por parte, removiendo aquellas soluciones que no se consideran óptimas


### Por fuerza bruta
  Se consideran todas las soluciones posibles


## Algoritmos Heurísticos

### Algoritmos Géneticos

* Se inspiran en los procesos de evolución biológica  
* Algoritmos de búsqueda adaptativos  
* Representan una especie de algoritmo de explotación inteligente  
* No son directamente aleatorios. Utilizan información histórica  

![](https://miro.medium.com/max/1400/1*BYDJpa6M2rzWNSurvspf8Q.png)

**Fenotipo:**  
Características observables del individuo.  

**Genotipo:** 
Código genético que determina las características del individuo  

**Técnicas para elegir padres:**  
* Wheel Selection  

***

## Web Application Server
Despliega en el cliente el resultado de la ejecucion
Servidor que ejecuta apps web
## Web Server
Informacion o paginas estaticas
Albergan contenido html y lo despliega el cliente por http

## Web Frameworks
Un entorno de trabajo o framework, es un conjunto estandarizado de conceptos, prácticas y criterios para enfocar un tipo de problemática particular que sirve como referencia, para enfrentar y resolver nuevos problemas de índole similar. 
Es un framework diseñado para apoyar el desarrollo de sitios web dinámicos, aplicaciones web y servicios web. Este tipo de frameworks intenta aliviar el exceso de carga asociado con actividades comunes usadas en desarrollos web. Por ejemplo, muchos framework proporcionan bibliotecas para acceder a bases de datos, estructuras para plantillas y gestión de sesiones, y con frecuencia facilitan la reutilización de código.