# [API](https://github.com/heptaliane/my_measurements_scripts/wiki#api) > `DeviceHandler`

`DeviceHandler` handles connected device.
You can send command via `DeviceHandler` instance.

## Create `DeviceHandler` instance
`DeviceHandler` is an abstract class
so you can call `DeviceHandler.__init__` only via `super()` statement. 
However, `DeviceHandler` expected to be the base class for all controlled devices
and usually inherit class uses default constructor.
Therefore, it is convenient to know `DeviceHandler`'s constructor.

### `DeviceHandler.__init__(DeviceHandler, visa.resource.Resource)`
`DeviceHandler` requires to access to `visa.resource.Resource` instance for sending commands.
This instance must be given on instance creation.

## Subclasses
### `LockinAmplifier`
### `SignalGenerator`