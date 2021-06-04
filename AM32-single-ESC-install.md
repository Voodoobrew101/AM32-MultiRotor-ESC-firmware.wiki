Updated: May/26/2021

These instruction are designed with a single esc for RC crawlers in mind, but the steps are basically the same for quadcopter use. For a 4in1 ESC you will need to connect and program each of the 4 ESC's individually.

## Step 1: Gather your supplies
* You’re going to need a [compatible ESC](https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware/wiki/List-of-Supported-Hardware) (I am using am Airbot Wraith32)
* ST-link v2 programmer with jumper wires
* soldering Iron with a small tip 
* wires
* non acid flux
* computer (I use Windows 10, but it can be done on Linux as well, possibly on a Mac to but I am not sure)

Optional supplies 
* a magnifying glass, or a good zoom app for your phone camera, I use open camera (for android) because it doesn’t fall asleep.
* [Dupont Crimpers and Plugs](https://smile.amazon.com/QLOUNI-Crimping-Housing-Connector-Assortment/dp/B07DZB8NDW/ref=sr_1_12?dchild=1&keywords=dupont+crimper+plug&qid=1622790435&sr=8-12)

[
![](https://i.ibb.co/q9tZjhj/Wraith32-35c.jpg)
](https://ibb.co/fthcFZF)
[
![](https://i.ibb.co/V9h1pfK/ST-link.jpg)
](https://ibb.co/pws7rYm)

## Step 2: Soldering

[[https://github.com/Voodoobrew101/Media/blob/main/Wraith32-35A.png|alt=wraith32]]

We need some tiny wire, I use stranded silicone 26awg wire. 

Solder wires 26g to: 

![#ffff00](https://via.placeholder.com/15/ffff00/000000?text=+)SWD (SWDIO), 

![#66cc66](https://via.placeholder.com/15/66cc66/000000?text=+)SWC (SWCLK), 

![#ffffff](https://via.placeholder.com/15/ffffff/000000?text=+)PWM, 

![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+)+ (POS, main positive power in for ESC) and

![#000000](https://via.placeholder.com/15/000000/000000?text=+)- (GND, main negative power in for ESC).

Also Solder larger Battery wires (14g to 18g) to:

![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+)+ (POS, main positive power in for ESC) and

![#000000](https://via.placeholder.com/15/000000/000000?text=+)- (GND, main negative power in for ESC).

and attach a battery plug.

Attach a motor wire to each of the 3 motor terminals on the opposite side and add plugs as well.

Your esc should look something like this (I have also installed an optional 2 pin JST RCY plug for a direct power servo)

![](https://i.ibb.co/513HT9F/20210604-001741a.jpg)

Note how the ST-link in this picture has the terminals in a different order, Make sure you use the proper order for your device. 

## Step 3: Download and install Software

[STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html#get-software)
We need this to disable write protection on the Option bytes, and to load the firmware. 

You may see images of the older version of this software [STM32 ST-LINK utility](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html) Either software will work about the same, mustly the difference is the user interface.

I think you need to register or something to download the software, but it's free, no credit card, just an annoyance.

## Step 4: Download the Firmware

There are 3 pieces of firmware to upload to the ESC

* **The bootloader:** Use the [List of Supported Hardware](https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware/wiki/List-of-Supported-Hardware) To determine Which bootloader is right for your esc. Download the appropriate bootloader for your esc. [Bootloader Downloads](https://github.com/AlkaMotors/AM32_Bootloader_F051/releases)
* **The Firmware:** Download the appropriate firmware for your ESC [Firmware Downloads](https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware/releases/)
* **The eeprom:** which stores your settings [The eeprom binary is located here](https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware/blob/master/eeprom_version_1_7c00.bin)

Alternatively if you are using a wraith32 esc for a RC crawler you can download a full firmware file from [Voodoobrew's google drive](https://drive.google.com/drive/folders/1ggvkWlLNjDMoB1ryCYy4fE_xQ2l5m2cL?usp=sharing), these file end with _FULL ( i.e. WRAITH32_CRAWLER_FULL.bin ) and they include all 3 of the previous files. 

## Step 5: Connect ST-programmer

Relatively straight forward, make sure you have your wires in the right locations.

3 wires connect the ESC to the ST-Link

![#ffff00](https://via.placeholder.com/15/ffff00/000000?text=+)SWD (SWDIO), 

![#66cc66](https://via.placeholder.com/15/66cc66/000000?text=+)SWC (SWCLK) and 

![#000000](https://via.placeholder.com/15/000000/000000?text=+)- (GND).

2 wires connect the battery to the ESC

![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+)+ (POS, 5.0v) and

![#000000](https://via.placeholder.com/15/000000/000000?text=+)- (GND).

Plug the USB on the ST-Link into the Computer

## Step 6: STM32CubeProgrammer

With your ESC and ST-Link connected, open STM32CubeProgrammer and click the green connect button in the upper right corner.

1.Click on OB (Option bytes)

2.Select “Read Out Protection” and Set to AA

3.Select “Write Protection” and check all the empty boxes, scroll through, get them all and clickapply.

4.Now do a full chip memory erase

[
![](https://i.ibb.co/R3M3tJZ/read-out-prot.jpg)
](https://ibb.co/T4n4JNp)

Oh I never told you to download the firmware.bin file… You also will need the interwebs, you probably have that if your made it this far, and the table is probably optional… Download the wraith_crawler_full_x.xx.bin file from (It is just a .bin file It could be called anything.bin) https://drive.google.com/drive/folders/1ggvkWlLNjDMoB1ryCYy4fE_xQ2l5m2cL?usp=sharing

5.Select Erasing & Programming from the left

6.Browse for the firmware you just downloaded

7.Set the start address to 0x08000000 if it isn’t already

Info: if you have already uploaded a full file you can upload a part file at 0x08008000, the part files do not contain the bootloader. Part files are better uploaded from the configurator though.

8.Check the verify programming box if it isn’t already

9.And start programming (we are not going to do actual programming, were just loading somefirmware, get a hold of yourself man!)

[
![](https://i.ibb.co/0mJwzzL/cube2.jpg)
](https://ibb.co/172S44N)

## Step 7: Optional Testing

This probably shouldn’t be optional, but I don’t feel like explaining how to connect all your receivers, motors and batteries to the breadboard. I mean really if you made it this far, consider your self a pro! You can do this!

## Step 8: Unsoldering

We will no longer need the 
![#ffff00](https://via.placeholder.com/15/ffff00/000000?text=+)SWD (SWDIO) and  

![#66cc66](https://via.placeholder.com/15/66cc66/000000?text=+)SWC (SWCLK) Wires

So you can now remove them.

As usual you need to solder the positive and negative battery leads on the 2 tab side.



This esc was not designed to power a servo, so only run the ground and PWM to your receiver

Connect all this to your RC car

That’s about it…

## If everthing went acording to plan, you should end up with something that looks like this.

[
![](https://i.ibb.co/wWnTmkD/20201006-000622-1.jpg)
](https://ibb.co/k8LpC7Y)

![](https://i.ibb.co/NNJfGZ9/Wraith32-35-A2.jpg)

[
![](https://i.ibb.co/5sV4g3B/Screenshot-2020-12-19-104705.jpg)
](https://imgbb.com/)