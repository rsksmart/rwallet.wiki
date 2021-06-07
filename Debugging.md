
### Remote Debugging
#### Remote Debugging on iOS Simulator
1. Run `npm run ios` to start the app in Simulator.
1. Wait for the build


#### Remote Debugging on Android Devices
__Step 1: Discover your Android device__
1. Open the Developer Options screen on your Android. See [Configure On-Device Developer Options](https://developer.android.com/studio/debug/dev-options.html).
1. Select Enable USB Debugging
1. On your development machine, open Chrome.
1. Open DevTools.
1. In DevTools, click the Main Menu Main Menu then select More tools > Remote devices.
![Chrome Remote Debug Tools](docs/images/chrome-remote-debug-1.png)
1. In DevTools, open the Settings tab.
1. Make sure that the Discover USB devices checkbox is enabled.
1. Connect your Android device directly to your development machine using a USB cable. The first time you do this, you usually see that DevTools has detected an unknown device. If you see a green dot and the text Connected below the model name of your Android device, then DevTools has successfully established the connection to your device. 
![First Time Connect Android Device](docs/images/first-time-connect-android.png)
1. If your device is showing up as Unknown, accept the Allow USB Debugging permission prompt on your Android device.

__Step 2: Debug content on your Android device from your development machine__
TODO: How to debug android app with Mac OS is to be added

## Debugging
1. Mac OS Dev environment
    * In Android Simulator, press **Command + M** to start remote debugging
    * In iOS Simulation, press **Command + D** to start remote debugging
1. Linux Dev environment
    * In Android Simulator

1. Windows Dev environment
