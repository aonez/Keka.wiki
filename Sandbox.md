Since version 1.1.0, Keka is sandboxed. This is a requirement to be part of the App Store and an increase in security for the user.

## Disk access

To be able to work as integrated as before, Keka will ask for access to the main Mac disk. With this access Keka can:

- Create temporary folders for the extractions in progress
- Create parted files
- Open parted files just dropping one volume
- Compress a file next to it without any save panel
- Extract the contents of a compressed file next to it without any save panel

In the future might be less necessary, but **as of 1.1.0 this access is required for Keka to work properly**. Keka will determine when it needs this access, and will ask for it as follows:

1. Keka shows a message noting that it needs file access:

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/sandbox-alert.png]]

2. Simply **click on "Give access"** and a panel with the Mac disk selected will open, like this one:

[[https://github.com/aonez/Keka/blob/master/Wiki/Images/sandbox-panel.png]]

3. Then **click on "Give access to Keka"**. Note that you can only click on that button with the Mac disk selected (will be selected by default).

## Remove disk access

Keka will remember this access so it doesn't need to ask for it each time. You can remove it anytime using the terminal:

```sh
defaults delete com.aone.keka Bookmarks
```

## Network access

Keka does not require and thus has no network access.

If you use the WEB version, Keka uses Sparkle for the update process. It has an integrated XPC service that requires and has (outgoing) network access, located at:

`Keka.app/Contents/XPCServices/org.sparkle-project.Downloader.xpc/Contents/MacOS/org.sparkle-project.Downloader`

## Other access

No other access is enabled in Keka, so it does NOT have access to:

- Camera
- Microphone
- USB
- Printing
- Bluetooth
- Contacts
- Location
- Calendar

And other that might be enabled by Apple. Just plain file access.

## Not sandboxed version

To keep things easy, **booth WEB and MAS versions will be sandboxed**. This will reduce segmentation and help focus on a development that works anywhere and is more future proof.

Some development releases may be not sandboxed if needed.