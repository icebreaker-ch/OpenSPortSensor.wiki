The connection to the Receiver's S.Port can be done by Software- (by a digital pin) or Hardware-Serial (by RX/TX),
whereas using Hardware-Serial is less CPU consuming, than Software-Serial.
However, if you choose, to use Hardware-Serial, you have to invert signals
between the *Arduino* RX/TX pins and the Receivers S-Port and combine the RX/TX channels to use only one wire.
For this purpose, I recommend the RS-232 Inverter by Bernd Feiler described here:
[RS-232 Inverter by Bernd Feiler](https://discuss.ardupilot.org/uploads/short-url/sCX6JsKOJ3IDqZxHaSJgylAd1YR.pdf)

Here the Inverters, I built for myself using the above description:
<table>
<tr>
<td>Transistor-Inverter</td>
<td>Inverter with 74HC00 Integrated circuit</td>
<tr>
<tr>
<td><img src="https://github.com/icebreaker-ch/OpenSPortSensor/blob/main/images/RS232-Inverter.jpg" width="400" /></td>
<td><img src="https://github.com/icebreaker-ch/OpenSPortSensor/blob/main/images/Inverter-74HC00.jpg" width="400" /></td>
</tr>
<tr>
<td><img src="https://github.com/icebreaker-ch/OpenSPortSensor/blob/main/images/Signals-Transistor.jpg" width="400" /></td>
<td><img src="https://github.com/icebreaker-ch/OpenSPortSensor/blob/main/images/Signals-74HC00.jpg" width="400" /></td>
</tr>
</table>

### Differences between Hardware- and Software-Serial
| Hardware Serial                       | Software Serial                       |
| -                                     | -                                     |
| Duplex communication                  | Simplex communication                 |
| RX and TX on 2 different pins         | RX and TX can use the same pin number |
| RS-232 Inverter required              | Inverting can be handled by software  |
| CPU load low                          | CPU load higher                       |
| RX/TX used for Receiver Communication | RX/TX available for GPS Communication |
