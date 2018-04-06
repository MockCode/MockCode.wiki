# iOS:
1. Download from TestFlight, the latest tag is available there. You will be notified when new versions are available.

# Android:
Note that the instructions here are confirmed working under Linux (Ubuntu). The cross-platform-ness of these tools should ensure that these instructions remain relevant on other OS but unforeseen issues may arise that we cannot control.
1. Follow steps one and two of [this guide](https://facebook.github.io/react-native/docs/running-on-device.html) under the Android -> OS tabs to ensure your device will be available for the built apk.
2. Install yarn, [instructions here](https://yarnpkg.com/lang/en/docs/install/).
3. Install react-native-cli from npm (recommended to be installed to the global package destination via `npm i -g react-native-cli`, [instructions here](https://www.npmjs.com/package/react-native-cli)).
4. Clone our repository (`git clone git@github.com:MockCode/MockCode.git`) and change into the created directory.
5. Run `yarn` to install the necessary packages.
6. Run `react-native run-android` to deploy to your connected device.