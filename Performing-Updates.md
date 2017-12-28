This repository is under constant development, and as such there will be regular feature additions and bug-fixes.

In many cases, you will be able to update by simply performing (in the radiosonde_auto_rx directory):
```
$ git pull
```

Then you should re-build the decoder binaries by running:
```
$ cd auto_rx
$ ./build.sh
```

New features will likely involve changes or additions to the configuration file, and hence you will need to copy the example configuration using:
```
$ cp station.cfg.example station.cfg
```
and edit station.cfg as per the main installation instructions.

Once all the updates have been performed, restart the auto_rx service using:
```
$ sudo systemctl stop auto_rx.service
$ sudo systemctl start auto_rx.service
```