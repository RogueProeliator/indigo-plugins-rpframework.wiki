The RPFramework is designed such that each device type is represented by a Python class which inherits from one of the base RPFramework device types. There are four major device base classes provided to you:
-RPFrameworkDevice (bare bones class for truly custom device)
-RPFrameworkRESTfulDevice (provides connectivity to HTTP based devices)
-RPFrameworkTelnetDevice
-RPFrameworkNonCommChildDevice (a device which represents a device that does no direct communication; such as a zone within a multi-zone receiver)

Once you have decided which base class is right for your device type(s), create a Python class for each type:
```
class MyAwesomeDevice(RPFrameworkRESTfulDevice):
```

The device classes will be mapped to your Indigo deviceTypeId's in the configuration file below. More documentation on these base classes may be found in the Wiki.