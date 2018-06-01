## Many Spurs Detected, resulting in slow scan times
With high gain settings, or just with strong signals in general, many peaks get detected. This results in auto_rx trying to detect a radiosonde on every one of those peaks, which can take quite some time. The `[advanced]->max_peaks` configuration file option allows limiting of the number of scanned peaks.

There are a few features added to the software to try and mitigate this:
* As the peaks are quantised to 10kHz boundaries, you often end up with a lot of duplicates - these are now removed, reducing the number of frequencies to search.
* The peaks are ordered by signal strength - hopefully the radiosonde is one of the stronger peaks, so will be up the top of the list and be looked at first.
* The 'grey-list' option allows specifying a 'mostly-known' radiosonde frequency which always gets looked at first. 

## Potentially Poor FSK Demodulator Performance
The upstream RS92/RS41 demodulation utilities all require FM-demodulated audio input. This means there are possibly some losses incurred, and issues resulting from off-frequency demodulation, dc-biased output signals, etc...
 
We're currently looking into inserting an 'optimal' FSK demodulator (from the [codec2-dev](https://svn.code.sf.net/p/freetel/code/codec2-dev/) repository) in the receive chain to hopefully improve performance by a few dB.