Due to restrictions in access to external binaries, **the final 1.1.0 has no RAR compression support**. In [some](https://github.com/aonez/Keka/releases/tag/v1.1.0-rc.1) 1.1.0 beta versions, Keka supports RAR compression if the `rar` binary is found on your machine.

If you don't have the binary on your machine, you can download a trial version [here](http://www.rarlab.com/download.htm) or buy the full version [here](http://www.rarlab.com/shop2rarlab-index.php?prod=winrar&x-source=winraronly).

Note you'll need the command line version compiled for Mac OS X/macOS.

## Where to put the `rar` binary

The paths that can be used are these:

- `/bin/rar`
- `/usr/local/bin/rar`
- `~/bin/rar`

## Easy way to put it there

```bash
cp <DOWNLOADED_PATH/rar> /usr/local/bin/
```

## Or with help of Homebrew packet manager

Use Homebrew packet manager and `brew cask install rar` command to install already prepared for Keka `rar` with one command.

Remember to restart Keka.

Many thanks to Alexander Roshal and the RARLAB team for it's great work.