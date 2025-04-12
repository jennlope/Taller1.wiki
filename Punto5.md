# Actividad 5 - Patrones de Diseño de Django

Actividad 5 (Aplicación de patrón de Diseño Django): Escoja alguno de los patrones de diseño de Django vistos en clase (puede ser más de uno) y aplíquelo en alguna de las funcionalidades de su proyecto original. Indique claramente el proceso de decisión detrás de la elección del patrón y cómo mejora la implementación usando el patrón elegido. Documente bien los cambios en el repositorio. Deben implementar por lo menos dos patrones, para dos partes 
diferentes de la arquitectura (ejemplo: Vistas CRUD para controladores y Normalización para Modelos). 

Patron Singleton 1/2
Elegi el patron singleton porque era uno de los mas sencillos de aplicar y mas utiles, puesto que aplicando unas cuantas lineas de codigo podria centralizar mas la conexion con la bd y asi no crear muchas instancias de la bd Mongo, funcionando segun el patron singleton que seria una unica conexion, algo que note (No puedo asegurarlo, es lo que senti), es que la velocidad aumento de forma muy notable una vez implementado el patron singleton, los tiempo de carga se redujeron.

## Cambios
Los cambios realizados fueron que cree la clase MongoConnectionSingleton en el archivo singleton.py para encapsular la conexion unica a MongoDB, cree el archivo db.py para meter las funciones que antes eran "Colections" (Clientes, Productos, Compras, BuyerCar) utilizando la instancia unica, y por ultimo, en las views se implementa lo anterior (Mas o menos lineas 8 - 20).

