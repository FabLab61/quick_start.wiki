Прошивку для Arduino скачиваем отсюда https://github.com/grbl/grbl

Скетч для сборки и прошивки лежит в ```https://github.com/grbl/grbl/tree/master/grbl/examples/grblUpload```

Для того чтобы Arduino IDE увидела <grbl.h> нужно [импортировать](https://github.com/grbl/grbl/issues/688) исходники в папку libraries Arduino 

Настройки GRBL

http://www.shapeoko.com/wiki/index.php/Grbl#Configuring_Grbl

http://www.shapeoko.com/wiki/index.php/Grbl_Configuration

Моторы которые стоят у нас: SM24HT47-1684B (1.8°Nema 17, 42mm)

типичные:

```
$0=87.489
$1=87.489
$2=320
$3=30
$4=750
$5=1100
$6=0.1
$7=0
$8=9.8
$9=0.05
```