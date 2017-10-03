## toba_encriptador::descifrar (WIP)

La función _toba_encriptador::descifrar_ se uso como contraparte de la función [_cifrar_](https://github.com/SIU-Toba/framework/wiki/toba_encriptador-cifrar), permitiendo recuperar en texto plano los datos cifrados.

Su comportamiento es similar al de su contraparte, se utiliza como clave del cifrado un string interno que se genera durante la instalación del framework. A continuación se listan los reemplazos a llevar a cabo durante el cambio de versión manteniendo el uso de las claves internas:

* Para realizar el descifrado para el **navegador**

Hasta el momento:
```php
   $texto = toba::encriptador()->descifrar($texto_cifrado, 'get');
```
A partir de versión 3.0.11:
```php
    //Para valores obtenidos de $_GET o $_REQUEST
    $clave = toba::instalacion()->get_claves_encriptacion();
    $texto = toba::encriptador()->desencriptar($texto_cifrado, $clave['get']);
```
En este caso no se recurre al metodo _descifrar_para_web_, ya que los valores obtenidos desde $_GET ya vienen sin la codificacion para URL. El método _descifrar_para_web_ únicamente debe usarse cuando se garantiza que los datos aún se encuentran codificados para URL, esto es.. si no se obtienen de los superglobals mencionados anteriormente.

* Para realizar el cifrado para **almacenamiento**

Hasta el momento:
```php
   $texto = toba::encriptador()->descifrar($texto_cifrado, $indice_clave);
```
A partir de versión 3.0.11:
```php
    $clave = toba::instalacion()->get_claves_encriptacion();
    $texto = toba::encriptador()->desencriptar($texto_cifrado, $clave[$indice_clave]);
```

Cabe aclarar que el mecanismo por el cual se cifran o encriptan los datos con los nuevos métodos, no es compatible hacia atrás, por lo tanto en caso de requerir una migración de datos cifrados que se encuentren almacenados, correspondería lo siguiente:

```php
    $encriptador = toba::encriptador();
    $texto_plano = $encriptador->descifrar($texto_cifrado, $indice_clave);
    $texto_nuevo = $encriptador->encriptar($texto_plano, $clave_nueva);
```