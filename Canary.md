###Clone 

Open Command Prompt and clone this repository using the following command: 
git clone https://github.com/PureEngineering/contiki.git

Next, type in the command: cd contiki

Now, type in the command: git submodule update --init --recursive

###Build

cd into the examples/canary/mqtt_protobuf_demo folder and type the following command to build the demo:
make TARGET=srf06-cc26xx BOARD=canary/cc2650

###Flash

Connect the Canary to your laptop or desktop with the micro usb cable.

Open the SmartRF Flash Programmer v2 and flash the hex file found in the examples/canary/mqtt_protobuf_demo folder.
