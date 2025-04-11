### Después: 
![image](https://github.com/user-attachments/assets/d7d97a8b-6c77-4114-8110-8c30e2f01065)
### Antes:
![image](https://github.com/user-attachments/assets/3cd2bc2f-04e8-4b34-a2d5-18dd7ebb1bb0)

El cambio que se hizo fue que se convirtieron en abstracciones todos aquellos comandos que usábamos para el acceso a la base de datos. Esto lo que permite es que ahora estas funciones ahora actúen como interfaces, lo que reduce el acoplamiento. 

![image](https://github.com/user-attachments/assets/1df79403-3f6b-4e1c-acd2-ca733615343d)

Y ahora lo que hacemos en la función **signIn**, por ejemplo, es que obtenemos la colección de los clientes con un simple llamado a al función y en vez de recorrer toda la colección de clientes para encontrar los campos  que concuerdan con los ingresados por el usuario, simplemente buscamos al usuario con el operador “$or” que devuelve los documentos de usuario que cumplen al menos una de las condiciones especificadas en la lista, lo que reduce significativamente el tiempo de búsqueda. 

Igualmente se modificó un poco la verificación de que un usuario exista, pues simplemente verificamos que hayamos encontrado un usuario que cumpla con que al menos uno de los campos de arriba sea el mismo guardado en la colección de la base de datos y el ingresado por el. En caso de que lo encuentre marca como que ya existe, verifica su contraseña y lo denomina un usuario activo.

![image](https://github.com/user-attachments/assets/afa3bb14-183d-4f24-a693-dc54e08b526f)

Lo mismo se hace en el método de SignUp, donde tras verificar que no haya ningún error en los datos, o en su defecto vacíos, obtenemos la colección de los datos del usuario y buscamos una con esas características, esto se hace para comprobar que el usuario no este registrado. En caso de que encuentre un usuario ya existente marca todos los campos del usuario como ya existentes. En caso de que no exista un usuario con esas credenciales lo registra y posteriormente lo inserta en la base de datos utilizando nuevamente la instancia del método que obtiene las colecciones de los usuarios (interfaz).

![image](https://github.com/user-attachments/assets/0a8a9c8f-091c-4e72-99e7-1b2c32a287cf)
![image](https://github.com/user-attachments/assets/c675f01c-ceb4-4ff9-842a-9f6558a2f5cb)
![image](https://github.com/user-attachments/assets/74ac4bb6-7761-4781-889a-4f107351c3cd)
![image](https://github.com/user-attachments/assets/88d89b51-7966-4e12-b823-69d30ba2791c)
![image](https://github.com/user-attachments/assets/12fff10e-fec9-4793-baf8-1484b772d0f2)
![image](https://github.com/user-attachments/assets/fbd895a5-d93f-443d-ac9c-61f7687947a6)

Igualmente pasa en demás vistas del controlador, pues lo que se hace es que se invoca el llamado a la función (interfaz) que obtiene las colecciones de la base de datos. La de obtener los productos, la de los carros, nuevamente la de los clientes. Básicamente la ventaja que nos ofrecen las distintas interfaces es que en cualquier parte del código podemos obtener una colección especifica sin la necesidad de modificar en ninguna parte la vista y acceder a la colección especifica que se necesite en el momento. Igualmente pasa en demás vistas del controlador, pues lo que se hace es que se invoca el llamado a la función (interfaz) que obtiene las colecciones de la base de datos. La de obtener los productos, la de los carros, nuevamente la de los clientes. Básicamente la ventaja que nos ofrecen las distintas interfaces es que en cualquier parte del código podemos obtener una colección especifica sin la necesidad de modificar en ninguna parte la vista y acceder a la colección especifica que se necesite en el momento. 
