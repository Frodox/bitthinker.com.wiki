### Особенности

Представим, что на одном IP находится несколько сайтов и apache использует Name-Based разделение виртуальных хостов.
Пусть машина имеет IP `192.168.51.14` и на нёй находится 2 сервиса - GitLab и Redmine. Оба висят на `80`-м порту.

В случае прямого обращения по IP `curl 192.168.51.14` запрос идёт на `80`-й порт. Но какой сайт нам отдастся по умолчанию? Правильно - тот, конфиг которого `apache` обработал первым. Т.е. если настройки виртуальный хостов прописаны в порядке
```
/etc/httpd/conf.d/gitlab.conf
/etc/httpd/conf.d/redmine.conf
```

то GitLab в алфавитном порядке обработается `apache`-сервером первым, и на подобный запрос `curl`-а будет отдаваться он. Чтобы указать отдельный домен (`ServerName`) при запросах через `curl` следует
добавить поле `Host`
```bash
$ curl -H "Host: redmine" 192.168.51.14
```

т.е. мы добавляем `http`-заголовок к нашему запросу, на основе которого
`apache`-сервер уже знает какой сайт нам требуется.

В случае организации удалённого доступа к ресурсам, следует научить apache точно также сохранять/передать ServerName, при запросах их браузера. Делается это опцией `ProxyPreserveHost On` в настройки `reverseProxy`

Смотрим док: 
http://httpd.apache.org/docs/2.4/vhosts/examples.html#proxy

> When enabled, this option will pass the Host: line from the incoming request
> to the proxied host, instead of the hostname specified in the ProxyPass line.
>
> This option should normally be turned Off. It is mostly useful in special
> configurations like proxied mass name-based virtual hosting, where the
> original Host header needs to be evaluated by the backend server.

Т.е. как раз наш случай.

И пример рабочих конфигов для удалённого доступа к рабочим ресурсам

```bash
$ cat ~/.ssh/config

Host work
        HostName my.myvnc.com
        Port 5111
        User vasya
        IdentityFile ~/.ssh/forWork
        # gitlab, redmine
        LocalForward 5001 192.168.51.14:80
        # zimbra
        LocalForward 5002 192.168.51.14:80


$ cat /etc/httpd/conf.d/work.conf

NameVirtualHost 127.0.0.1:80
ProxyPreserveHost On

<VirtualHost 127.0.0.1:80 >
    ServerName gitlab
    ProxyPass / http://localhost:5001/
    ProxyPassReverse / http://localhost:5001/
</VirtualHost>

<VirtualHost 127.0.0.1:80 >
    ServerName redmine
    ProxyPass / http://localhost:5001/
    ProxyPassReverse / http://localhost:5001/
</VirtualHost>

<VirtualHost 127.0.0.1:80 >
    ServerName zimbra
    ProxyPass / http://localhost:5002/
    ProxyPassReverse / http://localhost:5002/
</VirtualHost>


$ cat /etc/hosts

127.0.0.1 localhost gitlab redmine zimbra
```

---
См так же
http://serverfault.com/questions/557233/apache-proxy-http-redirect-to-ip-and-set-hostname
RequestHeader set Host "app.internal.domain"

---

* http://www.egoroff.spb.ru/portfolio/mod_proxy.html
* https://access.redhat.com/documentation/en-US/JBoss_Enterprise_Application_Platform/6/html/Administration_and_Configuration_Guide/Install_the_Mod_proxy_HTTP_Connector_Into_Apache_HTTPD.html
* http://linuxnextgen.blogspot.ru/2012/01/reverse-proxy-in-apache.html
* https://httpd.apache.org/docs/2.2/vhosts/examples.html
