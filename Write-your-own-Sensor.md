To write your own sensor, follw these steps:

- Create a Subclass of the Sensor class
- Implement the `getValue()` method
- Create an instance of your new Sensor
- Add the instance to the sensor hub

```mermaid
classDiagram
class Sensor
<<Abstract>>Sensor
Sensor<|--YourSensor
Sensor : virtual +getValue() long = 0
YourSensor : +getValue() long
SensorHub "*"-- Sensor
SensorHub : +addSensor(Sensor *) void

```
