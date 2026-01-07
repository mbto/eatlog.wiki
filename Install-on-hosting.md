* Download user and database https://raw.githubusercontent.com/mbto/eatlog/refs/heads/master/eatlog.sql
* Import to MySQL:

Unix:
```
mysql -u root --password=root --comments eatlog < "/opt/eatlog/eatlog.sql"
```
Windows:
```
"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root --password=root --comments eatlog < "C:\eatlog\eatlog.sql"
```

* Download eatlog from [releases](https://github.com/mbto/eatlog/releases) (.jar)
* Download config file `application.yml` from https://raw.githubusercontent.com/mbto/eatlog/master/src/main/resources/application.yml

* Configure values in `application.yml` as you need:
```
server:
  port: 8080
  servlet:
    context-path: /

eatlog:
  datasource:
    jdbcUrl: jdbc:mysql://127.0.0.1:3306/eatlog
    schema: eatlog
    username: eatlog
    password: eatlog (or yours)
...
```
* Put GeoLite2-City.mmdb (from MaxMind GeoLite2 database or "google mirrors"): to /etc/nginx/geoip/GeoLite2-City.mmdb

* Create launch script:

Unix - launch.sh:
```
#!/bin/bash
java -jar /opt/eatlog/eatlog.jar --spring.config.location=/opt/eatlog/application.yml >> /opt/eatlog/logs/eatlog.log 2>&1
```
or
```
#!/bin/bash
java -jar /opt/eatlog/eatlog.jar --spring.config.location=/opt/eatlog/application.yml --logging.file.name=/opt/eatlog/logs/eatlog.log
```
or /etc/systemd/system/eatlog.service
```
[Unit]
Description=eatlog java app
After=mysql.service

[Service]
WorkingDirectory=/opt/eatlog/
ExecStart=/usr/lib/jvm/jdk-25/bin/java -jar /opt/eatlog/eatlog.jar --spring.config.location=/opt/eatlog/application.yml --logging.file.name=/opt/eatlog/logs/eatlog.log
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```
Windows - launch.bat:
```
@echo off
start "eatlog" "C:\Program Files\Java\jdk-25\bin\java.exe" -jar C:\eatlog\eatlog.jar --spring.config.location=C:\eatlog\application.yml --logging.file.name=C:\eatlog\logs\eatlog.log
exit
```
* Eatlog available at [http://yours_eatlog_domain/](http://yours_eatlog_domain/) (default is [http://127.0.0.1:8080/](http://127.0.0.1:8080/))
* Create OAuth 2.0 Client ID at https://oauth.yandex.ru/
* Redirect URI is https://yours_eatlog_domain/account
* Fill **setting table**:
```
yandex_client_id
yandex_client_secret
```
* Log-in via Yandex for auto-create account and Logout at [https://yours_eatlog_domain/account](https://yours_eatlog_domain/account)
* Go to MySQL manager, add json-roles in **account table (column roles)** to your account:
```
["admin", "owner"]
```
* Change settings as you need at [http://yours_eatlog_domain/settings](http://yours_eatlog_domain/settings)

Done

For graceful shutdown eatlog on `Ctrl+C` or signal `kill process_pid`

