**USB-mediated factory reset.**

These instructions explain how to perform a USB-mediated factory reset of a Ninja Sphere (but not devkit - see below). 

These instructions might be required if you are having trouble setting up your Sphere, but please ask for advice about whether this is actually necessary before proceeding since this procedure does involve a small amount of data loss ( you will need to repair your devices ).

- format a USB thumb drive with a FAT partition that has at least
- 300MB free space
- download and unpack (http://firmware.sphere.ninja/latest/ubuntu_armhf_trusty_norelease_sphere-stable-recovery.usb-4c858c19.zip)
- into the root directory of the USB thumb drive
- take the power cable out of the sphere
- insert the formatted USB thumb drive into the sphere
- hold the reset button down
- insert the power cable into the sphere
- turn the sphere right-side up
- observe worms appear then disappear.
- release the button after about 3-4 seconds
- The worms will continue to chase each other for a 30-60 seconds and then a series of 4 digit LED status codes will appear on the sphere. 

These status codes indicate what the sphere is doing at a given point in time during the factory reset process. A guide to what each of the codes means can be found in this gist - https://gist.github.com/jonseymour/c0a3c4a0bed7cf763a4b29
(Alternative Gist can be found here [[https://gist.github.com/Grayda/cc9247cdce87615c0f0d]]

This process will take around 15 minutes to complete, perhaps a little longer if it decides it needs to use the network although this usually won’t be necessary in the case of a USB-mediated reset.

There are several long phases in this process where the LED status codes do not advance. In particular the 8033 (download) or 0602 (extract) statuses can take a while to complete. Eventually, you should see the 9999 code display which indicates that the re-imaging phase of recovery is complete.

Next, the sphere will reboot itself. The “worms” (LEDs “chasing” each other around the perimeter of the matrix) will appear for about 3-5 minutes, disappearing briefly. During this period the Sphere is applying firmware updates for the led matrix, gesture controller and zigbee radios.

The sphere will then reboot for a final time, display a blue spinner (briefly) and then a phone icon. This icon means the sphere is ready to be paired with your user account.

If the process stops with a 1999 code displayed on the LED matrix, it means that the Sphere has failed to recognize your USB thumb drive. In this case, you will probably find that it will work on a subsequent attempt. If not, try reformatting the thumb drive with a clean FAT file system and try again.

Note about devkit: these instructions do not work for restoring a devkit. 