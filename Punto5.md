# Actividad 5 - Patrones de Diseño de Django
"Todos los cambios aqui hechos se encuentran en https://github.com/jennlope/Taller1/tree/Actividad5, partiendo del proyecto original como indica el punto"

# Patron Singleton
Elegi el patron singleton porque era uno de los mas sencillos de aplicar y mas utiles, puesto que aplicando unas cuantas lineas de codigo podria centralizar mas la conexion con la bd y asi no crear muchas instancias de la bd Mongo, funcionando segun el patron singleton que seria una unica conexion, algo que note (No puedo asegurarlo, es lo que senti), es que la velocidad aumento de forma muy notable una vez implementado el patron singleton, los tiempo de carga se redujeron.

## Cambios
Los cambios realizados fueron que cree la clase MongoConnectionSingleton en el archivo singleton.py para encapsular la conexion unica a MongoDB, cree el archivo db.py para meter las funciones que antes eran "Colections" (Clientes, Productos, Compras, BuyerCar) utilizando la instancia unica, y por ultimo, en las views se implementa lo anterior (Mas o menos lineas 8 - 20).

## Imagenes
### Antes
![image](https://github.com/user-attachments/assets/be96512f-55ad-46cd-96eb-a0795619ddda)

### Despues
singleton.py
![image](https://github.com/user-attachments/assets/36b4a125-3938-4bb7-a695-360afe78dee7)
db.py
![image](https://github.com/user-attachments/assets/f537b19d-d1ce-4d66-8d85-b2f3d899ec2c)
views.py
![image](https://github.com/user-attachments/assets/1fae84dd-a040-46b3-acb1-78f11a0be175)


# Patron Template Method
Elegi este patron para arreglar el mierdero que tenian las vistas signup y signin, puesto que se veian exageradamente grandes y se veian muy repetitivas, por lo que cree el archivo registro.py con las clases RegistroUsuarioTemplate, SignInTemplate y subclases RegistroConMongo, SignInMongo para asi separar la logica de negocio de las vistas, asi logrando que se vea mas sencillo en las vistas estas funciones, y tambien hubieron unos cambios minimos pero no son importantes.

## Imagenes
### Antes
![image](https://github.com/user-attachments/assets/b9173feb-05a8-4a64-b7fd-a9d64776662d)
![image](https://github.com/user-attachments/assets/09e47c5a-7916-4630-897b-9c2ec72aec35)

### Despues
registro.py
![image](https://github.com/user-attachments/assets/21b9b601-1889-4571-b9b5-c3ef5d66c699)
![image](https://github.com/user-attachments/assets/18ffae57-3896-4b88-acba-b3b5f147ecfb)

views.py
![image](https://github.com/user-attachments/assets/5185b6ee-9c9b-45c1-b88c-9e42a2a212e1)
![image](https://github.com/user-attachments/assets/8199c0d2-57b1-4dc6-bf28-aa48928b4e61)


# Patron Class-Based Views
Este patron es bastante sencillo puesto que con el hemos trabajado los tutoriales, aunque tiene su trabajo, no tiene mayor complicacion que literalmente volver las funciones a Clases en las vistas, asi separamos metodos y lo volvemos mas escalables para metodos como Mixins o asi, mejoramos su legibilidad y en teoria asi estaria mas preparado para su escalabilidad.

## Cambios
Todas las vistas (Menos las auxiliares) fueron transformadas a clases template views, las urls se actualizaron para que usen .as_view() en todas las urls.

### Imagenes
### Antes
![image](https://github.com/user-attachments/assets/017a7f0d-62a9-42f7-9ef2-b9059dd92717)
![image](https://github.com/user-attachments/assets/b1521e2a-e75c-4d74-a45a-71736020db33)

### Despues
![image](https://github.com/user-attachments/assets/3cce53d3-2dce-437c-9e46-6e24350715b2)
![image](https://github.com/user-attachments/assets/5d5eeb31-b84b-485a-96d5-f46abeb7a8db)
![image](https://github.com/user-attachments/assets/c91436bc-0b5b-4222-8aba-afaa9c2b36b9)
