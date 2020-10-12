**Parameters**: [$type](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values), [$stationID](https://github.com/DanielKrasny/PovodiAPI/wiki/Allowed-values)  
**Example**:
```php
$povodi->sap("pla", "188|1");
```
**Response example**:
```
Array
(
    [info] => Array
        (
            [source] => http://www.pla.cz/portal/
            [station] => Mlýnice
            [watercourse] => Albrechtický potok
            [data] => Array
                (
                    [0] => Array
                        (
                            [date] => 1602501300
                            [water-status] => 13
                            [flow] => 0.089
                        )

                    [1] => Array
                        (
                            [date] => 1602500400
                            [water-status] => 13
                            [flow] => 0.089
                        )
                )
            [images] => Array
                (
                    [0] => http://www.pla.cz/portal/SaP/Images/grafy/GrafQH_1_188.png
                )
        )
)
```