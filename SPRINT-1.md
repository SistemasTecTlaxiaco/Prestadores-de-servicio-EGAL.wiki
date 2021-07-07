* OBJETIVO		
* PROCEDIMIENTO	
* RESULTADOS	
* CONCLUSIONES	
	
# OBJETIVO
Asegurar la identidad de los usuarios que acceden a la aplicación.
Garantizar el acceso a recursos protegido. 
# DESCRIPCIÓN
Se analizan la vulnerabilidad que pueden darse a la aplicación a la hora de identificar sus usuarios y los permisos que estos poseen. Recogiendo una serie de recomendaciones para el desarrollo de la aplicación que, tenidas en cuenta, ayuden a mitigar los riesgos de producirse situaciones como el escalado de privilegios o la suplantación de identidad.
Hay dos procesos distintos que intervienen cuando se trata de permitir a un usuario acceder a páginas específicas de un sitio web:
La autenticación es el proceso de identificación de un individuo sobre la base de sus credenciales (normalmente nombre de usuario y contraseña).
El objetivo de la autenticación es decidir si "alguien es quien dice ser". Hay dos formas de reconocer a un usuario, que se conocen como factores:
• Algo que saben, como una contraseña o PIN
• Algo que son, como las huellas digitales o la inserción de los patrones
En esta práctica se realizó la programación del login el php e donde los usuarios utilizaran nuestro sistema en donde los usuarios se identifican con su nombre de usuario y contraseña para poder entrar al sistema y tener acceso a todas las publicaciones de trabajo en ese momento. Y si acaso es un usuario nuevo tendrá que entrar en una nieva ventana en donde creará su usuario y contraseña insertando sus datos personales.

# PROCEDIMIENTO
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/e1ab7ce9da16fcd65919e5cf989b939218cd7472/Carpeta%20de%20im%C3%A1genes/C%C3%B3digoLogin.png)
_Ilustración 1: Código del login._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/d92b48afa3857f3573fc70ce0439dbc30cda9ff0/Carpeta%20de%20im%C3%A1genes/formularioLogin.png)
_Ilustración 2: Formulario del login._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/35fc9a5ebbb3c96b56a5b49df4c37290700716dc/Carpeta%20de%20im%C3%A1genes/C%C3%B3digoRegistro.png)
_Ilustración 3: Código del registro._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/35fc9a5ebbb3c96b56a5b49df4c37290700716dc/Carpeta%20de%20im%C3%A1genes/FormularioRegistro.png)
_Ilustración 4: Formulario del registro._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/ba5b043dda853c6c8a86ca1d9cdb10eb02b4ad43/Carpeta%20de%20im%C3%A1genes/encriptacion.png)
_Ilustración 5: Encriptación de contraseña._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/ba5b043dda853c6c8a86ca1d9cdb10eb02b4ad43/Carpeta%20de%20im%C3%A1genes/conexion.png)
_Ilustración 6: Conexión._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/ba5b043dda853c6c8a86ca1d9cdb10eb02b4ad43/Carpeta%20de%20im%C3%A1genes/salir.png)
_Ilustración 7: Salir._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/98cd19b1066a3b9c42efd39bfc9a6a4ef43ca5b7/Carpeta%20de%20im%C3%A1genes/principal.png)
_Ilustración 8: Diseño de página principal._

# RESULTADOS
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/3c2375b60487849090f6dd7ebd64beb504cb396b/Carpeta%20de%20im%C3%A1genes/login.png)
_Ilustración 9: Login._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/3c2375b60487849090f6dd7ebd64beb504cb396b/Carpeta%20de%20im%C3%A1genes/registro.png)
_Ilustración 10: Registro._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/3c2375b60487849090f6dd7ebd64beb504cb396b/Carpeta%20de%20im%C3%A1genes/sistema.png)
_Ilustración 11: Página principal._

![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/3c2375b60487849090f6dd7ebd64beb504cb396b/Carpeta%20de%20im%C3%A1genes/nosotros.png)
_Ilustración 112: Nosotros._

# CONCLUSIÓN
Una vez de haber desarrollado la documentación de Login para Back-end,, podemos concluir con una buen desarrollo y codificación del login ,con el alcance que tendrá, además se presentan los componentes necesarios para tener una buena conexión con la base de datos para que sea funcional e interactivo con el cliente al igual que sea fácil de interactuar con funcionalidad de sus botones como el registro y el acceso del usuario ,el registro del usuario es relacionado un gestor de base de datos, con sus componentes necesario para la captura y almacenamiento de datos del usuario teniendo en cuenta la seguridad y encriptación de datos
La encriptación es el proceso de ofuscar datos mediante el uso de una clave o contraseña que consigue quienes accedan a ellos sin la password adecuada, no puedan encontrar ninguna utilidad en los mismos, puesto que resulta imposible descifrar su contenido. en el caso de que el ordenador host de la base de datos estuviese mal configurado y un hacker llegase a obtener datos confidenciales, Al plantearse la encriptación de datos hay que tener en cuenta que:

El cifrado no resuelve los problemas de control de acceso.
Esta opción sí que mejora la seguridad, al limitar la pérdida de datos incluso si se omitieran esos controles.
Se tomo en cuenta todo para el desarrollo del login.