## Common Instructions
Access to the RC truck is achieved remotely through a wireless connection.  The wireless network is a private wireless network hosted in the Room 306 Lab that is not associated with the University wifi.  The ssid and password are given below:

`SSID:  ME457_Command`

`Password:  raspberry`

You will need to connect the remote computer (your laptop) to this network in order to gain access to the RC truck.  Once connected to the network, the RC truck is accessible by its host name (where the last number is the identification number of your quad):

`Quadcopter Host Name:  ME457_Quad<x>`

Or by its IP address (the last number of the IP address is the identification number of your quad minus 1, for Quad1, the IP address is 192.168.1.160):

`Quadcopter IP Address:  192.168.1.16<x>`

## Accessing RC Truck Through Secure Shell (Command Line)

The RC truck can be accessed via secure shell (in this case an SSH emulator “PuTTY” will be used from within Windows).  This will give you a terminal interface (not a GUI).  Enter your quadcopter IP address or hostname into the appropriate fields in PuTTY.  The username and password are given below:

`User:      pi`

`Password:  raspberry`

Use the following command:Once you have opened the secure shell you need to navigate to the correct directory in order to do anything useful.  Use the following command to navigate to the NewCodeTruck folder:

`cd  Navio2/C++/Examples/NewCodeQuad`

Note that this is not the absolute path to the NewCodeTruck directory.  The full path to this directory will be needed when transferring files to and from the RC truck later.  The full path is given below.

`Full Path:  /home/pi/Navio2/C++/Examples/NewCodeQuad`

## Accessing RC Truck Through WinSCP

It is also possible to handle the file transfer through a utility like WinSCP instead of by directly manipulating terminal commands.  In order to do this you will need the IP address for the truck.  Note, there is no way to get a graphical remote session into the truck (like remote desktop).  Even if you are using WinSCP, you will still need to use a secure shell terminal in order to run commands on the truck.

## Terminal Multiplexer

Terminal sessions started through the wifi secure shell can die when the connection to the router is lost.  In order to be able to take the car outside and still run the code you must open a terminal multiplexer session.  Terminal multiplexer sessions are started by typing the following command into the console:

`tmux` 

A new session will be created.  A green bar will display at the bottom of the shell displaying the current time and the session name.  If nothing else is running at the bash prompt (inside the tmux session) you can detach from a session by typing

`tmux  detach`

More frequently there is a script running and detaching must be accomplished with keyboard shortcuts.  The keyboard sequence to detach from a tmux session is:  

Press and release:	`CTRL+b`

Press and release:	`d`

The console should reflect that a tmux session has been detached.  The session will continue to run in the background unless it is killed from a client computer or power is lost on the RaspberryPi.

To kill a tmux session (done executing the program, multiple sessions accidentally opened at once, etc.) it is easiest to first attach to a session in progress.  In most cases only a single session is currently running and the command:

`tmux  attach`

Is sufficient to connect to the desired session.  If more than one tmux session is currently active (not recommended), you may have to specify which session specifically you desire to connect to with an identifier flag after the command.
The current session is easily killed by typing the following command:

`tmux  kill-session`

There are also commands which can be run from the console (not inside a tmux session) to kill a specific session without first attaching to that section.  If you need to use these commands Google is your friend.

Copying Input files to the Quad
Input files for the quad should be text files saved in csv format with the title:

`prescribed_input.csv`

The files should be two columns (with no text headers) with the left column representing the steering command and the right command representing the throttle command.  The files can be a maximum of 3000 lines long (representing 30 seconds of input at a 100Hz sampling rate).  Files may be shorter than the maximum of 3000 lines.  Files longer than 3000 lines will be truncated.  A diagram of what a file might look like in Excel is given below

**TABLE 1**

Large magnitude input signals are clamped down in a saturation block inside the code.  If you pass a command that is too large, the code will apply the maximum command in the intended direction but it will not apply the command input magnitude.  The actual input to the steering servos and ESC will be logged in the file.  If you send a command that is too large your actual input will not match your designed input.
Maximum and minimum values for inputs commands are given below.

**TABLE 2**

## Running the Code on the RC Truck

After opening a secure shell and navigating to the NewCodeTruck directory, the code can be run by typing:

`sudo ./NewCode -d <log file suffix>`

The “-d” flag causes the code to apply a suffix to the log file.  You should use something which makes your log files easy to identify (such as your name).  Do not use any special characters or spaces in the log file suffix.

Once the code is started, a new log file will be created each time the kill-switch is turned off.
