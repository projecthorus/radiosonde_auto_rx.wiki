This page contains various notes on experimental modifications / additions to radiosonde_auto_rx.


## Compiling CSDR on OSX
(I do most of my development on OSX...)

[CSDR](https://github.com/simonyiszk/csdr) provides a much more customisable way of performing filtering and demodulation of off-air signals, and looks to be a good interim solution for improving the performance of auto_rx's decode chains.
Unfortunately the master repo doesn't build on OSX, and the author hasn't merged the relevant PRs which fix the issues (yay....).

Anyway, to build on OSX:
```
$ git clone https://github.com/jancona/csdr
$ cd csdr
$ git checkout osx
```
And build as usual. 

CSDR only seems to find its library if its in /usr/local/lib/, so if `make install` doesn't put things in the right place, copy the build libcsdr.so.0.15 file into there.

## fsk_demod modifications for auto_rx
The fsk modem from [codec2](https://github.com/drowe67/codec2) is used within auto_rx to provide a high performance and well-tested FSK demodulator. However, some default settings in the modem had to be changed to provide better performance with 'bursty' radiosonde telemetry. In particular:
* Change default oversampling (`P`) value to 10 (was 8).
* Change default frequency estimator filtering time constant (`fsk->tc`) to 0.95*(Ndft/Fs)  (was 0.1). This modification allows the frequency estimator to maintain lock over the gaps between packets for bursty modems like the RS41 and M10. With the default setting of 0.1, the estimator does not lock on to the FSK tones quickly enough, and packets are lost.

The modem has been forked off from the codec2 repository as of 2020-06. Updates that bring performance improvements will be brought into this repository after testing.