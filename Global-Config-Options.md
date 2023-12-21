These are the global config options for the `config.yml` file required to use Tesla-GeoGDO.

# global
These settings define global settings for the application and are not specific to any garage door, vehicle, or geofence

## tracker_mqtt_settings
Tesla-GeoGDO uses MQTT to obtain location data via the exposed MQTT broker. The settings in this section inform Tesla-GeoGDO how to connect to the trackers' MQTT broker.

### connection
Network connection settings for the Tracker MQTT broker

**global.tracker_mqtt_settings.connection.host**
* Type: string
* Default: `undefined`
* Required: true
* Description: IP, DNS name, or container name (if on same docker network) of Tracker's MQTT broker

**global.tracker_mqtt_settings.connection.port**
* Type: integer
* Default: `1883`
* Required: false
* Description: Port on which MQTT broker accepts traffic

**global.tracker_mqtt_settings.connection.client_id**
* Type: string
* Default: `undefined`
* Required: false
* Description: ClientID Tesla-GeoGDO will use when connecting to Tracker MQTT broker. *Each client ID connecting to an MQTT broker must be unique*

**global.tracker_mqtt_settings.connection.user**
* Type: string
* Default: `undefined`
* Required: false
* Description: Username to submit to MQTT broker if authentication is required

**global.tracker_mqtt_settings.connection.pass**
* Type: string
* Default: `undefined`
* Required: false
* Description: Password to submit to MQTT broker if authentication is required

**global.tracker_mqtt_settings.connection.use_tls**
* Type: boolean
* Default: `false`
* Required: false
* Description: Informs Tesla-GeoGDO to use TLS when connecting to MQTT broker

**global.tracker_mqtt_settings.connection.skip_tls_verify**
* Type: boolean
* Default: `false`
* Required: false
* Description: If using TLS to connect to MQTT broker, do not validate certificate (useful for self-signed certificates, but reduces security)

**global.cooldown**
* Type: integer
* Default: `0`
* Required: false
* Description: Number of minutes to wait between garage door operations for a single door. If a geofence change event is triggered before the cooldown has expired, it will not execute a garage door operation.

Here's an example of the global config:
```yaml
global:
  tracker_mqtt_settings:
    connection:
      host: localhost
      port: 1883
      client_id: tesla-geogdo
      user: mqtt_user
      pass: mqtt_pass
      use_tls: false
      skip_tls_verify: false
  cooldown: 5

garage_doors:
  <garage_doors config>
  ...
```