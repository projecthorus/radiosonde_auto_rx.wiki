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