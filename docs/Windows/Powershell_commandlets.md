# Командлетты Powershell

*****


Смена пароля для доменного пользователя  `$USERNAME`:

```Powershell title='Требование ввода нового пароля'
Set-ADAccountPassword $USERNAME \
-Reset \
-NewPassword \
(Read-Host -AsSecureString -Prompt 'New password')\
-Verbose
```
```Powershell title='Требование сменить пароль при первом использовании'
Set-ADUser \
-ChangePasswordAtLogon $true \
-Identity $USERNAME \
-Verbose
```

Ключи по нижеследующим командам легко гуглятся или берутся из первоисточника в [PowerShell Documention](https://learn.microsoft.com/en-us/powershell/)	

| командлет   | Описание                  |
|:------------|:--------------------------|
| Get-Process | Получает список процессов |
|             |                           |


