Apps can be run locally without needing to copy them to the Sphere. To do this, run with the following arguments:

`DEBUG=t ./your-driver-name --mqtt.host=ninjasphere.local --mqtt.port=1883 --serial=ABCDEFGHIJK`

(replacing `ABCDEFGHIJK` with the serial number of a valid, paired Sphere)

This lets you do everything that the on-sphereamid driver can do, including gestures on the matrix (as that is handled by the LED driver and is mostly MQTT).

If you get complaints that /opt/ninjablocks isn't installed, follow [these instructions](https://discuss.ninjablocks.com/t/learning-go-and-ninja/3207/9) to create a Sphere folder with everything you need in it. Then you'd call 

`sphere_installDirectory=~/sphere DEBUG=t ./your-driver-name --mqtt.host=ninjasphere.local --mqtt.port=1883 --serial=ABCDEFGHIJK`

to run your driver with `config` support