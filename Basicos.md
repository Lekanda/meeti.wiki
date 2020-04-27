### [Ir a Home](home)
---
##### [Ir a Estructura](Estructura)
---

### **Varios iniciales**
* Crear carpeta de proyecto, notas.txt, carpeta recursos
* Iniciar git, crear .gitignore, add y commit
* npm init
* Instalar express `npm install express`
* Instalar dependencia de desarrollo Nodemon
`npm install --save-dev nodemon`   _o **-g** para global_
* Crear en variables.env var PORT=7000. Instalar dependencia `npm install dotenv`
* Crear index pral y crear servidor
     * Importar express `const express = require('express');`
     * Crear rutas en index pral
     * Poner Puerto de escucha a PORT
> _Cap 182 y 183_

### **Rutas**
* crear fol rutas y archivo index.js de rutas
* pasar rutas del index/pral con module.exports y **retorna router**
* en index pral Importar routes `const routes = require('./routes');`  y poner configuracion de rutas `app.use('/', routes()); `
> _Cap 184_   

### **EJS**
* Instalar dependencia EJS  `npm install ejs`
* habilitar en index/pral el Template engine EJS 
             `app.set('view engine', 'ejs');`
    * Habilitar carpeta de vistas
            `app.set('views', path.join(__dirname, './views'));`
    * Cambiar en rutas de 'send' a 'render'
* Habilitar Archivos estaticos en index/pral
> _Cap 185_
 
### **Basicos de EJS y Fuentes**
* instalar dependencia express-ejs-layouts
* crear vista layout.ejs
* Cargar **Normalize** mediante link en **layout.ejs**
* Google Fonts configuración
   * Ir a web de google fonts elegir dos fuentes Raleway y Staatliches en este caso. Copiar el link y poner en layout.ejs
   * Para que coja las **fuentes** y el **normalize** hay que hacer:
   * Poner en layout.ejs en el body `<%- body %>` para que salga lo que hay en las otras vistas(home, crear-cuenta)
   * En index/pral en EJS habilitar expressLayouts
                `const expressLayouts = require('express-ejs-layouts');`
                `app.use(expressLayouts);`
> _Cap 186_


### **Primeras paginas y nuestro primer middelware**
* Vamos agregar tanto el FOOTER como el HEADER
  * En **layout.ejs** ponemos el Header  y el Footer
  * Ponemos la variable de año para "Todos los derechos reservados", para esto, creamos un middleware propio en index/pral donde pondremos:**usuario logeado, flash mss, fecha actual**
  * Mediante **locals** le pasamos el año en vigor `<%- locals.year %>`, que hemos creado en el Middleware
> _Cap 187_ 
