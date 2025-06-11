Some notes on hardware to purchase, if you want to set up a multi-channel Airspy-based auto_rx station using off-the-shelf components.

## General Overview of a Receiver System 
![image](https://github.com/user-attachments/assets/b1bd9916-8991-4cdc-a069-269789aef0cd)

## Hardware we recommend

### Compute Board
We recommend using a [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/?variant=raspberry-pi-4-model-b-4gb) (suggest 4GB RAM version)

You will also need the following accessories:
* A suitable case for the RPi 4 board. If operating in a hot environment, we recommend the case types with [fans and heatsinks](https://core-electronics.com.au/dual-fan-aluminium-heatsink-case-for-raspberry-pi-4-black.html).
* A power supply. The official [Raspberry Pi USB-C supply](https://www.raspberrypi.com/products/type-c-power-supply/) should do fine. 

### Receiver
To provide full coverage of the 400-406 MHz radiosonde band, use an [Airspy R2](https://airspy.com/airspy-r2/).

### Filtered Preamplifier
In situations where you want to extend coverage, or are having issues with local interference, you may want to use a preamplifier with built-in filtering. We recommend the [UpuTronics 403 MHz Filtered Preamplifier](https://store.uputronics.com/products/uputronics-filtered-preamps?variant=48292157325646), which can be powered from the Bias-T output of the Airspy R2.

### Antenna
There are a few commercial antenna options for the 400-406 MHz radiosonde band. The following are known to perform well:
* [Sirio CX 395](https://sirio.store/index.php?main_page=product_info&products_id=87)
* [Vinnant FE-403P](https://vinnant.sk/store/product/fe403-p)

The antenna will need to be mounted to a mast, ideally above surrounding obstructions.

### Coaxial Cable
What coaxial cable to buy depends on your installation situation. If your receiver and antenna are going to be more than 20m apart, we would recommend using lower-loss coax like Times Microwave LMR400, otherwise thinner coax like Times Microwave LMR240 or similar will be sufficient.

Custom-made coaxial cable patch leads are available from a range of RF suppliers around the world.

Other things to consider for your installation:
* If using a preamplifier, mounting this in an enclosure near the antenna can allow you to maintain receive system performance, and let you use thinner coaxial cable from the antenna & preamplifier to the receiver.
* If in a lightning-prone area, use a bulkhead gas-discharge lightning arrestor connected to a good earth at the location your coax enters the building your receiver is housed. 

The antennas listed above generally have N-type connectors on them, and the preamplifiers and Airspy R2 have SMA connectors. You may need adaptors or patch leads to convert between these connector types.
