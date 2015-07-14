### How to Write and Publish the documentation
* Sphinx & Ninja theme
* [[Images in documentation]]
* Publishing and hosting the documentation

---
### Building & Debugging

* ~~[Setting up Development environment](https://github.com/Grayda/sphere-documentation/wiki/Setting-up-Development-environment)~~
 * ~~[[ Ninja Blog Link - Setting up your Ninja Sphere development environment|http://blog.ninjablocks.com/updates/setting-up-your-ninja-sphere-development-environment/]]~~
* Building source files on x86 / x64 / arm targets
 * [[Forum Link - Cross-compiling Go code (develop on Mac, run on Ninja Sphere)|https://discuss.ninjablocks.com/t/cross-compiling-go-code-develop-on-mac-run-on-ninja-sphere/3190]]
* [[Debugging apps locally]]
* Useful command line tools
 * [[ Removing Devices from Sphere|https://discuss.ninjablocks.com/t/removing-old-devices/3456/4]]
 * [[ninja-dev-cli]]

---
### The Sphere app
* IOS
* Android - Link to hosted repository for .apk file? (JasonCampey)

---
### Running your own cloud
* Pre-req
 * Install
 * Run
* Using pre-existing 'cloud' options, IBM Bluemix for example. @theshaun to look into

---
### Master / slave Sphere detection and setup

---
### MQTT and REST
 * [[About the MQTT service in use on the Sphere|MQTT]] - RabbitMQ?
 * List of topics
 * [[mqtt-proxy|https://github.com/ninjasphere/mqtt-proxy]]
 * Using REST
---
### Sphere Architecture
* [[sphere-nodejs-director|https://github.com/ninjasphere/sphere-nodejs-director]]
 * Component 'Picture' - demonstrate the logical and physical component architecture
 * The "core" of the Sphere? 
 * Is this the same as the sphere-director on the Ninja Sphere? (Lindsay adds: looks like it is. Jon said on forum: "This was intended to be a replacement for the nodejs director but we never completely finished testing it." - now opened up on GitHub - https://github.com/ninjasphere/sphere-director)
* Running drivers on slave / master Spheres.

---
### sphere-go-led-controller (LED matrix and gesture controller)
 * Image / Icon sizes and samples
  * [[Forum Link - Images on LED Matrix|https://discuss.ninjablocks.com/t/images-on-led-matrx/3587]]
 * Custom firmware on the GestIC chips?

---
### BLE and BLE tags
* [[Info about BLE|BLE]]
* Custom firmware on the tags?
* The Cloud
* Pairing process
* Factory reset process
 * @Grayda has a Sphere that doesn't accept factory resetting via USB. Bootloader (or something) needs updating. Good test case for documenting factory reset and updating bootloader

---
### Sphere API
* go-ninja (Ninja Sphere API)
 * [[Writing drivers using go-ninja|Writing drivers in Go using go ninja (the Ninja Sphere API)]] - @Grayda
  * [[sphere-orvibo|http://github.com/Grayda/sphere-orvibo]], [[milight|https://github.com/kteza1/ninjasphere-limitlessled]], [[driver-lg-tv|https://github.com/mcmadhatter/driver-lg-tv]] as samples of third party drivers
 * UI creation using go-ninja/suits
  * [[Forum Link - Driver development. Devices and UI|https://discuss.ninjablocks.com/t/driver-development-devices-and-ui/3251]]

---
### Channels and Protocols
* Supported channels
  - brightness
  - onOff
  - more more
* Supported protocols
  - light
  - mediaplayer
  - fan 
  - heater
  - plantsensor 
  - lamp
  - tv
  - node
  - [[How to add new ones|How to add new channels]]

---
### Sphere Apps
* Ninja Sphere apps
 * How to write one
  * [[Blog Post - Tap to Ride: An Uber button for the Ninja Sphere|http://blog.ninjablocks.com/ideas/tap-to-ride-an-uber-button-for-the-ninja-sphere/]], [[Blog Post - Writing your first Ninja Sphere driver|http://blog.ninjablocks.com/labs/writing-your-first-ninja-sphere-driver/]]
 * Security lights app
 * Support agent app?
 * Scheduler app - Martyn to document use of the app

---
### User Docs
* Error messages - Martyn to document.
* Reset Modes - [[reset button modes|http://github.com/Grayda/sphere-documentation/wiki/reset button modes]]
 * [[USB Mediated Factory Reset]]
  * Creating your own factory reset image
* LED Images and their meaning - [[LED Images and their meaning|http://github.com/Grayda/sphere-documentation/wiki/LED Images and their meaning]]