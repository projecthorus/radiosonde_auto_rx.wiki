Two types of log files are created in `auto_rx/log`:
 * 'System' Log files, which log things like scan results and errors. By default these are not written, but can be enabled using the --systemlog command-line argument. If enabled, these are written to `log/<timestamp>_system.log`, where the timestamp is set based on when auto_rx.py was started.
 * 'Sonde' Log files, which log radiosonde telemetry on a per-sonde basis. These are written to `<timestamp>_<serial>_<sondetype>_<frequency>_sonde.log`, where timestamp is the first time the sonde with a given serial number was heard. These are in a simple CSV format, with fields: `<datetime>,<serial>,<frame_no>,<lat>,<lon>,<alt>,<temp>,<sonde_type>,<freq>`

If running auto_rx via systemd, then all log messages are also written to /var/log/syslog, which is automatically rotated to save disk space. The auto_rx specific messages can be extracted from this log file using:
```
$ cat /var/log/syslog | grep auto_rx
```

## Log File to KML
Within `auto_rx/utils/` is the `log_to_kml.py` script, which can be used to process the sonde log files and convert them to KML.

This script requires the 'fastkml' and 'shapely' libraries, which can be installed using
```
$ sudo pip install fastkml shapely
```

Usage of this utility is as follows:
```
usage: log_to_kml.py [-h] [-i INPUT] [-o OUTPUT] [--clamp] [--noextrude]

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Path to log file. May include wildcards, though the
                        path must be wrapped in quotes.
                        Default=../log/*_sonde.log
  -o OUTPUT, --output OUTPUT
                        KML output file name. Default=sondes.kml
  --clamp               Clamp tracks to ground instead of showing absolute
                        altitudes.
  --noextrude           Disable Extrusions for absolute flight paths.
  --lastonly            Only plot last-seen sonde positions, not the flight
                        paths.
```
For example, to process a single log file, you would call:
```
$ python log_to_kml.py -i ../log/path_to_log_file_sonde.log -o output.kml
```

You can use wildcards in the input file argument, (i.e. `../log/*_sondes.log`), however these must be wrapped in quotes, else bash will auto-expand the wildcard into a list. For example:
```
$ python log_to_kml.py -i "../log/*_sonde.log" -o output.kml
```

## Producing Soundings ('SkewT' Plots)
A Python script is available in the auto_rx/utils directory to produce SkewT plots from auto_rx sonde log files. Refer to the script header for more information: https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/utils/plot_sonde_log.py