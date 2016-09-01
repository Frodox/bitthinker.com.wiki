Приведу пример для `CentOS 7` и `apache-2.4`. Для других версий конфиг может отличаться. Для закрытия директории с помощью пароля, необходимо выполнить следующие шаги.

#### Настроить доступ к каталогу по паролю

Для этого достаточно поместить в целевой каталог файл `.htaccess` со следующим содержимым:
```
AuthType Basic
AuthName "Password required"
Require valid-user
AuthUserFile /var/www/password-file-htpasswd
```

Убедитесь, что на сервере разрешено использовать `.htaccess` для используемого виртуального хоста (присутствует директива `AllowOverride AuthConfig` где-то выше в настройках сайта), иначе не произойдёт никаких изменений.

Альтернативно, можно добавить содержимое выше в конфигурационный файл сайта (`/etc/httpd/conf.d/mysite.conf`) внутрь директивы `<Directory>`:
```
<Directory "/path/to/sercret/dir">
    AuthType Basic
    AuthName "Password required"
    Require valid-user
    AuthUserFile /var/www/password-file-htpasswd
</Directory>
```

#### Создать файл с пользователями и паролями

Создание новой базы:
```
# htpasswd -c /var/www/password-file-htpasswd myuser
New password: 
Re-type new password: 
Adding password for user frodox
```

Добавление пользователя в уже сущестсвующую:
```
# htpasswd /var/www/password-file-htpasswd test
```

Теперь перезагружаем apache, и всё готово.
```
# systemctl restart httpd
```

### Литература
* [http://httpd.apache.org/docs/current/howto/auth.html](Authentication and Authorization)