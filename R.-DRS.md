# INDICE
* LISTA DE FIGURAS
* LISTA DE TABLAS	
* INTRODUCCIÓN	
* PARTICIPANTES EN EL PROYECTO	
* OBJETIVOS DEL SISTEMA
* REQUISITOS DE INFORMACIÓN	
* REQUISITOS FUNCIONALES
* DEFINICÍON DE ACTORES
* CASOS DE USO
* REQUISITOS NO FUNCIONALES
* MATRIZ DE RASTREABILIDAD

# LISTA DE FIGURAS
### Ilustración 1: Requisitos  funcionales
### Ilustración 2: Definición de actores
### Ilustración 3: Casos de uso
### Ilustración 4: Requisitos no funcionales
# LISTA DE TABLAS
### Tabla 1: Participantes en el proyecto
### Tabla 2: Matriz de rastreabilidad
# INTRODUCCIÓN
El proceso de desarrollo de software tiende, cada vez con  mayor énfasis, a ser distribuido o global, donde los participantes se encuentran dispersos geográficamente. A esta moderna forma de trabajo se la denomina Desarrollo Global  de  Software  (DGS).  Varias  razones  han impulsado  este  escenario:  reducción  de  costos,  mejor aprovechamiento  global  de  la  escasa  disponibilidad  de recursos  humanos,  mayor  cantidad  de horas  de trabajo disponibles  en  función  de  las  distintas  zonas  horarias, incentivos  a  la  inversión  en  mercados  emergentes  y crecimiento  significativo  de  la  demanda  mundial  en software. Se  conoce que  el  éxito de  un proyecto  de  software depende  en gran  medida  de una  correcta  ejecución del proceso  de Ingeniería de Requisitos  de Software  (IRS). Tener  una  correcta  definición  de  los  requisitos  de software  es clave  para  obtener un  producto  de calidad que  satisfaga  las  necesidades  y  expectativas  del cliente/usuario. La necesidad de contar con un proceso de IRS  dentro  del  proceso  ingeniería  de  software  es imprescindible para obtener productos de calidad [3]. Así mismo, la calidad de los requisitos mejora en la medida que  hay  mayor  participación  de  las  personas involucradas.  Esta  participación  se  dificulta  cuando  el proceso  de IRS  se realiza  en un  entorno distribuido  de desarrollo,  es  decir,  cuando  los  actores  están geográficamente dispersos. Por ello la IRS en ambientes distribuidos necesita de un adecuado  modelo de proceso que  promueva  y  facilite  la  colaboración  efectiva  y   eficiente  de  los  involucrados,  siendo  las  técnicas  de elicitación y las herramientas de comunicación elementos claves para servir a este propósito.
# PARTICIPANTES EN EL PROYECTO
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Imagenes%20wiki/Participantes.PNG)
# OBJETIVOS DEL SISTEMA
* OBJ-01 Gestionar el servicio de los empleados tales como: albañil, carpintero, niñera, en fin, son personas con oficio.
* OBJ-02 Ofrecer disponibilidad de empleados a cualquier hora y aun precio justo.
* OBJ-03 Crear un ambiente laboral inclusivo, donde se refleje el compromiso y la responsabilidad.
* OBJ-04 Lograr la competitividad y exclusividad en el mercado.
* OBJ-05 Generar una interacción entre empleado y cliente.
* OBJ-06 Promocionar el trabajo de los empleados, para que de esa manera puedan obtener rápido los empleos

# REQUISITOS DE INFORMACIÓN
###  Los requisitos de información que se necesitan para esta página web son:
* RI-01 Información de los Datos del Usuario-Administrador
* RDI-02 Información de datos del Usuario-Cliente
* RI-03 Información de los datos del Usuario Que Presta El Servicio
* RI-04 Información de los datos del Servicio que se Ofrece.
# REQUISITOS FUNCIONALES
###  El proceso de registro en el sistema abarcará el siguiente paso:
* RF-01 Ingreso de datos personales de la persona que ofrece sus servicios(nombre completo, teléfono, dirección, etc. así como también datos sobre el servicio que ofrece como, por ejemplo: que servicio ofrece, el costo del servicio, ubicación, etc.

* RF-02 El sistema solo permitirá en ingreso a las personas que habitan en la región de Tlaxiaco tanto para la persona que ofrece el servicio ah sí como la persona que solicita el servicio.

* RF-03 Los servicios a publicar en la página o aplicación web son de todo tipo como, por ejemplo: electricista, niñera, cocinera, enfermera, etc.

* RF-04 El sistema enviará una alerta al administrador del sistema cuando ocurra alguno de los siguientes eventos: Registro de nueva cuenta, ingreso al sistema por parte del cliente, 2 o más intentos fallidos en el ingreso de la contraseña de usuario y cambio de contraseña de usuario.

* RF-05 Los prestadores de servicios pueden aceptar solicitudes, y también pueden aprobarlas, pero no las pueden borrar.

* RF-06 El sistema debe visualizarse y funcionar correctamente en cualquier dispositivo móvil.

* RF-07 Al aprobar una solicitud, la solicitud pasará al siguiente paso del flujo de trabajo.

* RF-08 El sistema enviará un correo electrónico cuando se registre alguna de las actividades nuevas.

* RF-09 Se permitirá el registro de nuevos servicios con datos obligatorios.

* RF-10 El cliente visualizara los servicios que están disponibles.

* RF-11 Los precios de los servicios que se ofrecen serán visibles.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Imagenes%20wiki/Requisitos%20funcionales.png)
# DEFINICIÓN DE ACTORES
###  Actores definidos para los casos de uso
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Imagenes%20wiki/Actores.png)
# CASOS DE USO
###  Un diagrama de caso de uso es una descripción de las actividades que deberá realizar alguien o algo para llevar a cabo algún proceso. Los personajes o entidades que participarán en un diagrama de caso de uso se denominan actores.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Imagenes%20wiki/Casos%20de%20uso.png)
# REQUISITOS NO FUNCIONALES
### CONFIABILIDAD
* RNF-01 El sistema no debe tardar más de cinco segundos en mostrar los resultados de una búsqueda. Si se supera este plazo, el sistema detiene la búsqueda y muestra los resultados encontrados.

* RNF-02 El sistema debe de ser Eficiente para los usuarios que puedan requerir de algún tipo de servicio que solicita el cliente.

* RNF-03 El sistema debe ser capaz de operar adecuadamente con hasta 1.000 usuarios con sesiones concurrentes.

* RNF-04 Los datos modificados en la base de datos deben ser actualizados para todos los usuarios que acceden en menos de 2 segundos.

* RNF-05 Los permisos de acceso al sistema podrán ser cambiados solamente por el administrador de acceso a datos (encargado que maneja la aplicación).
## USABILIDAD
* RBF-08 El tiempo de aprendizaje del sistema por un usuario deberá ser menor a 4 horas.

* RNF-09 La tasa de errores cometidos por el usuario deberá ser menor del 1% de las acciones totales ejecutadas en el sistema.
* RNF-10 El sistema debe proporcionar mensajes de error que sean informativos y orientados a los usuarios.

* RNF-11 El sistema debe contar con un módulo de ayuda.

* RNF-12 El sistema debe poseer interfaces gráficas bien formadas.
### DEPENDIBILIDAD
* RNF-13 El sistema debe tener una disponibilidad del 99,99% de las veces en que un usuario intente accederlo.

* RNF-14 El tiempo para iniciar o reiniciar el sistema no podrá ser mayor a 5 minutos.

* RNF-15 La tasa de tiempos de falla del sistema no podrá ser mayor al 0,5% del tiempo de operación total.

* RNF-16 El promedio de duración de fallas no podrá ser mayor a 15 minutos.

* RNF-17 La probabilidad de falla del Sistema no podrá ser mayor a 0,05.

* RNF-18 La aplicación deberá consumir menos de 500 Mb de memoria RAM.

* RNF-19 La aplicación no podrá ocupar más de 500 mb de espacio en disco.
### EFICIENCIA
* RNF-20 Toda funcionalidad del sistema y transacción de negocio debe responder al usuario en menos de 5 segundos.

* RNF-21 El sistema debe ser capaz de operar adecuadamente con hasta 100.000 usuarios con sesiones concurrentes.

* RNF-22 Los datos modificados en la base de datos deben ser actualizados para todos los usuarios que acceden en menos de 2 segundos.
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Imagenes%20wiki/Requisitos%20no%20funcionales.png)
# MATRIZ DE RASTREABILIDAD
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/wiki/Imagenes%20wiki/Matriz%20de%20Rastreabilidad.png)