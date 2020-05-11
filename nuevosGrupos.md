### [Ir a Home](Home)
##### [Ir a Estructura](Estructura)
---
### Creando formulario y routing a nuevos grupos
* En rutas creamos un nueva **get** a **/nuevo-grupo** con los métodos : Usuario Autenticado(comprueba que estas Autenticado) y formulario para crear nuevo grupo en EJS (carpeta views)
* Crear la vista para el formulario con EJS llamada **/nuevo-grupo**
  *En la vista crear un campo **nombre**
  *En la descripción utilizamos TRIX para opciones de la ventana de texto. Mas info de instalación en [GIST](https://gist.github.com/Lekanda/d91e1a49ca71788188f7e97b2247399e) sobre TRIX
* En **layout.js** enlazamos con TRIX con un **link** y un **script** 
* Actualizar la  vista nuevo-grupo con todos sus campos y utilidades
> _**Cap: 207**_
---
### Crear Modelo Categorías y insertarlas
* En este paso creamos el modelo Categorías.

> En table plus para meter los datos a mano. Para que coja la fecha y hora actual hay que poner **NOW()** en el campo de **creado** y **updated**

* En el controlador **gruposController** , en el método **formNuevoGrupo** :
  * Hacemos la función asíncrona y buscamos en la DB las Categorías
  * Pasamos a la vista **/nuevo-grupo** los resultados de la búsqueda en la DB
> _**Cap: 208**_