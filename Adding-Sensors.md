GopherSense uses two configuration files to keep track of the sensors and values being logged.  One of these, [`sensors.yaml`](https://github.com/gopher-motorsports/Gopher_Sense/blob/master23/sensors.yaml), explains how the values read by each physical sensor correlates with what it's measuring.  The `sensors.yaml` file is formatted using a syntax called YAML, or "yet another markup language".  YAML is a format for storing that allows it to be easily read and written by a user, but is also universal enough to be multipurpose.  Red hat has an article on YAML [here](https://www.redhat.com/en/topics/automation/what-is-yaml) if you wish to learn more.  An example of a simple `sensors.yaml` file with a single pressure sensor is provided below
```yaml
sensors:
    pressure_sensor:
        # PX3AN2BS100PSAAX. We have lots of these on the car
        name_english: "Honeywell Pressure Sensor"
        analog_subtype: Voltage
        points:
            - (0.33, 0) # 0.5 * 3.3/5
            - (2.97, 100) # 4.5 * 3.3/5
```
The file starts with the heading `sensors:`, called a key, to indicate that it's defining a list of sensors, followed by several other keys that indicate each sensor's name.  Once again, each entry in this file represents a specific model of sensor.  Each model can be reused if there is more than one of the same sensor in the final application.

For each sensor, there are three parameters that must be defined.  The first is name_english, which is the name of the sensor that will be placed in the generated file so that it's more easily readable.  This should be a name that describes the sensor so that anyone reading through the generated code can tell what sensor is being defined.  The second is the `analog_subtype`, which can be either `Voltage` for voltage-based sensors or `Resistive` for resistance-based sensors.  The final parameter, `points` defines the correlation between the previously chosen parameter and the measured value.  In the case of the above Honeywell pressure sensor, the correlation is between the measured voltage and the corresponding pressure.  If `Resistive` was chosen, the correlation would be between the resistance measured (**assuming a 1000 Ohm pull-up resistor**) and whatever quantity is being measured, for example, temperature.  The following is an example of a `sensors.yaml` for a resistive temperature sensor.

```yaml
sensors:
    temp_sensor:
        # 0 281 002 170 (Bosch)
        name_english: "Resistive Temp Sensor"
        analog_subtype: Resistive
        points: # all resistive sensors must use a 1KOhm pull-up to 3.3V for this table to work
            - (45313, -40)
            - (26114, -30)
            - (15462, -20)
            - (9397, -10)
            - (5896, 0)
            - (3792, 10)
            - (2500, 20)
            - (1707, 30)
            - (1175, 40)
            - (834, 50)
            - (596, 60)
            - (436, 70)
            - (323, 80)
            - (243, 90)
            - (187, 100)
            - (144, 110)
            - (113, 120)
            - (89, 130)
            - (71, 140)
            - (57, 150)
```