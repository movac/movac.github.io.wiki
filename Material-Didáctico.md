Para agregar materiales didácticos (Presentaciones, Documentos explicativos, Volantes e Informativos) debemos copiar el archivo "example.md" que se encuentra en las carpetas correspondientes a estas secciones (_docs_informativos, _presentations, _flyers) y adecuarlo a nuestra necesidad.

Por ejemplo, deseamos agregar una nueva presentación a la categoría de Presentaciones (_presentations):

* Primero, ir a la carpeta _presentations, copiar el archivo "example.md" y cambiar el nombre de este. 
por ejemplo, "presentacion-movac-chillan-enero-2015.md", es importante que este nombre no tenga caracteres especiales (acentos, eñes u otros) ni tenga espacios.

* Segundo, editar el contenido de este archivo, reemplazando el contenido de las variables: _title_, _description_, _url_, _type_, _published_.

el contenido que se encuentra dentro de _title_ y _description_ SIEMPRE debe ir encerrado entre comillas simples ('') o dobles (""). por ejemplo, si se desea agregar el siguiente _title_: Fernando Atria: "La Constitución fue hecha para que un programa como el de la Nueva Mayoría no sea realizable." este debiese ir encerrado entre comillas simples ('') ya que estamos usando las comillas dobles ("") para enunciar una frase dicha por Fernando Atria. lo mismo ocurre con el campo _description_.

la variable _url_ debe contener el enlace donde se encuentra nuestro archivo, por ejemplo, si nuestro archivo se encuentra en una cuenta de [dropbox](https://www.dropbox.com/es_ES/help/167) o de [google drive](https://support.google.com/drive/answer/2494822?hl=es), acá debiese ir el link que permite su descarga.

la variable _type_ permite que aparezca el ícono asociado a un tipo de archivo (presentación, hoja de cálculo, formato de documento portable, etc) entonces, el valor posible para esta variable es: audio, code, excel, image, movie, pdf, powerpoint, text, video, word, zip

la variable _published_ indica si el documento a compartir está publicado en la web o no. Su valor puede ser true o false
