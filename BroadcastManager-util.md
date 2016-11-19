## BroadcastManager Util

### Overview
This utility class provides helper methods to use the `LocalBroadcastManager` methods. Available methods are:

This is used to send a local broadcast.

```java
    public static void sendLocalBroadcast(Context context, Intent intent) 
```
This is used to register a broadcast receiver. It's usually called in the `Activity.onResume()` or `Fragment.onResume()`
```java
    public static void registerReceiver(Context context, IntentFilter intentFilter, BroadcastReceiver broadcastReceiver) 
```

This is used to unregister the broadcast receiver. Usually called in `Activity.onPause()` or `Fragment.onPause()`
```java
    public static void unregisterReceiver(Context context, BroadcastReceiver broadcastReceiver) 
```
