

## Many Spurs Detected, resulting in slow scan times
With high gain settings, or just with strong signals in general, many peaks get detected. This results in auto_rx trying to detect a radiosonde on every one of those peaks, which can take quite some time. The `[advanced]->max_peaks` configuration file option allows limiting of the number of scanned peaks.

There are a few features added to the software to try and mitigate this:
* As the peaks are quantised to 10kHz boundaries, you often end up with a lot of duplicates - these are now removed, reducing the number of frequencies to search.
* The peaks are ordered by signal strength - hopefully the radiosonde is one of the stronger peaks, so will be up the top of the list and be looked at first.
* The 'grey-list' option allows specifying a 'mostly-known' radiosonde frequency which always gets looked at first. 


## 'getrandom() initialization failed' errors
These errors (which may occur when trying to upload telemetry or station position information to Habitat) are usually due to the Raspberry Pi running out of entropy for its random number generator, resulting in SSL connection failures.

There is a good description of what this means in [this Hackaday article](https://hackaday.com/2017/11/02/what-is-entropy-and-how-do-i-get-more-of-it/). The solution appears to be install the 'rng-tools' package, which allows seeding of the system random number generator from the RPi's Broadcom chipset hardware random number generator.

```
$ sudo apt-get install rng-tools
```
If running a Raspberry Pi 2, you may need to edit `/etc/default/rng-tools` and uncomment the `HRNGDEVICE=/dev/hwrng` line.

**Update: As of the latest raspbian release (buster) rng-tools is installed by default, so this should no longer be an issue **