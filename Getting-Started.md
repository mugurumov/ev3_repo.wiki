Image installation
==================

## Working environment

I'm working under Mac OS x 10.11 and a Ubuntu 14.04 VM, where I want to run ROS and control the ev3.

## Aim

Starting toying around with ROS robots :D 

# SD installation & setup

- [Download](https://github.com/ev3dev/ev3dev/releases/download/ev3dev-jessie-2016-10-17/ev3dev-jessie-ev3-generic-2016-10-17.zip) the image for the SD. Check out the [website](http://www.ev3dev.org/docs/getting-started/) for the latest.

- Flash it.

- Re-plug it again and edit the `ev3dev.txt` file, uncomment `cdc_only=true
` line. This will enable the USB communication.

- Plug the SD card into EV3

- Connect the miniUSB to laptop

- Turn on EV3.

- Follow [this link](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-usb/) to enable EV3 <-> laptop communication.

- You should be able to ping `ev3`!

You're ready to go!

## Bluetooh

I haven't been able to connect through bt, a error message prints constantly. So I'll try to plug a Wifi dongle to get rid off usb cables.