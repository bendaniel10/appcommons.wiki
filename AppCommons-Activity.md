## AppCommonsActivity

### Overview
`AppCommonsActivity` is one of the major classes in `Appcommons`. It's your normal Android `AppCompactActivity` with amazing features. With `AppCommonsActivity` you'll have easy access to all these features.

- `Fragment` switching (replacing). Example
```java
    private void goToShopFragment() {
        //In your activity that extends AppCommonsActivity
        appCommonsActivity.switchFragments(R.id.fragment_container, new ShopFragment());
        //To add the transaction to backstack, call appCommonsActivity.switchFragmentsAddToBackStack(...) instead.
        
        //You can customize the fragment animations in your AppCommonsConfiguration object.
        //Call AppCommons.getAppCommonsConfiguration().setFragmentEnterAnimation(R.anim.pull_in_right);
    }
```
- Automatic saving and retrieval of your activity's `Serializable` context variable. Your context variable must implement `AppCommonsContext`. Example:
```java
    //In your activity that extends AppCommonsActivity
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        if (savedInstanceState == null) {
            myContextVariable = new MyContext();
            myContextVariable.setCurrentLevel(4);
            myContextVariable.setCurrentMission(10);
            
            setAppCommonsContext(myContextVariable);
        }
    }
```
- Helper fuctions such as `hideKeyboard()`, `hideToolBar()`, `showToolBar()` and `restartApp()`
- Support for popping nested fragments in backstack when `onBackPressed()` is called. Simply call `AppCommonsActivity.navigateBack()` from your overriden `onBackPressed()`
- Feedback operations such as `showLongToast()`, `showShortSnackBar()`, `showIndefiniteSnackBar()`, etc. They are overloaded to provide many customizable options.
- Advice user to enable required permission for your app. By default, this method is called in the `onResume()` of AppCommonsActivity. But you can simply call the `forceUserToEnableRequiredPermissions()` and it'll advice the user to turn on dangerous permissions provided in the permissions provided in         `AppCommons.getAppCommonsConfiguration().setDangerousPermissions(buildMyDangerousPermissionLists())`
```java
   private List<AndroidPermissionItem> buildDangerousPermissionLists() {
        ArrayList<AndroidPermissionItem> list = new ArrayList<>();
        list.add(new AndroidPermissionItem(PermissionUtil.getPermissionDescription("android.permission.READ_PHONE_STATE"), "android.permission.READ_PHONE_STATE"));
        list.add(new AndroidPermissionItem(PermissionUtil.getPermissionDescription("android.permission.READ_CONTACTS"), "android.permission.READ_CONTACTS"));
        return list;
    }
```
