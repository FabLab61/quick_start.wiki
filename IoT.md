# Одноплатные компьютеры на Linux

Raspberry Pi, Banana Pi,  Orange Pi, BeagleBone и т.д.

## Питание

Рекомендуется использовать зарядку на 2.5А и AWG20 USB cable


## Запись образа на SD-карточку (в примере это том /dev/sdc)

```
dd bs=4M if=2017-04-10-raspbian-jessie.img of=/dev/sdX
```

C progress bar:
```
pv -tpreb | dd bs=4M if=2017-04-10-raspbian-jessie.img of=/dev/sdX
```


Через pipe

```
unzip -p 2017-01-11-raspbian-jessie.zip | pv -tpreb | sudo dd of=/dev/null bs=64M
```

dcfldd:

```
sudo dcfldd if=Armbian_5.25_Lamobo-r1_Ubuntu_xenial_default_3.4.113.img of=/dev/sdc bs=64M
```

GUI:

https://etcher.io/


## Если образ не загружается правильно

Прежде чем пробовать другой образ

* Проверьте с другим USB кабелем (возможно не хватает питания)
* Проверьте другую SD-карты
* Убедитесь что запись происходит без ошибок (лучше всего писать ether'ом)

## Добавление пользователей

```
sudo adduser [--home  DIR] user
```

## Добавить пользователя к группе (полезно в dialout, docker и т.д)

```
sudo usermod -aG docker $USER
```



## Автоподключение к нужной wifi точке

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

```
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1


network={
    ssid="MYSSID" 
    #psk="passphrase" 
    psk=59e0d07fa4c7741797a4e394f38a5c321e3bed51d54ad5fcbd3f84bc7415d73d
} 
```

## Включить ssh из коробки

По умолчанию ssh на Raspberry Pi выключен

В разделе boot сделать `sudo touch ssh`



## Авторизация без утомительного ввода пароля каждый раз

Два варианта:

1) ``ssh-copy-id id@server``

2) ``sshpass`` - требует сохранения пароля в явном виде где-нить в текстовом файлике


## Генерация ssh ключа

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```


## Поиск свободных ssh портов на локальном хосте

```
netstat -ntulp | grep LISTEN
```

```
netstat -ntulp | grep LISTEN | grep 80
```


## Добавление своих команд

Глобальное решение - симлинк на нужный скрипт в `/usr/local/bin` или в /usr/bin

Например

```
sudo ln -s /full/path/to/your/file /usr/local/bin/name_of_new_command
sudo ln -s /root/certbot-auto /usr/local/bin/certbot

```

Для конкретного юзера - редактировать `~/.bashrc`

Альтернатива - использование alias


## Узнать куда подключился com порт

```
dmesg | grep tty
```

## Управление пинами через shell

* [WiringPi](https://projects.drogon.net/raspberry-pi/wiringpi/)
* [pigpio](http://abyz.co.uk/rpi/pigpio/index.html)


## VPN

https://github.com/kylemanna/docker-openvpn

https://github.com/jpetazzo/dockvpn

Чтобы vpn подключался автоматически нужно ovpn файл положить в /etc/openvpn

## Установка переменных окружения

``` OVPN_DATA="ovpn-data-fabmarkt" ```

[Подробнее](https://askubuntu.com/questions/58814/how-do-i-add-environment-variables)

## Запуск Docker на RaspberryPi

Любой образ запустить не получится,только для архитектуры ARM.
Базовые образы можно найти на:

https://hub.docker.com/r/resin (единственный образ с работающей из коробки wiringpi)

https://hub.docker.com/r/armhf/ (old)

https://hub.docker.com/u/arm32v6/

https://github.com/alexellis/docker-arm

## Запуск docker-compose на Raspberry PI

```
sudo apt-get -y install python-pip
sudo pip install docker-compose
```


## Постоянное монтирование диска в /etc/fstab

1. Посмотреть UUID

```
sudo blkid
```

2. Создать точку монтирования

```
sudo mkdir /media/windows
```

3. Добавить в fstab

Образец

```
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
UUID=be35a709-c787-4198-a903-d5fdc80ab2f8  /media/nas  ntfs-3g  auto,users,uid=1000,gid=100,dmask=027,fmask=137,utf8  0  0
```

## Изменение дефолтного имени хоста

```
sudo nano /etc/hostname
sudo nano /etc/hosts
```