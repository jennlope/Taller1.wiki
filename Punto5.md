# Actividad 5 - Patrones de Diseño de Django
"Todos los cambios aqui hechos se encuentran en https://github.com/jennlope/Taller1/tree/Actividad5, partiendo del proyecto original como indica el punto"

Actividad 5 (Aplicación de patrón de Diseño Django): Escoja alguno de los patrones de diseño de Django vistos en clase (puede ser más de uno) y aplíquelo en alguna de las funcionalidades de su proyecto original. Indique claramente el proceso de decisión detrás de la elección del patrón y cómo mejora la implementación usando el patrón elegido. Documente bien los cambios en el repositorio. Deben implementar por lo menos dos patrones, para dos partes 
diferentes de la arquitectura (ejemplo: Vistas CRUD para controladores y Normalización para Modelos). 

Patron Singleton
Elegi el patron singleton porque era uno de los mas sencillos de aplicar y mas utiles, puesto que aplicando unas cuantas lineas de codigo podria centralizar mas la conexion con la bd y asi no crear muchas instancias de la bd Mongo, funcionando segun el patron singleton que seria una unica conexion, algo que note (No puedo asegurarlo, es lo que senti), es que la velocidad aumento de forma muy notable una vez implementado el patron singleton, los tiempo de carga se redujeron.

## Cambios
Los cambios realizados fueron que cree la clase MongoConnectionSingleton en el archivo singleton.py para encapsular la conexion unica a MongoDB, cree el archivo db.py para meter las funciones que antes eran "Colections" (Clientes, Productos, Compras, BuyerCar) utilizando la instancia unica, y por ultimo, en las views se implementa lo anterior (Mas o menos lineas 8 - 20).


Patron Template Method
Elegi este patron para arreglar el mierdero que tenian las vistas signup y signin, puesto que se veian exageradamente grandes y se veian muy repetitivas, por lo que cree el archivo registro.py con las clases RegistroUsuarioTemplate, SignInTemplate y subclases RegistroConMongo, SignInMongo para asi separar la logica de negocio de las vistas, asi logrando que se vea mas sencillo en las vistas estas funciones, y tambien hubieron unos cambios minimos pero no son importantes.