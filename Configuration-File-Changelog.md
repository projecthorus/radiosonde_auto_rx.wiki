This page attempts to keep a log of additions / changes to the [station.cfg](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example) file, so that users can add/modify the relevant settings instead of having to re-do their configuration from scratch.

## Version 1.9.1
* Added a MQTT Client, with a new settings block included before the Rotator settings:
```
###############
# MQTT CLIENT #
###############
# Connect to a MQTT Broker and publish all received radiosonde telemetry
[mqtt]
mqtt_enabled = False

# Broker Hostname / Port
mqtt_hostname = localhost
mqtt_port = 1883

# Set to True to enable SSL
mqtt_use_ssl = False

# MQTT Login details
mqtt_username = autorx
mqtt_password = autorx

# MQTT Topic Prefix
# Radiosonde telemetry will be published to the topics sonde/<serial>
# e.g. sonde/X1234567
# The prefix can be changed below
mqtt_topic_prefix = sonde/
```

* Added a new notification system using the [Apprise](https://appriseit.com/) library, allowing sending of notifications to a [very wide range](https://appriseit.com/services/) of services.

```
#########################
# APPRISE NOTIFICATIONS #
#########################
# Send notifications to various services using the Apprise library
# This is mostly a copy of the email notification functionality, and may
# completely replace it in the future.
[apprise]
apprise_enabled = False

# Apprise notification URLs
# This is where you define the "Universal Notification URLs" to notify
# URLS are provided as a list, and multiple URLs can be provided.
# Each URL must be wrapped in double quotes (" ") , and all must be on the same line.
# Refer to the apprise documentation for information on these URLs:
# - https://appriseit.com/getting-started/universal-syntax/#the-blueprint
# - https://appriseit.com/services/
# The Apprise URL builder is very helpful at guiding you through generating a suitable URL.
# - https://appriseit.com/url-builder/
# Note that not all services have been tested to work with our notification format!

apprise_urls = []

# Some examples:
# Single notification destination:
#   apprise_urls = ["tgram://bot_token/chat_id"]
# Multiple destinations
#   apprise_urls = ["tgram://bot_token/chat_id","discord://your_bot_name@discord_webhook_id/discord_webhook_token/"]
# Sending an email (using gmail as an example):
#   apprise_urls = "mailto://yourusername:yourapppassword@gmail.com/destination@myemail.net?format=text"
#   NOTE: Refer to the Apprise email service details ( https://appriseit.com/services/email/ )
#   The URL needs ?format=text on the end for email formatting to work correctly.

# Send a notification for each new radiosonde observed.
launch_notifications = True

# Send notifications when a radiosonde is detected descending near your station location
landing_notifications = True

# Send a notification when an encrypted radiosonde is detected.
encrypted_sonde_notifications = True

# Range threshold for Landing notifications (km from your station location)
landing_range_threshold = 30

# Altitude threshold for Landing Notifications (metres)
# Notifications will only occur for sondes which have been observed descending (>2m/s descent rate) below this altitude
# for at least 10 observations
landing_altitude_threshold = 1000

# Enable sending critical error notifications (one that cause auto_rx to completely crash out) via email.
# WARNING: If an error is persistent and you are running as a systemd service, this could result
# in many notifications being sent!
error_notifications = False

# Custom subject field. The following fields can be included:
# <freq> - Sonde Frequency, i.e. 401.520 MHz
# <type> - Sonde Type (RS94/RS41)
# <id> - Sonde Serial Number (i.e. M1234567)
subject = <type> Sonde launch detected on <freq>: <id>

# Custom nearby landing subject field. The following fields can be included:
# <freq> - Sonde Frequency, i.e. 401.520 MHz
# <type> - Sonde Type (RS94/RS41)
# <id> - Sonde Serial Number (i.e. M1234567)
nearby_landing_subject = Nearby Radiosonde Landing Detected - <id>
```

## Version 1.9.0
* Added a `exclude_types` option in the 'Demodulator / Decoder Tweaks' section, defaulted to `["IMET1AB","C34C50"]`. The C34C50 entry may be removed if false positives of this sonde type can be reduced.

```
# Exclude Specific Radiosonde types from detection:
# Allows excluding particular radiosonde types from the detection stage.
# Only modify this if you know what you're doing!
# Valid type names that can be used in this list are:
# DFM9,RS41,RS92,LMS6,IMET5,MK2LMS,M10,MEISEI,RD94RD41,MRZ,MTS01,CF6GTH,C34C50,WXR301,WXRPN9,IMET1AB,IMETafsk,IMET1RS,IMET4
# Note that 'DFM9' covers all DFM sondes, and 'M10' covers M10 and M20 sondes.
# Each entry must be wrapped in double-quotes (e.g. "C34C50")
exclude_types = ["IMET1AB","C34C50"]
```

* Change the default `decoder_spacing_limit` value in [station.cfg.example.network](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example.network#L553) to 7500 Hz, to try and avoid M20 decoders being started on both M20 signal spectral peaks, which just so happen to be 5 kHz apart. We recommend that all stations using a network decoder (e.g. ka9q-radio) change this parameter to avoid duplicate decoders starting up.

* Removed configuration file options relating to the legacy 'OziMux' output, which has long since been replaced by the 'Payload Summary' format.


## Version 1.8.2
* Added a `close_on_encrypted` option in the 'Demodulator / Decoder Tweaks' section, defaulted to `True`. If set to `False`, decoders will continue to receive encrypted radiosondes, though no data will be uploaded to sondehub or anywhere else.
* Added a `max_async_scan_workers` setting in the 'Advanced' section, defaulted to 4. This applies only to stations using ka9q-radio, and sets how many concurrent detection tasks to run.
* Added `enable_realtime_filter` (defaults to `True`) and `max_velocity` (defaults to 300 m/s) settings in the 'Position Filtering' section, which controls settings for a DFM position filtering. These defaults should be sufficient to help filter out corrupted DFM17 positions.


## Version 1.8.0
* Added an `azimuth_only` option in the `[rotator]` section, defaulted to `False`. If set to `True`, all elevation data will be clamped to 0 before commanding a rotator. Hopefully useful for azimuth-only rotators.
* Added the `ozi_host` and `payload_summary_host` options in the `[oziplotter]` section, defaulting to `<broadcast>`. These allow directing the UDP payload summary and ozimux packets to a specific host, if required by a particular network configuration.

## Version 1.7.1
* Added `save_cal_data` option in `[logging]` section, defaulted to `False`. If set to `True`, this enables saving out Vaisala RS41 ['subframe'](https://github.com/bazjo/RS41_Decoding/tree/master/RS41-SGP#subframe) (calibration) data to the log directory, as a binary file. Currently we don't make use of this within auto_rx, but it may be useful for those interested in looking into RS41 calibration parameters, or figuring out what mainboard version is in use.

## Version 1.7.0
* Added `wideband_sondes` option in `[advanced]` section. This is intended for situations where an auto_rx user is expecting to only see 'wideband' radiosondes, such as the Weathex WxR-301D, and the wideband version of the iMet-1/4 radiosondes. The following behavioural changes occur when enabling this:
  * Detection is performed with a 64 kHz detection bandwidth instead of the usual 20 kHz. This should assist in detecting wideband iMet-1/4 and Weathex WxR-301D radiosondes, however the scanners peak detection algorithm will likely have some issues. I recommend adding always_scan frequencies for your known launch sites. **This will degrade detection performance of other radiosonde types - be warned!**
  * iMet-1/4 radiosondes will be decoded using a 96 kHz sample rate instead of the usual 48 kHz. Narrowband iMet sondes may still be decoded with this setting, but I expect receive performance to be degraded. 

## Version 1.6.2

* Added encrypted_sonde_notifications option in `[email]` section, defaulting to True if not present.
```
# Send e-mails when an encrypted radiosonde is detected.
encrypted_sonde_notifications = True
```

## Version 1.6.0
* Added Network-SDR Connection Options in `[sdr]` section. Refer the [example networked configuration](https://github.com/projecthorus/radiosonde_auto_rx/blob/testing/auto_rx/station.cfg.example.network#L16) for details.

* Added to `[search_params]` section:
```
# always_decode - Always-running decoders. Only possible in a multi-SDR (or network-based SDR) system.
# List must be in the form: [[401.5,"RS41"], [402.5,"DFM"], [400.5,"M10"], [400.5,"IMET"]]
# Valid sonde types: RS41, RS92, DFM, M10, M20, IMET, IMET5, MK2LMS, LMS6, MEISEI, MRZ, MTS01
always_decode = []
```

* Added to `[logging]` section:
```
# Enable logging of system-level logs to disk. 
# This is the equivalent of starting auto_rx with the --systemlog option, but only takes effect after the config file is read.
# These logs will end up in the log directory.
save_system_log = False

# Enable logging of debug messages. 
# This is the equivalent of starting auto_rx with the -v option, but only takes effect after the config file is read.
# This setting, in combination with save_system_log (above), can help provide detailed information when debugging
# auto_rx operational issues.
enable_debug_logging = False
```

* Added to `[advanced]` section:
```
# Paths to SpyServer client (https://github.com/miweber67/spyserver_client) utilities, for experimental SpyServer Client support
# At the moment we assume these are in the auto_rx directory.
ss_iq_path = ./ss_iq
ss_power_path = ./ss_power
```

## Version 1.5.5
* It is highly recommended that users modify their `aprs_custom_comment` setting to include the 'uncompressed' radiosonde serial number. This involves adding `ser=<id>` into the comment string. I recommend using the following:
```
aprs_custom_comment = Clb=<vel_v> t=<temp> h=<humidity> p=<pressure> <freq> Type=<type> ser=<id> Radiosonde
```

* Added an option for an experimental LMS6-1680 decode chain, in the Demodulator / Decoder Tweaks section:
```
# LMS6-1680 Decoder options:
# False = Less CPU, possibly worse weak-signal performance.
# True = Higher CPU (Pushing a RPi 3 to its limits), possibly better weak-signal performance.
lms6-1680_experimental = False
```

* Remove `aprs_position_report` option from configuration file. By common convention radiosonde positions are uploaded as APRS objects, not as position reports, and using both can cause issues. 

## Version 1.5.4
* Added to [debugging] section (defaults to disabled if not present):
```
# Save raw hexadecimal radiosonde frame data. This is useful to provide data for telemetry analysis.
# Raw hex data is saved to the logging directory with a filename of format YYYYMMDD-HHMMSS_<type>_<freq>.raw
# Saving raw data is currently only supported for: RS41, LMS6-1680, LMS6-400, M10, M20, IMET-4
save_raw_hex = False
```

## Version 1.5.2
* Removed some Habitat-specific settings, as Habitat uploading is now deprecated.
* Re-named the frequency lists:
  * `whitelist` -> `only_scan`
  * `greylist` -> `always_scan`
  * `blacklist` -> `never_scan`
* Added a new entry to the [web] section:
```
# Enable control over the scanner, and starting/stopping decoders from the web interface.
# A password must also be set (below).
# USERS ENABLE THIS AT THEIR OWN RISK!!
web_control = False

# Password for controls on the web interface. The main interface will still be publicly available.
# Note that as the web interface is HTTP-only, this password will be sent over the internet in the clear,
# so don't re-use passwords!
web_password = none
```

## Version 1.5.1
* Added a new entry to the [sondehub] section:
```
# An optional contact e-mail address.
# This e-mail address will *only* be available to the Sondehub admins, and will *only*
# be used to contact you if there is an obvious issue with your station.
# We recommend that you join the radiosonde_auto_rx mailing list to receive updates:
# https://groups.google.com/forum/#!forum/radiosonde_auto_rx
sondehub_contact_email = none@none.com
```
* Added a new entry to the [filtering] section:
```
# Reported Time Threshold
# Discard positions if the sonde's reported time is more than X hours from the system time.
# This helps catch glitches around 00Z UTC from iMet & LMS6 sondes, and bad CRC checks from
# DFM sondes.
sonde_time_threshold = 3
```


## Version 1.5.0
* Added a new [sondehub] section, for the SondeHub v2 Uploader
```
[sondehub]

# Enable uploading to Sondehub v2 - please leave this enabled!
sondehub_enabled = True

# How often to push data to the SondeHub Database. (seconds)
# All received positions are cached and uploaded every X seconds. 
# Uploads are gzip compressed, so don't require much data transfer.
sondehub_upload_rate = 15
```
* In [web] section, added `kml_refresh_rate` setting, which adjusts how often the live-KML data (http://localhost:5000/rs.kml) is updated.
* Added new entries in the Demodulator / Decoder Tweaks area for iMet-54 and MRZ sondes:
```
imet54_experimental = True

# MRZ sondes have not yet been tested with the fsk_demod flowgraph in the wild.
# If someone can confirm that this works, I'll set it to True by default!
mrz_experimental = False
```


## Version 1.4.0
* Added the following new fields in [aprs]
```
# Confirmation of the above setting (custom aprs_object_id)
# Set to True to confirm use of the custom object ID set above.
# Please read the notes above before setting this to True.
aprs_use_custom_object_id = False

# APRS-IS Port Number to upload to.
# When using radiosondy.info:
#   Port 14590 - Packets stay within radiosondy.info. Non-licensed operators can use this.
#   Port 14580 - Packets are forwarded out to the wider APRS-IS network. Only licensed amateur radio operators should use this!!
# For all other APRS-IS servers (licensed amateur radio operators only!), use port 14580.
aprs_port = 14590
```
* Added fields for `aprs_custom_comment` and changed the default setting:
```
# The APRS-IS beacon comment. The following fields can be included:
# <freq> - Sonde Frequency, e.g. 401.520 MHz
# <type> - Sonde Type (e.g. RS41-SG, DFM09, etc....)
# <id> - Sonde Serial Number (i.e. M1234567)
# <vel_v> - Sonde Vertical Velocity (i.e. -5.1m/s)
# <temp> - Sonde reported temperature. If no temp data available, this will report -273 degC. 
# <humidity> - Sonde reported humidity.
# <pressure> - Sonde reported pressure
# <batt> - Battery Voltage (e.g. 3.1V)
# The default comment (below) is compatible with radiosondy.info's parsers, and should only be modified
# if absolutely necessary.
aprs_custom_comment = Clb=<vel_v> t=<temp> h=<humidity> p=<pressure> <freq> Type=<type> Radiosonde
```

* Added into [email]
```
# Send an e-mail for each new radiosonde observed.
launch_notifications = True

# Send e-mails when a radiosonde is detected descending near your station location
landing_notifications = True

# Range threshold for Landing notifications (km)
landing_range_threshold = 30

# Altitude threshold for Landing Notifications (metres)
# Notifications will only occur for sondes which have been observed descending (>2m/s descent rate) below this altitude
# for at least 10 observations
landing_altitude_threshold = 1000

# Enable sending critical error notifications via email.
# WARNING: If an error is persistent and you are running as a systemd service, this could result
# in many e-mails being sent!
error_notifications = False
```

* Added into [web]
```
# KML refresh rate
kml_refresh_rate = 10
```

## Version 1.3.2
* Modified / Added the following fields to the [filtering](https://github.com/projecthorus/radiosonde_auto_rx/blob/testing/auto_rx/station.cfg.example#L424) section, at the bottom of the config file:
```
max_radius_km = 1000
min_radius_km = 0

# Temporarily block the frequency of sondes which report a position outside of the above limits.
# WARNING: This may cause sondes which sometimes report glitchy positions (RS92, DFM) to be blocked.
# (True or False)
radius_temporary_block = False
```

These settings allow temporarily blocking radiosonde outside or inside a specified radius limit. For example, you may want to focus your station on sondes launching from an airport near, you, in which case you might set:
```
max_radius_km = 300
min_radius_km = 0
radius_temporary_block = True
```

Conversely, you may be interested in only sondes that are far away from you, in which case you might set:
```
max_radius_km = 3000
min_radius_km = 300
radius_temporary_block = True
```


## Version 1.1.3

### [station]
* [Added](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example#L104) GPSD Options
```
# Station Position from GPSD
# If your station is likely to move, then you may wish to have your station position updated from GPSD.
# NOTE: This feature is intended to make life slightly easier when using an auto_rx station in a portable
# capacity, in particular when using a rotator. For the web interface to start up correctly, a lat/lon still
# needs to be entered above.
# For balloon chasing, chasemapper is much better suited: https://github.com/projecthorus/chasemapper
gpsd_enabled = False
gpsd_hostname = localhost
gpsd_port = 2947
```

### [email]
* [Numerous changes](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example#L247) to add support for SSL/TLS. Highly recommend copying out the new email settings block from the latest station.cfg.example and configuring as appropriate.

### [web]
* [Renamed](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example#L332) `web_debug` option to `web_control`. This option enables a few 'hidden' endpoints on the web interface, which will eventually be used to allow manual control over the scan / decode loops. Do not enable this on a web-facing instance of auto_rx!!!

### [advanced]
* Added `lms6-400_experimental` option into the [list of experimental decoders](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example#L410). This is enabled by default as the 400 MHz LMS6 radiosondes are known to drift quite badly, and I've had more success decoding them using the fsk_demod decoder than with a FM Demod.

* Added `ngp_tweak` [option](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/station.cfg.example#L431), which sets a narrower FM demodulator bandwidth when scanning for sondes on the 1680 MHz band. Set this to True if you are only expecting RS92-NGP radiosondes in your area. If you are expecting 1680 MHz LMS6 radiosondes (which use a much wider transmit bandwidth) then set this to False. Note that detection of RS92-NGP sondes may be significantly degraded when this option is set to False.
 

