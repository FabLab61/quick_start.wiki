Прошивку для Arduino скачиваем отсюда https://github.com/grbl/grbl

Скетч для сборки и прошивки лежит в ```https://github.com/grbl/grbl/tree/master/grbl/examples/grblUpload```

Для того чтобы Arduino IDE увидела <grbl.h> нужно [импортировать](https://github.com/grbl/grbl/issues/688) исходники в папку libraries Arduino 

Настройки GRBL

http://www.shapeoko.com/wiki/index.php/Grbl#Configuring_Grbl

http://www.shapeoko.com/wiki/index.php/Grbl_Configuration

https://github.com/grbl/grbl/wiki/Flashing-Grbl-to-an-Arduino

http://www.shapeoko.com/forum/viewtopic.php?f=3&t=7676&p=60641 - обновление для grbl

http://shapeoko.github.io/Docs/helloworld.html

https://github.com/grbl/grbl/wiki/Interfacing-with-Grbl

Моторы которые стоят у нас: SM24HT47-1684B (1.8°Nema 17, 42mm)

Прошивка по умолчанию: GRBL 0.8c

Скрипт для лёгкой прошивки http://dl.dropbox.com/u/54312401/grbl/grblflash на Linux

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


(steps/mm x) $0 = 43.74 (steps/mm x)
$1 = 43.74 (steps/mm y)
$2 = 320.00 (steps/mm z)
$3 = 30 (microseconds step pulse)
$4 = 500.00 (mm/min default feed rate)
$5 = 500.00 (mm/min default seek rate)
$6 = 0.10 (mm/arc segment)
$7 = 28 (step port invert mask. binary = 00011100)
$8 = 25.00 (acceleration in mm/sec^2)
$9 = 0.05 (cornering junction deviation in mm)