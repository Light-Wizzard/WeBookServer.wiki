# System.d also known as systemd


To understand systemd you can reference this website: https://github.com/systemd,
luckily you only need to understand how to use it.

I will use Echo Server and Echo Control for this Tutorial, you can follow along at https://github.com/Skycoder42/QtService/tree/master/examples/service/EchoService.

When you write a System.d in Qt using QtService, 

If you look at https://github.com/Skycoder42/QtService/blob/master/examples/service/EchoService/echoservice.service.in

```
[Unit]
Description=QtService Example Echo Service
Documentation=https://github.com/Skycoder42/QtService
After=network-online.target echoservice.socket

[Service]
Type=notify
NotifyAccess=exec
ExecStart=$${target.path}/$$TARGET --backend systemd
ExecReload=$${target.path}/$$TARGET --backend systemd reload
ExecStop=$${target.path}/$$TARGET --backend systemd stop
WatchdogSec=10
Restart=on-abnormal
RuntimeDirectory=$$TARGET

[Install]
#WantedBy=multi-user.target
WantedBy=default.target
```

You will find Sockets information at https://github.com/Skycoder42/QtService/blob/master/examples/service/EchoService/echoservice.socket

```
[Unit]
Description=QtService Example Echo Service Socket
Documentation=https://github.com/Skycoder42/QtService
After=network.target
PartOf=echoservice.service

[Socket]
ListenStream=6627

[Install]
WantedBy=sockets.target
```

If we look at the echo server main, we see

```
#include "echoservice.h"

int main(int argc, char *argv[])
{
	EchoService svc(argc, argv);
	QCoreApplication::setApplicationName(QStringLiteral("echoservice"));
	QCoreApplication::setApplicationVersion(QStringLiteral("1.0.0"));
	//...
	return svc.exec();
}
```
 
Note that you do not create a normal Qt App, you can set the QCoreApplication setApplicationName and setApplicationVersion, that is used for Settings, and other metadata, but note how it sets the name to echoservice, and sets the version.

