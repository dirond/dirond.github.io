# sc start	System utilities

*****

Для вызовы системных утилит/сервисов в windows используются следующие команды:

| Команда        | Наименование                                    | Примечание                                                             |
|:---------------|:------------------------------------------------|:-----------------------------------------------------------------------|
| certmgr.msc    | Certificates managment tool                     |                                                                        |
| compmgmt       | Computer managment                              |                                                                        |
| control        | Control panel with all settings.                | Also have a possibility to run control /name %Microsoft.%SERVICE_NAME% |
| dsa.msc        | AD Users and Computers add-in                   |                                                                        |
| hostname       | Display name of the current host                |                                                                        |
| ipconfig       | Show information about network adapters setings |                                                                        |
| lusrmgr.msc    | Local users and group managment tool            |                                                                        |
| msconfig       | System configuration panel                      |                                                                        |
| msinfo32       | System information                              |                                                                        |
| net            | CLI utility for managing system.                | Use NET HELP $COMMAND for get help about $command                      |
| netstat        | Show current TCP/IP connections                 |                                                                        |
| resmon         | Resource monitor                                |                                                                        |
| wf.msc         | Windows firewall                                |                                                                        |
| whoami         | Dislplay the domain\\name of current user       |                                                                        |
| sc start\|stop | Start or stop service                           | Use sc start $ServiceName                                              |


