<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/button.gif" height="420"/>

## &#128204; Quick way to create a beautiful button with few code

```xml
<the.wind.library.view.Button
    android:id="@+id/button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:type="DANGER"
    app:text="@string/delete_button" />

Button btn = view.findViewById(R.id.button);
btn.setOnClickListener(v -> {
  // Handle button click event here
}
```

## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/ButtonPage.java)**

## &#128204; Full attributes and configuration
```xml
<the.wind.library.view.Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:type="DANGER"
    app:inlineIcon="WAITING"
    app:customIcon="@drawable/com_ic_save"
    app:customAnim="@raw/button_waiting"
    app:iconSize="@dimen/com_icon_size"
    app:space="@dimen/space"
    app:textSize="@dimen/com_label_size"
    app:textColor="@color/success"
    app:text="@string/delete_button" />

// For other setting, for example, padding, margin, background, etc, extends from base Android View
```

### &#128296; `type (app:type)`

* PRIMARY
* PRIMARY_LIGHT
* SUCCESS
* SUCCESS_LIGHT
* INFO
* INFO_LIGHT
* HIGHLIGHT
* HIGHLIGHT_LIGHT
* WARNING
* WARNING_LIGHT
* DANGER
* DANGER_LIGHT
* GRAY
* GRAY_LIGHT
* NEUTRAL
* NEUTRAL_LIGHT

### &#128296; `inlineIcon (app:inlineIcon, default: null)`

Support some predefined inline icon
* OK
* EDIT
* SAVE
* TRASH
* WAITING
* SEARCH
* INFO
* LOCK
* SETTING

### &#128296; Set custom Icon

#### Set via layout XML
```xml
// For static icon
app:customIcon="@drawable/com_ic_save"

// For animation icon
app:customAnim="@raw/button_waiting"
```
#### Set via Java code programmatically
```java
// set static icon  
setCustomIcon(@DrawableRes int resId)

// For animation icon
setCustomAnim(@RawRes int resId)`
``` 
For animation icon, you can get free JSON from https://lottiefiles.com/featured-free-animations


### &#128296; Set icon size (app:iconSize)
+ phone: default = 18dp
+ tablet: default = 22dp
+ large table: default = 24dp

### &#128296; Set text
```xml
app:textSize="@dimen/com_label_size"
app:textColor="@color/success"
app:text="@string/action_menu_settings"
``` 

### &#128296; Set space between text and icon (app:space)
```xml
app:spacing="20dp"
```

