# webserver

Учебная роль Nginx для Ubuntu 22.04 и Rocky Linux 9.
Параметры: webserver_port, webserver_root, webserver_server_name, webserver_site_title.
Для Rocky нужна коллекция ansible.posix 1.5.4.
На Rocky роль управляет /etc/nginx/nginx.conf и сохраняет предыдущую копию.
На Ubuntu удаляет только стандартную ссылку sites-enabled/default.
В основной работе используется порт 80.

В версии v1.1.0 параметр webserver_gzip (по умолчанию true) включает gzip в конфигурации сайта.
