# Heater Smart Switch
## Motivation
My family and I have been living in a single-family home in the Saarland, Germany, for about twenty years now. In addition to a gas-condensing boiler, we heat our hot water with a solar thermal system. To save the 12 watts of standby consumption, I switch the heating off completely in the summer because the output of the solar system is sufficient to keep the water warm at all times. There were years when I turned it off at the end of April and did not turn it back on until early November. This year was different. There have been many periods of bad weather that have forced me to turn the heater on from time to time. The problem is that I sometimes forget to turn it on - I only notice when someone wants to take a shower and the water isn't hot enough. It can also happen that I forget to turn it off when the sun has been shining again for a long time. I thought it was time to automate the whole thing.
## Preconditions
* I already use some **Shelly smart switches** to control shutters and lights, so it's natural for me to use Shelly devices for this project too.
* My house already has a building **monitoring system** with about 25 sensors, mainly temperatures but also some other environmental sensors.
* The monitoring system is based on **MQTT** and a free serverless cloud broker from HiveMQ, which I also want to use to communicate with the Shelly device.
* I have already played around with **Node-Red** and thought this might be a good use case for a first serious project.
## Installing the Shelly smart switch
Since the maximum current of the gas condensing boiler is well below 8A, I chose the **Shelly 1PM Mini Gen3**, which has the added benefit of allowing me to measure the power consumption when the heater is on. Installation was quite simple, as there is enough space in the housing of the heater. The heater is connected directly to the mains, just behind an emergency switch in the next room. The photo below shows the installation of the switch.
<p align="center">
<img src="https://github.com/StilleQuelle308/heater-smart-switch/blob/a815dc6b0c8965cd9c91005711169262d57d338b/docs/images/shelly-switch.jpg" alt="drawing" width="480"/></p>
Once the MQTT connection has been configured in the Shelly Smart Control app, everything should be ready for the next steps. I configured it as shown in the dialog below (sorry for the German UI), and a first test with HiveMQ's web client worked immediately.
<br><br>
<p align="center">
<img src="https://github.com/StilleQuelle308/heater-smart-switch/blob/cdbf730ac37a280512572c99506025223e157c41/docs/images/mqtt-config.jpg" alt="drawing" width="320"/></p>

## Sensors involved
At least for the initial setup, I started with three sensors for the switching logic:
* The **outdoor temperature** on the north side of the house. I want the heater to turn on when the temperature drops below a certain level.
* The **temperature of the hot water** tank. I have three sensors attached to the tank, but for this use case, I have only selected the middle one. As before, I want the heater to turn on when the hot water temperature drops below a certain level. The heater will then immediately start charging the tank.
* The third is the **temperature of the return flow** of the charging circuit. If this temperature drops below 50°C again, the charging is finished.

The first sensor mentioned is a wireless sensor for temperature and humidity that I read via Tinkerforge hardware. The last two sensors are DS18B20 One-Wire sensors that are connected to a Raspberry Pi Pico W. The detailed logic will be shown later on in the corresponding function of the Node-Red flow.
<p align="center">
<img src="https://github.com/StilleQuelle308/heater-smart-switch/blob/cdbf730ac37a280512572c99506025223e157c41/docs/images/outdoor-sensor.jpg" alt="drawing" width="360"/>
<img src="https://github.com/StilleQuelle308/heater-smart-switch/blob/cdbf730ac37a280512572c99506025223e157c41/docs/images/hot-water-sensor.jpg" alt="drawing" width="360"/>
<img src="https://github.com/StilleQuelle308/heater-smart-switch/blob/cdbf730ac37a280512572c99506025223e157c41/docs/images/sensor-return-flow.jpg" alt="drawing" width="360"/></p>