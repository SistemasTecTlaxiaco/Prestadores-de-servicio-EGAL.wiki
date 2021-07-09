![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Portada%20Arquitectura.png)
# ÍNDICE
### TABLA DE ILUSTRACIONES
### TABLAS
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
### Ilustración 1: Bienvenida	
### Ilustración 2: Registrarse	
### Ilustración 3: Iniciar sesión con Google	
### Ilustración 4: Ubicación	
### Ilustración 5: Trabajador	
### Ilustración 6: Estudiante	
### Ilustración 7: Foto de perfil	
### Ilustración 8: Ofertas de empleo	
### Ilustración 9: Detalles del empleo	
### Ilustración 10: Icono de usuario	
### Ilustración 11: Menú desplegable	
### Ilustración 12: Mensajes enviados y recibidos	
### Ilustración 13: Ventana de búsquedas	
### Ilustración 14: Cerrar sesión	
### Ilustración 15: Diagrama de clases	
### Ilustración 16: Diagrama de secuencia	
### Ilustración 17: Vista de datos (Diagrama relacional)	
### Ilustración 18: Diagrama de componentes	
### Ilustración 19: Diagrama de estados	
### Ilustración 20: Diagrama de despliegue	
### Ilustración 21: Método de vista controlador	
# TABLAS
### Tabla 1: Participantes del proyecto	
### Tabla 2: Objetivos de la arquitectura	
# INTRODUCCIÓN
A través del presente documento se pretende informar sobre todos los puntos generales de la plataforma desde el punto de vista de la arquitectura, teniendo como base el modelo de VISTA CONTROLADOR, y de esa manera se puede ver los alcances del proyecto para posibles mejoras. Se consideran todos 
los requisitos, mockups y objetivos que se han venido trabajando hasta la fecha actual, validando cada aspecto con el cliente para conocer su punto de vista y de esa manera hacer cambios o agregar ciertas cosas de modo que el cliente esté satisfecho. Cada integrante cumplió con su debido trabajo.
# PARTICIPANTES DEL PROYECTO
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Participantes.PNG)
# ALCANCE DE LA ARQUITECTURA
La estructura está basada principalmente en los requisitos funcionales y no funcionales, que se definieron en prácticas anteriores con la finalidad de conocer las necesidades del cliente. Este sistema será implementado en una aplicación móvil, para cual se debe crear una cuenta ingresando los siguientes datos (nombre, correo electrónico y contraseña), o la otra opción es que se registren con su cuenta de Google. Una vez que ya se hay registrado se necesita ingresar otros datos adicionales como (ubicación, ocupación, jornada laboral) y en caso de ser estudiante ingresar (nombre de la escuela, y si cuenta con un título profesional o no). La arquitectura se empleará en un ambiente cliente/servidor, en el que las tareas se reparten entre los proveedores de recursos o servicios, llamados servidores, y los demandantes, llamados clientes. Un cliente realiza peticiones a otro programa, el servidor, quien le da respuesta.
# OBJETIVOS DE LA ARQUITECTURA

# INTERFAZ GRÁFICA
## Mockups en Adobe XD
### Vista general inicial
Al principio se muestra una interfaz con el logo de la aplicación y en seguida las opciones de crear una cuenta,
o registrarse con Google.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Principal.png)

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup1.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup2.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup3.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup4.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup5.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup6.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup7.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup8.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup10.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup11.PNG)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Mockup11.PNG)

# DIAGRAMA DE CLASES
Los diagramas de clases son un tipo de diagrama de estructura porque describen lo que debe estar presente en el sistema que se está modelando, en este caso el diagrama de clase de nuestro proyecto quedo de la siguiente manera:
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Diagrama%20de%20clases.png)
# DIAGRAMA DE SECUENCIA
El diagrama de secuencia es un tipo de diagrama usado para modelar interacción entre objetos en un sistema según sea su funcionalidad de dicho sistema, en este caso el diagrama de secuencias del proyecto es el siguiente:
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Diagrama%20de%20secuencia.png)
# VISTA DE DATOS (DIAGRAMA RELACIONAL)
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Diagrama%20relacional.jpg)
# DIAGRAMA DE COMPONENTES
El diagrama de componentes UML representan las relaciones entre los componentes individuales del sistema mediante una vista de diseño estática. Pueden ilustrar aspectos de modelado lógico y físico.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Diagrama%20de%20componentes.png)
# DIAGRAMA DE ESTADOS
El diagrama de estados muestra los estados por los que pasa una máquina de estados finitos, es decir, un modelo de comportamiento que consiste en acciones y estados o transiciones a otros estados. El diagrama proporciona un estado inicial y uno final, así como al menos un estado intermedio para cada objeto. El diagrama de estado permite, de este modo, representar el ciclo de vida completo de cualquier sistema, subsistema o componentes o clases de este.
En este caso nuestro sistema el usuario entra a la página y si ya está registrado entra con su usuario y contraseña y si no se va a la opción de registrase y ahí podrá crear su cuenta otorgando sus datos personales, ya que tenga la cuenta creada podrá iniciar sesión en donde podrá visualizar los servicios que se ofrecen.
Y si no encuentra el que está buscando podrá buscar un servicio en específico también podrá solicitar el servicio, realizar el pago respectivo del servicio solicitado, gestionar los servicios y visualizar si su servicio ya fue realizado o está en proceso de realizarse.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Diagrama%20de%20estados.png)
# DIAGRAMA DE DESPLIEGUE
Los diagramas de despliegue se utilizan para visualizar los procesadores nodos/dispositivos de hardware de un sistema, los enlaces de comunicación entre ellos y la colocación de los archivos de software en ese hardware.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Diagrama%20de%20despliegue.png)
# MODELO VISTA CONTROLADOR
MVC es una propuesta de arquitectura del software utilizada para separar el código por sus distintas responsabilidades, manteniendo distintas capas que se encargan de hacer una tarea muy concreta, lo que ofrece beneficios diversos.
Su fundamento es la separación del código en tres capas diferentes, acotadas por su responsabilidad, en lo que se llaman Modelos, Vistas y Controladores, o lo que es lo mismo, Model, Views & Controllers, si lo prefieres en inglés.
### Modelos
Es la capa donde se trabaja con los datos, por tanto contendrá mecanismos para acceder a la información y también para actualizar su estado. Los datos los tendremos habitualmente en una base de datos, por lo que en los modelos tendremos todas las funciones que accederán a las tablas y harán los correspondientes selects, updates, inserts, etc.
### Vistas
Las vistas, como su nombre nos hace entender, contienen el código de nuestra aplicación que va a producir la visualización de las interfaces de usuario, o sea, el código que nos permitirá renderizar los estados de nuestra aplicación en HTML. En las vistas nada más tenemos los códigos HTML y PHP que nos permite mostrar la salida.
### Controladores
Contiene el código necesario para responder a las acciones que se solicitan en la aplicación, como visualizar un elemento, realizar una compra, una búsqueda de información, etc.En realidad es una capa que sirve de enlace entre las vistas y los modelos, respondiendo a los mecanismos que puedan requerirse para implementar las necesidades de nuestra aplicación. Sin embargo, su responsabilidad no es manipular directamente datos, ni mostrar ningún tipo de salida, sino servir de enlace entre los modelos y las vistas para implementar las diversas necesidades del desarrollo.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL-/blob/fe9d4ad709f73c6526042439302913b257dfecfc/Im%C3%A1genes_wiki/Modelo%20vista%20controlador.png)
# CONCLUSIONES
La arquitectura del software nos proporciona una visión global del sistema a construir, los componentes del software incluyen módulos de programas y varias representaciones de datos que son manipulados por el programa a realizar.
En esta práctica la arquitectura marca decisiones del diseño y proporciona los mecanismos para evaluar los beneficios de la estructura del sistema.
Una vez de haber desarrollado la documentación de la arquitectura de software, podemos concluir con una buena interfaz, con la definición y el alcance que la arquitectura tendrá, además se presentan los componentes necesarios para tener una buena interfaz con funcionalidad de sus ventanas, herramientas y demás opciones, también se relacionado un gestor de base de datos, con sus componentes, las vista de casos de uso generados en Enterprise Architect, en el cual se trabajaron el registro del usuario, el perfil del mismo, diagramas de clases.
# BIBLIOGRAFÍA
*BLOG CREATELY. (15 de Junio de 2020). Recuperado el 18 de Abril de 2021, de https://creately.com/blog/es/diagramas/tutorial-de-diagrama-de-despliegue/
*Gomez,D.(1 de Noviembre de 2008).DOSIDEAS. Obtenido de https://dosideas.com/noticias/metodologias/298-como-documentar-la-arquitectura-de-software
*IONOS.(23 de Septiembre de 2020).Recuperado el 18 de Abril de 2021, de https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/diagrama-de-componentes/
*Vidal, M.C.(s.f.). Departamento de Lenguajes y Sistemas informáticos. Recuperado el 18 de Abril de 2021, de http://www.vc.ehu.es/jiwotvim/IngenieriaSoftware/Teoria/BloqueII/UML-5.pdf



