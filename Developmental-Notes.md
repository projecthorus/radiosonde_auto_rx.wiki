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