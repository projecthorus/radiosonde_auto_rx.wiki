Proposed format for a common repository of radiosonde telemetry.

Each telemetry datapoint would be uploaded as a JSON object, with the following fields:

### Mandatory Fields
These fields represent the bare minimum amount of data that must be included in an upload.

Field | Type | Description | Allowed Values |  Notes
------|------|-------------|----------------|--------
`software_name` | string | Name of the decoding software | | e.g. 'radiosonde_auto_rx', 'dxlAPRS', 'RS41Tracker'
`software_version` | string | Version of the decoding software | | e.g. '1.4.0', '20210115'
`manufacturer` | string | Radiosonde Manufacturer | 'Vaisala', 'Graw', 'Meteomodem', 'Intermet', 'Lockheed Martin' |
`type` | string | Top-Level Radiosonde Model | 'RS41', 'DFM', 'M10', 'M20', 'iMet', 'LMS6-400', 'LMS6-1680' (Others?) | The high-level radiosonde model, as can be determined just from the transmit modulation and packet format. e.g RS41, RS92, M10, M20, DFM, iMet, LMS6-400, LMS6-1680
`subtype` | string | Radiosonde Sub-type | 'RS41-SG', 'RS41-SGP', 'RS41-SGM' | The 'subtype' of the radiosonde, if one exists. This field is separate from the top-level type as the sub-type may not be transmitted regularly, and may not be known until the sonde has been received for a while. e.g.: RS41-SG, RS41-SGP, RS41-SGM, DFM06, DFM09, DFM09P, DFM17
`serial`  | string | Radiosonde Serial Number. Where possible this should be in the format provided on the radiosonde itself. | | iMet sondes do not provide a serial number, and so auto_rx [generates a serial number](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Model-Specific-Notes#intermet-imet-1--imet-4) based on launch time and transmit frequency. DFM sondes do not regularly transmit their serial number, and so data from these sondes should not be uploaded before the serial number is known.
`frame` | int | Frame Number, ideally unique over the entire flight. | | The overflow point for the frame numbers varies between sonde types. If a radiosonde does not provide a unique enough frame number (e.g. M10, M20, DFM), then use the datetime value, converted to a unix timestamp.
`datetime` | string | Date/Time from the sonde's GPS, provided in `YYYY-MM-DDTHH:MM:SS.SSSZ` format. | | Some sondes (e.g. iMet) do not provide the date portion of the timestamp. In this situation, the date portion should be added on by the receiver. An example of how to handle this problem is [available here](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/autorx/sonde_specific.py#L13). 
`lat` | float | Latitude (decimal degrees) |
`lon` | float | Longitude (decimal degrees) |
`alt` | float | Altitude (metres) | 

### Optional Fields

Field | Type | Description | Default Value | Notes
------|------|-------------|---------------|--------------
`temp` | float | Measured Temperature (deg C) | -273.0 | 
`humidity` | float | Measured Relative Humidity (%) | -1 |
`pressure` | float | Measured Pressure (hPa) | -1 |
`vel_h` | float | Horizontal Velocity (m/s) | 0.0 |
`vel_v` | float | Vertical Velocity (m/s) | 0.0 |
`heading` | float | Heading (degrees True) | 0.0 |
`sats` | int | Number of SVs used in position solution | 0 |
`batt` | float | Battery Voltage (volts) | 0.0 |
`bt` | int | RS41 burst-timer value, in seconds | None | 
