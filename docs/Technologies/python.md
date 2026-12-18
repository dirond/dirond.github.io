# python

*****


#### venv
Виртуальное окружение - сущность позволяющая изолировать проект в системе. Необходимо для того, чтобы не возникало конфликтов в зависимостях между различными проектами.

Создание:
```Bash
# Создание окружения
python3 -m venv /path/to/project
# Активация окружения
source /path/to/project/bin/activate
```

#### pip и разные версии Python

Для вызова pip специально для python2.7:

```Bash
python2.7 /usr/bin/pip install module-for-python2
```