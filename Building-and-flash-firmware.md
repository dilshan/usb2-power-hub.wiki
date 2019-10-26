### Compiling firmware

**Compiling firmware is an optional step.** This step is necessary only if the provided source code is modified or updated. If you plan to use a compiled binary file which is available in the [release](https://github.com/dilshan/usb2-power-hub/releases) section of this project site, then this "compilation" step is not needed to perform.

The firmware of this USB hub is developed using Microchip MPLAB X IDE and MPLAB XC8 compiler. The compilation process of this firmware is straightforward, and it does not need any additional libraries or configurations. This compiler and IDE are available to [download at Microchip MPLAB homepage](https://www.microchip.com/mplab/embedded-software-center).

### Flashing firmware

Following components are necessary to flash the compiled firmware into MCU:

 - [MPLAB XC8 compiler](https://www.microchip.com/mplab/compilers)
 - [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide)
 - [Microchip PICkit 3 or newer version](https://www.microchip.com/Developmenttools/ProductDetails/PG164130)