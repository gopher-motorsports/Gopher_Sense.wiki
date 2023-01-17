In the module configuration file, [GopherCAN](https://github.com/gopher-motorsports/gophercan-lib/wiki) parameters are laid out and linked to both [sensors](https://github.com/gopher-motorsports/Gopher_Sense/wiki/Managing-Sensors) and analog sensing pins on the microcontroller.  Other parameters can be created that are not linked to sensors and managed entirely by GopherCAN but are instead controlled directly by the code running on the microcontroller.  Let's take a look at a module configuration file.

```yaml
module_name: "vcu"

# NOTE: Frequencies will be converted to an integer number of ms for a delay

buckets:
    high_frequency_vcu:
        frequency_hz: 250
        parameters:
            pedalPosition1_mm:
                ADC: ADC1_IN6
                sensor: linear_pos_sensor_50
                filter_buffer_length: 1
            
    low_frequency_vcu:
        frequency_hz: 100
        parameters:
            coolantPumpPressure_psi:
                ADC: ADC1_IN5
                sensor: pressure_sensor
                filter_buffer_length: 1
            brakeLightOn_state:
                ADC: NON_ADC
                sensor: NON_ADC
                filter_buffer_length: 1
```

The first thing we see at the top of the file is the name of the module, which in this case is the VCU or Vehicle Control Unit.  There are two "buckets" each of which has its own frequency at which all of the parameters in it will be logged.  In the case of the `high_frequency_vcu` bucket, it will be logged 250 times every second, whereas `low_frequency_vcu` will be logged 100 times every second, as indicated by `frequency_hz`.  In each bucket is a list of parameters following `parameters:` where the name of each parameter is indicated by the keys in that list (`pedalPosition1_mm`, `coolantPumpPressure_psi`, and `brakeLightOn_state` in this case).  The name of these parameters must be the same as a GopherCAN parameter as each of these values will be logged to that corresponding parameter.

The three values in each parameter correspond to the analog sensing pin on the microcontroller, the sensor used, and how many samples GopherSense buffers.  The ADC pin can be found by hovering over the pin the sensor is connected to in the STM32CubeIDE.  As seen in the example above, it should be in the form of `ADCX_INY` where X is the number of the ADC peripheral used and Y is the port on that ADC.  The value in the `sensor:` field can be any sensor defined in the `sensors.yaml` file.  Alternatively, the value of both the sensor field and ADC field can be `NON_ADC` in which case the parameter will be automatically logged at the bucket frequency, but the value will have to be populated and updated by other code running on the microcontroller.  This type of parameter is useful when logging states as can be seen above where `brakeLightOn_state` corresponds to the state of the brake light.  Finally, `filter_buffer_length` states the number of samples that should be averaged for each value logged.  For example, if `filter_buffer_length` was 10 for `coolantPumpPressure_psi`, ADC measurements would be made 100 times every second, and the 10 most recent measurements would be averaged and that average would be logged.