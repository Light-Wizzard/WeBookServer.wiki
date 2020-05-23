# System.d also known as systemd

Qt is Cross-Platform, but to understand what a Service or Daemons is and what the difference is, we have the World of Windows, and it calls this a Service, it runs without a Terminal, and if you need it to run in a Terminal see https://github.com/Skycoder42/QtService/tree/master/examples/service/TerminalService, so understand this is actually only running in memory, with no GUI, and no Terminal. 

This Tutorial is to help you understand what you need to know about using QtService using systemd, and will only cover the basics, but I will include links to more detailed articles.

To understand systemd you can reference this GitHub project: https://github.com/systemd,
luckily you only need to understand how to use it, so I will not get into a lot of the finer details of it.

I will use Echo Server and Echo Control for this Tutorial, you can follow along at https://github.com/Skycoder42/QtService/tree/master/examples/service/EchoService, for the first part of this tutorial.

When you write a System.d in Qt using QtService, you will want to start from scratch, meaning start without your app being in it, this will make it easier for you to integrate it later, because you will need to have a very solid foundation to start with, so we will first look at how the server works.

First, we need to talk about systemd unit, when you write an app, you need to have a service file, this tells systemd everything it needs to know about your service, and you can name it what you want, in this case, its echoservice, so we will name it echoservice.service, and we need to install it, meaning to copy it somewhere that root can execute it, so let us now look at this file.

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
[Unit] is the section that systemd will use to identify this service, it gets its Type from here, 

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

