This page provides an overview of the HomeKit characteristic types used by homebridge-hue.

### 1. Introduction
For each characteristic type, the overview table lists the Hue bridge resource type and attribute type it represents.  Characteristic types marked with an asterisk (\*) are custom defined by homebridge-hue.  Characteristic types marked with a plus (+) are also custom defined, but by some-one else.  __W__(riteable) indicates whether the value of a characteristic of this type can be changed from HomeKit.

### 2. Overview
Characteristic | W | Resource | Attribute | Notes
---------------| --- | -------- | --------- | -----
`AnyOn`* |Y|group| `state.any_on`<br>`action.on`| The value is read from `state.any_on`, changes are written to `action.on`.<br>See also `PowerState`.
`BatteryLevel` |N|sensor| `config.battery` | In `Battery` service.<br>See also `StatusLowBattery`.
`Brightness` |Y| light<br>group | `state.bri`<br>`action.bri` |
`ChargingState` |N| sensor | `config.battery` | In `Battery` service.<br>Value is _Not Chargeable_.
`ColorTemperature`+ |Y| light<br>group | `state.ct`<br>`action.ct` | Used by Nanoleaf. In Kelvin.
`ColorTemperature`+ |Y| light<br>group | `state.ct`<br>`action.ct` | Used by v2 Hue bridge.  In Mired.
`Dark`* |N| sensor | `state.dark` |
`Daylight`* |N| sensor | `state.daylight` | For `Daylight` sensor, see also `LightLevel`.
`Enabled`* |Y| sensor<br>schedule<br>rule | `config.on`<br>`status`<br>`status` | See also `StatusActive`.
`Heartrate`* |Y| -- | -- | Rate at which homebridge-hue polls the Hue bridge.
`Hue` |Y| light<br>group| `state.xy`<br>`action.xy` | See also `Saturation`.
`Identify` |Y| light<br>group<br>sensor | `state.alert` <br>`action.alert` <br>`config.alert` | In `AccessoryInformation` service.<br>Write-only.
`InputEvent` |N| sensor | `state.buttonevent` | Not readable, only for notifications. <br>See also `OutputState`.
`LastTriggered`* |N| rule | `lasttriggered` |
`LastUpdated`* |N| bridge<br>sensor | `config.UTC`<br>`state.lastupdated` |
`LightLevel` |N| sensor | `state.lightlevel`<br>`state.daylight` | For `Daylight` sensor, the value is `100,000` during `daylight` and `0.0001` otherwise.
`Manufacturer` |N| _(any)_ | `manufacturername` | In `AccessoryInformation` service.
`Model` |N| _(any)_ | `modelid`<br>`type` | In `AccessoryInformation` service.
`MotionDetected` |Y| sensor | `state.presence`| See also `OccupancyDetected`.
`Name` |Y| _(any)_ | `name`|
`OccupancyDetected` |Y| sensor | `state.presence` | See also `MotionDetected`.
`OutputState` |N| sensor | `state.buttonevent` | See also `InputEvent`.
`PowerState` |Y| light<br><br><br>group<br> | `state.on`<br><br>`state.all_on`<br>`action.on`| <br><br>The value is read from `state.all_on`, changes are written to `action.on`.<br>See also `AnyOn`.
`Resource`* |N| _(any)_ | -- | Hue bridge resource.
`Saturation` |Y| light<br>group| `state.xy`<br>`action.xy` |See also `Hue`.
`SerialNumber` |N| _(any)_ | `uniqueid` | In `AccessoryInformation` service.
`Status`* |Y| sensor | `state.status` |
`StatusActive` |N| sensor<br>schedule<br>rule | `config.on`<br>`status`<br>`status` | See also `Enabled`.
`StatusFault` |N| light<br>sensor | `state.reachable`<br>`config.reachable` | Value `0` corresponds to `true`; value `1` to `false`.
`StatusLowBattery` |N| sensor | `config.battery` | In `Battery` service.<br>See also `BatterLevel`.
`TimesTriggered`* |N| rule | `timestriggered` |
`UniqueID`+ |N| light | `uniqueid` | Used by v2 Hue bridge.

### 3. Notes

#### 3.1 Characteristic Names
The overview uses the `HMCharacteristicType` names from the HomeKit API reference.  A HomeKit app might display a characteristic using a different (localised) name.  
Typically, HAP-NodeJS uses the `HMCharacteristicType` names.  The most notable exceptions are:
- `PowerState` is called `On` in HAP-NodeJS;
- `InputEvent` is called `ProgrammableSwitchEvent` in HAP-NodeJS;
- `OutputState` is called `ProgrammableSwitchOutputState` in HAP-NodeJS.

#### 3.1 `ChargingState`
`ChargingState` is mandatory for a `Battery` service, so homebridge-hue must provide it, even though the value is always _Not Chargeable_.

#### 3.2 `ColorTemperature`
homebridge-hue supports two different `ColorTemperature` characteristic types, one in Kelvin (used by the Nanoleaf Aurora), and one in Mired (used by the v2 Hue bridge).  The `ct` parameter in `config.json` specifies which one is used.  Eve supports both characteristic types, but hides them in the colour picker.

#### 3.3 `Enabled` and `StatusActive`
homebridge-hue uses `Enabled` instead of `PowerState` or `Active`, to prevent Siri from unintentionally disabling sensors, schedules, or rules.  When asked to turn on or off a room or a zone, Siri interacts with the `PowerState` or `Active` characteristic of every service for every accessory in that room or zone.  
`StatusActive` is used in addition to `Enabled` so Eve shows a warning when the sensor, schedule, or rule is disabled.

#### 3.4 `Hue` and `Saturation`
In HomeKit, colour is actually defined by two characteristics, `Hue` and `Saturation`.  Most HomeKit apps provide a colour picker of some sort, hiding these characteristics.  The Hue API (and ZigBee Light Link), provides three different

#### 3.5 `InputEvent` and `OutputState`
`InputEvent` can neither be written nor read from HomeKit apps, but they can receive a notification when the value changes.  The built-in Home app in iOS 10.3 uses this characteristic (and the corresponding `StatelessProgrammableSwitch` service for a programmable switch button.

- `LightLevel` is mandatory for a `LightSensor` service, so homebridge-hue must provide it for the `Daylight` sensor, even though the value is derived from `state.daylight`, which is already available as `Daylight`.

- The `lowBattery` setting in `config.json` specifies the threshold for `StatusLowBattery`.

- The Philips Hue app uses `UniqueID` when syncing rooms.  By including this characteristic for non-Philips lights, the Hue app also syncs the room assignment for these lights.