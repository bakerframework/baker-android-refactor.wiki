# Tutorial - Installation Guide
* Install [Github Client](https://mac.github.com/) or [git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* Download and install [Android Studio](http://developer.android.com/sdk/index.html)
* Open Android SDK Manager and install the following dependencies:
  
    Tools > Android SDK Tools
    Tools > Android SDK Platform-tools
    Tools > Android SDK Build-tools
    Android 5.0.1 (API 21) > SDK Platform
    Extras > Android Support Repository
    Extras > Android Support Library
    Extras > Google Play services
    Extras > Google Repository
    Extras > Google Play Billing Library
    Extras > Google Play Licensing Library


## 2: Install Baker Android

* Open [Github Client](https://mac.github.com/) and clone the [baker-android-refactor repository](https://github.com/bakerframework/baker-android-refactor)
* Open [Android Studio](http://developer.android.com/sdk/index.html) and choose "File" > "Import Project"
* Choose the directory where the baker-android-refactor repository is located.
* Choose "Build" > "Make Project"
* Choose "Run" > "Run Baker"
* In the "Choose Device" dialog, either select "Choose a running device" when you have an android device attached via USB, or select "Launch Emulator" (you need to initially create a virtual device)