This page describes the configuration settings within [station.cfg.example](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example), which must be copied to `station.cfg` and edited prior to first run of the auto_rx.py script. The comments within `station.cfg` are fairly self-explanatory, but this page provides further expansion on a few of the settings.

## Important Settings
These settings should be adjusted prior to first-run:

* [search_params] -> max_freq & min_freq - The upper and lower search bounds, in MHz. Set this to your local radiosonde band.
 * Australia: 400.4 - 404 MHz
 * Europe: 400.4 - 406 MHz
 * Elsewhere: ??? (e-mail us if you know!)

* [rtlsdr] -> rtlsdr_ppm - This sets the frequency error (in parts-per-million - ppm) of your RTLSDR. You can determine the ppm offset via a number of methods, such as [kalibrate-rtl](https://www.rtl-sdr.com/how-to-calibrate-rtl-sdr-using-kalibrate-rtl-on-linux/) (if you have GSM signals nearby) or using [LTE-Cell-Scanner](https://gist.github.com/darksidelemm/b517e6a9b821c50c170f1b9b7d65b824), if you only have LTE around (i.e. Australia).
* [rtlsdr] -> rtlsdr_bias - This will enable the bias-tee found on the ['v3' RTLSDR Dongles](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/), which can be used to power a preamplifier up the coax.
* [rtlsdr] -> rtlsdr_gain - If using a preamplifier, it's recommended to dial back the gain on the RTLSDR unit itself to avoid overload. Use the `rtl_test` utility to find out what gain settings your RTLSDR supports and experiment.

## Uploading to APRS-IS
auto_rx can upload sonde positions into APRS-IS, which are then viewable on sites like [aprs.fi](https://aprs.fi/)
To use APRS-IS you need an amateur radio licence.
This is enabled through the following settings:
* [upload] -> enable_aprs - Set this to `True`
* [aprs] -> aprs_user - Your amateur radio callsign.
* [aprs] -> aprs_pass - Your APRS-IS passcode (a 5-digit number, which you can [generate here](https://apps.magicbug.co.uk/passcode/))
* [aprs] -> aprs_object_id - The 'object name' that the sonde will appears as on APRS-IS. For example, this could be `N0CALL-12` (please don't use this!!). Alternatively, you can use `<id>` which will be replaced by the radiosonde's 8-digit serial number (i.e. `M12345678`)
* [aprs] -> aprs_beacon_comment - What goes in the comment field of the APRS beacon. The following data fields can be included, and will be auto-replaced with the actual data:
 * `<freq>` - The sonde's TX frequency, i.e. 400.500 MHz
 * `<type>` - The model of the radiosonde, i.e. RS92 or RS41
 * `<id>` - The serial number of the radiosonde.
 * `<vel_v>` - The current vertical velocity of the radiosonde (i.e. -5.1 m/s)
 * Example: `<type> Radiosonde <freq> <vel_v>`

