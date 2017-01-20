# 3д принтер CTC Creator

## Характеристики

* Размеры печати: 225 * 145 * 155mm
* Точности слоёв: 0.1mm-0.5mm
* Типы файлов: stl, gcode
* Диаметр сопла: 0.4mm
* Диаметр пластика: 1.75mm
* Расстояние между двумя экструдерами 3.35 см

ПО для работы: [Slic3r](http://slic3r.org/)

Конфигурация Slic3r: https://github.com/FabLab61/quick_start/blob/master/slic3r_settings.ini

Start G-code:

```
G28 home all axes
G92 X260 Y145 Z0
G1 Z5 F5000 lift nozzle
```

IP адрес в локальной сети: http://192.168.1.102 (Octoprint)

Логин: school2016, пароль: fab12shenzhen

Можно также загружать файлы g-кода и запускать печать через Telegram-бота @octopi_pavelsr_bot

Полезные статьи:

http://fabnews.ru/fablabs/item/ufo/blog/69.html


# Одноплатные компьютеры

Raspberry Pi, Banana Pi,  Orange Pi, BeagleBone и т.д.

Запись образа на SD-карточку (в примере это том /dev/sdc)

```
pv -tpreb 2016-09-23-raspbian-jessie.img | sudo dd of=/dev/sdc bs=64M
```

Добавление пользователей

```
sudo adduser [--home  DIR] user
```

Автоподключение к нужной wifi точке

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

```
network={
    ssid="MYSSID" 
    #psk="passphrase" 
    psk=59e0d07fa4c7741797a4e394f38a5c321e3bed51d54ad5fcbd3f84bc7415d73d
} 
```

# Lasersaur

Калиброванные значения ``firmware/src/config.h``:

```
#define CONFIG_X_STEPS_PER_MM 88.88888888 //microsteps/mm (no integers, e.g. use 80.0 instead of 80)
#define CONFIG_Y_STEPS_PER_MM 181.80
#define CONFIG_Z_STEPS_PER_MM 33.33333333 //microsteps/mm (no integers, e.g. use 80.0 instead of 80)
```