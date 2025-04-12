# Actividad 5 - Patrones de Diseño de Django

Actividad 5 (Aplicación de patrón de Diseño Django): Escoja alguno de los patrones de diseño de Django vistos en clase (puede ser más de uno) y aplíquelo en alguna de las funcionalidades de su proyecto original. Indique claramente el proceso de decisión detrás de la elección del patrón y cómo mejora la implementación usando el patrón elegido. Documente bien los cambios en el repositorio. Deben implementar por lo menos dos patrones, para dos partes 
diferentes de la arquitectura (ejemplo: Vistas CRUD para controladores y Normalización para Modelos). 

## Patron Template Method
### El proceso de desicion detras de este metodo fue bastante complejo puesto que olvidé que debia trabajar sobre el proyecto original y no en uno de los modificados anteriormente, cosa que no ocurre con el siguiente, por lo que en el momento de aplicar este patron estoy trabajando sobre la rama original, por ende, teniendo en cuenta que debia hacer cambios sin modificar commits anteriores, opte por el Template Method puesto que este me daria una "Plantilla" sobre el flujo de ejecucion base del registro de los usuarios, es decir, que se ejecute de la misma forma siempre ignorando pasos mas especificos.

### Como mejora?
### Antes de la implementacion del patron, cada vez se registra un usuario, se define el flujo de trabajo completo (crear usuario, notificar observadores, etc.) en varias partes del codigo (Aunque el general el codigo esta pesimamente optimizado y se podria limpiar). Esto podria llevar a la repeticion y posibles errores en otros lugares mas adelante (Pensando en escalabilidad).
