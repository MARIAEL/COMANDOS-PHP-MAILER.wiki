#¿ QUÉ ES PHPMAILER ?  

PHPMailer es una clase php para enviar emails basada en el componente active server ASPMail. Permite de una forma sencilla tareas complejas como enviar archivos adjuntos, correos en formato HTML, acceder a Gmail, etc. Pddemos enviar emails via SendMail, PHP mail(), o con SMTP, aunque, lo recomendable es hacerlo via SMTP porque, entre otras cosas, permite múltiples destinatarios y múltiples servidores.  

#Sus propiedades y métodos principales.  

![](http://grabilla.com/0530c-c058647a-1a6f-46bc-86c6-ae241a65a9b3.png)

![](http://grabilla.com/0530c-b820abe7-c742-401c-b8c1-05dd83546dcb.png)

![](http://grabilla.com/0530c-9da85b11-4a8b-4b99-a9a1-34c9c37a2968.png)

![](http://grabilla.com/0530c-578a0e93-e511-4721-8ba7-12f21fcc3633.png)

http://www.islavisual.com/articulos/desarrollo_web/clase-phpmailer-para-el-envio-de-correos-a-traves-de-smtp.php

#CharSet  

Para visualizar una página HTML correctamente, un navegador web debe conocer el conjunto de caracteres usado en la página.  

Estas son las codificaciones de caracteres más usuales:  

**ASCII** fue el primer estándar de codificación de caracteres (también llamado juego de caracteres). Define 127 caracteres alfanuméricos diferentes que podrían ser utilizados en Internet.

Números ASCII apoyado (0-9), letras inglesas (AZ), y algunos caracteres especiales como! + $ - () @ <>.  

**ANSI** (Windows-1252) fue el juego de caracteres original de Windows. Apoyó 256 códigos de caracteres diferentes.  

**ISO-8859-1** fue el juego de caracteres predeterminado para HTML 4. También apoyó 256 códigos de caracteres diferentes.  

Porque ANSI e ISO se limitó, la codificación de caracteres por defecto se ha cambiado a UTF-8 en HTML5.

**UTF-8** (Unicode) cubre casi todos los caracteres y símbolos en el mundo.  

#IsSMTP  
Indica que hay que enviar vía SMTP.  

#SMTPAuth  
Autenticación SMTP , a menudo abreviado SMTP AUTH , es una extensión del protocolo de transferencia de correo simple por el cual un cliente SMTP puede iniciar sesión mediante un mecanismo de autenticación elegido entre los admitidos por el servidor SMTP.   

#SMTPSecure  

Se refiere a un método para asegurar SMTP con la seguridad de capa de transporte . Su objetivo es proporcionar la autenticación de los compañeros de comunicación, así como la integridad de los datos y la confidencialidad.  

Esto significa que el cliente y el servidor SMTP parecen ser normales en la capa de aplicación , pero la conexión está asegurada por SSL o TLS . Esto sucede cuando se establece la conexión antes de que se ha intercambiado los datos de correo. Desde si desea o no utilizar SSL o TLS no se negocia por los compañeros, SMTPS servicios suelen ser accesibles a un puerto dedicado de los suyos.  






