Apps can be run locally without needing to copy them to the Sphere. To do this, run with the following parameters:

`DEBUG=t ./your-driver-name --mqtt.host=ninjasphere.local --mqtt.port=1883 --serial=ABCDEFGHIJK`

(replacing `ABCDEFGHIJK` with the serial number of a valid, paired Sphere)

This lets you do everything that the on-sphereamid driver can do, including gestures on the matrix (as that is handled by the LED driver and is mostly MQTT).