# Using KA9Q-Radio with radiosonde_auto_rx
Last updated: 2024-11-03

[ka9q-radio](https://github.com/ka9q/ka9q-radio) is a very high performance multi-channel SDR server and demodulator, written by Phil Karn, KA9Q. Use of ka9q-radio allows auto_rx to monitor the entire available bandwidth of a SDR, and decode all radiosonde signals detected within that bandwidth. It's much more efficient than SpyServer, allowing a RPi4 to monitor the entire available bandwidth (8 MHz) of an Airspy R2!

**ka9q-radio support in auto_rx is not fully tested or documented!** Scanning support has been added as of November 2024, however more work is needed to properly document how to configure auto_rx and ka9q-radio for typical use-cases. 

**There is also no support for ka9q-radio in the Docker builds (yet).** If you want to experiment with this functionality then you will need to run a 'native' build.

**Note: The ka9q-radio repository is changing rapidly, and updates may break compatibility with auto_rx.** 
**The latest known-working commit is: 770f988955a0dfb380b71d4cf58529cc6f824e67**

**Note: These instructions assume you already have some familiarity with configuring radiosonde_auto_rx. We recommend you start off with a basic single-RTLSDR setup as per the [regular guide](https://github.com/projecthorus/radiosonde_auto_rx/wiki) before trying this.**

## Installation of ka9q-radio
These instructions are based on: https://github.com/ka9q/ka9q-radio/blob/main/docs/INSTALL.md

I've tried to summarise the minimum that was required as follows:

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

```
cd /etc/fftw/
# For Airspy R2, run:
time sudo fftwf-wisdom -v -T 1 -o nwisdom rof500000 cob2400 cob1250 cob1202 cob1200
# For Airspy Mini, run:
time sudo fftwf-wisdom -v -T 1 -o nwisdom rof300000 cob2400 cob1250 cob1202 cob1200
# For SDRPlay, run:
# TODO!!!!!!
# Then, run:
ls -l nwisdom wisdomf 
# check that nwisdom is larger than wisdomf, then...
cp -i nwisdom wisdomf
```

## Configuration
Refer the sections below for configuration settings for a range of known-working setups.

### Airspy R2

**ka9q-radio - /etc/radio/radiod@airspy-autorx.conf**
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
# The airspy frequency must be set at least 600 kHz above the highest frequency we wish to observe.
# Since the Airspy R2 can easily cover 8 MHz, we can just set this to 407 MHz to cover the 400-406 MHz
# radiosonde band.
frequency = 407m0

[telemetry]
freq = "401m50"

[manual-400]
freq = 0
ttl = 0
```

**radiosonde_auto_rx - station.cfg**
Note - this is just a list of configuration parameters, you will need to find these within your station.cfg and update accordingly
```
[sdr]
sdr_type = KA9Q
sdr_quantity = 10
sdr_hostname = sonde.local
# Note - port is unused here.
sdr_port = 5555

[search_params]
# NOTE: These frequencies must not exceed the available range of the KA9Q server's SDR, otherwise odd behaviour may occur.
# With an Airspy R2 we can safely cover the entire radiosonde band.
min_freq = 400.05
max_freq = 406.0
```

Enable using:
```
sudo systemctl enable radiod@airspy-autorx
sudo systemctl start radiod@airspy-autorx
```

### Airspy Mini
An Airspy Mini can provide approximately 5 MHz of usable receive bandwidth, and with KA9Q is operated in 'real' mode at 12 MHz. 

As with the Airspy R2, we need to set the frequency in the ka9q-radio configuration to ~600 kHz above the highest frequency of interest. E.g. to observe 400-405 MHz, set the frequency to 405.6 MHz. 

**ka9q-radio - /etc/radio/radiod@airspymini-autorx.conf**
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
# The airspy frequency must be set at least 600 kHz above the highest frequency we wish to observe.
# As the Airspy Mini can only observe ~5 MHz of spectrum at once, we can set this to either
# 405.6 MHz (405m6, to cover 400-405 MHz) or 406.6 MHz (406m6, to cover 401-405 MHz) depending on where sondes are prevalent in your local area.
frequency = 405m6

[telemetry]
freq = "401m50"

[manual-400]
freq = 0
ttl = 0
```

**radiosonde_auto_rx - station.cfg**
Note - this is just a list of configuration parameters, you will need to find these within your station.cfg and update accordingly
```
[sdr]
sdr_type = KA9Q
sdr_quantity = 10
sdr_hostname = sonde.local
# Note - port is unused here.
sdr_port = 5555

[search_params]
# NOTE: These frequencies must not exceed the available range of the KA9Q server's SDR, otherwise odd behaviour may occur.
# With an Airspy Mini we can only cover 5 MHz, so we need to ensure the min/max range matches what we have set in the KA9Q config.
min_freq = 400.05
max_freq = 405.0
```

Enable using:
```
sudo systemctl enable radiod@airspymini-autorx
sudo systemctl start radiod@airspymini-autorx
```

### SDRPlay

The SDRPlay implementation uses Franco Venturi's [fork](https://github.com/fventuri/ka9q-radio/tree/sdrplay) of KA9Q-Radio. This has been tested on a Pi 5 with an RSP1B. Note that SDRPlay support is not present in the main KA9Q-Radio repository, and will likely never be due to the closed-source driver.

**ka9q-radio - /etc/radio/radiod@sdrplay-autorx.conf**

```
[global]
status = sonde.local
hardware = sdrplay
mode = iq
#iface = lo
ttl = 0
verbose = 1
fft-threads = 4
data = sonde-pcm.local

[sdrplay]
device = sdrplay
description = RSP1B
samprate = 10000000
# LNA Gain reduction
# See SDRplay API docs or ka9q-radio sdrplay.c for LNA attenuator values
rf-gr = 0

# Min value 20, gain lowers as value increases
# Use this OR if-agc 
#if-att = 20

# Set this to 1 to enable IF AGC (preferred)
# Use this OR if-att
if-agc = 1
if-agc-rate = 0
if-agc-setpoint-dbfs = -10
if-agc-attack-ms = 10
if-agc-decay-ms = 500
if-agc-decay-delay-ms = 200
if-agc-decay-threshold-db = 5

# Frequency in Hz
# 402.44MHz chosen to place intermod product from 28.8MHz USB clock above 406MHz
frequency = 402440000
```

Enable using:
```
sudo systemctl enable radiod@sdrplay-autorx
sudo systemctl start radiod@sdrplay-autorx
```

## Testing ka9q-radio
It should be possible to check ka9q-radio is running using:
```
control sonde.local
```
It'll probably ask you for a SSRC (channel ID).
(Is this the best way? It would be good to just see some IF stats?)

ka9q-radio may also suggest that you run certain optimizations for the FFT library depending on sample rates that are unique to your configuration. Check the logs using journalctl and follow any `fftw` instructions mentioned.
```
journalctl -f -n 100 -u radiod@{your instance}
```


## Final Setup
You should now be able to startup radiosonde_auto_rx as normal (either using systemd or docker).


Note that if you are using docker, some lines (the dbus and ahavi lines) need to be added to the docker start command:
```
docker run \
  -d \
  --name radiosonde_auto_rx \
  --restart="always" \
  --device=/dev/bus/usb \
  --network=host \
  -v ~/radiosonde_auto_rx/station.cfg:/opt/auto_rx/station.cfg:ro \
  -v ~/radiosonde_auto_rx/log/:/opt/auto_rx/log/ \
  -v /var/run/dbus:/var/run/dbus \
  -v /var/run/avahi-daemon/socket:/var/run/avahi-daemon/socket \
  ghcr.io/projecthorus/radiosonde_auto_rx:testing
```

## Development Notes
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
