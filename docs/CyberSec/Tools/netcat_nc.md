# netcat nc

*****


### Listeners для различных видов shell:

1. reverse shell: **nc ``-lvnp <port-number>``** В случае если будет использоваться порт меньше 1024 - nc запускать нужно через sudo
2. bind shell: ``nc ``**``<target-ip> <choosen-port>``**


### Стабилизация оболочки:

1. Через Python и модуль pty: 

**``python3 -c 'import pty;pty.spawn("/bin/bash")``'**
**``export TERM=xterm``**
suspend nc (via ctrl-z)
**``stty raw -echo;fg``**`` - ``эта команда отключает вводимые символы при написании. Для отключения: **``stty raw echo``**
enter
	

2. Через rlwrap (readline wrapper):

**``sudo apt install rlwrap``**
**``rlwrap nc -lvnp <port>``**
suspend nc (via ctrl-z)
**``stty raw -echo;fg``**
enter


