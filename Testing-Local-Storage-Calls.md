> So you've got your local storage call to RNFS all set up in LessonPlanService.js, but want to test if it actually works or not. The ideal way to do this would be by using Jest, but for now here's 2 alternative ways to test.

## Method 1
### iOS
While you have your iPhone simulator instance running, you can peek into the device's internal storage by opening a new terminal tab and `ls`-ing into its storage, typically at the following path:
```~/Library/Developer/CoreSimulator/Devices/[DEVICE ID]/data/Containers/Data/Application/[APP ID]/Documents```
Get the Device ID by going into Xcode: Window -> Devices and Simulators -> Simulators. The `Identifier` value is the device ID.

Alternatively, you can also add a [breakpoint in Xcode](https://developer.apple.com/documentation/xcode/setting-breakpoints-to-pause-your-running-app) and perform the action `po NSHomeDirectory()` upon break.

### Android
Check the internal storage in Android Studio via the [following method](https://developer.android.com/studio/debug/device-file-explorer). You'll specifically want to go into `data/data/sistema/` to check app data, which you are writing and reading.

## Method 2
1. Import Local (or just an individual function) into App.js
2. Call your functions inside MainNavigator, make sure the console.logs return something valuable
3. Check outputs in the Metro server Terminal window!

Using readDirectory() from Local.js is a fast way of making sure your files are all there in your directory, so you can use that a lot to view your internal storage details!
For example; here's how I tested Local.js in App.js!

<img width="524" alt="Screenshot 2023-01-29 at 8 24 20 AM" src="https://user-images.githubusercontent.com/34625981/215329184-6771060b-abb5-43ad-98dc-2547a2f3ebb8.png">
<img width="526" alt="Screenshot 2023-01-29 at 8 21 15 AM" src="https://user-images.githubusercontent.com/34625981/215329025-f4772f25-a7d9-4567-8c6b-e28adea64071.png">
<img width="511" alt="Screenshot 2023-01-29 at 8 21 29 AM" src="https://user-images.githubusercontent.com/34625981/215329033-a23a1590-b1be-4b7b-9fb6-96f2661047d4.png">