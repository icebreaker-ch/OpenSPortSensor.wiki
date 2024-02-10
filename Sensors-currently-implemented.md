Currently, the following sensors are implemented:
* **VoltageSensor**<br>
Measuring a single Voltage, e.g. Battery Voltage scaled down using a Voltage divider.
*  **Current Sensor**<br>
Measuring current consumption using a Current Sensor (e.g. [ACS756](https://www.allegromicro.com/en/Products/Sense/Current-Sensor-ICs/Fifty-To-Two-Hundred-Amp-Integrated-Conductor-Sensor-ICs/ACS756) Uni- or Bidirectional).
* **Vario**<br>
Measuring current **Height** and calculate **vertical Speed** using a [BMP280](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp280/) Sensor.
* **GPS**<br>
Measuring **Location** (Longitude and Latitude), **Height**, **Speed** and **Course** using a [NMEA](https://en.wikipedia.org/wiki/NMEA_0183) compatible Sensor, e.g [u-Blox NEO](https://www.u-blox.com/en/positioning-chips-and-modules).

Values can be filtered over time using a MeanValue filter in the software. 