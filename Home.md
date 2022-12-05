Integrantes
--------
|Integrantes|
|---------------|
|Alberto Alvarez|
|Arturo Reyna
|Miguel Orjuela|
|Nestor Pérez|


## 1. Estrategia de Pruebas
-----
En el siguiente enlace se encuentra el documento de la [Estrategia de Pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/n_pereze_uniandes_edu_co/EbeF3hTlGlJBpgLAvAf96r8B52xPFgXwFGY8W5aEw7KMRw?e=4ctotS)

## 2. Inventario de Pruebas Manuales
-------
|ID|Funcionalidad|Tipo de escenario|Nombre del escenario|Reportado como incidencia|
|-|----------|----------|----------|----------|
|MANUAL-001|Crear un post|Positivo|Crear un post y publicarlo exitosamente|x|
|MANUAL-002|Crear un post|Negativo|Crear un post y publicarlo sin autor||
|MANUAL-003|Editar un post|Positivo|Editar un post y actualizar la publicación||
|MANUAL-004|Editar un post|Negativo|Editar un post borrando el autor||
|MANUAL-005|Eliminar un post|Positivo|Eliminar un post en estado borrador||
|MANUAL-006|Eliminar un post|Positivo|Eliminar un post ya publicado||
|MANUAL-007|Crear una pagina|Positivo|Crear una pagina y publicarla exitosamente|x|
|MANUAL-008|Crear una pagina|Negativo|Crear una pagina sin autor||
|MANUAL-009|Editar una pagina|Positivo|Editar una pagina y actualizar la publicación|x|
|MANUAL-010|Editar una pagina|Negativo|Editar una pagina borrando el autor||
|MANUAL-011|Eliminar una pagina|Positivo|Eliminar una pagina en estado borrador||
|MANUAL-012|Eliminar una pagina|Positivo|Eliminar una pagina publicada||
|MANUAL-013|Crear un tag|Positivo|Crear un tag exitosamente||
|MANUAL-014|Crear un tag|Negativo|Crear un tag con nombre repetido|x|
|MANUAL-015|Editar un tag|Positivo|Editar un tag exitosamente||
|MANUAL-016|Editar un tag|Negativo|Editar un tag con nombre igual|x|
|MANUAL-017|Eliminar un tag|Positivo|Eliminar un tag exitosamente||
|MANUAL-018|Eliminar un tag|Negativo|Eliminar un tag assignado a una pagina|x|
|MANUAL-019|Crear miembro|Positivo|Crear miembro exitosamente||
|MANUAL-020|Crear miembro|Negativo|Crear miembro con nombre igual|x|
|MANUAL-021|Editar miembro|Positivo|Editar miembro exitosamente||
|MANUAL-022|Editar miembro|Negativo|Editar miembro con nombre repetido|x|
|MANUAL-023|Eliminar miembro|Positivo|Eliminar miembro no suscrito a newsletter||
|MANUAL-024|Eliminar miembro|Positivo|Eliminar miembro suscrito a newsletter||
|MANUAL-025|Crear Tag|Positivo|Crear Tag con la configuración básica||
|MANUAL-026|Crear Tag|Negativo|Crear Tag con la configuración básica con imagenes de tamaño grande|x|
|MANUAL-027|Actualizar Tag|Negativo|ActualizarTag con Meta data e ingresando en el campo Canonical URL un dato inválido|x|
|MANUAL-028|Actualizar Tag|Negativo|Actualizar/Crear Tag con Facebook Tittle con longitud superior a 384|x|
|MANUAL-029|Actualizar Tag|Positivo|"Actualizar el color del tag Productos en la sección ""Basic Settings"""||
|MANUAL-030|Eliminar Tag|Positivo|Eliminar Tag Existente y que aún jno se encuentre asociado a un Post||
|MANUAL-031|Crear Cuenta Miembro|Positivo|Diligenciar la información para la Crear Cuenta Miembro y guardarla de manera exitosa||
|MANUAL-032|Crear Cuenta Miembro|Negativo|Crear Cuenta Miembro con formato de correo incorrecto|x|
|MANUAL-033|Actualizar Cuenta Miembro|Positivo|Actualizar Cuenta Miembro y guardarla de manera exitosa||
|MANUAL-034|Actualizar Cuenta Miembro|Negativo|Actualizar Cuenta Miembro con formato de email incorrecto|x|
|MANUAL-035|Eliminar Cuenta Miembro|Positivo|Seleccionar una cuenta miembro existente y eliminarla de forma exitosa||
|MANUAL-036|Crear página|Positivo|Crear una página con título y contenido||
|MANUAL-037|Editar página|Positivo|Editar una página existente||
|MANUAL-038|Crear post |Positivo|Crear un nuevo post||
|MANUAL-039|Crear post |Negativo|Crear un nuevo post cuyo título tenga una longitud de 255 caracteres o más|x|
|MANUAL-040|Crear post |Negativo|Crear un nuevo post y en las Post Settings quitar todos los autores|x|
|MANUAL-041|Crear post |Negativo|Crear un nuevo post y en las Post Settings incluir un extracto (Excerpt) con 301 o más caracteres|x|
|MANUAL-042|Crear post |Negativo|Crear un nuevo post con una URL de más de 192 caracteres|x|
|MANUAL-043|Crear post |Negativo|Crear un nuevo post y en Post Settings poner en inyección de código e Header o de Footer más de 65536 caracteres|x|
|MANUAL-044|Editar post|Positivo|Editar un nuevo post||
|MANUAL-045|Despublicar post|Positivo|Despublica un post||

 En el siguiente enlace se encuentra el documento con las [Pruebas Exploratorias](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_orjuela73_uniandes_edu_co/EYiu1pEvA9pItqdwjEJsK-MBfydQfC9Rhs2_iGB4OdoFlQ?e=cgDjrS)

## 3. Listado de Incidencias
-----------
||Incidencia|Estrategia|
|-|----------|----------|
|1|[#2](https://github.com/neztoring/ProyectoPruebasSemana8/issues/2) Actualizar Tag con Meta data e ingresando en el campo Canonical URL un dato inválido|Pruebas e2e|
|2|[#3](https://github.com/neztoring/ProyectoPruebasSemana8/issues/3) Actualizar/Crear Tag con Facebook Tittle con longitud superior a 384|Pruebas e2e|
|3|[#4](https://github.com/neztoring/ProyectoPruebasSemana8/issues/4) Login - Error al enviar correo en la recuperación de contraseña|Pruebas e2e|
|4|[#12](https://github.com/neztoring/ProyectoPruebasSemana8/issues/12) Crear un page sin titulo|Prueba e2e|
|5|[#13](https://github.com/neztoring/ProyectoPruebasSemana8/issues/13) Crear Tag con la configuración básica con imagenes de tamaño grande|Pruebas Manuales|
|6|[#9](https://github.com/neztoring/ProyectoPruebasSemana8/issues/9) Integration - Se permite meter integraciones con el mismo nombre|Pruebas e2e|
|7|[#7](https://github.com/neztoring/ProyectoPruebasSemana8/issues/7) Profile - No hay advertencia al cambiar el email del perfil|Pruebas e2e|
|8|[#14](https://github.com/neztoring/ProyectoPruebasSemana8/issues/14) La funcionalidad Cambiar Password permite ingresar el mismo password en el nuevo|Pruebsa e2e|
|9|[#15](https://github.com/neztoring/ProyectoPruebasSemana8/issues/15) Crear Tag duplicado con el mismo nombre|Pruebas e2e|
|10|[#7](https://github.com/neztoring/ProyectoPruebasSemana8/issues/7) Profile - No hay advertencia al cambiar el email del perfil|Pruebas e2e|
|11|[#8](https://github.com/neztoring/ProyectoPruebasSemana8/issues/8) Member - Se permite cambiar el email del administrador desde el menu de miembros sin cambiar el email del perfil|Pruebas e2e|
|12|[#10](https://github.com/neztoring/ProyectoPruebasSemana8/issues/10) Crear Cuenta Miembro con formato de correo incorrecto|Pruebas e2e|
|13|[#16](https://github.com/neztoring/ProyectoPruebasSemana8/issues/16) En la opción "Invite a new staff user" la validación del email no se hace cuando pierde el foco del campo Email address|Pruebas Manuales|
|14|[#17](https://github.com/neztoring/ProyectoPruebasSemana8/issues/17) En la funcionalidad "Import Members"  si el email del csv no tiene el formato correcto el sistema no permite cargar el archivo y no muestra el motivo del error|Pruebas Manuales|
|15|[#18](https://github.com/neztoring/ProyectoPruebasSemana8/issues/18) En la funcionalidad "Import Members" al cargar el archivo .csv si el valor del campo email corresponde a un miembro existente el sistema debe permitir cargar el archivo y actualizar el miembro en el sistema.|Pruebas Manuales|
|16|[#19](https://github.com/neztoring/ProyectoPruebasSemana8/issues/19) La funcionalidad "Import Members" no permite cargar el archivo .csv  con miembros nuevos|Pruebas Manuales|
|17|[#20](https://github.com/neztoring/ProyectoPruebasSemana8/issues/20) Login no muestra mensaje de Email Address inválido|Pruebas e2e|
|18|[#21](https://github.com/neztoring/ProyectoPruebasSemana8/issues/21) No se muestran todos los tags asignados a una page|Pruebas e2e|
|19|[#22](https://github.com/neztoring/ProyectoPruebasSemana8/issues/22) Actualizar url page- Se publica con el primer título asignado|Pruebas e2e|
|20|[#23](https://github.com/neztoring/ProyectoPruebasSemana8/issues/23) Member - No se muestra advertencia al crear un miembro con el email del administrador| Pruebas e2e|


## 4. Reporte de Issues
-------------
En el siguiente enlace se encuentra el reporte de los issues en las herramienta [Github Issues](https://github.com/neztoring/ProyectoPruebasSemana8/issues)


## 5. Instrucciones para la ejecución de las pruebas
-------------

En el siguiente enlace en el readme se encuentran las instrucciones para la ejecución de las pruebas
https://github.com/neztoring/ProyectoPruebasSemana8


## 6. Video
------
En el siguiente enlace se encuentra el [video](https://uniandes-my.sharepoint.com/:v:/g/personal/ma_orjuela73_uniandes_edu_co/Efg9Y5q58zdJtcxUX2FCRs8BqHlMrFt0ICLDvSiYb99Pdw?e=LxWsE9)


