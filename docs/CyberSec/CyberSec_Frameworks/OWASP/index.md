# OWASP

*****


![](/images/OWASP_logo.png)

Top 10 уязвимостей Web приложений по версии OWASP 2021 выглядят так:

1. [Broken Access Control](./Broken_Access_Control) - некорректно настроенный доступ к директориям/функциям сайта/web приложения
2. [Cryptographic failures](./Cryptographic_failures) - некоректно настроенное шифрование и доступ к конфиденциальной информации
3. Injection - различного рода инъекции ([sql](./SQLi), [command](./Injection), [js](./XSS)) возможные из-за некорректной проверки передаваемых данных.
4. [Insecure design](./insecure_design.md) - ошибки проектирования приложения приводящие к обходу авторизации или получении идентификационных данных
5. [Security Misconfiguration](./Security_Misconfiguration) - некорректная конфигурация параметров влияющих на безопасность
6. Vulnerable and outdate components - тут все просто. Старые версии = незакрытые уязвимости. Привет [exploit-db](https://exploit-db.com)
7. [Identification and Authentication failures](./Broken_Authentication) - дефекты в механизмах идентификации и управления сессиями 
8. [Software and data integrity failures](./Insecure_Deserialization) - отсутствие проверки целостности файлов позволит загрузить вредоносный код под видом легитимного. 
9. [Security logging and monitoring failures](./logging_and_monitoring) - Недостаточный мониторинг может привести к распространению атаки и увеличению всякого рода рисков  
10. [Server site request forgery (SSRF)](./SSRF)

—

<https://owasp.org/Top10/>

