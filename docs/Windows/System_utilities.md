# Системные утилиты Windows

*****

Для вызовы системных утилит/сервисов в windows используются следующие команды:

!!!Warning "Обрати внимание"
	Некоторые команды при запуске в Powershell могут не работать в виду того, что их наименование соответствует некоему алиасу. Лучше лишний раз прожать tab, для того чтобы добавить расширение .exe в случае необходимости.


| Команда|Наименование|Примечание|
|--------|-----------|---------|
|`accesschk64.exe`|Получение информации о дискреционном доступе к объекту|**из пакета Sysinternals**|
| `certmgr.msc`|Certificates managment tool|Управление сертификатами|
|`cmdkey`| Отображение информации о сохраненных логинах/паролях|
| `compmgmt`|Computer managment|Управление компьютером|
| `control`|Control panel with all settings.|Можно запустить конфигурацию отдельного сервиса через `control /name %Microsoft.%SERVICE_NAME%`|
| `dsa.msc`|AD Users and Computers add-in|Оснастка для управления пользователями и компьютерами в AD|
|`icacls.exe`|Работа с правами над файлами| Просмотр, редактирование(`/grant`)|
| `ipconfig`|Show information about network adapters setings||
| `hostname`|Display name of the current host||
| `lusrmgr.msc`|Local users and group managment tool| Управление локальными пользователями|
| `msconfig`|System configuration panel||
|`msiexec`|CLI для запуска msi пакетов|
| `msinfo32`|System information||
| `net`|CLI utility for managing system.|Use NET HELP $COMMAND for get help about $command|
| `netstat`|Show current TCP/IP connections||
|`reg query`|Запросы к реестру|
| `resmon`|Resource monitor||
|`runas`|Запуск от имени другого пользователя|С ключом `/savecred` можно использовать учетки из `cmdkey`|
| `sc.exe`| Управление сервисами|Запуск, остановка, изменение, получение информации|`qc` для запроса сервиса|
|`schtasks`|CLI для Scheduler|
|`takeown`|Стать владельцем файла|
| `wf.msc`|Windows firewall||
| `whoami`|Dislplay the domain\\name of current user||
|`wmic`|CLI для Windows managment tools|Deprecated в 10 винде. Аналог в pwsh - `Get-WmiObject`|




