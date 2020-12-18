* Install Python 3 (this guide used Python 3.9.1 using the installer from python.org)
* In finder go to Applications/Utilities and duplicate Terminal.app and name it something like Rosetta Terminal.
* Right click on the duplicated terminal, and Get Info. Tick the box that says "Open with Rosetta"
* Install homebrew `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
* Install rtl-sdr `brew install rtl-sdr`
* Install timeout `brew install coreutils`
* pip3 install numpy setuptools crcmod requests python-dateutil flask flask-socketio==4.3.2
* `cd radiosonde_auto_rx/auto_rx`
* `./build.sh`
* `cp station.cfg.example station.cfg`
* `python3 auto_rx.py`