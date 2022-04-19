**WARNING: Multi-Channel Decoding is extremely experimental.**
* **It is not finished.**
* **It will probably break.**
* **It may have performance issues.**
* **The web interface is not set up well for this (SDR listing up the top is a mess)**
* **The Spyserver Client takes ages to connect and start getting samples, so scanning is very slow.**

## Hardware
* One Airspy Mini
* Antenna
* Raspberry Pi 4, or similar class of SBC (or some other Intel machine I guess). I'm running 64-bit Raspbian on my RPi 4.

## Setup
* Have to install the 'long' way for now: https://github.com/projecthorus/radiosonde_auto_rx/wiki#4-setup--configuration---native
* Use my testing branch:
```
git clone https://github.com/darksidelemm/radiosonde_auto_rx.git
cd radiosonde_auto_rx
git checkout testing
```

* Needs an Airspy SpyServer running.
  * `maximum_clients = 20`
  * `allow_control = 0`
  * `initial_frequency = 403000000`
  * Set `initial_gain` to something correct. Might need to test with SDR# to get that right. About 17 seems ok with no preamp.
  * Have tested with the following fft settings:
    * fft_fps = 5
    * fft_bin_bits = 14   (Results in ~300 Hz bin bandwidth)
  * Test SpyServer is working with a client like SDR# or SDR++

* spyserver_client needs to be complied and copied into auto_rx dir
```
apt-get install libsamplerate0-dev
git clone https://github.com/miweber67/spyserver_client
cd spyserver_client
git checkout fft_fixing     # Temporary! 
make
cp ss_client ~/radiosonde_auto_rx/auto_rx/ss_iq
cp ss_client ~/radiosonde_auto_rx/auto_rx/ss_power
```


## Configuration
* sdr_type to `SpyServer`
* sdr_quantity to maybe 5 to start with. Need to watch CPU usage.
* Set Search [min/max frequency](https://github.com/darksidelemm/radiosonde_auto_rx/blob/testing/auto_rx/station.cfg.example#L109) needs to result in a centre frequency *exactly* the same as the initial frequency of the spyserver. If running 6 MHz bandwidth, set limits to initial_freq +/- 2.4 MHz. Examples:
  * For 403 MHz initial_frequency, use 400.6 and 405.4 MHz