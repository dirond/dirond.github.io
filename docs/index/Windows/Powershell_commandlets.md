# Powershell commandlets

*****


Смена пароля для доменного пользователя  $USERNAME (1 - ввод нового пароля, 2 - требования обязательной смены при первом входе:

1. **``Set-ADAccountPassword $USERNAME -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New password') -Verbose``**
2. **``Set-ADUser -ChangePasswordAtLogon $true -Identity $USERNAME -Verbose``**


Ключи по нижеследующим командам легко гуглятся или берутся из первоисточника в [PowerShell Documention](https://learn.microsoft.com/en-us/powershell/)	
| командлет   | Описание                  |
|:------------|:--------------------------|
| Get-Process | Получает список процессов |
|             |                           |


