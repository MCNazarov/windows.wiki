[Welcome to the windows wiki!](https://habr.com/ru/articles/453676/)

https://github.com/PowerShell/Win32-OpenSSH/releases

1 Распаковываем в C:\Program Files\OpenSSH
Обязательный момент для корректной работы: права на запись в этой директории должны быть только у SYSTEM и у админской группы.

Устанавливаем сервисы скриптом install-sshd.ps1 находящимся в этой директории

`powershell.exe -ExecutionPolicy Bypass -File install-sshd.ps1`


Разрешаем входящие подключения на 22 порт:

`New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22`

 Уточнение: апплет New-NetFirewallRule используется на Windows Server 2012 и новее. В наиболее старых системах (либо десктопных) можно воспользоваться командой:

`netsh advfirewall firewall add rule name=sshd dir=in action=allow protocol=TCP localport=22`

Запускаем сервис:

`net start sshd`

При запуске будут автоматически сгенерированы хост-ключи (если отсутствуют) в %programdata%\ssh

Автозапуск сервиса при запуске системы мы можем включить командой:

`Set-Service sshd -StartupType Automatic`

 Так же, можно сменить командную оболочку по умолчанию (после установки, по умолчанию — cmd):

`New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

 Уточнение: Необходимо указывать абсолютный путь.

Что дальше?

А дальше настраиваем sshd_config, который расположем в C:\ProgramData\ssh. Например:

`PasswordAuthentication no `

`PubkeyAuthentication yes`

И создаем в пользовательской папке директорию .ssh, а в ней файл authorized_keys. Туда записываем публичные ключи.

Важное уточнение: права на запись в этот файл, должен иметь только пользователь, в чьей директории лежит файл.

Но если у вас проблемы с этим, всегда можно выключить проверку прав в конфиге:

`StrictModes no`

