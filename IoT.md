# Одноплатные компьютеры на Linux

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