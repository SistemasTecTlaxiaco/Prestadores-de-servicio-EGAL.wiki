### Complejidad ciclomática
Todo aquel que ha programado sabe que el software puede ser más o menos complejo, dependiendo de la naturaleza del problema y de la implementación particular. También se da cuenta de que el software más complejo origina más problemas: falla con mayor frecuencia, es más lento de desarrollar, contienen más defectos. Si, además de desarrollarlo, ha realizado pruebas, sabe que el software más complejo resulta más difícil de probar.

Ahora bien, la complejidad debida al problema que el software pretende resolver no se podrá reducir. Sin embargo, la complejidad asociada con una implementación particular si se puede analizar y aun reducir.
Una manera de medir la complejidad del software es el uso de la métrica conocida como “complejidad ciclomática”, propuesta por McCabe y desarrollada a lo largo de los años.
La complejidad ciclomática se calcula a través de un grafo de control del software bajo análisis y mide, a grandes rasgos, el número de caminos independientes que pueden ocurrir en la ejecución, entre el inicio y fin del software. A partir de un grafo de control G= (N, V), donde N es un conjunto de nodos y V un conjunto de arcos entre los nodos, se calcula la complejidad ciclomática.

Sea a: número de arcos y n: número de nodos; entonces la complejidad ciclomática o número ciclomático se define como: 𝑣(𝐺)=𝑎−𝑛+2
![](https://github.com/SistemasTecTlaxiaco/Prestadores-de-servicio-EGAL/blob/ff455c83e3f45dd2ff1adcbddd7bf9ff2b2e2f2c/Im%C3%A1genes_wiki/grafo.jpg)

1. Si ya está registrado, pasar al paso 5.
2. Registro de usuario
3. Validar los campos del formulario
4. Si el mensaje que aparece dice: “usuario creado”: se dirige al paso 5 y si el mensaje dice: “el usuario ya existe verifique los campos” se regresa al paso 2.
5. Ingresar con usuario y contraseña.
6. Validar campos
7. Entrar al sistema
8. Se muestra la página de inicio.
9. Seleccionar la información de algún prestador de usuario.
10. Se muestra la opción solicitada.