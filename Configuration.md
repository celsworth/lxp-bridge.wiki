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
* **host**: _IP or host_; must be present  
  IP of your inverter on your LAN
* **port**: _integer_; must be present  
  port of your inverter on your LAN


TODO: everything else :p