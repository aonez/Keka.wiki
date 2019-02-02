To be able to solve some issues, it may be necessary to enable the verbose mode on Keka.

## Enable the verbose mode

1. Close Keka
2. Open the [Terminal.app](https://en.wikipedia.org/wiki/Terminal_(macOS))
3. Enter the mode/s (see [below](#verbose-modes)) you want to enable setting them to `true` ([example](https://github.com/aonez/Keka/wiki/Console-verbose/_edit#enabling-the-default-verbose-mode-in-the-terminalapp))
4. Close the [Terminal.app](https://en.wikipedia.org/wiki/Terminal_(macOS))
5. Open the [Console.app](https://en.wikipedia.org/wiki/List_of_macOS_components#Console) and in the search field (top right) filter by `Keka` ([example](https://github.com/aonez/Keka/wiki/Console-verbose/_edit#filtering-by-keka-process-in-the-consoleapp))
6. Open Keka and repeat the process that might be causing the issue 

## Disable the verbose mode

1. Close Keka
2. Open the [Terminal.app](https://en.wikipedia.org/wiki/Terminal_(macOS))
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
[[https://github.com/aonez/Keka/blob/master/Wiki/Images/terminal-verbose.png]]
##### Filtering by `Keka` process in the [Console.app](https://en.wikipedia.org/wiki/List_of_macOS_components#Console):
[[https://github.com/aonez/Keka/blob/master/Wiki/Images/console-verbose.png]]