Here are some notes about the *current* build process (use a mac!).

0. Install npm (and node), cordova, android sdk, xcode, electron-forge
1. Install Quasar
2. run `quasar build` in the `skeleton` directory to make the web version.
3.  Do NOT use VueRouter's "history" mode if building for Cordova or Electron.
3. run `quasar wrap electron` in the `skeleton` directory to make the Electron folder.
4. run `npm install` in the new electron folder 
5. Update the package.json file there
6. run `quasar build` in the `skeleton/electron` directory to make Electron apps. (it should prebuild for the various arches)