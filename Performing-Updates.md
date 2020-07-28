This repository is under constant development, and as such there will be regular feature additions and bug-fixes.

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