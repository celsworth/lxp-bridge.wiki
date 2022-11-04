This page attempts to cover some technical details about the inverter.

* notes to cover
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

This is disabled by default because I'm not sure how the inverter will respond to getting two heartbeats, so you probably only want to enable this if Luxpower disappear and have no servers for you to connect to, or you explicitly prevent your inverter from connecting to Luxpower, because they're in China.


# Registers

Luxpower inverters have two types of registers; input registers and holding registers. They're referred to throughout lxp-bridge as `inputs` and `hold` respectively, for example in MQTT messages.

There's a third type which seems to be specific to the datalogger stick, these are called `params`. Little is known about these apart from param 0 is the interval between data broadcasts.

Registers are int16 types.


# TCP Packet Format

(move to an advanced doc, probably)

Packets to/from the inverter have a TCP header; I think this is actually specific to the datalogger stick, if you talk RS485 directly to the inverter (I've never tried), this part is probably not there.

| Offset | Bytes  | Description |
| ------ | ------ | ----------- |
| 0      | 2      | Header (0xa1, 0x1a) |
| 2      | 2      | Protocol version |
| 4      | 2      | Packet length |
| 6      | 1      | Address |
| 7      | 1      | TCP Function |
| 8      | 10     | Datalog Serial Number |

The protocol version and packet length are little-endian, so `02, 00` is protocol 2. The packet length is the length of all *remaining bytes*, so excluding the header, protocol, and length itself.

The rest of the packet seems to be fairly standard modbus. [TODO.. doc more here]