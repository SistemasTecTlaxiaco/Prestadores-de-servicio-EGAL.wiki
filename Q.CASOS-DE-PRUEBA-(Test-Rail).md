![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Portada%20Arquitectura.png)
# ÍNDICE
### TABLA DE ILUSTRACIONES

### INTRODUCCIÓN
### PARTICIPANTES DEL PROYECTO
### ALCANCE DE LA ARQUITECTURA
### OBJETIVOS DE LA ARQUITECTURA
### INTERFAZ GRÁFICA
### DUAGRAMA DE CLASES
### DIAGRAMA DE SECUENCIA
### VISTA DE DATOS (DIAGRAMA RELACIONAL)
### DIAGRAMA DE COMPONENTES
### DIAGRAMA DE ESTADOS
### DIAGRAMA DE DESPLIEGUE
### MODELO VISTA CONTROLADOR
### CONCLUSIONES
### BIBLIOGRAFÍA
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
# ALCANCE DE LA ARQUITECTURA
La estructura está basada principalmente en los requisitos funcionales y no funcionales, que se definieron en prácticas anteriores con la finalidad de conocer las necesidades del cliente. Este sistema será implementado en una aplicación móvil, para cual se debe crear una cuenta ingresando los siguientes datos (nombre, correo electrónico y contraseña), o la otra opción es que se registren con su cuenta de Google. Una vez que ya se hay registrado se necesita ingresar otros datos adicionales como (ubicación, ocupación, jornada laboral) y en caso de ser estudiante ingresar (nombre de la escuela, y si cuenta con un título profesional o no). La arquitectura se empleará en un ambiente cliente/servidor, en el que las tareas se reparten entre los proveedores de recursos o servicios, llamados servidores, y los demandantes, llamados clientes. Un cliente realiza peticiones a otro programa, el servidor, quien le da respuesta.
# OBJETIVOS DE LA ARQUITECTURA