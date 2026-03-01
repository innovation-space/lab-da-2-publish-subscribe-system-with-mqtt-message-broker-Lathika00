# Smart Home Publish–Subscribe System (MQTT)

## Overview

In this lab, I implemented a publish–subscribe system using Node-RED and an MQTT broker.
The system simulates a smart home with temperature and gas sensors.


## Components Used

* Node-RED (via Docker)
* MQTT Broker: broker.hivemq.com
* Node-RED Dashboard

## Publishers

1. Living Room Temperature
   Topic:

   ```
   lathika/home/livingroom/temperature
   ```

   QoS: 0
   Retain: Enabled

2. Kitchen Gas Sensor
   Topic:

   ```
   lathika/home/kitchen/gas
   ```

   QoS: 1


## Subscribers

### Exact Subscriber

```
lathika/home/livingroom/temperature
```

Receives only living room temperature values.

### Wildcard Subscriber

```
lathika/home/+/temperature
```

The `+` matches any room name.

Example:

* lathika/home/livingroom/temperature
* lathika/home/bedroom/temperature

It does not match:

* lathika/home/kitchen/gas


## QoS Demonstration

* Temperature uses QoS 0 (no guarantee).
* Gas uses QoS 1 (at least once delivery).


## Retained Messages

Retain is enabled for temperature.
When a new subscriber connects, it immediately receives the last stored temperature value from the broker.


## Dashboard

The dashboard shows:

* Temperature gauge (Living Room)
* Gas level gauge (Kitchen)

Dashboard URL:

```
http://localhost:1880/ui
```


## Files Included

* flows.json
* flow-screenshot.png
* debug-log.png
* dashboard.png

Submission via Pull Request.
