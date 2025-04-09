## Principal aspecto a mejorar
Como hemos aprendido por medio de este curso, la estructura y organización de una aplicación web debe orientarse a la separación de responsabilidades, seguridad, mantenibilidad y reutilización del código. Uno de los principales aspectos a mejorar es cambiar de vistas basadas en funciones (FBV) a vistas basadas en clases (CBV), lo cual facilita la extensión, la reutilización y la organización lógica de las vistas.

## Usabilidad
### Aspectos positivos:
La vista de registro (signUp) valida si los campos están vacíos y da mensajes amigables tipo “Por favor ingrese su correo”, "El Usuario ya existe, intente uno diferente".

Se pueden filtrar productos por categoría, mejorando la experiencia de navegación del usuario.

## Compatibilidad
### Aspectos positivos:
Funciona en el navegador

### Aspectos a mejorar:
No se adapta a celular (no usa Bootstrap).
Las plantillas no están optimizadas para móviles.

## Rendimiento
### Aspectos positivos:
No hay retrasos notorios con la cantidad actual de productos.

### Aspectos a mejorar:
La vista mainMenu carga todos los productos de Mongo sin paginar esto va a hacer que la pagina se vuelva lenta si hay muchos productos.

## Seguridad
### Aspectos a mejorar:
Como hemos aprendido en nuestra carrera la manera de guardar las contraseñas en texto plano es muy inseguro ya que cualquier persona que acceda a la base de datos podra tener esta informacion tan importante.

para mejorar esto podemos: 
Usar sesiones (request.session) para manejar usuarios.

Añadir {% csrf_token %} en todos los formularios.


## Conclusión
Como aprendimos en clase, lo ideal es que las vistas estén organizadas con clases, que la lógica de acceso a datos esten separadas, y que se usen buenas prácticas de seguridad.

Nuestro proyecto pasado de P1 tiene una buena base, pero usando CBVs, inversión de dependencias y técnicas actuales, lo podriamos volver mucho más profesional, escalable y seguro.