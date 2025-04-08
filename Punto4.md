### Patrón Facade
![image](https://github.com/user-attachments/assets/ff630ecc-575f-4adf-babb-a4bb481aa7f8)

Esto está utilizando el patrón Facade, puesto que en las vistas se esta “escondiendo” de cierta forma el acceso a la base de datos (MongoDB) detrás de invocar funciones simples y reutilizables en cualquier parte del código.

Esto otorga unas ciertas ventajas: 

- Otros módulos pueden utilizar el **get_col_clients()** sin repetir código.
- Si se cambia de base de datos, no hay problema, solo se debe cambiar la forma en la que se obtiene el cliente directamente en las funciones (interfaces) y seguiría funcionando. Por ende la vista no depende directamente de **MongoClient**

La decisión por la cual se escogió este patrón de diseño es porque con este concedemos una interfaz simple, fácil de usar y entendible a un subsistema o atributo de la aplicación que por si solo ya es bastante más complejo. Brindándonos versatilidad a la hora de utilizar las colecciones de la base de datos, en este caso. Lo que reduce en gran medida su complejidad. 

### Patrón Observer
![image](https://github.com/user-attachments/assets/c54e6405-bb55-4ff9-b33c-8fa7338adad2)

El patrón observer que es de tipo comportamental, nos sirve mucho para notificar cuando necesitamos que un objeto le indique a otro que algo ha cambiado, que su estado es diferente. 

Lo que se hace es que se implementa una clase base, que indica a las otras clases hijas observadoras que deben contener el método de “on_user_created” pues se quiere manejar el envió de la confirmación de que el usuario está registrado y de un correo de bienvenida. Luego, tenemos las clases que se encargan de elaborar el mensaje con la información del usuario y, una clase publicador, que se encarga de finalmente de publicar (notificar el mensaje).

![image](https://github.com/user-attachments/assets/c3f55bfa-a332-4fe3-b6a4-944c24afce94)

Se utiliza como notificador luego de que un usuario se ha registrado con éxito para notificarle de que ha sigo agregado y enviarle un correo de bienvenida. 

La razón por la que se escogió este patrón de tipo comportamental, es debido a que utilizamos una base de datos distinta a la que provee django por defecto, y porque por esa misma razón no utilizamos la lógica que django nos da para todo el manejo de creación de usuarios y muestreo de mensajes. Lo que puede resultar un poco confuso para el usuario cuando este interactuando con la página, pues no se le esta informando de nada.
