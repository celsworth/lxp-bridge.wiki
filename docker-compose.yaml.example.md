inverters:
- enabled: true
  host: 192.168.0.7
  port: 8000
  serial: 3254680098
  datalog: BA31204902
  heartbeats: false
  publish_holdings_on_connect: false

databases:
- enabled: false
  url: mysql://user:pass@192.168.0.241/lxp

mqtt:
  enabled: true
  host: 192.168.0.241
  port: 1883
  username:lxp
  password:lxp
  namespace: lxp
  publish_individual_input: false
  homeassistant:
    enabled: true
    prefix: homeassistant

influx:
  enabled: false
  url: http://localhost:8086
  username:
  password:
  database: lxp
