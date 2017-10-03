## toba_encriptador::descifrar (WIP)

La función _toba_encriptador::descifrar_ se uso como contraparte de la función _cifrar_, permitiendo recuperar en texto plano los datos cifrados.

Al presenciarse este valor en dicho campo, se utilizaba como clave del cifrado un string interno que se generaba durante la instalación del framework. A continuación se listan los reemplazos a llevar a cabo durante el cambio de versión manteniendo el uso de las claves internas:

* Para realizar el cifrado para el **navegador**

Hasta el momento:
```php
   $texto_cifrado = toba::encriptador()->cifrar($texto, 'get');
```
A partir de versión 3.0.11:
```php
    $clave = toba::instalacion()->get_claves_encriptacion();
    $texto_cifrado = toba::encriptador()->cifrar_para_web($texto, $clave['get']);
```

* Para realizar el cifrado para **almacenamiento**

Hasta el momento:
```php
   $texto_cifrado = toba::encriptador()->cifrar($texto, $indice_clave);
```
A partir de versión 3.0.11:
```php
    $clave = toba::instalacion()->get_claves_encriptacion();
    $texto_cifrado = toba::encriptador()->encriptar($texto, $clave[$indice_clave]);
```

Cabe aclarar que el mecanismo por el cual se cifran o encriptan los datos con los nuevos métodos, no es compatible hacia atrás, por lo tanto en caso de requerir una migración de datos cifrados que se encuentren almacenados, correspondería lo siguiente:

```php
    $encriptador = toba::encriptador();
    $texto_plano = $encriptador->descifrar($texto_cifrado, $indice_clave);
    $texto_nuevo = $encriptador->encriptar($texto_plano, $clave_nueva);
```