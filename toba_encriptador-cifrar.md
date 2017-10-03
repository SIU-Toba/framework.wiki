## toba_encriptador::cifrar

La función _toba_encriptador::cifrar_ se uso primordialmente para cifrar strings ya sea para almacenamiento o para su uso en el navegador. Esta dualidad de comportamiento se lograba mediante la utilización de un valor específico para el campo que se utilizaba como clave.

Al presenciarse este valor en dicho campo, se utilizaba como clave del cifrado un string interno que se generaba durante la instalación del framework. A continuación se listan los reemplazos a llevar a cabo durante el cambio de versión:

* Para realizar el cifrado para el **navegador**

Hasta el momento:
```php
   $texto_cifrado = toba::encriptador()->cifrar($texto, 'get');
```
A partir de versión 3.0.11:
```php
    $clave = toba::instalacion()->get_claves_encriptacion();
    $texto_cifrado = toba::encriptador()->cifrar_para_web($texto, $clave['get');
```
