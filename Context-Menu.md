Keka can be used from the context menu. Just right click on a file or folder and choose between:

- Send to Keka <kbd>⌃</kbd><kbd>⇧</kbd><kbd>K</kbd>: this option will automagically choose to extract or compress
- Extract using Keka <kbd>⌃</kbd><kbd>⇧</kbd><kbd>X</kbd>
- Compress using Keka <kbd>⌃</kbd><kbd>⇧</kbd><kbd>C</kbd>

###### Compressing using the context menu service

<img src="https://github.com/aonez/Keka/blob/master/Wiki/Images/Animated/compressing-context-menu.gif" width="400" height="474" />

## The "Compress ..." context menu option

The context menu has a system "Compress ..." option that will use the bundled macOS compressor.

**This option WILL NOT be used with Keka**. You need to use the Keka services instead of this option.

## How to enable the context menu services

The context menu services should be enabled and visible by default, in case they're not:

1. In the  menu, Open the System Preferences
2. Go to the Keyboard preferences
3. Click on the Shortcuts tab
4. In the left list, select the Services item
5. In the right list, locate the Files and Folders section
6. Check all the Keka options you need

## How to disable the context menu services

In case you don't use them, or just use one of the, they can be disabled:

1. In the  menu, Open the System Preferences
2. Go to the Keyboard preferences
3. Click on the Shortcuts tab
4. In the left list, select the Services item
5. In the right list, locate the Files and Folders section
6. Uncheck all the Keka options you don't need

# Legacy versions

For versions prior to 1.1.0, you can install an automator service:

1. Download it from here: https://legacy.keka.io/contextmenu
2. Bu sure you have this folder: `/Users/[YOUR_USERNAME]/Library/Services`
3. Extract the context menu file
4. Choose your preferred language
5. Copy the **workflow** to the folder in the step 1