lxp-bridge includes support for publishing HomeAssistant-compatible auto-discovery messages on startup.

Assuming a datalogger serial number of `3333333333`, these messages are published to topics such as `homeassistant/sensor/3333333333_soc/config` and look like this:

```json
{
  "device_class":"battery",
  "name":"Battery Percentage",
  "state_topic":"lxp/3333333333/inputs/all",
  "state_class":"measurement",
  "value_template":"{{ value_json.soc }}",
  "unit_of_measurement":"%",
  "unique_id":"lxp_3333333333_soc"
} 
```

This tells HomeAssistant that it can watch the topic `lxp/3333333333/inputs/all`, look into it for a key called `soc`, and record that as a percentage with the label "Battery Percentage".

The full list of sensors supported is the same as the keys in the inputs JSON MQTT messages. See the `JSON Keys` column in [[List of Inverter Input Registers|Inputs]]

In the configuration, you can specify either `all` sensors, or a comma-separated list of ones you're interested in.