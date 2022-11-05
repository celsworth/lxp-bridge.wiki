This is a list of inputs registers on the inverter.

It's not (yet) possible to read individual inputs registers with lxp-bridge, but I've made the table include them for completeness.

| Register | JSON Key  | Unit | Description |
| -        | -            | - | - |
| 0        | status       |   | 0 = idle; see full statuses below |
| 1        | v_pv_1       | V |V oltage of PV String 1 (hybrid inverters only) |
| 2        | v_pv_2       | V |Voltage of PV String 1 (hybrid inverters only) |
| 3        | v_pv_3       | V |Voltage of PV String 1 (hybrid inverters only) |
| 4        | v_bat        | V |Voltage of battery stack |
| 5        | soc & soh    | % | State of Charge & Health of battery pack [two u8] |
| 6        |              |   | Unknown / Reserved |
| 7        | p_pv_1       | W | Power on PV string 1 (hybrid inverters only) |
| 8        | p_pv_2       | W |Power on PV string 2 (hybrid inverters only) |
| 9        | p_pv_3       | W |Power on PV string 3 (hybrid inverters only) |
| 10       | p_charge     | W | Battery charge power |
| 11       | p_discharge  | W | Battery discharge power |
| 12       | v_ac_r       | 0.1V | Phase voltage of Grid R |
| 13       | v_ac_s       | 0.1V | Phase voltage of Grid S |
| 14       | v_ac_t       | 0.1V | Phase voltage of Grid T |
| 15       | f_ac         | 0.01Hz | Grid frequency |
| 16       | p_inv        | W | Active inverter power |
| 17       | p_rec        | W | Active AC charge power |
| 18       |              | 0.01A | Inductor current RMS (not exposed in lxp-bridge yet) |
| 19       | pf           | 0.001 | Grid power factor |

## Status

| Bit | Description |
| - | - |
| 0 | idle / standby |
| 0x01 | fault |
| 0x02 | programming |
| 0x04 | pv supporting load first; surplus into grid |
| 0x08 | pv charging battery |
| 0x10 | discharge battery to support load; surplus into grid |
| 0x14 | pv + battery discharging to support load; surplus into grid |
| 0x20 | ac charging battery |
| 0x28 | pv + ac charging battery |
| 0x40 | battery powering EPS (grid off) |
| 0x80 | pv not sufficient to power EPS? (grid off) |
| 0xc0 | pv + battery powering EPS (grid off) |
| 0x88 | pv powering EPS (grid off); surplus stored in battery |