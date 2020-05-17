
Mapping is the most crucial part to link Homekit with FHEM. All readings, actions are defined in the mapping.

Especially when the standard mapping is not sufficient you have the possibility to extend and adapt the mappings in various ways.

Mappings are defined with the FHEM Attribute `homebridgeMapping`.

All entries in `homebridgeMapping` are parsed from left to right.

## Characteristics

Mappings are a space separated list of characteristic descriptions.

`[characteristic descriptions] [characteristic descriptions] [characteristic descriptions] ...`


I recommend to start a new line with each description, then it is much better readable:

`[characteristic descriptions]`

`[characteristic descriptions]`

`[characteristic descriptions]`

`...`

Each characteristic description can be either

| Characteristic Description  | Explanation |
| ------------- | ------------- |
| `clear`  | the command `clear` means all other mappings/descriptions of the device will be cleared and you can define it entirely new.  |
| `[characteristic]=[parameter definition 1],[parameter definition 2], ...`  | Definition how to proceed with the `[characteristic]`. You can assign one more parameter definitions to each characteristic. Separate the definitions by commas. |


To check which characteristics for your device exist, have a look at the homebridge API:
Example of device Valve: [Homebridge API (Device Valve)](https://developers.homebridge.io/#/service/Valve)

In this Example you have 3 mandatory characteristics:
* Active
* In Use
* Valve Type

and several optional ones:
* Set Duration
* Remaining Duration
* Is Configured
* Service Label Index
* Status Fault
* Name

## Parameter Definitions
 


| Parameter definition | Description |
| ------------- | ------------- |
| `[reading]`  | Single reading value (e.g. state). This reading is sent for this characteristic to HomeKit.  |
| `[cmd]::[reading]`  | Command and Reading for this characteristic. Means it can be set from Homekit (via cmd) and sent to Homekit (via reading).  |
| `[cmd]:[device]:[reading]`  | Includes device, if different from current device |
| `[parameter]=[value]` | In addition to the characteristic "main" value, additional values (parameters) can be passed to Homekit (e.g. minValue etc.) See list of all parameters below. <br>[value] can be a single value or a list of values (separated by semicolon ;) |
| `clear` | the special command "clear" to clear the mappings for the current characteristic. This is similar to the clear command in for the whole characteristics mappings, however this clear here clears only a specific characteristic  |
| `linkedTo=` | to link the current service to ?? _This has to be explained better._ |


Characteristic names can be given as <service_name>#<characteristic_name> to create multiple services for a device this can also include a subtype like so: <service_name>()#<characteristic_name> to create multiple services of the same type
the following special values for a description are recognized: clear -> clears all mappings for this device
e.g:

`attr <thermostat> genericDeviceType thermostat`
`attr <thermostat> homebridgeMapping TargetTemperature=target::target,minValue=18,maxValue=25,minStep=0.5 `CurrentTemperature=myTemp:temperature
this would define a thermostat device with a command target to set the desired temperature, a reading target that indicates the desired target temperature, the desired min, max and step values and a current temeprature comming from the temperature reading of the device myTemp.

the names for the stadard service and characteristic types can be found here: .../hap-nodejs/lib/gen/HomeKitTypes.js


to be continued...




