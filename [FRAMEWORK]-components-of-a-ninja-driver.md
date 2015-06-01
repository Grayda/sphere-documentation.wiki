**```This document gives info about the working model of a ninjasphere driver/module which might help developers the design```**

**[Needs to be reviewed. Anyone?]**

####WHAT DOES A DRIVER DO?

######STEP 1:

CREATE MQTT CONNECTION (name of the connection would be `id` attribute in `package.json`) 

######STEP 2:

EXPORT THE DRIVER

- [ ] Subscribes to this topic
```
topic := fmt.Sprintf("$node/%s/driver/%s", config.Serial(), driver.GetModuleInfo().ID)
...
...
_, err = s.client.Subscribe(topic, func(topic string, payload []byte) {
		s.serveRequest(topic, payload)
	})
```

- [ ] RPC Server registers all the methods supported using [driver schema file](https://github.com/ninjasphere/schemas/blob/master/service/driver.json)

- [ ] RPC Client calls the 'Start' method of the driver (RPC Server has already registered this method using the schema file)

######STEP 3:

NOW `START` METHOD OF THE DRIVER STARTS CREATING DEVICES. NOTE THAT A DRIVER CAN ADD MULTIPLE DEVICES. YOU COULD WRITE A DRIVER WHICH BLINKS YOUR MILIGHTS WHEN YOU SEND COMMANDS TO ORVIBO.

- [ ] Devices are just combination of channels. Channels define properties of a device. Define the properties of your device
```
type FakeLight struct {
	driver             ninja.Driver
	info               *model.Device
	sendEvent          func(event string, payload interface{}) error
	onOffChannel       *channels.OnOffChannel
	brightnessChannel  *channels.BrightnessChannel
	colorChannel       *channels.ColorChannel
	temperatureChannel *channels.TemperatureChannel
}
```
- [ ] Set protocol 
```
light.onOffChannel = channels.NewOnOffChannel(light) // This set
light.brightnessChannel = channels.NewBrightnessChannel(light)
light.colorChannel = channels.NewColorChannel(light)
light.temperatureChannel = channels.NewTemperatureChannel(light)
```

The above lines of code sets protocol of the channel. If its a OnOffChannel, 

```
func NewOnOffChannel(device OnOffDevice) *OnOffChannel {
	return &OnOffChannel{baseChannel{
		protocol: "on-off",
	}, device}
}
```
Now the compiler will also force you to define certain methods depending on the channel. (Because its implementing an interface)

E.g If it is a `OnOffChannel`. You should define the below 2 methods

```
type OnOffDevice interface {
	ToggleOnOff() error
	SetOnOff(state bool) error
}
```

######STEP 4:

DRIVER EXPORTS THE DEVICES

```
err := d.Conn.ExportDevice(device)
if err != nil {
	log.Fatalf("Failed to export fake light %d: %s", i, err)
}
```

- [ ] Subscribes to this topic
```
topic := fmt.Sprintf("$device/%s", announcement.ID)
...
...
_, err = s.client.Subscribe(topic, func(topic string, payload []byte) {
		s.serveRequest(topic, payload)
})
```
- [ ] Extracts methods and services from [device schema] (https://github.com/ninjasphere/schemas/blob/master/service/device.json) and register RPC server to these methods


######STEP 6:

DRIVER EXPORTS THE CHANNEL

```
err = d.Conn.ExportChannel(device, device.onOffChannel, "on-off")
if err != nil {
	log.Fatalf("Failed to export fake light on off channel %d: %s", i, err)
}
```

- [ ] Subscribes to this topic
```
topic := fmt.Sprintf("$device/%s/channel/%s", device.GetDeviceInfo().ID, id)
```

- [ ] Get [appropriate schema based on protocol](https://github.com/ninjasphere/schemas/tree/master/protocol). 

- [ ] Register RPC server with all the methods defined in the schema

--------------------------------------------------------------------------------------------------------
####FLOWCHART


![driver framework](http://i.imgur.com/yTyclxg.png)
--------------------------------------------------------------------------------------------------------


####DRIVER STRUCTS

**[ACTION: Add description to important struct elements]**

```
type FakeDriver struct { //**FakeDriver** Struct inherit the properties of **DriverSupport** and **FakeDriverConfig**
	support.DriverSupport
	config *FakeDriverConfig
}

// ModuleSupport contains implementations of methods that are common to all modules whether they
// be apps or drivers. It provides access to, the module information, the logger and the connection
// to the local message bus.

type ModuleSupport struct {          // Alias to driver support 
	Info   *model.Module
	Log    *logger.Logger
	Conn   *ninja.Connection
	sender func(event string, payload interface{}) error
}
```

### INFO

The below 2 structs provide full information about the driver. When you initialize a driver with `err := driver.Init(info)` you provide it with `info *model.Module` which is a combination of below structs

```
type Module struct {
	ServiceAnnouncement
	ID          string `json:"id" redis:"id"`                                         // mqtt connects with this id
	Name        string `json:"name" redis:"name"`
	Version     string `json:"version" redis:"version"`
	Description string `json:"description" redis:"description"`
	Author      string `json:"author" redis:"author"`
	License     string `json:"license" redis:"license"`
}

type ServiceAnnouncement struct {
	Topic            string    `json:"topic" redis:"topic"`                            //mqtt topic subscribed by this driver
	Schema           string    `json:"schema" redis:"schema"`
	SupportedMethods *[]string `json:"supportedMethods" redis:"supportedMethods,json"` //methods supported by this driver
	SupportedEvents  *[]string `json:"supportedEvents" redis:"supportedEvents,json"`
}
```
### NINJA CONNECTION

Each ninja connection is a comnination of `mqtt connection + rpc server + rpc client`

```
type Connection struct {
	mqtt      bus.Bus
	log       *logger.Logger
	rpc       *rpc.Client
	rpcServer *rpc.Server
	services  []model.ServiceAnnouncement
}
```



