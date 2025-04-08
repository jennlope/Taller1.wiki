### Patrón Facade
![image](https://github.com/user-attachments/assets/ff630ecc-575f-4adf-babb-a4bb481aa7f8)
Esto está utilizando el patrón Facade, puesto que en las vistas se esta “escondiendo” de cierta forma el acceso a la base de datos (MongoDB) detrás de invocar funciones simples y reutilizables en cualquier parte del código.

Esto otorga unas ciertas ventajas: 

- Otros módulos pueden utilizar el **get_col_clientes()** sin repetir código.
- Si cambio de base de datos, no hay problemas, solo debo cambiar la forma en la que obtengo el cliente directamente en las funciones (interfaces) y seguiría funcionando. Por ende mi vista no depende directamente de **MongoClient**

La decisión por la cual se escogió este patrón de diseño es porque con este concedemos una interfaz simple, fácil de usar y entendible a un subsistema o atributo de la aplicación que por si solo ya es bastante más complejo. Brindándonos versatilidad a la hora de utilizar las colecciones de la base de datos, en este caso, lo que reduce en gran medida su complejidad. 

### Patrón Adapter

