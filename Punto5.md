# Actividad 5 - Patrones de Diseño de Django
"Todos los cambios aqui hechos se encuentran en https://github.com/jennlope/Taller1/tree/Actividad5, partiendo del proyecto original como indica el punto"

# Patron Singleton
Elegi el patron singleton porque era uno de los mas sencillos de aplicar y mas utiles, puesto que aplicando unas cuantas lineas de codigo podria centralizar mas la conexion con la bd y asi no crear muchas instancias de la bd Mongo, funcionando segun el patron singleton que seria una unica conexion, algo que note (No puedo asegurarlo, es lo que senti), es que la velocidad aumento de forma muy notable una vez implementado el patron singleton, los tiempo de carga se redujeron.

## Cambios
Los cambios realizados fueron que cree la clase MongoConnectionSingleton en el archivo singleton.py para encapsular la conexion unica a MongoDB, cree el archivo db.py para meter las funciones que antes eran "Colections" (Clientes, Productos, Compras, BuyerCar) utilizando la instancia unica, y por ultimo, en las views se implementa lo anterior (Mas o menos lineas 8 - 20).


# Patron Template Method
Elegi este patron para arreglar el mierdero que tenian las vistas signup y signin, puesto que se veian exageradamente grandes y se veian muy repetitivas, por lo que cree el archivo registro.py con las clases RegistroUsuarioTemplate, SignInTemplate y subclases RegistroConMongo, SignInMongo para asi separar la logica de negocio de las vistas, asi logrando que se vea mas sencillo en las vistas estas funciones, y tambien hubieron unos cambios minimos pero no son importantes.

# Patron Class-Based Views
Este patron es bastante sencillo puesto que con el hemos trabajado los tutoriales, aunque tiene su trabajo, no tiene mayor complicacion que literalmente volver las funciones a Clases en las vistas, asi separamos metodos y lo volvemos mas escalables para metodos como Mixins o asi, mejoramos su legibilidad y en teoria asi estaria mas preparado para su escalabilidad.

## Cambios
Todas las vistas (Menos las auxiliares) fueron transformadas a clases template views, las urls se actualizaron para que usen .as_view() en todas las urls.