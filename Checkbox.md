<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/checkbox.gif" height="420px"/>

## &#128204; Quick way to create a beautiful checkbox with few code

```xml
<the.wind.library.view.Checkbox
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:animColor="#3191bf"
    app:animType="VICTOR_KAI" />
```

## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/CheckboxPage.java)**

## &#128204; Full attributes and configuration

### &#128296; `Type (app:animType)`

* DEFAULT_CIRCLE
* TAKAYA_DEGUCHI_1
* TAKAYA_DEGUCHI_2
* VICTOR_KAI
* LORIN
* DARIUS_AFCHAR
* GILSON_SANTOS_1
* GILSON_SANTOS_2
* AVIRAL_BAHUGUNA
* DEFAULT_SQUARE
* DEFAULT_CHECKLIST

### &#128296; `Set color (app:animColor)`
```xml
app:animColor="#3191bf"
```

### &#128296; `Set checked (app:checked, default=false)`
```xml
app:checked="true"
```

### &#128296; `Set enabled (app:enabled, default=true)`
```xml
app:enabled="false"
```

## &#128204; Methods

* `Checkbox setAnimType(AnimType type)`
* `Checkbox setAnimColor(@ColorInt int color)`
* `Checkbox setChecked(boolean checked)`
* `void setClickListener(OnClickListener listener)`
* `Checkbox setOnCheckedListener(OnCheckedListener listener)`

## &#128204; Listener

#### Listen check/uncheck event
```java
checkbox.setOnCheckedListener(new Checkbox.OnCheckedListener() {
    @Override
    public void onChecked(View view, boolean checked) {
        // Do something here
    }
});
```

If the checkbox is disabled, you can listen click event instead
```java
checkboxView.setClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {            
    }
});
```