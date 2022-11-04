> ### This page is WIP!


This page talks about how lxp-bridge interacts with MQTT. All the topics referenced below honour the `mqtt.namespace` in the configuration file; by default this is `lxp`, but if you change it, you'll need to adjust the topics discussed below accordingly.


# Monitoring

TODO.


# Control

lxp-bridge subscribes to a subset of MQTT topics under `lxp/cmd/`. The next part of the topic is the datalogger serial number *or* the special keyword `all`. There are then a few commands to complete the topic; the examples below will all use `$datalog` as a placeholder for simplicity.

If you have not read [Inverter Basics](Inverter-Basics) yet, that is suggested first to understand what we mean by `hold` and `inputs` etc.

Depending what you're asking lxp-bridge to do you may get a few response messages.

You'll get a `result` topic which contains a payload of `OK` or `FAIL`; these are useful for things like setting registers. The topic replaces `cmd` with `result`.

For example:
  * `lxp/cmd/$datalog/set/ac_charge` -> replies with `lxp/result/$datalog/set/ac_charge`
  * `lxp/cmd/$datalog/read/hold/1` -> replies with `lxp/result/$datalog/read/hold/1`

You'll also get a message containing the data you're reading when appropriate. For example, publishing to `lxp/cmd/$datalog/read/hold/1` will publish the response in `lxp/$datalog/hold/1` containing the value of register 1.

See below for full details on each message.


## `lxp/cmd/$datalog/read/hold/X`, payload = *empty*.

This reads holding register X, and publishes the contents at `lxp/$datalog/hold/X`.