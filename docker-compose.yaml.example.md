inverters:
- enabled: true
  host: 192.168.1.30
  port: 8000
  serial: 2102013214
  datalog: BA12090258
  heartbeats: false

databases:
- enabled: false
  url: postgres://user:pass@localhost/lxp
- enabled: true
  url: mysql://user:pass@localhost/lxp
- enabled: false
  url: sqlite://lxp.db

mqtt:
  enabled: true
  host: localhost
  port: 1883
  username:
  password:
  namespace: lxp
  publish_individual_input: false
  homeassistant:
    enabled: true
    prefix: homeassistant
    sensors: all # or e_pv_all,v_bat,soc etc

influx:
  enabled: true
  url: http://localhost:8086
  username:
  password:
  database: lxp

scheduler:
  enabled: false
  timesync:
    enabled: false
    cron: "0 0 * * *"