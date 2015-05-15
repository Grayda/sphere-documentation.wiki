Apps can be run locally without needing to copy them to the Sphere. To do this, run with the following parameters:

`DEBUG=t ./your-driver-name --mqtt.host=ninjasphere.local --mqtt.port=1883 --serial=ABCDEFGHIJK`

(replacing `ABCDEFGHIJK` with the serial number of a valid, paired Sphere)