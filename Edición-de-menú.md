Para poder modificar el menú se debe editar el archivo **main_navigation.html** que se encuentra dentro de la carpeta _/_includes_

si se desea crear una nueva entrada en el menú, necesitas realizar los siguientes pasos:

supongamos que necesitamos agregar una categoría que almacene muchos artículos bajo la categoría **alimentos**, necesitaremos agregar:

**si necesitamos un enlace de primer nivel:**

* copiar la [línea 19](https://github.com/movac/movac.github.io/blob/master/_includes/main_navigation.html#L19) y pegarla justo después.
* Editamos el texto, cambiando donde dice **Inicio** por **Alimentos**
* Modificamos el valor del atributo **href** de la etiqueta **a** agregando el valor **/alimentos** en minúscula. En caso de ser una palabra compuesta, por ej **Alimentos Cocidos** agregaríamos **/alimentos-cocidos** 

`<li><a href="/alimentos"></a>Alimentos</li>`

**en el caso de un enlace de se segundo nivel:**

supongamos que este enlace irá dentro de la categoría **Materíal didáctico**

* copiar la [línea 43](https://github.com/movac/movac.github.io/blob/master/_includes/main_navigation.html#L43) y pegarla justo después.
* editamos el texto, cambiando donde dice **Presentaciones** por **Alimentos**
* Modificamos el valor del atributo **href** de la etiqueta **a** agregando el valor **/alimentos** en minúscula. En caso de ser una palabra compuesta, por ej **Alimentos Cocidos** agregaríamos **/alimentos-cocidos** 

`<li><a href="/alimentos"></a>Alimentos</li>`
