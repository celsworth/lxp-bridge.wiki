lxp-bridge includes support for publishing HomeAssistant-compatible auto-discovery messages on startup.

The configuration is done as subsection of `mqtt` like this:

```yaml
mqtt:
  [..]
  homeassistant:
    enabled: true
    prefix: homeassistant
    sensors: all # or e_pv_all,v_bat,soc etc
    controls: all # or ac_charge,charge_priority,forced_discharge
```

The `prefix` shown here defaults to `homeassistant`, and is used as the first component of the discovery topics. This should normally be left as default as this is where a default HA installation expects them.

The `sensors` key can list individual sensors to tell HA about (see the `JSON Key` column in [[List of Inverter Input Registers|Inputs]]) or alternatively the special value `all` will send a message for every input register in the MQTT messages.

The `controls` key can be any/all of `ac_charge`, `charge_priority`, `forced_discharge`. These can be used to easily configure HA to control the appropriate configuration of the inverter.

Assuming a datalogger serial number of `3333333333`, these messages are published to topics such as `homeassistant/sensor/3333333333_soc/config` and look a bit like this:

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

The `state_topic` honours the `namespace` setting from configuration; if you change it then new discovery messages will need to be sent for HA to continue seeing data.


# Update from v0.10

From v0.10, an improvement to the structure of these messages has been made.

They are now published to a new topic, such as `homeassistant/sensor/lxp_3333333333/soc/config`

And have the following content:

```json
{
  "device_class":"battery",
  "name":"Battery Percentage",
  "state_topic":"lxp/3333333333/inputs/all",
  "state_class":"measurement",
  "value_template":"{{ value_json.soc }}",
  "unit_of_measurement":"%",
  "unique_id":"lxp_3333333333_soc",
  "device":{"manufacturer":"LuxPower","name":"lxp_3333333333","identifiers":["lxp_3333333333"]},
  "availability":{"topic":"lxp/LWT"}
}
