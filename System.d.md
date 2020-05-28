# System.d also known as systemd

Qt is Cross-Platform, but to understand what a Service or Daemons is and what the difference is, we have the World of Windows, 
and it calls this a Service, but for the most part, we what them to do the same thing, which is, to run without a GUI or Terminal, 
so understand this is only running in memory, with no GUI, and no Terminal. 

This only applies to systemd, there are older services, but most modern Linux OS uses systemd, 
normally the unit files, that store the information about the service, are stored in /lib/systemd/system,
let us look at the Unit file, and example its content.

### Section Directives for [Unit]

The [Unit] section is used for defining metadata for the unit and configuring the relationship of the unit to other units, 
and although section order does not matter to systemd when parsing the file, 
this section is often placed at the top because it provides an overview of the unit, the directives that we will use in the [Unit] section are:

Description=: This directive can be used to describe the name and basic functionality of the unit. It is returned by various systemd tools, 
so it is good to set this to something short, specific, and informative.

Documentation=: This directive provides a location for a list of URIs for documentation. These can be either internally available man pages or web-accessible URLs. 
The systemctl status command will expose this information, allowing for easy discoverability.

After=: The units listed in this directive will be started before starting the current unit. 
This does not imply a dependency relationship and one must be established through the above directives if this is required.

### The [Service] Section

The [Service] Section is used to provide the configuration that is only applicable for services, 
one of the basic things that should be specified within the [Service] section is the Type= of the service. 
This categorizes services by their process and daemonizing behavior. 
This is important because it tells systemd how to correctly manage the service and find out its state.
The Type= directive can be one of the following:

simple: The main process of the service is specified in the start line. This is the default if the Type= and Busname= directives are not set, 
but the ExecStart= is set. 
Any communication should be handled outside of the unit through a second unit of the appropriate type (like through a .socket unit if this unit must communicate using sockets).

forking: This service type is used when the service forks a child process, exiting the parent process almost immediately. 
This tells systemd that the process is still running even though the parent exited.

oneshot: This type indicates that the process will be short-lived and that systemd should wait for the process to exit before continuing on with other units. 
This is the default Type= and ExecStart= are not set. It is used for one-off tasks.

dbus: This indicates that unit will take a name on the D-Bus bus. When this happens, systemd will continue to process the next unit.

notify: This indicates that the service will issue a notification when it has finished starting up. 
The systemd process will wait for this to happen before proceeding to other units.

We will use notify as the type.

NotifyAccess=: This specifies access to the socket that should be used to listen for notifications when the “notify” service type is selected This can be “none”, “main”, or “all. 
The default, "none”, ignores all status messages. 
The “main” option will listen to messages from the main process and the “all” option will cause all members of the service’s control group to be processed.

ExecStart=: This specifies the full path and the arguments of the command to be executed to start the process. 
This may only be specified once (except for “oneshot” services). If the path to the command is preceded by a dash “-” character, 
non-zero exit statuses will be accepted without marking the unit activation as failed.

ExecReload=: This optional directive indicates the command necessary to reload the configuration of the service if available.

ExecStop=: This indicates the command needed to stop the service. If this is not given, the process will be killed immediately when the service is stopped.

Restart=: This indicates the circumstances under which systemd will attempt to automatically restart the service. 
This can be set to values like “always”, “on-success”, “on-failure”, “on-abnormal”, “on-abort”, or “on-watchdog”. 
These will trigger a restart according to the way that the service was stopped.

### Section Directives for [Install]

The [Install] section, is optional and is used to define the behavior of a unit if it is enabled or disabled. 
Enabling a unit marks it to be automatically started at boot. In essence, 
this is accomplished by latching the unit in question onto another unit that is somewhere in the line of units to be started at boot, 
because of this, only units that can be enabled will have this section. The directives within dictate what should happen when the unit is enabled:

WantedBy=: The WantedBy= directive is the most common way to specify how a unit should be enabled. 
This directive allows you to specify a dependency relationship in a similar way to the Wants= directive does in the [Unit] section. 
The difference is that this directive is included in the ancillary unit allowing the primary unit listed to remain relatively clean. 
When a unit with this directive is enabled, a directory will be created within /etc/systemd/system named after the specified unit with .wants appended to the end. 
Within this, a symbolic link to the current unit will be created, creating the dependency. 
For instance, if the current unit has WantedBy=multi-user.target, 
a directory called multi-user.target.wants will be created within /etc/systemd/system (if not already available) and a symbolic link to the current unit will be placed within. 
Disabling this unit removes the link and removes the dependency relationship.

## About Tutorial

This Tutorial is to help you understand what you need to know about using WeBookServer using systemd, and will only cover the basics, 
but I will include links to more detailed articles to help you.

## About systemd

To understand systemd I will reference this GitHub project: https://github.com/systemd,
luckily you only need to understand how to use it, so I will not get into a lot of the finer details of it,
since that is covered at that link.

## About the Example for this Tutorial

I will use Echo Server and Echo Control for this Tutorial, you can follow along at https://github.com/Light-Wizzard/WeBookServer, for the first part of this tutorial.

When you write a system.d in Qt using WeBookServer, you will want to start from scratch, 
meaning start without your app being in it, this will make it easier for you to integrate it later, 
because you will need to have a very solid foundation to start with, so we will first look at how the server works.

## About the service file

First, we need to talk about systemd unit, when you write an app, you need to have a service file, 
this tells systemd everything it needs to know about your service, and you can name it what you want, 
in this case, its WeBookServer, so we will name it WeBookServer.service, 
and we need to install it, meaning to copy it somewhere that root can execute it, so let us now look at this file.

```ini
[Unit]
Description=WeBookServer Service
Documentation=https://github.com/Light-Wizzard/WeBookServer
After=network-online.target WeBookServer.socket

[Service]
Type=notify
NotifyAccess=exec
ExecStart=$${target.path}/$$TARGET --backend systemd
ExecReload=$${target.path}/$$TARGET --backend systemd reload
ExecStop=$${target.path}/$$TARGET --backend systemd stop
#ExecEnable=$${target.path}/$$TARGET --backend systemd enable
#ExecDisable=$${target.path}/$$TARGET --backend systemd disable

WatchdogSec=10
Restart=on-abnormal
RuntimeDirectory=/lib/systemd/system/$$TARGET

[Install]
#WantedBy=multi-user.target
WantedBy=default.target
```
[Unit] is the section that systemd will use to identify this service, it gets its Type from here, 
the Type is "notify", and the NotifyAccess=exec, depending on if its Windows or Unix (Linux, Mac, Unix...), 
for example, in Windows, all exec has an "exe" extension, not so in Unix, so in Unix its WeBookServer, 
in Windows its WeBookServer.exe.

This is where you define what this service can do,
ExecStart, ExecReload, and ExecStop, 
correspond with functions: onStart, onReload, and onStop in WeBookServer.cpp.

WatchdogSec is a Watch Dog Timer and is set in seconds, do not think your app with be more responsive by setting this to a lower number, 
like every second, check this out first: https://www.freedesktop.org/software/systemd/man/systemd.service.html#WatchdogSec=, 
this is a timeout, and that is not a good thing to set too low nor too high.

Restart=on-abnormal, you can look at the link above and find other options, and what these all mean, 
but that is beyond the scope of this tutorial to explain them all, only to point them out,
and explain why they are the way they are, and what you might want to change for your own app.

## About the qmake pro file

Notice how TARGET is defined in the qmake file WeBookServer.pro:

```qmake
# WeBookServer.pro qmake file
requires(qtHaveModule(network))
# I will define all the variables you need to change for you project at the top
# Target is the Name of this Application, you can change it to fit your needs
TARGET               = WeBookServer
DEFINES             += APP_TARGET=\\\"$${TARGET}\\\"
# I will define my TARGET folder here:
TARGET_FOLDER        = WeBookServer
#
TARGET_DEPLOY_FOLDER = "deploy"
#
PACKAGE_FOLDER_NAME = "com.github.Light-Wizzard.WeBookServer"
#
#BUILD_ON_TRAVIS    = "Comment to build locally"
#
DESTDIR              = $$clean_path("$${_PRO_FILE_PWD_}/$${TARGET_DEPLOY_FOLDER}")
# The value of the does not matter, it only checks for isEmpty
MY_SILENT_MESSAGE = "COMMENT-TO-SILENCE-MESSAGES"
# VERSION Section
# Specifies the version number of the application if the app template is specified or the version number of the library if the lib template is specified.
win32:VERSION = 0.1.0.0 # major.minor.patch.build
else:VERSION  = 0.1.0   # major.minor.patch
DEFINES             += APP_VERSION=\\\"$${VERSION}\\\"
# we use app as our template for an exec
TEMPLATE             = app
# we set QT to service, which is a path to QtServer
# Project ERROR: Unknown module(s) in QT: service
QT                  *= core network
# we remove the GUI
QT                  -= gui
# configure as a concole
CONFIG              *= cmdline
CONFIG              *= console
CONFIG              *= warn_on utf8_source executable c++17 thread
# and do not bundle it: cmdline
CONFIG              -= app_bundle
unix {
    CONFIG          *= x11
}
# These are the files we need
HEADERS     += mylogger.h   mythread.h   myserver.h
SOURCES     += mylogger.cpp mythread.cpp myserver.cpp main.cpp
# now set them as Distrobution files
DISTFILES           += $$clean_path($$absolute_path("$${TARGET}.service"))
DISTFILES           += $$clean_path($$absolute_path("$${TARGET}.plist"))
DISTFILES           += $$clean_path($$absolute_path("scinstall.bat"))
DISTFILES           += $$clean_path($$absolute_path("$${TARGET}.socket"))
DISTFILES           += $$clean_path($$absolute_path("LICENSE"))
DISTFILES           += $$clean_path($$absolute_path("README.md"))
#
# The following define makes your compiler emit warnings if you use
# any Qt feature that has been marked deprecated (the exact warnings
# depend on your compiler). Please consult the documentation of the
# deprecated API in order to know how to port your code away from it.
DEFINES     *= QT_DEPRECATED_WARNINGS
# You can also make your code fail to compile if it uses deprecated APIs.
# In order to do so, uncomment the following line.
# You can also select to disable deprecated APIs only up to a certain version of Qt.
# disables all the APIs deprecated before Qt 6.0.0
DEFINES     *= QT_DISABLE_DEPRECATED_BEFORE=0x060000
# undefined symbol: _ZdlPvm, version Qt_5
QMAKE_CXXFLAGS += "-fno-sized-deallocation"
### function messenger("message") #############################################
###### This wraps all message calls so they can be silenced with one comment
defineTest(messenger) {
    !isEmpty(MY_SILENT_MESSAGE) {
        message($$1)
    }
}
# Show Qt Info
defineTest(showQtInfo) {
    messenger("***-> ************* Show Qt Info Begin ************* <-***")
    messenger(Qt version: $$[QT_VERSION])
    messenger(Qt is installed in $$[QT_INSTALL_PREFIX])
    messenger(Qt resources can be found in the following locations:)
    messenger(Documentation: $$[QT_INSTALL_DOCS])
    messenger(Header files: $$[QT_INSTALL_HEADERS])
    messenger(Libraries: $$[QT_INSTALL_LIBS])
    messenger(Binary files (executables): $$[QT_INSTALL_BINS])
    messenger(Plugins: $$[QT_INSTALL_PLUGINS])
    messenger(Data files: $$[QT_INSTALL_DATA])
    messenger(Translation files: $$[QT_INSTALL_TRANSLATIONS])
    messenger(Settings: $$[QT_INSTALL_SETTINGS])
    messenger(Examples: $$[QT_INSTALL_EXAMPLES])
    messenger(Demonstrations: $$[QT_INSTALL_DEMOS])
    messenger("***<- ************* Show Qt Info End ************* ->***")
}
showQtInfo("")
### function checkAllFilesExist(file_list) ####################################
defineTest(checkAllFilesExist) {
    files = $$1
    for(FILE, files) {
        !exists($$FILE) {
            error("File does Not Exist -> $$FILE")
        }
    }
}
checkAllFilesExist($$HEADERS)
checkAllFilesExist($$SOURCES)
checkAllFilesExist($$DISTFILES)
#checkAllFilesExist(/usr/include/qt/WeBookServer/service.h)
#checkAllFilesExist($$MY_WeBookServer_LIB)
# Create folders if they do not exist
#
# Windows Users:
# If you can not run mkdir in a terminal see the below link
# https://www.windowscentral.com/install-windows-subsystem-linux-windows-10
defineTest(ifNotExistFolderCreate) {
    theFolder = $$1
    exists($$theFolder) {
            messenger("Folder Exists -> $$theFolder")
        } else {
                QMAKE_POST_LINK += $$quote(mkdir $${theFolder} $$escape_expand(\n\t))
                export(QMAKE_POST_LINK)
                messenger("Created Folder -> $$theFolder")
    }
}
# call the function above
ifNotExistFolderCreate("$${DESTDIR}")
# Copies the given files to the destination directory
defineTest(copyToDestdir) {
    files = $$1
    messenger("files=$$files")
    for(FILE, files) {
        messenger("FILE=$$FILE")
        DDIR = $$DESTDIR
        messenger("DDIR=$$DDIR")
        # Replace slashes in paths with backslashes for Windows
        win32:FILE ~= s,/,\\,g
        win32:DDIR ~= s,/,\\,g
        # create return link
        messenger("copyToDestdir($$FILE, $$DDIR)")
        QMAKE_POST_LINK += $$QMAKE_COPY $$quote($$FILE) $$quote($$DDIR) $$escape_expand(\\n\\t)
    }
    export(QMAKE_POST_LINK)
}
# call the function above
copyToDestdir($$DISTFILES) # a variable containing multiple paths
#
# Now the target.path can get confusing
# the qmake variable $$[QT_INSTALL_EXAMPLES], will look for example.pro
# service is a path that has the examples in it,
# and where this one is from, as such,
# check where its built
    # if running outside it
!isEmpty(BUILD_ON_TRAVIS) {
    unix {
        isEmpty(PREFIX) {
            PREFIX = "/$${DESTDIR}/lib/systemd/system/$${TARGET_FOLDER}"
        }
    }
} else {
    isEmpty(PREFIX) {
        PREFIX = "/$${DESTDIR}"
    }
}
target.path             = "$${PREFIX}"
install_svcconf.path    = "$${PREFIX}"
#
# if running outside it, do this, where $${TARGET_FOLDER} is the variabl for the folder name,
# Do not cargo-cult this! basically means to keep in lean and mean,
# it will ignore stuff that is not set in this target correcly
# not to add all the default extras, if true, it means debug is added
!install_ok: INSTALLS  += target
# This is where the Magic takes place for specific OS
# Windows uses bat files
win32: install_svcconf.files                += $$shadowed($$clean_path($$absolute_path("scinstall.bat")))
# Mac uses plist
else:macos: install_svcconf.files           += $$shadowed($$clean_path($$absolute_path("$${TARGET}.plist")))
# If Linux but not Andriod
else:linux:!android: install_svcconf.files  += $$shadowed($$clean_path($$absolute_path("$${TARGET}.service"))) $$clean_path($$absolute_path("$${TARGET}.socket"))
install_svcconf.CONFIG                      += no_check_exist
# append to INSTALLS
!install_ok: INSTALLS                       += install_svcconf
messenger("INSTALLS=$$INSTALLS")
messenger("target.path=$$target.path")
################################ End of File ##################################

```

You will want to change this for your own app `TARGET = WeBookServer`,
and any reference to is,
you will note in the service file that `RuntimeDirectory=$$TARGET`,
the $$ is qmakes way of defining variables, like bash $,
you can use $${TARGET}, 
and you can access any of these in code, more on that later.

## About the socket file

```ini
[Unit]
Description=WeBookServer Service Socket
Documentation=https://github.com/Light-Wizzard/WeBookServer
After=network.target
PartOf=WeBookServer.service

[Socket]
ListenStream=6633

[Install]
WantedBy=sockets.target
```


Note that you do not create a normal Qt App, you can set the QCoreApplication setApplicationName and setApplicationVersion, 
that is used for Settings, and other metadata, but note how it sets the name to WeBookServer and sets the version.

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

Most people, even programmers, do not know, that the reason for the JavaScript having the bracket on the same line, was due to some versions of the JavaScript Engine, 
that do not have inline functions only option, 
which forces you to put all your code on one line or in-line aka inline, function {}, meaning all on one line,
but in JavaScript, you can have multiple lines, and why this hack works, why people use it in C, is beyond me, 
but if you do not like it, remove this from the Tutorial, or just understand why I formatted it this way, I have been programming for 51 years, 
so I am old school, sorry about the Personal remark, remove these if you copy this tutorial, for my site its fine, but this is not written for just my site, 
but actually for WeBookServer and QtHttpServer by QtLabs, as a lack of knowing if they will have this built-in, my site is more geared to finding how to do it, regardless, 
I will need my Qt Service app, and if you are reading this, so do you, so let us get started.


## Progress

This is a work in progress, feel free to file any issues, and you can copy and edit this to your needs, this is a Copyleft, 
meaning you copy and paste it into your site without having to reference where you got, or given any credit to the original author, 
making it easy to assimilate and its futile to resist because you do not have to assume anything, this means can do what you want with it, 
so it has no Copyright or License, you can use whatever License you require.

### End of File end of Tutorial
