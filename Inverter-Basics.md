This page attempts to cover some technical details about the inverter.

* notes to cover
  * modbus over tcp with some custom header stuff
  * register summary doc
  * quick mention of byte order in u16 registers
  * vague mentions of protocol but probably wants its own page

Maybe split some of that into an advanced doc..


The inverter transmits the same thing to every connected client. That is to say, if client 1 requests the contents of a register, client 2 will see the reply to it as well as client 1. You can see this if you go to the Luxpower cloud portal and press "Read" on the remote management page; lxp-bridge will see all the registers it reads and spit them out into logs and MQTT.

Also, if you request inputs too often, you'll spam them and eventually they might not be too impressed with the frequency of data they have to record from your inverter.

This is worth knowing, as it means Luxpower can basically see everything you're doing while your inverter is connected to them. If you read a register, they'll get the reply to it as well. This may or may not be a problem depending on how paranoid you want to be, just bear it in mind.


# Inverter Heartbeats

These inverters send a "heartbeat" packet occasionally, and this packet must be responded to for the inverter to then broadcast power data (which you probably want to monitor for graphing etc, or you wouldn't be using this software).

When an inverter is connected to Luxpower's cloud servers, they respond to these packets and all is well.

However, if you don't want to connect to, or can't connect to their servers, you will find no data is broadcast. You just get a heartbeat, every minute or so.

If this is the case for you, try setting the `inverter.heartbeats` option to `true` in the configuration.

This is disabled by default because I'm not sure how the inverter will respond to getting two heartbeats, so you probably only want to enable this if Luxpower disappear and have no servers for you to connect to, or you explicitly prevent your inverter from connecting to Luxpower, because they're in China.


# Registers

Luxpower inverters have two types of registers; input registers (read-only) and holding registers (read-write), as per standard modbus. They're referred to throughout lxp-bridge as `inputs` and `hold` respectively, for example in MQTT messages.

There's a third type which seems to be specific to the datalogger stick, these are called `params`. Little is known about these apart from param 0 is the interval between data broadcasts.

Registers are 16bit words.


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