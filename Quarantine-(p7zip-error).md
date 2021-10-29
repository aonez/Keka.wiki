For reasons known only to macOS developers at Apple, sometimes the app is kept in quarantine after being downloaded using Safari.

This results in an error accessing p7zip, or any of the other bundled binaries if they are set to default:

![](https://user-images.githubusercontent.com/49612/138692069-e7ecfdad-b418-4981-b204-43331c79a800.png)

## Removing the quarantine flag

You'll need to manually remove the quarantine flag, as follows:

1. Quit _Keka.app_
1. Open _Terminal.app_
1. Type `xattr -d -r com.apple.quarantine /Applications/Keka.app`
1. Quit _Terminal.app_
1. Open _Keka.app_