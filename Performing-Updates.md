This repository is under constant development, and as such there will be regular feature additions and bug-fixes. Also make sure to read the [release notes](https://github.com/projecthorus/radiosonde_auto_rx/releases) for each update, as they may include special commands you need to run.

## Docker Install
To update a docker-based auto_rx installation, refer to the docker guide here: https://github.com/projecthorus/radiosonde_auto_rx/wiki/Docker#21-pulling-the-latest-version-of-the-container-updating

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

If you want to switch to the testing branch of auto_rx, then you need to run:
```
$ git checkout testing
$ git pull
```

If you are on the testing branch and want to switch back to master, then you need to run:
```
$ git checkout master
$ git pull
```

Then you should re-build the decoder binaries by running:
```
$ cd auto_rx
$ ./build.sh
```

New features will likely involve changes or additions to the configuration file. The [Configuration File Change-log](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Configuration-File-Changelog) also provides information on what settings have been added/changed for each release.

Once all the updates have been performed, restart the auto_rx service using:
```
$ sudo systemctl restart auto_rx
```