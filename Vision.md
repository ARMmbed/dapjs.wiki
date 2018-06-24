The vision for DAPjs is to enable access to the [CMSIS-DAP interface](https://www.keil.com/pack/doc/CMSIS/DAP/html/index.html) exposed by firmware such as [DAPLink](https://github.com/ARMmbed/DAPLink) as a JavaScript compatible library.

This will include read and write access to AP and DP registers as well as transfer functionality (including bulk transfer).

It is envisioned that multiple transports may be used to access USB in order to increase usability across JavaScript environments including Web (using WebUSB) and desktop/server (using HID/USB in Node.js).