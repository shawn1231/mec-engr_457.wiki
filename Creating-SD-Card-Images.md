# Introduction
Historically 32GB SD cards have been used for this class. Certainly 16GB or 8GB cards could be used but there is little cost advantage and 32GB are in abundance due to their use on other projects within the lab. The principal disadvantage of using the larger capacity cards concerns time required for creation of images in the event that cards are damaged or lost.
# SD Card Images
Since the RaspberryPi image used is UNIX-based, the easiest way to interact with these cards is through another UNIX-based system (either Linux or Mac). Most researchers in this lab are using Windows machines as their primary computers which limits the options for writing images as well as limits the options for configuring the images prior to installing the cards in the RaspberryPis.

Recently, Linux machines have become widely available for research purposes which allows faster reading/writing of images as well as offers the ability to customize the images prior to booting up the RaspberryPi which vastly speeds up development.

In order to facilitate fast writing and sharing of the created image, the [guide linked here](http://www.aoakley.com/articles/2015-10-09-resizing-sd-images.php) is followed for shrinking the RaspberryPi disk images. This typically allows for a reduction in the image size from 32GB (for the full card, after expanding the root file system from the `rapsi-config` tool) down to around 4GB (an 8 times reduction in size).

Writing an image is much simpler than shrinking an image; although, the instructions are provided in the same [guide](http://www.aoakley.com/articles/2015-10-09-resizing-sd-images.php) for doing this quickly using terminal commands from a Linux machine. Once the card image has been copied and shrunk, Windows machines may be used to write the image. However, use of a Windows machine will not allow for configuring things such as the hostname on the card prior to booting up the RaspberryPi. In situations where 8 or more (16) systems are being configured at once, turning all of the systems on sequentially and logging in, in order to change the hostname so that there are not conflicts on the network can be tedious.

The easiest way to configure many host names quickly is to edit the hostname in the source on the SD card prior to plugging it into a RaspberryPi and booting it up. This is accomplished by mounting the SD card on a UNIX-based system and making the following changes.

* Change the host name of the device by editing the host name in two text files. These files are not on the BOOT partition but on the other partition.
* These files require administrator privileges in order to edit them
* You must be careful not to use absolute paths (start with `/`) here otherwise you will edit the host name of the local machine rather than editing the host name on the SD card
* * From within the file browser, navigate to the correct partition on the SD card
* * Right click in open space and select "open in terminal"
* * Edit the file at `etc/hosts` by typing `sudo nano etc/hostname` (using an extra leading slash here will lead to editing the incorrect file, as the leading slash makes the file path absolute and thus refers to this location on the local machine)
* * Change the host name in the file and exit with `ctrl + z` followed by `y` to confirm and `enter` to accept the filename.
* * Edit the file at `etc/hostname` by typing `sudo nano etc/hosts`
* * Find the line (usually at the end of the file) which looks like the following `127.0.1.1    <whatever your original host name is>` and swap out the original host name for the host name you have chosen to assign
* * Exit and save changes by entering `ctrl + x` followed by `y` then `enter`
* You can now close the terminal, and unmount the SD card. If you do not exit the terminal you may get an error message indicating that the card cannot be removed because it is currently being used.

Two popular Windows tools are linked below. Further information on these tools will not be provided here. These tools can be used on Windows machines which is convenient but often present the slowest and least useful method for creating and burning disk images.
* [Balena Etcher](https://www.balena.io/etcher/)
* [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
