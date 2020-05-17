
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
| `[parameter]=[value]` | In addition to the characteristic "main" value, additional values (parameters) can be passed to Homekit (e.g. minValue etc.) <br><br>[parameter] See list of all parameters below. <br><br>[value] can be a single value or a list of values (separated by semicolon ;) |
| `clear` | the special command "clear" to clear the mappings for the current characteristic. This is similar to the clear command in for the whole characteristics mappings, however this clear here clears only a specific characteristic  |
| `linkedTo=` | to link the current service to ?? _This has to be explained better._ |




### Parameters for direction FHEM -> HomeKit


| Parameter | Description |
| ------------- | ------------- |
| minValue<br>maxValue<br>minStep | Minimum, Max and Step values for all int and  float characteristics. |
| max | the maximum value in FHEM if different from maxValue |
| nocache | reading value will not be cached by homebridge if requested from Homekit. Instead it will be always checked in realtime. |
| subtype | If there are several identical characteristic names for the same accessory, those characteristics can be differentiated by a unique name (subtype) | 
| threshold | threshold for the convertion of numbers into bool values |
| invert | inverts the FHEM reading |
| part | if the reading consists of a space separated list ("12.0 10 5") you can define which part of the list should be taken as value for the reading. Index starts with 0. e.g. Part=1 would be 10 in the example string above.
| values | Possibility to substitute reading values by a new mapping. <br><br>[from]:[to] mapping of readings from FHEM to value in HomeKit. Several pairs can be defined by Separation with semicolon [pair1};[pair2];[pair3] ...<br><br>[from] might be a value or a regex (starting and ending with /) e.g. /[regex]/.<br><br>[to] might be a value or a constant of the characteristic (which is declared in HomeKitTypes.js|
| valueOn<br>valueOff | values which reflect true/false or on/off. This is only possible for bool characteristics and is a quick way of defining these (instead of using "values"). If one of valueOn or valueOff is defined, the other one will be automatically the opposite value. |

The sequence of transformations is: eventMap, part, values, valueOn/valueOff, threshold, max, maxValue/minValue/minStep, invert

**Sample:**

`PositionState=motor,values=/^up/:INCREASING;/^down/:DECREASING;/.*/:STOPPED On=state,valueOn=/on|dim/,valueOff=off`

For characteristic "PositionState":
| Parameter | Description |
| ------------- | ------------- |
| motor | Reading "motor" of the FHEM device |
| values=/^up/:INCREASING;/^down/:DECREASING;/.*/:STOPPED | The value of "motor" will be substituted by "INCREASING", if motor starts with "up", if it starts with "down", the string "DECREASING" will be sent to Homekit. For all other reading values it will be sent "STOPPED" to Homekit. |

For characteristic "On":
| Parameter | Description |
| ------------- | ------------- |
| state | Reading "state" of the FHEM device |
| valueOn=/on\|dim/ | "On" will be true if state is either "on" or "dim" |
| valueOff=off | "On" will be false if state is "off" |






to be continued...


