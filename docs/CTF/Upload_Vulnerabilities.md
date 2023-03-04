# Upload Vulnerabilities

*****

<https://tryhackme.com/room/uploadvulns>
Основная задача - обход фильтров ограничивающих загрузку вредоносного ПО для RCE.


1. Через расширение Wapalyzzer определяем на чем вертится backend - node.js
2. На <https://www.revshells.com/> находим node.js RCE сохраняем его в файл.
3. Enumerate через gobuster: ``gobuster dir ``[``http://jewel.uploadvulns.thm``](http://jewel.uploadvulns.thm)`` -w /usr/share/wordlist/directory-2.3.small.txt``
4. Исследовав source код находим js функцию - фильтр которая принимает только .jpg и .jpeg
5. Находим 3 директории: modules, admin - для запуска скриптов из диреткории modules, content - там хранятся загруженные файлы.
6. Перехватив запросы через [BurpSuite](../CyberSec/Tools/Burp_Suite.md) вырезаем функцию фильтр.
7. Понимаем, что  кроме фильтров на клиентской стороне есть еще и на серверной, так как не удается загрузить файл с расширением .js
8. Изменяем расширение на разрешенное > загружаем файл.
9. Включаем listener
10. Запускаем загруженный файл через **<http://jewel.uploadvulns/admin/../RCE.js>**


—
В процессе работы дополнительно обнаружилось то, что если изменить тип файла через редактирование **[Magic number](https://en.wikipedia.org/wiki/List_of_file_signatures) **обойти серверный фильтр получится, однако запустить файл нет, так как node.js не интерпретирует его как js код. 

