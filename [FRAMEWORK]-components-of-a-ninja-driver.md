**```This document gives info about the working model of a ninjasphere driver/module which might help developers create drivers in other programming languages```**

**[Work in progress. Don't read yet]**


**STEP 1:** 

CREATE MQTT CONNECTION (name of the connection would be `id` attribute in `package.json`) 

**STEP 2:** 

EXPORT THE DRIVER

- [ ] Subscribes to this topic
```
topic := fmt.Sprintf("$node/%s/driver/%s", config.Serial(), driver.GetModuleInfo().ID)

_, err = s.client.Subscribe(topic, func(topic string, payload []byte) {
		s.serveRequest(topic, payload)
	})
```

- [ ] RPC Server registers all the methods supported using [driver schema file](https://github.com/ninjasphere/schemas/blob/master/service/driver.json)

- [ ] RPC Client calls the 'Start' method of the driver (RPC Server has already registered this method using the schema file)




--------------------------------------------------------------------------------------------------------

Similar to classes in Object oriented programming, embedding **DriverSupport**, **FakeDriverConfig** structs will make **FakeDriver** Struct inherit the properties of **DriverSupport** and **FakeDriverConfig**.

```
type FakeDriver struct {
	support.DriverSupport
	config *FakeDriverConfig
}

// ModuleSupport is contains implementations of methods that are common to all modules whether they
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

##### 1. RPC CLIENT

##### 2. RPC SERVER


## COMPONENTS OF A NINJA DRIVER

* `Info           *model.Module    `
* `NinaConnection *ninja.Connection`