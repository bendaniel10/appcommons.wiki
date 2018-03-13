## Overview

Appcommons is a collection of frequently used tools in Android Development.

### Setup

Add this dependencies to your app level build.gradle file.

```groovy
    def supportVer = '27.1.0'

    implementation 'com.google.guava:guava:22.0'
    implementation "com.android.support:appcompat-v7:$supportVer"
    implementation "com.android.support:design:$supportVer"
    implementation 'com.google.code.gson:gson:2.8.1'
```

In your Android Application class install `Appcommons` :

```java
@Override
protected void attachBaseContext(Context base) {
    super.attachBaseContext(base);
    AppCommons.install(this);
}
```

### Features

1. [EditText utils](https://github.com/bendaniel10/appcommons/wiki/EditText-Utilities)
2. [Enhanced Shared Preferences](https://github.com/bendaniel10/appcommons/wiki/Enhanced-Shared-Preferences)
3. [BroadcastManager utils](https://github.com/bendaniel10/appcommons/wiki/BroadcastManager-util)
4. [AppCommonsActivity](https://github.com/bendaniel10/appcommons/wiki/AppCommons-Activity)