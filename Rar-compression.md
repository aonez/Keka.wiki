Due to restrictions in access to external binaries, **final version 1.1.0 and newer has no RAR compression support** but you can (at your own risk) [remove Keka's signature and run it un-sandboxed with RAR support](#un-sandbox-keka).

Without sandbox, Keka supports RAR compression if the `rar` binary is found on your machine.

If you don't have the binary on your machine, you can download a trial version [here](http://www.rarlab.com/download.htm) or buy the full version [here](http://www.rarlab.com/shop2rarlab-index.php?prod=winrar&x-source=winraronly).

Note you'll need the command line version compiled for Mac OS X/macOS.

## Where to put the `rar` binary

The paths that can be used are these:

- `/bin/rar`
- `/opt/homebrew/bin/rar` (since v1.5.0)
- `/usr/local/bin/rar`
- `~/bin/rar`

## Easy way to put it there

### Manually

```bash
cp <DOWNLOADED_PATH/rar> /usr/local/bin/
```

### Via [Homebrew](https://brew.sh/)

```bash
brew cask install rar
```

Remember to restart Keka.

Many thanks to Alexander Roshal and the RARLAB team for it's great work.

## Un-sandbox Keka

Note you'll need to do this every time you update Keka. This is an unsupported feature so run it at your own risk. If you have [issues](https://github.com/aonez/Keka/issues/1389) with this step, be sure to try with the web version and not the App Store version.

Simply execute this command in the Terminal:

```sh
find /Applications/Keka.app/Contents/MacOS -type f -exec codesign --force --sign - {} +
```

In case this command fails with _"resource fork, Finder information, or similar detritus not allowed"_, execute this first:

```sh
/usr/bin/xattr -cr /Applications/Keka.app
```

Keka will now run un-sandboxed and will be able to run your own `rar` binary.

## Fix the security issue

On modern macOS versions the `rar` binary can be blocked. You will see a dialog similar to the one below:

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/rar-binary-blocked.png|width=372px|height=344px]]

### Allow the binary:
1. Open the  - "System Settings..."
2. Select "Privacy and Security" on the left menu
3. Scroll to the bottom where you'll see something like _"rar" was blocked to protect your Mac._ and click on **"Allow Anyway"**

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/rar-binary-allow.png|width=827px|height=582px]]

### Repeat the compression process
Now you'll probably see a dialog similar to the one below. Click on **"Open Anyway"** and type your password if asked. You should be set now, repeat the compression if the process failed again.

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/rar-binary-open.png|width=372px|height=440px]]
