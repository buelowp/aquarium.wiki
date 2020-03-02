# Documentation for my Aquarium sensor package

## What is it?

This is a mechanism which allows for control and management of a set of aquarium sensors. It uses a Pi Zero W as the controller, and interfaces with a bunch of different sensors to provide some level of insight into the state of the aquarium

Currently, sensor capabilities include

* Temperature, up to 3 independent probes, DS18B20 probes
* Atlas pH (https://www.atlas-scientific.com/product_pages/circuits/ezo_ph.html)
* Atlas Dissolved Oxygen (https://www.atlas-scientific.com/product_pages/circuits/ezo_do.html)
* Atlas Conductivity (https://www.atlas-scientific.com/product_pages/circuits/ezo_ec.html)
* Water Flow Rate (https://www.atlas-scientific.com/product_pages/probes/1-2_flow_meter.html) though any water flow rate meter can be used if it toggles an interrupt per sensed value.
* Water Level (https://www.adafruit.com/product/3828)
* Two GPIO toggles which I use one of to control the power strip on/off state.

Note that these sensors are somewhat expensive, however, for O2 and pH, there isn't a good alternative, especially with all the bells and whistles. Flow rate sensing is rather easy, I link the Atlas model because it's 1/2" to fit my pump hose best, but honestly, any flow rate meter that simply interrupts and allows the user to do the math would work just fine. And the ETape module is expensive, but the cheaper version requires a lot of work to be safe for an aquarium, including costs associated with housing and mounting, so I chose the ETape version linked above.