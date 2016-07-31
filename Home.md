## Overview

Appcommons is a collection of frequently used tools in Android Development.

### Setup

Make sure to require Internet permissions in your `AndroidManifest.xml` file:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
</manifest>
```

In the Application class install `Appcommons` :

```java
@Override
protected void attachBaseContext(Context base) {
    super.attachBaseContext(base);
    AppCommons.install(this);
}
```

### Features

1. [EditText utils](https://github.com/bendaniel10/appcommons/wiki/EditText-Utilities)
2. #TODO