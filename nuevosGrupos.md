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
* Crear ruta **POST** a **/nuevo-grupo** a **gruposControler.crearGrupo**

`// Almacena los grupos en la DB`

  `exports.crearGrupo = async (req,res) => {`

      `const grupo = req.body;`

      `// console.log(grupo);`

      `try {`
          `// Almacenar en la DB`

          `await Grupos.create(grupo);`

          `req.flash('exito', 'Se ha guardado el grupo');`
          `res.redirect('/administracion');`
      `} catch (error) {`
          `console.log(error);`
          `req.flash('error', error);`
          `res.redirect('/nuevo-grupo');`
      `}`

  `}`

> _**Cap: 210**_
---
### Sanitizar Grupos y Almacenar en tabla _grupos_ **UsuarioId** y **categoriaId**
* En el paso anterior no llenaba los campos de **usuarioId** y **categoriaId**, para relacionar las tablas **usuario** y **categoria** con la tabla **grupos** . _Un grupo solo puede tener un dueño(usuario) y una categoria_.

* `req.user.id` nos da el iD de usuarrio en la DB
* categoriaId se puede hacer de dos formas:
  * En la vista **/nuevo-grupo** al select que despliega la lista de categorias le llamamos igual que el campo de la DB **categoriaId**
  * Hacerlo como usuarioId `grupo.categoriaId = req.body.categoria;`
> _**Cap: 211**_
---
### Multer para imagenes de Perfil
* Instalar la dependencia Multer  `npm install multer` y `npm install shortid`
  * Con Multer la imagen
  * Con shortid creamos un identificador unico para el nombre de las imagenes y guardarlas

* En rutas en **POST** de **/nuevo-grupo** añadimos un metodo nuevo **subirImagen** antes de **crearGrupo**

* En **gruposController** importamos las dependencias **shortid** y **multer**
* En **gruposController** creamos el metodo **subirImagen**

> _**Cap: 212**_
---
### Validar archivos por tamaño
* Añadimos un validador para el tamaño del archivo en 
    * `limits : { fileSize : 100000 },// 100KB`
* Ver [GIST de MULTER](https://gist.github.com/Lekanda/c4f56cd872753475f4fae9836b71fff1)
* En método **subirImagen** manejar los errores.
  * Sí hay error
  * Sí ese error es una instancia de MULTER
  * Sí el código de error es 'LIMIT_FILE_SIZE'
> _**Cap: 213**_
---
### Validar archivos por Extensión de Archivo
* en **configuracio MULTER**  en **gruposController** añadimos **fileFilter** con la validacion por estension
* Para que solo reeescriba cuando hay una imagen disponible en metodo **crearGrupo** actualizamos a
` // leer la imagen, Sí hay imagen que asignar
    if(req.file) {
        grupo.imagen = req.file.filename;
`    }
> _**Cap: 214**_
---
### Crud de Grupos
* En controlador **adminController** añadimos esto para buscar los grupos en la DB
  * `const grupos = await Grupos.findAll({where: { usuarioId : req.user.id }});`
  * Y pasar **grupos**
* En  vista **administracion.ejs** configuramos el HTML para que lea los datos de grupos en la DB. Itera. Sí no hay datos se coloca un else al final para avisar

> _**Cap: 215**_
---
### Route y Template para editar Grupo
* Crear ruta nueva a **/editar-grupo/:grupoId** con metodos **usuarioAutenticado** y **formEditarGrupo** que es nuevo
* Crear metodo **formEditarGrupo** en **gruposController** 
  * Utilizando el comodin **:grupoId** buscamos el grupo a editar
  * y Renderizamos la vista editar-grupo pasandole **nombrePagina** y **grupo**
  *  Crear vista **/editar-grupo**

> _**Cap: 216**_
---
### Terminando Formulario Editar Grupo
* Y en el controlador en el metodo **formEditarGrupo ** hacemos uno cambio para que la aplicacion funcione mas eficientemente.

> Al usar Async y Await , se detiene el codigo con el await hasta que se haya terminado la operación. Hay veces que esto no es necesario ya que a la hora de hacer varias consultas a la DB , estas son independientes , no son necesarios los datos de una consulta para hacer la otra consulta. En este caso es mejor meter el código de las dos consultas en un arreglo y luego ejecutar ese arreglo con un **Promise**

 `const consultas = [];`

 `consultas.push(Grupos.findByPk(req.params.grupoId));`

 `consultas.push(Categorias.findAll());`

 `// Promise con await`

 `const [grupo, categorias] = await Promise.all(consultas);// Destructuring`

* Para que la categoría seleccionada aparezca en editar-grupo, hay que cambiar el código de la vista en el apartado de la categoría. 
>  <select name="categoriaId">
       <option value="" selected disabled>-- Elige una categoría</option>
       <% categorias.forEach(categoria => {  %>
          <option 
              value="<%= categoria.id %>"
              <%= (grupo.categoriaId === categoria.id) ? 'selected' : '' %>
       ><%= categoria.nombre %></option>
       <% })  %>
   </select>
> _**Cap: 217**_

---
### Almacenar cambios hechos en editar grupo
* Nueva ruta **POST** a **/editar-grupo/:grupoId** con 2 endpoints; 1 para **usuarioautenticado** y 2 para **editarGrupo**, para asegurar que la persona autenticada es la dueña del grupo y que el grupo existe. P Ejem: ver **gruposController**
* En **gruposController** creamos nuevo metodo **editarGrupo**
 * Buscamos en la DB x **usuarioId** y **grupoId**
 *  Sí no hay grupo da mensaje : 'Operacion no valida'
 *  Sí existe el grupo, hacemos destructuring de **req.body** y sacamos nombre, descripcion, categoriaId y url. En req.body tenemos los datos que hemos actualizado
 * Asignar los valores. En req.body tenemos los datos que hemos actualizado
 * Guardar en DB
> _**Cap: 218**_
---

### Editar Imagen de Grupo
* Ruta nueva GET a **/imagen-grupo/:grupoId** a **authController.usuarioAutenticado** y **gruposController.formEditarImagen**

* crear metodo **gruposController.formEditarImagen**. Traer el registro de la db con **req.params**
> req.params => Son los datos que hay en la url de la ruta 

* Crear vista para editar imagen **/imagen-grupo**. 

> _**Cap: 219**_
---
### Sí hay imagen nueva borra la vieja y actualiza la DB
* Nueva ruta  POST a **/imagen-grupo/:grupoId** con metodos; **authController.usuarioAutenticado**, **gruposController.subirImagen**, **gruposController.editarImagen**
* Crear metodo **editarImagen**
 * en **req.file** esta la imagen nueva,  en **grupo.imagen** esta la vieja
 * Este codigo borra la vieja y guarda la nueva; sí no hay vieja simplemente la guarda 
 *  utilizamos **filesystem**y unlink para borrar la vieja 
> _**Cap: 220**_ 
---
### Crear el formulario para eliminar grupos 
> Al eliminar el grupo también se elimina la foto
* Ruta nueva get  a **/eliminar-grupo/:grupoId'**, authController.usuarioAutenticado,gruposController.**formEliminarGrupo**
* Crear el **formEliminarGrupo** 
 * buscar en DB x **grupoId** y **req.user.id**
> _**Cap: 221**_ 
---
### Eliminar Grupo y Imagen
* Ruta nueva POST a /eliminar-grupo/:grupoId', authController.usuarioAutenticado, gruposController.eliminarGrupo

* Crear **eliminarGrupo** . Traer de DB x id de grupo y id de usuario.
* Borrar imagen con **unlink** y eliminar el grupo
> _**Cap: 222**_