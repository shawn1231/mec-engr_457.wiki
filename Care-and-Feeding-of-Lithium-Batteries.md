## Important Notes

* Use 4 cell batteries (4S).

* Use batteries between 1800 - 2300 mAh.

* Charge in balance mode, at 1.0A, 14.8V(4S), with the balance connector plugged in, and a fireproof bag. 

* Do not use batteries below 3.5 V per cell.

* Do not use batteries with excessive swelling or ANY openings in the foil.

* Avoid storing the batteries in very warm or cold areas.

* Be careful not to short the contacts.

* ALWAYS use a battery tester when you're using the batteries and don't leave it plugged in if you aren't using the battery.

* Avoid switching between batteries of different kinds. (ex, don't switch between 3 cells and 4 cells. It can affect the tuning parameters of your quad using as the batteries have different voltages.)


# The Batteries

### What Are They

The batteries we use for the drones are Lithium-ion Polymer batteries (LiPo for short). LiPo cells connected in series are capable of high power capacity and output at a low weight. They are the most common batteries used in drones and due to their composition, they can be shaped into a variety of forms to meet the user's needs without a rigid container to hold them. 

### How To Use Them

The batteries each have a female XT60 connector at the end of the positive and negative terminals. This connector corresponds to the female XT60 connector on the power module of the drone. Our LiPo batteries are 14.8 V, but the Raspberry Pi runs on about 5V and 3A, so the power module takes 5V to the Pi and the rest goes to the octopus cable leading to the ESCs and then power the motors.

When plugging the batteries in, line up the connectors. They only plug in one way. Sometimes they are a little tight and require a bit of a push, but they should fit. To unplug them, pull on the XT60 connectors, NOT the wires or the drone itself. That is how wires get ripped out and parts become ruined.

When using the batteries, ALWAYS use a battery beeper with it. These will beep twice loudly when you plug them in (cover the two holes on top to avoid being deafened, but don't push the button) and beep rapidly again when the battery should be unplugged very soon to avoid draining the battery. When you aren't using the batteries, make sure you unplug the beeper. If you leave the beeper plugged in for a long time while the battery is not in use it will drain the battery. Fortunately, the beeper will still go off once the battery is at a low enough voltage.

### How To Charge Them

We will provide the correct charger and cables to charge the batteries. Plug the charger into a wall outlet, the battery into the XT60 connector (with the banana plugs connected to the corresponding color on the charger), and the balance connector in the correct port for the cell size. Hit "STOP" and the screen will ask you to select the batter type. Hit +/- until you see "LiPo" and press "Select." Now you should see another screen showing the charge type on top, the current, and battery cell count. Hit "+/-" to cycle between charge types until you reach "Balance" and hit "Select". Hit "Select again and the Amperage should start flashing. Hit "+/-" until you see 1.0A and then "Select" again. "Select" again will make the battery voltage/cell count flash. Hit "+/-" until you see 14.8V(4S). "Select" again, then hold down "Select." The system will check the battery cells through the balance connectors and decide whether or not to proceed. If it is satisfied, it will ask you to hit "Select" again to begin charging. Leave it to charge until the System beeps and says "Full" on screen. Hit "Stop" and unplug your freshly charged battery. If the system does not accept the battery after holding "Select" review the previous steps and try again.

### Be Aware

While LiPo batteries are great at what they do, they don't last very long. Constantly running, a LiPo can drain completely in less than 10 minutes. ALWAYS use a battery tester when the LiPos are in use. As they discharge over time, they will eventually reach a critical point where they cannot be recharged anymore. Depending on how low the battery is below the critical point, sometimes we get lucky and revive them, but not usually. They will continue to discharge past the critical point but completely drain very quickly soon after. The more the battery is discharged, the faster it is drained. The plot below shows a good example of this. Regardless of the cell count, once a cell is below a critical value, it is no longer rechargeable.

![](https://user-images.githubusercontent.com/39631648/91466526-de23b380-e854-11ea-9404-bde3da988eb5.png)

Notice how the cell voltage takes a dive as it gets very close to the critical point. We'd like to avoid this, and the battery testers should catch it. As long as you unplug the battery very soon after, everything will be fine.

### The Battery Testers (or Beepers)

To use the battery beepers, hold the balance connecter so that the side with the holes over the wires is visible, and the beeper screen facing you, plug the beeper in as far left as you can with all of the balance connector filled. There will be some prongs left sticking out on the beeper, but that is fine. Those are for higher cell count batteries, which have wider balance connectors. When a battery cell is too low, it will beep loudly constantly until you unplug the battery.

### Safety
Due to repeated use and abuse, the calls can swell very slightly and slowly over time until they become hazardous. When a cell ruptures, hydrogen gas is released and ignited into [a very hot and chemical fuming fire.](https://www.youtube.com/watch?v=aRutyaxmdrs) For this reason, always put the batteries in the fireproof bag. To be clear, these batteries can take a decent amount of abuse and it is hard to cause this reaction, but if you do notice that the LiPo batteries are beginning to swell excessively or see puncture marks in the foil, do NOT use them and do NOT charge them. Let us know and we will work with it.

It is also important to note that these batteries are capable of high discharge. A 2300 mAh battery is capable of providing 2.3 Amps for 1 hour, and even more in a shorter time. Do not short the contacts between these batteries. Fortunately, with the XT60 connectors, you have to pretty deliberately try to make it happen. Its also worth noting that it takes about 100V to conduct across a hum being, and these batteries are only 14.8V, so there is a very wide margin of safety, but its best not to push it.