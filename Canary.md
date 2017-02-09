###Clone 

Open a Command Line Interface and type in the following commands:
``` 
git clone https://github.com/PureEngineering/contiki.git
cd contiki
git submodule update --init --recursive
```

###Build

Leave the Command Line open and type in the following commands:
```
cd examples/canary/mqtt_protobuf_demo
make TARGET=srf06-cc26xx BOARD=canary/cc2650
```

###Flash

Before you flash, you must connect the Canary to your laptop or desktop.

1. Connect your FTDI cable and Ribbon cable to your JTAG adapter.
2. Connect the other end of the Ribbon cable to the Canary.
3. Connect the FTDI cable into your computer.

You are now ready to flash.

Open the SmartRF Flash Programmer v2 and flash the hex file found in the 
examples/canary/mqtt_protobuf_demo folder.
