## Purpose
This page describes our approach to testing the performance of the different radiosonde detection and decoding signal processing chains. Thanks to [David Rowe](https://www.rowetel.com/) for assistance with developing this testing strategy.

## Aim
Produce the best performing radiosonde reception software. Decode ALL the radiosondes!

## Testing Strategy
* Get some clean (very high SNR) samples of radiosonde signals - these are our reference samples.
* Add calibrated noise to the reference samples to produce a set of samples with known [Eb/N0](https://en.wikipedia.org/wiki/Eb/N0) (SNR-per-bit).
* Run the set of samples through a range of demodulation options, and determine the settings which produce the best performance.

### Ideal Performance
A plot of the [Bit-Error-Rate](https://en.wikipedia.org/wiki/Bit_error_rate) vs Eb/No performance of an ideal FSK demodulator can be found on page 16 of [this presentation](http://www.atlantarf.com/FSK_Modulation.php). In the world of radiosonde decoding, we care more about reception of complete packets, so instead of using BER as a metric, we will use PER - the Packet Error Rate. For small BERs and large packet sizes, we can relate BER to PER using the approximation: PER = BER*N, where N is the number of bits in the packet.

As an example, to receive a RS41 packet, we need to receive a header (64 bits) and a frame (320 bytes), for a total of 2624 bits. If we aim for a PER of 1e-3 (we lose one packet out of every 1000), we find we need a BER of around 3e-7. Consulting the BER vs Eb/N0 plot, we find that we need a Eb/No of about 14.5dB to achieve this. However, if we lose just another 2dB of Eb/N0, we now have a BER of ~5e-5, and hence a PER of 12%! Decode performance clearly degrades fairly quickly... Some of this can be clawed back by making use of any forward error correction that may be present, for example the RS41 uses a [Reed-Solomon](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction) (255,231) code, which provides some coding gain.

All of this analysis is for an *ideal* demodulator. In practice, our demodulators will have a certain amount of implementation loss - our aim in this project is to make that implementation loss as small as possible.

## Notes on Performance
A collection of notes on performance changes is being maintained in the auto_rx/test/notes/ directory, available here: https://github.com/projecthorus/radiosonde_auto_rx/tree/master/auto_rx/test/notes

## Production of Samples for Unit Testing
auto_rx uses a combination of IQ and FM-demodulated input, depending on what task it is performing. To produce files for unit testing, we need to convert our set of [radiosonde signal samples](https://rfhead.net/sondes/sonde_samples.tar.gz) into the appropriate format to emulate the output from rtl_fm (which is operated in either IQ output, or FM output mode). The radiosonde signal samples are (mostly) 96 kHz floating-point (c8) IQ, centred over the sonde signal. The exception is the LMS6-1680 sample, which is at a 500 kHz sample rate.

### Detection Stage
Currently auto_rx will perform detection using FM demodulated audio, at a 22 kHz FM filter bandwidth / sample rate. 
To convert one of the 96 kHz IQ samples, we need to use Viproz's [fork of rtl_sdr](https://github.com/Viproz/rtl-sdr/), which can take samples from stdin and process them as if they were from a RTLSDR. rtl_fm uses a 8x oversample rate when performing FM demodulation, so our input sample rate must be 8x the output sample rate, in this case 22 kHz. So, we need a 176 kHz input sample rate. We do this conversion using the tsrc utility, located in the utils directory. We then convert the samples into unsigned 8-bit format to feed into rtl_fm_stdin.
```
$ cat rs41_96k_float.bin | csdr convert_f_s16 | ./tsrc - - 1.8333 | csdr convert_s16_f | csdr shift_addition_cc -0.25000 2>/dev/null | csdr convert_f_u8 | ./rtl_fm_stdin -M fm -f 401000000 -F9 -s 22000  2>/dev/null > output.bin
```