# curl

*****

Инструмент для взаимодействия с web серверами.

### Примеры использования:


##### Передача POST запроса с параметром file.  
```Bash
curl -d "file=../../../etc/passwd" -X POST http://target.net/some_page.php
```

##### Передача cookies
```Bash
curl -b "cookie_name=cookie_value" http://target.net/some_page.php
```
