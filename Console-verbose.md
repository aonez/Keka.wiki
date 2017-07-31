If you need to see more messages about what's going on in the Console.app, enable the dev environment:
```bash
defaults write com.aone.keka DevLog -bool <TRUE/FALSE>
```

Starting with version 1.1.0, some messages are still disabled. These are complementary to the dev environment:
- If you need more information about the binary in use, if any:
```bash
defaults write com.aone.keka DevLogReader -bool <TRUE/FALSE>
```
- If you need more information about the notifications sent to Notification Center:
```bash
defaults write com.aone.keka DevLogNotifications -bool <TRUE/FALSE>
```