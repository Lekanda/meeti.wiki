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
* En **Index.js-Raiz** importamos el modelo Categorias en la DB

> En table plus para meter los datos a mano. Para que coja la fecha y hora actual hay que poner **NOW()** en el campo de **creado** y **updated**

* En el controlador **gruposController** , en el método **formNuevoGrupo** :
  * Hacemos la función asíncrona y buscamos en la DB las Categorías
  * Pasamos a la vista **/nuevo-grupo** los resultados de la búsqueda en la DB
> _**Cap: 208**_
---
### Crear Modelo Grupos y UUID
* Instalar dependencia **UUID** para crear _IDs_ diferentes:
           `npm install uuid`

* Crear el modelo **Grupos**. Ver [GIST](https://gist.github.com/Lekanda/3807f75d4ec23a55845889695573bcb8) de **UUID** para ver cambios de la libreria.
* En **Index.js-Raiz** importamos el modelo Grupos en la DB

> Creamos una pertenencia en el modelo Grupos para 1 a 1 de Usuarios y otra de 1 a 1 de Categorias. Es decir un grupo puede tener un solo propietario y pertenecer a una sola categoria.

> _**Cap: 209**_
---
### Almacenando los grupos en la DB


> _**Cap: 210**_