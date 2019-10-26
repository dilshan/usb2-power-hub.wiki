### Compiling firmware

**Compiling firmware is an optional step.** This step is necessary only if the provided source code is modified or updated. If you plan to use a compiled binary file which is available in the [release](https://github.com/dilshan/usb2-power-hub/releases) section of this project site, then this "compilation" step is not needed to perform.

The firmware of this USB hub is developed using Microchip _MPLAB X IDE_ and _MPLAB XC8_ compiler. The compilation process of this firmware is straightforward, and it does not need any additional libraries or configurations. This compiler and IDE are available to [download at Microchip MPLAB homepage](https://www.microchip.com/mplab/embedded-software-center).

### Flashing firmware

Following components are necessary to flash the compiled firmware into MCU:

 - [MPLAB XC8 compiler](https://www.microchip.com/mplab/compilers)
 - [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide)
 - [Microchip PICkit 3 or newer version](https://www.microchip.com/Developmenttools/ProductDetails/PG164130)

To flash firmware connect _PICKit3_ programmer into PCB as illustrated below:

![ICSP connection](https://raw.githubusercontent.com/wiki/dilshan/usb2-power-hub/images/usbhub-icsp-connection.jpg)

At the programming stage, it is necessary to feed supply voltage to the PCB using an external +5V power supply. The most suggested power source is USB +5V output from PC or through mobile phone charging adapter.

Before establishing PICKit3 connectivity, make sure to change the **J7**(_PMODE_) jumper to position **2-3**. 

![PMODE and ICSP jumpers](https://raw.githubusercontent.com/wiki/dilshan/usb2-power-hub/images/icsp-pmode-jumpers.JPG)

After the above steps system is now ready to transfer the firmware. Microchip IPE appears with an uncomplicated UI, and the [programming process is straightforward](https://www.youtube.com/watch?v=GLjbOkDdG6w). Refer to the [IPE documentation](https://www.microchip.com/mplab/mplab-integrated-programming-environment) for more details.

After downloading firmware, disconnect PICKit3 from PCB and restore the **J7** jumper to position **1-2**.