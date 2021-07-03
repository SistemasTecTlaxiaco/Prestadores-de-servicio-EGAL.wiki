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