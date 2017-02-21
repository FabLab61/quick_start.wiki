# 3д принтер CTC Creator

## Характеристики

* Размеры печати: 225 * 145 * 155mm
* Точности слоёв: 0.1mm-0.5mm
* Типы файлов: stl, gcode
* Диаметр сопла: 0.4mm
* Диаметр пластика: 1.75mm
* Расстояние между двумя экструдерами 3.35 см

## ПО для работы

## Прошивка

В настоящее время на принтер установлена прошивка [Sailfish](http://www.sailfishfirmware.com/) v 7.7 r01432

### Octoprint

Подготовка к работе:

1) Установить плагин GPX (транслирует G-код в код, понятный прошивкам Makerbot и Sailfish)

2) Прописать все параметры (размер кроватки, диаметр нити и др.) в профиле принтера

3) Параметры подключения: скорость терминала 115 200 (AUTO скорее всего не будет работать, получите Unhandled communication error)

Как сбросить пароль если забыл: https://github.com/foosel/OctoPrint/issues/1063

#### Адрес веб-интерфейса Octoprint в локальной сети FabLab

IP адрес: http://192.168.1.102 (или http://octopi.local на Mac и Linux)

Логин: fablab, пароль: fablab

Можно также загружать файлы g-кода и запускать печать через Telegram-бота https://t.me/octopi_pavelsr_bot

### [Slic3r](http://slic3r.org/)

[ini файлик с конфигурацией Slic3r](https://github.com/FabLab61/quick_start/blob/master/slic3r_settings.ini)

Для корректной работы принтера с осями в стартовом G-коде должны быть эти строчки

```
G28 ;home all axes
G92 X260 Y145 Z0
```

В противном случае принтер может печатать в воздухе

### [Repetier Host](https://www.repetier.com/)




## Полезные статьи

http://fabnews.ru/fablabs/item/ufo/blog/69.html