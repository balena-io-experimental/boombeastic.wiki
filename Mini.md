# BoomBeastic Mini build guide

## Parts list

[See here](https://github.com/resin-io-projects/boombeastic/wiki/Mini_BoM) for a list of the parts you'll need.

**NB**: Make sure you use an official power supply with at least 2.5A. Poor power supply will directly affect the Boombeastic's functionality.

![Boombeastic parts](https://www.dropbox.com/s/4k39biwp0axpetn/boombeastic%20parts.png?raw=1)

## Assembly

### Before you start

The Boombeastic is made of 8 wooden frames: back, front, and 6 in between. The inside frames have numbers in the top left corner going from 1 to 5, the one without a number should be number 6.

When stacking them, first place the backplate down, so that the large rectangular gap is at the bottom, and the 3 close holes are in the top right corner. Then, add Layer 1, so that the number faces up, on the top left. Repeat for all layers in numerical order, so that you have back-1-2-3-4-5-6-front.

<img src="https://www.dropbox.com/s/exb6hni7sow8lvw/boombeastic%20layers.png?raw=1" align="middle" height=500/> 

### Step 1. Fit the Raspberri Pi

**Note**: This step assumes you have already provisioned your Pi. If not, [do this now](https://github.com/resin-io-projects/boombeastic/wiki/Provisioning)

i. Grab the backplate. Fit 6 of the small screws to the frame, so that the screw heads are on the outer side of the backplate, and so that the only holes that won’t have screws are the four most outer corners. Illustration:

<img src="https://www.dropbox.com/s/j5aq9a6mfm85a7r/Boombeastic%20step%201%20backplate.jpg?raw=1" href="https://www.dropbox.com/s/j5aq9a6mfm85a7r/Boombeastic%20step%201%20backplate.jpg?raw=1" height=300/> 

ii. Now, grab your Pi. ***Note: if for whatever reason you took the SD card out of the Pi, now’s a good time to put it in, before you screw all the tiny nylon bolts on.**

iii. Place the Pi onto the backplate, over the four screws near the cutout. Screw on four spacers or nuts to hold it in place. Illustration (ignore the amp on the image):

<img src="https://www.dropbox.com/s/0qhc1biovuoigpi/boombeastic%20back%20with%20pi.png?raw=1" href="https://www.dropbox.com/s/cdxahl7sa77ip9d/Boombeastic%20step%201%20Pi.jpg?raw=1" height=350 />

### Step 2. Solder ALL THE THINGS

i. Solder the screw terminal block and pins to 12S amp breakout. The screw terminal block and pins come with the amp breakout.

Start with the screw terminal block -- they look like a tiny box with two pins. Orient the terminals so they are on the same side of the wood layer as the other components, at the edge of the wood layer (so you can access them later). Solder the pins.

Next add the set of pins. The Adafruit set of pins we received came with an extra pin, we snapped one off the end before soldering. Check the orientation of the pins before soldering - pins should be sticking up on the same side as the the screw terminals, with the short side of the pins down into the connectors.

ii. Solder the pins on the LED Backpack.  The pins should be oriented so that they are sticking up toward you when you are looking at the chip on the LED Backpack.  (You might also have to snap off extra pins here.)

iii. Connect the LED matrix to the LED Backpack.  BE SURE TO DO THIS THE CORRECT WAY: https://learn.adafruit.com/adafruit-led-backpack/1-2-8x8-matrix

iv. Solder the speaker wires to the speaker.

### Step 3. 
Sit the 12S amp breakout over the two nylon hex nuts in the upper right corner of wood layer 0. Screw on two 10mm spacers to hold the amp breakout in place.

### Step 4. 
Stack wooden layers 1-5.

### Step 5.
To the faceplate (with the resin logo) install four white nylon screws. Screw heads should be on the side with the printing. Screw down a nut for every screw.

*Note: if the screw heads or nuts block being able to install the LED matrix, take the time to turn the nuts so they’re flush with the cutout, which should allow the LED matrix space.*

### Step 6. 
Press-fit the LED Backpack in its housing (this is a tight fit by design), with the pins you soldered on the top (relative to the faceplate).

### Step 7. 
Align the speaker over the circular cutout in the faceplate, with the leads facing the closer edge of the back of the faceplate. Insert four nylon screws through the front of the faceplate and speaker frame. Use four black nylon nuts to tighten down.

### Step 8. Wire the speaker.
Remove the red and brown wires from the jumper jerky to use as speaker wire. You’ll need to remove the jumpers from each end and strip the wires. If you have speaker wire, you can use that instead.
Solder dark wire to the – thingie on the speaker
Solder red wire to the + thingie on the speaker

### Step 9.
Thread the speaker wires through wooden layers 1-5.

### Step 10. 
Wire speaker to the 12S amp breakout on the backplate. Insert the dark wire into the – thingie on the terminal block, tighten the screw. Insert the red wire into the + thingie on the terminal block, tighten the screw.

### Step 11. Wire the LED matrix to the Pi
From the jumper jerky peel four wires. You can use the [wiring diagram](https://github.com/resin-io-projects/boombeastic/wiki/Wiring) to wire the matrix, or this table:

| Wiring diagram color | LED Matrix pin | Raspberry Pi pin |
|----------------------|----------------|------------------|
| red                  | VCC            | 2                |
| black                | GND            | 6                |
| orange               | SDA            | 3                |
| violet               | SCL            | 5                |

### Step 12. Wire the amplifier to the Pi. You can use the [wiring diagram](https://github.com/resin-io-projects/boombeastic/wiki/Wiring) to wire the amplifier, or this table:

| Wiring diagram color | Amp pin | Raspberry Pi pin |
|----------------------|---------|------------------|
| red                  | Vin     | 4                |
| black                | GND     | 14               |
| blue                 | DIN     | 40               |
| yellow               | BCLK    | 12               |
| cyan                 | LRC     | 35               |

*Note: the GAIN and SD pins on the amp are not connected.*

### Step 14. 

Now’s a good time to test the wiring, before closing it all up. Boot it up! Do you see a smiley face on the LED matrix? Does it connect to the network? Does it play music without ? If not, now’s a good time to find a wiring issue and fix it.

Step 15. Bolt the layers of wood together. This may take some work to move the wires so the case can close. You can bend the pins (eg. to move the amp jumpers out of the way of the speaker).