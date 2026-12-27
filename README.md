# BatteryBrain

BatteryBrain is an Android prototype that estimates how long a phone battery may last under a user's typical usage. It was developed for the Android Developer Challenge.

## Explore the prototype

The app collects observations about battery state and device usage. It explores whether nearby historical observations can provide a useful remaining-time estimate. A second goal is to help users decide how much to charge before a trip.

- [Android application](app/) contains the UI, battery service and local data model.
- [Battery prediction code](app/src/main/java/com/example/batterylifepredection/KNNFinder.java) contains nearest-neighbor logic.
- [Project proposal](Jai%20Goyal%20-%20Battery%20Brain%20-%20Cover%20Letter.pdf) describes the broader experiment.

The proposed signals include screen activity, network usage, battery temperature and charging state. The accuracy of the estimate depends on the recorded data and has no published benchmark here.

## Open the project

Open the repository in Android Studio and sync the included Gradle project. Historical Android build dependencies may need a compatible JDK and SDK. Inspect the [manifest](app/src/main/AndroidManifest.xml) before testing on a device.

![BatteryBrain prototype](Screenshot_20191130-113425.png)
