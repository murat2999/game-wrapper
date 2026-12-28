# game-wrapper

An Android (ARM64) app that runs a Windows game from files you import yourself.
This repository and its builds contain **no game files**.

## Download
Releases -> Latest build -> OffroadWrapper.apk

## Use
1. Install. It uses the package name `com.winlator`, so uninstall Winlator first if you have it.
2. Wait for the system files to unpack.
3. Import game folder. If the game asks for its CD, import your own disc too (it appears as drive X:).
   Then Play. If the game does not start, try the other Graphics setting,
   or run your Setup.exe from the Play list and then start the installed game.

## Source and licence
Built from [brunodev85/winlator-app](https://github.com/brunodev85/winlator-app) at the commit named in
`.github/workflows/build.yml`, with `patches/offroad.patch` applied. LGPL-2.1, see LICENSE.
It bundles Wine, Box64, Mesa, D7VK and other projects under their own licences.

`game.keystore` is a public signing key for personal test builds, so updates install over each other.
Do not use it to publish the app.
