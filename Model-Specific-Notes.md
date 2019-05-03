This page provides information for specific radiosonde models. 

## Graw DFM-06 / DFM-09
These sondes are known to drift in frequency throughout their flight. This may cause auto_rx to lose lock on the signal, or sometimes detect a single radiosonde on adjacent 10 kHz channels.

The use of the newer experimental decoders (which have better drift handling ability) may assist with decoding of these sondes.

## Intermet iMet-1 / iMet-4
iMet sondes do not transmit their serial number within their telemetry packets. This makes life somewhat difficult, as we need a unique identifier for the various mapping systems (sondehub.org / APRS / Chasemapper) to be able to distinguish between different radiosondes, and for multiple stations to contribute positions for the same radiosonde.

As a way around this issue, auto_rx generates a unique ID for each received iMet sonde by using: 
- The reported time and telemetry sequence number to calculate the power-on time of the sonde;
- the transmit frequency of the sonde, and
- a user-defined 'station code'.

These three bits of information are concatenated, and a SHA256 hash is calculated. The last 8 characters of the hash are used for the Sondehub ID, and the last 5 for the APRS callsign. The code that calculates the ID is [available here](https://github.com/projecthorus/radiosonde_auto_rx/blob/v1.0.1/auto_rx/autorx/sonde_specific.py#L53).

It is recommended that users who observe iMet sondes and have a good idea of their launch location to edit the `[location] -> station_code` field in their [station.cfg file](https://github.com/projecthorus/radiosonde_auto_rx/blob/v1.0.1/auto_rx/station.cfg.example#L87) to match either the [World Meteorological Organisation](https://oscar.wmo.int/surface//index.html#/search/station) station code, or the ICAO code of the (probably) nearby airport. This code will appear in the sonde comment field on sondehub.org, so multiple users within range of a launch site can coordinate appropriately.

HOWEVER - If you are likely to receiver sondes other than at a single launch location, it is recommended that the station_code field be left at the default. There have been cases of one iMet sonde showing up on the map with multiple callsigns due to widely spaced stations receiving the same sonde.

