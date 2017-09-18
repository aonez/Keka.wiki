There're some parameters that do not have a GUI element to activate/deactivate them, so you'll need to set them using the terminal.

## General

- `ForceOldQueue`: Use the old queue system. Deactivated by default.

- Verbose: Take a look at the [verbose](https://github.com/aonez/Keka/wiki/Console-verbose) parameters.

## Compression and extraction

- `UseMultithreadLzip`: Use plzip instead of lzip. Determining yet which will be the default.

- `UseMultithreadPbzip2`: Use pbzip2 instead of lbzip2. Deactivated by default.

## Compression

- `ZipUsingAES`: [Use AES256 when creating a password protected zip](https://github.com/aonez/Keka/wiki/ZipAES). Deactivated by default. Note that as of macOS 10.12, this file is not supported on the system without a third party app, (like Keka 👍).

- `ExportPassword`: When compressing with a password set, this option will generate a txt containing the password near to the compressed file and with the same name. Deactivated by default. In honor to Sean.

## Notifications

- `UseGrowl`: Use or don't notifications. Activated by default. Since v1.1.0, [Growl](https://en.wikipedia.org/wiki/Growl_(software)) is no more used for notifications. The parameter will stay with this name for better legacy compatibility and to show gratitude to the [Growl project](http://growl.info). This parameter has it's space in the GUI, but since the introduction of Notification Center was removed. [It may get it's space again](https://github.com/aonez/Keka/issues/73), after all.

- `GrowlBlocksExit`: If `UseGrowl` is activated, Keka waits a few seconds before quitting so the notification action can be triggered. Disabling this will render the notification actions unusable on some cases. Activated by default.

---

### How to activate/deactivate them

Just open the [Terminal.app](https://en.wikipedia.org/wiki/Terminal_(macOS)) and write this:

```bash
defaults write com.aone.keka <PARAMETER> -bool <TRUE/FALSE>
```

---

If you think some of this options should be in the GUI, let me know via the [Issues](https://github.com/aonez/Keka/issues) section.