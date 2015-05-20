This article describes various icons and animations that might be displayed on the LED matrix of the Ninja Sphere, what each means and what you can do to respond to these displays if a response is required.

You can read about one of the following topics.

- [... it displays a phone icon](#-it-displays-a-phone-icon)
- [... it displays a blue spinner icon](#-it-displays-a-blue-spinner-icon)
- [... it displays a spheramid icon with a red-cross above it](#-it-displays-a-spheramid-icon-with-a-red-cross-above-it)
- [... the clock has the wrong time](#-the-clock-has-the-wrong-time)
- [... my things are not visible on the LED matrix](#-my-things-arent-visible-on-the-led-matrix)
- [... it is displaying a sequence of blue, 4-digit LED codes](#-it-is-displaying-a-sequence-of-blue-4-digit-led-codes)
- [... two 'worms' are chasing each other around the perimeter of the LED matrix](#-two-worms-are-chasing-each-other-around-the-perimeter-of-the-led-matrix)

###... it displays a phone icon
![The phone icon](http://i.imgur.com/D2yHUqt.gif)

**What is happening in this state?**

The phone icon is displayed whenever the Ninja Sphere loses its WiFi network connection. This can happen for a number of reasons:

* you have just unboxed a new Ninja Sphere and have not yet set it up

* you have performed a 'yellow' or 'red' reset of your Ninja Sphere

* your WiFi router has been switched off

* you have moved the Ninja Sphere into a location in which the configured WiFi network is not visible or has poor reception

* the credentials of the WiFi network have changed, but you have not updated your Ninja Sphere

Although the appearance of the phone icon may suggest that the Ninja Sphere has been reset to factory settings this is, in fact, not necessarily the case. 

Future versions of the Ninja Sphere software will use a different icon to distinguish the reset case from the network loss case.

**How do I fix it?**

If this is a new Ninja Sphere or you have performed a "yellow" or "red" reset of an existing Ninja Sphere, then you should install the latest Ninja Sphere app on a compatible iOS or Android device and then follow the normal setup process to complete the configuration of the new or reset Ninja Sphere.

If this an existing Ninja Sphere whose network environment has changed in some way and you need to adjust the WiFi settings of the Ninja Sphere, you can reconfigure its WiFi settings by following the first steps of the setup process. 

That is: open the phone app, navigate to "Add Things|Spheramid" and tap the Ninja Sphere icon to continue the "setup" process. The Ninja Sphere app will configure the new WiFi settings and then stop - you do not need to perform the full reset process again. 

For those who don't mind using a command line to reconfigure the WiFi settings there is also a manual command line process to achieve the same outcome.

If the WiFi settings of the network have not changed and you believe the WiFi router is now operating correctly then the Ninja Sphere should resume normal operation after a few minutes. If it doesn't, try rebooting the Ninja Sphere using the "green reset" procedure.

If you find that the phone icon is appearing repeatedly and persistently on your Ninja Sphere and requires a reboot to fix it, please contact support@ninjablocks.com for further advice. You might also consider requesting the 5GHz fix described in the linked article since this may help in cases where the Ninja Sphere is accidentally connecting to a 5GHz WiFi network.

###... it displays a blue spinner icon
![Blue spinner](http://i.imgur.com/KVL5dK7.gif)

**What is happening this state?**

The blue spinner icon is displayed when the Ninja Sphere has successfully connected to the WiFi network but it has been rebooted before the setup process successfully paired the Ninja Sphere with your Ninja Blocks account. This icon is also displayed briefly every time the Ninja Sphere boots.

**How do I fix it?**

Assuming that the blue spinner icon persists for a long periods following the reboot of the Ninja Sphere you can resume the setup of the Ninja Sphere by following the procedure documented in

 "[HOWTO]: Resume an incomplete setup process (A)".
 
###... it displays a spheramid icon with a red cross above it

![An orphaned Sphere](http://i.imgur.com/IzIoliA.gif)

**What is happening this state?**

This icon is only ever displayed on secondary (or slave) Ninja Spheres. 

It will occur whenever a secondary Ninja Sphere in a site loses contact with the primary Ninja Sphere in the same site. This can happen for several reasons:

* the primary Ninja Sphere has been switched off

* the WiFi router both Ninja Spheres are connected to has been switched off

* the primary and secondary Ninja Spheres are on different WLANs

* either or both of the primary and secondary Ninja Spheres have poor WiFi reception

* the credentials of the WIFi network have changed and either the primary or secondary Ninja Sphere have not had their WiFi settings updated.

* you have replaced your primary master Ninja Sphere with a different sphere.

**How do I fix it?**

* check that the primary Ninja Sphere is powered on, connected to the WiFi network and is not displaying a phone icon

* check both the primary and secondary Ninja Spheres are connected to the same WLAN

* check that other devices can successfully connect to the same WLAN network

If the primary sphere is displaying a phone icon, fix whatever problem has caused that problem first. Then, reconfigure the WiFi settings of the secondary Ninja Sphere, if required.
If the problem is caused by each Ninja Sphere being on a different WLAN, move both Ninja Sphere's onto the same WLAN if possible. If this is not possible, then consider one of the options documented in the linked post. 

If you need to operate the Ninja Spheres in your house on different WLANs send a note registering interest in the availability of a fix for ticket SD-163 to support@ninjablocks.com.

If you have replaced your primary Ninja Sphere with a replacement, you may need to manually unpair the old primary from your Ninja Blocks account. 

You can do this by logging into https://api.ninja.sphere with the same credentials you use to login to your Ninja Sphere app and then select the serial number of the old Ninja Sphere and then press the "Unpair" button.

###... the clock has the wrong time

**What is happening in this state?**

The Ninja Sphere keeps its clock synchronised with UTC using the NTP protocol. In order to display the correct local time on your Ninja Sphere we need to know the location of your 'site' - the place where your Ninja Spheres are set up. 

If the setup process failed to associate a location with your site, then it is possible that your Ninja Sphere is displaying UTC time, rather than local time. Note due to limitations of the fonts we are using and the constraints of a 16x16 pixel display, we currently always display clock (or 12-hour) time, rather than 24-hour time. This limitation may be fixed in a later release of the Ninja Sphere software.

**How do I fix it?**

To display the correct local clock time, please follow the procedure documented in

 "[HOWTO]: Resume an incomplete setup process (B)" 
 
to ensure that the correct location is associated with your Ninja Blocks site.

###... my things aren't visible on the LED matrix

**What is happening in this state?**

Once you have added things to your Ninja Sphere, gesture panes will be created on the a Ninja Sphere for controllable thing that is in the same Ninja Sphere room as the spheramid icon that corresponds to that Ninja Sphere. By "Ninja Sphere room" we mean the room as configured in the Ninja Sphere phone app.

If the gesture panes for a thing do not exist on your Ninja Sphere then one of the following may be true:

* the Ninja Sphere has recently been rebooted and all the drivers are still starting up

* the Ninja Sphere and thing you want to control are in different rooms (in the phone app)

* the Ninja Sphere assigned to the room in the app and the Ninja Sphere actually in the room in real-life have different serial numbers

* the type of thing you want to control cannot be controlled with the LED matrix

* the responsible driver has failed

**How do I fix it?**

If the Ninja Sphere has recently been rebooted, then you may need to wait for 30-60 seconds until all drivers have re-initialized and re-established connections with their networks of things. 

Once this process is complete, you should be able to control those things that you have previously controlled with both the LED matrix and the Ninja Sphere app.
If a gesture pane does not exist for a device, it may be because you have not added a thing to a room, or you added the thing to a room and that room does not have a spheramid icon representing the Ninja Sphere in it.

If the Spheramid icon is in a different room to the thing icon, then move the thing you want to control into the same Ninja Sphere room using the phone app. Or, alternatively, move the Spheramid icon into the same room as the thing you want to control. (Note: however, that the Ninja Sphere will no longer be able to control things in the original room).

If there is no Spheramid icon visible in any room, consider following the procedure documented in 

"[HOWTO]: Resume an incomplete setup process (B)" to complete the setup of your Ninja Sphere.

A later release of the Ninja Sphere software will allow a user to configure which things can be controlled by a particular Ninja Sphere irrespective which rooms the spheramid and the things are configured to be in (feature ticket: SD-204).

A thing is only controllable if it supports the following kinds of interactions: on/off, brightness, color, volume or play/pause and was added with one of the following types when it was added to the room: light, lamp, fan and heater. Panes for types of thing that do not support these interactions cannot be displayed at this time.

If you chose the wrong type of thing when adding the thing to the room, you can delete the item from the room and then add it back again with one of the support thing types.

Finally, if you have multiple Ninja Spheres in your home, there is a chance that the Ninja Sphere you are trying to interact with has a different serial number to the one you are trying to use gestures with. 

A good way to test this is to ensure that both Ninja Spheres are switched on and then see if one of them displays the thing that you can't find on the other. In this case, you need to swap the room assignments of each Ninja Sphere to match the physical locations of each Ninja Sphere.

If none of the above explanations explain why your thing is not controllable from the LED matrix and particularly if it has been controllable in the past, consider performing a reboot of your Ninja Sphere using the"green reset" process. Finally, if none of this has worked, send an e-mail to support@ninjablocks.com requesting additional assistance.

###... it is displaying a sequence of blue, 4-digit LED codes

**What is happening in this state?**

When your Ninja Sphere is in this state, the factory reset process has been started. This can happen if you release the reset button at the base of the Ninja Sphere while the matrix is flashing "red". It can also happen if you hold the reset button down while turning the power on.

**How do I fix it?**

If the blue codes are still being displayed, it is usually safe to remove the power from the Ninja Sphere. Provided the process has not advanced too far, the system may reboot normally. However, if this doesn't happen and the blue LED codes reappear on next boot your only option is to let the process continue until it completes.

The factory reset process takes about 20 minutes to complete. During this time, a sequence of blue LED codes will be displayed. At some codes (0602 and 8033), the process appears to pause for a long time. 

This is normal as those steps involve quite a lengthy tar extraction and file transfers (respectively). Eventually, the LED matrix will display 9999 indicating that the first phase of the reset is complete and then the Ninja Sphere will reboot into a firmware flashing phase. 

During this phase the "chasing worms" will reappear for up to 5 minutes. The Ninja Sphere will then reboot a final time and the "phone icon" will be displayed at which point you can setup the Ninja Sphere using the normal setup process.

Try to avoid power cycling the Ninja Sphere while the worms are displayed at the end of the factory reset process - wait at least 10 minutes after you notice the worms before attempting to power cycle the Ninja Sphere. Power cycling at an earlier time may irreversibly damage the firmware in a manner that requires a hardware component to be replaced.

For more information about the factory reset process, refer to the linked article.

###... two 'worms' are chasing each other around the perimeter of the LED matrix

**What is happening in this state?**

The "chasing worms" are displayed while the system is booting or flashing firmware. Once the boot has finished the LED matrix will either be off or displaying a control icon of some kind and the worms will not be visible. If the worms do not disappear after an extended period the system boot or firmware flashing process has failed.

**How do I fix it?**

If you have recently initiated a "red" or factory reset, the worms may be displayed for 5 minutes while the firmware is being reflashed at the end of the reset process. 

The display of the worms in this case is normal. If this is the case, it would be best to wait for 10 minutes after the worms appear before taking any further action to avoid interrupting the firmware flash process. If, after 10 minutes, the worms have still not disappeared, try the steps described in the next section.

If you haven't recently initiated a factory reset, then the worms might be displayed because the Ninja Sphere system boot has failed following an unexpected power outage of the Ninja Sphere. If the worms do not disappear after 5 minutes, try turning the Ninja Sphere off for a short period then switch it on again.

If the worms persist even after repeated power cycles then you should e-mail support@ninjablocks.com to obtain instructions about what to do next.
