
Usually the device type is automatically detected, so no action is needed here:

* switches (devices with set on and set off commands)
* lights (devices with set on and set off commands)
* homematc, FS20 and ZWave dimmers (devices with set on, set off and set dim or set pct commands)
* HUE, WifiLight, MilightDevice, SWAP_0000002200000003 (hue, sat, bri, rgb)
* homematic, max, pid20 and comet dect thermostats
* homematic, DUOFERN, SOMFY and FS20/IT(?) blinds
* hommatic, MAX and FHTTK contact sensors (door, window)
* HM-SEC-WIN, HM-SEC-KEY
* HM-Sen-LI-O
* presence, ROOMMATE, GUEST
* SONOS (power, volume)
* harmony scenes
* temperature and humidity sensors
* CO20 and netatmo air quality sensor
* RESIDENTS module
* ...

A full list of device types available in homebridge can be checked here:
[Hombridge devices](https://developers.homebridge.io/#/service)

If the device is not detected specify it with the FHEM Attribute **genericDeviceType**.

This can also be used to differentiate switches (e.g. if switch triggers a light or an outlet). Accordingly in Homekit the light symbol or the switch symbol appears.

Currently the following devices are supported:

* security
* ignore
* switch
* outlet
* light
* blind
* thermometer
* thermostat
* contact
* garage
* window
* lock
* Valve

Important: Names are case sensitive. e.g. **Valve** and not **valve**
