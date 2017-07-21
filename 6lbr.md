# 6lbr Setup Guide (NOT FINISHED)

Follow these steps to install and setup 6lbr on your computer.
This guide assumes you are running Ubuntu.

This guide is based off of 6lbr's github wiki.

https://github.com/cetic/6lbr/wiki/Other-Linux-Software-Configuration

https://github.com/cetic/6lbr/wiki/6LBR-Interface-Configuration

## Install

```
sudo apt-get install git bridge-utils build-essential libncurses5-dev
cd ~
git clone https://github.com/cetic/6lbr
cd 6lbr
git submodule update --init --recursive
cd examples/6lbr
make all
make plugins
make tools
sudo make install
sudo make plugins-install
sudo update-rc.d 6lbr defaults
```

## Configuration
Copy this file into your /etc/6lbr/6lb.conf file. 
```
MODE=ROUTER
#MODE=SMART-BRIDGE
#MODE=RPL-RELAY
#MODE=FULL-TRANSPARENT-BRIDGE
#MODE=NDP-ROUTER
#MODE=6LR
#MODE=RPL-ROOT

RAW_ETH=0
BRIDGE=1
CREATE_BRIDGE=0
DEV_BRIDGE=br0
DEV_TAP=tap0
DEV_ETH=eth0
RAW_ETH_FCS=0

DEV_RADIO=/dev/ttyACM0
BAUDRATE=115200

#Enable this line if radio device is not detected
#SCAN_DEVICE=/usr/lib/6lbr/bb-scan-usb.sh

LOG_LEVEL=4 #INFO and above only
```
Replace `eth0` with whatever ethernet interface that you have. You can find your interfaces by using `ifconfig`

Here is my ifconfig with my ethernet interface
