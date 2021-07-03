![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Portada%20Arquitectura.png)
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


# PARTICIPANTES DEL PROYECTO
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Participantes.PNG)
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
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Carpeta%20de%20im%C3%A1genes/grafo.png)
### 3.	Utilizar las fórmulas matemáticas para determinar la complejidad para poder determinar cuantos casos de prueba se debe hacer al login.
Es momento de utilizar una formula matemática para poder determinar el numero de casos de prueba.
Calculo de la complejidad ciclomática
A partir de un grafo de control G= (N, V), donde N es un conjunto de nodos y V un conjunto de arcos entre los nodos, se calcula la complejidad ciclomática. 
Sea a: numero de arcos y n: número de nodos; entonces la complejidad ciclomática o número ciclomático se define como:
**v(G)=a-n+2**
En nuestro caso, el numero de nodos es de 7, y el numero de aristas es de 8; entonces al utilizar la formula que se definió anteriormente quedaría de esta forma:
_v(G)=8-7+2= 3_
Se ha obtenido el resultado 3, entonces podemos decir que hay 3 caminos para poder accesar al sistema.

### 4.	Dar de alta una cuenta de Test rail para capturar el Caso de Prueba (Test case).
### 5.	Redactar el test case en Test Rail.
# RESULTADOS
### 6.	Se debe de correr el test case, si hubiese algún error se capturan una incidencia en GitHub en el tablero de Kanban y se debe de asignar el bug a algún miembro del equipo y arreglarlo.
Cada uno de los casos que se definieron en el paso anterior fueron registrados mediante el sistema Test Rail, en seguida se muestra la secuencia de pasos que se siguió para realizar el testeo. Lo primero que se debe de realizar es crear un nuevo proyecto en la cual se quedaran almacenados los datos que se vayan obteniendo sobre las pruebas.