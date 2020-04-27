### [Ir a Home](home)
##### [Ir a Estructura de la APP](Estructura)
---
## Sección Crear Cuenta
> En esta Sección esta todo lo relacionado con la funcionalidad **Crear Cuenta** para poder acceder a los servicios que da la **APP Meeti**
* Crear folder **controllers** y dentro 2 controladores:
  * **usuariosController.js**: Crear método **formCrearCuenta**
  * **homeController.js**: Crear método **home**
* Importar controladores en rutas y coger lógica de las rutas y poner en cada controlador.

* En **homeController** hacemos que pase el valor **nombrePagina** para _nombre Pestaña_ y _Encabezado pagina_
* En **usuariosController** hacemos que pase el valor **nombrePagina** para _nombre Pestaña_ y _Encabezado pagina_

* En **layout.ejs** ponemos variable `<%- nombrePagina %>` para el **tittle**
> _Cap 188_

---