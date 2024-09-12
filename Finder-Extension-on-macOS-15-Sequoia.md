Since macOS 15 Sequoia de Finder Extension is not available in the System Settings and cannot be easily enabled or disabled.

There's currently [no official update or solution from Apple](https://forums.developer.apple.com/forums/thread/756683) ([#1464](https://github.com/aonez/Keka/issues/1464 )).

# How to enable the Finder Extension

There's a workaround implemented in Keka v1.4.4 with the companion app Keka Helper v1.2.0. Just download and install the helper:

[Download Keka Helper](https://www.keka.io/externalhelper/)

---

## Enable it manually using the Terminal

With two simple steps the extension can be manually enabled or disabled.

1. In the Terminal.app run the following code:

```sh
pluginkit -m CFBundleIdentifier=com.aone.keka.KekaFinderIntegration -vv 
```

2. Copy the value of **UUID** that has a format similar to _XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX_
3. Execute the following code using the **UUID** copied in the step 2:

```sh
pluginkit -e "use" -u "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
```

Replace _"use"_ with _"ignore"_ if you want to disable the extension.

Thanks to [@JoshuaFern](https://github.com/JoshuaFern) ([#1464](https://github.com/aonez/Keka/issues/1464#issuecomment-2282289452)) and [tathac](https://developer.apple.com/forums/profile/tathac) ([756711](https://developer.apple.com/forums/thread/756711?answerId=796591022#796591022)) for the tips.
