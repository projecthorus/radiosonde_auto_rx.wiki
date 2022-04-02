**WARNING: Multi-Channel Decoding is extremely experimental.**
* **It is not finished.**
* **It will probably break.**
* **It may have performance issues.**
* **The web interface is not set up well for this (SDR listing up the top is a mess)**
* **The Spyserver Client takes ages to connect and start getting samples, so scanning is very slow.**

## Hardware
* One RTLSDR
* One Airspy Mini
* RF splitter, to connect both to one antenna.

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
  * Set `initial_gain` to something correct. Might need to test with SDR# to get that right.
  * While we're not getting spectrum data from the SpyServer, the fft_fps and fft_bin_bits can be wound right back to save CPU (e.g. fft_bin_bits to 8, fft_fps to 5). This may need to be set back when we start using the spyserver for spectrum data.
  * Test SpyServer is working with a client like SDR# or SDR++

* spyserver_client needs to be complied and copied into auto_rx dir
```
apt-get install libsamplerate0-dev
git clone https://github.com/miweber67/spyserver_client
cd spyserver_client
make
cp ss_client ~/radiosonde_auto_rx/auto_rx/ss_iq
```

* No Spectrum support when receiving using a SpyServer. A RTLSDR needs to be connected to the same antenna to be able to get spectrum data. 
  * Gain/device settings hardcoded in here: https://github.com/darksidelemm/radiosonde_auto_rx/blob/testing/auto_rx/autorx/sdr_wrappers.py#L350

## Configuration
* sdr_type to `SpyServer`
* sdr_quantity to maybe 5 to start with. Need to watch CPU usage.
* Set Search [min/max frequency](https://github.com/darksidelemm/radiosonde_auto_rx/blob/testing/auto_rx/station.cfg.example#L109) to *within* the available range of the SpyServer with a fixed centre freq.