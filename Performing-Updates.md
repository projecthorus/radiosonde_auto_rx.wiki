This repository is under constant development, and as such there will be regular feature additions and bug-fixes. Also make sure to read the [release notes](https://github.com/projecthorus/radiosonde_auto_rx/releases) for each update, as they may include special commands you need to run.

## Docker Install
To update a docker-based auto_rx installation, refer to the docker guide here: https://github.com/projecthorus/radiosonde_auto_rx/wiki/Docker#pulling-the-latest-version-of-the-container

## Native Install
For a 'native' install, use the following instructions.

Before updating, stop the auto_rx service by running:
```
$ sudo systemctl stop auto_rx
```

In many cases, you will be able to update by simply performing (in the radiosonde_auto_rx directory):
```
$ git pull
```

If you are given a warning along the lines of `your local changes to the following files would be overwritten`, then you've made some kind of change to the version-controlled parts of auto_rx. If you wish to keep the changes, then copy out the listed files somewhere else. Then, to revert the auto_rx files back to their version-controlled versions, run `git stash`, and then re-run `git pull`.

Then you should re-build the decoder binaries by running:
```
$ cd auto_rx
$ ./build.sh
```

New features will likely involve changes or additions to the configuration file, and hence you might need to copy the example configuration using:
```
$ cp station.cfg.example station.cfg
```
and edit station.cfg as per the main installation instructions. The [Configuration File Changelog](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Configuration-File-Changelog) also provides information on what settings have been added/changed for each release.

Once all the updates have been performed, restart the auto_rx service using:
```
$ sudo systemctl restart auto_rx
```

## Upgrading a station from Python 2 to Python 3
If your station has been operating using Python 2 for years, and has now broken with recent updates (e.g. `ImportError: cannot import name JSONDecodeError`), then it's time to update your station to run using Python 3.

You can either start from scratch with a fresh Raspbian install (and if you are running an old version of Raspbian e.g. stretch, this is a very good idea...), or you should be able to get the required Python 3 dependencies by running:
```
$ sudo apt-get install python3 python3-numpy python3-setuptools python3-crcmod python3-requests python3-dateutil python3-pip python3-flask
$ cd ~/radiosonde_auto_rx/auto_rx/
$ git pull
$ sudo pip3 install -r requirements.txt
```

You will then need to update the auto_rx systemd service file to reflect the switch from python to python3, which you can do using:
```
$ sudo cp auto_rx.service /etc/systemd/system/
```
You may now need to edit the systemd file to include your username, if it is not `pi`, by running `sudo nano /etc/systemd/system/auto_rx.service`.

Now, reload the service file by running:
```
$ sudo systemctl daemon-reload
```

Now you should be good to restart auto_rx!

## Upgrading from Raspbian Buster (from Stretch)
More recent (>=1.5.1) versions of auto_rx now require Python 3.6 at a minimum. Unfortunately, Raspbian Stretch (the raspbian version that was around when auto_rx first came out) only comes with Python 3.5, and so is incompatible. Time to upgrade!

### Re-flash!
The absolute safest way to update to Raspbian Buster is to re-flash your RPi's uSD card. Yep, this means installing from scratch! Consult the [main wiki page](https://github.com/projecthorus/radiosonde_auto_rx/wiki) for instructions.

### For the brave - dist-upgrade
It is sometimes possible to make use of the distribution upgrade mechanism that Debian (upon which Raspbian is based) offers. However, it may not always work, and may leave your system in a very broken state. **Trying this on a remote station is extremely dangerous! (I broke mine doing it...)**

To upgrade, first modify the files /etc/apt/sources.list and /etc/apt/sources.list.d/raspi.list. In both files, change every occurrence of the word stretch to buster. (Both files will require sudo to edit, e.g. `sudo nano /etc/apt/sources.list`)

Then open a terminal window and execute:
```
sudo apt update
sudo apt -y dist-upgrade
```
Answer 'yes' to any prompts. There may also be a point at which the install pauses while a page of information is shown on the screen – hold the space key to scroll through all of this and then press q to continue. There will also possibly be other question prompts displayed. In pretty much all cases the default selection should be OK, and you should be able to just press 'Enter' to continue.

Once all this is done, you should *hopefully* be able to reboot your system (`sudo reboot`) and it will come back in a functional state... if not, uSD re-flash time!