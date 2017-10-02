### encriptar_con_sal
La función _encriptar_con_sal_ se usó durante mucho tiempo para enmascarar las diversas alternativas para el hasheo de passwords, el hecho de mantener compatibilidad hacia atrás fue permitiendo que los sistemas continúaran haciendo uso de funciones obsoletas, las cuales planteaban un dilema de seguridad.

Por esta razón y debido a que su nombre no se condice con su funcionalidad real, es que se decidió hacer más visible el mecanismo utilizado y en el mismo paso, terminar con la compatibilidad que permite seguir haciendo uso de funciones inseguras. Debido a esto último, los passwords que se mantuvieron hasheados con las funciones obsoletas no son compatibles con la nueva forma y por tanto requerirán de su cambio por parte del usuario final para adecuarlos al nuevo método.

En este grupo, entran aquellos passwords hasheados utilizando las funciones de versiones de **_PHP < 5.3.2_**, entre los algoritmos se pueden encontrar md5 y sha-256. Por lo que si su sistema fue creado con versiones del **_framework < 2.4.0_** y nunca forzó un cambio de passwords a sus usuarios, es probable que este utilizando el viejo mecanismo.

La recomendación en este caso, es **_forzar un cambio de passwords_** a los usuarios previo a migrar el proyecto a la versión 3.1.0 de SIU-Toba para completar la transición al nuevo esquema sin mayores complicaciones.

Una vez en el nuevo esquema, los passwords se encontrarán encriptados con el algoritmo _bcrypt_ haciendo uso de un salt más seguro que el utilizado anteriormente. Dichos hashes son compatibles con la funcion _password_hash_ de PHP, a la que se migrará en un futuro cercano.

Dado que la función tenía presencia en la autenticación de usuarios y que los proyectos pueden extender la misma, se dejan a continuación un par de snippets a modo de ejemplo de los reemplazos correspondientes que se deberían hacer en código:

* Para **generar** un hash de una clave

Hasta el momento:
```php
    $sal = get_salt();
    $hash = encriptar_con_sal($clave, apex_pa_algoritmo_hash, $sal); //La constante especifica el algoritmo por defecto
```

A partir de versión 3.0.11:
```php 
    $hasher = new toba_hash(apex_pa_algoritmo_hash);
    $hash = $hasher->hash($clave);                 //No se especifica sal, se genera internamente 
```

* Para realizar la **verificación** de un hash

Hasta el momento:
```php
    $hash = encriptar_con_sal($clave_usr, apex_pa_algoritmo_hash, $clave_bd);
    $valido = hash_equals($clave_bd, $hash); 
```

A partir de versión 3.0.11:
```php 
    $hasher = new toba_hash(apex_pa_algoritmo_hash);
    $valido = $hasher->verify($clave_usr, $clave_bd);
```

A partir de la versión 3.1.0 la función encriptar_con_sal devolverá una excepción por lo que es recomendado se realicen los cambios antes expuestos al código previo a migrar a dicha version.
