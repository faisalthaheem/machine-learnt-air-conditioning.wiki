The project requires two sensors and an IR blaster to function, these are

 1. A PIR Sensor to detect activity in the area
 2. A DHT-22 sensor to observe the ambient temperature and humidity levels
 3. An IR Blaster to relay commands from the mobile app to the air conditioner

The following image shows these assembled

![Sensors and IR Blaster](https://faisalajmals.files.wordpress.com/2018/01/20171223_104417.jpg)

These are designed to be used with mobile phone chargers and are terminated on a usb port (only for power) and share a common power supply circuit which can be see in the following schematic
![power supply schematic](https://cdn.rawgit.com/faisalthaheem/machine-learnt-air-conditioning/36fc465c/hardware/power-supply-and-ir-blaster-schematic.jpg)

The above schematic also shows the circuit for the IR blaster. These circuits are hooked to ESP-01 modules which are available from aliexpress.com. The schematic for the PIR sensor is shown below
![PIR Schematic](https://cdn.rawgit.com/faisalthaheem/machine-learnt-air-conditioning/36fc465c/hardware/pir-schematic.jpg)

Once the circuits are assembled the ESP modules can be flashed with the following firmware

|Sensor| Firmware |
|--|--|
| IR Blaster | https://github.com/faisalthaheem/machine-learnt-air-conditioning/tree/master/Arduino/esp_raw_ir |
| PIR Sensor | https://github.com/faisalthaheem/machine-learnt-air-conditioning/tree/master/Arduino/lounge-pir |
| DHT Sensor | https://github.com/faisalthaheem/machine-learnt-air-conditioning/tree/master/Arduino/lounge-dht |

Arduino IDE or similar can be used to compile and flash the above firmware to the ESP modules.