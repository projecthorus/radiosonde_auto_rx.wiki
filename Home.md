# Automatic Radiosonde Receiver Utilities

This fork of [rs1279's RS](https://github.com/rs1729/RS) codebase provides a set of utilities ('auto_rx') to allow automatic reception and uploading of [Radiosonde](https://en.wikipedia.org/wiki/Radiosonde) positions to multiple services, including:
* The [Habitat High-Altitude Balloon Tracker](https://tracker.habhub.org)
  * **Please note the HabHub Tracker now filters out radiosondes by default.** To view the radiosondes again, clear the search field at the top-left of the tracker of all text, and press enter. On mobile browsers, you will need to remove the `&q=!RS_*;` argument from the end of the URL.
* APRS-IS (for display on sites such as [aprs.fi](https://aprs.fi)
* [OziPlotter](https://github.com/projecthorus/oziplotter), for mobile radiosonde chasing.

Currently we support the following radiosonde types:
* Vaisala RS92SGP
* Vaisala RS41SGP

Support for other radiosondes may be added as required (send us sondes to test with!)

**This software is under regular development. Please [update regularly](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Performing-Updates) to get bug-fixes and improvements!**

The key changes from the RS master codebase are:
* Addition of the auto_rx directory, containing the auto_rx automatic reception software
* Modifications to the rs92 and rs41 decoders, to provide telemetry output in JSON format.

Improvements from the upstream RS codebase will be merged into this codebase when/where appropriate.

Please consider joining the Google Group to receive updates on new software features:
https://groups.google.com/forum/#!forum/radiosonde_auto_rx

## Latest Updates
* 2018-03-07 - Radiosonde callsigns uploaded to Habitat are now pre-pended with 'RS_' to make filtering out radiosonde on tracker.habhub.org easier. **Please note the HabHub Tracker now filters out radiosondes by default.** To view the radiosondes again, clear the search field at the top-left of the tracker of all text, and press enter. On mobile browsers, you will need to remove the `&q=!RS_*;` argument from the end of the URL.
* 2018-03-18 - Added filtering of Payload IDs which do not match the expected Vaisala Serial Number format (http://vaisala.com/sites/default/files/documents/Vaisala Radiosonde RS41 Serial Number.pdf).
* **2018-04-17** - Changed all HTTP GET/POST code over to use the [requests](http://docs.python-requests.org/en/master/) library. **Note that you will need to install this library using `sudo apt-get install python-requests` before restarting auto_rx.** (Re-pushed this on 2018-14-17 to fix a few silly bugs)

## 1. General Theory of Operation
This software performs the following steps:
1. Use rtl_power to scan across a user-defined frequency range, and detect peaks in the spectrum.
2. For each detected peak frequency, run the rs_detect utility, which determines if a radiosonde signal is present, and what type it is. This detection is performed using correlation, and will detect a sonde many dB below the threshold where a decode is possible.
3. If a radiosonde signal is found, start demodulating it, and upload data to various internet services.
4. If no peaks are found, or if no packets are heard from the radiosonde in a given amount of time (2 minutes by default), go back to step 1.

By running auto_rx continuously, not just at known radiosonde launch times, you may see other radiosonde launches (military or otherwise) that would otherwise go un-noticed. Here in Australia, we discovered the Bureau of Meteorology's Ozone sounding schedule this way (which was later confirmed by the Bureau - thanks guys!).

## 2. Hardware Requirements
* Ideally, a standalone single-board computer (Raspberry Pi 2/3, ODroid, etc...) to run the software. Other Linux machines will also work.
* A RTLSDR receiver.
  * A receiver with a TCXO is *mandatory*, and you must make sure the PPM offset value is set correctly ([see here](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Configuration-Settings#important-settings)). The demodulators are quire sensitive to frequency offsets, and the warm-up drift of the non-TCXO RTLSDRs is enough to throw it off. I've had great success with the [RTL-SDR.com 'v3' dongles](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/).
* An antenna suitable for receiving on 400-406 MHz (a basic [1/4 wave monopole](https://m0ukd.com/calculators/quarter-wave-ground-plane-antenna-calculator/) is usually good enough). If you have an 70cm amateur-band antenna, that will probably work fine too.
* For optimal receive performance, a preamplifier and a band-pass filter, like [this one](https://store.uputronics.com/index.php?route=product/product&path=59&product_id=54). You can still achieve pretty good results without one.

## 3. Setup & Configuration
This section is intended to assist with setup under a fresh Raspbian installation. The instructions should be usable on other Debian-based systems. 

For a good guide on setting up a 'headless' (no display) Raspberry Pi 2/3/Zero/ZeroW, [look here](https://hobbytronics.com.pk/raspberry-pi-stretch-headless-setup/).

### 3.1. Software Dependencies
Install the required dependencies using:
```
$ sudo apt-get install python-numpy python-crcmod python-requests python-dateutil sox git build-essential cmake usbutils libusb-1.0-0-dev
```

### 3.2. RTL-SDR from source
As we may we wish to use the bias-tee option in the newer v3 RTLSDRs, we need a fairly recent version of the rtl-sdr software. Recent ubuntu distributions provide this support in the rtl-sdr package (package version 0.5.3-12 or newer), however at the time of writing (2018-05-29), Raspbian *does not*.

If your package manager's version of rtl-sdr *does not* provide bias-tee support (no -T option), then you will need to compile from source:
```
$ git clone https://github.com/osmocom/rtl-sdr.git
$ cd rtl-sdr
$ mkdir build
$ cd build
$ cmake -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON ../
$ sudo make install
$ sudo ldconfig
```
IMPORTANT NOTE: Make sure to remove any installations of rtl-sdr already on your system before compiling/installing from source. (i.e. `sudo apt-get remove rtl-sdr librtlsdr0 librtlsdr-dev`

### 3.2.1 RTL-DVB Kernel Module Blacklisting
Because the kernel rtl_dvb driver (yes, these SDRs *can* be used to watch TV after all) will inhibit our intended use, we need to blacklist a few kernel modules.

If you installed rtl-sdr from source as above, then a blacklist file should have already been installed, otherwise create a new module blacklist file using:
```
$ sudo nano /etc/modprobe.d/rtlsdr-blacklist.conf
```
and add the lines:
```
blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830
```
Save the file (Ctrl+x, y), and reboot the Raspberry Pi.

At this point it is worth checking that you can communicate with your RTLSDR, which can be achieved by running the `rtl_test` utility and checking for error messages in the output.

### 3.3. Cloning & Configuring the Radiosonde Auto RX Repository
From your home directory, run:
```
$ git clone https://github.com/projecthorus/radiosonde_auto_rx.git
$ cd radiosonde_auto_rx/auto_rx
$ ./build.sh
$ cp station.cfg.example station.cfg
```
It is normal for a few warnings to appear when running build.sh.

Edit station.cfg (i.e. `nano station.cfg`) and modify the settings as required. For detailed information on configuration settings, please read through the [Configuration Settings](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Configuration-Settings) page.

### 3.4. Initial Testing
To check everything is operational, start up the automatic receiver script using:
```
(from within radiosonde_auto_rx/auto_rx)
$ python auto_rx.py
```
Depending on how you have configured the software, you should see output similar to the following:
```
2017-12-17 17:13:35,078 INFO:Habitat Listener: Listener information uploaded.
2017-12-17 17:13:35,094 INFO:Running frequency scan.
< Lots of rtl_power debug output here >
2017-12-17 17:13:55,188 INFO:Peaks found at (MHz): [ 404.53  405.5   404.47]
2017-12-17 17:13:55,188 INFO:Attempting sonde detection on 404.530 MHz
sample: 384003
8s = 384000 samples
found: NO
2017-12-17 17:14:05,202 INFO:Attempting sonde detection on 405.500 MHz
sample: 384008
8s = 384000 samples
found: NO
```
This indicates that the software is successfully scanning for radiosondes. The rest of the functionality can only be tested with a signal from a radiosonde. These are launched at around 11:15Z and 23:15Z at most major airports around the world. 

When a sonde is found, the following output will be seen:
```
2017-12-17 17:18:55,258 INFO:Attempting sonde detection on 405.500 MHz
sample: 10755
8s = 384000 samples
found: RS41 (2017-11-17 06:48Z)
2017-12-17 17:18:57,749 INFO:Detected a RS41!
2017-12-17 17:18:57,749 INFO:Starting decoding of RS41 on 405.500 MHz
2017-12-17 17:18:58,594 INFO:Habitat Listener: Listener information uploaded.
2017-12-17 17:18:58,594 INFO:Started Internet Push thread.
2017-12-17 17:18:58,594 INFO:Started OziPlotter Push thread.
sample_rate: 48000
bits       : 8
channels   : 1
samples/bit: 10.00
2017-12-17 17:19:01,471 INFO:TELEMETRY: 00000000,10,1980-01-06T06:49:17.010Z,0.00000,0.00000,0.0,True
2017-12-17 17:19:02,300 INFO:Data pushed to APRS-IS: ;VK5QI-12 *111111z0000.00S/00000.00EO000/000/A=000000 Radiosonde Auto-RX 405.500 MHz
2017-12-17 17:19:03,120 INFO:Telemetry uploaded to Habitat: $$YPADSONDE,10,06:49:17,0.00000,0.00000,0,0.0,0.0,0.0*7308
```
(Note that the above sonde has no GPS lock, hence the all-zero position reports.)

To shut-down the automatic reception script, hit Ctrl-C a few times, the various threads will eventually close. If you have troubles, run `killall python` and `killall rtl_fm`.

When a Radiosonde is successfully detected, a log-file will be written to the auto_rx/log/ directory, containing the telemetry for that flight. 

### 3.5. Automatic / Continuous Operation

#### 3.5.1. Option #1 - Operation as a systemd Service (RECOMMENDED) 
auto_rx can be operated in a 'continuous' mode, running as a systemd service.

To set this up, the auto_rx.service file (located in radiosonde_auto_rx/auto_rx) must be edited to include your username, and the path to this directory.

```
$ sudo cp auto_rx.service /etc/systemd/system/
$ sudo nano /etc/systemd/system/auto_rx.service
```

If you are not running auto_rx as the 'pi' user, you will need to edit the auto_rx.service file and modify
the `ExecStart`, `WorkingDirectory` and `User` fields. Otherwise, leave all settings at their defaults:

```
[Unit]
Description=auto_rx
After=syslog.target

[Service]
ExecStart=/usr/bin/python /home/pi/radiosonde_auto_rx/auto_rx/auto_rx.py -t 0
Restart=always
RestartSec=3
WorkingDirectory=/home/pi/radiosonde_auto_rx/auto_rx/
User=pi

[Install]
WantedBy=multi-user.target
```

Once/if edited, install and start the service using:
```
$ sudo systemctl enable auto_rx.service
$ sudo systemctl start auto_rx.service
```

The log output can be viewed buy running:
```
$ sudo journalctl -u auto_rx.service -f -n
```

To stop the service, simply run:
```
$ sudo systemctl stop auto_rx.service
```

#### 3.5.2. Option #2 - Operation via Crontab (Backup option if systemd not available)
As radiosonde launch times are quite predictable, auto_rx.py can be started around launch-time using a [crontab](https://help.ubuntu.com/community/CronHowto) entry.

Note that when a process runs within cron, it doesn't have access to the user's $PATH environment variable, and hence utilities like rtl_power and rtl_fm will not be found. This can be fixed by declaring the PATH environment variable within the crontab.
An example crontab is below:

```
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/games:/usr/games`
15 11 * * * /home/<your_username>/radiosonde_auto_rx/auto_rx/auto_rx.sh
15 23 * * * /home/<your_username>/radiosonde_auto_rx/auto_rx/auto_rx.sh
```

You will also need to edit line 11 of `auto_rx.sh` to have the script change into the correct directory.
