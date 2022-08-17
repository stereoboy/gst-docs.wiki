## References

* Android Studio-AGP-Gradle Version reference
  * https://developer.android.com/studio/releases/gradle-plugin
## 1.19.2
| Name    |  Version |
| --- | --- |
| gst-docs | 1.19.2 |
|gstreamer-binary | 1.19.2 |
### Settings
* new file `gradle.properties`
```
# references
# - https://tomgregory.com/gradle-project-properties-best-practices/
#
gstAndroidRoot=C:/Users/jylee/Documents/OculusVR/gstreamer_1_19_2
```
* `local.properties`
```
## This file must *NOT* be checked into Version Control Systems,
# as it contains information specific to your local configuration.
#
# Location of the SDK. This is only used by Gradle.
# For customization when using a Version Control System, please read the
# header note.
#Tue Jun 14 22:45:14 KST 2022
ndk.dir=C\:\\Users\\jylee\\AppData\\Local\\Android\\Sdk\\ndk\\19.2.5345600
sdk.dir=C\:\\Users\\jylee\\AppData\\Local\\Android\\Sdk
```
### Grid Search for matched-versions
| Build | Run | Native Debug | Android Studio | AGP | Gradle | NDK | Descriptions |
|---    |-----| ---   | ---            | --- | ---    | --- | ---          |
|  O    |  O  |   X   | 3.1.4 | 3.1.4 | 4.4 | 19.2.5345600 | Error while starting native debug session: com.intellij.execution.ExecutionException: LLDB package hasn't been found |
|  O    |  O  |   X   | 3.1.4 | 3.1.4 | 4.4 | 21.4.7075529 | Error while starting native debug session: com.intellij.execution.ExecutionException: LLDB package hasn't been found |
|  X    |  -  |   -   | 3.1.4 | 3.1.4 | 4.4 | 23.0.7599858| NDK does not contain any platforms |
|  X    |  -  |   -   | 3.1.4 | 3.1.4 | 4.4 | 23.1.7779620| NDK does not contain any platforms |
|  X    |  -  |   -   | 3.1.4 | 3.1.4 | 4.4 | 23.2.8568313| NDK does not contain any platforms |


| Build | Run | Native Debug | Android Studio | AGP | Gradle | NDK | Descriptions |
|---    |-----| ---   | ---            | --- | ---    | --- | ---          |
|  O    |  O  |   O   | 3.2 | 3.1.4    | 4.4 | 19.2.5345600 |              |

* **!!!CONCLUSION!!!**
  * Successful Debugging (Native/Java/Auto) depends on Android Studio Version
  * https://stackoverflow.com/questions/46951327/the-following-packages-are-not-available-package-id-lldb3-0-android-studio
    * It looks like Some version has related issues

| Build | Run | Native Debug | Android Studio | AGP | Gradle | NDK | Descriptions |
|---    |-----| ---   | ---            | --- | ---    | --- | ---          |
|   O   |  O  |   O   | 4.2.2 | 3.1.4    | 4.8.1 | 21.4.7075529 |       ^[1]  ^[2]     |

* [1] Setup for C++ Native Code (https://stackoverflow.com/questions/71369591/android-studio-ndk-hello-from-c-project-cant-debug-cant-set-breakpoint)
  * `Run -> Edit Configurations`
  * Select Module on the left panel
  * tab `Debugger` -> tab `Symbol Directories`
  * Set `/home/wom/jylee/gst-docs_1_19_2/examples/tutorials/android/android-tutorial-1/build/intermediates/ndkBuild/debug/obj`  
* ^[2] After stopping debugging, app does not stop automatically. User stop app by manually clicking the close button in VR. 
  * It seems like because of Native project (NDK + C++)
## 1.16.3

| Build | Run | Native Debug | Android Studio | AGP | Gradle | NDK | Descriptions |
|---    |-----| ---   | ---            | --- | ---    | --- | ---          |
|   O   |  O  |   O   | 4.2.2 | 3.1.4    | 4.8.1 | 21.4.7075529 |              |
## env Setup
* Environment Variables
```
ANDROID_HOME=/home/wom/android-sdk/
ANDROID_SDK_ROOT=/home/wom/android-sdk/
ANDROID_NDK_HOME=/home/wom/android-sdk/ndk/21.4.7075529
GSTREAMER_ROOT_ANDROID=/home/wom/jylee/gstreamer_1_16_3
```
* Match `gst-docs version` by git-tag to `gstreamer-binaries's version` (https://gstreamer.freedesktop.org/data/pkg/android/)
* Open `Gstreamer Tutorials`
  * Open `./gst-docs/examples/tutorials/android/build.gradle`

