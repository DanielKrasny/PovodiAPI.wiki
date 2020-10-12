PovodiAPI is a class now, so there is a function to get stations of **type**s.  
**Parameters**: [$type](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values), [$service](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values)  
**Example**:
```php
$povodi->stations("pla", "sap");
```
**Response example**:
```
Array
(
    [info] => Array
        (
            [source] => http://www.pla.cz/portal/
        )

    [data] => Array
        (
            [0] => Array
                (
                    [id] => 188|1
                    [station] => Albrechtický potok - Mlýnice
                )

            [1] => Array
                (
                    [id] => 2|2
                    [station] => Bělá - Častolovice
                )
        )
)
```