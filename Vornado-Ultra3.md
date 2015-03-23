# Taking apart the unit

You do not need to completely take apart the unit in order to automate it. Start by unplugging the unit and removing the water tank, removing any remaining water in the unit. Once it is *completely* empty of water turn it over and remove the two screws at the bottom of the unit. Remove the panel (taking care to remove the tabs on the side of the unit) and you will access the main boards of the unit.

# Flashing the Spark Core

# Connecting the Spark Core

## The 7 pin connector

The humidifier has a control board that provides buttons and keeps track of the state of the humidfier. This board is located at the top of the unit and is difficult to access. Rather than interact with this board directly, this project simply relies on intercepting the signals from the controls to the fan and humidifer board at the bottom of the unit.

<pre>
PIN_1 - GROUND
PIN_2 - 5V
PIN_3 - FAN_LOW
PIN_4 - FAN_HIGH
PIN_5 - ULTRASONIC_ON
PIN 6 - ULTRASONIC_LOW
PIN 7 - ULTRASONIC_HIGH
</pre>

## Wiring Diagram

# Assembling the unit

# Testing

## Relay Lights