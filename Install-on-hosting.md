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
* Download config file `application.properties` from https://raw.githubusercontent.com/mbto/eatlog/master/src/main/resources/application.properties

* Configure values in `application.properties` as you need:
```
eatlog.datasource.jdbcUrl=jdbc:mysql://127.0.0.1:3306/
eatlog.datasource.username=eatlog
eatlog.datasource.password=eatlog (or yours)
server.servlet.context-path=/
server.port=8080
...
```

* Create launch script:

Unix - launch.sh:
```
#!/bin/bash
java -jar /opt/eatlog/eatlog.jar --spring.config.location=/opt/eatlog/application.properties >> /opt/eatlog/logs/eatlog.log 2>&1
```
or
```
#!/bin/bash
java -jar /opt/eatlog/eatlog.jar --spring.config.location=/opt/eatlog/application.properties --logging.file=/opt/eatlog/logs/eatlog.log
```
Windows - launch.bat:
```
@echo off
start "eatlog" "C:\Program Files\Java\jdk-19\bin\java.exe" -jar C:\eatlog\eatlog.jar --spring.config.location=C:\eatlog\application.properties --logging.file=C:\eatlog\logs\eatlog.log
exit
```
* Eatlog available at [http://yours_eatlog_domain/](http://yours_eatlog_domain/) (default is [http://127.0.0.1:8080/](http://127.0.0.1:8080/))
* Create OAuth 2.0 Client ID at https://console.cloud.google.com/apis/credentials and fill **setting table**
```
google_client_id	383....
google_client_secret	GOC....
google_callback		https://yours_eatlog_domain/account
google_userinfo_url	https://www.googleapis.com/oauth2/v3/userinfo
```
* Log-in via Google for auto-create account and Logout at [https://yours_eatlog_domain/account](https://yours_eatlog_domain/account)
* Go to MySQL manager, add json-roles in **account table (column roles)** to your account:
```
["admin", "owner"]
```
* Change settings as you need at [http://yours_eatlog_domain/settings](http://yours_eatlog_domain/settings)

Done

For graceful shutdown eatlog on `Ctrl+C` or signal `kill process_pid`

