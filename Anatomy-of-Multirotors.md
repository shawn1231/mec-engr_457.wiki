![](https://user-images.githubusercontent.com/39631648/91202169-09789800-e6c7-11ea-9296-f0c16d4c167c.PNG)

**GPS Antenna**: The little black box with a coaxial plug. 

**Electronic Speed Controller (ESC)**: Receives a signal from the servo rail on how much power to send the motor. If these start swelling or you smell smoke, or the motors aren't spinning (and you have COMPLETELY ruled out code issues), then replace them.

**Brushless Motors**: These motors will spin either way depending on how the three wires are plugged into the ESCs. It doesn't matter how they're plugged in as long as the combination produces the correct spin direction. The motors are specific to where they should go! Even though they spin both ways, the threads on top only self-tighten into the propellers in one direction.

***Autopilot HAT**: This year, we are using the Auto pHAT from Sparkfun. It has 9-DOF capability with a 3 axis gyroscope, accelerometer, and magnetometer. This where the PWM wires from the ESCs will plug in.

**Battery**: We will be using the 3 cell, 11.1 V batteries. Check the batteries tab for more information on the batteries.

**Servo Rail**: This is where the ESC PWMs connect to the autopilot. make sure the physical location of the PWMs on the rail matches the location you've set up in your code.

**Reciever**: The RC receiver connects to the Autopilot HAT and the information from the transmitter.