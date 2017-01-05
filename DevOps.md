# Системы мониторинга доступности сервисов

Я рекомендую использовать Nagios Core. Он бесплатен, имеет открытый исходный код и его с головой хватает для решения наших задач.

[Исходный код nagios-core](https://github.com/NagiosEnterprises/nagioscore/)

Checkout до определенной версии

```
git checkout tags/release-4.2.4
```

Мануалы по компиляции из сорцов: [1](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/quickstart-ubuntu.html)
[2 (pdf)](https://assets.nagios.com/downloads/nagioscore/docs/Installing_Nagios_Core_From_Source.pdf)

Пользовательская конфигурация состоит из ресурсов и объектов

![nagios config](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/images/configoverview.png)

В ресурсах удобно хранить пароли (ресурсы недоступны для CGI)

В объектах всю основную логику

Объекты = хосты, сервисы, команды, контакты.

Пример конфигурации, проверяющей доступность стартовой странички

```
define command{
       command_name check_http_url
       command_line /usr/local/nagios/libexec/check_http -H $ARG1$
}

define host {
    use         linux-server
    host_name   fablab61.ru
}

define service {
    host_name           fablab61.ru
    service_description FabLab61 main url        
    check_command       check_http_url!fablab61.ru
    max_check_attempts      5
    check_interval          5
    retry_interval          3
    check_period            24x7
    notification_interval   30
    notification_period     24x7
    notification_options    w,c,r
    contact_groups          admins                                         
}
```

Чтобы конфигурация заработала, нужно поместить её в файлик с расширением *.cfg и в директорию, которая прописана в [cfg_dir](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configmain.html#cfg_dir) главного конфига nagios.


Замечания по конфигурации:

1. ```host_name``` должен быть FQDN
2. Проверять, все ли [обязательные параметры](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html) (отмечены красным) учтены

После написания собственных правил рекомендую проверить конфиг (избавляет от необходимости каждый раз делать ```service nagios restart```) : 

```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```

## Плагины

Самый основной: https://www.monitoring-plugins.org/

```
./configure --prefix=/usr/local/nagios --with-cgiurl=/cgi-bin
```


## Полезные ссылки

[Документация](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/toc.html)