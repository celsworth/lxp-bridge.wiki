This page attempts to cover some technical details about the inverter.

* notes to cover
  * inputs, holdings, params
  * modbus over tcp with some custom header stuff
  * register summary doc
  * quick mention of byte order in u16 registers
  * vague mentions of protocol but probably wants its own page
  * data broadcast to all clients


Maybe split some of that into an advanced doc..

# Inverter Heartbeats

These inverters send a "heartbeat" packet occasionally, and this packet must be responded to for the inverter to then broadcast power data (which you probably want to monitor for graphing etc, or you wouldn't be using this software).

When an inverter is connected to Luxpower's cloud servers, they respond to these packets and all is well.

However, if you don't want to connect to, or can't connect to their servers, you will find no data is broadcast. You just get a heartbeat, every minute or so.

If this is the case for you, try setting the `inverter.heartbeats` option to `true` in the configuration.

This is disabled by default because I'm not sure how the inverter will respond to getting two heartbeats, so you probably only want to enable this if a) Luxpower disappear and have no servers for you to connect to or b) you explicitly prevent your inverter from connecting to Luxpower, because they're in China.