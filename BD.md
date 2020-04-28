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
### Insertando usuarios en la DB

* Ruta  nueva POST a /crear-cuenta para crear una nueva cuenta 
* En **usuariosController** crear método **crearNuevaCuenta**
> BODY-PARSER: Ver [GIST](https://gist.github.com/Lekanda/95e9b72ca86adf96c86eb45f4206d608) sobre instalación. Colocar configuración en index-raiz

> _Cap 192_
