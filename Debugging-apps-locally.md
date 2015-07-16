Apps and drivers can be run locally without needing to copy them to the Sphere. To do this, run with the following arguments:

`DEBUG=t ./your-driver-name --mqtt.host=ninjasphere.local --mqtt.port=1883 --serial=ABCDEFGHIJK`

(replacing `ABCDEFGHIJK` with the serial number of a valid, paired Sphere)

This lets you do everything that the on-sphereamid driver can do, including gestures on the matrix (as that is handled by the LED driver and is mostly MQTT).

If you get complaints that /opt/ninjablocks isn't installed, follow [these instructions](https://discuss.ninjablocks.com/t/learning-go-and-ninja/3207/9) to create a Sphere folder with everything you need in it. Then you'd call 

`sphere_installDirectory=~/sphere DEBUG=t ./your-driver-name --mqtt.host=ninjasphere.local --mqtt.port=1883 --serial=ABCDEFGHIJK`

to run your driver with `config` support

If you get complaints like 

`2015-07-16 11:19:56 ERROR config config.go:226 expected value for [siteId] but found nothing     `    
`panic: expected value for [siteId] but found nothing`

Then you need to set the expected variable, like:

`DEBUG=* ./bin/app-security-light --mqtt.host=ninjasphere.local --mqtt.port=1883 --serial=... --siteId=XYZ`

in this case siteId can be found at http://ninjasphere.local:8000/rest/v1/sites