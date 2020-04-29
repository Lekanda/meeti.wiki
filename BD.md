### [Ir a Home](Home)
##### [Ir a Estructura](Estructura)
---
### Configuración de Bases de Datos MySql con Sequelize y Postgress

* Instalar dependencia `npm install --save pg`
* Instalar dependencia Sequelize `npm install --save sequelize`
* Crear folder **config **y dentro **db.js** para configuración de base de Datos
* En Index/pral poner configuración para la DB.
    *  `const db = require('./config/db');`
    * `db.sync() .then(() => console.log('Conectado a la DB')) .catch(error => console.log(error))`

| URL | NombreDB | Usuario | Password | Puerto |
| ----- |:--------:|:-------:|:---------:| ------:|
| 127.0.0.1 | Meeti | ***** | ***** | 5432 |

* Instalar dependencia `npm install --save bcrypt-nodejs` para encriptar los Passwords
> _Cap 191_
----
### Creando el Modelo Usuarios
* crear Folder **models** y **Usuarios.js**
  * En Usuarios.js ponemos la definición del modelo. Importamos sequelize configuracion de la DB, y bcrypt para hashear los passwords con seguridad.

| Campo | Tipo | Valor |
|:----- |:----:| -----:|
| id | INT |  |
| nombre | STRING| 60 |
| imagen | STRING| 60 |
| email | STRING| 30|
| password | STRING| 60 |
| activo | INT|  |
| tokenPassword | STRING| |
| ExpiraToken | DATE|  |

> Con **beforeCreate** en un hook hasheamos los passwords con **bcrypt** (10 vueltas).

> Luego compara con **compareSync** los dos passwords con **validarPassword** 

> para terminar el modelo  `module.exports = Usuarios;`

En **Index/pral** en la configuracion de la **DB** hay que añadir `require('./models/Usuarios');` para que tenga el modelo

> En la consola salen mensajes de la creacion de las tablas con el codigo SQL. Para quitar esto poenr en la confi de la DB: `logging: false`

> Para quitar los campos que auto- crea la DB poner:  `timestamps: true`

> _Cap 192_
---
### Insertando usuarios en la DB

* Ruta  nueva POST a /crear-cuenta para crear una nueva cuenta 
* En **usuariosController** crear método **crearNuevaCuenta**
> BODY-PARSER: Ver [GIST](https://gist.github.com/Lekanda/95e9b72ca86adf96c86eb45f4206d608) sobre instalación. Colocar configuración en index-raiz

> _Cap 193_
-----
### Validar Campos y Connect-Flash y otras dependencias
* Instalar dependencias `npm install`:
  * **connect-flash** : Para ver los mensajes
  * **cookie-parser** : Para leer los datos de las **cookies**
  * **express-session**: Para no perder el logueado al ir de pagina a pagina
* En index-raiz importamos el **flash**, **session** y **cookie-parser**
  * para **session** hay que poner **variable.env** SECRETO y KEY y luego ponerlo en index-raiz sessions-config
* Connect Flash para agregar los mensajes al proyecto
  * Poner una variable local(locals) en mi middleware: `res.locals.mensajes = req.flash();`
* En Controlador **usuariosController** ponemos un try / catch para resolver la creacion de Usuari

> _Cap 194_
-----
### Mostrar Alertas I
* En **usuariosController** ponemos 

 `const erroresSequelize = error.errors.map(err => err.message);`
* Con esto cojemos todos los **errores** que hay dentro **errors** con nombre **message**

>     <% if(locals.mensajes) { %>
>           <% const categoria = Object.keys(locals.mensajes) %>
>           <%= if(categoria.length) { %>
>            
>           <% } %> 
>     <% } %>
* Esto es la parte de la impresion en **layout.ejs**

> _Cap 195_
-----
### Mostrar Alertas II
* En **layout.ejs**

> <% if(locals.mensajes) { %>
>>      <% const categoria = Object.keys(locals.mensajes) %>
>>      <% if(categoria.length) { %>
>>>        <% locals.mensajes[categoria].forEach(alerta => { %>
>>>>         <div class="alertas">
>>>>>          <p class="alerta <%= categoria %>"> <%= alerta %></p>
>>>>         </div>
>>>        <% }) %> 
>>      <% } %> 
> <% } %>

> Ver [GIST](https://gist.github.com/Lekanda/73c2461e6a3f76ba644d0943c3bc6cfb) sobre la validacion del campo eMail

> _Cap 196_
-----
### Configurando Connect Flash y validando con Express Validator
* [GIST de la Validacion](https://gist.github.com/Lekanda/8905766147ddf4090c2fb460fa16dfa9) con Express-Validator y Sequelize-Validator

* Para configurar connect flash:

   `app.use(flash());`

    `app.use((req,res,next) => {`

    `res.locals.mensajes = req.flash();`

* `req.flash('exito', 'Hemos enviado un E-mail, confirma tu cuenta');`  para llamarlo


> _Cap 197 y 198_