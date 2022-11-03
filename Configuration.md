# WIP

The lxp-bridge configuration is a YAML file. This page will detail each section.

## inverters

```yaml
inverters:
- enabled: true
  host: 192.168.0.10
  port: 8000
  serial: 5555555555
  datalog: 2222222222
  heartbeats: false
```

This is an array of inverters to connect to. It's an array as some people have multiple inverters (you can configure them in parallel). It's fine to have only one entry here, as shown above.

* **enabled**: _boolean_; defaults to `true` if not present  
  Whether to connect to the inverter. If this is `false` then lxp-bridge will ignore the entry and not attempt connection to this inverter.
* **host**: _IP or host_  
  IP of your inverter on your LAN
* **port**: _integer_  
  Port of your inverter on your LAN
* **serial**: _string_
  Your inverter's serial number.
* **datalog**: _string_
  Your datalogger's serial number.
* **heartbeats**: _boolean_; defaults to `false` if not present
  Whether to respond to heartbeats sent by the inverter. See below.

### Heartbeats

These inverters send a so-called "heartbeat" packet occasionally, and this packet must be responded to for the inverter to then broadcast power data (which you probably want to monitor for graphing etc, or you wouldn't be using this software).

When an inverter is connected to Luxpower's cloud servers, they respond to these packets and all is well.

However, if you don't want to connect to, or can't connect to their servers, you will find no data is broadcast. Setting this option to `true` will have lxp-bridge respond to heartbeats so power data is broadcast again.

This is disabled by default because I'm not sure how the inverter will respond to getting two heartbeats, so you probably only want to enable this if a) Luxpower disappear and have no servers for you to connect to or b) you explicitly prevent your inverter from connecting to Luxpower, because they're in China.


TODO: everything else :p