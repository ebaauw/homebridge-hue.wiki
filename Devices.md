The table below provides an overview of the devices supported by homebridge-hue.


Device | Resource | Type | Attribute | Service | Characteristic | Write
------ | -------- | ---- | --------- | --------| -------------- | ---
Hue bridge | -- | -- | _(heartrate)_ | _(custom)_ | `HeartRate`* | Yes
Hue bridge | config | -- | `UTC` | _(custom)_ | `LastUpdated`* | No
Hue bridge | config | -- | `modelid` | `AccessoryInformation` | `Model` | No
Hue bridge | config | -- | `bridgeid` | `AccessoryInformation` | `SerialNumber` | No
Hue bridge | config | -- | `modelid` | `AccessoryInformation` | `SerialNumber` | No
Hue bridge | config | -- | `bridgeid` | `AccessoryInformation` | `SerialNumber` | No
Hue bridge | config | -- | `UTC` | _(custom)_ | `LastUpdated`* | No
_(any)_ | _(any)_ | -- | _(resource)_ | _(any)_ | `Resource` | No
Hue motion sensor | sensor | `ZLLPresence` | `state.presence` | `MotionSensor` | `MotionDetected` | No
Hue motion sensor | sensor | `ZLLLightLevel` | `state.lightlevel` | `LightSensor` | `CurrentAmbientLightLevel` | No
Hue motion sensor | `/sensor/y` | `ZLLLightLevel` | `state.dark` | `LightSensor` | `Dark`* | No
Hue motion sensor | `/sensor/y` | `ZLLLightLevel` | `state.daylight` | `LightSensor` | `Daylight`* | No
Hue motion sensor | `/sensor/z` | `ZLLPresence` | `state.presence` | `MotionSensor` | `MotionDetected` | No
Daylight sensor | `/sensors/1` | `Daylight` | `state.daylight` | `LightSensor` | `CurrentAmbientLightLevel`<br>`Daylight`* | No<br>No
-- | `/sensors/x` | `CLIPGenericFlag` | `state.flag` | `Switch` | `On` | Yes
-- | `/sensors/x` | `CLIPGenericStatus` | `state.status` | _(custom)_ | `Status`* | Yes
-- | `/sensors/x` | _(any)_ | `state.lastupdated` | _(any)_ | `LastUpdated`* | No
-- | `/sensors/x` | _(any)_ | `config.on` | _(any)_ | `LastUpdated`* | No
-- | `/sensors/x` | _(any)_ | `state.lastupdated` | _(any)_ | `LastUpdated`* | No
-- | `/sensors/x` | _(any)_ | `state.lastupdated` | _(any)_ | `LastUpdated`* | No
-- | `/sensors/x` | _(any)_ | `state.lastupdated` | _(any)_ | `LastUpdated`* | No