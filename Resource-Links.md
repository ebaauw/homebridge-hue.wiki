A resource link is a type of resource on the Hue bridge or deCONZ gateway.
These are maintained through the [Hue API](https://developers.meethue.com/develop/get-started-2/)
or the [deCONZ API](https://dresden-elektronik.github.io/deconz-rest-doc/),
through the `/resourcelinks` endpoint.
<br>Note that the deCONZ API documentation fails to mention 

As the name suggests, a resource link contains a list of links to other resources.
The Hue bridge and deCONZ gateway don't do anything with resource links,
but API clients can use these to document what resources work together.
For instance, the Hue app will create a resource link per formula, referring to all the CLIP sensors, rules, groups, etc. created for that formula.

Homebridge Hue uses resource links for advanced configuration,
i.e. configuration per individual resource, rather than per resource type.
The configuration per resource type is handled from config.json, see [Configuration](../Configuration).