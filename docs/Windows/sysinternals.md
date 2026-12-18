# Sysinternals

Можно запускать напрямую с сайта <https://live.sysinternals.com/>, главное чтобы был включен и установлен WebDAV клиент. В Win10 он имеется, но по умолчанию не включен:

```cmd
PS C:\windwos\system32> get-service webclient

Status		Name		DisplayName
------		-----		-----------
Stopped		WebClient	webclient

PS C:\windwos\system32> start-service webclient

Status		Name		DisplayName
------		-----		-----------
Running		WebClient	webclient
```

