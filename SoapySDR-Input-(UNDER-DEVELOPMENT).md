Development notes for getting a generic SDR input source working using [SoapySDR](https://github.com/pothosware/SoapySDR) and [rx_tools](https://github.com/rxseger/rx_tools)

WARNING THIS IS NOT COMPLETE, AND IS PROBABLY HORRIBLY BROKEN.

Steps are basically:
 * Install [SoapySDR](https://github.com/pothosware/SoapySDR)
 * Install SoapySDR Modules and relevant dependencies for SDR of choice
  * [RTLSDR](https://github.com/pothosware/SoapyRTLSDR/wiki)
  * [AirSpy](https://github.com/pothosware/SoapyAirspy/wiki)

## Dependencies
Install additional dependencies required by SoapySDR (this assumes you have already got the dependencies required for radiosonde_auto_rx)

```
sudo apt-get install swig python-dev cmake 
```

## Install SoapySDR & Required Modules
git clone, compile and install SoapySDR by running:
```
git clone https://github.com/pothosware/SoapySDR.git
cd SoapySDR
mkdir build && cd build
cmake ../ -DCMAKE_BUILD_TYPE=Release
make -j4
sudo make install
ldconfig
```

Test the SoapySDR installation by running:
```
SoapySDRUtil --info #test SoapySDR install
```

### SoapySDR Input Modules
Now install the required SoapySDR Input module for your SDR:
 * [RTLSDR](https://github.com/pothosware/SoapyRTLSDR/wiki)
 * [AirSpy](https://github.com/pothosware/SoapyAirspy/wiki)
 * More available on the right-hand side of [this page](https://github.com/pothosware/SoapySDR/wiki/BuildGuide)


