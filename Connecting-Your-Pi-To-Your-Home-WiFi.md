From the command line in the terminal, type in the following command EXACTLY.

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

You should see something similar to this image below.

![](https://user-images.githubusercontent.com/39631648/91206545-f4066c80-e6cc-11ea-8fd8-7128f545e83e.png)

Within the " " write the corresponding information. Your Wifi network name and password must be written exactly.

Once you are done, press the following keys:

`Ctrl + X`

`SHIFT + Y`

`ENTER`

Now, go to your internet browser and type the following:

`192.168.1.1`

From here you should be able to check to see the devices connected to the WiFi (even if the WiFi isn't connected to the internet). Depending on your internet service provider, you may have to check the connected devices another way. For example, to check the devices connected to a Google Fiber router you need to check on a website. This process is found with a simple Google search.

The Pi should now always auto connect to any WiFi listed in the WPA config file within a few seconds.