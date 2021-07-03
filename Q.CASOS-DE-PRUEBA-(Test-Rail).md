
# ÍNDICE
LISTA DE ILUSTRACIONES	
INTRODUCCIÓN	
OBJETIVO DE LA PRÁCTICA	
DESCRIPCIÓN	
MATERIAL	
PROCEDIMIENTO	
RESULTADOS	
CONCLUSIONES	

# TABLA DE ILUSTRACIONES



	
# INTRODUCCIÓN
Para nadie es un secreto que el inmenso mundo del desarrollo de software ha tomado un auge inimaginable y que a medida que avanza, los niveles de complejidad e interoperabilidad de los sistemas informáticos, programas y aplicaciones incrementan y con ellos, las posibilidades de defectos de esos productos. Es por eso, que los proveedores de software están poniendo más atención a los temas de las pruebas de software antes de lanzar sus productos al mercado.
Las pruebas de software (Software Testing) comprenden el conjunto de actividades que se realizan para identificar posibles fallos de funcionamiento, configuración o usabilidad de un programa o aplicación, por medio de pruebas sobre el comportamiento del mismo.
un caso de prueba o test case es un conjunto de condiciones o variables bajo las cuales un analista determinará si una aplicación, un sistema de software (software system), o una característica de éstos es parcial o completamente satisfactoria. Es decir, un caso de prueba es un conjunto de pasos y resultados esperados que se crean a partir de los requisitos del software que se va a probar.
Entonces, para cubrir el software más a fondo y con más detalle, debe crearse al menos un caso de prueba por cada requisito definido y tener en cuenta, todos los elementos de diseño, el uso de todo tipo de datos de entrada/salida y cada comportamiento esperado.
Para lograr que el ciclo de prueba sea fluido y eficiente, los casos de pruebas deben ser escritos de manera clara y compresibles. Además de permitir que se ejecuten para revisar nuevas funcionalidades.
Cuando un caso de prueba finaliza su estado podrá ser:
•	Pasado: si todos los pasos a ejecutar han sido correctos.
•	Fallado: si uno o varios pasos han sido erróneos.
•	Bloqueado: si un caso de prueba anterior bloquea las funciones de los posteriores casos de prueba.
•	N/A: si un caso de prueba definido ya no aplica al haber habido cambios en la funcionalidad o requisitos.
# OBJETIVO DE LA PRÁCTICA
El objetivo primordial para la realización de esta practica es realizar un plan de pruebas para nuestro login para que de esa manera se pueda comprender la relación que existe entre cada uno de los elementos que la conforman.
# DESCRIPCIÓN
En este apartado se describen las actividades realizadas en esta práctica, como primer punto se tiene que leer el documento de como calcular la complejidad ciclomática, después de tiene que diseñar el grafo de login para calcular la complejidad ciclomática por medio de la técnica de las regiones y determinar el número de caminos que ejecuta el login, se debe de utilizar las fórmulas matemáticas para determinar la complejidad ciclomática y determinar cuantos casos de prueba se debe de hacer al login. Una vez hecho todos los pasos anteriores, se crea una cuenta en Test Rail para poder capturar los casos de prueba, ya teniendo la cuenta es momento de redactar el test case.
# MATERIAL
 	GitHub
 	Computadora 
 	Paquete office
 	Navegador de internet
 	Test Rail
# PROCEDIMIENTO
Son todos los pasos que se tienen   que seguir para la realización de la práctica. 
### 1.	Leer el documento para calcular la complejidad ciclomática de login que se diseñó para el acceso al sistema.
Todos los integrantes del equipo nos dimos a la tarea de leer el documento proporcionado por el docente, ya que de esa forma vamos a tener una noción más clara de lo que se va a realizar en esta práctica.
Complejidad
Todo aquel que ha programado sabe que el software puede ser más o menos complejo, dependiendo de la naturaleza del problema y de la implementación particular. También se da cuenta de que el software más complejo origina mas problemas: falla con mayor frecuencia, es mas lento de desarrollar, contienen mas defectos. Si, además de desarrollarlo, ha realizado pruebas, sabe que el software más complejo resulta más difícil de probar.
Ahora bien, la complejidad debida al problema que el software pretende resolver no se podrá reducir. Sin embargo, la complejidad asociada con una implementación particular si se puede analizar y aun reducir.
Una manera de medir la complejidad del software es el uso de la métrica conocida como “complejidad ciclomatica”, propuesta por McCabe y desarrollada a lo largo de los años. 
La complejidad ciclomatica se calcula a través de un grafo de control del software bajo análisis y mide, a grandes rasgos, el numero de caminos independientes que pueden ocurrir en la ejecución, entre el inicio y fin del software.
### 2.	Diseñar el grafo de login para calcular la complejidad por medio de la técnica de las regiones y determinar el numero de caminos que ejecuta el login.
En este apartado primeramente se genera una lista de los pasos que se tienen que seguir para poder accesar al sistema:
Si ya está registrado, pasar al paso 5.
* Registro de usuario
* Validar los campos del formulario
* Si el mensaje que aparece dice: “usuario creado”: se dirige al paso 5 y si el mensaje dice: “el usuario ya existe verifique los campos” se regresa al paso 2.
* Ingresar con usuario y contraseña
* Validar campos 
* Entrar al sistema
Una vez que se han definido los pasos, ahora se prosigue a realizar el grafo correspondiente.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/grafoo.png)
### 3.	Utilizar las fórmulas matemáticas para determinar la complejidad para poder determinar cuantos casos de prueba se debe hacer al login.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/calculo.png)
### 4.	Dar de alta una cuenta de Test rail para capturar el Caso de Prueba (Test case).
Lo primero es entrar al siguiente enlace https://www.gurock.com/testrail/.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/test1.png)

Como siguiente paso proseguimos con nuestro registro como se muestra en la siguiente ilustración.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/registro1.png)

TestRail es una solución de gestión de casos de prueba para aseguramiento de la calidad (QA) y equipos de desarrollo, que está diseñada para ayudar a los usuarios a organizar, gestionar y rastrear el proceso de prueba del software de la empresa. TestRail permite a los usuarios gestionar todos los proyectos de prueba, paquetes, secciones y casos en una sola ubicación. Los casos de prueba se pueden organizar en paquetes y jerarquías y los historiales de casos de prueba completos permiten el seguimiento de todos los cambios para garantizar la transparencia.
### 5.	Redactar el test case en Test Rail.
En esta parte de definen el caso de prueba, en donde aparece la descripción, de igual forma la precondición y la postcondición.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/casos.png)
# RESULTADOS
### 6.	Se debe de correr el test case, si hubiese algún error se capturan una incidencia en GitHub en el tablero de Kanban y se debe de asignar el bug a algún miembro del equipo y arreglarlo.
Cada uno de los casos que se definieron en el paso anterior fueron registrados mediante el sistema Test Rail, en seguida se muestra la secuencia de pasos que se siguió para realizar el testeo. Lo primero que se debe de realizar es crear un nuevo proyecto en la cual se quedaran almacenados los datos que se vayan obteniendo sobre las pruebas.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/proyecto.png)

En seguida se crea una nueva sección para separar las pruebas unas de otras, para que de esa forma sea más fácil la comprensión.

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/secciones.png)

En esta imagen podemos observar que se creado la sección para los casos de uso sobre el login.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/seccio.png)

En la siguiente imagen podemos observar que se ha creado la sección para los casos de uso sobre el formulario de registro.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/secci.png)

En la imagen que se muestra a continuación nos podemos percatar que se ha ingresado los casos de uso correctamente, sobre los cuales nos estamos basando para realizar las pruebas correspondientes de nuestro sistema.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/test_cases.png)

Una vez que se hayan registrado los casos de prueba, se prosigue a añadir los resultados correspondientes en cada unos de los casos respectivos, se describe de manera clara y contundente cada una de las características que se pudieron observar a lo largo del desarrollo de la prueba.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/resul1.png)

Como en la ilustración anterior se obtuvo un caso positivo en la prueba, ahora es necesario e idispensable informar que se requiere de pruebas adicionales, ya que de esa forma se puede determinar el correcto funcionamiento del sistema y que no haya errores mas adelante, cuando ya se haya puesto en ejecución el sistema.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/resul2.png)

Una vez que se han registrado y realizado las pruebas correspondientes en Test Rail, nos muestra una gráfica en la cual podemos observar que tan viable son los estados que se han obtenido al realizar las pruebas.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/grafica.png)
# CONCLUSIONES
Para el desarrollo de esta práctica se diseñó el grafo del login para calcular la 
complejidad del sistema prestadores de servicios, también se hizo uso de una 
plataforma llamada test rail, que nos proporciona la opción de hacer pruebas a 
nuestro sistema. Para garantizar la calidad del proyecto.
El testing de software es una de las actividades más importantes y 
fundamentales en el desarrollo de un proyecto, ya que posibilita los procesos, 
métodos de trabajo y herramientas necesarias para garantizar la calidad de 
cualquier desarrollo. Con el fin de poder detectar a tiempo cualquier error y 
garantizar que el producto cumple con todas las premisas establecidas, 
el testing debe existir en todas las fases de un proyecto: desde la toma de 
requerimientos en cliente, pasando por las reuniones de seguimiento, hasta la 
entrega del producto final. Es más, un proyecto carente de este proceso en todas 
sus fases acaba generando un mayor coste económico y un mayor esfuerzo durante 
la fase de pruebas.

