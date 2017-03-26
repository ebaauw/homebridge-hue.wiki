I joined my RaspBee to the ZigBee network created by my Hue bridge.  This page provides an overview of the ZigBee Devices connected to my Hue bridge, as reported by deCONZ.  It lists the endpoints and clusters per device.  Server clusters are in __boldface__.

TODO: Try an make the RaspBee join the ZigBee network created by an Osram Lightify or innr gateway.

### Philips

#### Hue Lights
Here's the configuration for a Hue _Extended Color Light_:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__02__ | __ZLL__ | | __Extended Color Light__
| | __0000__ | Basic
| | __0003__ | Identify
| | __0004__ | Groups
| | __0005__ | Scenes
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0300__ | Color Control
| | __1000__ | ZLL Commissioning
| |   0019   | OTAU
__F2__ | __ZGP__ | | 0061 ___unknown___
| | __0021__ | ZigBee Green Power Sink
| |   0021   | ZigBee Green Power Proxy

A Hue _Color Light_ and a Hue _Color Temperature Lights_ have the same configuration.  So does a Hue _Dimmable Light_, except that it misses the Color Control cluster.

No clue what the 0021 cluster is.  There is a matching client service in the Hue bridge.  It's reserved in the ZCL under the General functional domain.

A1E0 is the ZigBee Green Power (ZGP) profile.

#### Hue Bridge
Here's the configuration for a second-generation Hue bridge:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__F2__ | __ZGP__ | | 0061 ___unknown___
| |   0021   | ZigBee Green Power Proxy
__40__ | __ZLL__ | | __Control Bridge__
| | __1000__ | ZLL Commissioning
| | __0019__ | OTAU
| |   1000   | ZLL Commissioning
| |   0004   | Groups
| |   0005   | Scenes
| |   0000   | Basic
| |   0300   | Color Control
| |   0008   | Level Control
| |   0006   | On/Off
__41__ | __ZHA__ | | __Combined Interface__
| |   000F   | Binary Input (Basic)
| |   0406   | Occupancy Sensing
| |   0402   | Temperature Measurement
| |   0405   | Humidify Measurement
| |   FC00   | Device Setup (manufacturer specific)
| |   0400   | Illuminance Measurement

I suspect the Binary Input (Basic) is used for `buttonevent` for the Hue dimmer switch.  Apparently they planned for a ZigBee version of the CLIPHumidity sensor?  Then why no ZigBee version of the CLIPContact sensor?  No clue about the FC00 cluster, but the Hue dimmer switch has a corresponding server.  Could it be for the lights commissioned by the dimmer switch?

#### Hue Motion Sensor
Here's the configuration for a Hue motion sensor:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__02__ | __ZHA__ | | __Occupancy Sensor__
| | __0000__ | Basic
| | __0001__ | Power Configuration
| | __0003__ | Identify
| | __0406__ | Occupancy Sensing
| | __0400__ | Illuminance Measurement
| | __0402__ | Temperature Measurement
| |   0019   | OTAU
__01__ | __ZLL__ | | __On/Off Sensor__
| | __0000__ | Basic
| |   0000   | Basic
| |   0003   | Identify
| |   0004   | Groups
| |   0006   | On/Off
| |   0008   | Level Control
| |   0300   | Color Control
| |   0005   | Scenes

So the motion sensor talks ZHA?!  The 01 endpoint seems to suggest it could work without a Hue bridge?!

#### Hue Dimmer Switch
Here's the configuration for a Hue dimmer switch:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Non-Color-Scene Controller__
| | __0000__ | Basic
| |   0000   | Basic
| |   0003   | Identify
| |   0004   | Groups
| |   0006   | On/Off
| |   0008   | Level Control
| |   0005   | Scenes
__02__ | __ZHA__ | | 000C
| | __0000__ | Basic
| | __0001__ | Power Configuration
| | __0003__ | Identify
| | __000F__ | Binary Input (Basic)
| | __FC00__ | Device Setup (manufacturer specific)
| |   0019   | OTAU

The Scenes cluster is missing from one of the dimmers, which reports as _Non-Color Controler_.  Read error or different firmware?

I suspect the Binary Input (Basic) is used for `buttonevent`.  No clue about the FC00 cluster, but the Hue bridge has a corresponding client.

### Osram

#### Lightify Light
Here's the configuration for an Osram E14 bulb:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__03__ | __ZLL__ | | __Color Temperature Light__
| | __1000__ | ZLL Commissioning
| | __0000__ | Basic
| | __0003__ | Identify
| | __0004__ | Groups
| | __0005__ | Scenes
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0300__ | Color Control
| | __FC0F__ | ? Device Setup (power-on defaults)
| |   0019   | OTAU

Except for the FC0F cluster, it looks pretty straightforward.  Maybe Orsam uses this to set the power-on default?

#### Lightify Plug
Here's the configuration for an Osram plug:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__03__ | __ZLL__ | | __On/Off Plug-In Unit__
| | __1000__ | ZLL Commissioning
| | __0000__ | Basic
| | __0003__ | Identify
| | __0004__ | Groups
| | __0005__ | Scenes
| | __0006__ | On/Off
| | __0B04__ | Electrical Measurement
| |   0019   | OTAU

Looks pretty straightforward.

### innr

#### innr Bulbs
Here's the configuration for an innr RB 162 dimmable light:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Dimmable Light__
| | __0000__ | Basic
| | __0004__ | Groups
| | __0003__ | Identify
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0005__ | Scenes
__02__ | __ZLL__ | | 1000 ___unknown___
| | __1000__ | ZLL Commissioning

Indeed, no over-the-air update for the firmware as innr support had indicated.  ZLL Commissioning is in a separate endpoint, but otherwise no surprises.

#### innr Control Board
Here's the configuration for an innr PL 110 or UC 110:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Dimmable Light__
| | __0000__ | Basic
| | __0004__ | Groups
| | __0003__ | Identify
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0005__ | Scenes
| | __FFFF__ | ?
| | __0019__ | OTAU
| |   0000   | Basic
| |   0004   | Groups
| |   0003   | Identify
| |   0006   | On/Off
| |   0008   | Level Control
| |   0005   | Scenes
| |   0019   | OTAU

Huh, over-the-air update for the firmware?  Furthermore, the box seems to be configurable as a ZigBee control device as well.  Maybe innr uses the same board for their gateway?