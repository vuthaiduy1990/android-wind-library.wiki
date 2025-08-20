<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/tag-box.jpg" height="420"/>

## &#128204; Quick way to create a tagging box

```xml
<the.wind.library.view.TagBox
    android:id="@+id/_tagBox1"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="4dp" />
```
```Java
String[] tags = new String[] {"android", "react-js", "spring-boot", "color the wind"};
TagBox tagBox = view.findViewById(R.id._tagBox1);
tagBox.setTags(new HashSet<>(Arrays.asList(tags)));
```

## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/TagBoxPage.java)**

## &#128204; Full attributes and configuration

```xml
<the.wind.library.view.TagBox
    android:id="@+id/_tagBox2"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="@drawable/wl_button_background_highlight"
    android:padding="@dimen/wl_spacing_level_1"
    app:iconSize="@dimen/wl_icon"
    app:removeIcon="@drawable/ic_tag"
    app:textColor="@color/wl_button_text_white"
    app:textMaxWidth="500dp"
    app:textSize="@dimen/wl_text_big" />

// For other setting, for example, padding, margin, background, etc, extends from base Android View
```

## &#128204; Methods

#### Add/remove tag

* `Set<String> getTags()`
* `void setTags(Set<String> tags)`
* `View add(String tag)`
* `void remove(String tag)`
* `void clear()`

#### Set random color for each tag
```java
WindColor[] colors = new WindColor[]{
    WindColor.fromHex("#e3d4d3"),
    WindColor.fromHex("#5d9f69"),
    WindColor.fromHex("#c990a5"),
    WindColor.fromHex("#4976a0"),
    WindColor.fromHex("#b25542")
};

TagBox tagBox = view.findViewById(R.id._tagBox1);
tagBox .setColors(colors);
```
* `TagBox setColors(List<WindColor> colors)`
* `TagBox setColors(WindColor... colors)`
* `WindColor getColor()`

#### Text and Icon
* `TagBox setTextSize(@DimenRes int resId)`
* `TagBox setTextMaxWidth(@DimenRes int resId)`
* `TagBox setTextColor(@ColorRes int resId)`
* `TagBox setIconSize(@DimenRes int resId)`
* `TagBox setRemoveIconRes(@DrawableRes int resId)`

## &#128204; Event

#### Listen click event on item (user click on item)
```Java
tagBox.setOnItemClickListener(new TagBox.OnItemClickListener() {
    @Override
    public void onClick(View view, String tag) {

    }
});
```

#### Listen remove event on item (user click on remove icon)
```Java
tagBox.setOnItemRemoveListener(new TagBox.OnItemRemoveListener() {
    @Override
    public boolean onRemove(View view, String tag) {
        if (tag.equals("android")) {
            // return false to prevent delete
            return false;
        }
        return true;
    }
});
```