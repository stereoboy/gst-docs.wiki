## Build with Command Line (https://developer.android.com/studio/build/building-cmdline)
```
C:\Users\wom\Documents\gst-docs\examples\tutorials\android>gradlew -q projects

------------------------------------------------------------
Root project
------------------------------------------------------------

Root project 'android'
+--- Project ':android-tutorial-1'
+--- Project ':android-tutorial-2'
+--- Project ':android-tutorial-3'
+--- Project ':android-tutorial-4'
\--- Project ':android-tutorial-5'

To see a list of the tasks of a project, run gradlew <project-path>:tasks
For example, try running gradlew :android-tutorial-1:tasks

```
```
C:\Users\wom\Documents\gst-docs\examples\tutorials\android>gradlew :android-tutorial-1:build

> Task :android-tutorial-1:externalNativeBuildDebug
Build tutorial-1 arm64-v8a
GStreamer      : [GEN] => arm64-v8a/gstreamer_android.c
GStreamer      : [COMPILE] => arm64-v8a/gstreamer_android.c
GStreamer      : [LINK] => arm64-v8a/libgstreamer_android.so
Done mkdir
Done cp
[arm64-v8a] Prebuilt       : libgstreamer_android.so <= arm64-v8a/
[arm64-v8a] SharedLibrary  : libtutorial-1.so

> Task :android-tutorial-1:externalNativeBuildRelease
Build tutorial-1 arm64-v8a
GStreamer      : [GEN] => arm64-v8a/gstreamer_android.c
GStreamer      : [COMPILE] => arm64-v8a/gstreamer_android.c
GStreamer      : [LINK] => arm64-v8a/libgstreamer_android.so
Done mkdir
Done cp
[arm64-v8a] Prebuilt       : libgstreamer_android.so <= arm64-v8a/
[arm64-v8a] SharedLibrary  : libtutorial-1.so

> Task :android-tutorial-1:lint
Ran lint on variant release: 9 issues found
Ran lint on variant debug: 9 issues found
Wrote HTML report to file:///C:/Users/wom/Documents/gst-docs/examples/tutorials/android/android-tutorial-1/build/reports/lint-results.html
Wrote XML report to file:///C:/Users/wom/Documents/gst-docs/examples/tutorials/android/android-tutorial-1/build/reports/lint-results.xml

BUILD SUCCESSFUL in 14s
62 actionable tasks: 9 executed, 53 up-to-date
```
```
C:\Users\wom\Documents\gst-docs\examples\tutorials\android>gradlew android-tutorial-1:externalNativeBuildDebug

> Task :android-tutorial-1:externalNativeBuildDebug
Build tutorial-1 arm64-v8a
----------------------------------------------------------------------------------
GSTREAMER_PREBUILT Started
GSTREAMER_PREBUILT Finished
----------------------------------------------------------------------------------
----------------------------------------------------------------------------------"
DEBUG B"
----------------------------------------------------------------------------------"
DEBUG C"
----------------------------------------------------------------------------------"
DEBUG D"
GStreamer      : [GEN] => arm64-v8a/gstreamer_android.c
GStreamer      : [COMPILE] => arm64-v8a/gstreamer_android.c
GStreamer      : [LINK] => arm64-v8a/libgstreamer_android.so
Done mkdir
Done cp
[arm64-v8a] Prebuilt       : libgstreamer_android.so <= arm64-v8a/
[arm64-v8a] SharedLibrary  : libtutorial-1.so

BUILD SUCCESSFUL in 4s
3 actionable tasks: 1 executed, 2 up-to-date

```