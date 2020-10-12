**Parameters**: [$type](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values), [$stationID](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values)  
**Example**:
```php
$povodi->nadrze("pmo", "25");
```
**Response example**:
```
Array
(
    [info] => Array
        (
            [source] => http://www.pmo.cz/portal/
            [station] => VD Plumlov
            [watercourse] => Hloučela
            [data] => Array
                (
                    [0] => Array
                        (
                            [date] => 1602500400
                            [surface] => 273.28
                            [outflow-rate] => 0.38
                        )

                    [1] => Array
                        (
                            [date] => 1602496800
                            [surface] => 273.28
                            [outflow-rate] => 0.38
                        )
                )
            [images] => Array
                (
                    [0] => http://www.pmo.cz/portal/nadrze/grafy/s25_cz.gif
                    [1] => http://www.pmo.cz/portal/nadrze/grafy/25_cz.gif
                )
        )
)
```