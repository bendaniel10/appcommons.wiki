## EditText Utilities

### Text Validation

Appcommons has simplified validation of text fields (EditText) in code. Say you have a sign in form and you want to ensure that users fill in their username and password when they attempt submitting a form, you can perform this check using with the following snippet 

```java
if (EditTextUtils.isInValid(
        new EditTextRequiredInputValidator(usernameEdt),
        new EditTextRequiredInputValidator(passwordEdt))
    ) {
    return;
}
```
### Handling Validation Error
Whenever a validation rule fails, Appcommons will show the error using `android.support.design.widget.setError(...)` if you are using the TextInputLayout. If not, it will use `EditText.setError(...)`

### Error message customization
You can customize the error message by setting it in the `AppCommonsConfiguration`. For example:

```java
AppCommons.getAppCommonsConfiguration().setEditTextRequiredErrorMessage(R.string.label_required);
```

### Available Validators
The `EditTextRequiredInputValidator` is just one of the many validators in AppCommons. The `EditTextValidator` class can also be customized to suit any validation rule you have. 

These are the validators you'll have out of the box when you Use AppCommons:

1. `EditTextDateValidator`
2. `EditTextEmailValidator`
3. `EditTextNumberRangeValidator`
4. `EditTextPhoneNumberValidator`
5. `EditTextPositiveNumberedInputValidator`
6. `EditTextRangeValidator`
7. `EditTextRegexValidator`
8. `EditTextRequiredInputValidator`
9. `EditTextStartDateGreaterThanEndDateValidator`
10. `EditTextStartDateGreaterThanOrEqualTodayValidator`
11. `EditTextStartDateGreaterThanTodayValidator`
12. `EditTextTextLengthValidator`
13. `EditTextUsernameValidator`

Always remember that you can extend the `EditTextValidator` class if you need to implement custom validation that is not provided by AppCommons.