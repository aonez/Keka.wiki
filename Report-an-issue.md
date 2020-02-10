To help understand and fix an issue, please:

1. Open Keka
2. Enable the [debug session](#debug-session) option
3. Reproduce the issue
4. Create a [new issue](https://github.com/aonez/Keka/issues/new/choose) and attach the [log created in the debug session](#debug-logs)

## Debug session

The debug session option located in the menu `Help` -> `Debug` -> `Create a debug session`:

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/Animated/create-debug-session.gif|width=600px|height=139px]]

Activating it will create a log file that you can share with us to better understand the issue you're having. 

This option only is active while Keka is opened and will be deactivated automatically on the next Keka launch. Also can be deactivated manually.

## Debug logs

You can see all the debug logs created using the menu `Help` -> `Debug` -> `Open logs folder`:

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/Animated/open-logs-folder.gif|width=600px|height=139px]]

The current used log file will be automatically selected in Finder once you click `Open logs folder`.

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/logs-folder-selected.png|width=589px|height=391px]]

That folder will be located at: `~/Library/Containers/com.aone.keka/Data/Library/Application Support/Keka/Logs/`

You can safely remove all the log files in that folder if they are no more needed.