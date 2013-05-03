The sc-hsm-embedded library supports a CardTerminal Application Programming Interface (**CT-API**) layer as specified by [[CT-API](https://www.tuvit.de/cps/rde/xbcr/tuevit_de/CTAPI11EN.pdf)].

To perform basic card terminal operations the **CT-BCS** basic command set interface (see [[CT-BCS](http://www.linuxnet.com/documentation/files/ctbcs.html)]) has been implemented. This interface exposes the following functions which are available through the CT-API layer:

* Request ICC
* Reset Card
* Get Status
* Eject ICC

The CT-API layer utilizes [libusb](http://www.libusb.org/) to issue commands to the [CCID](http://www.usb.org/developers/devclass_docs/DWG_Smart-Card_CCID_Rev110.pdf) interface of the connected reader.

If more than one card reader is connected, the requested card reader is identified by the port number argument of the CT_init() call. The first reader is identified by the value of zero. The sequence of the card readers is determined by the order in which they are connected to the USB bus of the host.