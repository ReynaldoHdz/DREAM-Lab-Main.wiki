# Consideraciones generales:

Cada integrante del equipo cuenta con una branch personal.
Existe una branch general ‘main’ donde se encuentra la versión definitiva del proyecto.
Cualquier contribución debe ser efectuada en la branch personal del contribuyente para posteriormente ser integrada a la branch de desarrollo ‘dev’.
Todos los integrantes pueden efectuar commits en cualquier momento, pero sólo el líder del área puede hacer merge. 
Debe de haber aprobación de una mayor parte de los miembros del equipo de trabajo para realizar un merge a la branch general ‘main’.
Cada commit debe de ir acompañado con un título y descripción breve sobre los cambios realizados. 
En caso de existir la participación de múltiples integrantes dentro de un commit se incluyen todos los nombres en la sección de detalles.


# Formatos para contribuciones

## Estructura de un Commit
1. **Tipo**, describe en una palabra qué hiciste en el commit, por ejemplo fix al resolver un error.
2. **Alcance [opcional]**, se pone entre paréntesis y se refiere a qué parte de la aplicación se ve afectada por el commit, por ejemplo (Button).
3. **Mensaje**, descripción breve de lo implementado. 

## Tipos de Commits
|**Tipo** | **Descripción**
-- | --
feat | Nuevas características
fix | Corrección de errores
build | Cambios en el sistema de compilación
chore | Cambios que no afectan el entorno de producción
docs | Cambios en la documentación
perf | Mejoras en el rendimiento
revert | Reversiones a un commit anterior
style | Cambios en la sintaxis
test | Agregar o corregir tests

## Estructura de un Pull Request
1. Descripción de cambios.

    a. Cambio A

    b. Cambio B

    c. …
2. Error que resuelve o característica que se implementa
3. Número y enlace
4. Lista de Verificación

     [ ] Revisé a detalle mi código.

     [ ] Si se trata de una característica esencial, he realizado las pruebas correspondientes.

     [ ] Agregué comentarios a mi código.

     [ ] Mis cambios no generan ninguna alerta.

## Ejemplos


### Pull request 
**Descripción de cambios**
* Botón de agregar usuario 
* Funcionalidad de eliminar cuenta

**Error que se resuelve o característica que se implementa**
* Implementa la funcionalidad de agregar usuarios a la reservación
* Implementa la funcionalidad de eliminar cuenta de usuario

**Número y enlace**
* [Issue #43504](https://www.example.com/)

**Lista de verificación**
* [X] Revisé a detalle mi código.
* [X] Si se trata de una característica esencial, he realizado las pruebas correspondientes.
* [X] Agregué comentarios a mi código.
* [X] Mis cambios no generan ninguna alerta.


### Commit
* Fix: Get request
* Login de usuario en /login
* Se arregla el bug que no permitía el get request para la contraseña de usuario
* Fixed bug that broke get request for user password

