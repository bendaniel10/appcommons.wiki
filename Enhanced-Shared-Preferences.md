## Enhance shared preferences

### Overview
Appcommons has simplified saving and retrieving `Serializable` data that is stored using Android's `SharedPreferences`. To use this enhance preference, you'll have to sub-class `com.bentech.android.appcommons.preference.Preference` and include the `Serializable` data you want to save as fields.

```java
public class MyAwesomePreference extends Preference {
    private int awesomeInt;
    private String awesomeString;
    private boolean awesomeBoolean;
    private int anotherAwesomeInt;
    //... other fields, getters and setters
}
```

### Preference instance
You can get an instance of your preference like this:

```java
public static MyAwesomePreference getMyAwesomePreference() {
    return Preference.getPreference(MyAwesomePreference.class);
}
```
### Sample Usage
```java
public void doAwesomeStuff() {
    MyAwesomePreference prefs = MyAwesomePreference.getMyAwesomePreference();
    
    if (prefs.getAwesomeInt() > 100) {
        prefs.setAwesomeBoolean(true);
    }
    //... other custom logic 
    
    prefs.savePreference();
}
```