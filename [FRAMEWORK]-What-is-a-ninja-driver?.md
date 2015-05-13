
// Similar to classes in oops, embedding DriverSupport, FakeDriverConfig sturct will make FakeDriver Struct inherit the properties of **DriverSupport** and **FakeDriverConfig**

`type FakeDriver struct {`
	`support.DriverSupport`
	`config *FakeDriverConfig`
`}`
