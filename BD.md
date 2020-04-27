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
----
### Creando el Modelo Usuarios
* crear Folder **models** y **Usuarios.js**




### Insertando usuarios en la DB

* 
