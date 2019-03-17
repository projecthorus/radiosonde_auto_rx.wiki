## 'getrandom() initialization failed' errors
These errors (which may occur when trying to upload telemetry or station position information to Habitat) are usually due to the Raspberry Pi running out of entropy for its random number generator, resulting in SSL connection failures.

There is a good description of what this means in [this Hackaday article](https://hackaday.com/2017/11/02/what-is-entropy-and-how-do-i-get-more-of-it/). The solution appears to be install the 'rng-tools' package, which allows seeding of the system random number generator from the RPi's Broadcom chipset hardware random number generator.

```
$ sudo apt-get install rng-tools
```
If running a Raspberry Pi 2, you may need to edit `/etc/default/rng-tools` and uncomment the `HRNGDEVICE=/dev/hwrng` line.

## Many Spurs Detected, resulting in slow scan times
With high gain settings, or just with strong signals in general, many peaks get detected. This results in auto_rx trying to detect a radiosonde on every one of those peaks, which can take quite some time. The `[advanced]->max_peaks` configuration file option allows limiting of the number of scanned peaks.

There are a few features added to the software to try and mitigate this:
* As the peaks are quantised to 10kHz boundaries, you often end up with a lot of duplicates - these are now removed, reducing the number of frequencies to search.
* The peaks are ordered by signal strength - hopefully the radiosonde is one of the stronger peaks, so will be up the top of the list and be looked at first.
* The 'grey-list' option allows specifying a 'mostly-known' radiosonde frequency which always gets looked at first. 

## Potentially Poor FSK Demodulator Performance
The upstream RS92/RS41 demodulation utilities all require FM-demodulated audio input. This means there are possibly some losses incurred, and issues resulting from off-frequency demodulation, dc-biased output signals, etc...
 
We're currently looking into inserting an 'optimal' FSK demodulator (from the [codec2-dev](https://svn.code.sf.net/p/freetel/code/codec2-dev/) repository) in the receive chain to hopefully improve performance by a few dB.

**Update 2019-03:** After optimisation of the existing demodulators, it has been found that the current demodulation chains are performing fairly well, however they are not very tolerant of frequency offsets (cause by bad PPM or radiosonde signal drift). Updating to fsk_demod will allow radiosondes to be decoded with larger frequency offsets, at the cost of less tolerance to in-band interferers. It is expected that the fsk_demod demodulator will be enabled via a configuration file option.