# **infoColas**

En la carpeta AppAndroid/Colas se encuentra el codigo de la Aplicacion Android. Disponible para versiones de 4 a mas.

En la carpeta WebServices se encuentra el codigo de los webservices. Se utiliza PDO para la conexion a la BD y para retorno de datos JSON.

En la carpeta Script BD se encuentra el Backup de la BD, utilizamos el gestor de BD MySQL.

Para el desarrollo de la aplicación móvil, se utilizó el ID de Andorid Studio en su versión 1.5
Para el desarrollo de los web services, se utilizó los lenguajes de PHP y JSON.
En algunos casos para probar los webservices, se usó la extensión de google chrome: POSTMAN
Para la aplicación móvil se ha usado Apis de google para la geolocalización de lugares
El funcionamiento de la aplicación es la siguiente:
- Un usuario puede ingresar a la aplicación registrando sus datos: dni, correo y clave
- Cuando se encuentre dentro de la aplicación, el usuario podrá ver todos los lugares por categoría y poder saber cómo encuentra la situación de las colas en dicho lugar, de acuerdo a la calificación que le den los demás usuarios. Puede visualizar los últimos 5 calificaciones que hayan hecho los usuarios. Así él puede decidir si ir en ese momento o ir luego; así mismo puede solicitar los lugares con menos congestión de colas y que están cercanos a donde deseaba ir.
- Cuando se encuentre haciendo cola en alguna situación, el usuario puede calificar el estado de la misma, de tal manera que contribuye con su ciudad, como en otros casos ellos contribuirán por él. La calificación se puede hacer mediante tres estados: color verde, cuando la cantidad de personas en la cola es aproximadamente 10; color amarillo, cuando la cantidad está entre 10 y 30; finalmente estado rojo, cuando la cantidad es mayor a 30 personas.
- Puede también sugerir crear un nuevo local para que se pueda calificar el estado de las colas, ver en el mapa dónde queda ese lugar y el traso de ruta para que se pueda dirigir.
- Con respecto a las votaciones, la aplicación hace un proceso propio para este evento. El usuario ingresará a la App con su DNI y automáticamente la aplicación le mostrará el estado de la cola de su número de mesa donde el toca votar y así podrá tomar una decisión. Podrá ver en el mapa el lugar donde le toca votar y el dibujo de la ruta desde donde está él hasta el lugar de votación. Luego cuando él vaya a sufragar, también podrá calificar el estado de la cola de su mesa en ese instante.
