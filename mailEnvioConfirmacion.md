### [Ir a Home](Home)
##### [Ir a Estructura](Estructura)
---
### Configuración de Node Mailer para el envió de eMails. También utilizamos **MailTrap**
* instalar node-mailer **npm install nodemailer**
* en **config/** crear **email.js** para configuración del **mailtrap**
* Creamos **handler/** para manejar los emails y dentro **emails.js** con la lógica del eMail. Mas info en [GIST](https://gist.github.com/Lekanda/3192d44f6a22ea0d5fc598f80dbfea2f) de Handlers para EJS
* En controlador de usuarios  importamos el **handlers/emails** y en try ponemos configuración para la url y otros datos de mail de confirmación
> _**Cap 199**_
---
### Template para el eMail
*


> _**Cap 200**_
