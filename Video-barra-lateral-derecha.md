Para cambiar el video que aparece en la barra lateral derecha basta ingresar a youtube, ubicar el video en cuestión y copiar el *ID* del video, el cual vendría a ser lo que se encuentra después de *v=* 

por ejemplo, el ID de este video https://www.youtube.com/watch?v=9mvf8VwVjJY sería 9mvf8VwVjJY

Teniendo este ID en nuestro portapapeles ingresar a la carpeta llamada _includes y edita el archivo llamado *right_column.html*

La línea #2 de este archivo contiene el *iframe* que despliega el video, acá es necesario cambiar el ID del vídeo antiguo por el ID del nuevo video que se desea visualizar.

por ejemplo, reemplazamos el actual ID (BgY5_5UqryI) por el nuevo ID (9mvf8VwVjJY)