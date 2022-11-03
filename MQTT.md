> ### This page is WIP!


This page talks about how lxp-bridge interacts with MQTT. All the topics referenced below honour the `mqtt.namespace` in the configuration file; by default this is `lxp`, but if you change it, you'll need to adjust the topics discussed below accordingly.


# Monitoring

TODO.


# Control

lxp-bridge subscribes to a subset of MQTT topics under `lxp/cmd/`. The next part of the topic is the datalogger serial number *or* the special keyword `all`. There are then a few commands to complete the topic; the examples below will all use `$datalog` as a placeholder for simplicity.

If you've not read [Inverter Basics](Inverter-Basics) yet, that is suggested first to understand what we mean by `hold` and `inputs` etc.

Depending what you're asking lxp-bridge to do you may get a few response messages. Usually [TODO: check if *always*?] you'll get a `result` topic which indicates OK or FAIL; these are useful for things like setting registers. These generally replace the `cmd` with `result`. For example, if you set AC Charge by sending a message `lxp/cmd/$datalog/set/ac_charge`, you'll get a response in `lxp/result/$datalog/set/ac_charge`. Sending `lxp/cmd/$datalog/read/hold/1` will reply with `lxp/result/$datalog/read/hold/1` etc. Note these are in addition to any extra responses, for example the actual contents of a register you're reading.



## `lxp/cmd/$datalog/read/hold/X`, payload = *empty*.

This reads holding register X, and publishes the contents at `lxp/$datalog/hold/X`.