Los artículos se crean dentro de la carpeta _post y estos tienen un nombre de archivo particular, el cual es:

año-mes-dia-titulo.md (en minúscula)

ej:

2014-12-31-nombre-del-articulo.md

de esta forma mantendremos un orden dentro de los artículos ya creados y será más fácil poder encontrarlos a la hora de tener que volver a editarlos.

El archivo en cuestion parte con 3 guiones (---) seguido de un contenido necesario para la correcta visualización del archivo y finaliza con 3 guiones.

#####Definición de llaves

**permalink**: se refiere a la url que este tendrá a la hora de ser compartido con el público, siguiendo el ejemplo, esto quedaría con el siguiente formato /noticias/todos-por-la-asamblea-constituyente-el-8-de-mayo.html

**layout**: corresponde a la plantilla principal con la que se desplegará el artículo, por defecto se usa article_entry

**title**: es el encabezado del artículo

**author**: corresponde al nombre del autor del artículo

**date**: corresponde a la fecha de publicación, formato (mes-dia-año)

**categories**: corresponde a las categorías en las que deseamos mostrar el artículo, estos pueden ser: noticias, carrusel, entrevistas, declaraciones, etc

**published**: si deseamos que un artículo se encuentre publicado debemos tener el valor true, de lo contrario false

**image**: enlace de la imagen que será desplegada en caso de ser un artículo de portada o carrusel.


despues de definir estos valores ya podremos escribir el artículo.

Es necesario considerar que la primera línea del artículo será considerada como un sumario a la hora de ser presentada en la página principal o en la página principal de su categoría.

Se recomienda que la primera línea no exceda los 300 caracteres.
