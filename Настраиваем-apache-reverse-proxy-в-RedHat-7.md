### Особенности.

Представим, что на одном IP находится несколько сайтов и apache использует 
Name-Based разделение виртуальных хостов.
Пусть хост имеет IP `192.168.51.14`
и на нём находится 2 сервера - GitLab и Redmine.
Redmine висит на порту `80`,
а GitLab на `8888`, и через ReverseProxy (на хосте) он также висит на порту `80`.

Далее, если мы, допустим, обращаемся
`curl 192.168.51.14`

запрос идёт на `80`-й порт, и какой нам сайт отдастся по умолчанию?
Правильно, тот, конфиг которого `apache` обработал первым.
Т.е. если настройки серверов прописаны в порядке
```
/etc/httpd/conf.d/gitlab.conf
/etc/httpd/conf.d/redmine.conf
```

то GitLab в алфавитном порядке обработается `apache`-сервером первым, и на
подобный запрос `curl`-а будет отдаваться он.
Чтобы указать отдельный домен (`ServerName`) при запросах через `curl` следует
выполнить следующую команду
```bash
curl -H "Host: redmine" 192.168.51.14
```

т.е. мы добавляем `http`-заголовок к нашему запросу, на основе которого
`apache`-сервер уже знает какой сайт нам требуется.

В случае организации удалённого доступа из дома вида
```bash
cat ~/.ssh/config
Host work
        HostName user.myvnc.com
        Port 5010
        User vasya
        # gitlab
        LocalForward 5002 192.168.51.14:80
        # redmine
        LocalForward 5003 192.168.51.14:80

# cat /etc/apache2/vhosts.d/work.conf

NameVirtualHost 127.0.0.1:80
        
<VirtualHost 127.0.0.1:80 >
    ServerName zimbra
    ProxyPass / http://localhost:5001/
    ProxyPassReverse / http://localhost:5001/
</VirtualHost>
        
<VirtualHost 127.0.0.1:80 >
    ServerName gitlab
    ProxyPass / http://localhost:5002/
    ProxyPassReverse / http://localhost:5002/
</VirtualHost>
        
<VirtualHost 127.0.0.1:80>
    ServerName redmine
    ProxyPass / http://localhost:5003/
    ProxyPassReverse / http://localhost:5003/
</VirtualHost>
```

Это работать не будет.
Потому что локальный reverse-proxy определит, скажем, что по имени `redmine`
следует сделать запрос на `localhost:5003`
Этот порт проброшен на удалённую машину на `192.168.51.14:80`
и запрос туда и отправится, но `ServerName` будет пустой, и вернётся страница по умолчанию.
Нужно научить `apache` отправлять `serverName`.

Для этого необходимо добавить опцию `ProxyPreserveHost On` в настройки `reverseProxy`

Смотрим док: 
http://httpd.apache.org/docs/2.4/vhosts/examples.html#proxy

> When enabled, this option will pass the Host: line from the incoming request
> to the proxied host, instead of the hostname specified in the ProxyPass line.
>
> This option should normally be turned Off. It is mostly useful in special
> configurations like proxied mass name-based virtual hosting, where the
> original Host header needs to be evaluated by the backend server.

Т.е. как раз наш случай.

Результирующие рабочие конфиги для удалённого доступа к рабочим серверам

```bash
cat ~/.ssh/config

Host work
        HostName my.myvnc.com
        #Port 80
        Port 5006
        User user
        IdentityFile ~/.ssh/forLexxHome
        # zimbra
        LocalForward 5001 192.168.51.13:80
        # gitlab
        LocalForward 5002 192.168.51.14:80
        # redmine
        LocalForward 5003 192.168.51.14:80

cat /etc/apache2/vhosts.d/work.conf

NameVirtualHost 127.0.0.1:80

<VirtualHost 127.0.0.1:80 >
    ServerName zimbra
    ProxyPreserveHost On
    ProxyPass / http://localhost:5001/
    ProxyPassReverse / http://localhost:5001/
</VirtualHost>

<VirtualHost 127.0.0.1:80 >
    ServerName gitlab
    ProxyPreserveHost On
    ProxyPass / http://localhost:5002/
    ProxyPassReverse / http://localhost:5002/
</VirtualHost>

<VirtualHost 127.0.0.1:80>
    ServerName redmine
    ProxyPreserveHost On
    ProxyPass / http://localhost:5003/
    ProxyPassReverse / http://localhost:5003/
</VirtualHost>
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
