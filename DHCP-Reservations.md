# Wireless Access for RaspberryPi-based Devices

At an older iteration of this class, full-featured RaspberryPi operating systems which included Graphical User Interfaces (GUI) were used. In this configuration, devices were accessed by plugging in peripherals (keyboard, monitor, and mouse) or were connected over Ethernet for a local remote connection. Since the goal of the class is to make the devices fly, this paradigm, while convenient for usability was very inconvenient once the free-flight phase of the class began.

Thus an effort was launched in order to make the devices accessible over a wireless connection. This required fixing some shortcomings with the on-board WiFi on the RaspberryPi 3 in addition to removing the GUI in order to lower the required bandwidth for a remote connection. Even with the hard-wired Ethernet connection paradigm, ip address configurations were problematic. Individual devices plugged into individual hosts were assigned IP addresses that were static until they sometimes changed. This causes confusion and hassle for the instructors in making sure the devices could be accessed by students.

In order to relieve the stress of IP address assignment, including avoiding the hassle of configuring static IP addresses on each individual device, DHCP is used on the router for the class. This is convenient because new devices are automatically allowed to connect and the address assignment and conflict management is handled automatically. However, DHCP does not necessarily provide a consistent address for a given device over time.

In order to overcome this shortcoming, a manual DHCP reservation table is creating on the router which ties the hardware (MAC) address for each device to a sequential IP address which remains consistent so long as the RaspberryPi hardware does not need to be changes out (this changes the MAC address and requires a slight reconfiguration of the DHCP table).

Linksys or Cisco routers have traditionally been used for this class (simply out of convenience) and thus the instructions here are specific to those routers. If you are using a different brand, the instructions for creating manual DHCP reservations will vary.

* Navigate to the router homepage `192.168.1.1` and enter the username and password in order to manage the router settings
* Depending on the age of the router, the settings pages vary slight, navigate to `local network` which may be under `settings>connectivity` or `advanced settings>connectivity` etc.
* Click the DHCP Reservations button and a in-page pop-up (or a new window) will appear
* The table will display already reserved addresses as well as currently connected devices
* Choose the device of interest from the connected devices list and copy the MAC address field
* Select `manually add device reservation` and enter the device host name you have chosen (for example `autophat1`) in the Device Name field then enter the IP address according to the chosen convention and finally paste the MAC address into the MAC Address field.
* Do not forget to save the table. This procedure varies from router-to-router, follow the instructions on-screen and use your brain. If you close the window without explicitly saving, your changes will most likely be lost.
* Repeat this procedure for each device

NOTE: in my experience, the MAC Address is the most important part of the reservation and the Device Name field does not matter. However, I have not extensively tested this and I always make a point to set the Device Name field "correctly" according to the established convention.