# Heater Smart Switch
## Motivation
My family and I have been living in a single-family home in the Saarland, Germany, for about twenty years now. In addition to a gas-condensing boiler, we heat our hot water with a solar thermal system. To save the 12 watts of standby consumption, I switch the heating off completely in the summer because the output of the solar system is sufficient to keep the water warm at all times. There were years when I turned it off at the end of April and did not turn it back on until early November. This year was different. There have been many periods of bad weather that have forced me to turn the heater on from time to time. The problem is that I sometimes forget to turn it on - I only notice when someone wants to take a shower and the water isn't hot enough. It can also happen that I forget to turn it off when the sun has been shining again for a long time. I thought it was time to automate the whole thing.
## Preconditions
* I already use some Shelly smart switches to control shutters and lights, so it's natural for me to use Shelly devices for this project too.
* My house already has a building monitoring system with about 25 sensors, mainly temperatures but also some other environmental sensors.
* The monitoring system is based on MQTT and a free serverless cloud broker from HiveMQ, which I also want to use to communicate with the Shelly device.
* I have already played around with Node-Red and thought this might be a good use case for a first serious project.
## Installing the Shelly smart switch
As the maximum current of the gas condensing boiler is well below 8A, I opted for the Shelly 1PM Mini Gen3. Installation is quite simple, as there is enough space in the housing of the heater. The heater is connected directly to the mains, just behind an emergency switch in the next room. The photo below shows the installation of the switch.
<p align="center">
<img src="https://github.com/StilleQuelle308/heater-smart-switch/blob/a815dc6b0c8965cd9c91005711169262d57d338b/docs/images/shelly-switch.jpg" alt="drawing" width="640"/></p>
