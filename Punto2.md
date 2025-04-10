## Principal aspecto a mejorar
Como hemos aprendido por medio de este curso, la estructura y organización de una aplicación web debe orientarse a la separación de responsabilidades, seguridad, mantenibilidad y reutilización del código. Uno de los principales aspectos a mejorar es cambiar de vistas basadas en funciones (FBV) a vistas basadas en clases (CBV), lo cual facilita la extensión, la reutilización y la organización lógica de las vistas.

## Usabilidad
### Aspectos positivos:
La vista de registro (signUp) valida si los campos están vacíos y da mensajes amigables tipo “Por favor ingrese su correo”, "El Usuario ya existe, intente uno diferente".
![Captura de pantalla 2025-04-10 174831](https://github.com/user-attachments/assets/2fe2061e-c474-4297-af98-e462336ff828)

Se pueden filtrar productos por categoría, mejorando la experiencia de navegación del usuario.
![image](https://github.com/user-attachments/assets/b6f5b0ab-caa9-4811-88e5-a5bbb9fd0db2)

## Compatibilidad
### Aspectos positivos:
La pagina funciona de manera correcta en el navegador, permitiendo a los usuarios navegar entre las diferentes vistas.


### Aspectos a mejorar:
Aunque el proyecto usa Bootstrap y la etiqueta meta viewport, las plantillas no están completamente optimizadas para móviles.
![image](https://github.com/user-attachments/assets/75c939b9-845c-4a7a-95b4-64530480c35d)


## Rendimiento
### Aspectos positivos:
No hay retrasos notorios con la cantidad actual de productos.

### Aspectos a mejorar:
La vista mainMenu carga todos los productos de Mongo sin paginar (es decir, sin dividir los resultados en páginas más pequeñas), esto va a hacer que la pagina se vuelva lenta si hay muchos productos.
![image](https://github.com/user-attachments/assets/37feb5bd-1200-4083-ae55-7b528248c931)

Si se mejora esto, el servidor trabajará menos, la página cargará más rápido y el sistema será escalable incluso con miles de productos.

## Seguridad
### Aspectos a mejorar:
Como hemos aprendido en nuestra carrera la manera de guardar las contraseñas en texto plano es muy inseguro ya que cualquier persona que acceda a la base de datos podra tener esta informacion tan importante.
![image](https://github.com/user-attachments/assets/ff0d40b5-2e83-4f05-91fc-21846928c3c7)

para mejorar esto podemos: 

Usar sesiones (request.session) para manejar usuarios.

Añadir {% csrf_token %} en todos los formularios.

## Aspectos para aplicar inversión
### Actualmente
Las imágenes se guardan directo en una carpeta local.

### Mejorar aplicando inversión
Tener una interfaz de almacenamiento de archivos(imagenes de los productos), y luego implementaciones para:

-Guardar localmente

-Guardado en AWS

-Guardado en Google Cloud

## Conclusión
Como aprendimos en clase, lo ideal es que las vistas estén organizadas con clases, que la lógica de acceso a datos esten separadas, y que se usen buenas prácticas de seguridad.

Nuestro proyecto pasado de P1 tiene una buena base, pero usando CBVs, inversión de dependencias y técnicas actuales, lo podriamos volver mucho más profesional, escalable y seguro.