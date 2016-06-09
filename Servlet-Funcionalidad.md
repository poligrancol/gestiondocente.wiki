# **Servlet**

## Funcionalidad:
El servlet es una clase que permite ampliar las capacidades de un servidor, en el proyecto gestionDocente se utiliza para poder subir un archivo de cualquier extension para dar soporte a las clases ya existentes de crear , editar y borrar archivo. 

Contruccion:
Se debe modificar 3 variables o objectos dentro del proyecto para que funcione correctamente.Primero en la carpeta Logica/src/edu/poli/prap/gd/data/service, se agrego el servlet SubirArchivo.java, Segundo agregar unas lineas de configuracion en Logica/WEB-INF/web.xml y por ultimo es agregar el llamado del servlet en el archivo Presetacion/Site Root/Public_html/Templates/Adjuntos/CrearAdjuntosTemplate.html. 

## Servlet:
Primero debemos verificar que tecnologia estamos utilizando, en este caso estamos utilizando Glassfish esto quiere decir que debemos utilizar los tags (@)para poder utilizar la clase.

>@WebServlet es utilizado para colocar el nombre del servlet y el patron Url que se desea utilizar con esta clase.

>@MultipartConfig es utilizado para darle configuraciones a el archivo que se va subir con esta clase. 

Un servlet tiene diferentes metodos que lo hacen funcional, pero para este ejercicio solo utilizaremos doPost para poder correr dos metodos que manejara la contruccion de el nombre de archivo y donde se va direccionar y demas configuraciones; Los dos metodos son `ProcessRequest(request, response){}` y `String getFileName(part){}`. No falta decir que ProcessRequest utiliza getFileName para poder continuar con el proceso. 


Primero es crea el servlet que maneja la subida de Archivos.
  
### ProcessRequest:
Basicamente lo que hace este metodo es dar varios tipos de configuraciones para el archivo que se va subir(podran ver mas a detalle acerca de esta clase en los comentarios que se encuentran en la misma), pero basicamente estas son las configruaciones que se añaden:
* La direccion de la carpeta donde van se van alojar los archivos subidos.
* Llamar el metodo getFileName.
* Dar un limite al tamaño de archivo a subirse. 
* Llamar excepciones si no se puede encontrar el archivo, si tiene un tamaño mayor y demas.
* Dar una repuesta de que el archivo fue subido correctamente. 

### Get FileName:
La traducion al español de este metodo es obtener Nombre del Documento (Eh hay la importancia de saber ingles ;P), Basicamente lo que hace es cojer el nombre del evento de ventana emergente que elige la ruta donde se encuentra el archivo localmente. 

## Segundo modificar el archivo web.xml. 

### Web.Xml:
Aqui se agregan dos tags `<servlet>` y `<servlet-mapping>` donde cada una tiene `<servlet-name>` ademas de `<servlet-class>` y `<url-pattern>` respectivamente, se agregan acontinuacion lo siguiente a cada una de ellas:


> `<servlet-name>nombre que coloco en el tag  @WebServlet</servlet-name>`

> `<servlet-class>nombre de la clase del servlet</servlet-class>`

> `<url-pattern>urlPatterns que coloco en el tag @WebServlet</url-pattern>`


## Por ultimo modificar el archvio JSP o HTML que va llamar el servlet, en nuestro caso es CrearAdjuntosTemplate.html

### CrearAdjuntosTemplate.html:
Verificamos que tenga el tag `<form>` para que el llamado funcione correctamente, no funciona en tags `<button type= button>`, debe ser en el submit de la forma para que sirva el doPost del servlet y en el tag de form modificamos la propiedad action.

> `<form class="form-horizontal" action="${pageContext.request.contextPath}/upload" method="post" enctype="multipart/form-data">`

Se ingrresa ese contextPath mas el url utilizado para el servlet en este caso es upload.  El contextpath puede variar a como este el repositorio construido. Para poder saber como obtener el contextpath correcto pueden ver este tread the stackoverflow donde explican claramente cmo obtener mediante pruebas en localhost y demas.  
http://stackoverflow.com/questions/11731377/servlet-returns-http-status-404-the-requested-resource-servlet-is-not-availa