# Vision

The vision for DAPjs is to enable access to the [CMSIS-DAP interface](https://www.keil.com/pack/doc/CMSIS/DAP/html/index.html) exposed by firmware such as [DAPLink](https://github.com/ARMmbed/DAPLink) as a JavaScript compatible library.

This will include read and write access to AP and DP registers as well as transfer functionality (including bulk transfer).

It is envisioned that multiple transports may be used to access USB in order to increase usability across JavaScript environments including Web (using WebUSB) and desktop/server (using HID/USB in Node.js).

# Compatability

The library aims to be compatible with the latest LTS release of [Node.js](https://nodejs.org/en/) (currently 6.x.x until April 2019) as well as [WebUSB compatible browsers](https://github.com/WICG/webusb#implementation-status) (currently Chrome only).

Support for newer JavaScript features (such as async/await) should be considered based on the target environments above. Please check the [Node.js compatibility site](https://node.green/) for feature support in Node.js.

# Language
DAPjs is written using [Typescript](https://www.typescriptlang.org/) to take advantage of type checking and newer language features.

[Visual Studio Code](https://code.visualstudio.com/) is a good environment for developing the project.

# Abstraction Points

The DAPjs library is designed to have abstraction points to promote flexibility.

## Transport

The transport layer abstracts the physical access to the debug interface with implementations for:

* [WebUSB](https://wicg.github.io/webusb/) - allowing access from a WebUSB compatible browser or from Node.js using a [shim](https://www.npmjs.com/package/webusb)
* [HID](https://en.wikipedia.org/wiki/Human_interface_device) - allowing access from Node.js to the USB HID interface using the [node-hid npm package](https://www.npmjs.com/package/node-hid)
* [USB](https://libusb.info/) - allowing access from Node.js directly over USB using the [usb npm package](https://www.npmjs.com/package/usb)

## Interface
The interface layer abstracts the debug interface. Currently this supports the [Arm Debug Interface](https://developer.arm.com/docs/ihi0074/a) over CMSIS-DAP.

## Processor
The processor layer abstracts the processor being debugged. Currently this supports [CortexM](https://github.com/ARM-software/CMSIS/tree/master/CMSIS/Include).
