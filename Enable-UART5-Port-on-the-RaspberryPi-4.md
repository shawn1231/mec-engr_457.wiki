The RaspberryPi 4 has extra UART ports (we are going to use one in order to receive remote control (RC) messages. In order to use these ports they must be enabled manually (they are usually switched off by default).

Edit the file at /boot/config.txt using the command `sudo nano /boot/config.txt`. The `boot` directory resides at the root level of the file system, thus the leading `\` is needed so that shell knows we are using a global path. You will need to use `sudo` because this file cannot be edited with normal user permissions.

Add the following line to the end of the file `dtoverlay=uart5`. This line will activate the device tree overlay for the uart5 port (found only on RaspberryPi4). There are also overlays for uart2, uart3 and uart4 which are disabled by default. Unless you have a custom configuration, the port will be labelled ttyAMA1 (the ports are numbered sequentially and AMA0 is already taken, so if this is the first additional uart enabled, it will be ttyAMA1).

You will need to reboot the device in order to load the device tree. This is easily accomplished by issuing the command `sudo reboot`.

One the device has rebooted, issue the command `raspi-gpio get 0-15` to get a printout of the current assignment for the first 15 GPIO pins. If the configuration was successful, you will see `func=TXD5` for GPIO 12 and `func=RXD5` for GPIO 13.