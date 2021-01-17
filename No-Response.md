I want to change the way Homebridge Hue handles `/lights` resources with `state.reachable` set to `false`.

### New Functionality
- Homebridge Hue sets the _On_ (or _Active_) characteristic to an error value, when the Hue bridge or deCONZ gateway reports `state.reachable` as `false`.
This is visible in the Homebridge log as:
  ```
  [1/16/2021, 4:14:01 PM] [Hue] GLEDOPTO: light reachable changed from true to false
  [1/16/2021, 4:14:01 PM] [Hue] GLEDOPTO: set homekit on from true to No Response
  ```
- Homebridge Hue will set the _On_ (or _Active_) characteristic to a normal value, when the Hue bridge or deCONZ gateway reports `state.reachable` as `true`.
This is visible in the Homebridge log as:
  ```
  [1/16/2021, 4:17:56 PM] [Hue] GLEDOPTO: light reachable changed from false to true
  [1/16/2021, 4:18:01 PM] [Hue] GLEDOPTO: set homekit on from No Response to true
  ```
- Homebridge Hue continues to function normally while `state.reachable` is `false`:
  - When a characteristic is changed from HomeKit, it issues a PUT request to the Hue bridge or deCONZ gateway to update the corresponding attribute.  The result of that request (success or failure) is passed back to HomeKit;
  - When an attribute is changed on the Hue bridge or deCONZ gateway, Homebridge Hue updates the value of the corresponding HomeKit characteristic.
- Homebridge Hue no longer exposes _Status Fault_ on services corresponding to `/lights` resources;
- The `wallSwitch` config.json setting has been removed, as it's no longer needed;
- The `wallswitch` resource link is no longer supported, as it's no longer needed. 

### Caveats
- `state.reachable` does **not** reflect whether the device is currently reachable, let alone whether it's been powered off.
  - `state.reachable` is set to `false` when the bridge/gateway doesn't receive responses for a couple of subsequent Zigbee unicast messages to the device.  Depending on the number of devices in your Zigbee network, it can take a good couple of minutes after powering off a light, before `state.reachable` becomes `false`;
  - `state.reachable` is set to `true` when the bridge/gateway receives a response or notification from the device.  As (most) devices send a _Device Announcement_ on boot, `state.reachable` tends to become `true` quickly after powering on a light;
- As the error value is pushed to the _On_ (or _Active_) characteristics, the service will turn off in HomeKit as soon as `state.reachable becomes false.
- HomeKit doesn't change the _No Response_ state when a value is pushed.  It's only set or cleared on a response that HomeKit receives when querying or updating the accessory.  Sometimes you can force querying by refreshing the view, or switching views in your HomeKit app; other times you need to force quit the app and restart it.  As Homebridge Hue continues to handle updated characteristics, these might or might not result in the _No Response_ being set;
- The Hue bridge still accepts requests and sends the corresponding Zigbee commands while `state.reachable` is false.  Of course, _On_ is reset to the error when the light is next polled and `state.reachable` is still `false`:
  ```
  [1/16/2021, 4:58:14 PM] [Hue] GLEDOPTO: homekit on changed from No Response to true
  [1/16/2021, 4:58:14 PM] [Hue] hue-3: request 830: PUT /lights/27/state {"on":true}
  [1/16/2021, 4:58:14 PM] [Hue] hue-3: request 830: 200 OK
  [1/16/2021, 4:58:15 PM] [Hue] hue-3: request 832: GET /lights
  [1/16/2021, 4:58:15 PM] [Hue] hue-3: request 832: 200 OK
  [1/16/2021, 4:58:15 PM] [Hue] GLEDOPTO: set homekit on from true to No Response
  ```
- The deCONZ gateway returns an API error when `state.reachable` is false:
  ```
  [1/16/2021, 4:56:59 PM] [Hue] LIDL spot: homekit on changed from No Response to true
  [1/16/2021, 4:56:59 PM] [Hue] pi5: request 819: PUT /lights/10/state {"on":true}
  [1/16/2021, 4:56:59 PM] [Hue] pi5: request 819: 200 OK
  [1/16/2021, 4:56:59 PM] [Hue] pi5: request 819: PUT /lights/10/state {"on":true}
  [1/16/2021, 4:56:59 PM] [Hue] pi5: request 819: api error 202: resource, /lights/10/state, is not modifiable. Device is not reachable.
  ```

### Why This Change?
- Until now, Homebridge Hue never set a _No Response_ state in HomeKit, but used _Status Fault_ instead.  Unfortunately, Apple's Home app still doesn't support this standard (!) characteristic.  Consequently, you would get no clue in the Home app when a light is (reported) unreachable;
- Most (if not all) other plugins do set the _No Response_ state in HomeKit, and people expect Homebridge Hue to do the same;
- There are still quite a few people who insist on using 20th century wall switches with their smart lights.  They want to show the light as off in HomeKit, when (reported) unreachable.  Homebridge Hue used the `wallSwitch` config.json setting and `wallswitch` resourcelink for this.  These functions have been removed, simplifying the code.

