# System.d also known as systemd

Qt is Cross-Platform, but to understand what a Service or Daemons is and what the difference is, we have the World of Windows, and it calls this a Service, but for the most part, we what them to do the same thing, which is, to run without a GUI or Terminal, and if you need it to run in a Terminal see https://github.com/Skycoder42/QtService/tree/master/examples/service/TerminalService, so understand this is only running in memory, with no GUI, and no Terminal. 

## About Tutorial

This Tutorial is to help you understand what you need to know about using QtService using systemd, and will only cover the basics, but I will include links to more detailed articles to help you.

## About systemd

To understand systemd I will reference this GitHub project: https://github.com/systemd,
luckily you only need to understand how to use it, so I will not get into a lot of the finer details of it,
since that is covered at that link.

## About the Example for this Tutorial

I will use Echo Server and Echo Control for this Tutorial, you can follow along at https://github.com/Skycoder42/QtService/tree/master/examples/service/EchoService, for the first part of this tutorial.

When you write a system.d in Qt using QtService, you will want to start from scratch, meaning start without your app being in it, this will make it easier for you to integrate it later, because you will need to have a very solid foundation to start with, so we will first look at how the server works.

## About the service file

First, we need to talk about systemd unit, when you write an app, you need to have a service file, this tells systemd everything it needs to know about your service, and you can name it what you want, in this case, its echoservice, so we will name it echoservice.service, and we need to install it, meaning to copy it somewhere that root can execute it, so let us now look at this file.

If you look at https://github.com/Skycoder42/QtService/blob/master/examples/service/EchoService/echoservice.service.in

```ini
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
the Type is "notify", and the NotifyAccess=exec, depending on if its Windows or Unix (Linux, Mac, Unix...), 
for example, in Windows, all exec has an "exe" extension, not so in Unix, so in Unix its echoservice, 
in Windows its echoservice.exe.

This is where you define what this service can do,
ExecStart, ExecReload, and ExecStop, 
correspond with functions: onStart, onReload, and onStop in echoservice.cpp.

WatchdogSec is a Watch Dog Timer and is set in seconds, do not think your app with be more responsive by setting this to a lower number, like every second, check this out first: https://www.freedesktop.org/software/systemd/man/systemd.service.html#WatchdogSec=, this is a timeout, and that is not a good thing to set too low nor too high.

Restart=on-abnormal, you can look at the link above and find other options, and what these all mean, 
but that is beyond the scope of this tutorial to explain them all, only to point them out,
and explain why they are the way they are, and what you might want to change for your own app.

## About the qmake pro file

Notice how TARGET is defined in the qmake file echoservice.pro:

```qmake
# Echo Server.pro qmake file
# I will define all the variables you need to change for you project at the top
# Target is the Name of this Application, you can change it to fit your needs
TARGET               = echoservice
# I will define my TARGET folder here:
TARGET_FOLDER        = EchoService
# This is here to allow you to move this example to another folder with less work
EXAMPLES_FOLDER      = "Comment to run outside of Examples folder"
# we use app as our template for an exec
TEMPLATE             = app
# we set QT to service, which is a path to QtServer
QT                  += service
# we remove the GUI
QT                  -= gui
# configure as a concole
CONFIG              += console
# and do not bundle it
CONFIG              -= app_bundle
# These are the files we need
HEADERS             += $${TARGET}.h
SOURCES             += $${TARGET}.cpp main.cpp
# This is a varabile to hold our SUBSTITUTES
QMAKE_SUBSTITUTES   += $${TARGET}.service.in scinstall.bat.in $${TARGET}.plist.in
# Note the qmake variable $$QMAKE_SUBSTITUTES, if you want to know the value do this:
message($$QMAKE_SUBSTITUTES)
# now set them as Distrobution files
DISTFILES           += $$QMAKE_SUBSTITUTES $${TARGET}.socket
# Now the target.path can get confusing
# the qmake variable $$[QT_INSTALL_EXAMPLES], will look for example.pro
# service is a path that has the examples in it,
# and where this one is from, as such,
# check where its built
!isEmpty(EXAMPLES_FOLDER) {
    # if running from inside the examples folder do this
    target.path = $$[QT_INSTALL_EXAMPLES]/service/$${TARGET_FOLDER}
} else {
    # outside with do this
    target.path = $${TARGET_FOLDER}
}
# if running outside it, do this, where $${TARGET_FOLDER} is the variabl for the folder name,
# Do not cargo-cult this! basically means to keep in lean and mean,
# it will ignore stuff that is not set in this target correcly
# not to add all the default extras, if true, it means debug is added
!install_ok: INSTALLS  += target
# This is where the Magic takes place for specific OS
# Windows uses bat files
win32: install_svcconf.files                += $$shadowed(scinstall.bat)
# Mac uses plist
else:macos: install_svcconf.files           += $$shadowed($${TARGET}.plist)
# If Linux but not Andriod
else:linux:!android: install_svcconf.files  += $$shadowed($${TARGET}.service) $${TARGET}.socket
install_svcconf.CONFIG                      += no_check_exist
# check where its built
!isEmpty(EXAMPLES_FOLDER) {
    # if running inside the examples folder
    install_svcconf.path                     = $$[QT_INSTALL_EXAMPLES]/service/$${TARGET_FOLDER}
} else {
    # if running outside it
    install_svcconf.path                     = $${TARGET_FOLDER}
}
# append to INSTALLS
!install_ok: INSTALLS                       += install_svcconf
################################ End of File ##################################
```

You will want to change this for your own app `TARGET = echoservice`,
and any reference to is,
you will note in the service file that `RuntimeDirectory=$$TARGET`,
the $$ is qmakes way of defining variables, like bash $,
you can use $${TARGET}, 
and you can access any of these in code, more on that later.

## About the socket file

You will find Sockets information at https://github.com/Skycoder42/QtService/blob/master/examples/service/EchoService/echoservice.socket

```ini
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

## About the main.cpp file

If we look at the echo server main, we see

```c
#include "echoservice.h"
/******************************************************************************
** main(int argc, char *argv[])                                               *
*******************************************************************************/
int main(int argc, char *argv[])
{
    EchoService svc(argc, argv);
    QCoreApplication::setApplicationName(QStringLiteral("echoservice"));
    QCoreApplication::setApplicationVersion(QStringLiteral("1.0.0"));
    //...
    return svc.exec();
}
/******************************* End of File *********************************/
```

Note that you do not create a normal Qt App, you can set the QCoreApplication setApplicationName and setApplicationVersion, that is used for Settings, and other metadata, but note how it sets the name to echoservice and sets the version.

## About Code Style and Comments

I added code comments to help break the sections up into parts that are easier to read,
these are not Doxygen, and that is because they are harder for most people to read, 
and I used the c standard, and not the JavaScript Hack format:

```c
// C Standard
if (true)
{
   doThis();
}
```

```javascript
// JavaScript Standard
if (true) {
   doThis();
}
```

Most people, even programmers, do not know, that the reason for the JavaScript having the bracket on the same line, was due to some versions of the JavaScript Engine, that do not have inline functions only option, 
which forces you to put all your code on one line or in-line aka inline, function {}, meaning all on one line,
but in JavaScript, you can have multiple lines, and why this hack works, why people use it in C, is beyond me, 
but if you do not like it, remove this from the Tutorial, or just understand why I formated it this way, I have been programming for 51 years, so I am old school, sorry about the Personal remark, remove these if you copy this tutorial, for my site its fine, but this is not written for just my site, but actually for QtService and QtHttpServer by QtLabs, as a lack of knowing if they will have this built-in, my site is more geared to finding how to do it, regardless, I will need my Qt Service app, and if you are reading this, so do you, so let us get started.

## About the header file

Now we take a look at echoserver.h

```c
#ifndef ECHOSERVICE_H
#define ECHOSERVICE_H

#include <QtService/Service>
#include <QtNetwork/QTcpServer>
#include <QDebug>
#include <QTcpSocket>
#include <QTimer>
/******************************************************************************
** class EchoService                                                          *
*******************************************************************************/
class EchoService : public QtService::Service
{
        Q_OBJECT
        
    public:
        explicit EchoService(int &argc, char **argv);
        
    protected:
        bool preStart() override;
        CommandResult onStart() override;
        CommandResult onStop(int &exitCode) override;
        CommandResult onReload() override;
        CommandResult onPause() override;
        CommandResult onResume() override;
        
    private Q_SLOTS:
        void newConnection();
        
    private:
        QTcpServer *_server = nullptr;
        
        static QByteArray host(QTcpSocket *socket);
        
}; // end class EchoService
#endif // ECHOSERVICE_H
/******************************* End of File *********************************/
```

First thing you will notice is that it inherits  only from QtService::Service, 
and not your normal way for a typical Qt App, and why I said its best to start from scratch,
so you fully understand what you are getting into, literally, you have to insert your code into this framework, so you need to understand how it works first.

## About the server code

Now the code for Echo Server looks like this:

```c
#include "echoservice.h"
/******************************************************************************
** EchoService Constructor                                                    *
*******************************************************************************/
EchoService::EchoService(int &argc, char **argv) : Service(argc, argv)
{

}
/******************************************************************************
** preStart                                                                   *
*******************************************************************************/
bool EchoService::preStart()
{
    qDebug() << Q_FUNC_INFO;
    qInfo() << "Service running with backend:" << backend();

    addCallback("SIGUSR1", []()
    {
        qDebug() << "SIGUSR1";
    });
    addCallback("SIGUSR2", []()
    {
        qDebug() << "SIGUSR2";
        return 42;
    });

    return true;
}
/******************************************************************************
** onStart                                                                    *
*******************************************************************************/
QtService::Service::CommandResult EchoService::onStart()
{
    qDebug() << Q_FUNC_INFO;
    _server = new QTcpServer(this);
    connect(_server, &QTcpServer::newConnection, this, &EchoService::newConnection);

    auto socket = getSocket();
    auto ok = false;
    if(socket >= 0)
    {
        qDebug() << "Using activated socket descriptor:" << socket;
        ok = _server->setSocketDescriptor(socket);
    }
    else
    {
        qDebug() << "No sockets activated - creating normal socket";
        ok = _server->listen();
    }
    if(ok)
        qInfo() << "Started echo server on port" << _server->serverPort();
    else
    {
        qCritical().noquote() << "Failed to start server with error" << _server->errorString();
        qApp->exit(EXIT_FAILURE);
    }

    return CommandResult::Completed;
}
/******************************************************************************
** onStop                                                                     *
*******************************************************************************/
QtService::Service::CommandResult EchoService::onStop(int &exitCode)
{
    Q_UNUSED(exitCode)
    qDebug() << Q_FUNC_INFO;
    _server->close();
    return CommandResult::Completed;
}
/******************************************************************************
** onReload                                                                   *
*******************************************************************************/
QtService::Service::CommandResult EchoService::onReload()
{
    qDebug() << Q_FUNC_INFO;
    _server->close();
    if(_server->listen())
        qInfo() << "Restarted echo server on port" << _server->serverPort();
    else
    {
        qCritical().noquote() << "Failed to restart server with error" << _server->errorString();
        qApp->exit(EXIT_FAILURE);
    }

    return CommandResult::Completed;
}
/******************************************************************************
** onPause                                                                    *
*******************************************************************************/
QtService::Service::CommandResult EchoService::onPause()
{
    qDebug() << Q_FUNC_INFO;
    _server->pauseAccepting();
    return CommandResult::Completed;
}
/******************************************************************************
** onResume                                                                   *
*******************************************************************************/
QtService::Service::CommandResult EchoService::onResume()
{
    qDebug() << Q_FUNC_INFO;
    _server->resumeAccepting();
    return CommandResult::Completed;
}
/******************************************************************************
** newConnection                                                              *
*******************************************************************************/
void EchoService::newConnection()
{
    qDebug() << Q_FUNC_INFO;
    while(_server->hasPendingConnections())
    {
        auto socket = _server->nextPendingConnection();
        socket->setParent(this);
        connect(socket, &QTcpSocket::readyRead, socket, [socket]()
        {
            auto msg = socket->readAll();
            qDebug() << host(socket) << "Echoing:" << msg;
            socket->write(msg);
        });
        connect(socket, &QTcpSocket::disconnected, socket, [socket]()
        {
            qInfo() << host(socket) << "disconnected";
            socket->close();
            socket->deleteLater();
        });
        connect(socket, QOverload<QAbstractSocket::SocketError>::of(&QTcpSocket::error), socket, [socket](QAbstractSocket::SocketError error)
        {
            qWarning() << host(socket) << "Socket-Error[" << error << "]:" << qUtf8Printable(socket->errorString());
        });
        qInfo() << host(socket) << "connected";
    }
}
/******************************************************************************
** host(QTcpSocket *socket)                                                   *
*******************************************************************************/
QByteArray EchoService::host(QTcpSocket *socket)
{
    return (QLatin1Char('<') + socket->peerAddress().toString() + QLatin1Char(':') + QString::number(socket->peerPort()) + QLatin1Char('>')).toUtf8();
}
/******************************* End of File *********************************/
```

To break down how this QtService app works, we will look at the Constructor, 
`EchoService(int &argc, char **argv) : Service(argc, argv)`, 
notice how it passes all the arguments from main and sends them to Service,
and it creates the background headless, meaning no GUI, and no Ternmial, console app,
that basically just runs in a loop and listens for commands, so the constructor does not need to do anything for echo server,
but this is where your app will also not want to live,
as you can see from this code, `_server` is where this app lives and dies.

Some Notes:

```bash
Arch Linux or Manjaro install using yay, any AUR helper will work
yay --noconfirm --needed -S qt5-service
Arch Linux or Manjaro remove
yay --noconfirm -R qt5-service

Install via GitHub
cd workspace
git clone https://github.com/Skycoder42/QtService.git

or Not sure this is required but does not hurt, it only gets extra submodules and all their dependencies if they exist.

git clone --recursive --recurse-submodules https://github.com/Skycoder42/QtService.git

cd QtService

qmake
make qmake_all
make all
make doxygen
make lrelease
sudo make install

sudo /path/echoservice --backend standard
sudo /path/echoservice --backend systemd
sudo /path/echoservice --backend systemd reload
sudo /path/echoservice --backend systemd stop
sudo /path/echoservice --backend systemd start
sudo /path/echoservice --backend systemd enable
sudo /path/echoservice --backend systemd diable
 
# Default TCP port 6627
# User this to debug print function you are in qDebug() << Q_FUNC_INFO;
```
## Progress

This is a work in progress, feel free to file any issues, and you can copy and edit this to your needs, this is a Copyleft, meaning you copy and paste it into your site without having to reference where you got, or given any credit to the original author, making it easy to assimilate and its futile to resist because you do not have to assume anything, this means can do what you want with it, so it has no Copyright or License, you can use whatever License you require.

### End of File end of Tutorial
