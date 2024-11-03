# Using KA9Q-Radio with radiosonde_auto_rx
Last updated: 2024-11-03

[ka9q-radio](https://github.com/ka9q/ka9q-radio) is a very high performance multi-channel SDR server and demodulator, written by Phil Karn, KA9Q. Use of ka9q-radio allows auto_rx to monitor the entire available bandwidth of a SDR, and decode all radiosonde signals detected within that bandwidth. It's much more efficient than SpyServer, allowing a RPi4 to monitor the entire available bandwidth (8 MHz) of an Airspy R2!

**ka9q-radio support in auto_rx is not fully tested or documented!** Scanning support has been added as of November 2024, however more work is needed to properly document how to configure auto_rx and ka9q-radio for typical use-cases. 

**There is also no support for ka9q-radio in the Docker builds (yet).** If you want to experiment with this functionality then you will need to run a 'native' build.

**Note: The ka9q-radio repository is changing rapidly, and updates may break compatibility with auto_rx.** 
**The latest known-working commit is: 770f988955a0dfb380b71d4cf58529cc6f824e67**


## Installation
These instructions are based on: https://github.com/ka9q/ka9q-radio/blob/main/docs/INSTALL.md

I've tried to summaries the minimum that was required as follows:

```
sudo apt install avahi-utils build-essential make gcc libairspy-dev libairspyhf-dev libavahi-client-dev libbsd-dev libfftw3-dev libhackrf-dev libiniparser-dev libncurses5-dev libopus-dev librtlsdr-dev libusb-1.0-0-dev libusb-dev portaudio19-dev libasound2-dev uuid-dev rsync time
```

Clone the ka9q-radio repository, and checkout the latest known-working commit:

```console
git clone https://github.com/ka9q/ka9q-radio.git
cd ka9q-radio
git checkout 770f988955a0dfb380b71d4cf58529cc6f824e67
make -f Makefile.linux 
sudo make -f Makefile.linux install
```

### Add your user to the `radio` group
```
sudo usermod -aG radio $(whoami)
```

### FFTW Wisdom file generation
(Reference: [ka9q-radio/docs/FFTW3.md](https://github.com/ka9q/ka9q-radio/blob/main/docs/FFTW3.md))

This needs to be run to ensure the FFT calculations used in ka9q-radio are run as optimally as possible. 

This can take many hours to run, so set the fftwf-wisdom command going and come back in a few hours. Best to run this overnight.

TODO: Add plan entry for Airspy Mini
```
cd /etc/fftw/
# For Airspy R2, run:
sudo time fftwf-wisdom -v -T 1 -o nwisdom rof500000 cob2400 cob1250 cob1202 cob1200
# For Airspy Mini, run:
# TODO!!!!!!!
# For SDRPlay, run:
# TODO!!!!!!
ls -l nwisdom wisdomf 
# check that nwisdom is larger than wisdomf, then...
cp -i nwisdom wisdomf
```


## Config file for Airspy R2
Made a new file: /etc/radio/radiod@airspy-sonde-vk5qi.conf

Containing:
```
[global]
hardware = airspy
mode = fm
status = sonde.local
iface = lo # Using the loopback interface for this application.
ttl = 0        # This needs to be 0 else traffic will 'escape' into your network, potentially causing issues.
data = sonde-pcm.local

[airspy]
device = airspy
description = "Radiosonde RX"
# Need to check what settings below we need.
#serial =
#samprate = 20000000
#converter = 0
#calibrate = 0
#linearity = false
#lna-agc = false
#mixer-agc = false
#lna-gain =
#mixer-gain =
#vga-gain =
#gainstep =
#bias = false
#agc-high-threshold = -10
#agc-low-threshold = -40
#frequency = 149000000
# Frequency should be set ~600 kHz higher than the highest frequency you want to receive.
# For an Airspy R2 running at full sample rate, set this to 407m0 to cover 400-406 MHz.
frequency = 407m0 ; lock to radio sonde band (front end is a downmixer)

[telemetry]
# probably dont need any of this?
freq = "401m50"

[manual-400]
freq = 0
ttl = 0
```

Questions to be answered:
* Is the `[telemetry]` block required? It seems to be starting up a decoder that we probably don't need.
* How to set a fixed sample rate.
* Optimal gain settings and AGC (The inbuilt AGC in ka9q-radio is probably the best option here)
* How to use an Airspy Mini (6 MHz sample rate)


Enabled using:
```
sudo systemctl enable radiod@airspy-sonde-vk5qi
sudo systemctl start radiod@airspy-sonde-vk5qi
```

It should be possible to check if it's running using:
```
control sonde.local
```
It'll probably ask you for a SSRC (channel ID).


# Recommended Configurations
The below sections describe configuration settings that are 'known working'. If you have a mismatch between auto_rx and ka9q-radio settings, then things can break, so we recommend using these instead.

## Airspy R2
### radiosonde_auto_rx - station.cfg
Note - this is just a list of configuration parameters, you will need to find these within station.cfg and update accordingly
```
[sdr]
sdr_type = KA9Q
sdr_quantity = 10
sdr_hostname = sonde.local
sdr_port = 5555

[search_params]
min_freq = 400.05
max_freq = 406.0
```

### ka9q-radio - /etc/radio/radiod@airspy-autorx.conf
```
[global]
hardware = airspy
mode = fm
status = sonde.local
iface = lo
ttl = 0  
data = sonde-pcm.local

[airspy]
device = airspy
description = "auto_rx"
frequency = 407m0 ; lock to radio sonde band (front end is a downmixer)

[telemetry]
freq = "401m50"

[manual-400]
freq = 0
ttl = 0
```

## Airspy Mini
TODO

## SDRPlay
TODO

# Development Notes
Just some notes used while developing this support... disregard.

## IQ Capture

Use convention of ssrc = frequency in hz

### Setting up a channel
```
tune --samprate 48000 --frequency 404m09 --mode iq --ssrc 404090000 --radio sonde.local
```

### Getting IQ

```
pcmcat -s 404090000 sonde-pcm.local
```

e.g. feeding data into RS41 decode chain.
```
pcmcat -s 404090000 sonde-pcm.local | ./iq_dec --bo 16 - 48000 16 2>/dev/null |./fsk_demod --cs16 -b -10000 -u 10000 -s 2 48000 4800 - - | ./rs41mod --ptu2 --json --jsnsubfrm1 --softin -i
```

### Closing a channel

```
tune --samprate 48000 --frequency 0 --mode iq --ssrc 404090000 --radio sonde.local
```
