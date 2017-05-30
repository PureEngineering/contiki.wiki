To get started, you will need the following hardware and software tools:

### Hardware

* Canary 
* CC2650 SensorTag
* CC2531 USB Dongle
* CC Debugger
* 536-30102B JTAG Adapter
* Micro USB cable, FTDI cable, Ribbon Cable

### Software Installation

#### Git

Download the latest [Git] (https://git-scm.com/downloads) installer.

Once the installer has downloaded, follow the setup wizard to complete the install.

Open Command Prompt or Git Bash and type in the following command:
```
git --version
```
If you see the version number, git has installed successfully.

#### GNU ARM Toolchain

##### Windows

Download the [gcc-arm-none-eabi-x-win32.exe] (https://launchpad.net/gcc-arm-embedded) installer.

After the installer is finished downloading, go through the installation instructions and complete the installation.

Add the path to your environment variable by checking the box during installation. Or, add C:\Program Files(x86)\GNU Tools ARM Embedded\x\bin to your environment variable.

Open Command Prompt and type in the following command: 
```
arm-none-eabi-gcc --version 
```
If it returns the version number, then the toolchain installed correctly.

#### MSYS

Follow these instructions to install [MSYS] (http://www.mingw.org/wiki/msys).

Add C:\MinGW\msys\1.0\bin to your environment variable.

#### SmartRF Flash Programmer

Download both [Flash Programmer and Flash Programmer v2] (http://www.ti.com/tool/flash-programmer?keyMatch=flash%20programmer%20smartRF&tisearch=Search-EN).

#### SRecord

Download and unzip [SRecord] (https://sourceforge.net/projects/srecord/?source=typ_redirect).

Change the unzipped folder name to bin and place it in your C:\ directory.

Add C:\bin to your environment variable.