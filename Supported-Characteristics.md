The table below provides a overview of the HomeKit characteristics supported by homebridge-hue.

Characteristics marked with an asterisk (\*) are custom defined, and might not be supported by all HomeKit apps.  __W__(riteable) indicates whether the characteristic value can be changed from HomeKit.  __Resource__ contains the type of Hue bridge resource for which the characteristic is created.  __Attribute__ contains the Hue bridge attribute to which the characteristic value relates.

Characteristic | W | Resource | Attribute | Notes
---------------| --- | -------- | --------- | -----
`AnyOn`* | Y | group | `state.any_on`<br>`action.on`| The value shown in HomeKit is derived from `state.any_on`, changes from HomeKit are applied to `action.on`.  See also `On`.
`BatteryLevel` |N| sensor | `config.battery` | Only for battery-powered ZigBee devices.
`Brightness` |Y| light<br> | `state.bri` | Only for lights that support dimming.
`Brightness` |Y| group| `action.bri` | Only for groups containing lights that support dimming.
`ChargingState` |N| sensor | `config.battery` | Only for battery-powered ZigBee devices.<br>The value is always set to _Not Chargeable_.  This characteristic is created nonetheless, because it is mandatory for a `BatteryStatus` service.
`ColorTemperature`* |Y| light | `state.ct` | Only for lights that support colour temperature.
`ColorTemperature`* |Y| group| `action.ct` | Only for groups containing lights that support colour temperature.
`Dark`* |N| sensor | `state.dark` | Only for `ZLLLightLevel` sensors.
`Daylight`* |N| sensor | `state.daylight` | Only for `ZLLLightLevel` and `Daylight` sensors.
`Enabled`* |Y| sensor | `config.on` | See also `StatusActive`.<br>The use of a custom characteristic instead of `Active` is deliberate, so Siri cannot unintentionally disable the sensor.
`Enabled`* |Y| schedule | `status` | See also `StatusActive`.<br>The use of a custom characteristic instead of `Active` is deliberate, so Siri cannot unintentionally disable the schedule.
`Enabled`* |Y| rule | `status` | See also `StatusActive`.<br>The use of a custom characteristic instead of `Active` is deliberate, so Siri cannot unintentionally disable the rule.
`Heartrate`* |Y| -- | -- | Rate at which homebridge-hue polls the bridge.
`Hue` |Y| light<br>group| `state.xy`<br>`action.xy` | Only for (groups containing) lights that support colour.<br> Both `Hue` and `Saturation` are based on `xy`.
`LastTriggered`* |N| rule | `lasttriggered` | Time when the rule was last triggered.
`LastUpdated`* |N| bridge | `config.UTC` | Time when the bridge state was last refreshed.
`LastUpdated`* |N| sensor | `state.lastupdated` | Time when the sensor `state` was last updated.
`LightLevel` |N| sensor | `state.lightlevel` | Only for `ZLLLightLevel` sensors.
`LightLevel` |N| sensor | `state.daylight` | Only for the `Daylight` sensor.<br>The value is set to `100,000` during `daylight` and to `0.0001` otherwise.  This characteristic has to be included, as it is mandatory for a `LightSensor` service.
`Manufacturer` |N| _(any)_ | `manufacturername` |
`Model` |N| bridge | `bridgeid` |
`Model` |N| light<br>sensor | `modelid` | For ZigBee sensors.
`Model` |N| group<br>sensor | `type` | For non-ZigBee sensors.
`On` |Y| light | `state.on`|
`On` |Y| group | `state.all_on`<br>`action.on`| The value shown in HomeKit is derived from `state.all_on`, changes from HomeKit are applied to `action.on`.  See also `AnyOn`.
`ProgrammableSwitchEvent` |N| sensor | `state.buttonevent` | For `ZGPSwitch` and `ZLLSwitch` sensors.
`Resource`* |N| _(any)_ | -- | The value is the Hue bridge resource corresponding to the service that contains this characteristic, e.g. `/sensors/1` for the built-in daylight sensor.
`Saturation` |Y| light<br>group| `state.xy`<br>`action.xy` | Only for (groups containing) lights that support colour.<br> Both `Hue` and `Saturation` are based on `xy`.
`SerialNumber` |N| _(any)_ | `uniqueid`<br>-- | For ZigBee devices (incl. the bridge itself).<br>For non-ZigBee devices, it holds the bridge's `bridgeid` concatenated with resource's `Resource`.
`Status`* |Y| sensor | `state.status` |
`StatusActive` |N| sensor<br>schedule<br>rule | `config.on`<br>`status`<br>`status` | See also `Enabled`.
`StatusFault` |N| light<br>sensor | `state.reachable`<br>`config.reachable` | Only for ZigBee devices. Value `0` indicates no fault.  Value `1` indicates the Hue bridge got no response the last time it tried to contact the ZigBee device.
`StatusLowBattery` |N| sensor | `config.battery` | Only for battery-powered ZigBee devices.
`TimesTriggered`* |N| rule | `timestriggered` | Number of times the rule was triggered.
`UniqueID`* |N| light | `uniqueid` | Used by the Philips Hue app when synchronising HomeKit rooms to Hue bridge `Room` groups.
