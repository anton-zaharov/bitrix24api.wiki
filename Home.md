Добро пожаловать в bitrix24api wiki!

# Основные шаблоны применения пакета.

## Установка Lumen в подкаталог существующего сайта, CMS, фрэймворка.

Для написания локального серверного приложения с использованием Lumen требуется хостинг. Очень вероятно, что свой сайт у компании есть, значит и хостинг есть. Проблема заключается в том, что системы, на которых создаются сайты, не любят соседей.
В любом фрэймворке или CMS стало нормой направлять все запросы в одну точку входа index.php. 
Следующие правила mod_rewite встречаются везде, эти - из wordpress:
```
# BEGIN WordPress

<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>

# END WordPress 
```

Lumen, очень удобен к подселению, не требует правки .htaccess (при действующих по умолчанию настройках, об этом чуть позже), все решается редактированием одной строки - пути к файлу приложения. Единственное требование - сайт должен работать на php8 и выше.

Ниже представлен способ установить Lumen в подкаталог работающего на wordpress сайта.
Но сначала немного подготовки. Вряд ли у хостера глобально установлен composer, проверим
```
composer -v
```
если композера нет, установим его локально, в корневой каталог, согласно инструкции с официального сайта [Command-line installation](https://getcomposer.org/download/).

Далее, проверим версию php в cli

```
php -v
PHP 5.4.16 (cli) (built: Apr 14 2020 10:39:35)
Copyright (c) 1997-2013 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2013 Zend Technologies
    with the ionCube PHP Loader + ionCube24 v11.0.1, Copyright (c) 2002-2022, by ionCube Ltd.
```
В cli нам тоже нужен php8 поэтому спрашиваем у провайдера (или ищем сами по стандартным путям) где лежит php8.
Настраиваем alias, лучше положить команду в ~/.profile, чтобы при открытии сессии сразу видеть нужную версию

```
# хостер подсказал путь к php /opt/alt/php80/usr/bin/php

echo "alias "php=\"/opt/alt/php80/usr/bin/php\"" >> ~/.profile

#сразу выполняем команду, чтобы не перезаходить в терминал
source ~/.profile

php -v
PHP 8.0.15 (cli) (built: Jan 19 2022 06:07:43) ( NTS )
Copyright (c) The PHP Group
Zend Engine v4.0.15, Copyright (c) Zend Technologies
```
Ок, теперь у нас есть composer и php8, можно устанавливать Lumen в подкаталог lumen.

```
# мы находимся в корне сайта
php composer.phar create-project laravel/lumen lumen

# создаем копированием вторую точку входа для запросов в адрес lumen
cp lumen/public/index.php index2.php

# и редактируем в нем путь к файлу приложения app.php

nano index2.php

/*
|--------------------------------------------------------------------------
| Create The Application
|--------------------------------------------------------------------------
|
| First we need to get an application instance. This creates an instance
| of the application / container and bootstraps the application so it
| is ready to receive HTTP / Console requests from the environment.
|
*/

$app = require __DIR__.'/lumen/bootstrap/app.php'; // редактируем здесь

```
Все! Запросы к нашему Lumen должны иметь вид https://site.ru/index2.php/foo/bar

При дефолтном значении параметра AcceptPathInfo Апач будет направлять запросы в физически существующий index2.php, собирая хвост /foo/bar в PATH_INFO.
Процитирую здесь документацию апача: 
> This directive controls whether requests that contain trailing pathname information that follows an actual filename (or non-existent file in an existing directory) will be accepted or rejected. The trailing pathname information can be made available to scripts in the PATH_INFO environment variable.

> For example, assume the location /test/ points to a directory that contains only the single file here.html. Then requests for /test/here.html/more and /test/nothere.html/more both collect /more as PATH_INFO.

