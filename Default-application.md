# Set Keka as the default compression application

Keka **can only be set as the default application for extraction**. Do not expect Keka to replace the default behaviour of the "Compress ..." option in the context menu. You can alternatively use the bundled services, that also appear in the context menu as "Compress using Keka" or use the application [icon/window](https://github.com/aonez/Keka/wiki/Compressing-with-Keka).

# Set Keka as the default extraction application

Due some limitations in sandboxing Keka can't register itself as the default application without some help. It was discovered here [#209](https://github.com/aonez/Keka/issues/209).

## Set it with a Keka helper

In order to keep things simple, you can use a helper that will make the "Set Keka as default..." work seamlessly:

1. Download the helper:  [KekaDefaultApp v1.0.0-r.6](https://github.com/aonez/Keka/releases/download/v1.1.5-rc.1/KekaDefaultApp-1.0.0-r.6.zip)
2. To install it, simply uncompress the ZIP where it was downloaded and:
   1. Within the Keka preferences, click on the "Set Keka as default..." button
   2. Or open the "KekaDefaultApp.app" helper

That's it. Now Keka will be set as the default application for it's known formats. The helper will move itself to a location where Keka can use it any time you need it again.

### About the helper

- If you've already installed the helper, you can find it here:
   `/Users/YOURUSERNAME/Library/Containers/com.aone.keka/Data/Library/Application Support/Keka/`
- It is safe to remove it. Just remind you'll need to install it again to use this feature.
- The only functionality of this helper is to set Keka as the default application.
- It runs briefly in the background once invoked when installing or when calling it from the Keka Preferences.

## Set it manually

As with any other application, you can set Keka as the default application for a specific format:

1. Open the context menu within a file that you want to open with Keka
2. Open the "Get Info" panel from the context menu
3. In the "Open with:" section, select Keka as the default application
4. Click on "Change All..." to apply this to all the files with the same extension