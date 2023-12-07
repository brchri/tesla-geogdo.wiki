Each garage door to be controlled by Tesla-GeoGDO must have a config defined in the `garage_doors` section. `garage_doors` is a list of doors, each with its own configuration. Any `geofence` type can be used with any `opener` type.

To make a list in yaml, a `-` should be used when beginning a new door definition in the list. Each door should have the following attributes configured:

**geofence**
* Type: geofence
* Default: `undefined`
* Required: true
* Description: Configuration of a supported geofence type

**opener**
* Type: opener
* Default: `undefined`
* Required: true
* Description: Configuration of a supported opener type

**cars**
* Type: list of `teslamate_car_id`
* Default: `undefined`
* Required: true
* Description: List of `teslamate_car_id`s

**cars.teslamate_car_id**
* Type: integer
* Default: `undefined`
* Required: true
* Description: Car ID used by Teslamate. This can be found by using a tool like [MQTT Explorer](https://mqtt-explorer.com/) to connect to Teslamate's MQTT broker and reviewing the available vehicles in the `teslamate/cars` topic.

Here is an abbreviated example of what the structure of the `garage_doors` config should look like. Please refer to the respective `geofence` and `opener` config pages for more information on how to configure those sections.

```yaml
garage_doors:
  # first garage door
  - geofence:
      <geofence config>
      ...
    opener:
      <opener config>
      ...
    cars:
      - teslamate_car_id: <integer>

  # second garage door
  - geofence:
      <geofence config>
      ...
    opener:
      <opener config>
      ...
    cars:
      - teslamate_car_id: <integer>
      - teslamate_car_id: <integer>
```