**Parameters**: [$type](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values), [$stationID](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values)  
**Example**:
```php
$povodi->srazky("pvl", "STPL|3");
```
**Response example**:
```
Array
(
    [info] => Array
        (
            [source] => http://www.pvl.cz/portal/
            [station] => KS Jíno
            [watercourse] => Berounka
            [data] => Array
                (
                    [0] => Array
                        (
                            [date] => 1602500400
                            [rain] => 0
                            [temperature] => 10.2
                        )

                    [1] => Array
                        (
                            [date] => 1602496800
                            [rain] => 0.2
                            [temperature] => 9.6
                        )
                )
            [images] => Array
                (
                    [0] => http://www.pvl.cz/portal/Srazky/Images/grafy/GrafSS24T_3_UHJI.png
                )
        )
)
```