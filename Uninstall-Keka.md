If you need to uninstall Keka, here are some `Terminal.app` scripts to to it completely. Just copy those commands and paste them to the `Terminal.app`, found at the `Applications -> Utilities` folder.

#### 1. Delete the `Keka.app`, that should be located at your Applications folder. You may need to tupe your administrator password:

   ```sh
   rm ~/Applications/Keka.app
   ```
#### 2. Delete the preferences:

   - For ALL versions
   ```sh
   k='com.aone.keka'; rm ~/Library/Preferences/$k; rm -r ~/Library/Containers/$k;
   ```

   - Just 1.1.0 and newer

   ```sh
   rm ~/Library/Containers/com.aone.keka
   ```

   - Just legacy 1.0.X and older

   ```sh
   rm ~/Library/Preferences/com.aone.keka
   ```

#### 3. For legacy versions only (prior to 1.1.0), also delete the resources support folder:

   ```sh
   rm -r ~/Library/Application Support/Keka
   ```

Hope it's just to make a fresh install 😅