We have a build script that automatically produces a runnable exe of the engine every time someone commits a change.  If you have a copy of the Anura repository, you should be able to run the game by unzipping this in the `anura` folder (and naturally updating the git repo as well, to receive any new data files the change may depend on).

The status of our automated build system (aka our "BuildBot") status can be found here:  http://theargentlark.com:8010/waterfall

###Builds:
* **Windows Trunk build (unstable)**: https://www.dropbox.com/s/2oegpixgddg9kpc/anura-latest-win.7z?dl=0
* **Windows Master build (stable)**: https://www.dropbox.com/s/y3ii7hhyhzg4hxh/anura-latest-win.7z?dl=0
* **Linux**: http://www.theargentlark.com/anura/  (You can also build from source using our makefile).
* **Mac**:  Mac binaries are currently not automated via a buildbot.  You can build from our source using our XCode project, [by following these instructions.](https://github.com/frogatto/frogatto/wiki/Compiling-Frogatto-on-Mac-OS-10.8-or-10.9)