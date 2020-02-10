To be able to solve some issues, it may be necessary to enable the verbose mode on Keka.

## Enable the verbose mode

1. Close Keka
2. Open the Terminal.app
3. Enter the mode/s (see [below](#verbose-modes)) you want to enable setting them to `true` ([example](#enabling-the-default-verbose-mode-in-the-terminalapp))
4. Close the Terminal.app
5. Open the Console.app and in the search field (top right) filter by `Keka` ([example](#filtering-by-keka-process-in-the-consoleapp))
6. Open Keka and repeat the process that might be causing the issue
7. Don't forget to [disable the verbose mode](#disable-the-verbose-mode) once is no more needed

## Disable the verbose mode

1. Close Keka
2. Open the Terminal.app
3. Enter the mode/s (see [below](#verbose-modes)) you want to disable setting them to `false`

## Verbose modes

#### Default (always needed)
For troubleshooting anything this one should be enabled:
```bash
defaults write com.aone.keka DevLog -bool <TRUE/FALSE>
```
#### Compression and Extraction
For troubleshooting a compression/extraction process enable this as well as the [default](#default-always-needed):
```bash
defaults write com.aone.keka DevLogReader -bool <TRUE/FALSE>
```
#### Notifications (rarely needed)
For troubleshooting the Notifications sent by Keka enable this as well as the [default](#default-always-needed):
```bash
defaults write com.aone.keka DevLogNotifications -bool <TRUE/FALSE>
```

## Examples
##### Enabling the [default](#default-always-needed) verbose mode in the [Terminal.app](https://en.wikipedia.org/wiki/Terminal_(macOS)):
<img src="https://github.com/aonez/Keka/blob/master/Wiki/Images/terminal-verbose.png" width="626" height="337" />

##### Filtering by `Keka` process in the [Console.app](https://en.wikipedia.org/wiki/List_of_macOS_components#Console):
<img src="https://github.com/aonez/Keka/blob/master/Wiki/Images/console-verbose.png" width="824" height="550" />